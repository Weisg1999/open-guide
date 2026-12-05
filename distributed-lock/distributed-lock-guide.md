# 分布式锁技术指南

> **一句话定位**：分布式锁不是"一把更大的 mutex"，而是一组关于"谁、在何时、有权写哪份数据"的协议——真正保证安全的不是锁本身，而是租约（lease）与写入侧的 fencing token 校验。
> 上游参考：[Redis](https://github.com/redis/redis) · [etcd](https://github.com/etcd-io/etcd) · [go-redis](https://github.com/redis/go-redis) · [clientv3](https://github.com/etcd-io/etcd/tree/main/client/v3)　|　版本基准：Redis 7.x、etcd 3.7、go-redis v9、clientv3 v3.7（整理于 2026-11）　|　协议：各自上游为准（本仓库 MIT）

---

## 1. 项目简介

单机程序里，互斥靠语言运行时的 `sync.Mutex` 就够了——它守护的是**同一进程内的一段内存**，[go-concurrency 篇](../go-concurrency/go-concurrency-guide.md) 讲的正是这套机制。但一旦写操作跨越进程、跨越机器，"临界区"就不再由某个 CPU 的原子指令守护，而必须由所有参与者**共同遵守的一份协议**来守护。这就是分布式锁。先说清一个反直觉的事实：**分布式锁锁住的从来不是"数据"，而是"对数据的写权限"**。数据躺在 MySQL、etcd 或对象存储里，锁只是决定"此刻谁有资格去写它"。把锁和它要保护的数据放进同一个故障域思考，是后面绝大多数坑的根源。

**为什么需要它**

三类场景几乎覆盖 90% 的使用：

- **并发写同一资源**：多个实例同时拿到"给账户加 100 元"的任务，没有互斥就会重复记账。锁把并发压成串行。
- **幂等与去重**：消息被重复投递（at-least-once 的必然结果），用「业务 ID 作为锁 key」把重复请求挡在临界区外——锁在这里其实是"分布式去重器"。
- **选主（leader election）**：一个集群里只能有一个实例跑定时任务、消费某个分区、持有协调角色。这类"锁"是长期持有的租约，细节见 [etcd 篇](../etcd/etcd-guide.md)。

**一把合格的锁要满足什么**

| 性质 | 含义 | 破坏它的典型原因 |
|---|---|---|
| **互斥** | 任意时刻最多一个持有者进入临界区 | `SETNX` 与 `EXPIRE` 非原子、释放时误删他人的锁 |
| **防死锁** | 持有者崩溃后锁最终能被别人拿到 | 没设过期时间、心跳或续约永久失败 |
| **容错** | 锁服务少数节点故障时仍能服务 | 单点 Redis 宕机、etcd 集群失去 quorum |

> 三者之间有张力：**互斥**希望过期时间越长越安全；**防死锁**希望越短越好；**容错**要求多副本，而多副本又引入时钟与网络的不确定性。整篇指南都在讲如何取舍——不存在三者兼得的最优解。

**什么时候根本不需要锁**

这是最省钱、却最容易被跳过的一节。以下情况**不要**引入分布式锁：

1. **数据库自己就能互斥**：唯一索引或乐观锁 version 即可，见第 3.6 节与 [MySQL 篇](../mysql/mysql-guide.md)。这比额外维护一套 Redis/etcd 高可用集群便宜太多。
2. **能用"无锁"设计绕开**：把并发写改成单写者队列（[Kafka 篇](../kafka/kafka-guide.md) 的分区有序），或用幂等写加版本号让冲突自然收敛。
3. **临界区里没有共享状态**：每个 worker 只处理自己分区的数据，天生不会撞车。
4. **能容忍偶发重复**：埋点、日志、非关键通知，重复一次代价接近零，加锁反而制造可用性瓶颈。

判断顺序应当是：**先问"能否让数据库或消息队列承担互斥"，再问"能否把状态收敛成幂等写"，最后才问"要不要上分布式锁"**。如果已经决定要上，接着看下一节——不同实现的一致性等级差别很大。

---

## 2. 功能特性总览

| 方案 | 互斥正确性 | 相对性能 | 运维成本 | 自动释放 | 典型落点 |
|---|---|---|---|---|---|
| DB 唯一键（INSERT 冲突） | 强（依赖唯一索引） | 中 | 低（复用现有库） | 否，需清理字段 | 幂等去重、抢占任务 |
| DB 乐观锁（version CAS） | 强（冲突可检测） | 中高 | 低 | 不适用（无持锁） | 库存、余额更新 |
| DB `SELECT ... FOR UPDATE` | 强（事务级） | 低 | 低 | 是（随事务结束） | 同库短事务串行 |
| Redis 单实例 `SET NX PX` + Lua | 中高（TTL 内有条件成立） | **极高** | 中（要保高可用） | 是（TTL） | 高 QPS 限流、去重 |
| Redis Redlock（多实例） | 中（依赖时钟假设） | 高 | 高（N 个独立实例） | 是（TTL） | 容忍单实例故障的互斥 |
| etcd lease + txn | **强**（Raft 线性一致） | 中低 | 中高（需奇数节点） | 是（lease 到期） | 选主、配置协调 |
| ZooKeeper 临时顺序节点 | 强（Zab 共识） | 中低 | 高（JVM 系、会话复杂） | 是（会话过期） | 存量 Hadoop/大数据栈 |
| Consul session | 强（Raft + session） | 中 | 中高 | 是（session 失效） | 已在 Consul 生态的服务 |

读这张表的正确姿势：**性能与正确性基本反向**。Redis 快是因为它把一致性难点甩给了"业务能接受 TTL 内互斥"这个前提；etcd/ZK/Consul 慢是因为每个写都要过一遍共识。别拿 Redis 的 QPS 去要求 etcd，也别拿 etcd 的一致性期待去要求单实例 Redis。另一个容易忽略的维度：**"自动释放"是不是可信**。数据库的 `FOR UPDATE` 随事务结束释放，最可靠；Redis/etcd 靠 TTL 或 lease，但**客户端可能没死只是"卡住了"**——这正是第 3.1 节要解决的问题，也是 fencing token 存在的理由。

---

## 3. 核心概念与原理

### 3.1 锁的语义：互斥锁 vs 租约 vs fencing token

第一代分布式锁直接照搬 mutex：**不加过期时间**，只有持有者显式释放。问题是持有者一旦崩溃（进程被 kill、机器宕机、网络永久分区），锁就永远留在那里——互斥做到了，防死锁彻底失败。

于是引入**租约（lease）**：锁带一个 TTL，客户端周期性续约；一旦客户端停止续约，锁自动过期释放。它解决了死锁，却引入一个致命的语义缺口——**"锁过期"和"持有者停止工作"不是同一件事**：

```text
T0  A 获得租约（TTL=10s，token=1），进入临界区
T1  A 遭遇 GC 停顿 / CPU 被抢占 / 网络分区，暂停 15s
T2  租约到期，锁自动释放；B 抢到锁（token=2）并开始写共享资源 X
T3  A 从停顿中恢复，仍坚信自己持有锁，继续写 X   ← 脏写发生
T4  A 去释放锁，若 value 不是随机值，还会误删 B 的锁
```

结论很硬：**租约只能保证"锁最终会被释放"，不能保证"旧持有者不再写"**。GC 停顿（[go-concurrency 篇](../go-concurrency/go-concurrency-guide.md) 讨论过 STW 的成因）、时钟漂移、网络分区都会制造上面这条时间线。因此现代分布式锁的正确语义是三件套：

- **互斥**：租约期内的排他写权限（尽力而为）；
- **防死锁**：TTL / lease 保证崩溃后自动释放；
- **fencing token**：一个全局单调递增的数字，写入侧据此拒绝过期持有者——这是**唯一**能补上语义缺口的东西（第 3.5 节）。

一句话：**锁负责"减少冲突"，fencing 负责"兜底安全"**。把两者混为一谈，是"用了锁却依然写坏数据"的根因。

### 3.2 Redis 单实例 SETNX + Lua 原子释放

Redis 实现锁的最小正确形式只有两条命令，但每条都有必须这么做的理由。

**获取**：用单条 `SET key value NX PX ttl`，不要用 `SETNX` + `EXPIRE` 两条命令。后者在进程崩溃于两步之间时会留下永不过期的 key。

```go
// NX：仅当 key 不存在时才写入；PX：毫秒级过期；value 用随机 token 标识持有者
func tryAcquire(ctx context.Context, rdb redis.Cmdable, key, token string) (bool, error) {
	return rdb.SetNX(ctx, key, token, 30*time.Second).Result()
}
```

**value 为什么必须随机**：释放时要校验"这把锁是不是我加的"。如果 value 是固定值（比如 `"1"`），那么 A 的锁过期后 B 加锁，A 恢复执行时无法区分，会把 B 的锁删掉，导致互斥被破坏。随机 token（如 16 字节随机数）让每个持有者独一无二。

**释放为什么必须 Lua**：校验 token 与删除 key 是两步操作，若分成 `GET` + `DEL` 两个网络往返，就存在 check-then-act 竞态——A 刚 `GET` 到自己的 token，锁恰好过期、B 加锁，A 紧接着 `DEL` 掉的其实是 B 的锁。把两步塞进 Lua 脚本，借 Redis 单线程执行保证原子性：

```lua
-- KEYS[1]=锁 key，ARGV[1]=持有者 token；仅匹配才删除
if redis.call("get", KEYS[1]) == ARGV[1] then
  return redis.call("del", KEYS[1])
end
return 0
```

这套方案的**成立前提**是单实例 Redis 不宕机、时钟不跳变，且业务能接受"TTL 之内才互斥"。它性能极高、实现极简，但一致性是"有条件"的。想要跨实例容错就会想到 Redlock，而 Redlock 的争议正来自这些条件被打破时会发生什么。

### 3.3 Redlock 算法与争议

Redlock 的思路是"不要把鸡蛋放一个篮子"：部署 N 个（通常 5 个）**相互独立**的 Redis master（不同机器、最好不同机房），客户端依次用相同的 key 和随机 value 执行 `SET NX PX`。当且仅当：

1. 从多数节点（≥ N/2+1，即 3 个）成功拿到锁；
2. 整个过程耗时小于锁的有效时间（TTL − 获取耗时 − 时钟漂移补偿）；

才算加锁成功。释放时向所有节点发送 Lua 删除脚本。单看流程，它比单实例多了容错；但 Martin Kleppmann 在《How to do distributed locking》中给出了尖锐批评，核心是两点：

```text
批评一：时钟跳变（NTP step）
  T0  客户端从 5 个节点拿到锁，TTL=10s
  T1  其中 3 个节点的时钟被 NTP 向前拨 10s → 锁提前过期
  T2  B 拿到多数派锁并开始写
  T3  A 仍在进行临界区操作        ← 两个持有者同时存在

批评二：GC 停顿（与单实例同理，只是被"多数派"掩盖）
  A 拿到锁后停顿超过 TTL，锁到期被 B 拿走，A 恢复后继续写
```

Kleppmann 的结论是：Redlock 既不是严格的 CP（时钟跳变、GC 停顿下互斥会失效），也不是纯粹的 AP（拿不到多数派就拒绝服务，牺牲可用性）；它依赖一个"**同步模型**"假设——即各节点时钟漂移有界、进程停顿有界——而这个假设在真实系统里并不总是成立。Antirez 的反驳则强调：运维上可以避免 NTP step（用 slewing 而非 step）、使用单调时钟，并认为 Kleppmann 的极端场景在实践中可控。

**本文的立场（不一边倒）**：

- **能用**：多实例 Redis 已经存在、希望容忍单实例故障、业务本身能接受"极小概率互斥失效"，**并且写入侧有 fencing token 兜底**。此时 Redlock 比单实例更可靠。
- **别用**：把它当强一致/CP 系统、要求账务级绝对互斥、无法约束 NTP 不做 step、写入路径无法加 fencing。这些场景改用 etcd 或数据库事务。
- **中间判断**：只有单实例 Redis 时，老老实实用 3.2 的 SETNX + Lua，别为了"看起来高级"上 Redlock；需要真正强一致与选主时，直接用 [etcd 篇](../etcd/etcd-guide.md) 的 lease + txn，Redlock 只是"比单实例容错更好、但不比 etcd 更强"的中间方案。

### 3.4 etcd 租约 + 事务 + revision

etcd 把锁所需的一切都做成了原语，因此实现更短、语义更强：

- **Lease（租约）**：`Grant` 创建一个带 TTL 的租约，`KeepAlive` 周期性续约；把 key 绑定到 lease 上，lease 过期则 key 自动删除。
- **Txn Compare（事务比较）**：`If(Version(key) == 0).Then(Put(...))` 实现"仅当 key 不存在时写入"的条件创建，由 Raft 保证原子与线性一致。
- **revision（全局版本号）**：每次写操作都会让 etcd 的全局 revision 递增；读某个 key 时能拿到它的 `ModRevision`。

```go
// 创建租约，并把"抢锁"做成一次原子的条件写；成功时返回可作 fencing token 的 revision
func tryLock(ctx context.Context, cli *clientv3.Client, key, owner string) (int64, error) {
	lease, err := cli.Grant(ctx, 15) // TTL=15s
	if err != nil {
		return 0, err
	}
	resp, err := cli.Txn(ctx).
		If(clientv3.Compare(clientv3.Version(key), "=", 0)).
		Then(clientv3.OpPut(key, owner, clientv3.WithLease(lease.ID))).
		Commit()
	if err != nil {
		return 0, err
	}
	if !resp.Succeeded {
		return 0, errLockHeld // 锁被占用，用 Watch 等待（见 4.2）
	}
	return resp.Header.Revision, nil // 单调 revision 即 fencing token
}
```

**为什么 revision 天然可做 fencing token**：它单调递增、全局唯一、由共识算法保证对所有客户端可见——恰好是 fencing token 需要的全部性质。相比之下，Redis 的 `INCR` 也能产生单调数字，但那个数字与"写是否发生"不在同一个原子操作里，仍要回落到第 3.5 节的存储层校验。etcd 把"拿到锁"和"拿到单调凭证"变成了一次事务的两个副产品，这是它相对 Redis 最被低估的优势。

### 3.5 fencing token：写入侧校验单调 token

这是全文最重要的一节。fencing token 的设计极其朴素，却是解决"旧持有者写脏数据"的**唯一可靠方案**：

1. 锁服务在授予锁时，返回一个**单调递增**的数字 token（etcd 用 revision，Redis 可用 `INCR` 或独立序列）；
2. 客户端每次写共享资源时都带上这个 token；
3. **存储层**记录它见过的最大 token，只接受 `token > last_token` 的写，否则拒绝。

关键在第 3 步：**校验必须发生在写入侧（存储层），而不是客户端**。让旧持有者"自己检查自己"毫无意义——它不知道锁已经易主。存储层才是那个对所有写入者都有约束力的一方。

```sql
-- 在资源表加一列，记录已接受的最大 token
ALTER TABLE account ADD COLUMN lock_token BIGINT NOT NULL DEFAULT 0;

-- 写入时带上 token；只有严格大于历史最大值才生效
UPDATE account
SET balance = balance + 100, lock_token = 42
WHERE id = 7 AND lock_token < 42;
-- 影响行数为 0 → token 已过期，本次写入必须丢弃
```

```go
// 用 RowsAffected 判断写入是否被 fencing 接受
func Credit(ctx context.Context, db *sql.DB, id, token, amount int64) error {
    res, err := db.ExecContext(ctx,
        `UPDATE account SET balance = balance + ?, lock_token = ?
         WHERE id = ? AND lock_token < ?`,
        amount, token, id, token)
    if err != nil {
        return err
    }
    n, err := res.RowsAffected()
    if err != nil {
        return err
    }
    if n == 0 {
        return fmt.Errorf("stale token %d rejected", token) // 旧持有者的写被拒
    }
    return nil
}
```

**代价与边界**：fencing 要求存储层配合改造（加列、加校验），且适用于"写自己数据库"的场景。如果临界区写的是外部 API、对象存储或无法加 token 的第三方系统，就没有 fencing 的落点——这时只能缩短 TTL、把临界区压到极短，并**明确承认这是风险敞口**，而不是假装锁已经解决了问题。这也是为什么 3.3 强调：用 Redlock 而不做 fencing，等于把安全建立在时钟假设上。

### 3.6 数据库方案：唯一键冲突、FOR UPDATE、乐观锁

很多"分布式锁需求"其实根本不需要独立的锁服务，数据库本身就提供了三种互斥原语。它们的边界值得单独厘清。

**唯一键冲突做锁**：利用唯一索引的排他性，抢锁就是一次 `INSERT`，冲突即失败。

```sql
-- 抢锁：name 上有唯一索引；expire_at 用于兜底清理
INSERT INTO distributed_lock (name, owner, expire_at)
VALUES ('job:report', 'instance-7', NOW() + INTERVAL 30 SECOND);
-- 影响行数=1 抢到；=1062（重复键）说明锁被占用
```

**`SELECT ... FOR UPDATE`**：在事务内对选中行加排他锁，锁随事务提交或回滚自动释放，不存在 TTL 问题。

```sql
BEGIN;
SELECT * FROM job_queue WHERE id = 42 FOR UPDATE; -- 加行锁，其他事务阻塞
-- 处理任务...
UPDATE job_queue SET status = 'done' WHERE id = 42;
COMMIT; -- 锁在此刻释放
```

**乐观锁 version**：完全不加锁，靠版本号在提交时检测冲突，冲突则重试。

```sql
UPDATE account SET balance = balance + 100, version = version + 1
WHERE id = 7 AND version = 12;
-- RowsAffected=0 说明期间有人改过，重新读取并重试
```

**与分布式锁的边界**：这三种都是**数据层互斥**——它们保护的是"本库内的行"，前提是写操作都发生在同一个数据库实例。一旦需要跨库、跨服务、或锁的生命周期长于一个事务（选主、跨多个外部系统），数据库方案就够不着了，必须回到 Redis/etcd 这类独立协调服务。反过来说，若所有写都在同一个库，**优先用数据库方案**：少一个高可用组件就少一类故障，也天然避开了时钟与 GC 问题。

---

## 4. 使用实战

### 4.1 Redis 锁的完整 Go 实现

基于 go-redis v9，整合随机 token、单条 `SET NX PX`、`context` 超时、错误分类与 Lua 原子释放。

```go
package lock

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"errors"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

var unlockScript = redis.NewScript(`if redis.call("get", KEYS[1]) == ARGV[1] then return redis.call("del", KEYS[1]) end return 0`)

var (
	ErrAcquireTimeout = errors.New("lock: acquire timeout")
	ErrNotOwner       = errors.New("lock: not owner")
)

// RedisLock 是一把"租约式"锁：TTL 到期自动释放，token 标识唯一持有者。
type RedisLock struct {
	rdb   redis.Cmdable
	key   string
	token string
	ttl   time.Duration
}

func NewRedisLock(rdb redis.Cmdable, key string, ttl time.Duration) (*RedisLock, error) {
	b := make([]byte, 16)
	if _, err := rand.Read(b); err != nil {
		return nil, fmt.Errorf("lock: token: %w", err)
	}
	return &RedisLock{rdb: rdb, key: key, token: hex.EncodeToString(b), ttl: ttl}, nil
}

// Acquire 用单条 SET NX PX 完成"占位 + 过期"，避免 SETNX+EXPIRE 的非原子窗口。
func (l *RedisLock) Acquire(ctx context.Context) (bool, error) {
	ok, err := l.rdb.SetNX(ctx, l.key, l.token, l.ttl).Result()
	if err != nil {
		if errors.Is(err, context.DeadlineExceeded) {
			return false, ErrAcquireTimeout
		}
		return false, fmt.Errorf("lock: setnx: %w", err)
	}
	return ok, nil
}

// Release 把"校验持有者 + 删除"合并进 Lua，杜绝 check-then-act 竞态。
func (l *RedisLock) Release(ctx context.Context) (bool, error) {
	n, err := unlockScript.Run(ctx, l.rdb, []string{l.key}, l.token).Int()
	if err != nil {
		return false, fmt.Errorf("lock: release: %w", err)
	}
	if n == 0 {
		return false, ErrNotOwner
	}
	return true, nil
}
```

错误分类的工程含义：`ErrAcquireTimeout` 是**可重试**的（稍后再抢）；`ErrNotOwner` 是**严重信号**——它意味着你的锁已经丢失过一次，必须检查 fencing token 或临界区是否重复执行，而不是当成普通错误吞掉。

### 4.2 etcd 锁的 Go 实现

基于 clientv3 v3.7：`Grant` 建租约、`Txn Compare` 原子抢锁、`KeepAlive` 续约、`Watch` 唤醒等待者（避免忙等轮询）。

```go
package lock

import (
	"context"
	"fmt"

	clientv3 "go.etcd.io/etcd/client/v3"
)

type EtcdLock struct {
	cli     *clientv3.Client
	key     string
	leaseID clientv3.LeaseID
	token   int64
	cancel  context.CancelFunc
}

// AcquireEtcd 成功返回锁；未抢到返回 (nil, nil)，调用方应转入 WaitUnlock 等待。
func AcquireEtcd(ctx context.Context, cli *clientv3.Client, key, owner string, ttl int64) (*EtcdLock, error) {
	lease, err := cli.Grant(ctx, ttl)
	if err != nil {
		return nil, fmt.Errorf("lock: grant: %w", err)
	}
	resp, err := cli.Txn(ctx).
		If(clientv3.Compare(clientv3.Version(key), "=", 0)).
		Then(clientv3.OpPut(key, owner, clientv3.WithLease(lease.ID))).
		Commit()
	if err != nil {
		_, _ = cli.Revoke(context.Background(), lease.ID)
		return nil, fmt.Errorf("lock: txn: %w", err)
	}
	if !resp.Succeeded {
		_, _ = cli.Revoke(context.Background(), lease.ID)
		return nil, nil
	}
	kaCtx, cancel := context.WithCancel(context.Background())
	ch, err := cli.KeepAlive(kaCtx, lease.ID)
	if err != nil {
		cancel()
		_, _ = cli.Revoke(context.Background(), lease.ID)
		return nil, fmt.Errorf("lock: keepalive: %w", err)
	}
	// 必须消费 KeepAlive 响应，否则背压会让续约停滞
	go func() { for range ch {} }()
	return &EtcdLock{cli: cli, key: key, leaseID: lease.ID, token: resp.Header.Revision, cancel: cancel}, nil
}

// WaitUnlock 监听 key 删除事件，替代 sleep 轮询
func (l *EtcdLock) WaitUnlock(ctx context.Context) error {
	wc := l.cli.Watch(ctx, l.key, clientv3.WithFilterPut())
	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case wresp, ok := <-wc:
			if !ok || wresp.Canceled {
				return fmt.Errorf("lock: watch failed")
			}
			for _, ev := range wresp.Events {
				if ev.Type == clientv3.EventTypeDelete {
					return nil
				}
			}
		}
	}
}

func (l *EtcdLock) Release(ctx context.Context) error {
	l.cancel()
	_, err := l.cli.Revoke(ctx, l.leaseID)
	if err != nil {
		return fmt.Errorf("lock: revoke: %w", err)
	}
	return nil
}
```

注意 `AcquireEtcd` 在抢锁失败时立即 `Revoke` 刚建的租约——否则一个"没抢到锁的客户端"会留下一个空转的 KeepAlive 流。这种资源泄漏在第 6 章还会专门提。

### 4.3 fencing token 落地

把第 3.5 节的原理接到真实写入路径：锁服务发 token，存储层校验 token，拒绝旧持有者。

```sql
-- 一次性迁移：给需要互斥的资源表加 token 列
ALTER TABLE inventory ADD COLUMN lock_token BIGINT NOT NULL DEFAULT 0;
CREATE INDEX idx_inventory_id ON inventory(id);
```

```go
func DeductWithFence(ctx context.Context, db *sql.DB, id, token, qty int64) error {
    // token 来自 etcd 的 resp.Header.Revision 或 Redis 的单调递增序列
    res, err := db.ExecContext(ctx,
        `UPDATE inventory SET stock = stock - ?, lock_token = ?
         WHERE id = ? AND stock >= ? AND lock_token < ?`,
        qty, token, id, qty, token)
    if err != nil {
        return err
    }
    affected, err := res.RowsAffected()
    if err != nil {
        return err
    }
    if affected == 0 {
        // 要么库存不足，要么 token 已过期——两者都必须显式处理
        return fmt.Errorf("deduct rejected: stale token or insufficient stock")
    }
    return nil
}
```

落地要点：**token 必须和写操作在同一个存储层事务里校验**，不能先查后写。上面的单条 `UPDATE ... WHERE lock_token < ?` 就是原子操作，避免了 check-then-act 竞态。如果业务需要在同一事务里改多张表，把 token 校验放在事务的第一条语句，后续写都依赖它成功。

### 4.4 选主与租约续期失败的处理

选主就是"长期持锁 + 持续续约"。这里最容易犯的错是：**续约失败时继续干活**。续约失败可能是网络抖动，也可能是锁已经被 Revoke——在没重新确认身份前继续工作，就等于第 3.1 节里那个从 GC 中苏醒的旧持有者。正确做法是把"是否仍持有锁"当成一个**需要持续证明的状态**：

```go
func (l *EtcdLock) WatchLease(ctx context.Context, lost chan<- struct{}) {
    // 监听自己绑定的 key：一旦被删除，说明租约失效
    wc := l.cli.Watch(ctx, l.key)
    for {
        select {
        case <-ctx.Done():
            return
        case resp, ok := <-wc:
            if !ok || resp.Canceled {
                close(lost)
                return
            }
            for _, ev := range resp.Events {
                if ev.Type == clientv3.EventTypeDelete {
                    close(lost) // 立刻通知业务层停止工作
                    return
                }
            }
        }
    }
}
```

业务侧收到 `lost` 信号后必须：停止所有写操作 → 尝试重新抢锁 → 只有重新成功且拿到**更大**的 token 才恢复。绝不能"续约失败先忽略、下次成功再说"，因为那段时间里可能已经有新 leader 在写了。对 Redis 锁而言，没有 Watch 机制，就只能靠周期性校验 token 是否仍有效（见 3.5）来触发同样的撤离逻辑，并配合 fencing token 兜底。

### 4.5 可重入锁的诱惑与代价

"同一个 goroutine 递归调用同一个锁不应该死锁"听起来很合理，于是很多人想在分布式锁上实现可重入。本文的建议是：**尽量不要**，代价是实打实的：

- **身份难定义**：单机可重入靠线程 ID，但 goroutine 没有稳定公开的 ID，跨进程更是无从谈起。要靠显式传递"锁句柄"来识别，等于把隐式语义变成 API 负担。
- **状态复杂**：Redis 里要用 Hash 存 `owner → count`，并用 Lua 实现 `HINCRBY` 加减与过期——脚本复杂度直线上升，第 3.2 节那种简洁的原子性很容易被写坏。
- **语义冲突**：可重入意味着"嵌套层数"是锁状态的一部分，而 fencing token 要求 token 单调递增。两者叠加时，"第几层重入"该不该换 token？一旦换，撤离逻辑就要跟着改；不换，就无法精确撤销某一层。
- **掩盖设计问题**：临界区需要嵌套加锁，通常意味着职责边界没理清。把锁的范围缩小、把共享状态收敛，往往比重入更干净。

如果确实无法避免（比如迁移存量代码），用**显式锁句柄**而非隐式身份：抢锁成功后把 `Lock` 对象和 token 作为参数在函数链里传递，重入只是"检查句柄是否属于自己并递增计数"，全部逻辑集中在一处，便于审计和撤离。

### 4.6 故障注入测试

锁的正确性无法靠单元测试证明，必须主动注入故障，验证"互斥不变量"和"fencing 兜底"。

```bash
tc qdisc add dev eth0 root netem delay 300ms loss 5%   # 网络延迟与丢包
kill -STOP $PID && sleep 20 && kill -CONT $PID         # 模拟 GC 停顿 / CPU 抢占
redis-cli CLIENT PAUSE 5000                            # 阻塞客户端制造续约超时
```

Go 侧用原子计数器验证"任意时刻临界区内最多一个持有者"：

```go
func TestMutualExclusion(t *testing.T) {
	var inside, violations int64
	var wg sync.WaitGroup
	for i := 0; i < 50; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			l, err := NewRedisLock(rdb, "test:lock", 2*time.Second)
			if err != nil || l == nil {
				return
			}
			ok, err := l.Acquire(ctx)
			if err != nil || !ok {
				return
			}
			if atomic.AddInt64(&inside, 1) > 1 {
				atomic.AddInt64(&violations, 1)
			}
			time.Sleep(10 * time.Millisecond)
			atomic.AddInt64(&inside, -1)
			_, _ = l.Release(ctx)
		}()
	}
	wg.Wait()
	if violations != 0 {
		t.Fatalf("mutual exclusion violated %d times", violations)
	}
}
```

注入时钟跳变（用 `libfaketime` 或容器时间命名空间）时，重点验证 fenced 写入是否被拒：让旧持有者在新持有者写入后尝试写，断言其 token 因 `lock_token < ?` 而无法生效。只有这个测试通过，才能说锁是"安全"的，而不只是"大多数时候没冲突"。

#### 4.6.1 注入点要覆盖三层

故障注入不是随机杀进程，而是按「客户端、锁服务、存储」三层各挑一个最坏场景，分别断言三件事：旧持有者能否继续写、续租失败能否被感知、fencing 是否真的兜底。

| 层 | 注入手段 | 必须断言的不变量 |
|---|---|---|
| 客户端 | `kill -STOP` 冻结超过 TTL | 恢复后的旧持有者写入被 fenced 拒绝 |
| 锁服务 | `CLIENT PAUSE`、主从切换 | 业务在一个 TTL 内收到撤离信号 |
| 存储 | 提交前注入超时 | token 校验与业务写同事务，失败一起回滚 |

可执行脚本与 Go 断言见 4.12。

### 4.7 锁失效的四种方式

线上「锁没起作用」几乎都能归到下面四类。排查时先对号入座，再谈修复。

| 失效方式 | 现象 | 证据 | 判定 |
|---|---|---|---|
| 持有者崩溃 | 任务只做了一半，锁仍在 TTL 内 | 进程退出日志、`lock_hold_time` 突然中断 | 崩溃前无释放日志，新持有者要等到 TTL 结束才拿到锁 |
| GC / STW 长暂停 | 恢复后重复写同一批数据 | `go_gc_pauses_seconds` p99 超过 TTL | 旧持有者的写入时间晚于新持有者抢锁时间 |
| 网络分区 | 两边都认为自己是持有者 | Redis `CLIENT LIST` 有两条持有连接；etcd follower revision 落后 | 分区期间续租请求全部超时，但业务写仍然成功 |
| 时钟漂移 | 租约提前过期或永不过期 | NTP 日志出现 `step`；`date` 与锁服务差 > 1s | 同一 TTL 的实际存活时间偏离设定值超过 20% |

判定的共同点：**拿「写入时间」和「抢锁时间」做交集**。只要旧持有者的写落在新持有者抢锁之后，互斥就已经破了，跟日志里有没有报错无关。四类里只有崩溃能被 TTL 兜住，后三类必须靠 fencing token 兜住。

### 4.8 Redis 锁续租与看门狗

续租不是「保活」，它同时是**撤离信号**：续租失败意味着锁可能已经易主，业务必须立即停手。看门狗要满足三点：独立 goroutine、连续失败有明确阈值、与业务共享取消信号。

```go
var ErrLeaseLost = errors.New("lock: lease lost")

// 仅当 value 仍是自己时才续期，避免给别人的锁续命
var renewScript = redis.NewScript(`
if redis.call("get", KEYS[1]) == ARGV[1] then
  return redis.call("pexpire", KEYS[1], ARGV[2])
end
return 0`)

type Watchdog struct {
	rdb        redis.Cmdable
	key, token string
	ttl        time.Duration
	lost       chan struct{}
	cancel     context.CancelFunc
	done       chan struct{}
}

func StartWatchdog(rdb redis.Cmdable, key, token string, ttl time.Duration) *Watchdog {
	ctx, cancel := context.WithCancel(context.Background())
	w := &Watchdog{rdb: rdb, key: key, token: token, ttl: ttl,
		lost: make(chan struct{}), cancel: cancel, done: make(chan struct{})}
	go w.loop(ctx, ttl/3) // 留出两次重试窗口
	return w
}

func (w *Watchdog) loop(ctx context.Context, interval time.Duration) {
	defer close(w.done)
	t := time.NewTicker(interval)
	defer t.Stop()
	deadline := time.Now().Add(w.ttl) // 连续失败超过一个 TTL 即判定丢失
	for {
		select {
		case <-ctx.Done():
			return
		case <-t.C:
			cctx, cancel := context.WithTimeout(ctx, interval)
			n, err := renewScript.Run(cctx, w.rdb, []string{w.key}, w.token, w.ttl.Milliseconds()).Int()
			cancel()
			if err == nil && n == 1 {
				deadline = time.Now().Add(w.ttl)
				continue
			}
			if n == 0 || time.Now().After(deadline) { // 已易主，或重试窗口耗尽
				close(w.lost)
				return
			}
		}
	}
}

func (w *Watchdog) Lost() <-chan struct{} { return w.lost }

// Stop 必须在 Release 之前调用，确保不再有并发续租
func (w *Watchdog) Stop() {
	w.cancel()
	<-w.done
}
```

接入业务时，把 `Lost()` 与业务 context 绑定：`Lost` 关闭就 `cancel()` 业务 context，让正在执行的临界区主动中止；`defer wd.Stop()` 挂在 `Release` 之前，确保不会边释放边续租。只把 `Lost` 接到日志、业务照跑，等于看门狗白写。

### 4.9 fencing token 端到端：从发号到存储拒绝

3.5 讲了原理，这里把链路串起来：**锁服务在授予锁的同一步发号**，客户端把 token 透传到写路径，存储层在事务里拒绝旧号。

```lua
-- KEYS[1]=锁 key, KEYS[2]=发号器；ARGV[1]=owner, ARGV[2]=TTL 毫秒
-- 抢锁与发号在同一次 Lua 调用里完成，顺序由 Redis 单线程保证
if redis.call("set", KEYS[1], ARGV[1], "NX", "PX", ARGV[2]) then
  return redis.call("incr", KEYS[2])
end
return -1
```

```go
func AcquireWithFence(ctx context.Context, rdb redis.Cmdable, key, owner string, ttl time.Duration) (int64, error) {
	token, err := fenceScript.Run(ctx, rdb, []string{key, key + ":fence"}, owner, ttl.Milliseconds()).Int64()
	if err != nil {
		return 0, fmt.Errorf("lock: acquire: %w", err)
	}
	if token < 0 {
		return 0, errLockHeld
	}
	return token, nil
}
```

写路径必须把 token 带进 SQL，并在**同一个事务**里完成校验与写入：

```sql
BEGIN;
UPDATE account SET balance = balance - 100, fence = 42
 WHERE id = 1 AND balance >= 100 AND fence < 42;
UPDATE account SET balance = balance + 100, fence = 42
 WHERE id = 2 AND fence < 42;
COMMIT;
```

```go
var ErrStaleFence = errors.New("fence: stale token")

func Debit(ctx context.Context, db *sql.DB, id, token, amount int64) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	res, err := tx.ExecContext(ctx,
		`UPDATE account SET balance = balance - ?, fence = ?
		  WHERE id = ? AND balance >= ? AND fence < ?`,
		amount, token, id, amount, token)
	if err != nil {
		return fmt.Errorf("debit: %w", err)
	}
	n, err := res.RowsAffected()
	if err != nil {
		return err
	}
	if n == 0 {
		return ErrStaleFence
	}
	return tx.Commit()
}
```

**为什么只靠锁不够**：TTL 只保证锁会被释放，约束不了「卡住后恢复」的旧持有者；`fence < ?` 约束的是写入本身。前者是调度问题，后者是数据问题，只有存储层拦得住。发号器必须持久化（AOF `appendfsync everysec` 或独立序列表），Redis 重启丢计数会让 token 回退，fencing 直接失效。

### 4.10 etcd lease keepalive 与会话过期

etcd 的续约是客户端库驱动的：`KeepAlive` 返回一个 channel，客户端按 TTL/3 自动发心跳；channel 关闭只代表**心跳流断了**，不等于租约已过期，必须再用 `TimeToLive` 同步确认一次。TTL 取 10s 是常规折中：抖动容忍约 6s，崩溃后 10s 内可重新选主；取 5s 容易被抖动误判，取 30s 则故障恢复太慢。

```go
type leaseKeeper struct {
	cli   *clientv3.Client
	key   string
	owner string
	lease clientv3.LeaseID
	rev   int64
}

// Run 返回的 channel 关闭，表示已确认失去租约
func (k *leaseKeeper) Run(ctx context.Context) <-chan struct{} {
	lost := make(chan struct{})
	go func() {
		defer close(lost)
		ch, err := k.cli.KeepAlive(ctx, k.lease)
		if err != nil {
			return
		}
		for {
			select {
			case <-ctx.Done():
				return
			case resp, ok := <-ch:
				if !ok || resp.TTL <= 0 {
					// 心跳流断开：同步确认租约是否真的没了
					tl, err := k.cli.TimeToLive(context.Background(), k.lease)
					if err != nil || tl.TTL <= 0 {
						return
					}
					continue
				}
			}
		}
	}()
	return lost
}

// RenewOnce 用 revision CAS 重写 key：既续约，又确认 key 仍归自己
func (k *leaseKeeper) RenewOnce(ctx context.Context) error {
	resp, err := k.cli.Txn(ctx).
		If(clientv3.Compare(clientv3.ModRevision(k.key), "=", k.rev)).
		Then(clientv3.OpPut(k.key, k.owner, clientv3.WithLease(k.lease))).
		Commit()
	if err != nil {
		return fmt.Errorf("lock: renew: %w", err)
	}
	if !resp.Succeeded {
		return ErrLeaseLost
	}
	k.rev = resp.Header.Revision
	return nil
}
```

网络抖动时，`KeepAlive` 会自动重连，不要自己重建租约——重建等于换了一把锁，旧 key 还在，新的 token 却更大，会造成两个「合法」持有者。真正需要重建的场景只有两种：channel 彻底关闭且 `TimeToLive` 返回 0；或者 `RenewOnce` 的 CAS 失败。两者都必须先停业务，再重新走抢锁流程。

### 4.11 选主与 split-brain

选主是长期租约，风险不在「选不出来」，而在「选出来两个」。下表按后果排序，越靠前越需要在代码里显式处理：

| 失败场景 | 直接后果 | 正确处置 |
|---|---|---|
| 旧 leader 与 etcd 分区，但仍能连数据库 | 新 leader 已选出，旧 leader 继续写 | 每次写前 CAS 校验租约；收到 lost 立即 step-down |
| leader GC 停顿超过 TTL | 同上，且更难察觉 | 短 TTL + 业务侧 fencing，不依赖进程自觉 |
| 客户端缓存 leader 地址 | 请求持续打到旧 leader | 旧 leader 返回 307 重定向，客户端刷新地址 |
| 双主同时写同一资源 | 数据分叉，事后难合并 | 单写者约束 + 存储层唯一键/token，缺一不可 |

主动 step-down 的顺序不能反：**先停工作，再撤租约**。先 `cancel()` 掉消费、定时任务与所有写入口，确认没有在途写入后，再 `Revoke` 租约；反过来会留下一个「租约已撤、业务还在写」的窗口。健康检查只回答「进程还活着」，回答不了「还是不是 leader」——`/healthz` 必须把租约状态算进去，否则负载均衡会把流量继续送给一个已经失去租约的实例。客户端缓存 leader 地址时，旧 leader 返回 307 重定向而不是继续服务，能把这个窗口压到一次往返。

### 4.12 故障注入扩展：STW、连接阻塞、主从切换

```bash
# 1) 冻结进程 20s，超过 10s TTL，模拟 STW / CPU 抢占
PID=$(pgrep -f './lockdemo')
kill -STOP "$PID"; sleep 20; kill -CONT "$PID"

# 2) 阻塞所有 Redis 客户端 8s，制造续租超时
redis-cli CLIENT PAUSE 8000 ALL

# 3) 主从切换，验证 failover 后旧主上的锁是否被新主继承
redis-cli -p 26379 SENTINEL failover mymaster
```

Go 侧断言「旧持有者不能造成双写」，用一个最小化的 fencing 存储即可，不必连真实数据库：

```go
type fenceStore struct {
	mu       sync.Mutex
	max      int64
	applied  int
	rejected int
}

func (s *fenceStore) Apply(token int64) bool {
	s.mu.Lock()
	defer s.mu.Unlock()
	if token <= s.max {
		s.rejected++
		return false
	}
	s.max = token
	s.applied++
	return true
}

func TestStaleHolderCannotWriteAfterSTW(t *testing.T) {
	var store fenceStore
	resume := make(chan struct{})
	done := make(chan struct{})
	go func() { // 旧持有者 token=1：模拟被冻结，恢复时新持有者已写入
		defer close(done)
		<-resume
		if store.Apply(1) {
			t.Error("stale holder write must be rejected")
		}
	}()
	if !store.Apply(2) { // 新持有者 token=2 先写
		t.Fatal("new holder must win")
	}
	close(resume) // 旧持有者恢复
	<-done
	if store.applied != 1 || store.rejected != 1 {
		t.Fatalf("applied=%d rejected=%d", store.applied, store.rejected)
	}
}
```

跑 `go test -race -count=100`。只跑一次很可能因为调度顺序碰巧通过，重复 100 次才能把竞态暴露出来。真实验证「双写」还要在存储侧记录 `applied_by`，事后比对是否有两个不同持有者都写成功。

### 4.13 何时不该用分布式锁

| 需求 | 更简单的做法 | 前提 | 仍需锁的情况 |
|---|---|---|---|
| 防止重复提交 | 业务唯一键 + upsert | 冲突可定义 | 需要阻止并发进入多步流程 |
| 库存扣减 | `UPDATE ... WHERE stock >= ?` | 单行、单库 | 跨多行多库 |
| 串行消费 | 队列分区 + 单消费者 | 有消息队列 | 多来源写同一资源 |
| 只允许一个定时任务 | 选主租约 | 可接受秒级切换 | 选主本身就是锁 |
| 外部 API 限流 | 令牌桶 / 配额 | API 支持限流 | 外部要求串行调用 |

判断口径：**如果冲突能在一条 SQL 或一次 CAS 里解决，就不要引入锁服务**。锁增加的是一个新的高可用组件、一类时钟故障和一个必须监控的续租流程。

### 4.14 指标：锁的健康度要可观测

| 指标 | 类型 | 标签 | 用途 |
|---|---|---|---|
| `lock_wait_seconds` | Histogram | `lock_key`、`service` | 抢锁排队时间，突增说明临界区变长 |
| `lock_hold_time_seconds` | Histogram | `lock_key` | 持锁时长，接近 TTL 就要拆分临界区 |
| `lease_renew_failures_total` | Counter | `reason` | 续租失败，按网络/易主分类 |
| `fencing_rejections_total` | Counter | `table` | 旧持有者被拒，**大于 0 就是事故信号** |
| `lock_acquire_total` | Counter | `result=ok\|timeout\|error` | 抢锁成功率 |

告警优先看两条：`fencing_rejections_total` 的速率只要大于 0 就必须告警，它证明兜底机制真的在工作；`lease_renew_failures_total` 要按 `reason` 拆分，区分网络抖动与锁易主。`lock_hold_time` 的 P99 接近 TTL 时，说明临界区该拆了。没有 fencing 计数，你无法区分「锁从没失效」和「失效了但没人发现」。

---

## 5. 版本与生态

| 组件 | 版本基准 | 关键注意点 |
|---|---|---|
| Redis | 7.x | `SET NX PX` 语义稳定；7.0 引入 Functions，但锁场景仍推荐普通 Lua 脚本 |
| go-redis | v9 | 模块路径必须带 `/v9`；需要 Go 1.17+；v8→v9 有命令签名调整，迁移时以编译报错为准逐条改 |
| etcd | 3.7 | Lease/Txn/Watch API 稳定；3.6→3.7 关注鉴权与 gRPC 网关变更，升级前用 `etcdctl version` 核对 |
| clientv3 | v3.7 | 模块路径 `go.etcd.io/etcd/client/v3`；与 server 版本对齐，跨大版本升级先看官方迁移说明 |

生态定位：本文与 [Redis 篇](../redis/redis-guide.md)、[etcd 篇](../etcd/etcd-guide.md) 是"协调原语"与"具体存储"的关系——那两篇讲客户端怎么用，本篇讲在它们之上如何构造正确的锁协议。当锁保护的是跨服务写操作时，要接着读 [分布式事务篇](../distributed-transaction/distributed-transaction-guide.md) 与 [DTM 篇](../dtm/dtm-guide.md)：锁解决"串行"，事务框架解决"失败后如何收敛"，两者不能互相替代。[Temporal 篇](../temporal/temporal-guide.md) 则提供了另一条路——用持久化执行避免"必须持锁"的场景。

---

## 6. 常见坑与最佳实践

1. **不设过期时间**：持有者崩溃后锁永不释放。→ 必须 `SET NX PX` / lease，且 TTL 要显著大于临界区 P99 耗时。
2. **非原子释放**：先 `GET` 比对再 `DEL`，check-then-act 竞态会删掉他人的锁。→ 用 Lua 脚本合并。
3. **value 用固定值**：无法证明持有者身份，释放时误删。→ 每次抢锁生成随机 token。
4. **`SETNX` + `EXPIRE` 两条命令**：进程崩在两步之间留下永不过期的 key。→ 用单条 `SET key val NX PX ttl`。
5. **锁粒度过大**：用一个全局锁保护所有资源，吞吐退化成串行。→ 按业务键分片，锁的粒度与冲突范围一致。
6. **续约 goroutine 泄漏**：`context` 未取消、KeepAlive 响应 channel 未消费。→ 用 `cancel()` 配套释放，并消费通道（见 4.2）。
7. **把 Redlock 当强一致**：时钟跳变、GC 停顿下互斥会失效。→ 按 3.3 的场景结论使用，别当 CP 系统。
8. **忘记 fencing**：租约过期后旧持有者继续写脏数据。→ 存储层加 token 列并校验（见 3.5）。
9. **锁内长事务 / 慢 IO**：临界区太长，TTL 先于业务结束过期，锁被他人抢走。→ 锁外准备好数据，临界区只做最小写。
10. **依赖系统时钟**：NTP step 让租约提前失效。→ 用单调时钟计量、避免 step，或直接依赖 etcd revision。
11. **重试风暴**：抢锁失败后无退避地重试，把 Redis/etcd 打满。→ 指数退避 + 随机抖动 + 次数上限，并尊重 `context` 取消。
12. **多服务共用 key 前缀**：A 服务释放 B 服务持有的同名锁。→ key 带服务命名空间，value 带随机 token，双重隔离。
13. **续租与业务不共享取消**：看门狗发现锁易主，业务却继续跑完。→ `Lost` 直接 cancel 业务 context，返回时区分 `ErrLeaseLost`（见 4.8）。
14. **释放路径忽略校验结果**：`DEL` 不看 token，或把 `ErrNotOwner` 当普通错误吞掉，等于掩盖了锁曾经丢失。→ Lua 比对 value，`n==0` 必须上报（见 4.1）。
15. **只测 happy path**：并发测试全绿，但从没注入 STW、主从切换。→ 按 4.12 断言旧持有者写入被 fenced 拒绝，跑 `-race -count=100`。
16. **写入不幂等却依赖重试**：锁过期后旧请求重放，重复扣款。→ 业务唯一键 + fencing token 双保险，不能只靠锁。

---

## 7. 选型对比

| 场景 | 首选方案 | 理由 | 主要代价 |
|---|---|---|---|
| 单库内并发写 | 乐观锁 / 唯一键 | 少一个组件，天然避开时钟问题 | 需改表结构与重试逻辑 |
| 单库短事务串行 | `SELECT ... FOR UPDATE` | 锁随事务释放，无 TTL 难题 | 长事务占用连接、吞吐低 |
| 高 QPS 去重 / 限流 | Redis 单实例 SETNX + Lua | 性能极高、实现简单 | 互斥依赖时钟与 TTL 假设 |
| 容忍单实例故障的互斥 | Redlock + fencing | 比单实例更容错 | 正确性依赖同步模型，运维复杂 |
| 强一致 / 选主 / 租约可观测 | etcd lease + txn | Raft 线性一致，revision 可做 token | 写吞吐低、需奇数节点 |
| 已在 Consul / ZK 生态 | Consul session / ZK 临时节点 | 复用现有基础设施 | 会话机制复杂、学习成本 |
| 跨机房强一致 | 不要用锁硬扛 | 用共识 / 事务系统表达 | 架构改动大，但更安全 |

```text
是否需要"互斥"？
├─ 否（能容忍重复，或幂等写已收敛）→ 不要加锁
├─ 是，且数据都在同一个 MySQL 实例
│   ├─ 单行冲突       → 乐观锁 version / 唯一键
│   └─ 短事务需串行   → SELECT ... FOR UPDATE
├─ 是，且追求高 QPS、可接受极小概率互斥失效
│   └─ Redis 单实例 SETNX + Lua + fencing token
├─ 是，且需要强一致、选主、租约可观测
│   └─ etcd lease + txn + revision fencing
├─ 是，且已在 Consul / ZooKeeper 生态
│   └─ 沿用 session / 临时顺序节点，别再引入新组件
└─ 是，且跨机房强一致
    └─ 别自己实现锁：用事务/共识系统（见 distributed-transaction / dtm 篇）
```

**最终判断依据**：分布式锁是"用可用性换确定性"的工具，能不用就不用；要用就按"数据在哪、能否接受时钟假设、写入侧能否加 fencing"三问定位。Redis 给性能，etcd 给正确性，数据库方案给最低成本，跨机房强一致交给 [分布式事务篇](../distributed-transaction/distributed-transaction-guide.md) 与 [DTM 篇](../dtm/dtm-guide.md)。无论选哪种，都不要把 fencing token 当成可选项——它是旧持有者写脏数据时最后、也是唯一的防线。
