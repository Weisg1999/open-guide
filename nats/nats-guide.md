# NATS 与 JetStream 技术介绍与使用指南

> 云原生时代的轻量级消息系统：单二进制、Subject 寻址、核心即双向消息总线，JetStream 补齐持久化。
> 仓库：<https://github.com/nats-io/nats-server>　|　当前主线：v2.15.3（2026-11-11；v2.11 为 2025-03-19，2.13 未发布）

---

## 1. 项目简介

NATS 诞生于 2010 年，2018 年进入 CNCF。核心设计是**极简文本协议 + Subject 寻址 + 单二进制**：服务端约十几 MB、无外部依赖，Core NATS 负责低延迟总线，JetStream 自 2.2 起内置，补齐持久化、重放与副本。

### 1.1 功能总览

- **Core pub/sub**：发布者按 Subject 广播，在线订阅者各得一份；适合事件通知、缓存失效、遥测扇出。边界：无持久化、无 ack，订阅者离线期间的消息不保留。
- **队列组与请求响应**：同名队列组内单成员消费，天然做 worker 水平扩展；`Request` 借助 `_INBOX` 临时主题完成 RPC。边界：队列组只保证“组内至少一个成员收到”，不保证顺序与恰好一次。
- **JetStream 持久化**：Stream 按 Subject 落盘，Consumer 记录游标并支持 ack/重投；`R1/R3` 副本、回放、去重、TTL 齐全。边界：不是数据库，不提供跨 Stream 事务与任意查询。
- **KV / Object Store**：二者都是预配置 Stream 的封装，KV 存小值并带 revision，Object Store 分片存大对象。边界：KV 面向小值；Object Store 不是 S3 替代品，缺少生命周期、桶策略与无限容量。

### 1.2 与 Kafka / RabbitMQ / Redis Streams / Pulsar 的坐标

| 系统 | 核心模型 | 交付语义 | 强项 | 主要边界 |
|---|---|---|---|---|
| NATS Core | Subject pub/sub + 队列组 | at-most-once | 亚毫秒级、零运维、原生 RPC | 无持久化 |
| NATS JetStream | Stream + Consumer | at-least-once；发布去重逼近 exactly-once | 轻量持久化、KV/Object Store 同栈 | 超大吞吐与流处理生态弱于 Kafka |
| Kafka | 分区日志 + consumer group | at-least-once / 事务 exactly-once | 超高吞吐、生态、流处理 | 运维重，RPC 与低延迟不擅长 |
| RabbitMQ | Exchange/Queue + ack | at-least-once | 路由灵活、管理界面成熟 | 大吞吐与云原生弹性一般 |
| Redis Streams | Stream + consumer group | at-least-once | 复用 Redis、部署简单 | 持久化与副本语义受 Redis 约束 |
| Pulsar | Topic + 分层存储 + subscription | at-least-once / exactly-once | 存算分离、多租户、队列+流统一 | 组件多、运维复杂 |

坐标结论：内网总线、RPC、轻量持久化选 NATS；超大规模数据管道与流处理选 Kafka；需要存算分离与多租户分层存储评估 Pulsar。

### 1.3 启动与最小验证

```bash
# 单节点，开启 JetStream 与监控端口
nats-server -js -m 8222
# 安装 CLI 后确认账户与 JetStream 状态
nats account info
nats server report jetstream   # 需系统账户
```

```bash
# 终端 A：订阅
nats sub 'demo.>'
# 终端 B：发布，终端 A 应立即打印
nats pub demo.hello 'hello'
# JetStream 连通性自检
nats stream add DEMO --subjects 'demo.>' --storage file --replicas 1 --defaults
nats pub demo.persist 'durable'
nats stream info DEMO
nats stream get DEMO 1
```

判定：`nats stream info` 的 Messages ≥ 1 且 `nats stream get` 能取回 payload，说明 JetStream 可用；`nats account info` 出现 `JetStream Account Information` 说明当前账户已启用 JetStream。

---

## 2. 核心概念

### 2.1 Subject：消息的地址

```text
orders.new          精确匹配
orders.*            * 匹配一个 token：orders.new / orders.paid，不匹配 orders.eu.new
orders.>            > 匹配一个或多个尾部 token：orders.eu.new 也匹配
```

- Subject 以 `.` 分隔 token，大小写敏感，禁止空白；`*`、`>` 只能作为完整 token，`>` 只能在末尾；命名建议 `<domain>.<entity>.<action>`，控制在约 16 个 token、256 字符以内。
- 保留前缀：`$SYS` 系统事件、`$JS` JetStream API、`$KV` KV、`$O` Object Store、`$SRV` 服务 API、`_INBOX` 请求响应收件箱；业务 subject 不要以这些开头。
- 基数成本：发布侧的新 subject 近乎免费，官方口径可承载数百万唯一 subject；真正的内存成本在**订阅表、Stream 过滤器与 Consumer 过滤器**，不是消息 subject 本身。

### 2.2 Core NATS 三种通信模式

```text
① 发布订阅              ② 队列组                  ③ 请求-响应
pub → sub A/B/C         pub → group: A 或 B       requester → service
                        同名组内仅一个成员          reply 走 _INBOX.<nuid>
```

- 发布订阅：所有匹配订阅者各得一份，广播语义；无订阅者时消息被直接丢弃。交付语义是 at-most-once，订阅者断线期间消息不保留，可靠性需求一律走 JetStream。
- 队列组：`QueueSubscribe(subject, "workers", cb)`，同名组内随机选一个成员；成员可跨服务器，分布近似公平，**不支持权重与严格顺序**。
- 请求响应：`nc.Request(subject, data, timeout)` 自动创建 `_INBOX` 订阅，服务端用 `msg.Respond()` 回复；无订阅者时支持 headers 的服务端立即返回 no responders，Go 侧用 `errors.Is(err, nats.ErrNoResponders)` 判定，避免等满超时。

### 2.3 JetStream：流与消费者

```text
Stream ORDERS（subjects: orders.>）
  seq 1   seq 2   seq 3   seq 4 ...
    ▲
    ├── Consumer billing（filter orders.paid，durable，explicit ack）
    └── Consumer audit  （filter orders.>，durable，ack all）
```

- Stream：持久化日志，按 subject 通配符收录；一条流可覆盖多个 subject，容量由 `MaxMsgs/MaxBytes/MaxAge` 与保留策略共同约束。Stream 内全局递增 `stream_seq`，Consumer 另有 `consumer_seq`，排查 lag 要看 `stream_seq`。
- Consumer：服务端游标，记录投递位置与 ack 状态；`Durable` 名称让游标跨客户端重启保留。
- 交付方式：Push 由服务端推，适合单订阅者与旧代码；Pull 由客户端拉，背压可控，生产默认。
- ack 与重投：`AckExplicitPolicy` 逐条确认；未在 `AckWait` 内确认会重投，超过 `MaxDeliver` 停止并发布 advisory。去重与 exactly-once 边界见 3.4，不要把“服务端去重”等同于“端到端只处理一次”。

### 2.4 Retention：三种保留策略

| 策略 | 删除时机 | 与 consumer ack 的关系 | 典型场景 |
|---|---|---|---|
| `Limits` | 达到 `MaxMsgs/MaxBytes/MaxAge` 任一上限 | 不依赖 ack，ack 只推进游标 | 事件日志、回放、审计 |
| `Interest` | 所有匹配过滤器的 consumer 都 ack 后 | 强依赖 ack；无匹配 consumer 的消息会被立即删除 | 只保留仍被消费的数据 |
| `WorkQueue` | 任一 consumer ack 即删除 | 一条消息只被一个 consumer 处理；consumer 过滤器必须不重叠 | 任务队列、命令分发 |

- `Discard Old`（默认）到上限删最旧消息，`Discard New` 到上限拒绝新消息；`MaxMsgsPerSubject=1` 可做 last-value 缓存，再加 `DiscardNewPerSubject` 才变成“存在即拒绝”的插入语义。
- `WorkQueue` 下多个 consumer 的 `FilterSubject` 必须互斥，否则创建失败；`Interest` 下没有 consumer 的消息不会长期保留，先建 consumer 再发布，避免“发完即删”。
- 保留策略与 `MaxAge` 可叠加：即使 `Interest/WorkQueue` 已满足删除条件，`MaxAge` 仍会兜底清理。

### 2.5 JetStream 之上的高层 API

- **KV**：bucket 对应 Stream `KV_<bucket>`，key 映射到 `$KV.<bucket>.<key>`；写入即追加一条消息，读取取该 subject 最新值。revision 为 bucket 级单调递增，不按 key 连续，`Update(key, value, revision)` 做 CAS，冲突返回 `ErrKeyRevisionMismatch`。
- **history**：`KeyValueConfig.History` 默认 1，上限 64；TTL 分两层，bucket 级 `TTL` 映射为 Stream `MaxAge`，per-key TTL 需 2.11+ 且只能在 `Create` 时设置。
- **watch**：`Watch` 底层是 ordered consumer，先发每个 key 的当前值，再发增量；初始快照结束会发送一个 `nil` 条目。
- **Object Store**：bucket 对应 Stream `OBJ_<bucket>`，chunk subject 为 `$O.<bucket>.C.>`，元数据为 `$O.<bucket>.M.>`；默认 chunk 128 KiB，SHA-256 校验。
- 二者都不是独立存储引擎：副本、保留、限流、监控全部复用 JetStream，能力边界也继承 JetStream。

### 2.6 集群与超大集群

| 拓扑 | 规模 | 作用 | 关键配置 |
|---|---|---|---|
| 单节点 | 1 | 开发、边缘、无 HA 场景 | `jetstream { store_dir }` |
| Cluster | 3/5 | 同域内 Raft 复制与水平扩展 | `cluster { name, listen, routes }` |
| Supercluster | 多 Cluster | 跨地域联邦，客户端就近接入 | `gateway { name, gateways }` |
| Leaf Node | 大量边缘 | 单向出站桥接，穿透防火墙 | `leafnodes { remotes: [{ urls }] }` |

- 端口约定：客户端 `4222`、集群路由 `6222`、网关 `7222`、Leaf `7422`、监控 `8222`。Cluster 用 3 或 5 个 JetStream 节点，quorum = 多数派，R3 容忍 1 节点故障，R5 容忍 2。
- Gateway 连接两个都能主动拨号的集群；Leaf 只要求边缘能出站，适合工厂、门店、IoT。Leaf 运行独立 JetStream 时必须设置 `jetstream { domain }`，否则会并入 Hub 的 JetStream 域。
- 跨地域不要用 stretch cluster 硬扛 Raft 延迟；优先 gateway + 本地 R3 + mirror/source。

### 2.7 Ack 语义与重投递控制

| ack 策略 | 语义 | 适用 |
|---|---|---|
| `AckExplicit` | 每条消息单独 ack/nak/term | 生产默认，at-least-once |
| `AckAll` | ack 某条即确认其之前全部 | 批量顺序处理，减少 ack 流量 |
| `AckNone` | 不确认，投递即视为完成 | 可丢、只读回放 |
| `AckFlowControl` | 持久化后按流控确认，2.14+ | WorkQueue/Interest 的 mirror/source 内部使用 |

- `AckWait` 默认 30s，超时未 ack 触发重投；`BackOff` 为每次重投设置独立等待，设置后覆盖 `AckWait`。`MaxDeliver` 默认 -1（无限），生产必须设上限，否则毒消息会无限循环。
- `MaxAckPending` 默认 1000，限制单 consumer 未 ack 的消息数；调小形成背压，调大提高吞吐但扩大重复处理窗口。`Nak()` 立即重投，`NakWithDelay(d)` 延迟重投，`Term()` 终止投递并触发 terminated advisory，`InProgress()` 重置 ack 计时。
- `AckSync()` 等待服务端确认 ack 落盘，成本更高；普通 `Ack()` 是异步的。
- 组合建议：`AckExplicit + AckWait 30s + MaxDeliver 5 + BackOff [1s,5s,30s,2m,10m] + MaxAckPending 100~1000`。

### 2.8 消费者形态全谱

| 形态 | 游标 | 适用 | 注意 |
|---|---|---|---|
| Ephemeral Pull | 不保留 | 临时批处理、调试 | 断线即丢进度 |
| Durable Pull | 保留 | 生产 worker、批量拉取 | 推荐默认 |
| Push | 保留/临时 | 单订阅者、低延迟推送 | 背压弱，易慢消费者 |
| Ordered | 临时 | 单写者顺序回放 | 自动重建，不能多实例并行 |
| Priority Group | 保留 | 主备/就近故障转移 | `overflow`/`pinned_client` 需显式 ack；`prioritized` 不需要 |

- `MaxAckPending` 是 pull 侧背压核心：达到上限后服务端不再投递，直到有 ack 释放额度；`MaxWaiting` 限制并发 pull 请求数，默认 512。
- `InactiveThreshold` 控制 ephemeral consumer 的回收时间，durable 不因客户端离线删除；Push 的 `FlowControl` 与 `IdleHeartbeat` 用于大回放防冲垮客户端，新系统优先 pull。
- 多实例共享同一 durable consumer 即竞争消费；需要广播则每个实例独立 consumer 或独立 durable。

### 2.9 账户、鉴权与多租户

- Account 是隔离边界：subject 空间、JetStream 配额、连接数、导入导出都按账户隔离；User 只是账户内凭据。默认全局账户 `$G` 适合单机试用，生产显式建账户，并为每个账户单独开 `jetstream: enabled`。
- 凭据形态：user/password、token、NKey（公钥 + 私钥签名 nonce）、JWT（Operator/Account/User 三层，配 `nsc` 或 `nats auth`）；subject 级权限用 `permissions.publish/subscribe` 的 `allow/deny`，deny 优先。
- 系统账户 `$SYS` 承载服务端事件、监控查询与运维 API，业务账户不应能订阅 `$SYS.>`。
- 跨账户通信只允许显式 `exports/imports`：stream 导出对应单向订阅，service 导出对应请求响应。

```conf
system_account: SYS
accounts {
  ORDERS {
    jetstream: enabled
    users: [
      {
        user: order-svc
        password: "change-me"
        permissions: {
          publish:   { allow: ["orders.>"], deny: ["orders.admin.>"] }
          subscribe: { allow: ["orders.>", "_INBOX.>"] }
        }
      }
    ]
  }
  SYS {
    users: [ { user: sys-admin, password: "change-me" } ]
  }
}
```

### 2.10 安全：TLS、mTLS 与部署暴露面

```conf
tls {
  cert_file: "/etc/nats/server.pem"
  key_file:  "/etc/nats/server-key.pem"
  ca_file:   "/etc/nats/ca.pem"
  verify_and_map: true   # 要求并校验客户端证书，映射为 NATS 用户
  timeout: 2
}
```

- 只配 `cert_file/key_file/ca_file` 是“加密 + 客户端验证服务端”，不要求客户端证书；`verify: true` 强制客户端证书，`verify_and_map: true` 进一步把证书 SAN/subject 映射为用户。Cluster route 与 Gateway 始终双向 TLS，同一张证书既要 `serverAuth` 也要 `clientAuth`。
- Leaf 的 `handshake_first: true` 在协议首字节前完成 TLS，适合严格防火墙，迁移期可用 `"auto"` 兼容旧客户端。证书轮换不会自动生效：替换文件后需 `nats-server --signal reload`，已有连接继续用旧证书。
- 暴露面：`4222` 无鉴权即等于开放 pub/sub 与 JetStream API；`8222` 默认无鉴权，`/connz` 会泄露用户名、subject 与流量。生产只监听内网或加 TLS/反向代理。
- 最小权限：业务用户只允许必要的 publish/subscribe；运维 API 只给 `$SYS` 账户；禁用匿名连接。

### 2.11 可观测性：端点、事件与追踪

| 端点 | 内容 | 常用参数 |
|---|---|---|
| `/varz` | 进程、连接数、消息计数、`slow_consumers` | 无 |
| `/connz` | 客户端连接、RTT、订阅、账户/用户 | `acc`、`subs`、`auth`、`sort`、`limit` |
| `/routez` | 集群路由与 RTT | 无 |
| `/jsz` | Stream/Consumer 状态、lag、leader | `acc`、`streams`、`consumers` |
| `/healthz` | 健康布尔值 | `js-enabled-only`、`js-server-only` |

- `/varz` 的 `connections` 是当前连接，`total_connections` 是累计值；告警用前者，排查重连风暴看两者差值。`$SYS` 事件包括 `$SYS.ACCOUNT.<account>.CONNECT`、`.DISCONNECT`、`$SYS.SERVER.<id>.CLIENT.AUTH.ERR`，需系统账户订阅。
- JetStream advisory：`$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>`、`MSG_TERMINATED`、`STREAM.QUORUM_LOST` 等，适合驱动 DLQ 与告警。
- Prometheus：`nats-server -m 8222` 只提供 JSON，指标需 `prometheus-nats-exporter` 抓取后暴露 `/metrics`，默认 `7777`；2.11+ 可用 `Nats-Trace-Dest` 开启消息级追踪，`Nats-Trace-Only: true` 只追踪不投递。
- 关键告警：`slow_consumers`、consumer lag、`/healthz` 503、JetStream 磁盘使用率、Raft quorum lost、max-deliveries advisory 速率。

---

## 3. 原理速览

### 3.1 协议与连接生命周期

```text
S: INFO {"server_id":"N...","version":"2.15.0","max_payload":1048576,"proto":1}\r\n
C: CONNECT {"verbose":false,"pedantic":false,"lang":"go","version":"1.44.0","headers":true}\r\n
C: PING\r\n
S: PONG\r\n
C: SUB orders.new 1\r\n
C: PUB orders.new 5\r\nhello\r\n
S: MSG orders.new 1 5\r\nhello\r\n
C: HPUB orders.new 18 23\r\nNATS/1.0\r\nX: y\r\n\r\nhello\r\n
S: -ERR 'Authorization Violation'\r\n
```

- 协议是文本行 + 长度前缀 payload；`HPUB/HMSG` 携带 headers，`#header bytes` 与 `#total bytes` 都必须精确，否则 `-ERR Parser Error`。
- `INFO` 可在连接期间异步重发，用于下发拓扑变化与 `connect_urls`；`PING/PONG` 是双向保活，服务端默认 `ping_interval 2m`、`ping_max 2`，无流量且连续失联即断链。
- `Flush()` 等待写缓冲清空并收到 PONG，`RTT()` 返回最近一次往返时延；重连由 `MaxReconnects`、`ReconnectWait`、`ReconnectJitter` 控制退避，`DisconnectErrHandler`/`ReconnectHandler` 做状态切换。
- `Drain()` 先退订、处理在途消息、flush 再关闭；`Close()` 立即断开。生产关停用 `Drain()`。

### 3.2 路由与兴趣传播

- Core NATS 是 interest-driven：订阅兴趣在服务器间传播，只有存在下游订阅的 subject 才转发。每个服务器维护订阅表（subject trie + queue group），通配符订阅用 trie 匹配，发布路径只走命中分支。
- Cluster 内 route 全互联；消息从入口服务器转到有订阅的服务器，跨 route 复制次数取决于兴趣分布，不取决于节点总数。
- Queue group 跨服务器时仍是全局选一个成员；入口服务器按兴趣与路由选择转发目标，组越大单成员概率越低。
- Gateway 只在两个 supercluster 都有兴趣时转发，按兴趣摘要聚合，避免全量泛洪；Leaf 只传有跨链路兴趣的 subject，本地发布、本地消费不出链路。

### 3.3 JetStream 的存储与复制

- filestore：每个 Stream 一个目录，消息按块顺序写（`.blk`），索引与元数据在 `index.db`；写入先追加块，再更新索引。每个 Stream 是一个 Raft 组，集群另有 meta 组管理元数据与放置，leader 处理写入，follower 复制日志。
- R1：leader 写本地 filestore 后即 ack，延迟最低，节点故障即丢数据。R3：leader 追加本地日志 → 复制到 follower → 多数派持久化后提交 → 返回 PubAck，客户端多等一次网络往返，容忍 1 节点故障。
- `sync: always` 每次写入强制 fsync，断电也不丢已 ack 数据，但吞吐显著下降；默认依赖周期 fsync 与副本兜底。
- 2.12 起复制流异步刷盘，但 Raft WAL 仍在提交前同步写；2.11 起删除提案也走 Raft，避免副本删除顺序不一致。
- 读路径：普通 consumer 从 leader 读；`AllowDirect` 允许任意副本响应直读，降低 leader 压力但可能读到略旧数据。

### 3.4 去重与 exactly-once 的边界

- 发布去重：消息带 `Nats-Msg-Id`，服务端在 `duplicate_window`（默认 2m）内只存第一条，重复发布返回同一 PubAck 但不重复落盘。
- 期望条件：`Nats-Expected-Stream`、`Nats-Expected-Last-Sequence`、`Nats-Expected-Last-Subject-Sequence`、`Nats-Expected-Last-Msg-Id`；不满足即拒绝，Go 对应 `WithExpectStream`、`WithExpectLastSequence`、`WithExpectLastSequenceForSubject`、`WithExpectLastMsgID`。
- 重复窗口是时间边界：超窗重发会再次落盘，重试必须复用同一个 `Msg-Id`；消费侧 exactly-once 需要“处理 + ack”原子化，NATS 不提供跨业务库事务，通用做法是消费侧幂等表（见 4.9）。
- 结论：JetStream 能保证“发布不重复落盘”和“至少一次投递”；端到端 exactly-once 由业务幂等闭合。

---

## 4. 使用实战（Go）

### 4.1 Core NATS：pub/sub、队列组、请求响应

```go
nc, err := nats.Connect(nats.DefaultURL,
    nats.MaxReconnects(-1),
    nats.ReconnectWait(2*time.Second),
)
if err != nil { log.Fatal(err) }
defer nc.Drain()
// 广播
nc.Subscribe("orders.*", func(m *nats.Msg) {
    log.Printf("event %s: %s", m.Subject, m.Data)
})
// 队列组：同名组内只有一个 worker 收到
nc.QueueSubscribe("jobs.email", "email-workers", func(m *nats.Msg) {
    defer m.Respond([]byte(`{"ok":true}`))
    // process...
})
// 请求响应，2s 超时
_, err = nc.Request("user.get", []byte(`{"id":42}`), 2*time.Second)
if errors.Is(err, nats.ErrNoResponders) {
    // 服务未注册，快速降级
}
```

### 4.2 JetStream：发布与流管理

```go
js, err := jetstream.New(nc)
if err != nil { log.Fatal(err) }
ctx := context.Background()
_, err = js.CreateOrUpdateStream(ctx, jetstream.StreamConfig{
    Name:        "ORDERS",
    Subjects:    []string{"orders.>"},
    Storage:     jetstream.FileStorage,
    Replicas:    3,
    Retention:   jetstream.LimitsPolicy,
    MaxAge:      72 * time.Hour,
    Duplicates:  2 * time.Minute,
    AllowMsgTTL: true, // 允许 per-message TTL
})
if err != nil { log.Fatal(err) }
ack, err := js.Publish(ctx, "orders.paid", []byte(`{"id":1}`),
    jetstream.WithMsgID("order-1"),
    jetstream.WithMsgTTL(10*time.Minute),
)
log.Printf("stream=%s seq=%d duplicate=%v", ack.Stream, ack.Sequence, ack.Duplicate)
```

### 4.3 JetStream：持久消费者（生产范式）

```go
cons, err := js.CreateOrUpdateConsumer(ctx, "ORDERS", jetstream.ConsumerConfig{
    Durable:       "billing",
    FilterSubject: "orders.paid",
    AckPolicy:     jetstream.AckExplicitPolicy,
    AckWait:       30 * time.Second,
    MaxDeliver:    5,
    MaxAckPending: 500,
    BackOff:       []time.Duration{time.Second, 5 * time.Second, 30 * time.Second},
})
if err != nil { log.Fatal(err) }
cc, err := cons.Consume(func(msg jetstream.Msg) {
    if err := process(msg.Data()); err != nil {
        msg.NakWithDelay(5 * time.Second)
        return
    }
    msg.Ack()
}, jetstream.PullMaxMessages(20))
if err != nil { log.Fatal(err) }
defer cc.Stop()
```

### 4.4 KV：一行配置中心

```go
kv, err := js.CreateOrUpdateKeyValue(ctx, jetstream.KeyValueConfig{
    Bucket:  "app-config",
    History: 5,
    TTL:     time.Hour,
})
if err != nil { log.Fatal(err) }
if _, err := kv.Put(ctx, "db.host", []byte("mysql-1")); err != nil { log.Fatal(err) }
entry, err := kv.Get(ctx, "db.host")
log.Printf("value=%s revision=%d", entry.Value(), entry.Revision())
```

### 4.5 CLI 常用命令

```bash
nats pub orders.new '{"id":1}'
nats sub 'orders.>'
nats request user.get '{"id":42}'
nats stream add ORDERS --subjects 'orders.>' --storage file --replicas 3 --max-age 72h
nats stream ls
nats stream info ORDERS
nats stream report
nats consumer add ORDERS billing --filter orders.paid --ack explicit --pull --deliver all
nats consumer report ORDERS
nats consumer next ORDERS billing --count 10 --ack
nats account info
nats server list
nats server report jetstream
nats stream get ORDERS 1
nats stream view ORDERS
```

### 4.6 发布确认与失败重试

```go
const batch = 1000
futures := make([]jetstream.PubAckFuture, 0, batch)
for i := 0; i < batch; i++ {
    f, err := js.PublishAsync("orders.paid", payload(i),
        jetstream.WithMsgID(fmt.Sprintf("order-%d", i)),
    )
    if err != nil { log.Fatal(err) }
    futures = append(futures, f)
}
for _, f := range futures {
    select {
    case ack := <-f.Ok():
        _ = ack
    case err := <-f.Err():
        // 记录失败，按同一 Msg-Id 重发
        log.Printf("publish failed: %v", err)
    case <-time.After(5 * time.Second):
        // 超时同样按同一 Msg-Id 重发
    }
}
<-js.PublishAsyncComplete()
```

- 异步发布提高吞吐，但必须在关停前等待 `PublishAsyncComplete()`，否则缓冲区中的消息会丢；`WithPublishAsyncMaxPending` 限制在途确认数，防止内存无限增长。
- 重发必须复用同一个 `Msg-Id`，否则去重窗口无法识别为同一条；超窗后重发会再次落盘。

### 4.7 死信队列与重放

```go
// 1) 把 max-deliveries advisory 捕获进 DLQ 流
_, _ = js.CreateOrUpdateStream(ctx, jetstream.StreamConfig{
    Name:     "DLQ",
    Subjects: []string{"$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.>", "dlq.orders"},
    Storage:  jetstream.FileStorage,
    Replicas: 3,
})
// 2) 消费 advisory，按 stream_seq 取回原消息并转投
dlq, _ := js.CreateOrUpdateConsumer(ctx, "DLQ", jetstream.ConsumerConfig{
    Durable:       "dlq-router",
    FilterSubject: "$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.>",
    AckPolicy:     jetstream.AckExplicitPolicy,
})
_, _ = dlq.Consume(func(msg jetstream.Msg) {
    var adv struct {
        Stream    string `json:"stream"`
        StreamSeq uint64 `json:"stream_seq"`
    }
    if err := json.Unmarshal(msg.Data(), &adv); err != nil {
        msg.Term()
        return
    }
    src, err := js.Stream(ctx, adv.Stream)
    if err != nil { msg.Nak(); return }
    raw, err := src.GetMsg(ctx, adv.StreamSeq)
    if err != nil { msg.Nak(); return }
    if _, err := js.Publish(ctx, "dlq.orders", raw.Data); err != nil {
        msg.Nak(); return
    }
    msg.Ack()
})
```

```bash
# 全量恢复（同集群/同账户）
nats stream restore ./orders-backup
# 单条查看：取回 JSON 后按原 subject 重新发布
nats stream get ORDERS 42 --json
```

- `MaxDeliver` 超限后原消息仍在流中（WorkQueue/Interest 可能已被删除）；需要保留原文时给源流加 mirror 或缩短保留窗口。
- advisory 是 Core 发布，订阅者离线会漏，生产先把 advisory 收进 DLQ 流再用 durable consumer 处理；重放前先修消费者代码，否则同一毒消息会再次进入 DLQ。

### 4.8 有序消费与单写者

```go
// ordered consumer：单写者顺序回放，自动重建，不保留游标
oc, err := js.OrderedConsumer(ctx, "ORDERS", jetstream.OrderedConsumerConfig{
    FilterSubjects: []string{"orders.>"},
    DeliverPolicy:  jetstream.DeliverAllPolicy,
})
if err != nil { log.Fatal(err) }
cc, err := oc.Consume(func(msg jetstream.Msg) {
    // 单线程处理，严禁并发
    handle(msg.Data())
})
if err != nil { log.Fatal(err) }
defer cc.Stop()
```

- ordered consumer 是 ephemeral + 自动 ack，适合回放、索引构建、单写者状态机；进程重启后从指定位置重建。
- 需要断点续跑时用 durable + `MaxAckPending=1`，代价是吞吐降到单条串行；多实例并行必须按 key 分区（`orders.<shard>.>`），每个 shard 一个单写者。
- 不要对 ordered consumer 做 `Ack`/`Nak`；它不走显式 ack 语义。

### 4.9 消费侧幂等

```go
// 去重表：key = 业务幂等键；Create 成功才处理，失败释放
dedup, err := js.CreateOrUpdateKeyValue(ctx, jetstream.KeyValueConfig{
    Bucket: "dedup",
    TTL:    24 * time.Hour,
})
if err != nil { log.Fatal(err) }
handleOnce := func(key string, fn func() error) error {
    if _, err := dedup.Create(ctx, key, []byte("processing")); err != nil {
        if errors.Is(err, jetstream.ErrKeyExists) {
            return nil // 已处理或处理中，直接跳过
        }
        return err
    }
    if err := fn(); err != nil {
        _ = dedup.Delete(ctx, key) // 失败释放，允许重试
        return err
    }
    _, err = dedup.Put(ctx, key, []byte("done"))
    return err
}
// revision CAS：读-改-写冲突时重读重试
casTouch := func(key string) error {
    for i := 0; i < 3; i++ {
        e, err := dedup.Get(ctx, key)
        if err != nil { return err }
        if _, err := dedup.Update(ctx, key, append(e.Value(), '!'), e.Revision()); err == nil {
            return nil
        } else if !errors.Is(err, jetstream.ErrKeyRevisionMismatch) {
            return err
        }
    }
    return errors.New("revision conflict")
}
```

- 去重键用业务主键（订单号、消息 ID），不要用随机 UUID；TTL 要覆盖最大重投窗口。
- `Create` 后崩溃会留下 `processing` 标记，直到 TTL 过期；对长事务要加心跳或缩短 TTL。幂等表本身也是 KV，高频场景改用业务库唯一索引更稳。

### 4.10 请求-响应做微服务

```go
// 服务端：队列组 + 统一错误载荷
sub, err := nc.QueueSubscribe("svc.user.get", "user-svc", func(m *nats.Msg) {
    var req struct{ ID int `json:"id"` }
    if err := json.Unmarshal(m.Data, &req); err != nil {
        m.Respond(errorPayload("bad_request", err))
        return
    }
    user, err := repo.Get(req.ID)
    if err != nil {
        m.Respond(errorPayload("not_found", err))
        return
    }
    m.Respond(mustJSON(user))
})
if err != nil { log.Fatal(err) }
defer sub.Drain()
// 客户端：超时 + no responders 降级
_, err = nc.Request("svc.user.get", body, 800*time.Millisecond)
switch {
case errors.Is(err, nats.ErrNoResponders):
    return cachedUser(id) // 服务未注册，走本地缓存
case err != nil:
    return err
}
```

- 错误载荷统一 `{"code":"...","message":"..."}`，HTTP/gRPC 网关可直接映射状态码；不同版本用不同 subject 后缀（`svc.user.get.v2`）灰度。
- 超时预算要小于上游超时；重试只在幂等接口上做，并带退避与抖动。
- no responders 是“服务不存在”而不是“处理失败”，应快速失败并触发降级或告警。

### 4.11 KV 进阶：CAS、history 与 watch

```go
// CAS 更新：失败即重读重试
func bump(ctx context.Context, kv jetstream.KeyValue, key string) error {
    for i := 0; i < 5; i++ {
        e, err := kv.Get(ctx, key)
        if err != nil { return err }
        n, _ := strconv.Atoi(string(e.Value()))
        if _, err := kv.Update(ctx, key, []byte(strconv.Itoa(n+1)), e.Revision()); err == nil {
            return nil
        } else if !errors.Is(err, jetstream.ErrKeyRevisionMismatch) {
            return err
        }
    }
    return errors.New("cas retry exhausted")
}
// 历史：按 revision 读取旧值
if _, err := kv.GetRevision(ctx, "db.host", 3); err != nil { log.Printf("history: %v", err) }

// watch：先快照，再增量；nil 表示初始快照结束
watchKV := func(kv jetstream.KeyValue) error {
    w, err := kv.Watch(ctx, "db.>", jetstream.IncludeHistory())
    if err != nil { return err }
    defer w.Stop()
    for {
        select {
        case e := <-w.Updates():
            if e == nil { continue } // 初始快照结束
            log.Printf("%s=%s rev=%d", e.Key(), e.Value(), e.Revision())
        case <-ctx.Done():
            return ctx.Err()
        }
    }
}
```

- `Watch` 默认先发当前快照；只要增量用 `jetstream.UpdatesOnly()`，从指定版本续传用 `jetstream.ResumeFromRevision(n)`。
- history 不是无限审计日志，超过 `History` 的旧版本会被裁掉；CAS 失败不是异常，是并发冲突，必须重读重试。

### 4.12 Object Store

```go
store, err := js.CreateOrUpdateObjectStore(ctx, jetstream.ObjectStoreConfig{
    Bucket:   "assets",
    Storage:  jetstream.FileStorage,
    Replicas: 3,
})
if err != nil { log.Fatal(err) }
// 流式上传：客户端按 128 KiB 分片，服务端逐片落流
f, err := os.Open("invoice.pdf")
if err != nil { log.Fatal(err) }
defer f.Close()
info, err := store.Put(ctx, jetstream.ObjectMeta{
    Name:        "invoice-1001.pdf",
    Description: "order invoice",
}, f)
if err != nil { log.Fatal(err) }
log.Printf("size=%d chunks=%d digest=%s", info.Size, info.Chunks, info.Digest)
// 流式读取：ObjectResult 实现 io.Reader
obj, err := store.Get(ctx, "invoice-1001.pdf")
if err != nil { log.Fatal(err) }
defer obj.Close()
_, err = io.Copy(dst, obj)
```

- 分片大小默认 128 KiB，可在 `ObjectMeta.Opts.ChunkSize` 调整；分片过小增加消息数，过大增加单条延迟。
- 读取时客户端按元数据顺序拉取分片并做 SHA-256 校验；不支持 S3 的 Range GET、生命周期、桶策略与跨区域复制，适用整对象读写，不适用数据湖与海量小文件。

### 4.13 Kubernetes 部署与优雅关闭

```yaml
# values.yaml（nats/nats Helm chart 的关键项）
config:
  cluster:
    enabled: true
    replicas: 3
  jetstream:
    enabled: true
    fileStore:
      enabled: true
      pvc:
        enabled: true
        size: 100Gi
        storageClassName: fast-ssd
  merge:
    system_account: SYS
podTemplate:
  terminationGracePeriodSeconds: 90
```

```go
// SIGTERM 后先 Drain，再退出
sig := make(chan os.Signal, 1)
signal.Notify(sig, syscall.SIGTERM, syscall.SIGINT)
<-sig
_ = nc.Drain() // 退订 + 处理在途 + flush
```

- 用 StatefulSet，每 Pod 独立 PVC；`storageClassName` 选本地 SSD 或高 IOPS 云盘，不要用共享 NFS。
- readiness 用 `/healthz?js-server-only=true`，liveness 用 `/healthz?js-enabled-only=true`；启动慢时加 startupProbe。
- `GOMEMLIMIT` 设为容器内存限制的 80% 左右；NATS 默认倾向使用宿主机内存，不设限易被 OOM kill。
- preStop 先 `sleep` 让 Service 摘流，再触发应用 `Drain()`；`terminationGracePeriodSeconds` ≥ preStop + drain + 20s；滚动升级逐 Pod 保持 quorum，配 PDB `minAvailable: 2`。

### 4.14 压测与容量规划

```bash
# Core 发布：4 个并发发布者，1KB，100 万条
nats bench orders.bench --pub 4 --size 1024 --msgs 1000000
# JetStream 文件存储 + R3
nats bench orders.bench --js --pub 4 --size 1024 --msgs 1000000 \
  --storage file --replicas 3 --purge
# Pull 消费回放
nats bench orders.bench --js --sub 4 --msgs 1000000 --pull
```

- 量级参考（硬件/版本相关）：Core 16B 单节点可达数百万 msgs/s；JetStream file R1 常见十万级 msgs/s；R3 受网络 RTT 与 fsync 影响，吞吐下降、延迟上升。消息越小越受 CPU/系统调用限制，越大越受带宽/磁盘限制，1KB 左右通常是吞吐甜点。
- 磁盘：R3 每节点独立本地盘；网络：跨 AZ 的 RTT 直接叠加到 PubAck。
- 容量：按 `峰值 msg/s × 平均大小 × 保留时长 × 副本数` 估算，再留 30% 余量；`max_file_store` 要显式设置。
- 压测必须用与生产相同的 `storage`、`replicas`、`sync`、消息大小与 consumer ack 模式。

---

## 5. NATS 2.1x 版本要点

> 版本节奏：2.11（2025-03-19）→ 2.12（2025-09-22）→ 2.13（未发布）→ 2.14（2026-04-30）→ 2.15（2026-09-17）。2.13 被跳过，2.14 是 2.12 的直接后继。

### v2.11

- per-message TTL：`Nats-TTL` 头，单条消息独立过期；`SubjectDeleteMarkerTTL` + `Nats-Marker-Reason` 在 `MaxAge` 删除最后一条时留标记。
- 消费端：pull consumer priority groups（`overflow`、`pinned_client`）、`PauseUntil` / `$JS.API.CONSUMER.PAUSE`。
- 观测：`Nats-Trace-Dest` / `Nats-Trace-Only` 消息追踪；`-t` 生成配置摘要，`/varz` 暴露 `config_digest`。
- 运维：`cluster_traffic` 把 Raft 复制流量隔离到资产账户；`handshake_first` 支持 Leaf TLS-first。限流方面 `max_buffered_msgs` 默认 10000、`max_buffered_size` 默认 128MB，超限返回 429 `JSStreamTooManyRequests`。

### v2.12

- `AllowAtomicPublish`：批量消息全有或全无。
- `AllowMsgCounter`：subject 级分布式计数器（CRDT），可镜像/聚合。
- `AllowMsgSchedules`：延迟消息调度；新 `prioritized` pull 策略在本地无拉取时立即让远端接管。
- `server_metadata`、mirror 提升为主流、offline assets、`connect_backoff`、strict JetStream API 默认开启。

### v2.13

- 未发布。官方版本表标注 `Skipped / Never released`，不要在生产中寻找该版本。

### v2.14

- `AllowBatchPublish`：快速批量发布，边到边持久化 + 流控，支持 `gap:fail` / `gap:ok`。
- `AllowMsgSchedules` 扩展：`@every`、cron、按 subject 采样。
- WorkQueue/Interest 的 mirror/source 可靠性修复，新增 `AckFlowControl` ack 策略。
- Consumer reset API、`feature_flags`、`traceparent` 不再被改写、`sync: always` 批量同步优化；leafnode remote 可热重载，filestore I/O 错误会冻结流并反映到 health check，新增 Raft overrun 保护。

### v2.15

- desired-state metalayer：stream/consumer 扩缩、搬移、增删 peer 走期望状态协调（ADR-62）。
- evacuate 端点：批量把资产迁出待下线节点；metalayer rescue 用于灾难恢复降 quorum（ADR-61）。
- 每 Stream 默认 consumer 上限 1000，可用 `max_consumers` 或 `default_max_consumers` 调整。
- Stream backup/restore v2：备份格式可由 CLI 解析，支持内存流（ADR-63）；可取消 stream move，复制流 `sync: always` 批量同步，`js_raft_delete_range` 默认开启。

---

## 6. 常见坑与最佳实践

**可靠性**

1. **症状**：订阅者重启期间消息丢失。**根因**：把 `nc.Publish` 当可靠队列，Core NATS 是 at-most-once。**对策**：关键路径改 `js.Publish` 并等待 PubAck。
2. **症状**：单节点磁盘故障后数据全丢。**根因**：Stream 用默认 `Replicas: 1`。**对策**：生产 R3，至少 3 个 JetStream 节点。
3. **症状**：发布端以为成功，实际未落盘。**根因**：忽略 `Publish` 返回的 error 或未等待 PubAck。**对策**：同步发布检查 error，异步发布收集 `PubAckFuture` 并在关停前 `PublishAsyncComplete()`。
4. **症状**：写入突然被拒。**根因**：未设 `MaxBytes/max_file_store` 或磁盘满。**对策**：显式设置上限、监控磁盘、配置 `Discard New` 与告警。

**消费语义**

5. **症状**：消息反复投递。**根因**：`AckExplicit` 下忘记 `Ack()`，或处理时间超过 `AckWait`。**对策**：确保每条路径都 ack；长任务用 `InProgress()` 续期。
6. **症状**：毒消息无限循环。**根因**：`MaxDeliver` 为默认 -1，无 `BackOff`。**对策**：设 `MaxDeliver` 与退避，超限转 DLQ。
7. **症状**：重启后重复消费或漏消费。**根因**：使用 ephemeral consumer。**对策**：生产用命名 durable consumer。
8. **症状**：一个 consumer 吃掉整条流。**根因**：未设 `FilterSubject`，或 WorkQueue 下过滤器重叠。**对策**：按域过滤；WorkQueue 保证 consumer 过滤器互斥；不同保留需求拆流。

**集群运维**

9. **症状**：集群失去 quorum。**根因**：只用 2 个 JetStream 节点，或同时重启多数节点。**对策**：3/5 节点，滚动升级，PDB 保护。
10. **症状**：跨地域写入延迟高。**根因**：stretch cluster 把 Raft 复制跨 AZ/Region。**对策**：本地 R3 + gateway，跨域用 mirror/source 异步复制。
11. **症状**：升级后 stream 卡住。**根因**：混合版本期间执行了搬移/扩缩。**对策**：升级完成后再做 move/scale；2.15 从 2.14.7+ 升级。
12. **症状**：监控缺失或端口泄露。**根因**：未开 `-m 8222`，或把 8222 暴露公网。**对策**：开监控但只监听内网；抓 `/jsz` lag、`slow_consumers`、`/healthz`。

**安全**

13. **症状**：任何人都能 pub/sub。**根因**：4222 无鉴权、未配账户。**对策**：启用 accounts/users 或 JWT，禁用匿名。
14. **症状**：租户互相看到数据。**根因**：所有业务共用 `$G`。**对策**：一租户一 Account，按需 exports/imports。
15. **症状**：凭据泄露后可操作全量 subject。**根因**：权限用 `>` 通配。**对策**：按前缀最小授权，deny 敏感 subject。
16. **症状**：客户端 TLS 正常但集群路由失败。**根因**：只配了客户端 `tls`，route/gateway 仍明文，或证书缺 `clientAuth`。**对策**：为 `cluster/gateway` 单独配 TLS，证书同时含 `serverAuth` 与 `clientAuth`。

---

## 7. 选型对比

| 维度 | NATS Core | NATS JetStream | Kafka | RabbitMQ | Pulsar | Redis Streams |
|---|---|---|---|---|---|---|
| 交付语义 | at-most-once | at-least-once / 发布去重 | at-least-once / 事务 exactly-once | at-least-once | at-least-once / exactly-once | at-least-once |
| 持久化/回放 | 无 | 有（文件/Raft 副本） | 有（强项） | 弱 | 有（分层存储） | 有（受 Redis 约束） |
| 运维成本 | 极低 | 低 | 中 | 低 | 高 | 低 |
| 请求响应/RPC | 原生 | 可用 Core 层 | 不适合 | RPC 模式 | 需封装 | 弱 |
| 吞吐天花板 | 极高（无落盘） | 高 | 极高 | 中 | 高 | 中 |
| 生态（连接器/流处理） | 少 | 少 | 极丰富 | 中 | 中 | 少 |

**什么情况下不要选 NATS**

- 需要成熟的流处理生态（Kafka Streams、Flink Connector、Schema Registry）与超大规模数据管道。
- 需要存算分离、分层存储、跨地域无限保留与强多租户配额（Pulsar 更合适）。
- 需要复杂 Exchange 路由、延迟插件、成熟管理界面与大量现成插件（RabbitMQ 更合适）。
- 已经重度使用 Redis，只需要轻量 Stream 且能接受其持久化边界。
- 需要 S3 级对象存储、数据湖、CDN 直出或海量小文件。
- 团队无法接受“无内置 DLQ、无跨流事务”，也不愿在应用侧补幂等与重放逻辑。

一句话：**内网总线/RPC/轻量持久化选 NATS；大数据管道与流处理生态选 Kafka**。两者可共存：边缘 NATS 汇聚，中心 Kafka 做数据湖入口。
