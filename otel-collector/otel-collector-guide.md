# OpenTelemetry Collector 与数据管道（Go 可观测性）

> 一句话定位：厂商中立的遥测数据管道，SDK 只负责产生与导出，Collector 负责接收、加工、路由与导出 Trace / Metric / Log。
> 上游：<https://github.com/open-telemetry/opentelemetry-collector>　|　文档：<https://opentelemetry.io/docs/collector/>　|　版本：**core / contrib v0.16x 同步发布，截至 2026-11 最新 release 为 v0.166.0**（整理于 2026-11）
> 协议：Apache-2.0；contrib 组件与后端发行版有各自版本线，具体以 releases/latest 为准。

---

## 1. 项目简介

**结论**：Collector 把「数据怎么产生」与「数据怎么落地」解耦。SDK 埋点只负责生成并快速导出，Collector 承担接收、加工、路由、重试与背压。

[OpenTelemetry 篇](../opentelemetry/opentelemetry-guide.md)覆盖 SDK 接入：Trace / Span、W3C `traceparent`、`BatchSpanProcessor`、OTLP 上报。本篇只讨论 Collector：receivers / processors / exporters / connectors、tail sampling、Exemplar 关联、部署拓扑、容量与背压。两篇互补，不重复。

### 为什么需要 Collector

- **职责分离**：业务进程只做 OTLP 上报；批处理、脱敏、采样、重试、协议转换移出业务进程。
- **厂商中立**：换 exporter 即可换后端。Tempo / Jaeger / Prometheus / Loki / ClickHouse / 商业 APM 都是可替换目的地。
- **统一入口**：多语言服务与非 OTel 来源（Jaeger、Zipkin、Prometheus、Fluent Bit）汇入同一管道，再分发到多个后端。
- **状态化能力**：tail sampling、服务拓扑、按 trace 一致性路由依赖跨 Span 状态，只能在 Collector 侧实现。
- **可观测性卸载**：导出失败、后端抖动、队列积压由 Collector 吸收，业务进程不被拖慢。

### 三种部署形态（一句话概览）

| 形态 | 一句话 |
|---|---|
| Agent | 与应用同机：DaemonSet 或 Sidecar，靠近数据源做本地预处理与统一上报。 |
| Gateway | 独立中心集群：跨服务汇聚后做 tail sampling、中心聚合、多后端路由。 |
| 混合 | Agent 采集与轻量加工，Gateway 做状态化决策与出口；生产最常见。 |

### 什么时候不需要 Collector

- 开发机、PoC、小系统：SDK 直连后端最快拿到结果；平台已提供等效托管采集层时也不必再插一层。

- 单一语言、单一后端、无采样与脱敏需求，或数据量小到后端可直承受：直连减少一跳网络与一份运维成本。

官方立场：入门与小规模环境直连即可；一般生产环境建议部署 Collector，由它处理重试、批处理、加密与敏感信息过滤（截至 2026-11）。

---

## 2. 功能特性总览

**结论**：能力由组件拼装决定。四类管道组件加一类辅助扩展，全部通过 `service` 段引用才生效。

### 组件类别

| 类别 | 作用 | 典型组件 | 是否必须 |
|---|---|---|---|
| receivers | 拉取或接收遥测数据，转成内部 OTLP 表示 | `otlp`、`prometheus`、`filelog`、`hostmetrics`、`jaeger`、`zipkin` | 至少 1 个 |
| processors | 导出前修改、过滤、采样、聚合数据 | `memory_limiter`、`batch`、`resource`、`filter`、`transform`、`tail_sampling` | 可选 |
| exporters | 发往一个或多个后端或下一跳 Collector | `otlp`、`otlphttp`、`prometheus`、`debug`、`file` | 至少 1 个 |
| connectors | 同时充当 exporter 与 receiver，连接两条 pipeline | `span_metrics`、`service_graph`、`routing`、`count`、`forward` | 可选 |
| extensions | 不处理遥测数据，提供诊断与运维能力 | `health_check`、`pprof`、`zpages`、`file_storage` | 可选 |

组件标识遵循 `type[/name]`，同名类型可多次定义，如 `otlp`、`otlp/2`。仅在顶层定义而未写入 `service` 的组件不会启动。

### 信号 × 典型组件矩阵

| 信号 | receivers | processors | exporters | connectors |
|---|---|---|---|---|
| traces | `otlp`、`jaeger`、`zipkin` | `tail_sampling`、`span`、`transform`、`redaction` | `otlp`、`otlphttp`、`debug`、`file` | `span_metrics`、`service_graph`、`routing`、`forward` |
| metrics | `otlp`、`prometheus`、`hostmetrics`、`k8s_cluster` | `batch`、`metricstransform`、`filter`、`resource` | `prometheus`、`otlphttp`、`debug` | `count`、`forward`、`routing` |
| logs | `otlp`、`filelog`、`journald` | `transform`、`redaction`、`filter`、`attributes` | `otlphttp`、`file`、`debug` | `routing`、`count`、`forward` |

矩阵为典型组合；`otlp` receiver 与 `otlp` exporter 三类信号通用。

---

## 3. 核心概念与原理

### 3.1 数据模型与信号

**结论**：OTLP 用 Resource 描述「谁产生数据」，Scope 描述「哪段埋点代码产生数据」，信号本体描述「发生了什么」。Resource 属性决定后端能否按服务名聚合。

| 信号 | OTLP 表示 | 关键字段 |
|---|---|---|
| Trace | `ResourceSpans` → `ScopeSpans` → `Span` | `trace_id`、`span_id`、`parent_span_id`、kind、status、attributes、events、links |
| Metric | `ResourceMetrics` → `ScopeMetrics` → `Metric` | name、description、unit、Gauge / Sum / Histogram / ExponentialHistogram / Summary |
| Log | `ResourceLogs` → `ScopeLogs` → `LogRecord` | `time_unix_nano`、`severity_number`、`body`、attributes、`trace_id`、`span_id` |

- **Resource** 承载 `service.name`、`service.namespace`、`service.instance.id`、`deployment.environment`、`k8s.*`；同 Resource 下所有信号共享。**改错 Resource 等于把服务从后端抹掉**：Prometheus 把前两者映射成 `job` / `instance`，Tempo 与 Loki 按 `service.name` 建索引。
- **Scope** 即 InstrumentationScope，标识埋点库与版本，如 `otelhttp`；区分埋点来源，不承担服务身份。**语义约定**（`http.request.method` 等）由 semconv 定义，重命名会破坏 connector 与后端识别。
- **关联键**：LogRecord 与 Span 共享 `trace_id` / `span_id`；OTLP Metric 的 exemplar 也携带这两个字段，三信号靠它们互跳。

### 3.2 Pipeline 组装：receivers → processors → exporters

**结论**：pipeline 是一条有向数据流。receiver 进，processor 按数组顺序处理，exporter 出；组件可被多条 pipeline 共享，实例相互独立。

```text
  ┌──────────────┐    ┌────────────────┐    ┌──────────────┐
  │  receivers   │───▶│  processors    │───▶│  exporters   │
  │  otlp        │    │  memory_limiter│    │  otlphttp    │
  │  prometheus  │    │  resource      │    │  prometheus  │
  │  filelog     │    │  batch         │    │  debug       │
  └──────────────┘    └────────────────┘    └──────┬───────┘
         ▲                    ▲                     │
   外部数据源          顺序即处理顺序          后端 / 下一跳
                                                    │
                     connectors：既作 exporter 又作 receiver
                     traces 出口 ──▶ span_metrics ──▶ metrics 入口
```

- `processors` 数组书写顺序即执行顺序，空数组表示不加工；`memory_limiter` 排第一才能把背压传回 receiver，`batch` 排在采样之后避免对即将丢弃的数据批处理。
- 同一 processor 被多条 pipeline 引用时各得独立实例，tail sampling 状态随之隔离。connector 把一条 pipeline 出口接到另一条入口，如 `span_metrics`。
- 组件定义与启用是两件事；只在顶层写 `receivers:` 而不写进 `service.pipelines` 等于没配。

### 3.3 部署拓扑

**结论**：Agent 贴近数据源做本地预处理，Gateway 做跨服务状态化决策；需要整条 trace 的算法必须放在流量汇聚之后。

```text
  ┌────────── 节点 A ──────────┐    ┌────────── 节点 B ──────────┐
  │ app(sidecar)  app(sidecar) │    │ app   app   app            │
  │       \          /         │    │      \     /               │
  │        agent(DaemonSet)    │    │       agent(DaemonSet)     │
  └────────────┬───────────────┘    └────────────┬────────────────┘
               │ OTLP                            │ OTLP
               └───────────────┬─────────────────┘
                               ▼
                 ┌──────────────────────────────┐
                 │   load_balancing exporter     │  routing_key: traceID
                 │   按 trace_id 一致性哈希       │  同一条 trace 到同一实例
                 └──────────────┬───────────────┘
                                ▼
        ┌─────────── gateway 集群（3 副本）───────────┐
        │ otlp → memory_limiter → tail_sampling → otlphttp │
        └──────────────┬───────────────────────────────┘
                       ▼                    ▼
                 Tempo / Jaeger       Prometheus / Loki
```

- **Agent（DaemonSet）**每节点一个实例，采集本机文件与宿主指标，补 Pod / 节点属性，故障面局限单节点；**Sidecar** 每 Pod 一个，隔离更强、开销更高。**Gateway** 是中心集群副本，负责 tail sampling、服务图、统一路由与后端出口，可独立扩缩容。
- **本地预处理 vs 中心聚合**：脱敏与属性规整放 Agent 以减少上传量；tail sampling、service graph 放 Gateway，保证看到完整 trace。
- **tail sampling 必须在汇聚点之后**：Agent 只看到本机 Span 树，会误判延迟与错误状态。Gateway 多副本前加 `load_balancing` exporter，`routing_key: traceID`（精确拼写），所有副本配置相同且 resolver 解析出相同后端列表时，同一 trace 稳定落到同一副本。
- **多集群与跨地域**：各地域保留本地 Gateway 做粗过滤与压缩，中心 Gateway 再做全局采样与统一导出；跨地域传全量 Span 成本高，常在边缘先做 head sampling 保底。

### 3.4 receivers 清单与要点

**结论**：receiver 决定数据来源与标签来源；标签质量比采样率更影响后端可用性。

| receiver | 协议 / 来源 | 信号 | 要点 |
|---|---|---|---|
| `otlp` | gRPC 4317 / HTTP 4318 | traces, metrics, logs | 默认入口；`protocols.grpc` / `protocols.http` 下配 `endpoint` |
| `prometheus` | HTTP pull | metrics | 按 scrape 拉取；target 标签转成 Resource / 属性 |
| `filelog` | 本地文件 | logs | `include` 指定路径；`operators` 解析多行与 JSON；检查点防重读 |
| `hostmetrics` | 宿主 / cgroup | metrics | CPU、内存、磁盘、网络；配采集周期与过滤项 |
| `k8s_cluster` | Kubernetes API | metrics | 集群事件与状态；需 RBAC，`k8s_*` 属性来自 API |
| `jaeger` / `zipkin` | 原生协议 | traces | 兼容旧客户端，迁移期做协议转换 |
| `docker_stats` / `journald` | 容器 / 系统日志 | metrics, logs | 平台来源，属性命名与 semconv 不完全一致 |

服务发现：K8s 用 DaemonSet 加 `filelog` 的 Pod 路径发现，宿主指标用 `hostmetrics`，容器指标用 `docker_stats` / `k8s_cluster`。标签来源分应用埋点、Agent 注入、`resource` processor 重写三类，同名属性需明确覆盖顺序。`otlp` endpoint 默认绑定 `localhost`，示例常用 `0.0.0.0` 仅为方便（截至 2026-11）。

### 3.5 processors 清单与要点

**结论**：顺序决定结果与性能：先限流，再改造，再采样，最后批处理。

| processor | 作用 | 关键配置键 | 顺序建议 |
|---|---|---|---|
| `memory_limiter` | 超限拒收并触发 GC，形成背压 | `check_interval`、`limit_mib`、`spike_limit_mib` / `limit_percentage` | 第一 |
| `batch` | 按条数或超时聚批 | `send_batch_size`、`timeout`、`send_batch_max_size` | 采样之后 |
| `resource` | 增删改 Resource 属性 | `attributes`（`action: upsert` / `delete`） | 靠前 |
| `attributes` | 增删改 Span / Log / Metric 属性 | `actions`（`key`、`action`、`value`、`pattern`） | `resource` 之后 |
| `filter` | 按条件丢弃数据 | 信号段下的属性 / 名称匹配条件 | 越早越省 |
| `transform` | 用 OTTL 通用改写 | `error_mode`、`trace_statements`、`metric_statements`、`log_statements` | 看对象 |
| `span` | 改 Span 名称、状态、kind | 名称改写规则 | 采样前后均可 |
| `metricstransform` | 重命名、过滤、聚合指标 | `transforms` | 指标 pipeline 内 |
| `redaction` | 掩码敏感属性、删白名单外键 | `allow_all_keys`、`allowed_keys`、`blocked_values`、`blocked_key_patterns`、`summary` | 导出之前 |
| `tail_sampling` | 基于完整 trace 决策 | `policies`、`decision_wait`、`num_traces` | `batch` 之前 |

`memory_limiter` 的 `check_interval` 必填，`limit_mib` 与 `limit_percentage` 二选一；`spike_limit_mib` 约为硬限制的 20%（截至 2026-11）。`batch` 默认 `send_batch_size: 8192`、`timeout: 200ms`、`send_batch_max_size: 0`。exporter helper 的 `sending_queue.batch` 默认关闭，与 `batch` processor 同开会重复缓冲。OTTL 中 `set` / `keep_keys` / `replace_pattern` 是函数，`resource.attributes[...]`、`log.body` 是路径，`trace_id` 是字段而非 YAML 键。`redaction` 的 `allowed_keys` 为空且 `allow_all_keys: false` 时删除全部属性，`allowed_values` 优先于 `blocked_values`。

### 3.6 tail sampling 的原理与落地

**结论**：用「先全收、后决策」换「只留慢的 / 错的链路」，代价是等待窗口内的内存与 Gateway 副本数。

- 决策必须等整条 trace 收齐；提前决策会漏掉慢调用的末端 Span。
- `decision_wait` 默认 `30s`，`num_traces` 默认 `50000`，`expected_new_traces_per_sec` 默认 `0`（截至 2026-11）。窗口越长、并发越高，内存越大。
- `policies` 必填。常用类型：`status_code`（`status_codes: [ERROR]`）、`latency`（`threshold_ms`）、`probabilistic`（`sampling_percentage`）、`rate_limiting`、`string_attribute`、`ottl_condition`、`and` / `not` / `drop` / `composite`。任一策略采样即保留，`drop` 显式丢弃；保底比例靠 `probabilistic`。
- 容量估算：`num_traces` × 平均 Span 数 × 单 Span 字节数 ≈ 稳态内存；调大 `expected_new_traces_per_sec` 只帮助预分配，不替代压测。

```yaml
processors:
  tail_sampling:
    decision_wait: 10s
    num_traces: 100000
    expected_new_traces_per_sec: 10000
    policies:
      - name: keep-errors
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: keep-slow
        type: latency
        latency: {threshold_ms: 1000}
      - name: baseline
        type: probabilistic
        probabilistic: {sampling_percentage: 5}
```

### 3.7 exporters 与可靠性

**结论**：可靠性由 `sending_queue` + `retry_on_failure` + `timeout` 提供；丢弃多发生在入队失败而非重试失败。

| exporter | 用途 | 要点 |
|---|---|---|
| `otlp` / `otlphttp` | OTLP gRPC / HTTP 上报 | 默认目标 `localhost:4317` / `4318`；跨网段配 TLS |
| `prometheus` | 暴露 `/metrics` 供拉取 | pull 模型；exemplar 需 `enable_open_metrics: true` |
| `debug` | 本地观察数据 | `verbosity: detailed` 打印完整载荷；生产慎用 |
| `file` | 落盘 JSON | `path` 指定输出；适合旁路对账与灰度验证 |

后端要点：Loki 走 `otlphttp` 的 logs，依赖 `service.name` 与 Pod 标签建索引；ClickHouse 常经 OTLP HTTP 网关或 Kafka 中转，按 `trace_id` 分区、时间排序；Elasticsearch 走 HTTP 批量接口，注意索引 cardinality 与 `_source` 敏感字段。

默认值（截至 2026-11，以 exporter helper 为准）：

| 配置键 | 默认值 | 含义 |
|---|---|---|
| `sending_queue.enabled` | `true` | 队列开关 |
| `sending_queue.queue_size` | `1000` | 容量，单位由 `sizer` 决定 |
| `sending_queue.num_consumers` | `10` | 并发出队消费者数 |
| `sending_queue.block_on_overflow` | `false` | `false` 时队列满即拒收 |
| `retry_on_failure.enabled` | `true` | 失败重试开关 |
| `retry_on_failure.initial_interval` | `5s` | 首次重试退避 |
| `retry_on_failure.max_interval` | `30s` | 退避上限 |
| `retry_on_failure.max_elapsed_time` | `300s` | 单次请求最长重试时间 |
| `timeout` | `5s` | 单次发送超时 |

队列满时默认拒收并计入 `otelcol_exporter_enqueue_failed_*`；`block_on_overflow: true` 把压力回传上游但拖慢 receiver。`sizer` 可选 `requests` / `items` / `bytes`；持久队列需 `sending_queue.storage` 加 `file_storage` 扩展。后端返回 5xx 时多副本同步退避会形成二次洪峰，需配合 `max_elapsed_time`、后端限流与入口降速。

### 3.8 connectors

**结论**：connector 让一份数据两种用途，不必再起一套采集；状态化组件要求同一 trace 落在同一实例。

- `span_metrics`（旧名 `spanmetrics` 已弃用，截至 2026-11）从 Span 生成 RED 指标（calls / duration / events），`metrics_flush_interval` 控刷新；`service_graph`（旧名 `servicegraph` 已弃用）按 client / server Span 配对生成拓扑边，输出 `traces_service_graph_request_total` 等序列。
- `routing` 按 OTTL `condition` 分发到不同 pipeline，主要键为 `table`、`default_pipelines`、`action: move | copy`；旧键 `from_attribute` / `match_once` 已移除。`count` 对 Span / Log / 数据点计数生成指标；`forward` 在 pipeline 间转发同名信号。
- 判断标准：数据已是 OTLP 且只需派生另一种信号时用 connector；来源协议不同或需独立生命周期时再起独立 Collector。

### 3.9 Exemplar 与关联

**结论**：Collector 是 trace 与 metric / log 之间的桥，exemplar 与日志字段把指标样本、日志行反向指回具体链路。

- trace_id 进入 exemplar：SDK 记录指标时附带 Span 上下文 → OTLP Metric 的 exemplar 携带 `trace_id` / `span_id` → `prometheus` exporter 暴露。截至 2026-11，exemplar **仅在 OpenMetrics 格式导出**，且只针对 histogram 与单调 sum，需 `enable_open_metrics: true`，原生 histogram 暂不支持。
- 日志带 trace_id：应用从 `span.SpanContext()` 取 `TraceID().String()` 写入字段；或由 `transform` 从上下文注入 `log.attributes`。
- Collector 一端用 `span_metrics` 把 Span 变指标，一端用 `resource` 统一 `service.name`，让 exemplar 指向的 trace 能在 Tempo 命中、指标标签能在 Prometheus 聚合。
- 若 SDK head sampling 未采样该 trace，exemplar 指向的链路在后端不存在；保底采样率与 tail sampling 需协同设计。

### 3.10 自监控与容量

**结论**：先开自监控与探针，再调内存、批大小、队列，最后扩缩容。

- 内部指标经 `service.telemetry.metrics` 暴露 `/metrics`，重点看导出速率、`otelcol_exporter_queue_size`、`otelcol_exporter_enqueue_failed_*`、`otelcol_processor_batch_batch_send_size`。`health_check` 默认 `0.0.0.0:13133`，`pprof` 默认 `0.0.0.0:1777`，`zpages` 默认 `0.0.0.0:55679`（截至 2026-11）。

```yaml
extensions:
  health_check: {endpoint: 0.0.0.0:13133}
  pprof: {endpoint: 0.0.0.0:1777}
service:
  extensions: [health_check, pprof]
  telemetry:
    logs: {level: info}
    metrics: {level: detailed}
```

- 调参顺序：`GOMEMLIMIT`（约容器 limit 的 80%）→ `memory_limiter.limit_mib` → `batch.send_batch_size` / `timeout` → `sending_queue.queue_size` / `num_consumers` → 副本数。
- 扩容信号：持续限流拒绝、入队失败速率上升、导出延迟 P99 抬高、队列长期接近满、CPU 持续高于 70%。后端写入慢时先确认后端吞吐，盲目加 Gateway 副本只会放大重试压力。

---

## 4. 使用实战（Go）

### 4.1 最小可用配置

otlp receiver → memory_limiter + batch → debug exporter。保存为 `otelcol-config.yaml`，用 `otelcol-contrib --config=otelcol-config.yaml` 启动。

```yaml
receivers:
  otlp:
    protocols:
      grpc: {endpoint: 0.0.0.0:4317}
      http: {endpoint: 0.0.0.0:4318}
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 400
    spike_limit_mib: 80
  batch: {send_batch_size: 512, timeout: 5s}
exporters:
  debug: {verbosity: detailed}
service:
  telemetry:
    logs: {level: info}
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
```

`memory_limiter` 排第一，`batch` 在其后。`debug` 只用于验证链路是否打通，换成 `otlphttp` 即接后端。容器运行：`docker run --rm -p 4317:4317 -p 4318:4318 -v "$(pwd)/otelcol-config.yaml:/etc/otelcol-contrib/config.yaml" otel/opentelemetry-collector-contrib:0.166.0`

### 4.2 Gateway 配置

中心 Gateway 负责 tail sampling 与统一出口；Agent 侧通过 `load_balancing` exporter 按 `traceID` 一致性哈希，把同一条 trace 的 Span 送到同一副本。

```yaml
receivers:
  otlp:
    protocols:
      grpc: {endpoint: 0.0.0.0:4317}
extensions:
  health_check: {endpoint: 0.0.0.0:13133}
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 2048
    spike_limit_mib: 400
  resource:
    attributes:
      - {key: deployment.environment, value: prod, action: upsert}
  attributes:
    actions:
      - {key: http.user_agent, action: delete}
  tail_sampling:
    decision_wait: 10s
    num_traces: 100000
    expected_new_traces_per_sec: 10000
    policies:
      - {name: keep-errors, type: status_code, status_code: {status_codes: [ERROR]}}
      - {name: keep-slow, type: latency, latency: {threshold_ms: 1000}}
      - {name: baseline, type: probabilistic, probabilistic: {sampling_percentage: 5}}
  batch: {send_batch_size: 1024, timeout: 5s}
exporters:
  otlphttp:
    endpoint: https://tempo.example.com:4318
    timeout: 10s
    sending_queue: {enabled: true, queue_size: 10000, num_consumers: 20}
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s
service:
  extensions: [health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, attributes, tail_sampling, batch]
      exporters: [otlphttp]
```

Agent 侧前置路由（旧名 `loadbalancing` 已弃用，截至 2026-11 用 `load_balancing`）：

```yaml
exporters:
  load_balancing:
    routing_key: traceID
    resolver:
      k8s: {service: gateway.otel.svc.cluster.local, ports: [4317]}
```

Gateway 至少 3 副本；所有副本加载同一份配置，resolver 解析出的后端列表一致，哈希结果才稳定。`decision_wait` 决定端到端延迟下限，调大更准、调小会漏掉慢链路末端。该 exporter 按哈希路由而非实时负载轮询，扩缩容期间哈希环变化会短时影响配对。

### 4.3 spanmetrics connector 生成 RED 指标

同一份 Span 既进 Tempo，又派生 RED 指标进 Prometheus，无需第二套采集。

```yaml
receivers:
  otlp:
    protocols:
      grpc: {endpoint: 0.0.0.0:4317}
connectors:
  span_metrics:
    metrics_flush_interval: 15s
    dimensions:
      - {name: http.method, default: ""}
      - {name: http.status_code}
    histogram:
      explicit: {buckets: [2ms, 10ms, 50ms, 100ms, 500ms, 1s, 5s]}
exporters:
  otlphttp: {endpoint: https://tempo.example.com:4318}
  prometheus: {endpoint: 0.0.0.0:8889}
service:
  pipelines:
    traces/in: {receivers: [otlp], exporters: [otlphttp, span_metrics]}
    metrics/red: {receivers: [span_metrics], exporters: [prometheus]}
```

生成 calls / duration / events 三类指标，名称前缀以所用版本输出为准，截至 2026-11 常见为 `traces_span_metrics_*`。`dimensions` 的键取自 Span 或 Resource 属性，高基数属性（用户 ID、原始 URL）会导致序列爆炸，先规整再加。Prometheus 抓取 `0.0.0.0:8889/metrics`；`service_graph` 接法相同，traces 出口加 connector，再开一条 metrics pipeline 作入口。

### 4.4 K8s 部署

Helm chart `open-telemetry/opentelemetry-collector` 关键 values：`mode: daemonset` 或 `mode: deployment`、`image.repository`、`image.tag`、`config`、`resources`、`ports`、`extraEnv`。

Agent（DaemonSet）要点：

```yaml
mode: daemonset
image: {repository: otel/opentelemetry-collector-contrib, tag: "0.166.0"}
ports:
  grpc: {enabled: true, containerPort: 4317}
  http: {enabled: true, containerPort: 4318}
resources:
  limits: {cpu: 500m, memory: 512Mi}
  requests: {cpu: 100m, memory: 128Mi}
config:
  receivers:
    otlp:
      protocols:
        grpc: {endpoint: 0.0.0.0:4317}
  exporters:
    load_balancing:
      routing_key: traceID
      resolver:
        k8s: {service: gateway.otel.svc.cluster.local, ports: [4317]}
  service:
    pipelines:
      traces: {receivers: [otlp], exporters: [load_balancing]}
```

Gateway 另用一套 values：`mode: deployment`、副本 3 起、配置用 4.2 版本；探针接 `health_check` 的 13133 端口。`terminationGracePeriodSeconds` 要覆盖 `decision_wait` 与队列排空时间，SIGTERM 触发优雅退出，过早强杀会丢在途 trace。Agent 的 hostPath 只挂只读路径给 `filelog`，RBAC 仅授予 `k8s_cluster` 最小权限；用 `podDisruptionBudget` 保证滚动升级时留有可做一致性哈希的副本。

### 4.5 多租户路由与脱敏

按 Resource 属性分流到不同 exporter，导出前删除敏感属性。

```yaml
receivers:
  otlp:
    protocols:
      grpc: {endpoint: 0.0.0.0:4317}
connectors:
  routing:
    error_mode: ignore
    default_pipelines: [traces/other]
    table:
      - {condition: 'resource.attributes["tenant.id"] == "tenant-a"', action: copy, pipelines: [traces/tenant_a]}
      - {condition: 'resource.attributes["tenant.id"] == "tenant-b"', pipelines: [traces/tenant_b]}
processors:
  redaction:
    allow_all_keys: true
    blocked_key_patterns: [".*token.*", ".*api_key.*"]
    blocked_values: ["4[0-9]{12}(?:[0-9]{3})?"]
    summary: silent
  transform:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - 'replace_pattern(log.body, "(?i)password=[^\s]+", "password=***")'
exporters:
  otlphttp/tenant_a: {endpoint: https://tenant-a.example.com:4318}
  otlphttp/tenant_b: {endpoint: https://tenant-b.example.com:4318}
  file/other: {path: /var/log/otel/unrouted.json}
service:
  pipelines:
    traces/in: {receivers: [otlp], exporters: [routing]}
    traces/tenant_a: {receivers: [routing], processors: [redaction], exporters: [otlphttp/tenant_a]}
    traces/tenant_b: {receivers: [routing], processors: [redaction], exporters: [otlphttp/tenant_b]}
    traces/other: {receivers: [routing], exporters: [file/other]}
    logs/in: {receivers: [otlp], processors: [redaction, transform], exporters: [file/other]}
```

`routing` 用 OTTL 条件与 `table` 表达路由，`action: copy` 保留数据继续匹配，默认 `move` 会移出后续判断。`redaction` 处理属性，字符串形式的 `log.body` 不属于属性，需 `transform` 单独处理。`summary: silent` 关闭审计属性，避免脱敏清单本身泄露字段名。租户隔离不仅靠路由，后端认证、TLS 与字段白名单同样必要。

### 4.6 Go 侧接入对照

SDK 只负责把 Span 送到本地 Collector；采样、脱敏、路由全部交给管道。

```go
package main

import (
    "context"
    "log/slog"

    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    semconv "go.opentelemetry.io/otel/semconv/v1.26.0"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    "go.uber.org/zap"
)

func main() {
    exp, err := otlptracegrpc.New(context.Background())
    if err != nil {
        panic(err)
    }
    res, _ := resource.Merge(resource.Default(), resource.NewWithAttributes(
        semconv.SchemaURL, semconv.ServiceName("checkout"),
    ))
    tp := sdktrace.NewTracerProvider(sdktrace.WithBatcher(exp), sdktrace.WithResource(res))
    defer func() { _ = tp.Shutdown(context.Background()) }()
    otel.SetTracerProvider(tp)

    ctx, span := otel.Tracer("checkout").Start(context.Background(), "create-order")
    defer span.End()

    traceID := span.SpanContext().TraceID().String()
    slog.Info("order created", "trace_id", traceID)
    logger, _ := zap.NewProduction()
    defer func() { _ = logger.Sync() }()
    logger.Info("order created", zap.String("trace_id", traceID))
    _ = ctx
}
```

环境变量（gRPC 4317；HTTP 把协议改成 `http/protobuf` 并指向 4318）：

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_SERVICE_NAME=checkout
export OTEL_RESOURCE_ATTRIBUTES=deployment.environment=prod
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

`semconv` 目录带版本号，按所用 SDK 版本选择，与 [OpenTelemetry 篇](../opentelemetry/opentelemetry-guide.md)的初始化保持一致。SDK 侧 `ParentBased(TraceIDRatioBased(...))` 做保底 head sampling，Collector 侧 tail sampling 补采错误 / 慢链路。`trace_id` 同时写进 slog 与 Zap，Loki 侧可按该字段跳到 Tempo。`Shutdown` 必须调用，确保退出前把批次冲刷出去。

### 4.7 配置校验与灰度

配置改动先校验、再单实例灰度、最后全量；观察丢弃率与延迟。

```bash
otelcol-contrib validate --config=./otelcol-config.yaml
otelcol-contrib components | grep -E 'tail_sampling|span_metrics|load_balancing'
```

1. `validate` 只检查结构与键名，不验证后端连通性；连通性需在灰度实例验证。
2. `components` 列出该发行版实际包含的组件与稳定级别；contrib 才含 `tail_sampling` 等组件。
3. 单实例灰度对比接收 / 导出速率、`otelcol_exporter_enqueue_failed_*` 与导出延迟 P99。
4. tail sampling 策略变更先看命中率再调 `decision_wait`；策略过宽会让后端容量瞬间翻倍。
5. 保留上一版 config 与镜像 tag，配置与镜像一起版本化，避免「同一 tag 不同行为」。

---

## 5. 版本与生态

**结论**：core 与 contrib 同版本号同步发布；发行版决定可用组件范围，组件稳定级别决定升级风险。

| 发行版 | 包含内容 | 适用 |
|---|---|---|
| `otelcol` (core) | otlp、batch、memory_limiter 等核心组件 | 只需 OTLP 转发与基础加工 |
| `otelcol-contrib` | core 加社区组件，如 tail_sampling、filelog、span_metrics | 绝大多数生产场景 |
| `otelcol-k8s` | 面向 Kubernetes 的精简组件集 | K8s 专用、镜像体积敏感 |
| 定制构建 | 用 Collector Builder 按需裁剪组件 | 镜像瘦身、合规白名单 |

截至 2026-11 主线在 v0.16x，`v0.163.0`（10 月中）、`v0.164.0`（10-26）、`v0.165.0`（11-07）、`v0.166.0`（11-24），大致每两周一个 minor，偶有 patch；升级前读 changelog。组件稳定性分 `development` / `alpha` / `beta` / `stable`，每个组件 README 标注状态，整体状态为 `mixed`。命名迁移：`spanmetrics` → `span_metrics`、`servicegraph` → `service_graph`、`loadbalancing` → `load_balancing`，旧名仍可用但已弃用。Fluent Bit 是轻量日志代理、插件偏日志和过滤，Collector 统一三信号且配置模型一致；Vector 变换表达力强、偏日志与指标，Collector 优势是 OTLP 原生与 semconv 统一；厂商商业发行版提供托管控制面、预置仪表盘与 SLA，代价是白名单锁定与升级受控。生态趋势：组件稳定化持续推进；OTTL 成为通用改写语言（`transform`、`routing`、tail sampling 条件共用）；confmap 支持多文件、环境变量、HTTP URI 合并；OpAMP 用于远程管理 Collector fleet（截至 2026-11）。

---

## 6. 常见坑与最佳实践

### 6.1 配置类

1. **memory_limiter 没排第一 → OOM 或数据丢失**。症状：高峰时 OOMKilled 或 receiver 报 `data refused`。根因：限流器在 `batch` / `transform` 之后，数据已占内存才被拒绝，背压传不回 receiver。对策：固定 `processors: [memory_limiter, ...]`，并设 `GOMEMLIMIT` 约为容器 limit 的 80%。
2. **改 Resource 导致后端看不到服务名**。症状：服务名变成 `unknown_service` 或旧值。根因：`resource` processor 覆盖或删除 `service.name`，或 SDK 未设 `OTEL_SERVICE_NAME`。对策：只在一处定名，用 `action: upsert` 显式写入，导出前用 `debug` 校验。
3. **batch 与 sending_queue.batch 同时开启 → 延迟翻倍、内存上涨**。症状：导出延迟 P99 增加、队列长期偏高。根因：processor 与 exporter helper 各自缓存一批。对策：二选一，默认用 `batch` processor，按元数据分区时再评估 `sending_queue.batch`。
4. **组件定义了却没在 service 引用 → 配置生效但没数据**。症状：`validate` 通过但 receiver 无流量。根因：顶层定义未写入 `service.pipelines`，或 confmap 合并时后一个文件把 `processors:` 置为 null。对策：核对 `service` 段，空映射写 `{}` 而非留空键。
5. **配置改动没有校验直接发布 → 启动失败或静默丢数据**。症状：CrashLoopBackOff，或字段被忽略但无报错。根因：跳过 `validate`，键名与该发行版组件版本不匹配。对策：CI 加 `otelcol-contrib validate --config=...`，用 `components` 核对组件，配置与镜像同版本化。

### 6.2 采样类

6. **tail sampling 在 agent 层做 → 采样失真**。症状：慢链路与错误链路大量漏采。根因：Agent 只见本机 Span，决策基于局部树。对策：Agent 只做轻量加工，tail sampling 放到汇聚后的 Gateway。
7. **Gateway 多实例未按 traceID 一致性哈希 → 同一 trace 被拆散**。症状：服务图缺边、采样命中率不稳。根因：按轮询或 `service` 路由。对策：前置 `load_balancing` exporter、`routing_key: traceID`，各副本配置与 resolver 列表一致。
8. **decision_wait / num_traces 太小 → 慢链路末端 Span 丢失**。症状：错误率与 P99 采样结果偏低。根因：等待窗口短于链路时长，`num_traces` 溢出淘汰 pending trace。对策：`decision_wait` 覆盖 P99 延迟，按峰值并发估算 `num_traces`。
9. **policies 缺 fallback 或误用 drop → 全量或空采**。症状：采样率接近 100% 或 0。根因：`drop` 覆盖采样决策，未配 `probabilistic` 保底，组合策略优先级理解偏差。对策：显式列出 `status_code` / `latency` / `probabilistic`，灰度期用 `debug` 观察命中。

### 6.3 导出类

10. **batch 与 queue 同时太大 → 吃爆内存**。症状：内存缓慢爬升直到被限流或 OOM。根因：`send_batch_size` × `queue_size` × `num_consumers` 远超容器 limit。对策：按峰值吞吐估算单批字节数再反推队列容量，`memory_limiter` 兜底但不替代 sizing。
11. **exporter 重试造成后端雪崩 → 故障放大**。症状：后端短暂 5xx 后完全不可恢复。根因：多副本同步退避重试，`max_elapsed_time` 过长。对策：限制 `max_elapsed_time`，后端加限流，启用持久队列，扩容前先降入口速率。
12. **日志脱敏漏掉 body → 敏感信息直达后端**。症状：属性已掩码但 Loki / ES 仍见手机号、密码。根因：`redaction` 主要针对属性，字符串 `log.body` 不当作属性处理，结构化 map 才进 body 审计。对策：用 `transform` 的 OTTL 处理 `log.body`，或让应用输出结构化 body。
13. **后端不可用导致队列溢出、静默丢数据 → 监控无感**。症状：链路空洞、Collector 无错误日志。根因：`block_on_overflow: false` 时入队失败直接拒收，计数在内部指标。对策：监控 `otelcol_exporter_enqueue_failed_*` 与队列长度，必要时开持久队列。

### 6.4 运维类

14. **Collector 自身不可观测 → 故障定位靠猜**。症状：链路没了但 Collector 无日志无指标。根因：未配 `service.telemetry.metrics` 与 `health_check`。对策：开 `/metrics`、13133 探针、pprof，把自身指标纳入 Prometheus 告警。
15. **探针与优雅退出不当 → 重启丢在途数据**。症状：滚动更新后短暂链路缺失，Gateway 重启后 pending trace 消失。根因：`terminationGracePeriodSeconds` 短于 `decision_wait` 与队列排空时间。对策：grace period 覆盖等待窗口，探针在队列排空后才转 NotReady。
16. **GOMEMLIMIT 与容器 limit 不匹配 → 限流器失效**。症状：配了 `memory_limiter` 仍频繁触顶或被 OOMKilled。根因：Go runtime 不知容器上限，GC 不及时，`limit_mib` 高于实际可用。对策：`GOMEMLIMIT` 设为容器 limit 约 80%，`limit_mib` 与之协调，确认 cgroup 可见。

---

## 7. 选型对比

**结论**：Collector 换来后端可替换与状态化处理能力；小系统直连更省事。

| 维度 | SDK 直连后端 | Collector gateway | Fluent Bit | Vector | 厂商商业发行版 |
|---|---|---|---|---|---|
| 部署复杂度 | 最低，无额外组件 | 中，需部署与扩缩容 | 中，日志专用代理 | 中，需学习配置模型 | 低到中，托管控制面 |
| 组件生态 | 仅 SDK 支持的 exporter | OTLP 原生，四类组件齐全 | 插件多，偏日志 | 丰富，偏日志与变换 | 受白名单约束 |
| 采样能力 | 仅 head sampling | head + tail + 组合策略 | 有限 | 有限 | 通常内置 |
| 协议转换 | 弱 | 强，多协议进多协议出 | 偏日志协议 | 偏日志与指标协议 | 强但封闭 |
| 背压 | 依赖 SDK 与后端 | 队列、重试、限流齐全 | 有缓冲，能力中等 | 有缓冲与磁盘队列 | 通常完善 |
| 可观测性 | 取决于 SDK | 自身指标、探针、pprof | 需外接监控 | 需外接监控 | 控制面内置 |
| 锁定风险 | 后端锁定 | 低，配置换后端 | 低 | 低 | 高 |
| 适用规模 | 小系统、PoC | 中大型、多后端 | 日志量大、边缘节点 | 日志管道复杂 | 企业级、需 SLA |

一句话决策：需要 tail sampling、多后端路由、协议转换或统一脱敏时选 Collector gateway；只要「把 Span 送到一个后端」就 SDK 直连。什么时候不需要 Collector：开发与测试环境、单一后端且无采样需求、平台已提供等效采集层、数据量小到后端可直承受。对应到仓库组合：[OpenTelemetry 篇](../opentelemetry/opentelemetry-guide.md)的 SDK 直连 OTLP 示例足够起步；引入 [Prometheus](../prometheus/prometheus-guide.md) 与 [Loki](../loki/loki-guide.md) 后再加 Collector 做分流与关联。
