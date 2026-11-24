# Watermill 技术指南

> Watermill 把「消息从哪来、到哪去」抽象成 Publisher / Subscriber，业务只写 Handler：换 broker 不改业务代码，中间件与 CQRS 也顺手。
> 上游：<https://github.com/ThreeDotsLabs/watermill> **v1.5.x（v1.5.3，2026-08；上一维护线 v1.4.7）**　|　实现：Kafka / NATS / RabbitMQ / Redis Streams / SQL　|　许可：MIT

---

## 1. 项目简介

Watermill 由 ThreeDotsLabs 在 2018 年开源，定位不是「又一个 MQ 客户端」，而是 **Go 的消息抽象层**：用一套 `Publisher` / `Subscriber` / `Router` / `Middleware` 接口把 Kafka、NATS、RabbitMQ、Redis Streams、SQL 甚至进程内 channel 统一起来。业务代码只依赖 `message` 包，换 broker 只换构造适配器那几行。

类比：**`database/sql` 之于各种数据库驱动，就是 Watermill 之于各种 broker**。它不替代 broker，也不隐藏 broker 的模型（分区、消费组、保留策略仍然存在），只是把「消费—处理—再发布—确认」这条主干流程标准化。

### 1.1 三块能力拼起来才是完整形态

| 层 | 包 | 职责 |
|---|---|---|
| 消息模型 | `github.com/ThreeDotsLabs/watermill/message` | `Message`、`Publisher` / `Subscriber` 接口、`Router`、`Handler` |
| 中间件 | `message/router/middleware` | 重试、panic 恢复、超时、关联 ID、死信、限流、熔断、去重 |
| 应用组件 | `components/cqrs`、`components/requestreply`、`components/metrics` | 命令/事件总线、请求-响应、Prometheus 指标 |

生态是**独立 Go module**：核心 `watermill`，适配器 `watermill-kafka/v3`、`watermill-nats/v2`、`watermill-amqp/v3`、`watermill-redisstream`、`watermill-sql/v3`，可以只挑一个装。

### 1.2 它真正帮你省掉的东西

直接写 broker SDK 时，每个服务都要重复实现同一套骨架：

```text
消费循环 → 反序列化 → 超时控制 → 重试 → panic 兜底 → 死信
        → 发布下游 → 确认进度 → 优雅关闭 → 指标埋点
```

这些代码不难，但极容易漏掉某一步——尤其「发布下游成功后才 ack 上游」和「优雅关闭时等在途 handler 结束」这两个顺序，几乎每个团队都踩过。Watermill 的价值就是**把这套骨架标准化**，让业务代码只关心 handler 那几行。

### 1.3 什么时候不该上

也有明确的反面场景：

- **单 broker + 要用专有特性**：Kafka 事务、精确一次、分层存储、自定义 partitioner——抽象层只会让你离细节更远
- **极致吞吐、每微秒都要算**：多一层 metadata 复制与函数调用，虽然开销小，但确实存在
- **只需要生产不需要消费**（或反过来）：引入 Router 属于多余的复杂度
- **长流程编排**：跨天、需要补偿与人工审批的流程是 Temporal 的领域，不是消息路由器的

---

## 2. 功能特性总览

| 能力 | 组件 / 类型 | 说明 | 详见 |
|---|---|---|---|
| 统一消息模型 | `message.Message` | UUID + Metadata + Payload + Ack/Nack，broker 无关 | 3.1 |
| 发布 / 订阅 | `message.Publisher` / `message.Subscriber` | 两个方法 + `Close()`，自己实现即可接入私有中间件 | 3.2 |
| 消费编排 | `message.Router` | 注册 handler，自动订阅、调用、ack、发布下游、优雅停止 | 3.3 |
| ack 语义 | `Ack()` / `Nack()` | 至少一次投递，handler 必须幂等 | 3.4 |
| 中间件 | `router/middleware` | Recoverer / Retry / Timeout / CorrelationID / PoisonQueue / Throttle / CircuitBreaker / Deduplicator | 3.5 |
| CQRS | `components/cqrs` | 命令总线（点对点）+ 事件总线（广播） | 3.6 |
| 请求-响应 | `components/requestreply` | 阻塞等回复，泛型返回结果；默认不推荐 | 3.6 |
| 发布侧语义 | `Publish` + `message.Messages` | 批量发布、部分失败、下游发布与上游 ack 的顺序 | 3.7 |
| 可靠性拼图 | 幂等 + Deduplicator + Outbox | 至少一次投递下的三种兜底手段 | 3.8 |
| 序列化 | `Marshaler` / `Unmarshaler` | JSON / Protobuf、envelope 与 schema 演进 | 3.9 |
| 并行度 | 分区 × 实例 × `AddHandlersGroup` | 一个 handler 串行消费自己那份订阅 | 3.10 |
| 事务性发件箱 | `watermill-sql` + forwarder | 业务数据与消息同事务写入，后台转发 | 3.8、4.7 |
| 延迟消息 | `watermill-sql` 等适配器 | 按时投递，轮询扫描待发送记录 | 4.10 |
| 可观测 | `components/metrics` + 自定义中间件 | 消费量、处理耗时、发布延迟、OTel 链路 | 3.11、4.4 |
| 内存实现 | `pubsub/gochannel` | 单测与本地开发零依赖，**不要用于生产** | 4.5 |
| 测试工具 | `pubsub/gochannel` + `message.TestPublisher` | 无需起 broker，直接断言 handler 输入输出 | 4.5、4.6 |

---

## 3. 核心概念与原理

### 3.1 Message：一条消息只有四样东西

```go
type Message struct {
    UUID     string            // 全局唯一，broker 无关；常被拿去当去重键
    Metadata Metadata          // map[string]string，可 JSON 序列化
    Payload  []byte            // 业务体，JSON / protobuf / 任意字节
    // 未导出：context、ack/nack 通道、是否已 ack 的标记
}
```

- `message.NewMessage(uuid, payload)` 构造，通常 `watermill.NewUUID()` 生成 UUID；
- `msg.Metadata.Set("partition", orderID)` —— Metadata 是**跨 broker 传递**的唯一通道，分区键、租户、追踪 ID 都靠它；
- `msg.Context()` 带取消信号，handler 里应基于它派生超时语境；
- `msg.Ack()` / `msg.Nack()` **手写消费循环时**必须自己调；走 `Router` 时由 Router 根据 handler 返回值代劳，业务里**不要**再调一次。

Metadata 的三个坑：

1. **映射规则由适配器决定**。Kafka 适配器默认把 metadata 序列化进 header；AMQP 映射成 properties；SQL 适配器存在独立列。同名 key 在不同 broker 上的类型与长度限制不同
2. **超长 header 会被 broker 拒绝**。把整个请求体塞进 metadata 是常见错误，payload 才是放数据的地方
3. **中间件之间靠固定 key 协作**（`correlation_id`、`poisonqueue_topic`、`poisonqueue_handler_name`），改名即断链。自定义中间件要沿用这些约定

### 3.2 Publisher / Subscriber：最小公分母语义

```go
type Publisher interface {
    Publish(topic string, messages ...*Message) error
    Close() error
}

type Subscriber interface {
    Subscribe(ctx context.Context, topic string) (<-chan *Message, error)
    Close() error
}
```

`Subscribe` 立即返回一个 channel，适配器内部起 goroutine 拉消息往里塞；**channel 被关闭表示订阅结束**。所以 Router 的模型非常朴素：拿到 channel，`for msg := range ch`。

接口只有三个方法，意味着它只能表达**所有 broker 的交集**：发布、订阅、关闭。事务、精确一次、分区定位、位点提交这些语义一概不在接口里——这是刻意的取舍，也解释了为什么 Watermill 不能替你解决一致性与顺序问题。

同样的接口在不同 broker 上的行为差异巨大：

| 维度 | Kafka | NATS JetStream | RabbitMQ | Redis Streams | SQL |
|---|---|---|---|---|---|
| 负载均衡单位 | consumer group | durable consumer | 竞争消费者 | consumer group | `FOR UPDATE SKIP LOCKED` |
| 进度保存 | `__consumer_offsets` | consumer ack 序列 | broker ack | `last-delivered-id` + PEL | 消费记录表 |
| Nack 后行为 | 不提交 offset，重拉 | 按 `MaxDeliver` 重投 | requeue 或进死信 | 留在 PEL，`XAUTOCLAIM` 认领 | 记录重置为待处理 |
| 顺序保证 | 仅分区内 | 单 subject 内 | 单队列内 | 单 stream 内 | 按 `ORDER BY` |
| 再均衡 | 有，期间可能重复投递 | 无 | 无 | 无 | 无 |
| 语义天花板 | 至少一次 | 至少一次 | 至少一次 | 至少一次 | 至少一次 |

结论：**Watermill 统一的是 API，不是语义**。从 Kafka 换到 Redis Streams，代码不改，但重复投递的形态、积压的观测方式、顺序保证的边界全变了。

### 3.3 Router：执行引擎与 handler 生命周期

`Router` 是 Watermill 的执行引擎。`Run(ctx)` 时会为每个已注册 handler 启动一个 goroutine，循环做五件事：

```text
从 Subscriber channel 取 msg
  → 依次穿过中间件链
  → 调 handler(msg)
  → handler 无错：发布返回的新消息，全部成功后 msg.Ack()
  → handler 报错：msg.Nack()（重投交给 PubSub 决定）
```

由此推出四条硬约束：

1. **一个 handler 串行处理自己的订阅**。handler 阻塞 10 秒，这个订阅（Kafka 上是分到的那些分区）就停 10 秒；提高并行度靠加分区 + 加实例，不是加 goroutine
2. **handler 名称必须全局唯一**，重复注册直接报错
3. **优雅停止由 `Close()` 完成**：停止拉新消息 → 等待在途 handler 结束（上限 `RouterConfig.CloseTimeout`，默认 30s）→ 关闭 Pub/Sub
4. **在途消息可能被重复**：`CloseTimeout` 到期后仍在跑的 handler 会被放弃，上游没 ack，下次启动重投。所以 handler 必须幂等（见 3.4）

注册方式三选一：`AddHandler`（订阅 + 发布，最常用）、`AddNoPublisherHandler`（纯消费者）、`AddConsumerHandler`（只订阅不产出，语义更明确）。`AddHandler` 返回 `*message.Handler`，可挂 handler 级中间件或单独 `Stop()`。

`Running()` 返回一个 channel，**Router 启动完成后关闭**，是「所有订阅就绪」的信号。就绪探针应该等它，而不是等进程 listen 端口——后者会让你以为服务好了，实际还没开始消费。

### 3.4 ack 时机：这就是「至少一次」的全部秘密

Router 只在 handler 返回 `nil` 且下游消息全部发布成功后才 `Ack`。任一环节出错就 `Nack`，而 Nack 在 Kafka 适配器里的含义是「不提交 offset」——进程重启、rebalance、重连之后这条消息会被再投一次。

所以：**Watermill 默认给的是 at-least-once，不是 exactly-once**。官方文档对 Kafka 也是明确写 `ExactlyOnceDelivery: no`。

```text
         ┌────────────── handler 成功 ──► 发布下游全部成功 ──► Ack（提交进度）
消息到达 ─┤
         └────────────── handler 报错 / panic ────────────► Nack（不提交进度）
                                    │
                                    └─► PoisonQueue 落死信（如果配了）
```

三个推论：

1. **handler 必须幂等**。以 `msg.UUID` 建去重表（Redis `SETNX` + TTL 或唯一索引），或用业务幂等写（`INSERT ... ON CONFLICT DO NOTHING`、状态机单向跃迁）
2. **副作用外置**（发短信、扣款）要用「本地状态表 + 唯一约束」兜住，不能靠「应该不会重投」
3. **`middleware.Deduplicator` 只是处理前去重**，默认内存实现只在单实例内有效；多副本必须换 Redis 等共享存储的 `ExpiringKeyRepository`

### 3.5 中间件链：顺序就是语义

中间件签名是 `func(HandlerFunc) HandlerFunc`，`router.AddMiddleware` **先加的在最外层**（包裹后加的）。这决定了组合顺序：

```go
router.AddMiddleware(
    middleware.CorrelationID,          // 最外层：把 correlation_id 复制到产出消息
    poisonQueue,                        // 重试彻底失败后才落死信
    retryMiddleware,                    // 内部重试，耗尽后把 error 抛出
    middleware.Recoverer,               // 最内层：panic 转 error，交给 Retry
)
```

执行时是一个洋葱模型：外层中间件既处理入站，也处理内层返回的结果（包括 error）。所以**位置错了语义就变了**：Recoverer 放外层，panic 变 error 后 Retry 看不到；PoisonQueue 放 Retry 内层，第一次失败就落死信，没有重试机会。

| 中间件 | 作用 | 注意 |
|---|---|---|
| `Recoverer` | 捕获 panic，转成带堆栈的 error | 必须放最内层，否则 panic 直接杀进程 |
| `Retry` | 指数退避重试 handler（cenkalti/backoff） | **阻塞式**，占着 handler goroutine；总预算应小于 broker session timeout |
| `Timeout` | 给 `msg.Context()` 加 deadline | handler 必须尊重 `ctx.Done()`，否则形同虚设 |
| `CorrelationID` | 透传 `correlation_id` 到下游 | 入口用 `middleware.SetCorrelationID` 播种 |
| `PoisonQueue` | 失败消息转发到死信 topic 并附失败原因 | 不配 = 毒消息无限重投；要放在 Retry 外层 |
| `Throttle` | 令牌桶限速，保护下游 | 阻塞排队，不是丢弃 |
| `CircuitBreaker` | 连续失败后快速失败 | 防雪崩，恢复期半开探测 |
| `Deduplicator` | 内容哈希去重 | 默认内存，多实例要共享存储 |

`PoisonQueue` 会往消息 Metadata 写 `reason`、`poisonqueue_topic`、`poisonqueue_handler_name`，消费死信时靠这些字段定位问题、决定是否重放。注意它**不删除原消息**：落死信后原消息仍被 Nack，broker 那边仍可能重投——所以要么配了 PoisonQueue 后让 handler 返回 nil（消息算处理完），要么确保 broker 的死信机制接管。

### 3.6 CQRS 与请求-响应

CQRS 组件把「按类型路由」这件事封装掉：`CommandBus` / `EventBus` 负责发，`CommandProcessor` / `EventProcessor` 基于 Router 负责收并分发到具体 handler。

```go
commandBus.Send(ctx, &IssueInvoice{OrderID: "o-1"})   // 一个命令，期望一个处理者
eventBus.Publish(ctx, &OrderPaid{OrderID: "o-1"})     // 一个事件，N 个订阅者
```

topic 由 `GeneratePublishTopic` / `GenerateSubscribeTopic` 回调决定（一般是 `commands.<Name>`、`events.<Name>`），序列化由 `cqrs.JSONMarshaler{GenerateName: cqrs.StructName}` 负责。

`EventProcessor` 支持 `AddHandlersGroup`，让多个事件 handler 共用一个订阅以保证顺序——否则同一 topic 上的事件会被并行处理。这是「同一聚合根的事件必须按序处理」的标准解法，但代价是这一组 handler 退化成串行。

请求-响应用 `components/requestreply`：请求方 `SendWithReply[T](ctx, backend, cmd)` 阻塞等回复，回复 topic 由 operation ID 关联。官方态度很明确：**默认不推荐**，它把两个服务在时间上耦合起来；只是为了拿返回值，gRPC 更合适。它真正的价值场景是「必须确保命令被处理，同时要把处理结果回给用户」。

### 3.7 发布侧语义：批量、部分失败与顺序

`Publish(topic string, messages ...*Message) error` 接收变参，但**「批量」只是 API 形状，不保证原子性**。不同适配器的实际行为：

| 适配器 | 批量发布实际行为 | 部分失败时 |
|---|---|---|
| Kafka（Sarama） | 逐条写入 producer buffer，按 partition 聚合 | 返回第一个错误，其余可能已发出 |
| NATS | 逐条 publish | 同上 |
| AMQP | 可走 confirm 模式批量确认 | publisher confirm 可定位到具体消息 |
| SQL | 一个事务插入多条 | 回滚，真正原子 |

由此得出两条实战规则：

1. **把「发布下游」当成可能部分成功的操作**。Router 只有在 `Publish` 返回 nil 时才 ack 上游；如果一批 10 条里发了 8 条然后报错，这 8 条已经生效，上游会被重投，于是下游收到重复——这正是 3.4 幂等要求的原因
2. **需要真正原子时用 outbox**（3.8），不要指望 Pub/Sub 接口替你做事务

另一个容易忽略的点是**发布顺序**。同一 Handler 返回 `message.Messages{...}` 时，适配器按切片顺序发送；但跨多个 handler、多个 topic 的事件没有全局顺序保证。设计事件流时，「先发布 A 再发布 B」只能靠消费者的幂等与状态机兜底，不能当成因果顺序。

### 3.8 可靠性拼图：幂等、去重与 Outbox

至少一次投递下，可靠性由三层拼出来，各自解决不同问题：

| 手段 | 解决什么 | 不解决什么 |
|---|---|---|
| **业务幂等** | 同一消息重复处理不产生重复副作用 | 不减少重复投递本身 |
| **Deduplicator 中间件** | 在处理前挡掉短时间内重复的消息 | 单实例内存版不跨进程；窗口有限 |
| **Outbox** | 业务状态变更与「要发消息」这件事原子化 | 不减少 broker 投递次数（仍是至少一次） |

Outbox 的工作方式：

```text
业务事务
  ├─ 写订单表  ─┐
  └─ 写 outbox ─┼─ 同一个 DB transaction，原子提交
                ┘
                     │
                     ▼
后台 forwarder 轮询 outbox 表 → Publish 到 broker → 标记已发送
                     │
                     └─► 崩溃后重扫未发送记录，天然至少一次
```

关键点：

- **forwarder 失败不影响业务提交**：消息留在表里，下次扫描继续发；这换来了「事务原子」但引入了「投递延迟」
- **仍然是至少一次**：publish 成功但标记失败，下次会再发一次。下游仍需幂等
- **`watermill-sql` v1 → v2 表结构不兼容**，升级必须新建表 + 迁移数据，不能原地改

### 3.9 序列化与 schema 演进

`Marshaler` / `Unmarshaler` 接口决定 `Message` 与 broker 原生格式之间怎么转换。默认 `DefaultMarshaler` 直接把 payload 原样发出去、metadata 映射成 header；CQRS 用的是 `JSONMarshaler`。

生产环境建议**自己定义 envelope**，把版本与类型放进 payload：

```go
type Envelope struct {
    SchemaVersion string          `json:"v"`
    EventType     string          `json:"type"`
    OccurredAt    time.Time       `json:"at"`
    Data          json.RawMessage `json:"data"`
}
```

理由：

- **schema 演进可管理**：加字段不改 `v`，删字段/改类型升 `v`；消费者按 `v` 分支处理
- **重放老消息可行**：消息留存几个月后，代码已经改了两版，没有版本号就无法还原语义
- **路由更灵活**：按 `type` 统一订阅一个 topic 再分发，比每个事件类型一个 topic 更好扩容

Protobuf 比 JSON 更小更快，但**可调试性明显下降**（broker 里看到的是二进制）。折中方案是 JSON envelope + protobuf 编码的 `data`，同时保留可读的 type/version。

### 3.10 并行度模型：分区 × 实例 × 分组

Router 的一个 handler 只有一个 goroutine，串行消费。要提高吞吐只有三条路：

| 手段 | 做法 | 代价 |
|---|---|---|
| 加分区 | Kafka topic 从 4 分区扩到 16 | 分区数决定上限；重分区可能影响顺序 |
| 加实例 | 同 consumer group 起 N 个副本 | 消费者数超过分区数会空闲 |
| 拆 handler | 把一个慢 handler 拆成多个 topic + handler | 需要重新设计事件流 |

还有第四条只适用于特定场景：`cqrs.EventProcessor.AddHandlersGroup`，让多个事件 handler 共用一个订阅——它是**牺牲并行换顺序**，不是提速手段。

一个实用判断：**先测单 handler 的处理能力**。如果单实例已经能覆盖峰值，别急着加分区——每加一层并行，就多一处顺序与重复的麻烦。

### 3.11 可观测性模型

Watermill 自己不做追踪，但它的消息模型天然适合串链路：

- `CorrelationID` 中间件把 `correlation_id` 从入站消息复制到所有产出消息，形成跨 topic 的因果链
- `watermill.NewSlogLogger` / `watermill.NewStdLogger` 提供结构化日志接口，可换成自己的 logger
- 自定义中间件可以读 `msg.Metadata` 里的 trace ID，创建 OTel span，并在 handler 结束时结束 span
- `components/metrics` 的 `NewPrometheusMetricsBuilder` 自动给 Router 挂上处理耗时、消费数、发布延迟三类指标

必须自己补的指标（否则排查比直接用 SDK 更痛苦）：

| 指标 | 为什么必须 |
|---|---|
| 每个 handler 的 in-flight 数 | 判断 handler 是否阻塞、CloseTimeout 是否会超时 |
| 死信队列消息数 | 毒消息堆积是最高频故障，且不会自然恢复 |
| handler 处理时长 P99 | 平均值会掩盖长尾；长尾直接触发 rebalance |
| 发布失败率 | Router 发布失败会连带 Nack 上游，是重复投递的源头 |

---

---

## 4. 使用实战

### 4.1 依赖与版本选择

```bash
go get github.com/ThreeDotsLabs/watermill@v1.5.3
go get github.com/ThreeDotsLabs/watermill-kafka/v3   # 按实际 broker 选一个
# go get github.com/ThreeDotsLabs/watermill-nats/v2
# go get github.com/ThreeDotsLabs/watermill-redisstream
# go get github.com/ThreeDotsLabs/watermill-sql/v3
```

版本搭配的三条建议：

- **核心库钉死小版本**（`@v1.5.3`），适配器跟着 broker 客户端的大版本走（`/v3` 对应 Sarama v1.4x）
- **不要混用 v1.4 核心与 v1.5 适配器**，适配器的 module 路径带版本号，混用会在 `go.mod` 里留下两套核心库
- **`watermill-sql` v1 → v2 表结构不兼容**，升级要新建表 + 迁移，不能原地 ALTER

### 4.2 Kafka 订阅 → 处理 → 发布下游（完整可运行）

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log/slog"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/ThreeDotsLabs/watermill"
	"github.com/ThreeDotsLabs/watermill-kafka/v3/pkg/kafka"
	"github.com/ThreeDotsLabs/watermill/message"
	"github.com/ThreeDotsLabs/watermill/message/router/middleware"
	"github.com/ThreeDotsLabs/watermill/message/router/plugin"
)

func main() {
	logger := watermill.NewSlogLogger(slog.Default())

	pub, err := kafka.NewPublisher(kafka.PublisherConfig{
		Brokers:   []string{"localhost:9092"},
		Marshaler: kafka.DefaultMarshaler{},
	}, logger)
	must(err)
	defer pub.Close()

	sub, err := kafka.NewSubscriber(kafka.SubscriberConfig{
		Brokers:         []string{"localhost:9092"},
		Unmarshaler:     kafka.DefaultMarshaler{},
		ConsumerGroup:   "billing-service", // 不设 = 每个实例都消费全量
		NackResendSleep: 500 * time.Millisecond,
	}, logger)
	must(err)
	defer sub.Close()

	router, err := message.NewRouter(message.RouterConfig{
		CloseTimeout: 30 * time.Second, // 等在途 handler 结束的上限
	}, logger)
	must(err)
	router.AddPlugin(plugin.SignalsHandler) // SIGTERM 自动 Close

	poisonQueue, err := middleware.PoisonQueue(pub, "orders.dead_letter")
	must(err)

	router.AddMiddleware(
		middleware.CorrelationID,          // 最外层
		poisonQueue,                        // 重试耗尽后落死信
		middleware.Retry{
			MaxRetries:      3,
			InitialInterval: 200 * time.Millisecond,
			MaxInterval:     5 * time.Second,
			Multiplier:      2,
			Logger:          logger,
		}.Middleware,
		middleware.Recoverer,               // 最内层
	)

	router.AddHandler(
		"order_paid_to_invoice",  // 名称全局唯一
		"orders.paid",            // 订阅
		sub,
		"billing.invoice_issued", // 产出
		pub,
		handleOrderPaid,
	)

	go func() {
		if err := router.Run(context.Background()); err != nil {
			logger.Error("router stopped", err, nil)
		}
	}()
	<-router.Running() // 订阅就绪后才算 ready

	stop := make(chan os.Signal, 1)
	signal.Notify(stop, syscall.SIGINT, syscall.SIGTERM)
	<-stop

	if err := router.Close(); err != nil { // 停拉取 → 等 handler → 关连接
		logger.Error("router close", err, nil)
	}
}

func handleOrderPaid(msg *message.Message) ([]*message.Message, error) {
	ctx, cancel := context.WithTimeout(msg.Context(), 5*time.Second)
	defer cancel()

	var ev struct {
		OrderID string `json:"order_id"`
		Amount  int64  `json:"amount"`
	}
	if err := json.Unmarshal(msg.Payload, &ev); err != nil {
		// 不可恢复错误：重试无意义，交给 PoisonQueue 落死信
		return nil, fmt.Errorf("unmarshal order_paid: %w", err)
	}

	// 幂等：同一 order_id 重复投递只会开一张发票
	if err := issueInvoiceOnce(ctx, ev.OrderID, ev.Amount); err != nil {
		return nil, err // 返回 error = Nack = 稍后重投
	}

	payload, err := json.Marshal(map[string]string{"order_id": ev.OrderID})
	if err != nil {
		return nil, err
	}
	out := message.NewMessage(watermill.NewUUID(), payload)
	// 分区键写进 Metadata：同一订单必须落同一分区，否则下游乱序
	out.Metadata.Set("partition", ev.OrderID)
	return message.Messages{out}, nil
}

func issueInvoiceOnce(ctx context.Context, orderID string, amount int64) error {
	return nil // 用唯一索引 / 幂等 upsert 实现
}

func must(err error) {
	if err != nil {
		panic(err)
	}
}
```

本地用 Redpanda 替代 Kafka，不必装 ZooKeeper 那一套：

```yaml
services:
  kafka:
    image: redpandadata/redpanda:v26.1.7
    command: >
      redpanda start --mode dev-container --smp 1
      --kafka-addr internal://0.0.0.0:9092,external://0.0.0.0:19092
      --advertise-kafka-addr internal://kafka:9092,external://localhost:19092
    ports: ["19092:19092"]
```

### 4.3 CQRS：命令总线 + 处理器

```go
commandBus, err := cqrs.NewCommandBusWithConfig(pub, cqrs.CommandBusConfig{
	GeneratePublishTopic: func(p cqrs.GenerateCommandMessageTopicParams) (string, error) {
		return "commands." + p.CommandName, nil
	},
	Marshaler: cqrs.JSONMarshaler{GenerateName: cqrs.StructName},
	Logger:    logger,
})
must(err)

// 一个命令 → 一个订阅者；SubscriberConstructor 里给每个命令建独立 consumer group
processor, err := cqrs.NewCommandProcessorWithConfig(router, cqrs.CommandProcessorConfig{
	GenerateSubscribeTopic: func(p cqrs.CommandProcessorGenerateSubscribeTopicParams) (string, error) {
		return "commands." + p.CommandName, nil
	},
	SubscriberConstructor: func(p cqrs.CommandProcessorSubscriberConstructorParams) (message.Subscriber, error) {
		return kafka.NewSubscriber(kafka.SubscriberConfig{
			Brokers:       []string{"localhost:9092"},
			ConsumerGroup: "billing-" + p.HandlerName,
		}, logger)
	},
	Marshaler: cqrs.JSONMarshaler{GenerateName: cqrs.StructName},
})
must(err)
must(processor.AddHandlers(cqrs.NewCommandHandler("IssueInvoice", handleIssueInvoice)))

must(commandBus.Send(context.Background(), &IssueInvoice{OrderID: "o-1"}))
```

命令与事件的边界：**命令是「请做这件事」，期望恰好一个处理者；事件是「这件事发生了」，可以有零到 N 个订阅者**。把命令当事件广播，会让两个服务都执行同一个副作用。

### 4.4 指标与链路追踪

```go
registry := prometheus.NewRegistry()
builder := metrics.NewPrometheusMetricsBuilder(registry, "billing", "watermill")
builder.AddPrometheusRouterMetrics(router) // 处理耗时、消费数、发布延迟
http.Handle("/metrics", promhttp.HandlerFor(registry, promhttp.HandlerOpts{}))
```

自动指标之外，自己补一个「记录 in-flight 与慢 handler」的中间件，这是排查 `CloseTimeout` 超时的关键：

```go
func observe(logger *slog.Logger) message.HandlerMiddleware {
	return func(next message.HandlerFunc) message.HandlerFunc {
		return func(msg *message.Message) ([]*message.Message, error) {
			start := time.Now()
			out, err := next(msg)
			if d := time.Since(start); d > 2*time.Second {
				logger.Warn("slow handler",
					"uuid", msg.UUID, "duration", d.String(), "err", err)
			}
			return out, err
		}
	}
}
```

追踪链路的做法：入口用 `middleware.SetCorrelationID` 播种，自定义中间件从 metadata 读 trace ID 创建 OTel span，`CorrelationID` 负责把它复制到下游。这样一条消息跨越三个 topic 后，仍能按同一个 ID 串起来。

### 4.5 单元测试：gochannel + TestPublisher

`pubsub/gochannel` 是进程内实现，不需要 broker。handler 的输入输出可以直接断言：

```go
func TestHandleOrderPaid(t *testing.T) {
	logger := watermill.NewStdLogger(false, false)
	pub := gochannel.NewGoChannel(gochannel.Config{OutputChannelBuffer: 10}, logger)
	defer pub.Close()

	msg := message.NewMessage(watermill.NewUUID(), []byte(`{"order_id":"o-1","amount":100}`))
	out, err := handleOrderPaid(msg)
	if err != nil {
		t.Fatalf("handler: %v", err)
	}
	if len(out) != 1 {
		t.Fatalf("want 1 outgoing message, got %d", len(out))
	}
	if got := out[0].Metadata.Get("partition"); got != "o-1" {
		t.Fatalf("partition = %q, want o-1", got)
	}
}
```

`message.TestPublisher` 更适合断言「Router 是否正确 ack / 发布了什么」，它在测试里记录每次 `Publish` 的 topic 与消息，不需要真的消费端。

> `gochannel` **禁止用于生产**：进程重启即丢，且没有跨进程投递。它的定位就是单测与本地跑通链路。

### 4.6 集成测试：testcontainers 起真 broker

单元测试覆盖 handler 逻辑，集成测试覆盖「中间件顺序 + ack 时机 + 优雅关闭」这类只有真 broker 才暴露的问题：

```go
func TestRouterWithRealKafka(t *testing.T) {
	ctx := context.Background()
	req := testcontainers.ContainerRequest{
		Image:        "redpandadata/redpanda:v26.1.7",
		ExposedPorts: []string{"9092/tcp"},
	}
	container, err := testcontainers.GenericContainer(ctx,
		testcontainers.GenericContainerRequest{ContainerRequest: req, Started: true})
	if err != nil {
		t.Fatal(err)
	}
	defer container.Terminate(ctx)

	// 用映射后的端口构造 Publisher / Subscriber，跑完整 Router
	// 断言：handler 报错时消息会重投、PoisonQueue 能收到死信
}
```

集成测试至少覆盖三条：**handler 返回 error 后消息确实重投**、**毒消息最终进入死信 topic**、**`router.Close()` 会等在途 handler 结束**。这三条在 gochannel 上测不出来。

### 4.7 Outbox：把业务写入与消息发布原子化

如果「订单创建成功但事件没发出去」不可接受，就需要 outbox。核心是**同一个事务写两张表**：

```go
func CreateOrder(ctx context.Context, db *sql.DB, order Order) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	if _, err := tx.ExecContext(ctx,
		"INSERT INTO orders (id, amount) VALUES (?, ?)", order.ID, order.Amount); err != nil {
		return err
	}

	payload, err := json.Marshal(OrderCreated{ID: order.ID, Amount: order.Amount})
	if err != nil {
		return err
	}
	if _, err := tx.ExecContext(ctx,
		"INSERT INTO outbox (id, topic, payload, created_at) VALUES (?, ?, ?, NOW())",
		watermill.NewUUID(), "orders.created", payload); err != nil {
		return err
	}

	return tx.Commit() // 业务与消息原子提交
}
```

后台 forwarder 轮询未发送记录，调用 `Publisher.Publish`，成功后标记。

```text
转发的三种状态：
  未发送 ──Publish 成功──► 已发送
     │
     └──崩溃 / 超时──► 仍是未发送，下次重扫再发（重复投递 → 下游仍需幂等）
```

`watermill-sql` 提供了 forwarder 实现（具体构造参数以所用版本的 API 为准），也可以自己写轮询——逻辑不复杂，但要处理好并发转发时的行锁（`FOR UPDATE SKIP LOCKED`）与扫描间隔。

### 4.8 自定义 Publisher / Subscriber 与中间件

接口只有三个方法，接私有 MQ 的成本很低：

```go
type LogPublisher struct {
	inner message.Publisher
	log   *slog.Logger
}

func (p *LogPublisher) Publish(topic string, msgs ...*message.Message) error {
	p.log.Info("publish", "topic", topic, "count", len(msgs))
	return p.inner.Publish(topic, msgs...)
}

func (p *LogPublisher) Close() error { return p.inner.Close() }
```

自定义中间件要注意两件事：**Metadata 必须完整复制**（否则 `correlation_id`、分区键静默丢失），**`msg.Context()` 要用 `SetContext` 派生**而不是另起 context：

```go
type tenantKey struct{}

func WithTenant(msg *message.Message) ([]*message.Message, error) {
	tenant := msg.Metadata.Get("tenant_id")
	msg.SetContext(context.WithValue(msg.Context(), tenantKey{}, tenant))
	return message.Messages{msg}, nil
}
```

### 4.9 死信治理与重放

死信队列不是「扔进去就完事」，需要有明确的治理流程：

| 环节 | 做法 |
|---|---|
| 分类 | 按 `reason` 与 `poisonqueue_handler_name` 分组，先处理量最大的一类 |
| 修复 | 修 handler / 修数据 / 修 schema，不要直接重放碰运气 |
| 重放 | 用独立工具把死信消息重新 Publish 到原 topic，限速并观察 |
| 闭环 | 重放后确认死信队列不再增长；否则继续定位 |

重放时必须保留原 `msg.UUID`——否则下游的幂等去重失效，会在「修复 + 重放」过程中产生重复副作用。

### 4.10 延迟消息与定时投递

Watermill 核心不提供延迟投递，由适配器补：

- **`watermill-sql`**：写一条带 `publish_at` 的记录，后台按时间扫描到期记录转发。适合秒级到天级的延迟，成本低，但精度取决于扫描间隔
- **RabbitMQ**：利用 `x-delayed-message` 插件或 TTL + 死信交换机
- **Kafka**：无原生延迟，通常另起一个调度服务到点再投递

选择建议：**延迟时间超过几分钟且量不大时用 SQL outbox 方案**，它同时解决了可靠性问题；不要用 `time.Sleep` 或 handler 里的定时器实现延迟——那会长期占着 handler goroutine，直接堵死订阅。

### 4.11 优雅关闭与 K8s 探针

```yaml
# Kubernetes 关键配置
livenessProbe:
  httpGet: { path: /healthz, port: 8080 }
readinessProbe:
  httpGet: { path: /ready, port: 8080 }   # /ready 必须等 <-router.Running()
lifecycle:
  preStop:
    exec:
      command: ["sleep", "5"]            # 等 Endpoint 摘除传播
terminationGracePeriodSeconds: 60        # 必须大于 RouterConfig.CloseTimeout
```

顺序很重要：`preStop sleep` 让 kube-proxy 先把 Pod 从 Service 摘掉，然后 SIGTERM 触发 `router.Close()`，等在途 handler 完成。**`terminationGracePeriodSeconds` 要大于 `CloseTimeout`**，否则 K8s 直接 SIGKILL，在途消息全部重投。

### 4.12 请求-响应：拿返回值但要付出代价

```go
client := requestreply.NewReplyHandler(pub, sub, logger)
defer client.Close()

result, err := requestreply.SendWithReply[InvoiceResult](
	ctx, client, &IssueInvoice{OrderID: "o-1"})
```

适用边界：**命令必须确保被处理，且要把处理结果回给用户**（例如支付结果同步返回）。如果只是「触发后异步处理」，用普通 CommandBus + 查询结果接口，别把两个服务在时间上绑死。

### 4.13 性能调优的四个杠杆

| 杠杆 | 做法 | 预期 |
|---|---|---|
| 补分区 | Kafka 分区 4 → 16，实例数跟着加 | 吞吐近线性提升，但顺序边界缩小 |
| 批量发布 | 一次 `Publish(topic, msgs...)` 发多条 | 减少 RPC 次数；注意部分失败语义 |
| marshaler | 用 protobuf 替代 JSON，或复用 encoder | CPU 与体积下降，可读性下降 |
| metadata 瘦身 | 只放路由与追踪必需字段 | 减少 header 开销与复制成本 |

反过来，**调 goroutine 数通常没用**：Watermill 的并行度由分区数 × 实例数决定，不是由 Router 内部 goroutine 数决定。想靠加 goroutine 提速，说明应该用多个 topic + 多个 handler，而不是改 Router。

---

## 5. 版本演进

| 版本 | 时间 | 变化 |
|---|---|---|
| 1.0 – 1.2 | 2019 – 2022 | 核心定型：`Message` / `Publisher` / `Subscriber` / `Router` 与中间件体系，此后 API 基本未破 |
| 1.3 | 2023 | 新增 `requestreply`（含泛型结果）、`CircuitBreaker`、slog 适配；`watermill-sql` 升 v2 修掉丢消息问题 |
| 1.4.x | 2024 – 2025 | 维护线，v1.4.7（2025-07）为末版；各适配器跟进新 broker 客户端 |
| 1.5.0 / 1.5.1 | 2025-08 / 2025-09 | 进入 1.5 主线，`watermill-kafka/v3` 持续跟进 Sarama v1.4x |
| 1.5.2 | 2026-05 | 文档补齐 `AddConsumerHandler`、SQLite / MySQL 延迟消息；`Retry` 增加 `OnRetriesExhausted` 钩子 |
| 1.5.3 | 2026-08 | forwarder 支持自定义 handler 名；NATS 文档更新（截至 2026-11，最新版本） |

升级建议：`1.4.x → 1.5.x` 是兼容升级，改 `go.mod` 即可；跨大版本主要是适配器的 module 路径（`watermill-kafka/v2` → `/v3` 属于 Sarama 大版本跟进）与 `watermill-sql` v1 → v2 的**表结构不兼容**，后者必须新建表 + 数据迁移，不能原地改。

---

## 6. 常见坑与最佳实践

**消息模型与序列化**

1. **handler 不幂等 + 自动重试 = 重复副作用**。最高频的线上事故：handler 发完短信后进程 OOM，重启后消息重投，客户收到两条。所有副作用都要有幂等键（`msg.UUID` 或业务主键）。
2. **Metadata 丢字段**。自己实现中间件或 Publisher 时忘记复制 `msg.Metadata`，`correlation_id`、`partition` 静默消失。用 `SetContext` 派生 context，用显式循环复制 metadata。
3. **把 payload 塞进 metadata**。header 有长度限制，超长会被 broker 拒绝；payload 才是放数据的地方。
4. **没有 envelope 与版本号**。消息留存几个月后代码已经改了两版，没有 `v` / `type` 就无法还原语义，重放必然出错。
5. **把 Producer 批量当原子**。`Publish(topic, msgs...)` 部分失败时前面的消息已经发出，Router 会 Nack 上游造成重复。要原子就用 outbox。

**消费语义与可靠性**

6. **没配 PoisonQueue，毒消息无限重投**。一条反序列化不了的消息会 Nack → 重投 → 又失败，永远卡在分区头部，后面的消息全部堵死。死信队列不是可选件。
7. **`ConsumerGroup` 忘了设**。Kafka 适配器里为空表示「消费所有分区的全量消息」，多副本部署时每个实例都收到同一份——看着像重复投递，实际是配置错。
8. **Kafka 分区键不设，下游乱序**。`DefaultMarshaler` 不设置 key，同一订单的事件可能被两个消费者并发处理。用 `NewWithPartitioningMarshaler` 或把 key 放 Metadata 再映射。
9. **长任务超过 session timeout**。handler 跑 2 分钟，超过 `session.timeout` / `max.poll.interval` 触发 rebalance，分区被抢走又重投，形成「永远处理不完」的循环。
10. **Retry 阻塞占用 goroutine，且预算过大**。`MaxRetries` 大 + 退避长，等于这个 handler 长时间不可用；总重试时长要明显小于 broker 的 session timeout。
11. **Recoverer 放错位置**。它不是放最外层，而是最内层——否则 panic 变 error 后 Retry 看不到，直接冒泡到 Router。
12. **Middleware 顺序写反**。PoisonQueue 放 Retry 内层，第一次失败就落死信，等于没有重试。记住「先加的在外层」。
13. **Deduplicator 用内存版跑多副本**。每个实例各记各的，去重形同虚设；多副本必须换 Redis 共享 `ExpiringKeyRepository`。
14. **重放死信时换了 UUID**。下游幂等去重失效，修复过程本身制造重复。重放必须保留原 UUID。

**生命周期与运维**

15. **忘记 `defer router.Close()`（或没装 `plugin.SignalsHandler`）**。容器收到 SIGTERM 直接退出，在途消息被 Nack，重启后集中重投，还可能出现「发布了下游但没 ack 上游」的重复。
16. **`CloseTimeout` 大于 K8s 的 `terminationGracePeriodSeconds`**、或没配 `preStop` 等 Endpoint 摘除。前者被 SIGKILL，后者新流量打进来时消费者已经在关闭。
17. **就绪探针只探端口**。进程 listen 了但 Router 还没订阅完成，流量进来直接丢消息。`/ready` 必须等 `<-router.Running()`。
18. **handler 阻塞导致整个分区停摆**。handler 里做 `time.Sleep`、同步 HTTP、大文件解析，Kafka 侧表现为 lag 飙升。慢活拆成独立 topic + 独立消费者。
19. **生产用了 `gochannel`**。内存实现重启即丢，且没有跨进程投递。只适合单测和本地跑通链路。
20. **数据库提交与消息发布不是原子的**。`Publish` 成功、`tx.Commit` 失败，或反过来，都会造成状态不一致。要强一致就用 outbox。
21. **把抽象层当成「屏蔽一切」**。Watermill 不处理 schema 演进、消息大小上限、ACL、保留策略、积压监控；这些仍要按 broker 的规矩来。
22. **只依赖自动指标**。没有 in-flight 数、死信数、处理时长 P99、发布失败率这四项，出问题时的排查成本比直接写 SDK 更高。

---

## 7. 选型对比

| 维度 | 直接用 broker SDK | go-micro / broker | 自研抽象层 | Watermill | Temporal |
|---|---|---|---|---|---|
| 抽象层次 | 无，直接面对协议 | 轻，仅 pub/sub 接口 | 取决于投入 | 中高：消息 + 路由 + 中间件 + CQRS | 高：工作流/活动编排 |
| 换 broker 成本 | 重写消费循环 | 换插件，语义仍自管 | 看设计 | 换适配器构造几行 | 与 broker 无关 |
| 重试 / 死信 | 自己实现 | 基本没有 | 自己实现 | 内置 Retry / PoisonQueue | 内置，按活动重试 |
| ack 控制粒度 | 完全可控 | 弱 | 可控 | 中，Router 托管 | 不适用 |
| 可调试性 | 最好，能看到每条细节 | 中 | 中 | 偏差，需要补日志与追踪 | 好，有可视化历史 |
| 事务性发件箱 | 自己写 | 无 | 自己写 | `watermill-sql` + forwarder | 内置持久化状态 |
| 性能开销 | 基准 | 低 | 低 | 小（多一层函数调用与 metadata 复制） | 大（持久化状态机） |
| 适用场景 | 单 broker、极致性能、特殊协议特性 | 老项目、要极轻 | 平台团队、有长期维护预算 | 多 broker、微服务事件驱动、要 CQRS | 长事务、Saga、需要人工介入的流程 |

**决策路径**：

```text
你要解决的是「消息投递」还是「流程状态」？
├─ 流程跨天、要补偿 / 人工审批 / 可视化历史 → Temporal
└─ 消息投递
   ├─ 单 broker 且要用事务 / 精确一次 / 专有特性 → 直接写 SDK
   ├─ 多 broker 或团队里 MQ 不统一 → Watermill
   ├─ 只要极轻的 pub/sub 接口 → go-micro/broker
   └─ 有平台团队长期维护 → 自研抽象层（否则半年后没人敢改）
```

**Watermill 与 [asynq 篇](../asynq/asynq技术文档与使用手册.md) 的分工**：asynq 是「Redis 上的任务队列」，带调度、优先级、重试、Web UI；Watermill 是「跨 broker 的消息抽象」，不带调度与可视化。**需要延时任务与任务管理后台 → asynq；需要事件驱动拓扑与跨 broker → Watermill**。

**与 [Kafka 篇](../kafka/kafka-guide.md)、[NATS 篇](../nats/nats-guide.md) 的关系**：它们是 broker 本身， Watermill 是客户端抽象。生产上常见组合是「Watermill 写业务逻辑 + 直接读 broker 的原生指标排查积压」——不冲突，反而是合理分工。

一句话：**Watermill 买的是「消费循环 + 重试 + 死信 + 优雅关闭 + CQRS」这套骨架的标准实现，代价是失去对 broker 细节的直接掌控**。骨架值钱就上，细节值钱就别上。
