# Grafana Loki 技术介绍与使用指南（Go 日志检索）

> 只索引标签、不索引正文的日志系统：用对象存储 + 轻量标签索引把日志成本压到 ES 的零头，靠 LogQL 与 Zap / OpenTelemetry 打通排障链路。
> 上游：<https://github.com/grafana/loki>　|　主线：**3.x**（整理于 2026-11）　|　采集端：Grafana Alloy / Fluent Bit / OTel Collector（**Promtail 已进入维护期**）
> 协议：AGPLv3；具体版本以上游最新 release 为准。

---

## 1. 项目简介

[Zap 篇](../zap/zap-guide.md) 解决「应用怎么输出结构化日志」，[Elasticsearch 篇](../elasticsearch/elasticsearch-guide.md) 解决「日志怎么被全文检索」，Loki 走的是第三条路：**不给日志正文建倒排索引，只给标签建索引**。

这个取舍换来的是成本：日志原始数据压缩后直接扔进对象存储，索引只有「哪些标签组合对应哪些 chunk」。代价是**按正文搜索是查询时的暴力扫描**，必须先靠标签把范围缩到足够小。

- **适用场景**：K8s / 容器日志集中检索、与 Prometheus + Grafana 组成统一可观测栈、日志量大但查询以「某个服务/某段时间」为主、成本敏感
- **不适合**：需要任意关键词的毫秒级全文检索（用 [ES](../elasticsearch/elasticsearch-guide.md)）、需要复杂相关性与排序、日志内容要做聚合分析报表（用 [ClickHouse](../clickhouse/clickhouse-guide.md)）、高基数字段（trace_id、user_id）必须作为检索维度

> 与 [Prometheus 篇](../prometheus/prometheus-guide.md) 是同一套标签哲学：指标用 `metric{labels}`，日志用 `{labels}`。**两者标签规范统一，`service.name` / `app` / `env` 一致，才能从告警曲线一键跳到日志**。

### 安装与本地起服务

```bash
docker run --rm -d --name loki -p 3100:3100 \
  -v "$(pwd)/loki-config.yaml:/etc/loki/local-config.yaml" \
  grafana/loki:3 make local-config
curl -G http://localhost:3100/ready
```

### 最小可运行示例

```go
// 应用侧唯一要做的事：把结构化日志写到 stdout，交给采集器
package main

import (
    "log/slog"
    "os"
)

func main() {
    h := slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo})
    logger := slog.New(h).With(
        slog.String("service.name", "checkout-api"), // 与 Prometheus / OTel 统一
        slog.String("env", "prod"),
    )
    logger.Info("order created",
        slog.String("order_id", "A1001"),
        slog.String("trace_id", "4bf92f3577b34da6a3ce929d0e0e4736"),
        slog.Int("amount", 12800))
}
```

```logql
{app="checkout-api"} |= "order created" | json | amount > 10000
```

> ⚠️ **Loki 标签名只接受 `[a-zA-Z_][a-zA-Z0-9_]*`，不能含点**：OTel 语义约定里的 `service.name` 必须在采集端映射成 `app` / `service_name`，否则无法作为标签。正文里保留原名即可。
>
> 用 [Zap 篇](../zap/zap-guide.md) 的 `zap.NewProduction()` 或 [slog 篇](../slog/slog-guide.md) 都可以，**关键是输出 JSON 到 stdout**，别写文件——容器日志由采集器统一收走。

---

## 2. 功能特性总览

| 能力 | 说明 |
|---|---|
| 索引模型 | **只索引标签**；标签集唯一确定一条「流（stream）」，正文不建倒排 |
| 存储 | chunk（压缩的日志块）放对象存储（S3 / GCS / Azure / [MinIO](../minio/minio-guide.md)）；index（TSDB）记录 label → chunk 映射 |
| 写入路径 | Distributor → Ingester（内存 chunk + WAL）→ flush 到对象存储 |
| 查询路径 | Query Frontend / Querier：按标签定位 chunk → 下载 → 查询时过滤正文，可并行与分片 |
| 查询语言 | **LogQL**：流选择器 + 行过滤器 + 解析器 + 标签/行格式化；另有指标查询 |
| 解析器 | `json` / `logfmt` / `regexp` / `pattern` / `unpack`，在查询时把正文提取成临时标签 |
| 指标能力 | `rate` / `count_over_time` / `sum by(...)` 直接对日志算速率，可生成告警 |
| 生命周期 | compactor 合并索引、retention 按流/全局过期删除、schema 分版本演进 |
| 多租户 | `X-Scope-OrgID` 租户隔离；`auth_enabled: true` 时必填 |
| 部署形态 | 单二进制（all-in-one，开发）/ **可伸缩微服务模式**（生产） |
| 生态 | Grafana 数据源、logcli、Alertmanager 规则、原生 OTLP 日志摄入（3.x） |

---

## 3. 核心概念与原理

### 3.1 只索引标签：为什么便宜

```
一行日志 = 时间戳 + 标签集 + 正文

{app="checkout", env="prod", level="info"}  → 一条 stream
{"msg":"order created","order_id":"A1001","trace_id":"..."}  → 正文（不建索引）

索引里只有：这组标签 → 哪些 chunk（含时间范围）
正文全部压缩进 chunk，躺在对象存储里
```

- **写放大极小**：不需要像 ES 那样为正文分词、构建倒排、维护 doc_values
- **存储成本低一个数量级**：压缩日志块 + 便宜的对象存储
- **代价**：查 `|= "error"` 时要把候选 chunk 拉出来做 grep 式过滤；没有标签剪枝就等于全量扫描

所以 Loki 的性能公式是：**候选 chunk 数量 ≈ 标签选择度 × 时间范围**。标签选得越宽、时间越长，查询越慢。

### 3.2 数据路径

```
采集器 (Alloy / Fluent Bit)
   │ 批量 push  /loki/api/v1/push
   ▼
Distributor  ──校验、按 stream 哈希、按复制因子分发──►
   ▼
Ingester     内存构建 chunk + WAL（防崩溃丢失）
   │ 达到 chunk 大小 / 超时 / flush 触发
   ▼
对象存储 (chunks) + Index (TSDB, 记录 label→chunk)
   │
   ▼
Compactor    合并索引、执行 retention 删除过期数据
```

### 3.3 查询路径与两段式 LogQL

```
Query Frontend（拆分时间片、缓存、并发限制）
   ▼
Querier  ── 用流选择器查 index，缩小到 chunk 集合 ──► 对象存储
   ▼ 下载 chunk，解压，逐行应用过滤器 / 解析器
结果返回
```

LogQL 查询由两段组成：

```logql
{app="checkout", env="prod"}          ← ① 流选择器：只用标签，走索引（最关键）
  |= "error" !~ "healthz"             ← ② 行过滤器：扫描正文，廉价但不过索引
  | json                              ← ③ 解析器：把 JSON 字段提取成临时标签
  | level="error" | duration_ms > 500 ← ④ 标签过滤（解析后才可用）
  | line_format "{{.msg}}"            ← ⑤ 输出格式化
```

**把能下推的条件尽量放进 ①**，是 Loki 查询优化的第一原则。解析器里的字段不能直接当流选择器用（它们不在索引里）。

### 3.4 与 Elasticsearch 的根本差异

| | Loki | Elasticsearch |
|---|---|---|
| 索引对象 | 标签（元数据） | 正文分词 + doc_values |
| 写入成本 | 低（追加压缩块） | 高（分词、构建倒排、refresh/merge） |
| 存储成本 | **低**（对象存储 + 压缩） | 高（多份索引结构 + JVM 堆） |
| 任意关键词检索 | 慢（查询时扫描） | **快** |
| 相关性排序 / 聚合 | 弱 | **强** |
| 运维复杂度 | 中（对象存储 + 多组件） | 高（JVM 调优、分片、ILM） |

一句话：**Loki 是「按服务/时间找日志」，ES 是「按内容找日志」**。多数排障场景属于前者，所以 Loki 在 K8s 日志场景性价比更高。

### 3.5 高基数：Loki 的头号事故

**每个唯一的标签组合 = 一条独立 stream**，每条 stream 都有自己的 chunk 序列与内存开销。把 `trace_id`、`user_id`、`request_id`、原始 URL 做成标签，会瞬间生成几百万条流：

- Ingester 内存被打满、chunk 切得极碎
- 索引膨胀、查询变慢
- 触发 `per_stream_rate_limit` / `max_streams_per_user` 后开始丢日志

正确做法：**高基数字段留在正文**（用 `| json | trace_id="..."` 在查询时过滤），标签只放低基数枚举（`app`、`env`、`level`、`cluster`、`namespace`、`pod` 的模板名）。

### 3.6 结构化元数据（structured metadata）

3.x 支持把 `trace_id` 这类高基数字段作为「结构化元数据」随 chunk 存储但**不进索引**——既能随日志保留、可在查询里过滤，又不会造成流爆炸。这是替代「正文解析」与「高基数标签」的第三条路，也是接 [OpenTelemetry 篇](../opentelemetry/opentelemetry-guide.md) 的推荐方式。

---

## 4. 使用实战

### 4.1 本地配置（开发用）

```yaml
# loki-config.yaml
auth_enabled: false
server:
  http_listen_port: 3100
common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem      # 生产改 s3 / s3-compatible
      schema: v13
      index:
        prefix: index_
        period: 24h
limits_config:
  retention_period: 168h           # 7 天；不设会无限增长
compactor:
  working_directory: /loki/compactor
  retention_enabled: true
```

> 生产必须改三处：`object_store` 换成 S3 / [MinIO](../minio/minio-guide.md)、`replication_factor: 3`、`ring.kvstore` 换 consul/etcd 并启用可伸缩部署模式。`filesystem + inmemory ring` 只能用于本地。

### 4.2 采集：Grafana Alloy（Promtail 的继任者）

```alloy
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

loki.source.docker "default" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.docker.containers.targets
  forward_to = [loki.process.json.receiver]
}

loki.process "json" {
  stage.json {
    // 左边是 Loki 合法标签名，右边是日志正文里的字段路径
    expressions = { level = "level", msg = "msg", app = "service.name" }
  }
  stage.labels {
    values = { level = "", app = "" }       // 只提升低基数字段为标签
  }
  forward_to = [loki.write.local.receiver]
}

loki.write "local" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

> K8s 环境通常用 Alloy 的 `discovery.kubernetes` + `loki.source.kubernetes` 自动附加 `namespace` / `pod` / `container` 标签；**注意 pod 名带随机后缀时基数会随发布次数增长**，用 `pod` 的 owner（Deployment 名）更稳。多行日志（Java 异常栈）要在采集端配置 `stage.multiline` 合并。

### 4.3 LogQL 常用查询速查

```logql
# 某服务最近的错误（先用标签剪枝，再过滤正文）
{app="checkout-api", env="prod"} |= "error" !~ "healthz"

# 解析 JSON 后按字段过滤（字段在正文，不在索引）
{app="checkout-api"} | json | level="error" | duration_ms > 500

# 提取指定 trace_id 的全链路日志（呼应 OpenTelemetry 篇）
{app=~"checkout-api|payment-api"} | json | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

# 从日志生成指标：每分钟 5xx 错误数
sum(count_over_time({app="checkout-api"} | json | status >= 500 [1m])) by (app)

# 错误的速率（可直接做告警规则）
sum(rate({app="checkout-api"} |= "level=error" [5m])) by (app)

# 正则提取 + 格式化输出
{app="nginx"} | regexp `(?P<ip>\S+) .* (?P<status>\d{3})` | status >= 500
              | line_format "{{.ip}} -> {{.status}}"
```

### 4.4 告警规则

```yaml
# rules/fake/rules.yaml
groups:
  - name: app-logs
    rules:
      - alert: HighErrorLogRate
        expr: sum(rate({app="checkout-api"} | json | level="error" [5m])) > 1
        for: 10m
        labels: {severity: warning}
        annotations:
          summary: "checkout-api error logs > 1/s for 10m"
          dashboard_url: "http://grafana/explore?..."   # 跳回日志
```

Loki Ruler 把结果发给 Alertmanager，与 [Prometheus 篇](../prometheus/prometheus-guide.md) 的告警共用同一套分组/静默策略。

### 4.5 Go 侧：查询 Loki（标准库即可）

```go
package logs

import (
    "context"
    "encoding/json"
    "fmt"
    "net/http"
    "net/url"
    "time"
)

type Result struct {
    Data struct {
        Result []struct {
            Stream map[string]string `json:"stream"`
            Values [][]string        `json:"values"` // [ts, line]
        } `json:"result"`
    } `json:"data"`
}

func Query(ctx context.Context, lokiURL, query string, since time.Duration) (*Result, error) {
    q := url.Values{}
    q.Set("query", query)
    q.Set("limit", "100")
    q.Set("since", since.String())
    req, err := http.NewRequestWithContext(ctx, http.MethodGet,
        lokiURL+"/loki/api/v1/query_range?"+q.Encode(), nil)
    if err != nil { return nil, err }
    resp, err := http.DefaultClient.Do(req)
    if err != nil { return nil, err }
    defer resp.Body.Close()
    if resp.StatusCode != http.StatusOK {
        return nil, fmt.Errorf("loki query: %s", resp.Status)
    }
    var out Result
    return &out, json.NewDecoder(resp.Body).Decode(&out)
}
```

> 应用一般**不要直接向 Loki 推日志**（会让 Loki 成为业务链路的同步依赖）。正确做法是 stdout + 采集器异步上报，与 [Docker/K8s 篇](../docker-k8s/docker-k8s-guide.md) 的「容器只写 stdout」一致。

### 4.6 从日志跳到链路

在 Grafana 里给 Loki 数据源配置 **derived field**：从 `trace_id` 正则提取值，指向 Tempo / Jaeger 数据源。这样在日志行上点一下就能打开 [OpenTelemetry](../opentelemetry/opentelemetry-guide.md) 的完整调用链——三支柱闭环的最后一步。

```bash
# 命令行排查
logcli query '{app="checkout-api"} |= "error"' --since=1h --limit=50
logcli labels app
```

### 4.7 高基数事故复盘：一次 stream 爆炸

**背景**：业务为了「按接口查日志」，在采集端把 access log 的 `path`（含路径参数）和 `user_id` 提成了标签。发布 20 分钟后，Ingester 内存从 30% 涨到 92%，多个租户开始报 `429 Too Many Outstanding Requests`。

**现场证据**（顺序即排查顺序）：

```bash
# 1. 流数量是否异常：应随服务数线性增长，而不是随请求数增长
curl -s localhost:3100/metrics | grep -E 'loki_ingester_streams_created_total|loki_ingester_memory_streams'

# 2. 是否已开始丢样本，以及丢的原因
curl -s localhost:3100/metrics | grep loki_discarded_samples_total

# 3. 哪几个标签贡献了最多的流
logcli series '{env="prod"}' --since=1h --analyze-labels
```

```text
loki_ingester_memory_streams                    2,143,882   ← 正常应 < 5,000
loki_ingester_streams_created_total 速率        18,402/s    ← 正常 < 50/s
loki_discarded_samples_total{reason="max streams per user"}    6.2M
loki_discarded_samples_total{reason="per stream rate limit"}   1.1M
```

| 现象 | 指标 | 说明 |
|---|---|---|
| Ingester 内存飙升 | `loki_ingester_memory_streams` | 每条 stream 一套 chunk 序列，内存与流数成正比 |
| 新建流速率异常 | `loki_ingester_streams_created_total` 的速率 | 每秒几千条新流 = 标签里含高基数字段 |
| 开始丢日志 | `loki_discarded_samples_total` | 触发 `max_streams_per_user` / `per_stream_rate_limit` |
| 查询超时 | 前端超时与慢查询数 | 索引里 stream 太多，选择器命中的范围失控 |

**处置顺序**（先止血，再治本）：

1. **采集端去掉动态标签**：`path` 改成 `path_template`（如 `/orders/:id`），`user_id` 移出标签，改放正文或 structured metadata。
2. 热更新或滚动发布采集配置后，新写入立刻按新标签分流；旧的高基数 stream 不再增长，但仍占内存直到 chunk flush。
3. **不要先调大 `max_streams_per_user`**：那只是把内存爆点往后推，同时让索引更烂。
4. **观察恢复**：`loki_ingester_memory_streams` 随 flush 逐步下降，`loki_discarded_samples_total` 停止增长。

**标签设计规则**：

| 字段 | 能否做标签 | 原因 |
|---|---|---|
| `app` / `service` | 可以 | 基数等于服务数，稳定 |
| `env` / `cluster` / `namespace` | 可以 | 小枚举 |
| `level` | 可以（前提是有限集合） | 通常 5 个值以内 |
| `pod` | 谨慎 | 每次发布都变，基数随发布次数增长；优先用 owner（Deployment 名） |
| `path`（原始） | 不可以 | 路径参数无穷 |
| `user_id` / `request_id` / `trace_id` | 不可以 | 每条日志一条新流 |
| `status_code` | 谨慎 | 值少但组合多，放正文解析更划算 |

估算方法：**流数 ≈ 各标签基数之积**。`app(50) × env(3) × namespace(40) × pod(200)` 已是 120 万，再加一个 `path` 就彻底失控。设计标签前先算这个乘积。

### 4.8 日志成本模型：ingestion、storage、query

Loki 便宜是相对 ES，但不是免费。三段成本驱动因子不同，优化手段也不同。

| 阶段 | 成本驱动 | 典型占比 | 优化手段 |
|---|---|---|---|
| Ingestion | 写入字节/秒、流数、解析 CPU | 中 | 降日志量、减少标签、调大批大小 |
| Storage | 压缩后字节 × 保留期 | 高（长期） | retention、压缩编码、只留必要字段 |
| Query | 每次查询扫描的 chunk 字节 | 低～高（波动大） | 标签剪枝、收窄时间窗、结果限制、缓存 |

**估算示例**：200 个 Pod，每 Pod 每秒 20 行、每行 2KB。

```text
原始量    = 200 × 20 × 2KB        = 8 MB/s  ≈ 691 GB/天
压缩后    = 691 GB ÷ 8（压缩比）  ≈ 86 GB/天
30 天存储 = 86 GB × 30            ≈ 2.6 TB（对象存储）
```

几个容易算错的点：

- **副本不乘以对象存储容量**：`replication_factor: 3` 增加的是写入带宽与 Ingester 内存，chunk flush 到对象存储只有一份。按 3 倍存储做预算会高估。
- **索引也要算**：TSDB 索引通常是 chunk 体积的百分之几到十几，量大时不可忽略。
- **查询是隐形成本**：一次 `{app=~".*"} |= "error"` 的全量扫描，可能比一整天写入还贵（CPU 与对象存储 GET 请求数）。
- **structured metadata 便宜但非零**：不进索引，但随 chunk 存储，字段多、值长一样增加体积。

降本优先级：

| 手段 | 省哪一段 | 代价 |
|---|---|---|
| 降日志级别（关 debug、info 采样） | ingestion + storage | 可能丢排障细节，需按服务评估 |
| 缩短 retention（30 天 → 7 天） | storage 线性下降 | 追溯窗口变短，合规要求先确认 |
| 去掉无用字段（大 payload、重复字段） | ingestion + storage | 应用侧改结构 |
| 高基数字段转 structured metadata | ingestion（减少流与索引） | 不能作为流选择器 |
| 查询加 `limit` 与时间窗 | query | 无 |

> retention 要同时满足两处：`limits_config.retention_period` 定义策略，`compactor.retention_enabled: true` 才真正执行删除。只配前者，数据永远不会过期——这是账单失控最常见的原因。

### 4.9 查询慢与超时：按代价排序改写

Loki 查询的代价几乎全在「扫了多少 chunk」。同一条语义，写法不同可能差两个数量级。

| 症状 | 原因 | 改法 |
|---|---|---|
| 一次查 30 天 | 扫描量与时间成正比 | 收窄时间窗，或让 Query Frontend 按 `split_queries_by_interval` 切片并行 |
| `{app=~".*"}` 开头 | 命中所有流，等于全量扫描 | 至少固定一个高选择度标签（`app`、`namespace`） |
| 先解析后过滤：解析器排在行过滤器之前 | 每行先做 JSON 解析再过滤 | 把行过滤器放在解析器之前 |
| 正则匹配正文 | 每行跑一次正则 | 能不用就不用；必须用时锚定前缀 |
| 结果无 `limit` | Querier 拉回海量行 | 加 `limit`，或用 metric query 只取聚合 |
| 查询超时 | `query_timeout` 有限 | 拆分时间片 + 提高并行度，而不是单纯调大超时 |

写法对照：

```logql
# 慢：全流扫描 + 每行解析 + 解析后才过滤
{env="prod"} | json | level="error" | duration_ms > 500

# 快：先用固定标签剪枝，再用行过滤器砍掉大部分行，最后才解析
{app="checkout-api", env="prod"} |= "error" != "timeout" | json | duration_ms > 500

# 慢：正则扫描整行
{app="checkout-api"} |~ `.*status=5\d\d.*`

# 快：固定子串过滤
{app="checkout-api"} |= "status=5"
```

规则：**过滤器的顺序就是代价的顺序**。`|=`（子串）最便宜，`!=` 次之，`|~`（正则）最贵，`| json` / `| logfmt` 必须排在过滤之后。

Query Frontend 相关参数：

| 参数 | 作用 | 建议 |
|---|---|---|
| `split_queries_by_interval` | 长区间切小片并行 | 15m~1h，配合缓存 |
| `max_query_parallelism` | 单查询最大并行度 | 按 Querier 数量设，别打满 |
| `max_entries_limit_per_query` | 单次返回行数上限 | 显式设（如 5000），防误查 |
| `query_timeout` | 服务端查询超时 | 与 `limit` 一起调 |

```bash
# 先用 index stats 探路：走索引，很便宜，能提前知道查询会不会失控
logcli stats --since=24h '{app="checkout-api"}'
```

`logcli stats` 返回该选择器在时间窗内命中的流、chunk 与字节数。**先看字节数再决定要不要跑**，比直接发起查询再等超时高效得多。

### 4.10 「查不到日志」排查树

日志缺失要**从产生端往查询端走**，每层都有确定证据。倒着猜（先怀疑 Loki 挂了）通常最浪费时间。

```text
① 应用输出      日志真的写到 stdout 了吗？
   ▼
② 采集器发现    挂载路径 / 容器发现 / 文件轮转是否正常
   ▼
③ 推送成功      push 返回 204 还是 400 / 401 / 429
   ▼
④ 租户正确      X-Scope-OrgID 与多租户映射是否一致
   ▼
⑤ 标签匹配      stream 实际标签与你查的标签是否同一组
   ▼
⑥ 可查窗口     是否还在 retention 内；Ingester 是否已 flush
   ▼
⑦ 查询本身     时间范围、时区、语法、limit
```

| 层 | 证据 | 命令 / 方法 |
|---|---|---|
| ① 输出 | 容器日志里能看到目标行 | `kubectl logs deploy/checkout-api --tail=20` |
| ② 采集 | Alloy 组件有 read 计数 | 打开 Alloy UI（:12345）看 `loki.source.*` 的读取指标是否增长 |
| ③ 推送 | 采集器出现 4xx/5xx | 查 `loki_distributor_ingester_append_failures_total`；直接 curl push 看状态码 |
| ④ 租户 | 数据写进 A 租户，查询用 B | `logcli labels app --org-id=tenant-a --since=1h` |
| ⑤ 标签 | 实际标签与预期不同（被改名或丢弃） | `logcli series '{app="checkout-api"}' --since=1h` |
| ⑥ 窗口 | 超过 retention 已被 compactor 删除 | 对比 `retention_period` 与查询时间窗；查 `loki_ingester_flush_queue_length` 判断积压 |
| ⑦ 查询 | 语法错、时区偏移、`limit` 过小 | 退到最小查询 `{app="checkout-api"}`，去掉所有过滤器 |

三个高频原因：

1. **标签名不合法被静默忽略**：`service.name` 带点，Loki 只接受 `[a-zA-Z_][a-zA-Z0-9_]*`。采集端没做映射，这条标签根本不存在。
2. **`level` 大小写或格式不一致**：一会儿 `ERROR`、一会儿 `error`、一会儿把 `level=error` 写在正文里。标签是精确匹配，`level="error"` 查不到 `ERROR`。
3. **Ingester 尚未 flush**：刚写入的数据在内存里，查询路由到还没同步副本的 Querier 时可能短暂查不到，通常几十秒自愈；持续查不到才需要排查。

### 4.11 告警规则与降噪

日志告警最容易犯的错是「对每条日志告警」，结果是告警风暴与告警疲劳。

| 反模式 | 后果 | 改法 |
|---|---|---|
| 对包含 error 的原始日志逐条告警 | 一次故障几百条告警 | 先聚合成速率，再设阈值 |
| 把 `trace_id` / `pod` 放进告警标签 | 每条告警一个分组，静默与抑制失效 | 告警标签只用低基数维度（`app`、`env`） |
| 没有 `for` | 一次抖动就触发 | `for: 5m~10m` |
| 阈值用绝对值 | 业务量变化后误报或漏报 | 用比率（错误数 / 总数） |
| 告警不带跳转链接 | 收到告警还要人工拼查询 | annotations 里放 Explore / 看板链接 |

推荐结构：**metric query 出速率 → 聚合到低基数维度 → `for` 去抖 → 携带跳转链接**。

```logql
# 错误率（不是错误条数）：错误行 / 总行，天然抗流量波动
sum by (app) (rate({app="checkout-api"} |= "level=error" [5m]))
/
sum by (app) (rate({app="checkout-api"} [5m]))
```

```yaml
groups:
  - name: app-log-slo
    rules:
      - alert: LogErrorRatioHigh
        expr: |
          sum by (app) (rate({app=~"checkout-.+"} |= "level=error" [5m]))
          /
          sum by (app) (rate({app=~"checkout-.+"} [5m])) > 0.05
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.app }} 日志错误率 > 5%"
          runbook: "https://wiki/runbook/log-error"
          explore: "https://grafana/explore?left=...&right=..."
```

三个细节：

- **`for` 比阈值更重要**：日志量本身抖动大，`for: 10m` 能滤掉绝大多数瞬时尖刺。
- **分母必须是同一批流**：分子用 `|= "level=error"`，分母不能再加 `| json`，否则两者扫描范围不一致。
- **告警标签别放 `pod`**：Pod 频繁重建，`group_by` 不断产生新分组，Alertmanager 的抑制与静默基本失效。

### 4.12 与 trace 联动：derived fields

日志里已经有 `trace_id` 时，Grafana 可以从日志行直接跳到 Tempo / Jaeger。配置在数据源上，不在看板上，一次配好全团队受益。

```yaml
# Grafana provisioning：datasources/loki.yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    uid: loki
    url: http://loki:3100
    jsonData:
      derivedFields:
        - name: TraceID
          matcherRegex: '"trace_id":"(\w+)"'
          url: "$${__value.raw}"
          datasourceUid: tempo
```

| 日志格式 | `matcherRegex` | 说明 |
|---|---|---|
| JSON（`slog` / `zap`） | `"trace_id":"(\w+)"` | 带引号，避免命中正文里的同名文本 |
| logfmt | `trace_id=(\w+)` | 无引号 |
| 纯文本 | `trace_id[=:]\s*([0-9a-f]{32})` | 用 32 位十六进制强约束，减少误匹配 |

两种用法：

- **日志 → 链路**：日志面板每行出现 `TraceID` 按钮，点开进入 Tempo 瀑布图。
- **链路 → 日志**：Tempo 数据源配 `tracesToLogsV2`，从 Span 反查同 `trace_id` 的日志。

```bash
# 验证 trace_id 是否真的写进了日志
logcli query '{app="checkout-api"} | json | trace_id="9f2c8a1e..."' --since=1h --limit=20
```

> `trace_id` 建议作为 **structured metadata** 随日志上报（OTel Collector 的 Loki exporter 支持），既能查询过滤，又不增加流数量。放正文也能用，但每次查询都要 `| json`，成本更高。

### 4.13 容量规划：从日志量到磁盘

容量规划只需要三个输入：**写入速率、压缩比、保留期**，其余都是推导。

| 输入 | 获取方式 | 示例 |
|---|---|---|
| 原始写入速率 | 采集器读取字节 / 应用侧估算 | 8 MB/s |
| 压缩比 | 实测（通常 5~10 倍，JSON 更高） | 8 |
| 保留期 | 合规 + 排障需求 | 30 天 |
| 副本因子 | 生产通常 3 | 3 |

推导：

| 容量项 | 公式 | 示例结果 |
|---|---|---|
| 日原始量 | 速率 × 86400 | 691 GB |
| 日压缩量 | 日原始量 ÷ 压缩比 | 86 GB |
| 对象存储总量 | 日压缩量 × 保留天数 | 2.6 TB |
| 索引体积 | 压缩量 × 5%~15% | 130~390 GB |
| WAL 与本地盘 | 峰值写入 × 1 小时 × 副本 | 每 Ingester 数十 GB |
| Ingester 内存 | 活跃流数 × 单流缓冲 | 按每流 1~3 MB 估，务必压测 |

组件级要点：

| 组件 | 规划要点 |
|---|---|
| Distributor | 无状态，按 QPS 水平扩展；`ingestion_rate_mb` 按租户设配额 |
| Ingester | 内存是硬约束，按「活跃流数」而非「写入量」扩容，`replication_factor` 直接乘内存 |
| Querier | CPU 密集，按查询并发与时间窗扩容，可独立于写入侧扩缩 |
| Query Frontend | 与 Querier 同扩；开启结果缓存能显著降低 Querier 压力 |
| Compactor | 需要本地磁盘合并索引，按索引体积的 2~3 倍预留 |
| 对象存储 | 唯一需要按保留期长期规划的部分 |

三个常被低估的点：

1. **流数比写入量更容易打爆内存**。1000 条流 × 1MB 缓冲远小于 100 万条流 × 1MB，扩容前先确认标签设计。
2. **compactor 追不上 retention**：数据量大时单实例可能跟不上删除节奏，表现为 retention 已生效但磁盘持续增长。要监控 compactor 队列延迟并分区/分片。
3. **查询峰值不是写入峰值**：故障时所有人同时查同一天日志，Querier 会在最不该挂的时候被打满。给查询设 `max_query_parallelism` 与租户级并发限制；retention 相关的 `limits_config` 与 `compactor` 配置见 4.1。

---

## 5. 版本演进速览

| 阶段 | 关键变化与迁移注意点 |
|---|---|
| 2.0~2.8 | 索引从 BoltDB Shipper 迁到 **TSDB**、`schema v12/v13`；LogQL 增加 `pattern` / `unpack` 解析器；结构化元数据引入；查询并行化 |
| **3.x** | **原生 OTLP 日志摄入**（可由 OTel Collector 直推）、查询性能与缓存改进、结构化元数据进 GA、规则与 retention 增强 |
| 采集端 | **Promtail 进入维护期**，官方推荐 **Grafana Alloy**；存量 Promtail 配置需迁移到 Alloy 的 River 语法 |

**升级注意**：

- `schema_config` 的 `store` / `schema` / `object_store` 变更需要新增一段 `from` 日期配置，**不能直接改历史段**，否则旧数据查不到
- Promtail → Alloy 不是改镜像名，配置文件语法完全不同
- 大版本升级前读官方 upgrade guide，尤其涉及 index schema 与 compactor 行为的部分
- 采集端、Loki、Grafana 版本建议同代，跨太多版本可能出现 LogQL 语法或 API 不兼容

---

## 6. 常见坑与最佳实践

1. **高基数标签**：把 `trace_id` / `user_id` / `request_id` / 原始 URL 做标签 → 流爆炸、内存打满、丢日志。高基数字段放正文或结构化元数据，标签只放低基数枚举。
2. **正文当标签**：`stage.labels` 里提升动态字段，等于把每条日志变成一条新流。采集端要显式白名单。
3. **拿 Loki 做全文搜索引擎**：`{app=~".*"} |= "xxx"` 是全量扫描。先用标签把范围缩到单个服务 + 短时间窗。
4. **查询必带流选择器**：LogQL 要求至少一个标签匹配器；`{}` 或只写 `|=` 会报错或被拒。
5. **时间范围过大 / 无 `limit`**：一次拉 30 天日志会打爆 Querier。拆分时间片、加 `limit`、用 Query Frontend 的并发与缓存限制。
6. **保留策略没配**：不设 `retention_period` + 不开 `compactor.retention_enabled`，对象存储无限增长。
7. **本地 filesystem 后端上生产**：单点、无法水平扩展。用 S3 / [MinIO](../minio/minio-guide.md) 等对象存储 + 可伸缩部署模式。
8. **单二进制模式上生产**：`replication_factor: 1` + `inmemory ring` 无高可用。生产用微服务模式 + 3 副本 + 外部 KV。
9. **乱序写入 / 时间戳错误**：采集器时间未同步或解析了错误的时间字段，会触发 `entry out of order` 丢弃。统一 NTP，多行日志正确设置时间戳。
10. **多行日志没合并**：异常栈被拆成几十条独立日志，检索与计数全错。在采集端配 `stage.multiline`。
11. **单行过大 / 单行超长**：超 `max_line_size` 会被截断或丢弃；大 payload 应只记 ID 与摘要，别把整个请求体写进日志（参见 [Zap 篇](../zap/zap-guide.md)）。
12. **ingestion rate limit 误配**：`ingestion_rate_mb` / `per_stream_rate_limit` 过小会在流量高峰静默丢日志。压测并监控 `loki_discarded_samples_total`。
13. **日志不是结构化 JSON**：纯文本导致每次查询都要 `regexp` 解析，慢且易错。应用侧输出 JSON，字段名与 [slog 篇](../slog/slog-guide.md) 的词典统一。
14. **标签规范与 Prometheus 不一致**：指标叫 `service_name`、日志叫 `app`，Grafana 里无法联动。给 OTel 的 `service.name` 定一条固定映射（如统一映射为 `app`），并让指标、日志、链路三套系统用同一套 `app` / `env` / `cluster` 值。
15. **采集器不带 K8s 元数据**：查不到「哪个 Pod / 哪个 namespace」，排障价值大减。用 `discovery.kubernetes` 自动附加。
16. **敏感信息进日志**：Loki 长期留存且检索方便，密码/token/身份证必须脱敏（采集端 `stage.replace` 或应用侧过滤）。
17. **把 Loki 当指标或链路存储**：趋势与告警用 [Prometheus](../prometheus/prometheus-guide.md)，跨服务调用链用 [OpenTelemetry](../opentelemetry/opentelemetry-guide.md)；Loki 的 metric query 只适合从日志临时算速率。
18. **解析器排在行过滤器之前**：`| json` / `| regexp` 写在 `|=` 前面，等于每行先做解析再过滤，慢几倍。永远先用 `|=` 粗筛，再解析。
19. **retention 声明与实际删除不一致**：`limits_config.retention_period` 只是声明，真正删除靠 compactor；compactor 未覆盖该租户、未启用 `retention_enabled`，或单实例追不上删除节奏时，表现为「策略已生效、数据没人删」。上线后要核对 compactor 的删除指标，而不是只看配置。
20. **Alloy 重复采集**：同一路径同时被 `loki.source.file` 与 `loki.source.docker` 采集，或 DaemonSet 与 sidecar 各采一遍，日志条数翻倍，告警阈值与计数全错。用 targets 去重，并反向核验单条日志是否重复出现。
21. **中等基数标签的「温和爆炸」**：不是每条日志都唯一才危险。`user_id`、`request_id`、租户 ID、灰度标这类几百到几万基数的字段，乘上 `pod` 与 `path` 同样能把流数推到百万级，而这种增长在测试环境根本暴露不出来。

---

## 7. 选型对比

| 维度 | Loki | Elasticsearch / OpenSearch | ClickHouse（日志） | Graylog | 云日志服务 |
|---|---|---|---|---|---|
| 索引策略 | **只索引标签** | 全文倒排 + doc_values | 列存 + 跳过索引 | ES 之上封装 | 托管 |
| 存储成本 | **最低**（对象存储 + 压缩） | 高 | 低～中 | 高 | 按量计费 |
| 写入吞吐 | 高 | 高 | **极高** | 中 | 高 |
| 全文检索 | 弱（查询时扫描） | **最强** | 中（SQL like / tokenbf） | 强 | 中～强 |
| 聚合分析 | 弱（LogQL 指标查询） | 强 | **最强（SQL）** | 强 | 中 |
| 运维复杂度 | 中 | 高（JVM） | 中 | 中高 | **极低** |
| 生态联动 | **Grafana / Prometheus 原生** | Kibana / OpenSearch Dashboards | 自建看板 | 自带 | 厂商生态 |
| 典型场景 | K8s 日志、成本敏感 | 业务搜索 + 日志检索 | 日志分析报表 | 传统日志平台 | 不想自建 |

一句话决策：

- **已用 Prometheus + Grafana、日志主要按服务/时间查、想省钱** → **Loki**，与现有栈几乎零摩擦。
- **既要业务全文检索又要日志、需要相关性与复杂聚合** → [Elasticsearch](../elasticsearch/elasticsearch-guide.md)；许可要求纯 Apache-2.0 → OpenSearch。
- **日志主要做 SQL 聚合报表、量级极大** → [ClickHouse](../clickhouse/clickhouse-guide.md)。
- **团队小、完全不想运维** → 云日志服务，用成本换人力。

> 落地顺序建议：先统一应用侧的 JSON 字段词典（[Zap](../zap/zap-guide.md) / [slog](../slog/slog-guide.md)）→ 定死低基数标签规范 → 配好采集器与多行合并 → 再开 retention 与告警。**标签规范一旦定错，后面迁移历史数据的代价极高。**
