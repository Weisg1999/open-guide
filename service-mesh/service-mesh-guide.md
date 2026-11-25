# 服务网格 Istio / Envoy 指南

> 一句话定位：把流量治理、双向 TLS 与遥测从业务代码下沉到数据面代理，由控制面统一下发策略。
> 仓库：<https://github.com/istio/istio>　|　文档：<https://istio.io/latest/docs/>　|　版本：Istio v1.31.x（截至 2026-11 最新稳定补丁 v1.31.4；Apache-2.0）
> 数据面：Envoy v1.3x（随 Istio 分支固定内置快照）　|　上游 Envoy：<https://github.com/envoyproxy/envoy>（主线 1.40.x，截至 2026-11；Apache-2.0）

---

## 1. 项目简介

**结论**：服务网格把「服务之间怎么通信」从业务 SDK 移到进程外的代理，业务只保留与自身业务相关的逻辑。Istio 负责控制面与策略 API，Envoy 负责数据面转发，两者通过 xDS 解耦。

### 1.1 SDK 治理的重复与语言绑定

[服务治理篇](../service-governance/service-governance-guide.md)讲的是 SDK 侧：`x/time/rate` 令牌桶、`gobreaker` 三态熔断、Sentinel 流控。这类库有三个绕不开的成本。

- **重复与侵入**：每个语言重写一遍限流、熔断、重试、超时传播，语义与指标口径各异；升级算法要改代码、发版、灰度，治理策略与业务发布绑在同一条流水线。
- **盲区**：SDK 只看得见进程内调用。跨语言调用、无 SDK 的遗留服务、Sidecar 之外的入口流量覆盖不到。

网格的答案是把这部分能力移到**与业务容器同 Pod 的独立进程**。业务代码仍然只发起普通 HTTP / gRPC 请求，代理完成服务发现、负载均衡、重试、mTLS 握手、指标上报。治理策略变成 YAML，由控制面下发，生效不依赖业务发版。

代价同样明确：代理本身是软件，会消耗 CPU / 内存，会引入一跳延迟，会成为新的故障源。网格不是「免费增强」，而是**把应用层的重复成本换成基础设施层的集中运维成本**。

### 1.2 控制面与数据面的职责划分

**数据面**由一组 Envoy 代理组成。它们与业务容器共享 Pod 网络命名空间，接管进出 Pod 的全部流量。数据面做实际动作：建立连接、匹配路由、应用超时重试、执行 TLS 握手、写访问日志、生成指标与 Span。

**控制面**（Istiod）不接触业务流量。它做三件事：

1. 从 Kubernetes API 读取 Service / Endpoint / Pod 与 Istio CRD；把高级路由与策略翻译成 Envoy 可消费的配置。
2. 通过 xDS 把配置推送给每个代理，并通过 CA 签发工作负载证书。

两者之间只有一个协议边界。控制面重启、升级、短暂不可用期间，**已经下发到代理的配置继续生效**；受影响的是新 Pod 注入、证书签发与新策略分发。这条边界是网格可用性的基础。

### 1.3 Istio 与 Envoy 的关系

Envoy 是 CNCF 毕业项目，C++ 实现的 L3/L4/L7 代理，提供 Listener / Route / Cluster / Endpoint 对象模型与 xDS 动态配置协议。它是许多网格与网关的数据面事实标准。

Istio 使用**带扩展的 Envoy 构建**，在 Envoy 之上增加：Istio 身份与证书体系、VirtualService / DestinationRule / AuthorizationPolicy / Telemetry 等面向用户的 CRD、控制面配置生成与推送、WasmPlugin 扩展机制。Istio 随版本固定内置的 Envoy 快照，与上游 Envoy 主线版本并不一一对应；内置小版本以各 Istio 发行说明为准。

一句话：**Envoy 是代理，Istio 是把一堆代理组织成网格的控制面与 API 层**。单独部署 Envoy 可行，但没有统一身份、策略与配置分发；单独部署 Istio 控制面没有数据面也没有意义。

### 1.4 什么时候不需要网格

以下场景先不要上网格，收益通常覆盖不了成本：

- **单体、少量服务或低流量内部系统**：进程内调用，没有跨网络治理需求；QPS 低、调用链短，SDK 超时重试已能说清。
- **已有 SDK 治理且够用**：Go 服务已用 `x/time/rate` + `gobreaker` + OTel SDK，指标口径统一，无跨语言需求。
- **只要入口灰度**：[发布策略篇](../release-strategy/release-strategy-guide.md)的 Ingress / APISIX / Argo Rollouts 已覆盖，网格内部流量权重用不上。
- **平台受限或缺少运维意愿**：不能装 initContainer、不能改 CNI、节点资源紧张；网格策略错误影响全站，缺少排障能力时定位时间显著变长。

---

## 2. 功能特性总览

### 2.1 能力表：CRD 入口、数据面动作、业务收益

| 能力 | CRD 入口 | 数据面动作 | 业务收益 |
|---|---|---|---|
| 流量路由 | VirtualService、Gateway、HTTPRoute | 按 host、header、URI、权重选择上游集群 | 灰度、A/B、跨版本切流不改代码 |
| 弹性与容错 | VirtualService、DestinationRule | 超时、重试、连接池、异常实例驱逐、故障注入 | 下游抖动不扩散，故障演练可自动化 |
| 安全通信 | PeerAuthentication、DestinationRule | mTLS 握手、证书轮换、SNI 校验 | 不依赖 IP 的身份认证，传输层加密 |
| 访问控制 | RequestAuthentication、AuthorizationPolicy | JWT 校验、ALLOW / DENY / AUDIT 判定 | 服务级最小权限，统一审计口径 |
| 可观测 | Telemetry、MeshConfig.extensionProviders | 访问日志、指标、Span 生成与上报 | 黄金指标统一，跨语言可比 |
| 策略与扩展 | WasmPlugin、EnvoyFilter、TrafficExtension | 在 filter chain 插入自定义逻辑 | 鉴权、改写、限流可下沉到数据面 |
| 出口管控 | ServiceEntry、Sidecar、Egress Gateway | 限制可解析域名与可连接地址 | 防止 sidecar 直连任意外网 |
| 多集群与跨地域 | DestinationRule、Gateway、ServiceEntry | 跨集群服务发现、locality 优先、东西向 gateway | 异地多活与就近访问 |

CRD 是**意图**，Envoy 配置是**结果**。排障沿「CRD → istiod 生成 → xDS 下发 → Envoy 状态」逐段定位，而不是只看 apply 是否成功。

### 2.2 SDK 治理与服务网格对照

| 维度 | SDK 治理 | 服务网格 |
|---|---|---|
| 改什么 | 改代码、改依赖、发版 | 改 YAML、控制面推送 |
| 语言绑定 | 强绑定，每语言一套实现 | 无绑定，进程外代理 |
| 生效粒度 | 单个进程、单个 client 实例 | Pod、命名空间、网格全域 |
| 排障链路 | 应用日志 + SDK 内部状态 | 控制面配置 + xDS + Envoy stats + 应用日志 |
| 资源开销 | 进程内，额外分配很小 | 每 Pod 一个代理，基线 CPU / 内存固定占用 |
| 生效速度 | 发版周期，分钟到天 | 推送周期，秒级 |
| 覆盖范围 | 只覆盖接入 SDK 的调用方 | 覆盖所有经过代理的 HTTP / TCP 流量 |
| 失败模式 | SDK bug 随业务进程一起崩 | 代理 bug 影响该 Pod 全部流量 |

边界结论：**SDK 保留业务语义（降级值、业务幂等键、业务错误分类），网格承担传输语义（连接、重试、mTLS、指标）**。两层同时做重试或超时，必须明确责任层，否则故障被放大。

---

## 3. 核心概念与原理

### 3.1 Envoy 数据面：四层对象与 xDS 订阅

Envoy 的配置对象是四层嵌套关系，理解它是排障的前提。

```text
Listener           监听套接字 + filter chain 匹配（目的端口 / SNI / 源 IP）
  └─ HttpConnectionManager     HTTP 层入口，持有 RDS 引用
       └─ RouteConfiguration   virtual host → route → cluster（含权重与 header 匹配）
            └─ Cluster         上游连接池、负载均衡、熔断、TLS 上下文
                 └─ Endpoint   具体 IP:port，带 locality 与健康状态
```

- **Listener / RouteConfiguration**：filter chain 按 `destination_port`、`server_names`（SNI）、`source_type` 自上而下匹配，第一条命中生效；`virtual_hosts` 先按 `domains` 匹配 host，再按 `routes` 顺序匹配 `path` / `headers`，默认路由必须放最后。
- **Cluster / Endpoint**：连接池、`outlier_detection`、`lb_policy`、`tls_context` 在 Cluster 层生效；Endpoint 携带 locality（region / zone / subzone）与健康状态，是负载均衡与异常驱逐的落点。

xDS 是基于 gRPC 双向流的配置协议：

| 缩写 | 全称 | 下发对象 |
|---|---|---|
| LDS | Listener Discovery Service | Listener 与 filter chain |
| RDS | Route Discovery Service | RouteConfiguration |
| CDS | Cluster Discovery Service | Cluster |
| EDS | Endpoint Discovery Service | Cluster 的 Endpoint 列表 |

订阅要点：按资源名订阅，推送带 `version_info` 与 `nonce`，校验成功回 ACK、失败回 NACK 并保留旧配置。**Delta xDS**（`DeltaAggregatedResources`）只推变更资源，大幅降低大网格推送体积；ADS 把四类资源聚合在一条流上保证依赖顺序。配置更新是**热更新**：监听与集群重建不中断已建立连接，这是滚动升级的基础。

filter chain 与 HTTP filter 的顺序语义：**网络层过滤器先于 HTTP 层过滤器**；HTTP filter 按声明顺序执行，`envoy.filters.http.router` 必须位于末端，负责最终转发。鉴权、限流、Wasm 等扩展插在 router 之前才有意义。

### 3.2 Istiod 控制面：从服务发现到 xDS 下发

早期 Istio 由 Pilot（流量）、Citadel（证书）、Galley（配置校验与接入）三个组件组成，现已合并为单进程 `istiod`。职责没有消失，只是边界变成进程内的模块：

| 原组件 | 合并后的职责 |
|---|---|
| Pilot | 服务发现抽象、配置生成、xDS 推送 |
| Citadel | CA 签发、证书轮换、信任域管理 |
| Galley | CRD 校验、配置监听、MCP 接入 |

下发链路：

```text
K8s API / CRD 变更
  → istiod informer 更新内存索引（krt collection）
  → 计算受影响的代理（push context）
  → 生成 Envoy 配置（LDS / RDS / CDS / EDS / SDS）
  → gRPC xDS 推送
  → Envoy 校验并热更新
```

**配置生效延迟**通常是亚秒到数秒量级，取决于变更规模、推送节流与代理数量。这是**最终一致**过程：同一时刻不同 Pod 上的配置可能不同。`istioctl proxy-status` 中 `SYNCHRONIZED` 只表示该代理已 ACK 最新版本，不代表所有代理一致。

`istiod` 的单点与多副本：

默认一个副本；控制面短暂中断不中断数据面流量，但新 Pod 注入、证书签发与新策略分发受阻。多副本通过相同 revision 标签对外服务，根证书由副本间同步保持一致，生产建议至少 2 副本并配 HPA。多控制面（multi-primary）每集群独立 istiod，通过 revision tag 做金丝雀升级，命名空间改 tag 即切换归属。

### 3.3 Sidecar 注入与流量劫持：iptables 与 eBPF

**注入**发生在 Pod 创建时。MutatingWebhook 根据 namespace 标签 `istio-injection=enabled` 或 `istio.io/rev=<revision>`，向 Pod 追加 `istio-init` 初始化容器与 `istio-proxy` 容器。自动注入改的是 Pod，不回写 Deployment。`sidecar.istio.io/inject: "false"` 可按 Pod 关闭；两个标签同时存在时 `istio-injection` 优先。Native sidecar（`restartPolicy: Always` 的 init container）可避免启动竞态，需 Kubernetes 版本与集群配置支持。

**劫持**由 initContainer 写 iptables 规则完成。关键端口与规则：

| 端口 / 字段 | 作用 |
|---|---|
| `15001` | 出站流量重定向目标（`proxyListenPort`） |
| `15006` | 入站流量重定向目标（`proxyInboundListenPort`） |
| `15008` | Ambient 模式 HBONE 隧道端口 |
| `15000` | Envoy admin 接口 |
| `15020` / `15021` | pilot-agent 健康与状态接口 |
| `traffic.sidecar.istio.io/excludeOutboundPorts` | 出站排除端口，逗号分隔 |
| `traffic.sidecar.istio.io/excludeInboundPorts` | 入站排除端口，仅在全部入站被重定向时生效 |
| `traffic.sidecar.istio.io/excludeOutboundIPRanges` | 出站排除 CIDR，仅在全部出站被重定向时生效 |

UID 排除用于避免循环：代理自身发出的 xDS、指标、CA 请求若再次被劫持会形成回环，iptables 按代理 UID（默认 `1337`）跳过。双向路径：

```text
出站：应用进程 → iptables OUTPUT/PREROUTING → REDIRECT :15001
                → Envoy outbound listener → 路由匹配 → Cluster → Endpoint
                → 目标 Pod 的 :15006

入站：目标 Pod 网卡 → iptables PREROUTING → REDIRECT :15006
                → Envoy inbound listener → 本地 TCP → 应用容器端口
```

**iptables 与 eBPF 的差别**：iptables 模式在 netfilter 钩子做 NAT 重定向，规则数量随 Service 规模增长，排障靠 `iptables-save`；eBPF 模式（Cilium / istio-cni）在内核 socket 层或 TC 钩子做流量导向，连接建立时即确定目标，规则规模与性能特征更好，但依赖内核版本和 CNI 能力。Ambient 模式用 istio-cni 把 Pod 加入网格，不再逐 Pod 注入代理；L4 由每节点 `ztunnel` 承担，L7 需要按需部署 waypoint。两种模式可在同一网格内按命名空间混跑。

### 3.4 VirtualService 与 DestinationRule：路由与目的地策略

**职责边界**：VirtualService 回答「请求去哪」，DestinationRule 回答「到了之后怎么连」。DR 在 VS 路由完成之后生效，作用于真实目的地。

VirtualService 匹配优先级：

1. `http` / `tcp` / `tls` 规则**自上而下匹配，第一条命中即生效**；同一 `match` 块内取 AND，多个 `match` 块取 OR；最后放无 `match` 的默认规则。
2. `route.destination.host` 必须是注册表中存在的真实 host，`weight` 之和应为 100。

DestinationRule 的关键字段：

| 字段路径 | 作用 | 常用取值 |
|---|---|---|
| `spec.subsets` | 按 label 划分版本 | `labels.version: v1` |
| `trafficPolicy.loadBalancer.simple` | 负载均衡算法 | `LEAST_CONN`、`ROUND_ROBIN`、`RANDOM` |
| `trafficPolicy.connectionPool.tcp.maxConnections` | TCP 连接上限 | 按压测容量设定 |
| `trafficPolicy.connectionPool.http.http2MaxRequests` | HTTP/2 并发请求上限 | 与下游容量匹配 |
| `trafficPolicy.outlierDetection.consecutive5xxErrors` | 连续 5xx 驱逐阈值 | 配合 `interval` 与 `baseEjectionTime` |
| `trafficPolicy.tls.mode` | 客户端 TLS 模式 | `ISTIO_MUTUAL`、`DISABLE` |

策略覆盖顺序为 **mesh 级 → namespace 级 → service 级 → subset 级 → port 级**，越具体越优先。VS 引用了 DR 中不存在的 subset，Envoy 没有对应集群，请求返回 503。

### 3.5 mTLS 与工作负载身份

**身份格式**遵循 SPIFFE：`spiffe://<trust-domain>/ns/<namespace>/sa/<serviceaccount>`。默认信任域为 `cluster.local`，例如 `spiffe://cluster.local/ns/default/sa/reviews`。授权策略基于身份而非 Pod IP，因此 IP 漂移不影响策略。

证书链路：Envoy 通过 SDS 向同 Pod 的 `istio-agent` 请求证书；agent 生成私钥与 CSR，交给 `istiod` 的 CA 签发，并监控到期时间自动轮换。工作负载证书默认 TTL 为 **24 小时**，可通过 `proxyMetadata.SECRET_TTL` 覆盖；根证书有效期由安装配置决定，不在此写死具体数值。

`PeerAuthentication` 的三种模式：

| 模式 | 行为 | 使用阶段 |
|---|---|---|
| `PERMISSIVE` | 同时接受明文与 mTLS | 迁移期默认值 |
| `STRICT` | 只接受 mTLS | 迁移完成后的目标态 |
| `DISABLE` | 不接受 mTLS | 仅在外部已有加密方案时使用 |

未显式设置 mode 时继承父作用域；mesh 级未设置的默认行为是 `PERMISSIVE`。更具体的作用域覆盖更宽的作用域，`portLevelMtls` 可对单端口做例外。

`autoMtls` 默认开启：控制面跟踪哪些服务已有 sidecar，客户端代理自动对有 sidecar 的目标发 mTLS，对没有 sidecar 的目标发明文。它解决的是**发送侧**；`PeerAuthentication` 解决的是**接收侧**。两者都要正确，通信才成立。显式设置 `DestinationRule.tls.mode` 会覆盖自动行为——例如 `DISABLE` 会让客户端发明文，即使服务端要求 STRICT。

`RequestAuthentication` 校验 JWT：指定 `jwtRules` 的 `issuer`、`jwksUri` 与 `targets`。**没有 token 的请求默认放行**，要拒绝必须叠加 `AuthorizationPolicy` 的 `request.auth.claims` / `request.auth.principal` 条件。

### 3.6 授权策略：ALLOW、DENY、AUDIT 与叠加顺序

`AuthorizationPolicy` 的 `action` 支持 `ALLOW`（默认）、`DENY`、`AUDIT`，以及委托外部引擎的 `CUSTOM`。同一工作负载上多种动作并存时的判定顺序固定：

```text
CUSTOM 命中且外部 deny → 拒绝　　DENY 命中 → 拒绝
无 ALLOW 策略 → 放行　　有 ALLOW 且任一命中 → 放行　　其余 → 拒绝
```

`AUDIT` 不参与放行判定，只给请求打审计标记，需另行配置审计插件才能真正落地。

规则结构字段：

| 字段 | 语义 |
|---|---|
| `selector.matchLabels` | 同 namespace 内选择目标工作负载；根 namespace 中可跨 namespace |
| `from.source.principals` | SPIFFE 身份，如 `cluster.local/ns/foo/sa/curl` |
| `from.source.namespaces` / `ipBlocks` / `trustDomains` | 来源命名空间、IP 段、信任域 |
| `to.operation.methods` / `paths` / `ports` | 目标方法、路径、端口 |
| `when.key` / `values` | 额外属性，如 `request.auth.claims[iss]`、`source.ip` |

规则内 `from`、`to`、`when` 取 AND，列表内元素取 OR，空规则永远匹配。默认拒绝的写法是只给 `selector` 不给 `rules`（等价于 allow-nothing）；`rules: [{}]` 则是 allow-all。DENY 策略尤其要限定 `ports`：TCP 流量无法解析 HTTP 属性，缺失属性按匹配处理，容易误伤。

### 3.7 网格可观测：遥测 API 与 OTel 接入

网格遥测有三个来源：Envoy 访问日志、代理生成的指标（如 `istio_requests_total`）、代理生成的分布式追踪 Span。业务代码无需埋点即可获得黄金指标（延迟、流量、错误、饱和度），但**业务语义指标仍应由应用埋点**。

遥测 API 的形态是 `telemetry.istio.io/v1` 的 `Telemetry` CRD，即 V2 遥测（旧 Mixer V1 已移除）：

| 字段 | 作用 |
|---|---|
| `spec.metrics` | 服务指标生成与 provider |
| `spec.accessLogging` | 访问日志格式、过滤与 provider |
| `spec.tracing` | 采样率、provider、`customTags`、`disableSpanReporting` |

作用域按 **根 namespace（通常 `istio-system`）→ namespace → 带 selector 的工作负载** 继承。子级字段**整体覆盖**父级同名字段，不做逐项合并。provider 定义在 `MeshConfig.extensionProviders`，内置 provider 有 `prometheus`（指标）、`envoy`（访问日志）、`stackdriver`（遗留追踪）。

上下文传播要求业务配合。所有应用应透传 `x-request-id`、`traceparent`、`tracestate`（W3C Trace Context）；Zipkin 后端额外透传 `x-b3-traceid`、`x-b3-spanid`、`x-b3-parentspanid`、`x-b3-sampled`、`x-b3-flags`。代理只生成 Span，不负责把上下游 Span 拼成一条链，透传缺失导致链路断裂。

接入 [OTel Collector 篇](../otel-collector/otel-collector-guide.md)的做法：在 `MeshConfig.extensionProviders` 定义 OTLP provider 指向 Collector Service，用 `Telemetry.spec.tracing` 选择该 provider 并设置采样率；Collector 侧用 `otlp` receiver 接收。网格指标仍可保留 Prometheus 通道，由 Collector 或 Prometheus 各自抓取，避免两套链路同时全量开启。

### 3.8 多集群与跨地域

**单控制面 vs 多控制面**：单控制面由一个 istiod 管理多个集群，配置一致、运维集中，但跨集群控制面可达性要求高；多控制面（multi-primary）每集群独立 istiod，故障域隔离，但需要处理信任域、证书与服务发现的同步。可观测性与策略仍可通过 root namespace 统一。

**东西向 gateway 与跨集群服务发现**：跨集群流量经 east-west gateway 转发并建立 mTLS 身份信任，服务通过 FQDN 访问远端。同名同 namespace 的 Service 被视为同一逻辑服务并聚合 Endpoint，这是 host 冲突的根源。

**locality 负载均衡**：`DestinationRule.trafficPolicy.localityLbSetting` 按 region / zone / subzone 设置优先级与故障转移比例；新版本的 `zoneAwareLbSetting` 让 Envoy 自动优先本可用区，本地容量耗尽再溢出。

**Gateway API 与 Istio Gateway**：Istio Gateway 是先于标准出现的 CRD（`networking.istio.io/v1`）；Gateway API 是 Kubernetes 标准（`gateway.networking.k8s.io/v1`），用 Gateway + HTTPRoute / GRPCRoute 表达入口与网格内路由。waypoint 本身就是一个 Gateway API 的 Gateway 对象。新集群优先 Gateway API；已有大量 Istio CRD 的集群可渐进迁移，两者短期共存。

### 3.9 资源与延迟开销

- **sidecar 基线与延迟**：默认 request 通常为 100m CPU / 128Mi 内存，limit 更高，具体值以注入模板为准；每连接多一跳，同节点亚毫秒量级，跨节点另加 RTT，mTLS 握手只在建连时发生。连接池复用摊薄开销，`maxRequestsPerConnection` 过小会放大建连成本。
- **协议检测**：出站默认先做协议检测，超时后按 TCP 处理。MySQL、MongoDB 这类 **server-first 协议**会因检测期无数据而卡住，对策是把 Service 端口命名为 `tcp-<protocol>`、显式声明 `tcp` 协议，或对特定端口做劫持排除。
- **什么时候用 Ambient**：需要统一 mTLS、服务数量多、希望免去逐 Pod 注入与重启；接受 L7 能力必须走 waypoint、接受用 Gateway API 改写部分 Istio CRD。只想加密不想改路由时，ztunnel 层已足够。

---

## 4. 使用实战（Go）

### 4.1 安装与自动注入

```bash
istioctl install --set profile=default -y
kubectl label namespace default istio-injection=enabled --overwrite
kubectl rollout restart deployment/reviews -n default
kubectl get pod -n default -l app=reviews          # READY 应为 2/2
istioctl proxy-status                            # 控制面与代理同步状态
```

`istioctl x precheck` 用于升级前的集群兼容性检查。使用 revision 时，namespace 标签改为 `istio.io/rev=<revision>`，`istio-injection` 与之同时存在时优先。

### 4.2 灰度路由：VirtualService 权重 + DestinationRule subset

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: default
spec:
  hosts:
  - reviews.default.svc.cluster.local
  http:
  - match:
    - headers:
        x-app-version:
          exact: v2
    route:
    - destination:
        host: reviews.default.svc.cluster.local
        subset: v2
  - route:
    - destination:
        host: reviews.default.svc.cluster.local
        subset: v1
      weight: 90
    - destination:
        host: reviews.default.svc.cluster.local
        subset: v2
      weight: 10
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: default
spec:
  host: reviews.default.svc.cluster.local
  trafficPolicy:
    loadBalancer:
      simple: LEAST_CONN
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

header 规则在前、权重规则在后，命中 header 的请求强制走 v2 便于验证。发布流程与回滚判定沿用[发布策略篇](../release-strategy/release-strategy-guide.md)，网格只提供流量权重与路由能力。

### 4.3 超时、重试、熔断与故障注入

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: orders
  namespace: default
spec:
  hosts:
  - orders.default.svc.cluster.local
  http:
  - route:
    - destination:
        host: orders.default.svc.cluster.local
        subset: v1
    timeout: 800ms
    retries:
      attempts: 2
      perTryTimeout: 300ms
      retryOn: connect-failure,refused-stream,5xx
    fault:
      delay:
        percentage:
          value: 10
        fixedDelay: 2s
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: orders
  namespace: default
spec:
  host: orders.default.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http2MaxRequests: 200
        maxRequestsPerConnection: 50
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 30
```

两层超时的正确关系：应用 deadline 应**短于**网格 `timeout`，网格 timeout 应**长于** `perTryTimeout × attempts`。这样应用在代理放弃之前先返回，能看到可控的错误与降级机会；若应用 deadline 更长，应用只会收到代理返回的 503，业务错误分类失去依据。

Go 客户端基于父 ctx 派生 deadline，禁止用 `context.Background()` 重置剩余时间：

```go
func callOrders(parent context.Context, client *http.Client, url string) (*http.Response, error) {
	ctx, cancel := context.WithTimeout(parent, 700*time.Millisecond)
	defer cancel()
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return nil, err
	}
	return client.Do(req)
}
```

`retryOn` 只列可重试错误；`5xx` 与 `connect-failure` 可用，`400` / `401` / `404` 无重试价值。故障注入只在演练窗口开启，`fixedDelay` 必须小于网格 `timeout`，否则只会产生超时。

### 4.4 mTLS 渐进上线

先全网格保持 `PERMISSIVE`（未设置时的默认行为），确认指标中 `connection_security_policy` 全为 `mutual_tls`，再切 `STRICT`，最后补默认拒绝授权：

```bash
kubectl apply -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: PERMISSIVE
EOF

# 观察明文来源清零后切换，namespace 级策略按 app 名称替换即可
kubectl patch peerauthentication default -n istio-system \
  --type merge -p '{"spec":{"mtls":{"mode":"STRICT"}}}'

kubectl apply -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: orders-default-deny
  namespace: default
spec:
  selector:
    matchLabels:
      app: orders
EOF

istioctl x describe pod -l app=orders -n default
istioctl proxy-config secret -l app=orders -n default -o json
kubectl exec -n default deploy/orders -c istio-proxy -- \
  pilot-agent request GET /stats/prometheus | grep connection_security_policy
```

显式 `DestinationRule.tls.mode: DISABLE` 会让客户端发明文，必须先清除再切 STRICT。

### 4.5 出口流量管控

默认 `outboundTrafficPolicy.mode` 为 `ALLOW_ANY`，sidecar 可直连任意地址。这带来数据外泄与调用绕过治理的风险，生产建议改为 `REGISTRY_ONLY`，并显式声明外部服务。

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: external-api
  namespace: default
spec:
  hosts:
  - api.example.com
  location: MESH_EXTERNAL
  resolution: DNS
  ports:
  - number: 443
    name: tls
    protocol: TLS
```

经过 Egress Gateway 的路由把出口收敛到固定节点，便于审计与统一出网策略。SNI 匹配在 TLS 层完成，网关不解密业务数据：

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: egress-gw
  namespace: istio-system
spec:
  selector:
    istio: egressgateway
  servers:
  - port:
      number: 443
      name: tls-api
      protocol: TLS
    hosts:
    - api.example.com
    tls:
      mode: ISTIO_MUTUAL
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: external-api-egress
  namespace: default
spec:
  hosts:
  - api.example.com
  tls:
  - match:
    - port: 443
      sniHosts: [api.example.com]
      sourceLabels:
        app: orders
    route:
    - destination:
        host: istio-egressgateway.istio-system.svc.cluster.local
        port:
          number: 443
```

云元数据地址（如 `169.254.169.254`）需单独评估：业务确需访问时按 IP 精确放行，否则在 `excludeOutboundIPRanges` 之外保持劫持并拒绝。

### 4.6 入口流量：Istio Gateway 与 Gateway API

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gw
  namespace: default
spec:
  gatewayClassName: istio
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
  namespace: default
spec:
  parentRefs:
  - name: app-gw
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: reviews
      port: 9080
```

与 Ingress 的差别：Ingress 是 Kubernetes 原生入口对象，能力依赖具体 controller 注解；Gateway API 用标准化字段表达路径匹配、权重与跨 namespace 路由，`backendRefs` 指向 Service 而非 subset。需要 subset 灰度时，让 HTTPRoute 指向一个前端 Service，再在网格内由 VirtualService 做权重切分。Istio 原生 Gateway（`networking.istio.io/v1`）仍用于入口 TLS、SNI 与自定义端口等场景，两套 API 可共存。

### 4.7 Go 服务接入注意

- **gRPC 健康检查与 header 传播**：用 `grpc_health_v1.HealthServer`，Kubernetes 原生 gRPC 探针或 `grpc_health_probe` 探测；就绪探针不依赖下游，否则级联重启。网格 header 从入站透传到出站，否则链路断裂。

```go
func propagate(in, out http.Header) {
	for _, key := range []string{"traceparent", "tracestate", "x-request-id", "x-b3-traceid", "x-b3-spanid", "x-b3-sampled"} {
		if value := in.Get(key); value != "" {
			out.Set(key, value)
		}
	}
}
```

- **不要乘法重试**：网关 2 次 × 服务 A 2 次 × Sidecar 2 次 = 8 倍请求。只在一个责任层配置重试，其余层关闭；业务侧只重试幂等操作并带预算。
- **连接复用**：进程内复用单个 `http.Client` / `grpc.ClientConn`，不要按请求创建。连接数上限与 `DestinationRule.connectionPool` 同步评估，客户端池过大只会把下游打满。
- **错误分类**：把 503、`UPSTREAM_RESET`、`connection_termination` 与业务 4xx 分开统计。Envoy 返回 503 是「池内无健康实例」或「超时」的信号，不是业务失败。

### 4.8 排障工具箱

```bash
istioctl proxy-status                            # 同步状态
istioctl proxy-config cluster deploy/orders -n default --fqdn orders.default.svc.cluster.local
istioctl proxy-config listener deploy/orders -n default --port 15001
istioctl proxy-config route deploy/orders -n default
istioctl analyze -n default                      # subset 缺失、VS 冲突、CRD 版本过低
kubectl exec deploy/orders -n default -c istio-proxy -- curl -s http://127.0.0.1:15000/config_dump
kubectl exec deploy/orders -n default -c istio-proxy -- pilot-agent request GET /stats/prometheus
```

| 现象 | 优先检查 |
|---|---|
| 新 Pod 只有一个容器 | namespace label、webhook、revision tag |
| 请求 503 且带 `no healthy upstream` | Endpoint 健康、subset label、端口协议 |
| 请求 503 且带 `upstream request timeout` | VS timeout、perTryTimeout、应用 deadline |
| 明文客户端连 STRICT 服务失败 | PeerAuthentication 作用域、来源是否注入 |
| 配置改了但行为没变 | `proxy-status` 是否 SYNCHRONIZED、规则顺序 |
| CPU 突然升高 | 推送风暴、访问日志量、协议检测超时 |

---

## 5. 版本与生态

### 5.1 版本线与支持窗口

Istio 大约每季度发布一个 minor。支持策略为**支持到 N+2 之后的六周**，截至 2026-11 的状态：

| 版本 | 关键时间点 | 状态 |
|---|---|---|
| 1.29 | 2026-10-12 EOL | 已停止修复，不建议新部署 |
| 1.30 | 预计 2026-12 前后 EOL | 受支持，建议排期升级 |
| 1.31 | 1.31.0 于 2026-08-31；1.31.4 于 2026-11-06 | 当前最新稳定线 |

升级走 revision tag 的金丝雀路径：安装新 revision，观察 `istioctl proxy-status`，再按 namespace 切 tag。原地升级需逐 minor 进行，跨两个 minor 用 revision 方式。每次升级前执行 `istioctl x precheck`。发行版与云厂商托管的网格有自己的版本节奏，以各自发布说明为准。

### 5.2 Envoy 版本节奏

上游 Envoy 同样约每季度一个 minor，截至 2026-11 主线为 1.40.x（1.40.2，2026-10-27），1.39 / 1.38 仍在维护窗口内。Istio 随版本固定内置一个 Envoy 快照，**内置版本不等于上游最新版本**；精确小版本查对应 Istio 发行说明，此处不写死。安全公告常同时列出 Envoy CVE 与 Istio CVE，补丁版本升级是常规动作。

### 5.3 Gateway API 与 Ambient 现状

Gateway API 已进入 v1 稳定阶段，HTTPRoute / GRPCRoute 为 GA，ListenerSet 等新对象在较新版本中陆续进入标准；Istio 对低于最低版本的 Gateway API CRD 会告警并跳过处理。waypoint 是 Gateway API Gateway 的实例化用法，Ambient 的 L7 策略依赖它。Ambient 多集群、waypoint 流量权重等能力仍在演进，跨集群与 AI 流量场景的功能标注为实验性，生产采用需逐版本核对功能状态。

### 5.4 生态定位差别

| 项目 | 数据面 | 控制面 / 模型 | 定位差别 |
|---|---|---|---|
| Istio | Envoy sidecar 或 ztunnel + waypoint | 功能最全，CRD 体系庞大 | 适合多语言、多集群、强治理需求 |
| Linkerd | Rust 编写的 linkerd2-proxy | 刻意精简，默认即安全 | 运维简单、开销低，L7 定制能力少于 Istio |
| Consul Connect | Envoy 或其他代理 | 与 Consul 服务发现 / 配置中心一体 | 已有 Consul 体系的自然延伸 |
| Cilium | eBPF 内核态 + 每节点 Envoy | 网络与网格合一，CNI 绑定 | 侧重网络性能与可见性，L7 共享节点代理 |
| Ambassador | Envoy | 以 API 网关为核心的开发者体验 | 入口优先，网格能力覆盖范围较窄 |

---

## 6. 常见坑与最佳实践

### 6.1 注入类

1. **未打 namespace label，sidecar 没注入**｜症状：Pod `READY 1/1`，`proxy-status` 查不到该工作负载。根因：注入只在 Pod 创建时发生，存量 Pod 不会因后打 label 自动注入；`istio-injection` 与 `istio.io/rev` 并存时前者优先。对策：`kubectl label namespace <ns> istio-injection=enabled --overwrite` 后滚动重启，用 `istioctl x describe pod` 确认。

2. **出站劫持把数据库与云元数据也拦了**｜症状：注入后 MySQL / MongoDB 连接超时，云 SDK 取元数据失败。根因：默认全量出站劫持 + 协议检测，server-first 协议在检测窗口内不发数据；`169.254.169.254` 被重定向后无 ServiceEntry。对策：端口命名 `tcp-mysql` 显式声明协议；元数据地址按 CIDR 精确排除或建 ServiceEntry；不整体关闭劫持。

3. **端口排除方向写反**｜症状：想排除的端口仍走代理，想纳管的端口反被放行。根因：`excludeOutboundPorts` / `excludeInboundPorts` 是排除列表，`includeOutboundPorts` / `includeInboundPorts` 是纳入列表；入站排除仅在全部入站被重定向时生效。对策：先确认 include 范围再叠加 exclude，用 `proxy-config listener` 验证实际监听。

4. **initContainer 权限不足或与 CNI 冲突**｜症状：Pod 卡在 `Init:CrashLoopBackOff`。根因：安全策略禁止 `NET_ADMIN` / `NET_RAW`；集群已用其他 CNI 劫持流量。对策：启用 istio-cni 或 native sidecar；核对 PodSecurity admission 与 CNI 能力矩阵。

### 6.2 路由类

5. **VirtualService 与 DestinationRule 冲突导致 503**｜症状：503，响应标志含 `NC` 或 `no healthy upstream`。根因：VS 引用不存在的 subset；DR label 与 Pod label 不一致；同名 host 多条冲突规则。对策：先跑 `istioctl analyze`；核对 `subsets[].labels` 与 Pod 标签；用 `proxy-config cluster` 看真实集群。

6. **重试与超时叠加放大故障**｜症状：下游抖动时上游 QPS 不降反升。根因：网关、SDK、Sidecar 三层都重试；`perTryTimeout × attempts` 超过网格 timeout。对策：只保留一个责任层；应用 deadline < VS timeout；重试预算不超过总请求 10%；非幂等方法禁用重试。

7. **subset label 不匹配**｜症状：权重正确但流量全落默认版本。根因：DR 按 `version: v2` 选择，Pod 实际标签为 `app.kubernetes.io/version: v2`。对策：统一 label 约定；用 `proxy-config endpoint` 核对 subset 的 Endpoint。

8. **VirtualService 规则顺序误判**｜症状：带 header 的请求仍走默认分支。根因：无 `match` 的规则写在前面，第一条命中即终止。对策：特殊规则在前、默认规则在后；每条规则加 `name` 便于定位。

### 6.3 安全类

9. **直接跳 STRICT 打断存量调用**｜症状：切换后大量连接重置，未注入服务全部失败。根因：存在无 sidecar 调用方、健康探针或网格外客户端。对策：先 PERMISSIVE 观察 `connection_security_policy`；开启探针重写；按 namespace 逐步收紧。

10. **AuthorizationPolicy 顺序误判**｜症状：DENY 未拦截，或 ALLOW 放行范围过大。根因：CUSTOM → DENY → ALLOW 固定顺序；存在 ALLOW 时未命中即拒绝；TCP 无 HTTP 属性，DENY 缺失属性按匹配处理。对策：DENY 限定 `ports`；先用 AUDIT 观察命中量；用 `istioctl analyze` 检查作用域。

11. **只配 RequestAuthentication 不配授权**｜症状：无 JWT 也能访问。根因：无 token 请求默认放行，只校验「带了且非法的 token」。对策：叠加 AuthorizationPolicy，用 `when.key: request.auth.claims[...]` 显式要求身份。

12. **autoMtls 与 DestinationRule TLS mode 冲突**｜症状：服务端 STRICT，客户端仍发明文。根因：DR 残留 `tls.mode: DISABLE`，显式配置覆盖自动升级。对策：审计所有 DR 的 tls 字段；客户端改用 `ISTIO_MUTUAL` 或删除覆盖。

### 6.4 运维类

13. **sidecar limit 太低被 OOMKilled**｜症状：代理反复重启，伴随连接重置。根因：默认 limit 对大路由表、高频日志、Wasm 不够；只设 request 注解而未设 limit 注解会放开头。对策：成对设置 `proxyMemory` 与 `proxyMemoryLimit`；按路由规模压测后调高。

14. **网格遥测没接 Collector 造成数据孤岛**｜症状：网格指标只在 Istio Prometheus，应用链路在另一后端。根因：provider 仍指向默认 backend，应用未透传 `traceparent` 与 `x-request-id`。对策：在 `MeshConfig.extensionProviders` 定义 OTLP provider 并用 Telemetry CRD 选择；统一资源属性后再拆采样策略。

15. **跨集群 host 冲突**｜症状：A 集群服务被 B 集群同名服务覆盖，流量跨地域跑错实例。根因：多集群把「同名同 namespace 的 Service」视为同一逻辑服务并聚合 Endpoint。对策：跨集群服务名加前缀；用 `localityLbSetting` 约束就近；用 exportTo 限制可见范围。

16. **把配置推送延迟误判为业务故障**｜症状：改完 CRD 立刻压测，部分实例仍走旧路由。根因：分发是最终一致，大网格推送需要时间；代理 ACK 版本不一致。对策：以 `istioctl proxy-status` 全部 SYNCHRONIZED 作为放量前置条件，变更与切流之间留观察窗口。

---

## 7. 选型对比

### 7.1 宽表对比

| 维度 | Istio | Linkerd | Consul Connect | Cilium eBPF | SDK 治理 | 仅 Ingress |
|---|---|---|---|---|---|---|
| 部署复杂度 | 高：CRD 多、概念多 | 低：安装即默认安全 | 中：依赖 Consul 集群 | 中高：绑定 CNI 与内核 | 低：加依赖改代码 | 最低：原生对象 |
| 资源开销 | 每 Pod 一个 Envoy，较高 | 每 Pod 一个轻量 Rust 代理，较低 | 每 Pod 一个代理，中 | 内核 eBPF + 每节点 Envoy，按需 | 进程内，最低 | 入口节点，最低 |
| 流量治理深度 | 最深：权重、镜像、故障注入、多集群 | 中：重试、超时、切流，定制少 | 中：服务发现一体，L7 能力有限 | 中高：L7 需每节点 Envoy | 取决于自研程度 | 仅入口层 |
| 安全模型 | SPIFFE 身份、mTLS、细粒度授权 | mTLS 默认开启、身份简洁 | 与 Consul ACL 一体 | WireGuard / mTLS，身份能力演进中 | 业务自管，跨语言难统一 | TLS 终止为主 |
| 可观测 | 日志、指标、Trace 全栈，接 OTel | 黄金指标与 Tap，生态较小 | 依赖 Consul 遥测与外部后端 | Hubble 网络可见性强 | 每语言各自埋点 | 访问日志为主 |
| 多集群 | 成熟：multi-primary、东西向 gateway | 支持但生态较小 | 天然支持多数据中心 | Cluster Mesh，能力逐版本变化 | 无统一方案 | 无 |
| 语言绑定 | 无 | 无 | 无 | 无 | 强绑定 | 无 |
| 适用规模 | 数十到数千服务，多团队 | 十几到数百服务，单团队 | 已有 Consul 的中大型集群 | 对网络性能敏感的大集群 | 小型或单一语言系统 | 单体或少量服务 |

### 7.2 一句话决策

**需要跨语言统一身份与细粒度流量治理、且愿意投入运维成本时选 Istio；只需要默认 mTLS 与低开销选 Linkerd；已用 Consul 选 Connect；网络性能与内核可见性优先选 Cilium；服务少或单语言时用 SDK 治理；只有入口灰度需求时停在内层 Ingress / Gateway。**

### 7.3 什么时候不该上服务网格

- 服务数量少、调用链短，SDK 超时重试已经够用。
- 没有专职团队维护控制面、证书、CRD 与排障工具链。
- 集群不允许注入代理、不允许改 CNI，且 Ambient 也不满足平台约束。
- 需求只是入口灰度与限流，网关层即可解决。
- 对尾延迟极度敏感且无法接受每跳代理开销，优先用 SDK 与轻量方案。
- 近期组织重点是业务交付，无法承受一次网格配置错误影响全站的风险。

---

参考：<https://github.com/istio/istio>、<https://istio.io/latest/docs/>、<https://www.envoyproxy.io/docs/envoy/latest/>、<https://istio.io/latest/docs/concepts/traffic-management/>、<https://istio.io/latest/docs/concepts/security/>、<https://istio.io/latest/docs/tasks/observability/telemetry/>、<https://istio.io/latest/docs/reference/config/security/authorization-policy/>。版本状态截至 2026-11。
