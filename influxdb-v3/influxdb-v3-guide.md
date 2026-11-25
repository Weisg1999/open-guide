# InfluxDB 3（Core / Enterprise）技术介绍与使用指南

> Rust 重写的新世代时序平台：FDAP 架构（Flight + DataFusion + Arrow + Parquet）、SQL 查询、对象存储优先、近乎无限的基数支持。
> 仓库：<https://github.com/influxdata/influxdb>　|　GA：2025.4（Core 开源，MIT/Apache-2；当前版本线 3.12，截至 2026-11）

---

## 1. 项目简介

InfluxDB 3 是 InfluxData 从零重写的第三代时序平台。v2 的 TSM 存储、TSI 倒排索引、Flux 运行时全部换掉，改为 Arrow 列式内存、DataFusion SQL 引擎、Parquet 对象存储。重写目标集中在三点：基数不再决定写入与查询成本、历史数据沉到廉价对象存储、查询语言回归标准 SQL。

### 1.1 三大动机

**动机一：v2 的 TSI 在高基数下必然失效。** v2 的 series 由 measurement + tag set + field key 唯一确定，TSI 为每个 series 建倒排项，索引条目数随 series 数线性增长。10 万台设备 × 每台 50 个维度组合，就是千万级索引项；内存、写入时的索引更新、查询时的 series 查找同时变差，最终表现为写入延迟抬升、Compaction 追不上、OOM。根因不在参数，在“基数 × 索引”这一数据结构本身。

Core 不维护 series 倒排索引；Enterprise 的 single-series 优化是查询侧结构，不是写入时的全局基数索引。tag 在表里就是普通字符串列，filter 走列裁剪与 Parquet 统计信息（min/max、null count）裁剪，查询只读命中时间窗与谓词的文件。基数增长带来的是“列里不同值变多”，不再是“索引项变多”。代价是等值过滤不如倒排索引精确，时间谓词与文件级裁剪因此成为查询设计的第一原则。

**动机二：对象存储的单位成本账。** 时序数据访问分布极度倾斜：最近几小时被反复查询，几个月前的数据只在审计或回溯时读一次。全量放本地 SSD，等于为冷数据支付热数据价格。按公开牌价量级（AWS us-east-1，2026-11，不含请求与流出费用）：

| 存储介质 | 公开牌价量级（USD / TB / 月） | 典型用途 |
|---|---|---|
| 本地 NVMe / 云盘 gp3 | 80–100 | WAL、Parquet 缓存、热数据 |
| S3 Standard | 20–25 | Parquet 主体、近期历史 |
| S3 Glacier Instant Retrieval | 4–5 | 合规留存、极少查询 |

100 TB 全放块存储约 8,000–10,000 美元/月，放 S3 Standard 约 2,000–2,500 美元/月，差一个数量级。v3 的 diskless 设计把 Parquet 作为唯一持久格式，计算进程可随时重建，冷数据成本直接由对象存储定价决定；压缩比通常还能再带来数倍收益，具体倍率取决于 schema 与类型分布。

**动机三：SQL 复用整个分析生态。** DataFusion 提供向量化执行、JOIN、窗口函数、CTE；Flight SQL 提供 Arrow 原生传输；Parquet 是 DuckDB、Spark、Trino、pandas、Polars 的通用输入。BI 工具、Grafana、Notebook 不需要为时序数据库写专用连接器。v2 的 Flux 是自研语言，生态只有 InfluxData 自己维护；v3 把查询层交给开源社区，产品团队只维护存储与写入路径。

三项动机互相咬合：列式存储让基数不再是索引负担，对象存储让历史数据变便宜，SQL 让分析工具零成本接入。代价是“近期数据”与“历史数据”被拆成两条路径，Core 与 Enterprise 的边界由此产生。

### 1.2 产品矩阵与边界

v3 不是单一产品，而是同一内核的五种交付形态。选型先看形态，再看版本号。

| 形态 | 部署方式 | 关键能力 | 主要边界 | 许可 / 计费 |
|---|---|---|---|---|
| **Core** | 单进程，自管 | 原生 v3 写入/查询 API、SQL/InfluxQL、Processing Engine、last cache | 单节点、无后台 Compaction、查询受 Parquet 文件数限制 | MIT / Apache-2，免费 |
| **Enterprise** | 单机或多节点，自管 | Compaction、长历史查询、HA、只读副本、备份恢复、行级删除、批量导入、RBAC | 按 CPU 核数授权，单集群 | 商业许可；Trial / At-Home / Commercial |
| **Cloud Serverless** | 多租户托管 | SQL/InfluxQL、v1/v2 兼容写入端点、按量计费 | 无原生 v3 写入 API、无 Processing Engine、有服务配额、无 HA | 按写入量/查询次数/存储计费 |
| **Cloud Dedicated** | 单租户托管集群 | 原生 v3 写入/查询 API、独立资源、HA | 存量产品，新项目多转向 Enterprise 或 Cloud | 按 CPU/RAM/存储计费 |
| **Clustered** | Kubernetes 自管集群 | Router / Ingester / Querier / Compactor 分离，Postgres 兼容 Catalog | 运维复杂度最高，需要 K8s 与数据库运维能力 | 商业许可 |

- Core 是“近期数据引擎”，不是缩小版 Enterprise；缺的是 Compactor、HA、备份与权限体系，不是简单开关。
- Enterprise 与 Core 共用对象存储布局；升级是替换二进制并加 `--cluster-id`，已有 Parquet 数据由升级流程转换（3.11+ 新集群可默认 `.pt`）。
- Cloud Serverless 面向小负载与 v2 迁移，API 面与自管版不同；Core 的 `/api/v3/write_lp` 示例不能直接套用。
- Clustered 的 Catalog 是 PostgreSQL 兼容数据库加 Catalog service；Core / Enterprise 的 Catalog 落在对象存储，迁移不能只搬 Parquet。

### 1.3 与 v1 / v2 的坐标

| 维度 | v1 | v2 | v3 |
|---|---|---|---|
| 数据模型 | database + retention policy + measurement | org + bucket + measurement | database + table |
| 标签 / 字段 | tag 有索引，field 无 | 同 v1，series 概念强化 | 全部是列，无 series 索引 |
| 查询语言 | InfluxQL | Flux + InfluxQL | SQL 为主，InfluxQL 兼容 |
| 存储引擎 | TSM + TSI | TSM + TSI | Parquet（Core）/ Parquet 或 `.pt`（Enterprise） |
| 集群 | Enterprise 1.x 独立产品 | 仅 Cloud 提供集群 | Enterprise 多节点、Clustered、Cloud |
| 扩展方式 | 连续查询、Kapacitor | Task、Telegraf | Processing Engine Python 插件 |

- v1 → v3 阻力最小：InfluxQL 保留、line protocol 不变、tag/field 语义基本一致，主要改 database/retention policy 建模。
- v2 → v3 阻力在 Flux：查询改写为 SQL/InfluxQL，bucket 变 database、measurement 变 table、task 变 Processing Engine 插件。

### 1.4 启动与最小验证

本地验证用 `file` 对象存储并关闭鉴权，避免第一步卡在 token 上。

```bash
influxdb3 serve --node-id local01 \
  --object-store file \
  --data-dir ~/.influxdb3 \
  --without-auth
```

默认 HTTP 监听 `0.0.0.0:8181`。另开终端完成一次真实写入与查询：

```bash
influxdb3 create database metrics --retention-period 30d
influxdb3 write --database metrics \
  'cpu,host=node1,region=cn usage_idle=91.2
cpu,host=node2,region=cn usage_idle=88.7'
influxdb3 query --database metrics \
  "SELECT host, usage_idle FROM cpu ORDER BY time DESC LIMIT 5"
influxdb3 query --database metrics "SHOW TABLES"
find ~/.influxdb3 -maxdepth 7 -name '*.parquet' | head
```

- `write` 输出写入统计（HTTP 端点返回 204）；坏行走 partial write 错误，不会静默成功。
- `query` 输出 `node1 / 91.2`、`node2 / 88.7`；刚写入的数据可能还在 WAL 与内存 buffer，Parquet 文件要等下一个 gen1 周期（默认 10 分钟）才出现。
- 鉴权模式用 `influxdb3 create token --admin --name local-admin`，token 只显示一次，导出 `INFLUXDB3_AUTH_TOKEN` 后再执行后续命令。

---

## 2. 核心架构：FDAP 栈

```
F light      Apache Flight / Flight SQL —— 高性能列式传输协议（gRPC）
D ataFusion  Apache DataFusion —— Rust SQL 查询引擎（向量化执行）
A rrow       Apache Arrow —— 内存列式格式，组件间零拷贝共享
P arquet     Apache Parquet —— 磁盘/对象存储列式文件格式
```

v2 是“自研一切”（TSM 引擎 + Flux 语言），v3 是“站在开源分析生态上”：SQL、Flight SQL、与 pandas/Polars/DuckDB 的互操作几乎免费获得。Flight 负责网络传输，DataFusion 负责计划与算子，Arrow 负责进程内列式布局，Parquet 负责持久化与列裁剪。

### 2.1 写入路径（diskless 架构）

```
Line Protocol → 校验（语法/类型/schema）→ 内存 write buffer
   │ 每 1s（--wal-flush-interval）
   ▼
WAL（对象存储；file 模式为本地目录）→ 同时进入可查询 buffer
   │ 每 gen1 周期（默认 10m）
   ▼
Parquet（对象存储） ←→ Catalog（库表/schema/文件清单）
```

- **WAL 落对象存储，不占独立本地 WAL 盘**。`file` 模式落在 `--data-dir`；`s3` / `azure` / `google` 落在远端 bucket。进程可无状态，节点挂掉后用同一 `--node-id` 重启接续。
- 写入确认点在 WAL flush 之后，约 1 秒；`no_sync=true` 可提前返回，代价是掉电窗口内数据丢失。
- 可查询 buffer 保留最近约 900 个 WAL 文件（约 15 分钟），最近约 5 分钟常驻内存；更早数据从 Parquet 缓存或对象存储读取。
- 每 10 分钟把稳定部分写成 gen1 Parquet，路径为 `<node-id>/dbs/<db>/<table>/<时间窗>/`，node 前缀保证多写入节点共享 bucket 时不冲突。
- `--wal-max-buffered-writes` 默认 100000；3.12 起真正生效，超出返回 HTTP 429，客户端必须退避。

三个可调点：`--wal-flush-interval`（延迟 vs 吞吐）、`--gen1-duration`（文件数 vs 单文件大小）、`--wal-max-buffered-writes`（背压阈值），共同决定写入放大与查询要打开多少文件。

### 2.2 查询路径

```
SQL / InfluxQL（HTTP 或 Flight）
  → DataFusion 解析、改写、逻辑计划
  → Catalog 取 schema 与候选文件
  → 按时间范围与统计信息裁剪文件/row group
  → 列裁剪 + 谓词下推，向量化扫描
  → 聚合 / JOIN / 窗口 → Arrow 批流式返回
```

- SQL 完整语法：JOIN、窗口函数、CTE；v2 Flux 里费劲的 join 现在是一句 SQL。
- 兼容 **InfluxQL**（v1 语法子集），内部改写成 SQL；**Flux 不支持**，迁移工具只覆盖常见查询。
- 查询同时合并三部分：WAL 对应的内存 buffer、Parquet 缓存、对象存储中的历史文件，三层用同一套 Arrow schema 拼接。
- Flight SQL 是列式直连通道，Grafana SQL 数据源、arrow-go、ADBC、Python Flight 客户端都走这条路径；HTTP `/api/v3/query_sql` 适合调试与轻量集成。

查询性能的第一决定因素是**候选文件数**，不是 SQL 写法。时间谓词越窄、文件层级越高（Enterprise 经 Compaction），需要打开的文件越少。

### 2.3 数据模型：与 v2 的对照

| v2 | v3 | 说明 |
|---|---|---|
| Organization | （服务级配置） | v3 简化，无 org 概念 |
| Bucket | **Database** | 一个 database 即一个库，可设 retention |
| Measurement | **Table** | 表；tags/fields 都是列 |
| Tag | 字符串列 | 无索引，靠列裁剪与文件裁剪 |
| Field | 类型化列 | int64 / uint64 / float64 / string / bool / time |
| Series / TSI 索引 | （无 Series 概念） | 列式 + Catalog，基数不再是索引负担 |

Line Protocol 仍是写入协议：`cpu,host=node1,region=cn usage_idle=91.2,usage_user=6i 1735689600000000000`。measurement → table，tag → string 列（允许 NULL），field → 按首个写入值定类型（后续冲突行被拒），timestamp → `time` 列（纳秒，缺省用服务器接收时间）。schema 可动态演化，新增 tag/field 即新增列，宽稀疏表友好；缺值行在该列为 NULL。

“无限基数”指写入与索引不被基数卡死，不指存储免费。tag 组合越多，列中不同值越多，字典编码与压缩效率越差，存储与扫描成本仍会上升。

### 2.4 Processing Engine：嵌入式 Python VM

v3 内嵌 Python 运行时，插件在数据库进程内执行；3.12 起也可把 Processing Engine 拆成独立进程，插件故障不拖垮数据库。

- 触发器三类：**WAL 写入触发**（`table:表名` 或 `all_tables`）、**定时触发**（`every:10s` 或 6 段 cron）、**HTTP 请求触发**（`request:/path`）。
- 入口函数固定：`process_writes(influxdb3_local, table_batches, args)`、`process_scheduled_call(influxdb3_local, schedule_time, args)`、`process_request(...)`。
- 数据以 `TableBatch` 字典交付：`table_batch["table_name"]` 与 `table_batch["rows"]`；每行是“列名 → 值” dict，时间为纳秒整数。跨语言边界有转换成本，不是零拷贝。
- 日志 API：`influxdb3_local.info/warn/error`，写入 `system.processing_engine_logs`，可用 SQL 查询。
- 读写 API：`influxdb3_local.query()` 执行 SQL；`write(line)` 写当前库；`write_to_db(db, line)` 跨库写；`write_sync` / `write_sync_to_db` 同步写。
- 插件形态：单文件 `.py`，或带 `__init__.py` 的目录（多文件插件入口必须定义在 `__init__.py`）。

插件运行在写入路径上，异常与慢查询会反压写入。生产优先用定时触发器做聚合，WAL 触发器只做轻量过滤与转发。

### 2.5 Catalog：元数据放在哪里

Catalog 管四类元数据：database/table 定义、列与类型、Parquet 文件清单（含时间范围与统计信息）、token/trigger/cache 等对象。查询计划靠它把 SQL 变成“读哪些文件”。

Core 与 Enterprise 的 Catalog 落在对象存储，随节点前缀存放：

```text
<bucket>/<node-id>/
├── _catalog_checkpoint      # 目录状态检查点
├── catalog/                 # 目录变更日志，v3/ 下含 snapshot 与 logs
├── wal/                     # 00000000001.wal
├── snapshots/               # 快照清单（哪些 WAL 已持久化）
├── dbs/<db>/<table>/<时间窗>/*.parquet
└── table-snapshots/         # 重启重建，备份可跳过
```

- **没有 `--catalog-dsn` 这类参数**。Core / Enterprise 的 Catalog 由进程管理并持久化在对象存储；`catalog/` 与 `_catalog_checkpoint` 是备份核心。
- 启动时重放 Catalog 日志，把 schema 与文件清单载入内存；表很多时启动时间与日志量相关，3.12 已优化多表重放的二次复杂度。
- Enterprise 多节点共享同一 bucket，Catalog 是节点间的协调点；新增列/表需要 Catalog 版本一致。
- Clustered 例外：Catalog 存在 PostgreSQL 兼容数据库，另有 Catalog service，多一个外部依赖。
- 备份顺序 `snapshots → dbs → wal → catalog → _catalog_checkpoint`，恢复反向；顺序错了会得到“文件在、清单不在”的不一致状态。

Catalog 不是“元数据小文件无所谓”的旁路。它记录文件边界与统计信息，丢失后 Parquet 还在也无法被正确裁剪；升级前备份 `catalog/` 是硬要求。

### 2.6 gen1 / gen2 / gen3：分层与 Compaction

写入产生 **gen1** 文件，时间跨度由 `--gen1-duration` 决定，可选 `1m`、`5m`、`10m`，默认 `10m`。每个 gen1 覆盖一个时间窗，同一时间窗的迟到写入可能再生成一个文件——这是“432 个文件不等于精确 72 小时”的原因。

Core 只有 gen1，无后台 Compactor。Enterprise 的 Compactor 逐层合并：

```text
gen1 10m ──► gen2 20m ──► gen3 1h ──► 4h ──► 24h ──► 5d
 写入产生     合并         合并        合并    合并    合并
 文件最多     文件数↓      文件数↓↓    查询打开的文件数持续下降
```

官方默认层级为 `10m → 20m → 60m → 4h → 24h → 5d`，各层跨度可配置（`INFLUXDB3_ENTERPRISE_COMPACTION_GEN2_DURATION` 等）。合并策略：同一时间窗文件数达阈值才触发，单次计划文件数有上限（`..._MAX_NUM_FILES_PER_PLAN`，博客口径默认 500）；合并时按排序键重排、去重、重写 row group；新文件写 `compacted/<cluster-id>/...`，旧文件标记删除；3.12 分布式 Compaction beta 可加 compact 节点横向扩展；3.11 起新 Enterprise 集群默认 `.pt`，Compaction 模型随之改变，但仍按层降文件数。

查询按层挑文件：时间范围先裁掉整层，命中层内再按统计信息裁 row group。Enterprise 的收益不在“读得更快”，而在“要打开的文件少一个数量级”。Core 文件数随写入时长线性增长，因此需要 `--query-file-limit` 兜底。

### 2.7 主键、去重与乱序写入

v3 的主键是 **tag 集合 + time**（table 名隐含在表内），field 不参与主键。

- 同 tag 集合、同时间戳的重复点，按 field 集合做并集；同名 field 以后写入的值为准，与 v1/v2 的 duplicate point 语义一致；同主键不同 field 的写入合并成一行（宽表）。去重发生在查询与 Compaction 阶段，同批 flush 的重复点最终保留哪条**不保证**，严格 last-write-wins 需让重复点落在不同批次。
- 时间戳落在当前 gen1 窗口或 `--gen1-lookback-duration`（默认 24h）覆盖的窗口内，可正常写入并参与持久化。
- 超出回填窗口的迟到数据，官方未承诺统一“最大乱序时长”；行为取决于目标窗口是否已持久化、是否触发新文件。保守做法：乱序控制在小时级，跨天回填走批量导入（Enterprise）或独立 database。
- 乱序的直接代价是文件数增加：一个时间窗多个文件，`--query-file-limit` 的有效查询时长随之缩短。

### 2.8 Last Value Cache

Last Value Cache（LVC）把“每个 key 组合的最近 N 条值”常驻内存，服务“当前状态”类查询：设备最新读数、告警面板、资产快照。

```bash
influxdb3 create last_cache \
  --database metrics --table cpu \
  --key-columns host,region \
  --value-columns usage_idle,usage_user \
  --count 3 --ttl 1h cpu_last
```

| 参数 | 含义 | 默认 |
|---|---|---|
| `--key-columns` | 组成缓存主键的列，通常为 tag；支持 string / int / uint / bool | 省略时取默认 key |
| `--value-columns` | 缓存的列；省略时缓存所有非 key 列（不含 time） | 全部非 key 列 |
| `--count` | 每个 key 组合保留的最近值条数 | `1`（官方博客口径上限 10） |
| `--ttl` | 条目存活时间，Humantime 格式 | `4h` |
| `CACHE_NAME`（位置参数） | 缓存名，省略时自动生成 | 自动 |

查询 `SELECT * FROM last_cache('cpu', 'cpu_last')`。与普通查询的差别：

- 无需时间范围；普通 `ORDER BY time DESC LIMIT 1` 要扫近期文件，LVC 直接读内存。
- 每个 value 列保留各自的最新时间戳，不会因某列更新而污染其他列的时间。
- 只在写入时填充，创建缓存不回填历史；建缓存后要有新写入才有内容。
- 内存占用 ≈ key 组合数 × count × 行宽，高基数 key 会把内存吃满。
- TTL 到期 + 每 10 秒 eviction 扫描（`--last-cache-eviction-interval`）；进程重启清空，靠新写入重建。
- 适用“最新值”，不适用“任意时间点的历史快照”，后者仍需 SQL 窗口查询。

### 2.9 查询引擎细节：谓词下推、分区裁剪与 EXPLAIN

DataFusion 的计划分逻辑与物理两层。物理计划才包含文件数、并行度、谓词下推结果，读计划要看 `EXPLAIN` 的物理部分。

```sql
EXPLAIN
SELECT host, date_bin(INTERVAL '5 minutes', time) AS win, avg(usage_idle) AS idle
FROM cpu
WHERE time >= now() - INTERVAL '1 hour' AND host = 'node1'
GROUP BY host, win ORDER BY win;
```

计划里重点看 `ParquetExec`：`file_groups={N files}` 是候选文件数，接近 `--query-file-limit` 就是危险信号；`projection=[time, host, usage_idle]` 表示列裁剪生效；`predicate=time >= ... AND host = ...` 是谓词下推；`pruning_predicate=time_max >= ...` 是用 row group 统计裁文件/行组。

| 命令 | 是否执行 | 用途 |
|---|---|---|
| `EXPLAIN` | 否 | 看逻辑/物理计划骨架 |
| `EXPLAIN VERBOSE` | 否 | 展开全部文件与下推细节，文件多时输出很长 |
| `EXPLAIN ANALYZE` | 是 | 带实际行数、耗时、内存，定位算子瓶颈 |

时间窗口用 `date_bin(INTERVAL '5 minutes', time, origin)`，`origin` 默认 Unix epoch；跨时区对齐用 `date_bin_wallclock`。缺口填充：

```sql
SELECT date_bin_gapfill(INTERVAL '5 minutes', time) AS win, host,
       interpolate(avg(usage_idle)) AS idle
FROM cpu
WHERE time >= now() - INTERVAL '1 hour' AND time < now()
GROUP BY win, host ORDER BY win;
```

- `date_bin_gapfill` 只补“窗口内没有行”的区间，聚合列填 NULL，GROUP BY 列填分组值。
- 必须同时有下界与上界，否则无法确定补到哪里；不支持月、年、世纪窗口，秒到周可用；填充用 `interpolate()` 线性插值或 `locf()` 前值填充。

谓词下推的边界：tag 不是索引，等值过滤仍要扫命中文件；真正减少 IO 的是时间范围与文件/row group 统计信息。`SELECT *` 在宽表上会放大列裁剪失效的代价，显式列清单是默认写法。

---

## 3. 使用实战（Go）

### 3.1 写入与查询（influxdb3-go）

模块 `github.com/InfluxCommunity/influxdb3-go/v2`（v2.17.0，2026-11 核对）。写 API 接收 `[]byte`，不是 `[]string`；多行用 `\n` 分隔。

```go
client, err := influxdb3.New(influxdb3.ClientConfig{
	Host: "http://localhost:8181", Token: "my-token", Database: "metrics",
})
if err != nil { log.Fatal(err) }
defer client.Close()
ctx := context.Background()

err = client.Write(ctx, []byte(
	"cpu,host=node1,region=cn usage_idle=91.2,usage_user=6.1\n"+
		"cpu,host=node2,region=cn usage_idle=88.7,usage_user=7.9\n"))
if err != nil { log.Fatal(err) }

it, err := client.Query(ctx, `SELECT host,
    DATE_BIN(INTERVAL '5 minutes', time, TIMESTAMP '1970-01-01T00:00:00Z') AS win,
    AVG(usage_idle) AS idle
  FROM cpu WHERE time > NOW() - INTERVAL '1 hour'
  GROUP BY host, win ORDER BY win`)
if err != nil { log.Fatal(err) }
for it.Next() {
	row := it.Value()
	fmt.Println(row["host"], row["win"], row["idle"])
}
if err := it.Err(); err != nil { log.Fatal(err) }
```

- `Query` 走 Flight SQL，返回 `*QueryIterator`；`Value()` 是 `map[string]any`，一次一行。
- 迭代结束必须检查 `it.Err()`，否则服务端错误会被当成“没有更多行”。
- `Write` 同步调用；默认 `AcceptPartial=true`，部分行失败返回 `PartialWriteError`，需检查具体行号。

### 3.2 HTTP API

写入 `POST /api/v3/write_lp`：

```bash
curl -X POST "http://localhost:8181/api/v3/write_lp?db=metrics&precision=nanosecond" \
  -H "Authorization: Bearer $TOKEN" \
  --data-binary 'cpu,host=node1 usage_idle=91.2'
```

| 参数 | 作用 | 默认 |
|---|---|---|
| `db` | 目标 database | 必填 |
| `precision` | `nanosecond` / `microsecond` / `millisecond` / `second` / `auto` | `auto`（按位数推断） |
| `no_sync` | 跳过 WAL 同步，提前返回 | `false` |
| `accept_partial` | 部分行失败仍返回成功统计 | `true` |

成功返回 `204 No Content`；有坏行时返回 400 级错误并给出行号与原因。

查询 `GET|POST /api/v3/query_sql`：

```bash
curl -G "http://localhost:8181/api/v3/query_sql" \
  -H "Authorization: Bearer $TOKEN" \
  --data-urlencode "db=metrics" \
  --data-urlencode "q=SELECT host, usage_idle FROM cpu WHERE host = 'node1' LIMIT 10" \
  --data-urlencode "format=jsonl"
```

| `format` | Content-Type | 适用 |
|---|---|---|
| `json` | `application/json` | 默认，一次性返回完整结果 |
| `jsonl` | `application/jsonl` | 流式逐行，大结果首选 |
| `csv` | `text/csv` | 导出、表格工具 |
| `parquet` | `application/vnd.apache.parquet` | 落数据湖、DuckDB/Spark 直读 |
| `pretty` | `text/plain` | 终端人读 |

`json` 响应为 `results[].series[]`，`columns` 与 `values` 分离：

```json
{"results":[{"series":[{"name":"cpu","columns":["host","usage_idle"],
"values":[["node1",91.2],["node2",88.7]]}]}]}
```

Arrow 不走 HTTP 的 `format`；列式直连用 Flight SQL（见 3.6）。HTTP 的 `parquet` 返回 Parquet 二进制流，与 Flight 的 Arrow stream 不是一回事。

### 3.3 管理 CLI

```bash
influxdb3 create database iot --retention-period 30d
influxdb3 create table --database metrics --tags host,region \
  --fields usage_idle:float64,usage_user:float64 cpu
influxdb3 create token --admin --name ops-admin   # Core 仅 admin；Enterprise 支持 --permission
influxdb3 write --database metrics 'cpu,host=node1 usage_idle=91.2'
influxdb3 query --database metrics "SELECT * FROM cpu LIMIT 5"
influxdb3 query --database metrics "SHOW TABLES"
influxdb3 create trigger --database metrics --path ./plugins/rollup.py \
  --upload --trigger-spec "every:1m" rollup_1m
influxdb3 enable trigger --database metrics rollup_1m
```

### 3.4 批量写入器：攒批、重试与背压

单条 HTTP 写入的固定开销远大于序列化本身。生产写入器至少做四件事：按条数/时间攒批、失败指数退避、通道满时背压、关闭时排空。

```go
// import: context, errors, fmt, strings, sync, time, influxdb3
var ErrClosed = errors.New("writer closed")

type Writer struct {
	client   *influxdb3.Client
	lines    chan string
	batch    []string
	max      int
	tick     *time.Ticker
	done     chan struct{}
	closeOne sync.Once
	wg       sync.WaitGroup
	errOne   sync.Once
	err      error
}

func NewWriter(c *influxdb3.Client, max int, every time.Duration) *Writer {
	w := &Writer{client: c, lines: make(chan string, max*4),
		batch: make([]string, 0, max), max: max, done: make(chan struct{})}
	w.tick = time.NewTicker(every)
	w.wg.Add(1)
	go w.loop()
	return w
}

func (w *Writer) Write(line string) error {
	select {
	case <-w.done:
		return ErrClosed
	case w.lines <- line:
		return nil
	}
}

func (w *Writer) loop() {
	defer w.wg.Done()
	defer w.tick.Stop()
	for {
		select {
		case <-w.done:
			for {
				select {
				case line := <-w.lines:
					w.append(line)
				default:
					w.flush()
					return
				}
			}
		case line := <-w.lines:
			w.append(line)
		case <-w.tick.C:
			w.flush()
		}
	}
}

func (w *Writer) append(line string) {
	w.batch = append(w.batch, line)
	if len(w.batch) >= w.max {
		w.flush()
	}
}

func (w *Writer) flush() {
	if len(w.batch) == 0 {
		return
	}
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	payload := []byte(strings.Join(w.batch, "\n"))
	var err error
	for i := 0; i < 5; i++ {
		if err = w.client.Write(ctx, payload); err == nil {
			w.batch = w.batch[:0]
			return
		}
		select {
		case <-time.After(time.Duration(1<<i) * 200 * time.Millisecond):
		case <-ctx.Done():
			err = ctx.Err()
		}
	}
	w.errOne.Do(func() { w.err = fmt.Errorf("flush %d lines: %w", len(w.batch), err) })
	w.batch = w.batch[:0]
}

func (w *Writer) Close() error {
	w.closeOne.Do(func() { close(w.done) })
	w.wg.Wait()
	return w.err
}
```

- 通道容量 `max*4`，满了 `Write` 阻塞形成背压；不要无界队列，否则内存先于数据库崩溃。
- 重试 5 次、200ms 起翻倍，覆盖 429 与瞬时网络错误；仍失败记录首个错误并丢弃该批，`Close()` 返回错误供告警。
- `Close()` 先停接收，再排空通道与 batch；调用方必须在退出前 `Close()`，否则最后一批丢失。
- 429 是背压信号，不是“重试就过”；持续 429 说明 `--wal-max-buffered-writes` 与写入速率不匹配，应降速或扩写入节点。
- 批大小从 5,000 行 / 1 秒起步，按请求体上限（默认 10MB）与 p99 延迟调整。

### 3.5 参数化查询与结果解析

Go 客户端的参数化入口是 `QueryWithParameters`（不存在 `WithParams`）：

```go
it, err := client.QueryWithParameters(ctx,
	`SELECT time, host, usage_idle FROM cpu
	  WHERE host = $host AND time > now() - INTERVAL '1 hour' LIMIT 100`,
	influxdb3.QueryParameters{"host": "node1"})
```

- SQL 用 `$name` 占位，参数以 map 传入；服务端不做字符串拼接，避免注入。
- 参数值以字符串/数值/布尔为主；时间用 RFC3339 字符串或 epoch 数值，避免客户端时区歧义。
- `it.Value()` 的整数列是 `int64`，浮点 `float64`，字符串 `string`，布尔 `bool`；时间列通常映射为 `time.Time`，跨版本或 InfluxQL 结果可能是字符串，解析前先断言并回退。
- NULL 映射为 `nil`；断言前必须判空，`row["x"].(float64)` 对 NULL 会 panic。
- 单值查询用 `QueryPointValue`，按列名取值；大结果集不要逐行 `Value()` 拼装，改用 Arrow reader。

### 3.6 Arrow 与 Flight SQL 直连

Flight SQL 是 gRPC + Arrow 的列式通道。JSON 每行一个 map，服务端要序列化、客户端要反序列化；Flight 传 Arrow record batch，客户端直接读列式内存。宽表、十万行以上结果，JSON 的 CPU 与分配开销可能高一个数量级，优势随列数与行数放大。

```go
func main() {
	ctx := metadata.AppendToOutgoingContext(context.Background(),
		"authorization", "Bearer "+os.Getenv("INFLUXDB3_AUTH_TOKEN"),
		"database", "metrics")
	creds := insecure.NewCredentials() // 云上换 credentials.NewTLS(...)
	client, err := flightsql.NewClient("localhost:8181", nil, nil,
		grpc.WithTransportCredentials(creds))
	if err != nil { log.Fatal(err) }

	info, err := client.Execute(ctx,
		"SELECT host, time, usage_idle FROM cpu WHERE time > now() - INTERVAL '1 hour'")
	if err != nil { log.Fatal(err) }
	reader, err := client.DoGet(ctx, info.Endpoint[0].Ticket)
	if err != nil { log.Fatal(err) }
	defer reader.Release()

	for reader.Next() {
		rec := reader.Record()
		fmt.Println("rows:", rec.NumRows(), "cols:", rec.NumCols())
		for i := 0; i < int(rec.NumCols()); i++ {
			fmt.Println(rec.ColumnName(i), rec.Column(i).Len())
		}
	}
	if err := reader.Err(); err != nil { log.Fatal(err) }
}
```

- 导入 `github.com/apache/arrow-go/v18/arrow/flight/flightsql`、`google.golang.org/grpc` 及其 credentials/metadata；本地明文用 `insecure.NewCredentials()`，云上或跨网必须 TLS。
- 服务端到服务端、结果再进 Arrow 生态（pandas、Polars、DuckDB、ML）→ Flight；浏览器、轻量脚本、排障 → HTTP JSON/JSONL。
- 需要 `database/sql` 接口 → ADBC Flight SQL driver（`github.com/apache/arrow-adbc/go/adbc`），arrow-go 官方已把 `database/sql` 驱动指向 ADBC。
- Grafana 的 SQL 数据源走 Flight SQL，要求 HTTP/2；反向代理必须支持 gRPC。

### 3.7 Processing Engine 插件实战

目录结构：单文件 `plugins/rollup.py`；多文件为 `plugins/alert/__init__.py` + 辅助模块，入口必须在 `__init__.py`。

```python
# plugins/rollup.py：每 1 分钟把近 10 分钟数据压成 5 分钟 rollup
def process_scheduled_call(influxdb3_local, schedule_time, args=None):
    rows = influxdb3_local.query(
        """
        SELECT host, to_unixtime(date_bin(INTERVAL '5 minutes', time)) AS win_s,
               avg(usage_idle) AS idle
        FROM cpu WHERE time >= now() - INTERVAL '10 minutes'
        GROUP BY host, win_s
        """
    )
    for row in rows:
        if row["idle"] is None:
            continue
        line = LineBuilder("cpu_5m")
        line.tag("host", row["host"])
        line.float64_field("usage_idle", float(row["idle"]))
        line.time_ns(int(row["win_s"] * 1e9))
        influxdb3_local.write_to_db("metrics_rollup", line)
    influxdb3_local.info("rollup written", len(rows))
```

WAL 触发器入口是 `process_writes(influxdb3_local, table_batches, args)`，遍历 `table_batches` 的 `table_name` 与 `rows`，用 `LineBuilder` 构造后用 `write()` 写回当前库。启用与验证：

```bash
influxdb3 create database metrics_rollup
influxdb3 create trigger --database metrics --path ./plugins/rollup.py \
  --upload --trigger-spec "every:1m" rollup_1m
influxdb3 enable trigger --database metrics rollup_1m
influxdb3 create trigger --database metrics --path ./plugins/forward.py \
  --upload --trigger-spec "table:cpu" forward_cpu
influxdb3 query --database _internal \
  "SELECT * FROM system.processing_engine_logs ORDER BY time DESC LIMIT 20"
```

- `--trigger-spec` 五种形态：`table:表名`、`all_tables`、`every:5m`、`cron:0 0 6 * * 1-5`（6 段，秒在最前）、`request:/path`。
- `--error-behavior` 可选 `log`、`retry`、`disable`；写入路径上的插件失败会反压，默认 `log`。
- 插件日志、触发器、插件文件在 `_internal` 库的 `system.*` 表中；插件写 `_internal` 会被拒绝，跨库写用 `write_to_db`。

### 3.8 Core 单机容量规划与调参

Core 内存由四块组成：write buffer / WAL 内存、查询执行内存池、Parquet 文件缓存、last cache。参数名以 3.12 为准。

| 参数 | 默认 | 作用 | 调整方向 |
|---|---|---|---|
| `--exec-mem-pool-size` | `20%` | 查询执行内存池（旧名 `--exec-mem-pool-bytes`） | 大聚合/Join 调高；OOM 先降并发 |
| `--file-cache-size` | `20%` | Parquet 内存缓存（旧名 `--parquet-mem-cache-size`） | 热数据查询多则调高 |
| `--query-file-limit` | `432` | 单查询可触碰的 Parquet 文件数 | 调高换范围，代价是内存与 GET 数 |
| `--wal-max-buffered-writes` | `100000` | WAL 缓冲写请求数，超出 429 | 按写入峰值与内存调 |
| `--wal-flush-interval` | `1s` | WAL 刷盘间隔 | 本地盘可降到 `100ms` |
| `--gen1-duration` | `10m` | gen1 文件跨度（1m/5m/10m） | 缩短→文件多、延迟低 |
| `--max-http-request-size` | `10mb` | 单请求体上限 | 大 batch 写入时调高 |
| `--max-concurrent-queries` | `max(50, 4×并行度)` | 并发查询上限，超出排队 | 按 CPU 与内存调 |
| `--force-snapshot-mem-size` | `50%` | 内存达阈值强制快照 | 控制 buffer 上限 |

起步估算（粗略）：`write buffer ≈ 写入速率(点/秒) × 单点字节 × gen1 秒数`；`WAL 常驻 ≈ 1 秒写入量 × 保留 WAL 文件数`；`查询内存 ≈ 并发数 × 单查询扫描列宽 × 批大小`。例：5 万点/秒、单点 200 B、gen1 600 秒 → 原始 buffer 约 6 GB；列式压缩后实际更低，但峰值不能按压缩后估。256 GB 单机，exec pool 与 file cache 各 20% 已占 100 GB，剩余要留给 buffer 与系统。

取舍：调高 `--query-file-limit` 换更长范围，代价是更多对象存储 GET（官方口径最多每文件 2 次）与更高内存；缩短 `--gen1-duration` 降低可见延迟，但文件数成倍增加、更早撞上限；调高 `--file-cache-size` 减少往返但挤压执行内存；`--exec-mem-pool-size` 是硬池，超限查询失败而不是拖垮进程；Core 无 Compactor，文件数只增不减，容量规划必须算“查询窗口 × 写入时长”。

---

## 4. Core vs Enterprise：选型必读

| 能力 | Core（开源） | Enterprise |
|---|---|---|
| 近期数据查询（WAL/内存/last cache） | ✅ 低延迟 | ✅ |
| 历史查询范围 | 受 `--query-file-limit`（默认 432 个 Parquet 文件，约 3 天@10min 粒度，可调大但吃内存） | ✅ Compactor 合并 + 完整历史 |
| 高可用 / 多节点 | ❌ 单进程 | ✅ |
| 后台 Compaction | ❌ | ✅ |
| 安全增强（审计等） | 基础 | ✅ |

> Core 的"72 小时"限制本质是**单次查询可触碰的 Parquet 文件数**（432），不是时间硬编码；写入持续、查询范围小的时候存得远不止 72h 的数据，只是查询受限。需要长期廉价保留 + 全量历史查询 → Enterprise 或自行把 Parquet 交给 DuckDB/Spark 生态。

### 4.1 「72 小时」限制的本质

432 是文件数上限，不是保留期。换算依赖 `--gen1-duration`：

| gen1 粒度 | 432 个文件覆盖的时长 | 说明 |
|---|---|---|
| `10m`（默认） | 72 小时 | 官方默认口径 |
| `5m` | 36 小时 | 文件更小、可见更快 |
| `1m` | 7.2 小时 | 适合低延迟、短查询窗口 |

- **不是“只能存 72 小时”**。数据仍在对象存储，保留期由 database retention 决定；查 30 天前的 1 小时数据完全可以，只要该次查询触碰的文件数小于 432。
- **不是精确 72 小时**。同一时间窗的迟到写入会额外生成文件，实际可查询范围可能小于 432 × 10 分钟。
- **不是“调大就一定行”**。调高上限带来更多对象存储 GET（官方口径最多每文件 2 次）、更高内存、更慢查询，极端情况 OOM。

Core 官方定位是“最近数据引擎”，建议查询窗口保持在小时级。超过这个量级，正确解法是 Enterprise 的 Compaction，或把 Parquet 交给外部引擎做长历史分析。

### 4.2 能力对照表

| 能力 | Core 3.12 | Enterprise 3.12 |
|---|---|---|
| 部署形态 | 单进程、单节点 | 单机或多节点，`--cluster-id` 组集群 |
| 查询范围 | 单查询约 72 小时（432 文件） | Compaction 后支持月/年级历史 |
| Compaction | 无，仅 gen1 | 后台多层合并；3.12 分布式 Compaction beta |
| HA / 只读副本 | 无 | 多写入节点、只读副本、故障切换 |
| 写入限速 / 背压 | WAL 缓冲上限，超出 429 | 无服务级配额；按集群资源与许可 CPU |
| Token 与权限 | 仅 admin token | 资源级 token、过期时间、RBAC、SSO |
| 备份 | 无内置命令，按对象存储顺序手工复制 | 内置全量/增量备份、异步恢复 |
| 行级删除 / 批量导入 | 无（仅删库/表） | 按时间或 tag 谓词删除；Parquet 批量导入 |
| 可观测 | `/health`、`/ready`、system 表、日志 | 增加查询日志、审计、集群级指标 |
| 升级路径 | 版本内升级；3.12 起 Catalog 只能前进（3.11 无法读取） | 滚动升级；跨 Catalog 版本需全节点同步 |
| 许可 | MIT / Apache-2 | 按集群 CPU 核数商业许可 |

### 4.3 许可与商业条款

- **Core**：MIT / Apache-2 双许可，免费，无 CPU 限制，社区支持。
- **Enterprise**：按集群授权、按 CPU 核数计价，不区分物理/虚拟核。Trial 30 天、最多 256 核、全功能；At-Home 2 核、永久、仅限家庭/非商业；Commercial 按合同，按 8/16/32/64/128 核批次售卖，支持多节点与商业使用。
- 许可文件是 JWT，存在对象存储固定路径；启动参数 `--license-type`、`--license-email`、`--license-file`。没有有效许可，服务不启动。
- Core → Enterprise 不需要迁移数据：同一 bucket、同一 `--node-id`，加 `--cluster-id` 与许可参数；历史数据随后由 Compactor 或升级流程重写。
- **Cloud Serverless** 按用量计费，公开牌价量级（2026-11）：写入 $0.0025/MB、查询 $0.012/100 次、存储 $0.002/GB-小时、流出 $0.09/GB；有服务配额，无 HA。

### 4.4 什么信号出现时必须上 Enterprise

1. **查询窗口稳定超过 24 小时**，或仪表盘需要“本月/本季度”聚合；调大 `--query-file-limit` 只能短期续命。
2. **写入节点需要多于一个**，或要求写入不中断（RPO 近零 / RTO 分钟级）；Core 单进程没有故障切换。
3. **合规要求备份与恢复演练**；Core 只有手工复制对象存储，做不到一致性备份与时间点恢复。
4. **需要按用户/团队隔离权限**；Core 只有 admin token，无法做最小权限与审计。
5. **需要行级删除或批量回填**；Core 只能删库/表，历史纠错成本极高。
6. **单机文件数已影响启动与查询**；表数量上百、文件数上万时，Compactor 与分布式 Compaction 是结构解。
7. **需要商业支持与安全认证**（ISO 27001、SOC 2）；Core 只有社区支持。

反向信号：单机、近期数据、开发测试、边缘网关、预算为零——Core 足够，不要为“以后可能”提前付许可费。

---

## 5. 版本演进速览

| 时间 | 版本 | 关键变化 |
|---|---|---|
| 2020–2024 | IOx | 验证 Arrow / Parquet / DataFusion 路线，Rust 重写 |
| 2025-04 | 3.0 GA | Core + Enterprise 首发；SQL、InfluxQL、Processing Engine |
| 2025-07 | 3.3 | 早期功能补齐，Catalog 与查询稳定性迭代 |
| 2026-06 | 3.10 | 性能 Beta（`.pt` 预览）、`/ready` 端点、并行 Compaction、跨库插件查询 |
| 2026-07 | 3.11 | Enterprise：升级存储引擎 GA；新集群默认 `.pt`（以启动日志为准）；单序列查询最高 4×；备份/恢复、批量导入、行级删除 |
| 2026 下半年 | 3.12 | Enterprise：分布式 Compaction beta、批量导入约 3×、按库 schema 强制、RBAC GA；Core：`--max-concurrent-queries` 有限默认 |

Core 版本节奏：语义化版本，minor 大约按月/双月推进；不是每个版本都有 GitHub Release，部分只发 git tag 与 release notes。3.11 调整一批参数名（`--exec-mem-pool-bytes` → `--exec-mem-pool-size`、`--wal-max-write-buffer-size` → `--wal-max-buffered-writes`、`--parquet-mem-cache-size` → `--file-cache-size`），旧名保留为弃用别名；大小参数开始要求单位后缀（`mb`/`gb`/`%`）。3.12 的 Catalog 记录新 feature level，3.11.x 无法读取，升级前必须备份 `catalog/`，回滚只能恢复备份，Core 与 Enterprise 都适用。

2026 的存储引擎升级（PachaTree）：

- 新文件格式 `.pt`，替代 Parquet 作为 Enterprise 默认持久格式；Core 仍是 Parquet。
- 文件内按 column family key、series key、timestamp 排序；line protocol 用 `字段族::字段名` 指定 column family。
- 压缩回到时序特化：时间戳 delta-delta RLE、浮点 Gorilla、低基数 string 字典编码。
- 目标：单序列高选择性查询更快、宽稀疏表（百万列级）可用、Compaction 内存有界。
- 迁移：`--upgrade-pacha-tree`（旧 `--use-pacha-tree` 已弃用），启动时把 Parquet 转 `.pt`，迁移期间混合查询；迁移不可逆，需先备份。
- 性能口径：官方称 3.11 对单序列查询最高 4×，3.12 批量导入约 3×（导入耗时下降 64–70%）；均为官方博客口径，实际取决于 schema 与硬件。

Flux 的终局：3.x 不再执行 Flux；v2 与 Cloud TSM 仍在维护期支持。v2 → v3 迁移以 bucket → database 重写为主；Flux 查询由官方工具转 SQL/InfluxQL，复杂管线需手工重写为 Processing Engine 插件。

---

## 6. 常见坑与最佳实践

### 6.1 写入

| # | 症状 | 根因 | 对策 |
|---|---|---|---|
| W1 | 写入 p99 高，CPU 低 | 单条/小批 HTTP，固定开销占主导 | 攒批 5,000 行 / 1 秒；用 3.4 的 Writer |
| W2 | 突然大量 429 | `--wal-max-buffered-writes` 打满 | 客户端指数退避；降速或扩写入节点；勿无界重试 |
| W3 | 时间戳整体偏移 | `precision` 与数据实际精度不匹配 | 显式传 `precision=nanosecond`，或统一上游精度 |
| W4 | 部分行静默缺失 | `accept_partial=true`，坏行只报统计 | 解析 `PartialWriteError` 行号；监控 invalid lines |

### 6.2 建模

| # | 症状 | 根因 | 对策 |
|---|---|---|---|
| M1 | 存储暴涨，压缩比差 | 高基数 tag 当维度，字典编码失效 | 高基数 ID 评估放 field 或拆表；先算基数 |
| M2 | 列数失控、查询变慢 | 动态 schema 把异常字段写成新列 | Enterprise 3.12 可开启按库 schema 强制；或预建表 |
| M3 | 同时间点数据“消失” | 主键相同（tag set + time），field 被覆盖 | 上游加唯一维度或错开 1ns；理解并集语义 |

### 6.3 查询

| # | 症状 | 根因 | 对策 |
|---|---|---|---|
| Q1 | 查询超时/报文件数超限 | 无时间谓词或范围过大，触碰 >432 文件 | 必带 `time` 上下界；缩小窗口；Enterprise Compaction |
| Q2 | 宽表查询慢 | `SELECT *` 让列裁剪失效 | 显式列清单；EXPLAIN 看 `projection` |
| Q3 | gapfill 报错 | 缺少上界或用了月/年窗口 | 补 `time < now()`；窗口用秒到周 |
| Q4 | JSON 结果解析 CPU 高 | 大结果逐行 map 序列化 | 改 `jsonl` 流式，或 Flight SQL 取 Arrow |

### 6.4 运维

| # | 症状 | 根因 | 对策 |
|---|---|---|---|
| O1 | 单机磁盘爆 | `file` 模式把对象存储当本地盘，未设 retention | 生产用 S3/MinIO；设 retention；监控目录 |
| O2 | 进程被 OOM killer 杀 | exec pool + file cache + buffer 超内存 | 降 `--exec-mem-pool-size` / `--file-cache-size`；限并发 |
| O3 | 升级后无法回滚 | 3.12 Catalog 无法回退到 3.11 | 升级前备份 `catalog/` 与 `_catalog_checkpoint` |
| O4 | 插件拖慢写入 | WAL 触发器里做重查询/外部调用 | 重逻辑放定时触发器；WAL 只做轻量过滤 |
| O5 | last cache 内存高 | key 组合基数大 × count | 精简 key 列；降 count；缩短 TTL |

---

## 7. 选型小结

| 维度 | InfluxDB 3 | TimescaleDB | ClickHouse | Prometheus | VictoriaMetrics |
|---|---|---|---|---|---|
| 数据模型 | 表 + tag/field 列 | Postgres 表 + hypertable | 宽表 / MergeTree | metric + label | metric + label |
| 查询语言 | SQL + InfluxQL | 完整 SQL | 完整 SQL | PromQL | PromQL / MetricsQL |
| 高基数 | 强（无 series 索引） | 中（依赖 B-tree/索引） | 强 | 弱（active series 限制） | 较强 |
| 长历史成本 | 对象存储，低 | Postgres 存储，中 | 本地/对象存储，中 | 本地，需 Thanos/Mimir | 本地/对象存储，低 |
| 写入模型 | HTTP/Line Protocol、Flight | SQL/COPY、Postgres 协议 | 批量 INSERT、Kafka 等 | Pull scrape | Pull/Push |
| 运维复杂度 | 低（单二进制）/ 中（集群） | 中（Postgres 运维） | 高 | 低（单机）/ 高（长期） | 低 |
| 最佳场景 | 近期时序 + SQL + 高基数 | 已有 Postgres、关系+时序混合 | 海量 OLAP、日志/事件 | K8s 指标、告警 | Prometheus 替代、高基数指标 |

1. 需要 PromQL 与告警生态 → Prometheus / VictoriaMetrics；v3 不是 PromQL 替代品。
2. 已有 Postgres、需要关系表与时序表 JOIN → TimescaleDB。
3. 海量事件分析、离线 OLAP、SQL 大宽表 → ClickHouse。
4. 需要 line protocol、SQL、高基数、对象存储成本，且能接受“近期/历史分层” → InfluxDB 3。
5. 单机、近期数据、开发/边缘 → Core；长历史 + HA + 权限 + 备份 → Enterprise。

一句话：**v3 用"开放格式 + 标准SQL"换掉了 v2 的"自研孤岛"，代价是近期/历史的分层架构需要你理解 Core 与 Enterprise 的边界**。
