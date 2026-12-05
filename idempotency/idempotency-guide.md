# 幂等性工程实践指南

> 幂等不是"去重"的近义词，而是一份契约：同一请求语义下副作用只生效一次、响应可被重复返回；落地它靠存储层唯一约束，而不是一把锁。
> 参考：[RFC 9110 HTTP 语义](https://www.rfc-editor.org/rfc/rfc9110) · [IETF Idempotency-Key 草案](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · [Stripe 幂等请求](https://docs.stripe.com/api/idempotent_requests)　|　版本基准：Go **1.24+** · Redis **7.x** · MySQL **8.0/9.x**　|　协议：MIT　|　整理于 **2026-11**

---

## 1. 项目简介

幂等性（idempotency）在支付"重复扣款"事故里被讨论得最多，但适用面远不止支付：只要**写操作可能被执行不止一次**，就必须回答"第二次执行会不会产生第二份副作用"。

四个最常见的入口：

- **HTTP 超时重试**：客户端 8 秒超时后重发，服务端其实已经提交订单，只是响应丢在网络里；
- **MQ 至少一次投递**：[Kafka 篇](../kafka/kafka-guide.md) 与多数消息中间件只承诺 at-least-once，重启、rebalance、位点提交失败都会让同一条消息再出现一次；
- **用户重复点击**：按钮没置灰、双击提交，产生两个语义完全相同的请求；
- **前端双提交**：事件被双绑、微前端两个组件各发一次，或浏览器回退后再次提交表单。

[分布式事务篇](../distributed-transaction/distributed-transaction-guide.md) 讨论"多个写怎么一起成功"，本篇讨论"一个写被执行多次怎么只算一次"。两者在 Saga 补偿、Outbox 重投处交汇：补偿本身也必须幂等，否则重试会把补偿再执行一遍。

**幂等 ≠ 去重。** 去重是把见过的请求丢掉，关注**输入**；幂等是让重复执行不产生新**副作用**，关注**输出与状态**。去重只是实现幂等的手段之一——`UPDATE accounts SET balance = 100 WHERE id = 1` 没有去重表，重复执行依然幂等；反之，只按消息 ID 去重、却把业务写在事务外的消费者，去重表与业务状态会对不上。

**幂等的边界是"同一请求语义"。** 同一用户间隔一分钟点两次"支付"是两笔业务意图，不该合并；同一个 `Idempotency-Key` 重试十次才是一次意图的十次尝试。边界画错，轻则吞掉合法请求，重则把两笔订单合成一笔。所以 key 必须携带业务域与意图标识，不能只带用户 ID。

| 场景 | 重复来源 | 不幂等的后果 | 第一道防线 |
|---|---|---|---|
| 创建订单接口 | 超时重试 / 双击 | 两笔订单、两次扣款 | `Idempotency-Key` + 结果缓存 |
| MQ 消费扣库存 | 位点回放 / rebalance | 库存被扣两次 | 去重表 + 本地事务 |
| 支付回调推进状态 | 多渠道通知 | 状态回退或重复记账 | 条件 UPDATE（CAS） |

---

## 2. 功能特性总览

按"幂等状态记在哪里"分层，四层的能力与代价差别很大：越靠近存储层越可靠，越靠近客户端改造越小但越容易被绕过。

| 实现层次 | 典型机制 | 可靠性 | 性能开销 | 改造成本 | 主要失效边界 |
|---|---|---|---|---|---|
| 客户端 token | 提交前置灰、令牌作废、表单唯一号 | 低（可绕过） | 几乎为零 | 低 | 客户端崩溃重放、脚本直调 API |
| 网关/中间件层 | `Idempotency-Key`、SETNX 占位、结果缓存 | 中高 | 一次 Redis RTT | 中 | 与业务不在同一事务；缓存丢失即窗口失效 |
| 服务层（状态机） | `WHERE status = 期望值` 的 CAS 更新 | 高 | 一次条件 UPDATE | 中 | 只覆盖有明确状态流转的操作 |
| 存储层（唯一键/条件更新） | 唯一索引、去重表、`ON CONFLICT DO NOTHING` | **最高** | 索引写入成本 | 中高（需建表/改键） | 唯一键设计错误时完全失效 |

三条取舍依据：

1. **可靠性来自原子性，不来自顺序。** 只有"记录去重凭据"与"执行业务副作用"处于同一原子边界，幂等才成立。Redis SETNX 与 DB 写入是两个系统，只能做**前置闸门**；最终裁决必须落在 [MySQL 篇](../mysql/mysql-guide.md) 的事务或唯一索引上。
2. **性能按热点 key 算，不按 QPS 均值算。** 同一 key 的并发重试集中到同一行或同一个 Redis slot；[Redis 篇](../redis/redis-guide.md) 的 SETNX 占位 + 等待优于直接失败，把"竞争"转化成"等待首次结果"。
3. **改造成本决定推广顺序。** 新接口先用中间件统一兜底；存量数据脏、唯一键混乱的系统先修数据模型，否则唯一索引根本建不上来。

一句话概括：**客户端层防手抖，网关层防重放，服务层防状态错乱，存储层兜底正确性。** 生产系统通常叠加两层——中间件负责快速拒绝与结果回放，存储层负责最终正确。

---

## 3. 核心概念与原理

### 3.1 数学定义与工程定义

数学上，操作 `f` 幂等当且仅当 `f(f(x)) = f(x)`：`abs(abs(-3)) = abs(-3)`，`max` 同理。这个定义只约束**状态结果**，不关心执行次数。

工程上要补全两件数学定义没说的事：

- **副作用只生效一次**：扣款、发货、发短信、投递消息这些"出域"动作不能重复；
- **响应可重复返回**：第一次已成功，第二次必须拿到**同样的成功结果**，而不是报错或 `null`。

```text
请求 #1 ── 执行 f ── 状态 S1 ── 响应 R1（网络丢失）
请求 #2 ── 执行 f ── 状态 S1（不再产生副作用）── 响应 R1（回放缓存）
```

只做到"状态不重复"而做不到"响应可回放"，客户端仍会看到超时或 500，从而继续重试——问题从服务端转移成了重试风暴。**"副作用一次"与"响应可回放"必须成对实现**，这是后面所有设计的前提。另需区分**操作幂等**（状态不变）与**响应幂等**（响应相同）：PUT 通常只保证前者，带结果缓存的 POST 才同时具备两者。

### 3.2 HTTP 语义：哪些方法天然幂等，POST 怎么补救

[RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) 把幂等性定义为"多次执行同一请求的预期效果与一次相同"，并明确它是**请求方法的属性**，不是服务器实现的承诺。

| 方法 | 规范幂等性 | 工程注意 |
|---|---|---|
| `GET` | 是 | 安全且幂等；带副作用的 GET（触发统计）会破坏约定 |
| `PUT` | 是 | 全量替换；`Last-Modified` 变化不影响幂等判定 |
| `DELETE` | 是 | 重复删除返回 404 仍算幂等（状态都是"不存在"），响应体未必一致 |
| `POST` | **否** | 通常创建资源，重复执行产生多份；[Stripe 实践](https://docs.stripe.com/api/idempotent_requests)用 `Idempotency-Key` 补救 |
| `PATCH` | **不保证** | `{"balance": +100}` 这类增量指令不幂等；改成绝对值 `{"balance": 300}` 才幂等 |

`Idempotency-Key` 的做法：客户端对每次**业务意图**生成一个唯一值，服务端把它当去重凭据：

```text
POST /orders
Idempotency-Key: 8f14e45f-...      ← 同一意图重试必须复用同一个值
key 相同 + 指纹不同 + 首次已完成 → 409 Conflict（key 被复用，语义已变）
key 相同 + 指纹相同 + 首次已完成 → 回放首次的状态码与响应
key 相同 + 首次仍在处理         → 等待或 425，不执行第二次
```

两个常被漏掉的细节：**一是校验请求指纹**，防止调用方复用了 key 却改了 body；**二是缓存状态码与部分响应头**（至少 `Location`、`Content-Type`），只缓存 body 会让客户端拿不到首次创建的资源地址。IETF 的 [Idempotency-Key 草案](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) 把这两点写进规范语义，实现应对齐。

### 3.3 存储层唯一约束 + 去重表：最可靠的一道防线

数据库是业务副作用与去重凭据唯一能共享原子性的地方，所以"写入即幂等"是可靠性上限：

```sql
CREATE TABLE idempotency_records (
    idempotency_key VARCHAR(128) NOT NULL,
    biz_type       VARCHAR(32)  NOT NULL,
    request_hash   CHAR(64)     NOT NULL,
    status         VARCHAR(16)  NOT NULL DEFAULT 'PROCESSING',
    response_code  INT,
    response_body  TEXT,
    created_at     TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    expires_at     TIMESTAMP(3) NOT NULL,
    PRIMARY KEY (idempotency_key, biz_type)
);
```

流程固定：同一事务里 `INSERT` 去重记录 → 执行业务写入 → 更新记录为 `DONE` 并写入响应；任一步失败都回滚，重复请求靠唯一键冲突被挡住。

冲突捕获要按数据库来，别用字符串匹配错误消息：

```sql
-- PostgreSQL：冲突即"已处理过"，可读取首次结果返回
INSERT INTO orders (order_id, user_id, amount)
VALUES ($1, $2, $3)
ON CONFLICT (order_id) DO NOTHING;

-- MySQL 8.0/9.x：ON DUPLICATE KEY UPDATE 可顺带回读状态
INSERT INTO orders (order_id, user_id, amount)
VALUES (?, ?, ?)
ON DUPLICATE KEY UPDATE order_id = order_id;
```

关键取舍：**唯一键必须是业务幂等键，不能是数据库自增主键。** 自增主键每次插入都不同，挡不住任何重复；`order_id` 这类业务生成的标识才是天然唯一键。去重表适合"业务表没有可用唯一键"的存量场景，代价是多一张表与一次额外写入；能用业务唯一键解决的，就别额外建表。

### 3.4 状态机幂等：用 CAS 条件更新代替锁

很多操作天然是状态流转：`CREATED → PAID → SHIPPED`。这类场景不需要去重表，一条带状态条件的 UPDATE 就够：

```sql
UPDATE orders
SET status = 'PAID', paid_at = NOW()
WHERE order_id = ? AND status = 'CREATED';
```

`RowsAffected = 1` 表示本次推进成功；`= 0` 表示已经有人推进过——这正是幂等想要的"第二次不再产生副作用"。

相比 `SELECT ... FOR UPDATE` 加行锁，**CAS 不做锁竞争**：并发回调各自尝试同一条件更新，数据库层面只有一个成功。代价是它要求状态机单调、无回退；一旦允许 `PAID → CREATED` 逆向流转，"期望值"就不唯一，必须引入版本号：

```sql
UPDATE orders SET status = ?, version = version + 1
WHERE order_id = ? AND version = ?;
```

判断依据：**状态可枚举且单向 → CAS；状态可回退或多条件并发 → 版本号 CAS；不是状态流转而是"创建" → 唯一键。** 把锁当默认答案会让热点行串行化，[MySQL 篇](../mysql/mysql-guide.md) 里的间隙锁与死锁排查会接踵而至。

### 3.5 幂等 key 的生成、粒度与生命周期

谁来生成 key，决定了系统边界：

| 方式 | 生成方 | 优点 | 代价 | 适用 |
|---|---|---|---|---|
| 客户端生成 | 前端/上游服务 | 重试天然复用同一个 key | 可能乱用、伪造、复用错 | 开放 API、支付接口 |
| 服务端签发 | 先调 `/token` 拿 key | 可控、可校验权限 | 多一次 RTT；签发服务成新依赖 | 内部系统、表单 |

key 的粒度是最常见的设计缺陷。**只带用户 ID 会把该用户所有请求合成一次**（太粗）；**只带请求 UUID 则重试换了 UUID 就失效**（太细）。推荐表达式是"身份 + 意图 + 幂等域 + 请求指纹"：

```text
idempotency_key = hash(user_id | biz_type | domain_id | canonical_request_body)
```

`domain_id` 是幂等域：订单创建用 `cart_id`，支付用 `order_id`，退款用 `refund_req_id`。同一用户对不同订单的支付互不干扰，同一订单的重复支付被合并。

生命周期要跟业务有效期对齐：**幂等窗口应短于业务实体的可变更期，长于最大重试窗口。** 退款窗口 180 天，去重记录就不能只留 24 小时；秒杀下单保留 7 天纯属浪费存储。超过窗口的旧请求应被当作**新的业务意图**处理，由上层（订单唯一键、对账任务）继续兜底。

### 3.6 去重窗口与存储过期：TTL 该怎么定

TTL 不是拍脑袋，而是从重试行为倒推：

| 重试来源 | 典型最大间隔 | 建议去重窗口 |
|---|---|---|
| HTTP 客户端超时重试 | 秒级 ~ 2 分钟 | ≥ 10 分钟 |
| MQ 消费失败退避重试 | 分钟级 ~ 小时级 | ≥ 24 小时 |
| 支付/退款回调 | 小时级 ~ 天级 | 按业务有效期（可到 180 天） |

公式：`TTL = P99(重试间隔) + 安全系数（2~3 倍）+ 时钟偏差余量`。Redis 场景还要考虑**结果缓存过期后业务已落库**的情况：结果缓存可以过期，但去重凭据不能早于业务可重试窗口过期，否则第二次请求会绕过缓存重复执行。

超过窗口的重试**必须返回冲突，不能静默当新请求**。静默重复是最危险的失败模式——系统没报错，账却错了。正确做法是保留一段"墓碑"记录（只有 key 与终态，没有大响应体），让过期后的重试得到 `409 Conflict` 或明确的"已处理"响应，由调用方决定是否发起新意图。

另一个常被忽略的点：**处理中状态也要缓存。** 只缓存最终结果，并发的第二个请求会看到"不存在"，直接执行第二次；正确做法是先写 `PROCESSING` 占位，让后来者等待或快速失败，详见 4.2。

### 3.7 跨服务幂等：事务消息、Saga 与 Outbox

单服务幂等做到存储层就够；跨服务失败发生在"服务 A 成功、服务 B 没收到"的窗口里，需要一致性模式配合：

```text
事务消息/Outbox：本地事务(写业务 + 写消息) → Relay 投递 → 消费方幂等
Saga：           步骤1(幂等) → 步骤2(幂等) → 失败则反向补偿(幂等)
持久化执行：     工作流引擎记录每步状态，崩溃后从检查点重放(幂等)
```

三条模式都要求**每个步骤自己幂等**，但解决的是不同问题：

- **Outbox / 事务消息**保证"写库与发消息"不丢，是 at-least-once 的地基，见 [分布式事务篇](../distributed-transaction/distributed-transaction-guide.md)；
- **Saga** 保证长流程失败能收敛，补偿必须幂等且可乱序，编排选型见 [DTM 篇](../dtm/dtm-guide.md)；
- **持久化执行**把重试、计时、状态持久化交给引擎，业务只写一步逻辑，见 [Temporal 篇](../temporal/temporal-guide.md)。

一个必须澄清的误区：**每个服务各自幂等 ≠ 全局幂等。** 服务 A 用自己的 request_id 去重，服务 B 用自己的 message_id 去重，同一意图在两个系统里是两个身份，补偿时互相覆盖。正确做法是生成**贯穿全链路的全局幂等 ID** 并显式传递，各服务把它作为本地去重键的一部分；重试 A 的步骤不能复用 B 的 key。

---

## 4. 使用实战

以下示例基于 Go 1.24+、Redis 7.x、MySQL 8.0/9.x，并发用例用 `go test -race` 验证。

### 4.1 幂等 key 设计规范

key 生成要满足三点：**同一意图恒定、不同意图不同、不可被客户端伪造**。

```go
package idem

import (
	"crypto/sha256"
	"encoding/hex"
	"fmt"
	"sort"
	"strings"
)

// BuildKey 把用户身份、业务类型、幂等域与规范化请求体压成一个稳定 key。
func BuildKey(userID, bizType, domainID string, body map[string]any) string {
	keys := make([]string, 0, len(body))
	for k := range body {
		keys = append(keys, k)
	}
	sort.Strings(keys) // map 迭代无序，必须排序后再序列化

	var b strings.Builder
	fmt.Fprintf(&b, "%s|%s|%s|", userID, bizType, domainID)
	for _, k := range keys {
		fmt.Fprintf(&b, "%s=%v;", k, body[k])
	}
	sum := sha256.Sum256([]byte(b.String()))
	return hex.EncodeToString(sum[:])
}
```

要点：**不要对原始请求体字节做 hash**，字段顺序、时间戳、客户端生成的 `request_id` 都会让同一意图产生不同 key；先白名单化字段再排序。userID 必须来自服务端鉴权上下文，不能信请求体里的 `user_id`。body 很大或含二进制时，只哈希业务关键字段的摘要。

### 4.2 HTTP 中间件：Redis SETNX 占位 + 结果缓存 + 并发等待

目标：同一 key 的并发请求只有一个真正执行，其余等待首个结果；业务失败要释放占位允许重试，成功要缓存响应供回放。

```go
package idem

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"net/http"
	"time"

	"github.com/redis/go-redis/v9"
)

var ErrStillPending = errors.New("request still processing")

type cachedResponse struct {
	Code int             `json:"code"`
	Body json.RawMessage `json:"body"`
}

type recorder struct {
	http.ResponseWriter
	status int
	buf    bytes.Buffer
}

func (r *recorder) WriteHeader(code int) {
	r.status = code
	r.ResponseWriter.WriteHeader(code)
}

func (r *recorder) Write(p []byte) (int, error) {
	if r.status == 0 {
		r.status = http.StatusOK
	}
	r.buf.Write(p)
	return r.ResponseWriter.Write(p)
}

type Handler struct {
	Next http.Handler
	RDB  *redis.Client
	TTL  time.Duration
}

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	key := r.Header.Get("Idempotency-Key")
	if key == "" {
		h.Next.ServeHTTP(w, r)
		return
	}
	ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
	defer cancel()

	ok, err := h.RDB.SetNX(ctx, "idem:"+key, "PROCESSING", h.TTL).Result()
	if err != nil {
		http.Error(w, "store unavailable", http.StatusServiceUnavailable)
		return
	}
	if !ok {
		h.replay(ctx, w, key)
		return
	}

	rec := &recorder{ResponseWriter: w, status: http.StatusOK}
	h.Next.ServeHTTP(rec, r)
	if rec.status >= 500 {
		_ = h.RDB.Del(context.Background(), "idem:"+key).Err() // 失败释放，允许重试
		return
	}
	payload, _ := json.Marshal(cachedResponse{Code: rec.status, Body: rec.buf.Bytes()})
	_ = h.RDB.Set(context.Background(), "idem:"+key, payload, h.TTL).Err()
}
```

`replay` 把并发竞争转成等待，核心判断如下：

```go
package idem

func (h *Handler) replay(ctx context.Context, w http.ResponseWriter, key string) {
	ticker := time.NewTicker(50 * time.Millisecond)
	defer ticker.Stop()
	for {
		val, err := h.RDB.Get(ctx, "idem:"+key).Result()
		if err == nil && val != "PROCESSING" {
			var out cachedResponse
			if json.Unmarshal([]byte(val), &out) == nil {
				w.WriteHeader(out.Code)
				_, _ = w.Write(out.Body)
				return
			}
		}
		select {
		case <-ctx.Done():
			http.Error(w, ErrStillPending.Error(), http.StatusTooEarly)
			return
		case <-ticker.C:
		}
	}
}
```

为什么等待优于直接 409：重复请求多是超时重试，瞬间并发 2~3 个，等 50ms 级就能拿到结果，用户无感；等待超过 2 秒才降级为 `425 Too Early`。更严谨的原子写法是用 Lua 脚本把"检查 + 写入"合并，避免 SETNX 与业务写入之间的缝隙；但无论用什么占位，**业务失败必须清除占位**，否则该 key 永久不可用。响应头也要按需缓存，不能只缓存 body。

### 4.3 MQ 消费者：去重表 + 本地事务 + 消费位点

[Kafka 篇](../kafka/kafka-guide.md) 与 [Watermill 篇](../watermill/watermill-guide.md) 都强调 at-least-once，消费者必须自己幂等。可靠顺序：

```text
1. BEGIN
2. INSERT INTO consumed_events(event_id) ...   ← 唯一冲突即重复，直接 COMMIT 跳过
3. 业务写入（UPDATE accounts SET balance = ...）
4. COMMIT
5. 提交消费位点（必须在第 4 步之后）
```

```sql
CREATE TABLE consumed_events (
    event_id    VARCHAR(64) PRIMARY KEY,
    consumer    VARCHAR(64) NOT NULL,
    consumed_at TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
);
```

第 2、3 步必须同一事务，否则"去重记录写成功、业务写失败"会让消息永久丢失。位点提交放在事务之后：崩溃最坏是重复消费，由去重表吸收；先提交位点则会丢消息。

```go
package idem

func consume(ctx context.Context, db *sql.DB, eventID string, amount int64) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	res, err := tx.ExecContext(ctx,
		"INSERT IGNORE INTO consumed_events(event_id, consumer) VALUES (?, ?)",
		eventID, "account-consumer")
	if err != nil {
		return err
	}
	n, err := res.RowsAffected()
	if err != nil {
		return err
	}
	if n == 0 {
		return tx.Commit() // 重复消息：无业务副作用，直接结束
	}
	if _, err := tx.ExecContext(ctx,
		"UPDATE accounts SET balance = balance + ? WHERE id = ?", amount, 1); err != nil {
		return err
	}
	return tx.Commit()
}
```

PostgreSQL 把 `INSERT IGNORE` 换成 `INSERT ... ON CONFLICT DO NOTHING`，语义相同。去重表中的 `event_id` 必须是消息体里的**业务事件 ID**，不是 broker 的 offset——offset 在重投、换消费者组时会变。

### 4.4 DB 层：唯一索引 + 条件更新

业务表自带稳定业务键时，不需要独立去重表：

```sql
CREATE UNIQUE INDEX uk_order_biz ON orders (biz_order_no);
CREATE UNIQUE INDEX uk_pay_req ON payments (pay_req_id);
```

"创建"类操作用 `ON DUPLICATE KEY UPDATE` / `INSERT IGNORE`，靠 `RowsAffected` 区分"首次创建"与"已存在"：

```go
package idem

func createOrder(ctx context.Context, db *sql.DB, bizNo string, amount int64) (bool, error) {
	res, err := db.ExecContext(ctx,
		"INSERT INTO orders(biz_order_no, amount) VALUES (?, ?) "+
			"ON DUPLICATE KEY UPDATE biz_order_no = biz_order_no",
		bizNo, amount)
	if err != nil {
		return false, err
	}
	n, err := res.RowsAffected()
	return n == 1, err // false 表示已存在，调用方应查询并返回首次结果
}
```

MySQL 8.0/9.x 中未真正改变行时 `RowsAffected` 通常为 0；PostgreSQL 的 `ON CONFLICT DO NOTHING` 语义一致，可用 `INSERT ... ON CONFLICT DO UPDATE ... RETURNING` 直接返回首次记录。取舍：**唯一键方案代码最少、原子性最强；去重表方案通用但需额外表与清理任务。**

### 4.5 状态机幂等：订单支付 CAS

支付回调可能来自多渠道、重复多次，用状态条件更新把幂等判断下推到数据库：

```sql
UPDATE orders SET status = 'PAID', paid_at = NOW()
WHERE biz_order_no = ? AND status = 'CREATED';
```

```go
package idem

func markPaid(ctx context.Context, db *sql.DB, bizNo string) (string, error) {
	res, err := db.ExecContext(ctx,
		"UPDATE orders SET status = 'PAID', paid_at = NOW() "+
			"WHERE biz_order_no = ? AND status = 'CREATED'", bizNo)
	if err != nil {
		return "", err
	}
	n, _ := res.RowsAffected()
	if n == 1 {
		return "PAID", nil
	}
	var status string
	err = db.QueryRowContext(ctx,
		"SELECT status FROM orders WHERE biz_order_no = ?", bizNo).Scan(&status)
	return status, err // 非 CREATED 都视为已处理，重复回调直接成功
}
```

注意"扣款"这个**出域副作用**不在事务边界内：CAS 只保证本地状态不重复推进，真正扣款要走支付渠道并依赖渠道侧幂等键（把 `biz_order_no` 传下去）。这正是第 6 章"异步侧 Effect 未覆盖"的根源。

### 4.6 测试矩阵

幂等 bug 几乎都出在并发与时间边界，必须显式构造：

| 用例 | 构造方式 | 期望 | 验证点 |
|---|---|---|---|
| 重复请求 | 同一 key 连续发两次 | 第二次回放首次响应 | 业务表只有一行 |
| 并发同 key | `WaitGroup` 同时发 20 次 | 一次成功，其余拿到同一结果 | 无重复扣款/消息 |
| 首次超时后重试 | 处理中人为 sleep，客户端超时重发 | 等待后成功，无第二份副作用 | `PROCESSING` 正确释放 |
| 过期后重试 | Redis TTL 设为 1s，2s 后重发 | 409/已处理，而非静默新建 | 墓碑记录存在 |
| DB commit 与缓存写之间崩溃 | 业务事务提交后 `kill -9`，重发同 key | 回放首次结果，不重复执行 | 从 DB 快照恢复 |
| TTL 过期后迟到重复 | 等 key 过期再发同一请求 | 409 或按业务唯一键拒绝 | 墓碑/唯一键仍在 |
| 同 key 不同 payload | 改金额后复用同一个 key | 409 Conflict | `payload_hash` 不等 |

### 4.7 重复请求来源分类与观测

重复请求不是一种东西。定位第一步不是加锁，而是**确认重复从哪来**——不同来源的窗口、幂等键和修法完全不同。

| 来源 | 触发条件 | 识别信号 | 观测手段 | 处理位置 |
|---|---|---|---|---|
| 客户端重试 | 超时、弱网、用户连点 | 同 `Idempotency-Key`、同 IP/UA、间隔等于超时值 | 入口日志记 `idem_key + payload_hash + attempt` | HTTP 中间件 |
| 网关 / SDK 重试 | 上游超时、LB 重试、gRPC 重试策略 | 同 request-id，时间差固定在 100ms/1s | 网关 access log、mesh 指标 | 网关 + 中间件 |
| MQ 重投 | 位点回拨、rebalance、消费失败 | 同 `event_id`、同 partition 相邻 offset | 消费日志、`consumed_events` 命中 | 消费者去重表 |
| CDC 重放 | snapshot 阶段、位点丢失 | 同主键的业务快照重复出现 | Connector 位点与 `event_id` | 消费端幂等 |
| 人工重放 | 运维补数、DLQ 重投 | 后台操作日志有记录，payload 可能被改 | 操作审计表 | 补偿接口 |

判定的关键字段只有四个：`idem_key`、`payload_hash`、`source`、`attempt`。少一个就只能靠猜。

### 4.8 并发重复请求的完整中间件

4.2 的 SETNX 版本能用，但缺三件事：payload 冲突校验、崩溃窗口回查、等待上限。完整版把存储抽象成接口，Redis 只做前置闸门，**DB 快照才是真相**。

```go
package idem

type Snapshot struct{ Code int; Body []byte }

var ErrKeyReuse = errors.New("idempotency: key reused with different payload")

type Dedup interface {
	// Acquire：true 表示由本次执行；snap 非空表示命中已完成结果。
	Acquire(ctx context.Context, key, hash string, ttl time.Duration) (bool, *Snapshot, error)
	Get(ctx context.Context, key string) (*Snapshot, error)
	Finish(ctx context.Context, key string, s Snapshot) error
	Abort(ctx context.Context, key string) error
}
```

`SET NX PX` 先抢执行权，命中后再读状态，判断是回放还是 key 被复用：

```go
type redisDedup struct {
	RDB *redis.Client
	DB  *sql.DB
}

func (d *redisDedup) Acquire(ctx context.Context, key, hash string, ttl time.Duration) (bool, *Snapshot, error) {
	val, _ := json.Marshal(map[string]string{"phase": "PROCESSING", "hash": hash})
	ok, err := d.RDB.SetNX(ctx, "idem:"+key, val, ttl).Result()
	if err != nil { return false, nil, err }
	if ok { return true, nil, nil } // 抢到执行权
	cur, err := d.RDB.Get(ctx, "idem:"+key).Bytes()
	if err != nil { return false, nil, err }
	var r struct{ Phase, Hash string; Code int; Body []byte }
	if err := json.Unmarshal(cur, &r); err != nil { return false, nil, err }
	if r.Hash != hash { return false, nil, ErrKeyReuse }
	if r.Phase == "DONE" { return false, &Snapshot{Code: r.Code, Body: r.Body}, nil }
	// 处理中：回查 DB，覆盖「业务已提交但 Redis 状态丢了」的崩溃窗口
	if s, err := d.fromDB(ctx, key, hash); err == nil && s != nil { return false, s, nil }
	return false, nil, nil
}

func (d *redisDedup) Get(ctx context.Context, key string) (*Snapshot, error) {
	cur, err := d.RDB.Get(ctx, "idem:"+key).Bytes()
	if err != nil { return nil, err }
	var r struct{ Phase string; Code int; Body []byte }
	if json.Unmarshal(cur, &r) != nil || r.Phase != "DONE" { return nil, nil }
	return &Snapshot{Code: r.Code, Body: r.Body}, nil
}

func (d *redisDedup) fromDB(ctx context.Context, key, hash string) (*Snapshot, error) {
	var gotHash, status string
	var code sql.NullInt64
	var body []byte
	err := d.DB.QueryRowContext(ctx, `SELECT request_hash, status, response_code, response_body
		FROM idempotency_records WHERE idempotency_key = ? AND status = 'DONE'`, key).
		Scan(&gotHash, &status, &code, &body)
	if errors.Is(err, sql.ErrNoRows) { return nil, nil }
	if err != nil { return nil, err }
	if gotHash != hash { return nil, ErrKeyReuse }
	return &Snapshot{Code: int(code.Int64), Body: body}, nil
}
```

中间件只负责编排（`recorder` 复用 4.2）；`Finish` 写 `phase=DONE` 与结果并续 TTL，`Abort` 用 `DEL` 释放占位，两者都用 `context.WithoutCancel` 调用，避免客户端断开导致结果丢失。

```go
type Middleware struct {
	Next  http.Handler
	Dedup Dedup
	TTL   time.Duration
	Wait  time.Duration
}

func (m *Middleware) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	key := r.Header.Get("Idempotency-Key")
	if key == "" { m.Next.ServeHTTP(w, r); return }
	body, _ := io.ReadAll(io.LimitReader(r.Body, 1<<20))
	r.Body = io.NopCloser(bytes.NewReader(body))
	hash := fmt.Sprintf("%x", sha256.Sum256(body)) // 只做冲突检测，不参与 key 生成

	ctx, cancel := context.WithTimeout(r.Context(), m.Wait)
	defer cancel()
	owned, snap, err := m.Dedup.Acquire(ctx, key, hash, m.TTL)
	if err != nil {
		code := http.StatusServiceUnavailable
		if errors.Is(err, ErrKeyReuse) { code = http.StatusConflict }
		http.Error(w, err.Error(), code)
		return
	}
	if snap == nil && !owned { // 处理中：等到出结果或超时
		if snap, err = m.wait(ctx, key); err != nil {
			http.Error(w, ErrStillPending.Error(), http.StatusTooEarly)
			return
		}
	}
	if snap != nil { w.WriteHeader(snap.Code); _, _ = w.Write(snap.Body); return }

	rec := &recorder{ResponseWriter: w, status: http.StatusOK}
	m.Next.ServeHTTP(rec, r)
	if rec.status >= 500 { // 失败释放，允许重试；不能把 5xx 缓存成终态
		_ = m.Dedup.Abort(context.WithoutCancel(ctx), key)
		return
	}
	_ = m.Dedup.Finish(context.WithoutCancel(ctx), key, Snapshot{Code: rec.status, Body: rec.buf.Bytes()})
}

func (m *Middleware) wait(ctx context.Context, key string) (*Snapshot, error) {
	t := time.NewTicker(50 * time.Millisecond)
	defer t.Stop()
	for {
		if s, err := m.Dedup.Get(ctx, key); err == nil && s != nil { return s, nil }
		select {
		case <-ctx.Done():
			return nil, ctx.Err()
		case <-t.C:
		}
	}
}
```

崩溃窗口只有三种，对应三条恢复路径：占位后、业务提交前崩溃 → key 过期后重试，DB 无记录，重跑一次；业务提交后、写 Redis 前崩溃 → Redis 未命中，`fromDB` 命中快照，直接回放；写 Redis 失败 → 下次仍走 `fromDB`。**权威永远在 DB，Redis 只是加速。**

### 4.9 DB 唯一键与事务边界

insert-first 与 update-first 分工不同，别混用：

| 顺序 | 幂等依据 | 适用 | 风险 |
|---|---|---|---|
| insert-first | 唯一键冲突 | 创建类、带 Idempotency-Key | 业务写失败时占位行不能提交 |
| update-first（CAS） | `RowsAffected` | 状态流转 | 区分不了「已处理」与「状态不对」 |
| upsert | 唯一键 + 回读 | 创建且要返回首次结果 | MySQL 中 0/1/2 三种 `RowsAffected` 要分清 |

唯一冲突要按键名映射，不能字符串匹配：

| DB | 错误码 | 需要区分 | 映射 |
|---|---|---|---|
| MySQL | 1062 | 索引名 `uk_orders_biz` | 「已处理」返回快照；其它键冲突是真冲突 |
| PostgreSQL | 23505 | constraint 名 | 同上 |

```go
package idem

// Create：占位、业务写入、快照落库在同一个事务；冲突即已处理。
func (s *Service) Create(ctx context.Context, key, hash string, req Request) (Snapshot, error) {
	tx, err := s.DB.BeginTx(ctx, nil)
	if err != nil { return Snapshot{}, err }
	defer tx.Rollback()
	_, err = tx.ExecContext(ctx, `INSERT INTO idempotency_records
		(idempotency_key, biz_type, request_hash, status, expires_at)
		VALUES (?, ?, ?, 'PROCESSING', NOW(3) + INTERVAL 7 DAY)`, key, s.BizType, hash)
	if err != nil {
		if !isDuplicate(err) { return Snapshot{}, err }
		_ = tx.Rollback()
		// InnoDB 会阻塞到首个事务提交，此刻首次结果必然可见
		return s.firstResult(ctx, key, hash)
	}
	if _, err := tx.ExecContext(ctx, `INSERT INTO orders (biz_order_no, amount)
		VALUES (?, ?)`, req.OrderNo, req.Amount); err != nil { return Snapshot{}, err }
	body, _ := json.Marshal(map[string]string{"order_no": req.OrderNo})
	if _, err := tx.ExecContext(ctx, `UPDATE idempotency_records SET status = 'DONE',
		response_code = 200, response_body = ? WHERE idempotency_key = ?`, body, key); err != nil {
		return Snapshot{}, err
	}
	return Snapshot{Code: 200, Body: body}, tx.Commit()
}

func (s *Service) firstResult(ctx context.Context, key, hash string) (Snapshot, error) {
	var gotHash, status string
	var code sql.NullInt64
	var body []byte
	err := s.DB.QueryRowContext(ctx, `SELECT request_hash, status, response_code, response_body
		FROM idempotency_records WHERE idempotency_key = ? AND biz_type = ?`, key, s.BizType).
		Scan(&gotHash, &status, &code, &body)
	if errors.Is(err, sql.ErrNoRows) { return Snapshot{}, ErrStillPending }
	if err != nil { return Snapshot{}, err }
	if gotHash != hash { return Snapshot{}, ErrKeyReuse }
	if status != "DONE" { return Snapshot{}, ErrStillPending }
	return Snapshot{Code: int(code.Int64), Body: body}, nil
}
```

关键点：唯一键冲突在 InnoDB 里是**等待**而不是立刻失败——第二个请求阻塞到第一个事务提交后才拿到 1062。所以「先占位再写业务」天然串行化同 key 的并发请求，不需要额外的分布式锁；首个事务回滚时，本次插入成功，由当前请求执行。

### 4.10 MQ 消费幂等与位点顺序

顺序写死：**业务事务提交 → 提交位点**；毒消息则**落 DLQ 成功 → 提交位点**。

```go
package idem

func (c *Consumer) Run(ctx context.Context) error {
	for {
		m, err := c.Reader.FetchMessage(ctx)
		if err != nil {
			if errors.Is(err, context.Canceled) { return nil }
			return err
		}
		err = c.handle(ctx, m)
		if errors.Is(err, ErrPermanent) {
			if derr := c.toDLQ(ctx, m, err); derr != nil { return derr }
		} else if err != nil {
			return err // 瞬时错误：不提交位点，重启或换实例重放
		}
		if err := c.Reader.CommitMessages(ctx, m); err != nil { return err }
	}
}

func (c *Consumer) handle(ctx context.Context, m kafka.Message) error {
	tx, err := c.DB.BeginTx(ctx, nil)
	if err != nil { return err }
	defer tx.Rollback()
	res, err := tx.ExecContext(ctx, `INSERT IGNORE INTO consumed_events (consumer, event_id)
		VALUES ('inventory', ?)`, eventID(m))
	if err != nil { return err }
	if n, _ := res.RowsAffected(); n == 0 { return tx.Commit() } // 重复消息，无副作用
	if err := applyInventory(ctx, tx, m); err != nil {
		if errors.Is(err, ErrBusinessReject) {
			return fmt.Errorf("%w: %v", ErrPermanent, err)
		}
		return err
	}
	return tx.Commit()
}
```

分区内有序意味一条毒消息会堵住后面的 offset，只有三条路：阻塞分区等人工（最安全）、退避后 `Seek` 重放（有延迟）、落 DLQ 跳过（最快但有缺口）。判断标准是**错误可恢复性**：超卖、状态非法这类业务拒绝走 DLQ，DB 超时、限流这类基础设施错误走重试——重试一万次也不会让业务拒绝变成成功。

### 4.11 幂等键生命周期与 TTL

| 场景 | 最大重试窗口 | 建议 TTL | 迟到重复 | 风险 |
|---|---|---|---|---|
| 下单 | 2 分钟 | 10 分钟 | 墓碑 + 409 | 客户端超长重试 |
| 支付回调 | 24 小时 | 3 天 | 幂等回放 | 渠道补发 |
| 退款 | 180 天 | 200 天 | 按退款单号唯一键 | 存储成本 |
| MQ 消费 | 24 小时（DLQ 7 天） | 7 天 | 去重表 | 表膨胀 |
| CDC 重放 | 无界（全量） | 不设 TTL | 业务号自然幂等 | 不能靠 TTL |

三条规则：TTL 必须**长于最大重试窗口**、短于业务实体的可变更期；同一 key 换 payload 一律 409，靠 `payload_hash` 判断；TTL 过期后请求按**新意图**处理，但业务唯一键（订单号）仍会挡住重复写入。所以 TTL 失效不等于幂等失效，前提是存储层还有唯一键。

### 4.12 扩展测试矩阵

4.6 的矩阵列了「测什么」，这里给「怎么跑」。`memDedup` 按 4.8 的 `Dedup` 接口实现：`map[key]{hash, snap}` 加互斥锁，`Acquire` 命中不同 hash 返回 `ErrKeyReuse`；生产实现换 Redis 跑同一套用例。

```go
func execute(ctx context.Context, d *memDedup, key, hash string) (int, error) {
	owned, snap, err := d.Acquire(ctx, key, hash, time.Minute)
	if err != nil { return http.StatusConflict, err }
	if snap != nil { return snap.Code, nil }
	if !owned { return http.StatusConflict, nil } // 等待超时
	atomic.AddInt32(&d.effects, 1)                 // 模拟业务副作用
	return http.StatusOK, d.Finish(ctx, key, Snapshot{Code: http.StatusOK})
}

func TestIdempotencyMatrix(t *testing.T) {
	tests := []struct {
		name   string
		calls  int
		hashes []string
		want   int32
	}{
		{"串行重复", 2, []string{"h1", "h1"}, 1},
		{"并发重复", 20, repeatStr("h1", 20), 1},
		{"同 key 不同 payload", 2, []string{"h1", "h2"}, 1},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			d := newMemDedup()
			var wg sync.WaitGroup
			for i := 0; i < tt.calls; i++ {
				wg.Add(1)
				go func(i int) {
					defer wg.Done()
					_, _ = execute(context.Background(), d, "k1", tt.hashes[i])
				}(i)
			}
			wg.Wait()
			if got := atomic.LoadInt32(&d.effects); got != tt.want {
				t.Fatalf("副作用执行 %d 次，期望 %d", got, tt.want)
			}
		})
	}
}
```

另有两个必须手写的用例：**DB commit 与缓存写之间崩溃**——在 `Finish` 前注入 `panic`，重启后断言走 `fromDB` 回放而不是重跑；**TTL 过期后迟到重复**——用假时钟推进 TTL，断言第二次拿到 409/墓碑而不是新建业务。两例在真实 Redis 上也要跑，`-race -count=5`。

### 4.13 指标：四个能定位到根因的仪表

| 指标 | 定义 | 建议阈值 | 说明 |
|---|---|---|---|
| `duplicate_hit_rate` | 重复命中 / 总请求 | 突增 2 倍 | 上游在放大重试 |
| `wait_timeout_total` | 等待超时返回 425 的次数 | 5 分钟 > 10 | 首个请求太慢或卡死 |
| `key_collision_total` | payload hash 不一致次数 | 任意 > 0 | key 被复用，查调用方 |
| `dedup_table_rows` | 去重表行数 | 日增 > 预期 3 倍 | TTL 或归档没生效 |

`wait_timeout` 与 `key_collision` 必须告警：前者说明有请求永远等不到结果，后者说明有调用方在乱用 key。两项都不该出现在正常流量里。

---

## 5. 版本与生态

幂等是模式，落地依赖一组版本基准。以下整理于 **2026-11**，具体以各项目官方发布说明为准。

| 组件 | 版本基准 | 与幂等相关的注意点 |
|---|---|---|
| Go | 1.24+ | `context` 贯穿 Redis/DB 调用；错误链用 `errors.Is/As`；`go test -race` 验并发 |
| Redis | 7.x | `SET key val NX EX ttl` 与 Lua 可用，已覆盖 `SETNX + EXPIRE` 的原子需求 |
| MySQL | 8.0 / 9.x | 唯一索引、`ON DUPLICATE KEY UPDATE`；1062 错误要区分键名 |
| PostgreSQL | 16+ | `INSERT ... ON CONFLICT DO NOTHING/UPDATE`；23505 是唯一冲突码，见 [PostgreSQL 篇](../postgresql/postgresql-guide.md) |
| Kafka broker | 4.x | at-least-once 是默认契约，见 [Kafka 篇](../kafka/kafka-guide.md)，消费幂等由应用保证 |
| DTM / Temporal | 当前稳定版 | 事务消息与工作流编排，见 [DTM 篇](../dtm/dtm-guide.md) / [Temporal 篇](../temporal/temporal-guide.md) |

Go 1.24+ 的实用建议：用 `errors.As` 判断驱动的唯一键错误，而不是 `strings.Contains(err.Error(), "Duplicate")`；用 `context.WithTimeout` 给等待窗口设上限，避免请求挂死。key 的传播走 [gRPC metadata](../grpc/grpc-guide.md) 或 [Gin 中间件](../gin/gin-guide.md) 注入，别让业务函数自己读 header。

---

## 6. 常见坑与最佳实践

1. **只用 Redis 缓存结果，不缓存处理中状态**：并发第二个请求看到 key 不存在就重新执行，缓存成了摆设；先写 `PROCESSING` 占位。
2. **TTL 短于最大重试窗口**：客户端 1 小时后重试，24 分钟的 key 已过期，第二次请求直接建成两笔业务。
3. **key 粒度太粗**：只带 userID 把该用户所有请求合并；必须加业务类型与幂等域，且重试要复用同一个 key。
4. **把幂等等同于锁**：`SETNX` 成功不等于业务成功，进程崩溃会留下永不释放的占位；要有失败清理与兜底超时。
5. **忽略响应缓存**：只防重不回放，客户端继续超时重试，形成重试风暴；缓存状态码与关键响应头。
6. **跨服务各做一次幂等**：A、B 各用自己的 ID 去重，同一意图两个身份，补偿时互相覆盖；要贯穿全局幂等 ID。
7. **DB 唯一键与业务键不一致**：用自增主键或 `created_at` 做唯一键挡不住重复；唯一键必须是业务标识。
8. **异步侧 Effect 未覆盖**：DB 状态幂等了，但短信、对象上传、第三方通知照发；出域动作都要带幂等键。
9. **去重表与业务写入不在同一事务**：去重记录成功、业务失败导致消息永久丢失；两者必须同事务。
10. **位点先提交后处理**：消费者崩溃即丢消息；反过来会重复，由去重表吸收——选后者。
11. **冲突静默当成功**：不区分"已处理"与"新请求"，错误被吞掉，对账时才发现两笔账；身份也不能取 body 里的 `user_id`。
12. **用 Redis 占位代替数据库唯一键**：Redis 主从切换、淘汰、重启都会丢 key，第二次请求照跑。占位只是闸门，权威必须是唯一索引或去重表。
13. **把可重试的失败缓存成终态**：5xx 也写成 `DONE`，客户端永远拿到失败；5xx 必须 `Abort` 释放，只缓存确定性结果。
14. **完全信任客户端给的 key**：不校验 payload hash 与身份，别人复用这个 key 就能读到或覆盖结果；key 必须绑定鉴权身份与请求指纹。

---

## 7. 选型对比

| 方案 | 可靠性 | 性能 | 改造成本 | 适用边界 |
|---|---|---|---|---|
| 客户端 token | 低 | 极高 | 低 | 防手抖，不能单独依赖 |
| HTTP 中间件 + 结果缓存 | 中高 | 一次 RTT | 中 | 开放 API、超时重试 |
| 去重表 + 本地事务 | 高 | 多一次写入 | 中高 | MQ 消费、存量系统 |
| 唯一键 / 条件更新 | 最高 | 索引成本 | 中高 | 单服务写、新系统默认（含 CAS） |
| Saga / 事务消息 | 最终一致 | 多步开销 | 高 | 跨服务长流程、补偿 |
| 持久化执行引擎 | 高 | 引擎开销 | 高 | 复杂编排、长时工作流 |

决策树：

```text
写操作是否跨服务？
├─ 否，单库写入 ─────────────→ 业务唯一键 / 条件更新（CAS）
├─ 是，HTTP API ─────────────→ Idempotency-Key + 中间件 + 结果回放
├─ 是，MQ 消费 ──────────────→ 去重表 + 本地事务 + 位点后置
└─ 是，多服务长流程 ─────────→ Saga / 事务消息（DTM）或持久化执行（Temporal）
```

一句话结论：**先用存储层唯一键兜底正确性，再用中间件解决"重复请求快速回放"，跨服务才上 Saga/事务消息**。所有方案都绕不开两个硬要求——副作用只生效一次、响应可重复返回；缺一个，幂等就只是幻觉。相关的一致性模式与落地细节见 [分布式事务篇](../distributed-transaction/distributed-transaction-guide.md)、[DTM 篇](../dtm/dtm-guide.md) 与 [Temporal 篇](../temporal/temporal-guide.md)。
