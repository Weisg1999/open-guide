# InfluxDB 2.x（OSS）技术介绍与使用指南

> 面向时序数据的开源数据库 v2 世代：TSM 存储引擎 + Flux 查询语言 + Bucket/Token 模型。
> 仓库：<https://github.com/influxdata/influxdb>　|　主线：2.10.1（2026-11 的 2.x 维护线；2.9.1 为前一条维护线，2.7 存量最多）

---

## 1. 项目简介

InfluxDB 是专门为**时序数据**（时间戳 + 指标 + 事件）设计的数据库，是 DevOps 监控、IoT 传感、金融tick 数据领域的老牌王者。v2（2020）相对 v1 的革新在于：

- **一体化平台**：数据库 + Web UI + 任务调度 + 告警（Alert）+ Dashboard 全部内置，单二进制；
- **Flux 查询语言**：函数式数据脚本语言，支持跨源 join、复杂转换；
- **Bucket / Org / Token 模型**：取代 v1 的 database/retention policy，权限以 API Token 精细化发放；
- 统一了 v1 时代 "influxdb + kapacitor + chronograf" 三件套的职责。

⚠️ **版本现状（重要）**：InfluxData 的开发重心已转向 v3（Rust 重写，见姊妹篇）。2.x 维护线已到 **2.10.1**（2026-11；2.9.1 为前一条维护线，2.7 仍是存量部署最多的版本），仅做安全与缺陷修复；Flux 在 3.x 中不再支持。**存量 2.x 集群仍大量运行于生产**（含云厂商托管版本），学习价值在于运维存量系统与理解时序模型；新项目建议评估 v3。

### 1.1 启动

```bash
docker run -d -p 8086:8086 \
  -v influxdb-data:/var/lib/influxdb2 \
  influxdb:2.7
# 打开 http://localhost:8086 完成初始化（org/bucket/admin token）
```

Go 客户端：`go get github.com/influxdata/influxdb-client-go/v2`

### 1.2 部署形态矩阵

四种形态的能力边界差一个数量级，选型先看「能否接受单点」。

| 形态 | 组成 | 能力边界 | 典型场景 |
|---|---|---|---|
| OSS 单节点 | `influxd` 单进程 + 本地磁盘 | 无副本、无水平扩展；故障恢复依赖备份 | 中小规模监控、边缘节点、开发环境 |
| Enterprise 1.x | meta 节点（Raft）+ data 节点 | 有分片与副本，但产品线停在 1.x（InfluxQL + database/RP） | 需要 HA 的 v1 存量集群 |
| Cloud（托管） | 服务端托管，暴露 v2 API | 免运维，有配额与保留期上限；产品线细节以官网为准（截至 2026-11） | 不愿自建、数据量可预期 |
| K8s Helm | `influxdata/influxdb2` chart（StatefulSet + PVC） | 本质仍是单节点 OSS，Pod 重建依赖 PVC 与备份 | 已在 K8s 上的统一交付 |

- OSS 2.x 没有官方集群方案：横向扩展只能靠上层分片（按 host/region 拆多个实例）或双写。
- Helm chart 不改变存储语义：单副本、单 PVC，滚动升级仍有停机窗口。

### 1.3 三代坐标

| 世代 | 起始 | 查询语言 | 数据模型 | 集群能力 |
|---|---|---|---|---|
| v1 | 2016 | InfluxQL | database + retention policy | 仅 Enterprise 提供 |
| v2 | 2020 | Flux（+ InfluxQL 兼容层） | org + bucket + token | OSS 单节点 |
| v3 | 2023 起（Beta 起步） | SQL（DataFusion）+ InfluxQL | database/table，Parquet 落对象存储 | Core 单进程 / Enterprise 多节点 |

一句话坐标：**v2 是「能力最全的单机时序平台」，v1 是「集群化的老模型」，v3 是「对象存储 + SQL 的分析底座」**。

### 1.4 单进程内组件图

```text
influxd（单进程，默认 :8086）
├── HTTP API        /api/v2/write   /api/v2/query   /api/v2/tasks   /api/v2/checks
│                   /write /query（1.x 兼容，需 DBRP 映射）
├── 查询引擎        Flux 编译与执行 · InfluxQL 解析（DBRP 路由到 bucket）
├── 存储引擎        WAL → cache → TSM 文件（分层 compaction） + TSI 索引
├── 任务调度        task scheduler：Flux 定时任务、checks、notification rules
├── 告警链路        check → status(_level) → notification rule → endpoint
└── 元数据          influxd.bolt：org / bucket / token / dashboard / task 定义
```

- 组件共享进程内存：查询高峰与 TSI 索引争抢同一份 RAM，这是单机容量规划的核心矛盾。
- 任务与告警走同一条调度器，task 堆积会推迟 check 执行，表现为告警延迟。

---

## 2. 数据模型

### 2.1 Line Protocol（行协议）

一切写入最终都是行协议文本：

```text
measurement,tag1=v1,tag2=v2 field1=1.0,field2="x" 1735689600000000000
└─ 测量名     └─ 索引维度          └─ 数据值           └─ 纳秒时间戳(可省略)
```

- **measurement**：表概念的类比（如 `cpu`、`http_request`）；
- **tag**：字符串类型、**建立索引**，用于维度过滤（host、region、method）；
- **field**：实际数据值（float/int/string/bool），**不建索引**，是聚合计算的对象；
- **timestamp**：纳秒精度，默认取服务器时间。

### 2.2 Series 与基数（Cardinality）—— v2 的命门

```text
Series Key = measurement + 所有 tag 的组合
基数 = 所有 series key 的去重总数
```

- 例：10 台主机 × 5 个 region × 60 个指标 = 3,000 series（健康）；
- 若把 `user_id`（100 万用户）当 tag → 基数爆炸，TSI 索引内存暴涨、写入变慢甚至 OOM——**v2 的"无限基数"做不到，高基数维度要么进 field 要么预先聚合**；
- OSS 2.x 无集群能力（单节点），企业版才有 HA——单机 + 高基数 = 最大风险组合。

### 2.3 Bucket / Organization / Token

- **Organization**：多租户顶层隔离；
- **Bucket**：数据库 + 保留策略合体（`my-bucket` 保留 30 天）；
- **Token**：按 org/bucket/读写粒度授权的 API 凭证，替代 v1 的用户名密码。

### 2.4 时间戳、精度与重复点

写入端通过 `precision` 声明时间戳单位，服务端不再猜。

| `precision` | 单位 | 典型来源 |
|---|---|---|
| `ns`（默认） | 纳秒 | Go `time.Time`、Telegraf 默认 |
| `us` | 微秒 | 部分 Java/JS SDK |
| `ms` | 毫秒 | 浏览器 `Date.now()`、日志系统 |
| `s` | 秒 | 脚本、SNMP 采集、Unix 时间戳直出 |

```bash
# 秒级时间戳必须显式声明 precision，否则被当作 1970 年前后的纳秒值
curl -XPOST 'http://localhost:8086/api/v2/write?org=my-org&bucket=raw&precision=s' \
  --data-binary 'cpu,host=node1 usage_idle=91.2 1735689600'
```

- **省略时间戳**：服务端取接收时刻（UTC）。批量补数据时省略时间戳 = 全量挤在同一秒，后续无法按事件时间查询。
- **重复点判定**：`measurement + tag set + timestamp` 三要素相同即为同一点。官方语义是「field set 取并集，冲突以新写入为准」——即**逐 field 的 last write wins**，不报错、不累加。
- **跨精度截断陷阱**：先以 `ms` 写入、再以 `ns` 写入同一逻辑时刻，会得到两个不同纳秒值的点 → 存储翻倍、`mean()` 重复计入；反向（ns 写入后用 s 精度覆盖）则被截断成整秒，可能覆盖相邻数据。
- 规避：整条写入链路统一一种精度；SDK 侧显式设 `time.Time`，不要依赖「服务器时间」。

### 2.5 Shard group 与 retention policy 的物理含义

bucket 的 `retention period` 决定数据保留多久，`shard group duration` 决定**按多大时间块落盘**，两者共同决定目录结构与 compaction 范围。

```text
~/.influxdbv2/
├── influxd.bolt                            # 元数据（org/bucket/token/task/check）
└── engine/
    ├── wal/<bucketID>/autogen/<shardID>/   # 写前日志
    └── data/<bucketID>/autogen/<shardID>/  # TSM 文件 + index/（tsi1 分区索引）
```

- bucket 在存储层映射为「database + 默认 retention policy（`autogen`）」，所以路径里多一层，属正常现象。

- 一个 shard group 覆盖一个时间窗；OSS 里一个 shard group 通常只含一个 shard。
- compaction 以 shard 为单位：冷 shard 全量合并，热 shard 只做分层合并。
- 保留期删除同样以 shard group 为粒度——**只删冷 shard**，回填进过期区间的数据会滞留到下次冷化。

默认值与选择建议（官方按保留期分档）：

| 保留期 | 默认 shard group duration | 说明 |
|---|---|---|
| 小于 2 天 | `1h` | 短保留、高频删，块小便于快速过期 |
| 2 天 ~ 6 个月 | `1d` | 主流监控桶的默认档 |
| 大于 6 个月 | `7d` | 大块利于压缩比，代价是删除粒度粗 |

- 自定义：`influx bucket create --shard-group-duration 2d`，**必须短于保留期**（OSS 独有参数，Cloud 不生效）。
- shard 过多：文件句柄与 compaction 并发压力上升，启动扫描变慢，索引文件碎片化。
- shard 过少：单 shard 体积巨大，compaction 一次搬运数十 GB，回填会长时间占用 IO；删除粒度粗，过期数据多留数天。
- 经验档位：保留 1~3 天用 `1h`；30 天用 `1d`；90 天以上用 `7d`。改 shard 跨度只影响**新建**的 shard group。

### 2.6 field 类型与 schema 演化

field 类型是 **measurement 级** 的隐式 schema，写入时自动推断，推断后不可变。

```text
# 先写 float，再写 string：整批被拒，返回 400
partial write: field type conflict: input field "value" on measurement "cpu"
is type string, already exists as type float dropped=1
```

- **类型冲突**：同 measurement 下同 field key 只允许一种类型（float / integer / unsigned / string / boolean）。冲突导致**整批失败**，不是跳过单点。
- **tag 与 field 同名**：同一个 key 不能既是 tag 又是 field，写入报错。改名的代价是重建 series，必须在建模阶段定稿。
- **新增 field 是免费的**：新 key 只增加列，不改已有 series；同一 measurement 下不同点可只带部分 field（稀疏列）。
- **改类型不是免费的**：只能新建 field key（如 `value_str`）或新建 measurement，双写过渡 + 查询侧 UNION。
- **命名空间**：`_` 前缀被系统保留（`_time`、`_value`、`_field`、`_measurement`），measurement / tag key / field key 都不能以 `_` 开头。

schema 体检（上线前后各跑一次，比对差异）：

```flux
import "influxdata/influxdb/schema"

schema.measurements(bucket: "raw")
schema.measurementFieldKeys(bucket: "raw", measurement: "cpu")
schema.tagValues(bucket: "raw", tag: "host")
```

基数体检用离线工具，避免大桶上跑查询拖垮实例：

```bash
influxd inspect report-tsi -b <bucketID> --data-path ~/.influxdbv2/engine/data -t 20
```

---

## 3. 存储与查询原理

### 3.1 TSM 引擎（Time-Structured Merge Tree）

```text
写入 → WAL（写前日志）→ 内存 index(TSI) + cache
                          │ 定期 flush
                          ▼
              .tsm 文件（按时间分块、列式压缩，Level 层级 compaction）
```

- **写路径**：先进 WAL（顺序写保证持久性），随后 flush 成只读 `.tsm` 文件，后台按 level 合并压缩；
- **压缩算法**（时序数据的红利）：时间戳用 delta-of-delta、浮点用 Gorilla XOR 编码、字符串用 snappy——监控类数据常见 10x+ 压缩比；
- **TSI 索引**：倒排索引（tag → series），v2 内存占用的主要来源，也是基数敏感的根源；
- 查询：Flux/InfluxQL 编译为逻辑计划 → 按 series 定位 tsm 块 → 解压 → 聚合。

### 3.2 Flux 查询语言

```flux
from(bucket: "metrics")
  |> range(start: -1h)                          // 时间范围必须显式指定
  |> filter(fn: (r) => r._measurement == "cpu")
  |> filter(fn: (r) => r._field == "usage_idle")
  |> aggregateWindow(every: 5m, fn: mean)       // 降采样
  |> yield()
```

- 管道式（`|>`）数据流语法，类似 Rx/F# 风格；
- 支持跨 bucket join、HTTP/SQL 外部源、自定义函数——表达力强但**学习曲线陡、生态孤岛**（这是 v3 弃用它的直接原因）；
- 兼容模式：v2 仍可用 InfluxQL（`SELECT mean("value") FROM ...`，v1 语法子集）。

### 3.3 Tasks：内置任务调度

```flux
option task = {name: "downsample-5m", every: 5m}

from(bucket: "raw")
  |> range(start: -task.every)
  |> aggregateWindow(every: 5m, fn: mean)
  |> to(bucket: "agg-5m", org: "my-org")        // 原始桶保留 1d，聚合桶保留 90d
```

典型的**降采样（downsampling）管道**：raw bucket 短保留 + 聚合 bucket 长保留，控制存储成本。任务也用于告警（to() 到 notification endpoint）与数据修整。

### 3.4 Flux 的表流语义

Flux 的执行模型是「表的流」：一个查询返回 `stream[table]`，表内按 group key 分区，算子逐表作用。

- **四列约定**：`_time`（时间）、`_value`（值）、`_field`（field key）、`_measurement`（measurement）；`range()` 额外注入 `_start`、`_stop`，并进入 group key。
- **group key 决定表的切分**：`from()` 后默认按 `_measurement`、`_field` 与全部 tag 切表，一个 tag 组合 = 一张表。
- **pivot**：行转列，把 `_field` 或某个 tag 的取值变成列名；**必须先 `group()` 清空 group key**，否则每张表只有一个取值，转出来还是单列。
- **join**：按 `on` 列等值连接两张表，默认 inner；`join()` 已弃用，新代码用 `join.inner()`。
- **union**：垂直拼接多个流，不改行内容，输出 schema 是各输入的并集。
- **group**：只重设 group key，不搬数据；`mode: "by"` / `"except"` 决定按列分组还是排除列。
- **yield 多次输出**：一个脚本内多个 `yield()` → 多个结果集，客户端按 `result` 区分；`to()` 不能挂在多 yield 之后。
- **createEmpty**：`aggregateWindow` 默认 `true`，空窗口产出空表（用于对齐时间轴）；selector 类函数（`first`/`last`/`max`）会丢弃空表。

三个真实例子说明「为什么 Flux 写起来别扭」：

```flux
// 例 1：想要宽表（host 作为列），必须先清空 group key
from(bucket: "metrics")
  |> range(start: -1h)
  |> filter(fn: (r) => r._measurement == "cpu" and r._field == "usage_idle")
  |> group()                                    // 关键：否则每张表只有一个 host
  |> pivot(rowKey: ["_time"], columnKey: ["host"], valueColumn: "_value")
```

```flux
// 例 2：两个 measurement 对比，join 前必须把 group key 对齐
cpu = from(bucket: "metrics") |> range(start: -1h)
  |> filter(fn: (r) => r._measurement == "cpu" and r._field == "usage_idle")
  |> group(columns: ["host"]) |> mean()

mem = from(bucket: "metrics") |> range(start: -1h)
  |> filter(fn: (r) => r._measurement == "mem" and r._field == "used_percent")
  |> group(columns: ["host"]) |> mean()

join(tables: {c: cpu, m: mem}, on: ["host"])    // 只支持 inner，且不自动对齐时间戳
```

```flux
// 例 3：多次 yield = 多个结果集，下游消费方必须区分 result
data = from(bucket: "metrics") |> range(start: -1h)
  |> filter(fn: (r) => r._measurement == "cpu")

data |> mean() |> yield(name: "mean")
data |> max()  |> yield(name: "max")
```

- 别扭的根源：**SQL 的心智模型是「行 × 列」，Flux 是「表 × group key」**。过滤、聚合、透视都要先问「当前表的 group key 是什么」。
- 常见事故：`pivot` 后列名冲突、`join` 返回空、`aggregateWindow` 后 tag 列消失——全部源于 group key 与列集不匹配。

### 3.5 Alert：checks + notification rules + endpoints

告警是三个对象的组合：check 产出状态，notification rule 决定发不发，endpoint 决定发到哪。

| 类型 | 判定逻辑 | 关键参数 |
|---|---|---|
| threshold | 值高于/低于/区间内/区间外 | `every`、`offset`、`thresholds`、`statusMessageTemplate` |
| deadman | 超过时长无数据即触发 | `timeSince`、`staleTime`、`reportZero`、`level` |
| custom | 查询自行产出 `_level` 列 | `every`、`offset`、查询脚本 |

- 状态取值为 `ok` / `info` / `warn` / `crit`，写在 `_level` 列；API 枚举里另有 `UNKNOWN`。
- `every` 是检查周期，`offset` 是**延迟执行**（等迟到数据），只推迟执行、不改变查询窗口；`offset` 必须小于 `every`。
- notification rule 的核心是 `statusRules`（`currentLevel` / `previousLevel` / `count` / `period`）与 `tagRules`（`equal` / `notequal` / `equalregex` / `notequalregex`），可配 `limit` / `limitEvery` 限流。
- 常见误配一：**flapping**。未设 `count` / `period`，指标在阈值附近抖动就反复通知。对策：要求连续 N 个周期满足条件。
- 常见误配二：**恢复通知缺失**。`statusRules` 只写 `crit`、未写 `currentLevel: ok`，故障恢复后收不到「已恢复」。
- 常见误配三：**deadman 的 `staleTime` 过短**。序列停止上报超过 `staleTime` 后不再检查，反而永远不告警。

### 3.6 InfluxQL 兼容层

InfluxQL 是 v1 语法的子集，跑在 Flux 引擎之上，需要 DBRP 映射做路由。

```bash
# bucket 不会自动可查，必须先建 database/retention policy 映射
influx v1 dbrp create \
  --db metrics --rp autogen --bucket-id <bucketID> --default
```

- 能力边界：**无 JOIN**、SELECT 无 `INTO`、`GROUP BY` 只接受 tag 与 `time()`、函数集有限（`mean`/`sum`/`count`/`min`/`max`/`percentile`/`derivative` 等）。
- 正则限制：`=~` 面向字符串类标识（measurement、tag key/value、字符串 field），不要用在 database 名与 retention policy 名上。
- `SHOW` 系列可用：`SHOW DATABASES`、`SHOW MEASUREMENTS`、`SHOW FIELD KEYS`、`SHOW TAG KEYS`、`SHOW TAG VALUES`、`SHOW SERIES`、`SHOW RETENTION POLICIES`。
- 退回 InfluxQL 的场景：Grafana 旧面板、只支持 InfluxQL 的 BI 驱动、v1 迁移过渡期、简单的 `SHOW` 类元数据查询。
- 风险：DBRP 是虚拟映射，bucket 改名或删除后映射失效；`fill()` 等语义与 Flux 不完全一致，迁移要重跑基线对比。
- CLI 验证：`influx v1 shell` 进入 InfluxQL REPL，`influx v1 dbrp list` 查看映射。

### 3.7 TSI 索引结构与运维

TSI 是「tag → series id」的倒排索引，按 series key 哈希分区落盘。

- **分区结构**：默认 8 个分区（`DefaultPartitionN = 8`），每个分区独立一组 `.tsi` 文件与 log 文件；分区数必须是 2 的幂，**建库后不可修改**（实验性环境变量 `INFLUXDB_EXP_TSI_PARTITIONS` 可在初始化前覆盖）。
- 写入先落 index log，超过 `max-index-log-file-size`（默认 1 MiB 量级）后 compact 成 `.tsi`。
- **`inmem` 索引**的边界：全部倒排结构常驻内存，启动需扫描全部 TSM；只适合小基数（万级 series 以内）与内存充裕的场景。v2 默认使用 `tsi1`。
- 索引膨胀的典型信号：启动时间随 series 数线性增长、`influxd` RSS 长期高于数据量、写入 P99 抖动。

索引重建与体检：

```bash
# 重建：要求 index 目录不存在，先移走旧目录
mv ~/.influxdbv2/engine/data/<bucketID>/autogen/<shardID>/index /tmp/index.bak
influxd inspect build-tsi \
  --data-path ~/.influxdbv2/engine/data \
  --wal-path ~/.influxdbv2/engine/wal \
  --max-cache-size 4294967296 \
  --max-log-file-size 1048576
```

- `build-tsi` 会重放 WAL 与全部 TSM 索引：`--max-cache-size` 必须大于 WAL 体积，否则中途失败。
- 耗时与 series 数近似线性；磁盘峰值约为原索引的 2 倍（新旧目录并存），先预留空间再动手。
- `--max-log-file-size` 调小可降内存峰值，代价是重建更慢；`--batch-size` 默认 10000。

### 3.8 一次查询的完整执行路径

```text
Flux 源码
  → 解析 + 类型检查（编译期确定 params 与 schema）
  → 逻辑计划（from/range/filter/aggregateWindow…）
  → 物理计划（StorageRead 下推谓词与聚合）
  → TSI 查 series id → 按 shard 裁剪时间范围
  → 读 TSM block → 解压（Gorilla / delta-of-delta）
  → 内存聚合 → 返回 Arrow/CSV 表流
```

- **能下推的**：`range()` 转成 shard 时间裁剪；`_measurement`、`_field`、tag 等值比较转成 series 谓词；部分聚合（`count`/`sum`/`min`/`max` 等，具体以版本实现为准）可下推到存储层。
- **不能下推的**：`pivot`、`join`、`union`、自定义函数、tag 正则、跨 measurement 运算——这些会把候选数据整体拉到查询层。
- `aggregateWindow` 的下推依赖其前的 filter：**先 filter 后聚合**才只读目标 series。

```flux
// 慢：先对全部 field 聚合，再筛掉 99% 的结果
from(bucket: "metrics") |> range(start: -7d)
  |> aggregateWindow(every: 5m, fn: mean)
  |> filter(fn: (r) => r._measurement == "cpu" and r._field == "usage_idle")

// 快：谓词前置，存储层只扫一条 series
from(bucket: "metrics") |> range(start: -7d)
  |> filter(fn: (r) => r._measurement == "cpu" and r._field == "usage_idle")
  |> aggregateWindow(every: 5m, fn: mean)
```

- 经验：`range` 尽量窄；等值条件放第一个 `filter`；正则与函数运算放最后；宽表需求尽量在写入侧解决（多 field 而非 pivot）。

---

## 4. 使用实战（Go）

### 4.1 写入

```go
client := influxdb2.NewClient("http://localhost:8086", "my-token")
defer client.Close()

wb := client.WriteAPI("my-org", "my-bucket")
defer wb.Flush()

// 写点 1：行协议
wb.WriteRecord("cpu,host=node1,region=cn usage_idle=91.2,usage_user=6.1")

// 写点 2：结构化 Point
p := influxdb2.NewPoint("http_request",
    map[string]string{"method": "GET", "path": "/api/orders", "status": "200"}, // tags
    map[string]interface{}{"duration_ms": 45.2, "bytes_out": 1024},              // fields
    time.Now())
wb.WritePoint(p)
```

- WriteAPI 异步批量（攒批 + 定时 flush）；**务必消费 `wb.Errors()` channel**，否则失败静默丢弃：

```go
go func() {
    for err := range wb.Errors() {
        log.Printf("write failed: %v", err)  // 重试/落盘
    }
}()
```

### 4.2 查询（Flux）

```go
qAPI := client.QueryAPI("my-org")
result, _ := qAPI.Query(context.Background(), `
from(bucket: "my-bucket")
  |> range(start: -1h)
  |> filter(fn: (r) => r._measurement == "cpu" and r.host == "node1")
  |> aggregateWindow(every: 5m, fn: mean)`)

for result.Next() {
    fmt.Println(result.Record().Time(), result.Record().Value())
}
if result.Err() != nil { log.Fatal(result.Err()) }
```

### 4.3 生态工具

- **Telegraf**：300+ 插件的采集代理（Prometheus/MySQL/Redis/网卡/自定义脚本 → InfluxDB），是 v2 事实上的标准数据入口；
- **v1 兼容 API**：`/write`、`/query` 支持 v1 协议与用户名密码——老代码无痛接入；
- **Grafana**：InfluxQL/Flux 双数据源；
- **influx CLI**：`influx bucket create -n raw -r 1d -o my-org`、`influx query '...'`。

### 4.4 参数化查询与注入防护

字符串拼接查询有两个问题：注入面（用户输入进入 Flux 源码）与编译期类型推断失效（数字被当字符串）。

```go
type params struct {
    Bucket string    `json:"bucket"`
    Host   string    `json:"host"`
    Start  time.Time `json:"start"`
}

q := `
from(bucket: params.bucket)
  |> range(start: params.start)
  |> filter(fn: (r) => r._measurement == "cpu" and r.host == params.host)`

res, err := client.QueryAPI("my-org").
    QueryWithParams(ctx, q, params{Bucket: "metrics", Host: "node1", Start: time.Now().Add(-time.Hour)})
```

- `QueryWithParams(ctx, query, params)` 的 `params` 支持 struct（按字段名或 json tag）与 `map[string]interface{}`（key 必须为 string）。
- 值只支持简单类型（string / bool / 整数 / 浮点）与 `time.Time`；不支持嵌套对象与数组。
- Flux 侧统一用 `params.x` 引用；参数在编译期绑定，不参与字符串解析，天然免疫注入。
- 需要原始 CSV 输出时用 `QueryRawWithParams(ctx, query, dialect, params)`。

### 4.5 管理 API：bucket / task / authorization

```go
// 1) 建 bucket：90 天保留（秒），不传 rules 即永久保留
bucket, err := client.BucketsAPI().CreateBucketWithNameWithID(
    ctx, orgID, "agg-5m",
    domain.RetentionRule{EverySeconds: 90 * 24 * 3600},
)

// 2) 建 task：Flux 里的 option task 决定调度
task, err := client.TasksAPI().CreateTaskByFlux(ctx, taskFlux, orgID)

// 3) 发放只读 token，限定到单个 bucket
auth, err := client.AuthorizationsAPI().CreateAuthorizationWithOrgID(ctx, orgID,
    []domain.Permission{{
        Action:   domain.PermissionActionRead,
        Resource: domain.Resource{Type: domain.ResourceTypeBuckets, Id: &bucket.Id},
    }})
fmt.Println(*auth.Token) // 明文只在此刻返回一次
```

- `CreateBucketWithNameWithID(ctx, orgID, name, rules...)` 走 org ID；`CreateBucketWithName` 需要 `*domain.Organization` 对象。
- 保留期最小 1 小时，`EverySeconds: 0` 表示永久；CLI 等价命令 `influx bucket create -n agg-5m -r 90d`。
- 2.9.0 起 token 默认哈希落盘，**明文 token 只在创建响应中出现一次**，必须当场落库。
- task 的 `every` / `cron` 写在 Flux `option task` 里；CLI 的 `--every` / `--name` 仅 Cloud 生效。

### 4.6 备份、恢复与迁移导出

```bash
# 全量备份（v2 OSS 只有全量，无增量）
influx backup /backups/2026-11-25

# 全量恢复：覆盖元数据与全部数据，2.9+ 需显式给 operator token
influx restore /backups/2026-11-25 --full --operator-token "$INFLUX_TOKEN"

# 单 bucket 恢复：目标 bucket 不能已存在
influx restore /backups/2026-11-25 --bucket raw --new-bucket raw-restore

# 导出为行协议，用于迁 v3 或喂给其它系统
influxd inspect export-lp \
  --bucket-id <bucketID> \
  --engine-path ~/.influxdbv2/engine \
  --start 2026-01-01T00:00:00Z \
  --output-path raw.lp --compress
```

- `influx backup` 依赖运行中的 `influxd`（走 API）；`export-lp` 直接读 engine 目录，建议停机或在快照副本上执行。
- `restore` **不能写回已存在的 bucket**：同名冲突时用 `--new-bucket`，或先删旧桶再恢复。
- `--full` 会替换整个 KV（token、dashboard、task 定义），恢复到新实例时必须先用源实例的 admin token 执行 `influx setup --token <token>`，否则第二次调用认证失败。
- 2.9.0+ 的备份不含明文 operator token；`--operator-token` 缺失会导致全量恢复失败。
- 异地副本三条路：定期 `influx backup` 传对象存储；`export-lp` + 批量重写；2.7+ 的 remote replication API（能力有限，投产前验证）。
- 恢复演练要点：在独立实例恢复 → 校验 bucket 数量、最新点时间、task/check 是否 active；只备份不演练等于没有备份。

### 4.7 Flux → SQL 迁移手册

v3 的数据模型是「measurement = table，field 与 tag 都是列」，多数 Flux 管道能一行对一行翻译。

| Flux | v3 SQL | 说明 |
|---|---|---|
| `from(bucket:"m") \|> range(start:-1h)` | `SELECT * FROM m WHERE time >= now() - INTERVAL '1 hour'` | 时间条件进 WHERE |
| `filter(r._field == "usage_idle")` | `SELECT usage_idle FROM cpu` | field 已是列，不用过滤 |
| `aggregateWindow(every:5m, fn:mean)` | `DATE_BIN(INTERVAL '5 minutes', time, ...)` + `GROUP BY 1` | 窗口聚合 |
| `group(columns:["host"]) \|> mean()` | `GROUP BY host` | 分组即 GROUP BY |
| `join(tables:{...}, on:["host"])` | `JOIN ... ON` | 支持多种 join 类型 |
| `pivot(...)` | 无需转换 | field 天然是列 |
| 多个 `yield()` | 多条 `SELECT` | 结果集变成语句 |
| `createEmpty: true` | `date_bin_gapfill()` + `interpolate` / `locf` | 空桶需显式补齐 |

四组对照：

```sql
-- 1) 降采样：Flux aggregateWindow(every: 5m, fn: mean)
SELECT DATE_BIN(INTERVAL '5 minutes', time, '1970-01-01T00:00:00Z'::TIMESTAMP) AS time,
       mean(usage_idle) AS usage_idle,
       host
FROM cpu
WHERE time >= now() - INTERVAL '1 hour'
GROUP BY 1, host
ORDER BY 1;
```

```sql
-- 2) 多 field 同表聚合：Flux 需要 pivot 才能一行出多列
SELECT DATE_BIN(INTERVAL '1 minute', time, '1970-01-01T00:00:00Z'::TIMESTAMP) AS time,
       mean(usage_idle) AS idle,
       mean(usage_user) AS user
FROM cpu
WHERE time >= now() - INTERVAL '1 hour'
GROUP BY 1;
```

```sql
-- 3) 跨 measurement 关联：Flux join() 对应 SQL JOIN
SELECT c.time, c.host, c.usage_idle, m.used_percent
FROM cpu c
JOIN mem m ON c.time = m.time AND c.host = m.host
WHERE c.time >= now() - INTERVAL '15 minutes';
```

```sql
-- 4) 空桶补齐：Flux createEmpty: true 对应 date_bin_gapfill
SELECT date_bin_gapfill(INTERVAL '5 minutes', time) AS time,
       host,
       interpolate(mean(usage_idle)) AS usage_idle
FROM cpu
WHERE time >= now() - INTERVAL '1 hour'
GROUP BY 1, host;
```

语义不等价的四处：

- **空桶**：SQL 的 `GROUP BY` 不产生无数据窗口；要连续时间轴必须 `date_bin_gapfill`。
- **时间边界**：Flux `range` 是 `[start, stop)`；SQL 用 `>=` / `<=` 自行控制开闭，边界重复计数是常见偏差。
- **`yield` 多次输出**：SQL 一条语句一个结果集，聚合逻辑需拆成多条语句，客户端改造量大于查询改造量。
- **列语义**：Flux 的 `_value` / `_field` 在 v3 消失，字段名直接成为列名；按 `_field` 分流的模板化查询全部要重写。

---

## 5. 运维要点

| 主题 | 实践 | 观测信号 |
|---|---|---|
| 保留策略 | raw 桶 1~7d + 聚合桶 30~90d，用 Task 落盘 | bucket 数、各桶磁盘占比 |
| 基数监控 | 超十万级就治理；用 `report-tsi` 离线看 top measurement | series 增速、TSI 索引体积 |
| 备份 | `influx backup` 仅全量，定期 + 异地 + 演练 | 备份耗时、恢复演练通过率 |
| 资源 | 写入高峰看 WAL flush 压力；内存大头是 TSI 索引 | RSS、GC 停顿、cache 命中 |
| 升级 | 2.0→2.7→2.9→2.10 可原地升；v2→v3 无原生迁移 | 版本差异清单、token 明文留存 |
| compaction 压力 | 避开写入高峰；冷 shard 全量合并会吃满 IO | IOPS、compaction 队列深度 |
| TSI 内存 | 高基数实例预留 2~3 倍索引体积；重建前留 2 倍磁盘 | 索引目录大小、启动耗时 |
| 证书与反代 | 反代透传 `Authorization` 与长连接；`influxd` 自身可挂 TLS | 502/504、TLS 握手错误 |
| 写入限流 | 客户端批 5000 点 / flush 1s 起步，按 P99 调 | 写入 QPS、4xx/5xx 比例 |
| 查询保护 | 限制时间窗与返回点数；`range` 过大是最常见事故 | 慢查询数、查询超时数 |

容量估算（数量级，用于立项而非验收）：

```text
磁盘 ≈ 每秒点数 P × 每点压缩后字节 B × 保留秒数 T
     B 取 1~3 字节（监控类数据 10x+ 压缩）；字符串 field 按实际长度估
shard 数 ≈ bucket 数 × ceil(T / shard_group_duration)
内存 ≈ TSI 索引（series 数 × 数百字节）+ cache（默认上限约 1 GiB，以 influxd config 为准）
```

- 例：P = 50,000 点/秒、B = 2 字节、T = 30 天 → 约 260 GB 原始占用，加 WAL 与 compaction 峰值按 1.5~2 倍预留。
- series 数决定内存下限：10 万 series 量级通常需 4~8 GB 常驻，百万级必须先降基数。
- 查询并发与写入共享 CPU：按「写入峰值 + 一个中等查询」预留核数，不要按平均值规划。

---

## 6. 常见坑与最佳实践

按「建模 / 写入 / 查询 / 运维」分组，每条给症状、根因、对策。

**建模**

1. **高基数 tag**：症状是写入变慢、RSS 持续上涨、查询超时；根因是把 `userId`、`traceId`、原始 URL 当 tag，每个取值一条 series；对策是降维（哈希分桶）、移入 field、或写入前预聚合。
2. **tag 与 field 混淆**：症状是过滤查询扫描全表；根因是把要过滤的维度写成 field（field 不建索引）；对策是「过滤用 tag、计算用 field」，上线前固定命名规范。
3. **field 类型漂移**：症状是写入返回 `partial write: field type conflict`，整批失败；根因是同一 field 先后写入 string 与 float；对策是采集端统一类型，必要时新建 `value_str` 双写过渡。
4. **动态 measurement 名**：症状是 measurement 数量爆炸、schema 失控；根因是把变量（订单号、容器 ID）拼进 measurement；对策是固定 measurement，变量降级为 tag 或 field。

**写入**

5. **静默丢数据**：症状是数据缺口但无报错；根因是未消费 `wb.Errors()`，异步批失败被丢弃；对策是消费错误 channel + 落盘重试 + 监控写入 4xx/5xx。
6. **时间戳精度混用**：症状是同一点重复出现、存储翻倍；根因是 ms 与 ns 混写；对策是全链路统一精度，显式传 `time.Time`。
7. **单条同步写**：症状是写入吞吐上不去、P99 高；根因是每条一个 HTTP 请求；对策是异步 WriteAPI（默认 5000 点/批、1s flush）或批量行协议。
8. **大规模回填**：症状是 compaction 打满 IO、查询变慢；根因是往历史 shard 写数据触发反合并；对策是限速回填、错峰执行、必要时先扩 shard 跨度。

**查询**

9. **`range` 过大**：症状是查询 OOM 或超时；根因是扫全保留期数据；对策是收窄时间窗、加等值过滤、把重查询挪到聚合桶。
10. **聚合后再过滤**：症状是 5 分钟查询跑几十秒；根因是 `aggregateWindow` 在 `filter` 之前，全量 series 参与聚合；对策是谓词前置到第一个 `filter`。
11. **`pivot` / `join` 结果异常**：症状是宽表只有一列或 join 返回空；根因是 group key 未对齐；对策是 `pivot` 前 `group()`、`join` 前把两侧 group 到相同列。

**运维**

12. **磁盘写满**：症状是实例转只读或崩溃；根因是 WAL + compaction 临时文件峰值被忽略；对策是按 1.5~2 倍预留、监控磁盘水位、限制单批写入体积。
13. **TSI 重建时间不可控**：症状是升级/迁移窗口超时；根因是 `build-tsi` 耗时随 series 线性增长；对策是先 `report-tsi` 估算、备好 2 倍磁盘、在只读副本上演练。
14. **备份不可用**：症状是恢复时报 bucket 已存在或缺 operator token；根因是只做备份没做恢复演练；对策是每季度在独立实例跑一次 `--full` 恢复并校验最新点时间。
15. **Flux 资产沉淀**：症状是迁移 v3 时改造成本失控；根因是业务逻辑写进大量 task 与 dashboard 变量；对策是停止新增 Flux 资产、把计算下沉到采集端或 SQL 兼容层。

---

## 7. v2 → v3 演进对照

| 维度 | v2.7 OSS | v3 Core/Enterprise |
|---|---|---|
| 语言实现 | Go | Rust |
| 存储引擎 | TSM（行式，自研） | 列式：WAL→内存→**Parquet**（对象存储） |
| 查询语言 | Flux + InfluxQL | **SQL**（DataFusion）+ InfluxQL；**Flux 已弃用** |
| 基数 | 受 TSI 限制 | 设计目标"无限基数" |
| 组织模型 | Org/Bucket/Token | Database（bucket 概念合并） |
| 部署 | 单二进制（OSS 单节点） | 单进程 Core + 多节点 Enterprise，S3 优先 |
| 备份恢复 | `influx backup`（仅全量）+ `restore --full` | 以对象存储快照为主，迁移靠行协议导出/重写 |
| 告警 | checks + notification rules 内置 | Core 无内置告警；Enterprise 走 processing engine 或外部栈 |
| 定位 | 监控一体化平台 | 时序分析 + 事件数据平台 |

一句话：**存量 2.x 继续运维、逐步治理 Flux 资产；新时序项目从 v3 起步**。

---

## 8. 选型对比

v2 与 v3 的取舍已在上一节给出，这里把视角放宽到整个时序/监控数据选型。关键判断不是「谁更快」，而是**查询形态（标签过滤 + 时间窗口聚合 vs 通用分析）、基数规模、以及是否已有 Flux 资产**。

| 维度 | InfluxDB 2.7 OSS | InfluxDB 3 Core | Prometheus / VictoriaMetrics | TimescaleDB | ClickHouse |
|---|---|---|---|---|---|
| 数据模型 | Measurement + tag/field | Database + 列式表 | 指标 + label | 关系表 + hypertable | 列式大宽表 |
| 查询语言 | **Flux**（+ InfluxQL） | **SQL**（+ InfluxQL） | PromQL / MetricsQL | 完整 SQL | 完整 SQL |
| 写入协议 | Line Protocol / HTTP | Line Protocol v2 + Flight | 拉取（scrape）/ remote write | SQL INSERT | 批量 INSERT |
| 高基数（tag/label） | 受 TSI 限制，易膨胀 | 设计目标「无限基数」 | 同样怕高基数 | 较好（B-tree 索引） | **强项** |
| 长期存储 | 本地 TSM，单机 | Parquet + 对象存储 | 本地 + 可选远程 | 本地/分布式 | 本地/对象存储 |
| 集群与高可用 | **OSS 单节点** | Core 单进程 / Enterprise 多节点 | Prometheus 单机，VM 可集群 | 依赖 PG 生态 | 原生分布式 |
| 内置告警 | 有（checks/rules/endpoints） | 无，需外部栈 | 有（Alertmanager） | 无 | 无 |
| 生态定位 | 监控一体化（含 Task/告警/UI） | 时序分析平台 | 云原生监控告警事实标准 | 已有 PG 栈的时序扩展 | 通用 OLAP / 日志分析 |
| 学习成本 | Flux 较陡且已弃用 | SQL 低 | PromQL 中等 | SQL 低 | SQL 低 |

一句话决策：

- **已有 2.x 存量且 Flux 任务/看板很多** → 继续运维 2.7，但**停止新增 Flux 资产**，按第 7 节规划迁移；
- **新项目、时序 + 高基数 + 对象存储优先** → [InfluxDB 3](../influxdb-v3/influxdb-v3-guide.md)；
- **纯 K8s 指标监控与告警** → Prometheus / VictoriaMetrics，不要拿 InfluxDB 去替代 scrape 生态；
- **团队已在 PostgreSQL 上、需要时序与业务表 JOIN** → TimescaleDB；
- **日志、用户行为、超大规模即席分析** → ClickHouse（它是 OLAP，不是时序数据库，但常被拿来兜底）。

> 选型时最容易踩的一条：把 InfluxDB 2.x 当「带 UI 的通用数据库」用。它是为「时间戳 + 标签过滤 + 窗口聚合」特化的；一旦出现多表 JOIN、事务、复杂关联查询，应尽早换关系型/OLAP 方案。
