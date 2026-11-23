# ClickHouse 技术介绍与使用指南（Go OLAP 视角）

> 列式 OLAP 数据库：MergeTree 存储引擎、向量化执行、稀疏主键索引与数据跳过索引，把「亿级明细秒级聚合」变成常规操作。
> 上游：<https://github.com/ClickHouse/ClickHouse>　|　服务端主线：**26.x**（26.10，按年/月编号，月度发布；整理于 2026-11）　|　Go 客户端：[ClickHouse/clickhouse-go](https://github.com/ClickHouse/clickhouse-go) v2
> 协议：Apache-2.0；具体版本以上游最新 release 为准。

---

## 1. 项目简介

[MySQL 篇](../mysql/mysql-guide.md) 面向「一行一行地改」，[Elasticsearch 篇](../elasticsearch/elasticsearch-guide.md) 面向「一段文本怎么找到」，ClickHouse 面向的是第三种问题：**几亿行明细，按若干维度聚合出一张报表，还要够快**。它是 OLAP（分析型）数据库，不是 OLTP。

它快的三个根本原因：**列式存储**（只读取查询涉及的列，同类型数据压缩比极高）、**MergeTree 追加写 + 后台合并**（不做随机更新）、**向量化执行**（按列批量喂给 SIMD，而不是逐行解释）。

### 1.1 它到底解决什么问题

一个具体场景比十句定义有用。假设有一条埋点链路，每天 3 亿条事件，业务要回答这些问题：

| 问题 | 典型查询 | ClickHouse 上的耗时量级 |
|---|---|---|
| 昨天各端 DAU、PV | `GROUP BY platform` + `uniq(user_id)` | 亚秒 ~ 2 秒 |
| 某活动的漏斗转化 | 多步 `countIf` + 时间窗 | 1~3 秒 |
| 近 30 天某事件的分时曲线 | `GROUP BY toStartOfHour(ts)` | 秒级 |
| 某用户最近 100 条行为 | `WHERE user_id = ? ORDER BY ts DESC LIMIT 100` | 几十毫秒（走排序键） |
| 全量明细导出 Parquet 给算法 | `SELECT * ... FORMAT Parquet` | 分钟级（吞吐为主） |

同样的问题在 MySQL 上，3 亿行的 `GROUP BY` 基本是「加机器 + 建宽表 + 预聚合」三件套，而且预聚合一旦建错维度就要重做。

### 1.2 它不适合什么

这一节比上一节更重要。ClickHouse 有明确的能力边界，越界使用会非常痛苦：

- **按主键高频点查与更新**：没有行锁、没有事务，`UPDATE` 是异步重写 part；单行点查的性能远不如 MySQL
- **高并发小事务**：官方建议单查询吞吐优先，几千 QPS 的点查场景不合适（并发点查是 Doris/StarRocks 的强项）
- **全文相关性检索**：有倒排/全文索引的尝试，但 BM25 排序、短语匹配仍是 Elasticsearch 的地盘
- **唯一约束与强一致**：`ReplacingMergeTree` 只是「最终去重」，不是约束
- **高频 KV / 缓存**：用 [Redis](../redis/redis-guide.md)
- **纯指标监控与告警**：用 [Prometheus](../prometheus/prometheus-guide.md)，ClickHouse 更适合做它的长期存储（见 4.11）

### 1.3 安装与本地起服务

单机开发环境，一条 docker 命令足够：

```bash
docker run --rm -d --name ch-dev \
  -p 9000:9000 -p 8123:8123 \
  --ulimit nofile=262144:262144 \
  clickhouse/clickhouse-server:26.10
curl 'http://localhost:8123/?query=SELECT%20version()'
```

需要副本与分片做实验时，用 compose 起一套两分片两副本（最小可用集群）：

```yaml
services:
  keeper:
    image: clickhouse/clickhouse-keeper:26.10
    volumes: ["./keeper.xml:/etc/clickhouse-keeper/keeper_config.xml"]
  ch01:
    image: clickhouse/clickhouse-server:26.10
    ports: ["9000:9000", "8123:8123"]
    environment:
      CLICKHOUSE_CONFIG: /etc/clickhouse-server/config.d/cluster.xml
    volumes: ["./cluster.xml:/etc/clickhouse-server/config.d/cluster.xml"]
    ulimits: { nofile: { soft: 262144, hard: 262144 } }
  ch02:
    image: clickhouse/clickhouse-server:26.10
    environment:
      CLICKHOUSE_CONFIG: /etc/clickhouse-server/config.d/cluster.xml
    volumes: ["./cluster.xml:/etc/clickhouse-server/config.d/cluster.xml"]
    ulimits: { nofile: { soft: 262144, hard: 262144 } }
```

> 9000 是原生 TCP 协议（Go 客户端用），8123 是 HTTP 接口（`clickhouse-client --host` 或 curl 都能打）。镜像标签 `26.10` 钉死小版本；`26` 这种大版本通配只适合临时试验。

生产环境不建议用容器跑存储节点（IO 与内存配置难调），但**本地验证 schema、跑 `EXPLAIN`、模拟分布式 DDL** 用 compose 最省事。

### 1.4 最小可运行示例

```go
package main

import (
    "context"
    "fmt"
    "time"

    "github.com/ClickHouse/clickhouse-go/v2"
)

func main() {
    conn, err := clickhouse.Open(&clickhouse.Options{
        Addr: []string{"localhost:9000"},
        Auth: clickhouse.Auth{Database: "default", Username: "default"},
    })
    if err != nil {
        panic(err)
    }
    ctx := context.Background()
    if err := conn.Ping(ctx); err != nil {
        panic(err)
    }

    if err := conn.Exec(ctx, `
        CREATE TABLE IF NOT EXISTS events (
            ts      DateTime64(3),
            user_id UInt64,
            event   LowCardinality(String),
            value   Float64
        ) ENGINE = MergeTree
        PARTITION BY toYYYYMM(ts)
        ORDER BY (event, user_id, ts)
    `); err != nil {
        panic(err)
    }

    batch, err := conn.PrepareBatch(ctx, "INSERT INTO events")
    if err != nil {
        panic(err)
    }
    for i := 0; i < 1000; i++ {
        if err := batch.Append(time.Now(), uint64(i%100), "view", 1.0); err != nil {
            panic(err)
        }
    }
    if err := batch.Send(); err != nil {
        panic(err)
    }

    var cnt uint64
    if err := conn.QueryRow(ctx, "SELECT count() FROM events").Scan(&cnt); err != nil {
        panic(err)
    }
    fmt.Println("rows:", cnt)
}
```

这段代码已经包含了三个必须做对的事：**显式建表**（而不是让它自动推断）、**`PrepareBatch` 批量写**（而不是循环 INSERT）、**`ORDER BY` 按「过滤条件 → 高基数时间」排序**。三者做错一个，后面的性能问题都很难补救。

---

## 2. 功能特性总览

| 能力 | 说明 | 详见 |
|---|---|---|
| 存储引擎 | `MergeTree` 家族：`ReplacingMergeTree` / `SummingMergeTree` / `AggregatingMergeTree` / `CollapsingMergeTree` / `Replicated*` | 3.4 |
| 列式存储 | 每列独立文件 + 压缩（LZ4 / ZSTD / Delta / Gorilla）、只读涉及列 | 3.1、3.6 |
| 索引 | **稀疏主键索引**（granule + mark）、数据跳过索引（minmax / set / bloom_filter / tokenbf_v1）、Projection | 3.3、3.5 |
| 分区与生命周期 | `PARTITION BY`（通常按月）、TTL 自动过期与冷热分层、分区级 DROP / MOVE | 3.8 |
| 预计算 | 物化视图（写入时增量聚合）、`AggregatingMergeTree` 组合器、Projection、可刷新物化视图 | 4.5、4.6 |
| 分布式 | `Distributed` 表引擎 + 本地表、分片键、副本与 ClickHouse Keeper | 3.9 |
| 一致性 | `insert_quorum` 写入多数派、`select_sequential_consistency` 读已提交 | 3.9 |
| 数据摄入 | 原生批量 INSERT、`async_insert`、幂等 token、Kafka / S3 / HDFS 表引擎、文件导入导出 | 4.3、4.8 |
| 查询 | 类 SQL 方言、`PREWHERE`、`SAMPLE` 近似查询、数组/Map/JSON 类型、窗口函数、CTE | 4.9 |
| JOIN | `hash` / `partial_merge` / `grace_hash` / `direct` 四种算法、`GLOBAL JOIN`、字典 | 4.7 |
| Go SDK | `clickhouse-go/v2`：`PrepareBatch`、`database/sql` 兼容、结构体扫描、Native/RowBinary 格式 | 4.2、4.3 |
| 运维 | `system.parts` / `system.query_log` / `system.merges` / `system.replicas`、`EXPLAIN`、`BACKUP`、配额 | 4.10 |

---

## 3. 核心概念与原理

### 3.1 列存为什么适合分析

```text
行存 (MySQL):  [id|name|age|city] [id|name|age|city] ...
               → 查询 SELECT avg(age) 必须把整行读进内存

列存 (CH):     [id|id|id...] [name|name|...] [age|age|age...] [city|...]
               → 只读 age 这一段连续数据；同类型值压缩比可达 10~20 倍
               → 连续数组可直接喂 SIMD，一次处理数百个值
```

代价也很直接：**按主键取一整行很慢**（要拼多个列文件），**更新一行几乎不可能**（要重写整个 part）。所以 ClickHouse 的设计前提就是「追加写、批量读」。

列存带来的第二个收益常被忽略：**同类数据放在一起，编码效率极高**。一列全是 `UInt64` 的用户 ID，相邻值差异很小，用 Delta 编码后几乎全是零字节；一列时间戳间隔均匀，用 DoubleDelta 编完只剩常数。这就是为什么 ClickHouse 的原始数据动辄 20:1 压缩，而 MySQL 的 InnoDB 页压缩通常只有 2~3:1。

### 3.2 MergeTree 的物理结构：part / granule / mark

理解这一层，后面所有调优都有依据。

```text
INSERT 一批数据（比如 10 万行）
   │ ① 按 PARTITION BY 算出分区（如 202611）
   │ ② 按 ORDER BY 排序
   ▼
生成一个不可变 part，磁盘目录名 202611_1_1_0
   │   （分区_最小块号_最大块号_合并层级）
   │
   ├── ts.bin / ts.mrk2          每列一对：压缩数据 + mark 索引
   ├── user_id.bin / .mrk2
   ├── primary.idx               稀疏主键索引：每 8192 行存一个排序键值
   └── count.txt / checksums.txt
   ▼
后台 merge：把小 part 合成大 part，同时执行去重、TTL、折叠
```

三个关键数字与结构：

| 概念 | 默认值 | 含义 |
|---|---|---|
| granule（颗粒） | 8192 行 | 索引与读取的最小单位，`index_granularity` 可调 |
| mark（标记） | 每个 granule 一个 | 记录该 granule 在 `.bin` 压缩文件中的偏移 |
| primary.idx | 每个 granule 一项 | 存该 granule 第一行的排序键值 |

读一条查询的执行路径：

```text
WHERE event = 'click'
  ① 二分 primary.idx，找到 event 落在哪些 granule（每项对应 8192 行）
  ② 通过对应 mark 定位 .bin 的压缩块偏移
  ③ 解压这些块，在 8192 行内顺序扫描过滤
```

所以**索引极小**：1 亿行的表，`primary.idx` 只有约 1.2 万项（1e8 / 8192），几十 KB 到几 MB，完全常驻内存。这也解释了 ClickHouse 的一个反直觉特性：**它不靠索引精确到行，而靠「跳过大量不相干的 granule」**。索引的收益取决于数据的物理排序是否与查询条件对齐——这就是 `ORDER BY` 如此重要的原因。

part 是不可变的，这带来两个后果：

- **删除/更新必须重写整个 part**（mutation），代价与 part 大小成正比
- **同一条主键可以存在多份**（不同 part 里），去重只能靠表引擎在 merge 时做

### 3.3 PRIMARY KEY 与 ORDER BY：稀疏索引不是唯一约束

这是最容易误解的一点。建表时 `ORDER BY (a, b, c)` 同时定义了：

1. part 内数据的**物理排序**
2. 稀疏索引的**键**
3. `ReplacingMergeTree` 等引擎的**去重键**

```sql
-- 默认：PRIMARY KEY 等价于 ORDER BY
CREATE TABLE t1 (...) ENGINE = MergeTree ORDER BY (event, user_id, ts);

-- 也可以显式指定更短的索引键：PRIMARY KEY 必须是 ORDER BY 的前缀
CREATE TABLE t2 (...) ENGINE = MergeTree
ORDER BY (event, user_id, ts)
PRIMARY KEY (event);          -- 索引只按 event，粒度更粗但索引更小
```

什么时候该让 `PRIMARY KEY` 短于 `ORDER BY`？当排序键很长、但查询的前缀过滤很单一（永远先按 `event` 过滤）时，缩短索引可以进一步缩小内存占用。**大多数场景直接用默认（两者相同）就够了**，不要过早优化。

需要反复强调的三条：

- **它不是唯一约束**。往 `ORDER BY user_id` 的表里插两次 `user_id = 1`，两行都会在，`SELECT count()` 得到 2
- **它不保证查询顺序**。`ORDER BY` 只保证物理排序，不带 `ORDER BY` 的查询返回顺序不承诺；但 `optimize_read_in_order` 会让带 `ORDER BY` 的查询直接流式读，省掉排序
- **它只对前缀有效**。`ORDER BY (a, b, c)` 上，`WHERE b = 1` 无法用索引跳 granule（可以，但只能靠跳数索引），`WHERE a = 1 AND c = 2` 只能用到 `a`

### 3.4 表引擎家族：合并时的不同行为

所有 `MergeTree` 变体的差异只有一件事：**后台 merge 时怎么处理排序键相同的多行**。

| 引擎 | 合并时行为 | 典型用途 | 查询侧注意 |
|---|---|---|---|
| `MergeTree` | 纯合并，不处理重复 | 日志、明细、埋点 | 无 |
| `ReplacingMergeTree(ver)` | 同排序键保留 `ver` 最大的一行 | 需要「更新」语义的维表、去重 | 用 `argMax` 或 `FINAL` |
| `SummingMergeTree` | 同排序键的数值列相加 | 预聚合计数、求和 | 必须再 `sum()` 一次 |
| `AggregatingMergeTree` | 按 `AggregateFunction` 状态合并 | 精确 UV、分位数、直方图 | 必须用 `-Merge` 函数读 |
| `CollapsingMergeTree(sign)` | `sign=1/-1` 成对抵消 | 实时更新的旧方案 | 必须 `sum(sign)` 过滤，写入顺序敏感 |
| `VersionedCollapsingMergeTree` | 带版本号折叠，容忍乱序 | 乱序写入的更新场景 | 同上，但支持乱序 |
| `GraphiteMergeTree` | 按 rollup 规则降采样 | Graphite 指标 | 老方案，新场景用 MV |
| `Replicated*` | 上述任一种 + 副本同步 | 生产必备 | 需 Keeper |
| `Distributed` | 不存数据，只做路由 | 分片集群入口 | 见 3.9 |
| `SharedMergeTree` | 共享存储，计算与存储分离 | ClickHouse Cloud | 自建一般用不到 |

选择建议：

- **明细表** → `MergeTree`（绝大多数情况）
- **需要按主键「更新」的维表** → `ReplacingMergeTree(ver)`，查询用 `argMax`
- **固定维度的看板** → `AggregatingMergeTree`（精确去重/分位数）或 `SummingMergeTree`（纯求和）
- **还在用 `CollapsingMergeTree`** → 优先考虑 `ReplacingMergeTree` 或轻量 `DELETE FROM`，前者对乱序更宽容

### 3.5 数据跳过索引与 Projection

稀疏主键只对排序键前缀有效。对其他列，可用**跳数索引**在读取前整块跳过 granule：

| 类型 | 适用 | 参数含义 |
|---|---|---|
| `minmax` | 数值/时间范围，且数据局部有序 | 无 |
| `set(n)` | 低基数枚举（n 是每 granule 保留的 distinct 上限） | n 太大会退化为不索引 |
| `bloom_filter(0.01)` | 高基数等值判断（`user_id = ?`） | 误判率 |
| `tokenbf_v1` | 文本按 token 包含（`message LIKE '%timeout%'`） | 支持 `hasToken` |
| `ngrambf_v1` | 中文等无空格文本的子串搜索 | n 元组长度 |
| `minmax` + `GRANULARITY n` | 索引本身也按 n 个 granule 聚合，进一步缩小索引体积 | 默认 1 |

```sql
ALTER TABLE events ADD INDEX idx_uid user_id TYPE bloom_filter(0.01) GRANULARITY 4;
ALTER TABLE events MATERIALIZE INDEX idx_uid;   -- 历史 part 需要显式物化，否则只对新 part 生效
```

**跳过索引的收益完全取决于数据局部性**。如果 `user_id` 在物理上完全随机分布（因为 `ORDER BY` 是 `ts`），每个 granule 里都有各种 `user_id`，bloom filter 一个都跳不掉，白占空间和写入 CPU。判断方法只有一个：

```sql
EXPLAIN indexes = 1
SELECT count() FROM events WHERE user_id = 12345;
-- 关注输出里的 Granules: 选中的 / 总数，跳过率低于 50% 说明索引没起作用
```

`Projection` 是另一种「换排序」的思路：同一份数据按第二种顺序再存一遍，查询优化器自动挑选最合适的投影。

```sql
ALTER TABLE events ADD PROJECTION p_by_user (
    SELECT * ORDER BY user_id, ts
);
ALTER TABLE events MATERIALIZE PROJECTION p_by_user;
```

代价是**额外存储与写入放大**。它适合「同一张表有两条势均力敌的查询路径」；如果只是某个维度偶尔查一次，物化视图或跳数索引更划算。

### 3.6 压缩与编码：为什么同类型列能压 20 倍

ClickHouse 的列文件默认用 LZ4 压缩，但真正省空间的是**列级编码**——它在压缩之前把数据变成更容易压的形式。

| 编码 | 适合的数据 | 效果 |
|---|---|---|
| `Delta` | 单调递增（自增 ID、时间戳） | 相邻值相减，大量 0 与小整数 |
| `DoubleDelta` | 等间隔时间序列（每秒一个点） | 二阶差分，几乎全 0 |
| `Gorilla` | 浮点缓慢变化（传感器、延迟） | 异或编码，重复高位被压掉 |
| `T64` | 有限范围的整数（`Enum`、状态码） | 定长位打包 |
| `LowCardinality` | 低基数 `String`（城市、事件名） | 字典编码，存 ID 而非字符串 |

组合使用：

```sql
CREATE TABLE metrics (
    ts     DateTime CODEC(DoubleDelta, ZSTD(1)),
    host   LowCardinality(String),
    value  Float64 CODEC(Gorilla, ZSTD(1))
) ENGINE = MergeTree ORDER BY (host, ts);
```

经验值（真实数据集差异很大，仅作量级参考）：

| 列类型 | 默认 LZ4 | `CODEC(Delta, ZSTD(1))` |
|---|---|---|
| 单调时间戳 | 4~6× | 15~30× |
| 自增 ID | 3~5× | 10~20× |
| 低基数枚举（用 `LowCardinality`） | 5~10× | 8~15× |
| 随机 UUID 字符串 | 1.5~2× | 2~3× |
| 高熵文本 | 1.2~1.5× | 1.5~2× |

选型原则：**热数据用 LZ4（解压快，查询优先）；冷数据或 TTL 归档用 ZSTD（压缩比优先）**。TTL 里可以按时间自动切换编码：

```sql
ALTER TABLE events MODIFY COLUMN payload
    CODEC(LZ4), -- 近期
    ...
```

更实用的方式是让 TTL 自动重压缩（见 3.8）。

### 3.7 写入路径：part 生成、merge、mutation 与轻量删除

一次 INSERT 的完整旅程：

```text
① 客户端攒批发送（PrepareBatch / Native 格式）
② 服务端按分区键切分、按排序键排序
③ 写临时目录，逐列编码 + 压缩
④ 原子 rename 提交为正式 part
⑤ 后台 merge 线程池按大小与层级挑 part 合并
```

第 ⑤ 步是理解写入瓶颈的关键。merge 的调度由 `background_pool_size`（默认与 CPU 相关）、`max_bytes_to_merge_at_max_space_in_pool` 等参数控制，**当写入速度超过合并速度时，part 数量会持续累积**，最终触发：

```text
DB::Exception: Too many parts (300). Merges are processing significantly slower than inserts
```

默认阈值 `parts_to_throw_insert = 300`（每分区），`parts_to_delay_insert = 150`。这不是靠调大阈值能解决的问题——调大只是把爆炸推迟，正确做法是**减少 part 生成速度**：客户端攒批（1 万行以上）、开 `async_insert`、避免多客户端各自小批量写。

**Mutation（`ALTER ... UPDATE/DELETE`）** 是另一条路径：

```sql
ALTER TABLE events UPDATE value = 0 WHERE event = 'test';
ALTER TABLE events DELETE WHERE ts < '2026-01-01';
```

它的执行模型是「给每个受影响 part 生成一条 mutation 任务，排队后台重写」。三个必须知道的点：

- **异步**：语句返回只代表任务入队。要看进度查 `system.mutations`，要同步等待设 `mutations_sync = 1`（等待当前副本）或 `2`（等待所有副本）
- **代价按 part 全量算**：即使只删 10 行，也要重写整个 part 的所有列
- **不可回滚，且不能中断**：`KILL MUTATION` 只能取消排队中的任务，正在重写的无法停止

**轻量删除 `DELETE FROM`**（23.3+ 稳定）解决了「删少量行」的痛点：

```sql
DELETE FROM events WHERE user_id = 42;
```

它不重写数据，而是写一个 `_row_exists` 掩码列，查询时自动过滤；后台的 `cleanup` 线程再按阈值把掩码合并掉。适合 GDPR 删除、误数据订正这类小比例删除。**大批量删除仍然应该用 `ALTER TABLE ... DROP PARTITION`**，那是元数据操作，毫秒级完成。

### 3.8 TTL 与冷热分层

TTL 是 ClickHouse 少有的「声明式运维」能力，值得认真配：

```sql
CREATE TABLE events (
    ts    DateTime,
    body  String
) ENGINE = MergeTree
PARTITION BY toYYYYMM(ts)
ORDER BY ts
TTL ts + INTERVAL 7 DAY  RECOMPRESS CODEC(ZSTD(10)),
    ts + INTERVAL 90 DAY TO VOLUME 'cold',
    ts + INTERVAL 365 DAY DELETE
SETTINGS storage_policy = 'tiered';
```

三条规则从近到远依次生效：**7 天后重压缩**（省空间）、**90 天后挪到冷盘/对象存储**、**一年后删除**。

几个关键细节：

- TTL 的触发粒度是 **part**，不是行。一个 part 内只要还有未过期的行，整个 part 就不会被删
- `ttl_only_drop_parts = 1`（建议开）让 TTL 只在整 part 过期时才删除，避免为了删几行而重写 part
- TTL 的搬运依赖 `storage_policy` 里定义的 volume/disk，需要先配好多磁盘
- 修改已有表的 TTL：`ALTER TABLE events MODIFY TTL ...`，历史 part 会在下次 merge 时应用

### 3.9 分布式模型：分片、副本、Keeper 与一致性

```text
                    ┌──────────────────────────┐
   查询入口 ───────► │  Distributed 表（逻辑表）  │  不存数据，只做路由与二次聚合
                    └───────────┬──────────────┘
              ┌─────────────────┴─────────────────┐
              ▼                                   ▼
   ┌────────────────────┐              ┌────────────────────┐
   │ shard 1            │              │ shard 2            │
   │  events_local      │              │  events_local      │
   │  (Replicated)      │              │  (Replicated)      │
   │  replica1 / r2     │              │  replica1 / r2     │
   └────────────────────┘              └────────────────────┘
                    ▲
                    │ 副本协调、DDL 队列、分布式 DDL
              ClickHouse Keeper
```

四个角色分清楚：

| 概念 | 职责 | 关键配置 |
|---|---|---|
| 分片（shard） | 数据水平切分，每片存一部分 | `Distributed(cluster, db, table, sharding_key)` |
| 副本（replica） | 同一分片的多份拷贝，提供高可用与读扩展 | `ReplicatedMergeTree(path, replica_name)` |
| Keeper | 存放复制日志、DDL 队列、分布式任务 | 3 节点集群，`raft_configuration` |
| 集群定义 | 声明「有哪些分片、每片有哪些副本」 | `remote_servers` 配置或 `ON CLUSTER` |

**写入 Distributed 表的语义**：先在接收节点写本地临时 part，再异步转发到目标分片。如果目标分片不可用，数据会留在本地队列里（`system.distribution_queue`），可能悄悄堆积。所以**大批量导入建议直写本地表并自己算分片键**，把转发的不确定性移除。

**一致性在两个维度上调**：

```sql
-- 写入：至少写入 2 个副本才算成功（默认 0 = 写入一个即可）
SET insert_quorum = 2;
-- 读取：只读已提交到 quorum 的数据（默认 0 = 不保证）
SET select_sequential_consistency = 1;
```

两者都有代价：`insert_quorum` 让写入延迟取决于最慢副本；`select_sequential_consistency` 会向 Keeper 查询进度，增加读延迟。**只有「写入后必须立刻读到」的场景才需要开**，绝大多数分析场景不需要。

**分布式 DDL** 必须用 `ON CLUSTER`：

```sql
CREATE TABLE events_local ON CLUSTER '{cluster}' (...) ENGINE = ReplicatedMergeTree(...);
CREATE TABLE events ON CLUSTER '{cluster}' AS events_local
ENGINE = Distributed('{cluster}', default, events_local, rand());
```

漏掉 `ON CLUSTER` 只在当前节点建表，是集群环境最常见的低级错误。

### 3.10 查询执行：pipeline、多线程与内存

一条查询在 ClickHouse 里被编译成 **pipeline**：数据源（读取 part）→ 若干 Transform（过滤、聚合、连接）→ 输出。每个环节都可以并行，并行度由 `max_threads`（默认等于 CPU 核数）控制。

```text
读 part 1 ─┐
读 part 2 ─┼─► 并行过滤（PREWHERE）─► 并行聚合（局部 hash 表）─► 合并 ─► 输出
读 part 3 ─┘
```

三个影响性能的参数：

| 参数 | 默认 | 作用 |
|---|---|---|
| `max_threads` | CPU 核数 | 单查询并行度。小查询上开大会浪费，可对小查询限流 |
| `max_block_size` | 65536 | 每次处理的行数，影响向量化效率与内存占用 |
| `max_memory_usage` | 0（不限） | 单查询内存上限，超了直接报错退出 |
| `max_server_memory_usage` | 系统的 90% | 全局上限，超过会拒绝新查询 |

聚合是内存大户。开启溢写后，超限的聚合会临时落盘：

```sql
SET max_bytes_before_external_group_by = 2000000000;  -- 2GB
SET max_bytes_before_external_sort = 2000000000;
```

代价是**性能显著下降**（通常 2~5 倍）。所以更好的策略是：**用物化视图把聚合前移**，而不是让即席查询硬扛。溢写是兜底，不是方案。

### 3.11 与 InfluxDB 3 / Prometheus 的边界

| | ClickHouse | InfluxDB 3 | Prometheus |
|---|---|---|---|
| 存什么 | 任意明细事件 | 时序指标 + 事件 | 近期监控指标 |
| 查询 | 完整 SQL | SQL + InfluxQL | PromQL |
| 保留 | 年/年级，TTL 分层 | 对象存储长期 | 默认短期，remote write 归档 |
| 写入 | 批量极高吞吐 | 高 | 单机受限，靠分片 |
| 典型 | 行为分析、BI、日志明细 | 设备时序 | SLO 与告警 |

三者经常组合使用：**Prometheus 负责近期指标与告警，ClickHouse 承接它的长期存储**（见 4.11），InfluxDB 3 适合 IoT 场景下的高基数设备数据。它们不是替代关系。

---

## 4. 使用实战

### 4.1 建表：把「排序键 + 分区 + 编码」一次定对

建表是唯一无法事后补救的环节。排序键和分区键一旦写进数据目录，改起来就是全量重写。下面是一张生产级埋点表的完整写法：

```sql
CREATE TABLE app.events
(
    ts          DateTime64(3, 'UTC')  CODEC(Delta, ZSTD(1)),
    event_date  Date MATERIALIZED toDate(ts),
    user_id     UInt64               CODEC(Delta, ZSTD(1)),
    event       LowCardinality(String),
    platform    Enum8('ios' = 1, 'android' = 2, 'web' = 3),
    amount      Decimal(18, 2),
    props       Map(String, String)  CODEC(ZSTD(3)),
    INDEX idx_user user_id TYPE bloom_filter(0.01) GRANULARITY 4
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(event_date)
ORDER BY (event, platform, user_id, ts)
TTL event_date + INTERVAL 180 DAY
SETTINGS index_granularity = 8192;
```

每一行都有理由：

| 选择 | 理由 |
|---|---|
| `DateTime64(3, 'UTC')` | 毫秒精度 + 显式 UTC，避免服务端时区导致分区错位 |
| `MATERIALIZED event_date` | 分区键不能直接用 `ts`（DateTime64 作为分区键会产生大量分区），物化出日期列 |
| `CODEC(Delta, ZSTD(1))` | 时间戳与自增 ID 的 Delta 编码收益最大 |
| `LowCardinality(String)` | 事件名基数通常几百，字典编码后省 5~10 倍空间 |
| `Enum8` | 平台三值，比 String 省一个数量级 |
| `ORDER BY (event, platform, user_id, ts)` | 高频过滤低基数在前，高基数时间在后 |
| `TTL ... 180 DAY` | 埋点数据很少需要保留更久，自动清理省运维 |
| `INDEX ... bloom_filter` | 按 `user_id` 点查是第二高频路径，但不在排序键前缀上 |

**五个常见反例**，对照检查自己的表：

| 反例 | 后果 | 正确做法 |
|---|---|---|
| `PARTITION BY toYYYYMMDDhhmmss(ts)` | 分区数爆炸，元数据与 merge 成本失控 | 按月；单月超过 1TB 才考虑按天 |
| `ORDER BY (ts, user_id)` | `user_id` 不在前缀，按用户查询全表扫 | 高频过滤维度放前，`ts` 放后 |
| 所有列都可 `Nullable` | 每列多一个 null 掩码文件，内存与 IO 翻倍 | 用默认值表达「空」，只有真需要三态时才 Nullable |
| `event String` | 字典没建立，压缩比与过滤都差 | `LowCardinality(String)` |
| 没有 TTL | 三年后单表几十 TB，磁盘成本无人认领 | 建表时就配 TTL |

> 判断排序键的土办法：把最常跑的 5 条 SQL 的 `WHERE` 列出来，按「出现次数 × 取值基数」排个序，低基数高频的放前面。然后用 `EXPLAIN indexes = 1` 验证跳过率。

### 4.2 Go 客户端：连接池、超时与重试

```go
func Open() (clickhouse.Conn, error) {
    return clickhouse.Open(&clickhouse.Options{
        Addr: []string{"ch-1:9000", "ch-2:9000"}, // 多节点自动负载均衡与故障转移
        Auth: clickhouse.Auth{
            Database: "analytics",
            Username: "app",
            Password: os.Getenv("CH_PASS"),
        },
        DialTimeout:     5 * time.Second,
        ReadTimeout:     60 * time.Second, // 长查询需要放宽，否则网络层先超时
        MaxOpenConns:    10,
        MaxIdleConns:    5,
        ConnMaxLifetime: time.Hour,
        Compression:     &clickhouse.Compression{Method: clickhouse.CompressionLZ4},
        Settings: clickhouse.Settings{
            "max_execution_time":                  60,
            "max_memory_usage":                    4_000_000_000,
            "max_bytes_before_external_group_by":  2_000_000_000,
            "max_bytes_before_external_sort":      2_000_000_000,
            "async_insert":                        0,
            "wait_for_async_insert":               0,
        },
        BlockBufferSize: 10, // 结果集流的缓冲块数，大结果集可调大
    })
}
```

几个容易踩的点：

- **`ReadTimeout` 要比 `max_execution_time` 大**。否则服务端还没到执行上限，客户端已经断开，日志里只有一条 `i/o timeout`，看不出真实原因
- **`MaxOpenConns` 不要照搬 MySQL 的习惯**。ClickHouse 单查询就会吃满 CPU，10 个并发查询已经能把 16 核跑满，连接数开大只会让每个查询都变慢
- **多地址会轮询 + 故障转移**，但**不区分分片**：连到哪个节点，查询就从哪个节点发起；分布式查询靠 `Distributed` 表，不是靠客户端分发
- **`clickhouse.OpenDB(...)`** 返回 `*sql.DB`，能复用 `database/sql` 生态，但批量写入必须用原生 `PrepareBatch`

### 4.3 批量写入器：缓冲、定时、背压

生产代码里不应该每来一条数据就 `PrepareBatch` 一次。一个带背压的写入器大致长这样：

```go
package chwrite

import (
    "context"
    "errors"
    "sync"
    "time"

    "github.com/ClickHouse/clickhouse-go/v2"
)

var ErrClosed = errors.New("writer closed")

type Event struct {
    Ts     time.Time
    UserID uint64
    Event  string
    Value  float64
}

// Writer 把逐条 Add 聚成批量 INSERT：攒够 maxRows 立即发，否则最多等 maxWait。
type Writer struct {
    conn    clickhouse.Conn
    table   string
    maxRows int
    maxWait time.Duration

    mu     sync.Mutex
    buf    []Event
    err    error
    closed bool

    sem  chan struct{} // 限制在途批次，形成背压
    done chan struct{}
    wg   sync.WaitGroup
}

func NewWriter(conn clickhouse.Conn, table string, maxRows int, maxWait time.Duration) *Writer {
    w := &Writer{
        conn: conn, table: table,
        maxRows: maxRows, maxWait: maxWait,
        buf:  make([]Event, 0, maxRows),
        sem:  make(chan struct{}, 3),
        done: make(chan struct{}),
    }
    w.wg.Add(1)
    go w.flushLoop()
    return w
}

func (w *Writer) flushLoop() {
    defer w.wg.Done()
    ticker := time.NewTicker(w.maxWait)
    defer ticker.Stop()
    for {
        select {
        case <-ticker.C:
            if err := w.Flush(context.Background()); err != nil {
                w.setErr(err)
            }
        case <-w.done:
            return
        }
    }
}

func (w *Writer) Add(ctx context.Context, e Event) error {
    w.mu.Lock()
    if w.closed {
        w.mu.Unlock()
        return ErrClosed
    }
    w.buf = append(w.buf, e)
    if len(w.buf) < w.maxRows {
        w.mu.Unlock()
        return nil
    }
    batch := w.buf
    w.buf = make([]Event, 0, w.maxRows)
    w.mu.Unlock()
    return w.send(ctx, batch)
}

func (w *Writer) Flush(ctx context.Context) error {
    w.mu.Lock()
    if len(w.buf) == 0 {
        w.mu.Unlock()
        return nil
    }
    batch := w.buf
    w.buf = make([]Event, 0, w.maxRows)
    w.mu.Unlock()
    return w.send(ctx, batch)
}

func (w *Writer) send(ctx context.Context, batch []Event) error {
    if len(batch) == 0 {
        return nil
    }
    select {
    case w.sem <- struct{}{}:
    case <-ctx.Done():
        return ctx.Err()
    }
    defer func() { <-w.sem }()

    b, err := w.conn.PrepareBatch(ctx, "INSERT INTO "+w.table)
    if err != nil {
        return err
    }
    for _, e := range batch {
        if err := b.Append(e.Ts, e.UserID, e.Event, e.Value); err != nil {
            _ = b.Abort()
            return err
        }
    }
    return b.Send()
}

func (w *Writer) setErr(err error) {
    w.mu.Lock()
    if w.err == nil {
        w.err = err
    }
    w.mu.Unlock()
}

// Err 返回后台定时 flush 遇到的第一个错误。
func (w *Writer) Err() error {
    w.mu.Lock()
    defer w.mu.Unlock()
    return w.err
}

func (w *Writer) Close(ctx context.Context) error {
    w.mu.Lock()
    w.closed = true
    w.mu.Unlock()
    close(w.done)
    w.wg.Wait()
    return w.Flush(ctx)
}
```

四个设计点值得说明：

| 设计 | 解决的问题 |
|---|---|
| `maxRows` + `maxWait` 双触发 | 高流量时按行数发（低延迟），低流量时按时间发（不饿死） |
| `sem` 容量 3 | 在途批次上限。下游变慢时 `send` 阻塞，把压力反推给 `Add` 调用方 |
| 定时 flush 用独立 goroutine | 避免在 `Add` 里做时间判断，也保证空闲期数据能落盘 |
| `Abort()` 清理 | `Append` 中途失败必须显式 Abort，否则连接上的 batch 状态会污染后续使用 |

参数经验值：**`maxRows` 取 5 万~10 万，`maxWait` 取 1~2 秒**。单批小于 1 万行时，part 生成速度会明显超过 merge 速度。

### 4.4 参数化查询与结果扫描

```go
rows, err := conn.Query(ctx, `
    SELECT event, count() AS cnt, round(avg(value), 2) AS avg_val
    FROM events
    WHERE ts >= ? AND ts < ? AND user_id IN ?
    GROUP BY event
    ORDER BY cnt DESC
    LIMIT 20`, from, to, userIDs)
if err != nil {
    return err
}
defer rows.Close()

for rows.Next() {
    var ev string
    var cnt uint64
    var avg float64
    if err := rows.Scan(&ev, &cnt, &avg); err != nil {
        return err
    }
    fmt.Printf("%s: %d / %.2f\n", ev, cnt, avg)
}
return rows.Err()
```

要点：

- **`IN ?` 可以直接传切片**，驱动会展开成 `IN (?, ?, ?)`；不要自己拼字符串
- **`?` 是位置参数**，ClickHouse 也支持命名参数 `{name:String}` 配合 `clickhouse.Named("name", v)`
- **结果集必须 `rows.Close()`**，否则连接不归还
- **大结果集不要用 `Query` 全捞**，用 `FORMAT Native` 或分批 `LIMIT ... OFFSET`（后者在 CH 上性能不好，优先用游标列做范围分页）
- **写入用 `PrepareBatch`，读取用 `Query`**，两者的缓冲模型不同，可以同时用同一个 `conn`

### 4.5 物化视图：从 Summing 到 AggregatingMergeTree

最简单的 MV 只能做求和：

```sql
CREATE TABLE events_daily (
    day   Date,
    event LowCardinality(String),
    cnt   UInt64,
    total Float64
) ENGINE = SummingMergeTree
ORDER BY (day, event);

CREATE MATERIALIZED VIEW events_daily_mv TO events_daily AS
SELECT toDate(ts) AS day, event, count() AS cnt, sum(value) AS total
FROM events
GROUP BY day, event;
```

查询时**仍然要再 `sum()` 一次**，因为合并尚未完成时同一 `(day, event)` 会有多行。

要做**精确去重（UV）或分位数**，`SummingMergeTree` 就不行了——UV 不能相加。这时用 `AggregatingMergeTree` 配合**组合器**：

```sql
CREATE TABLE events_daily_uv (
    day    Date,
    event  LowCardinality(String),
    users  AggregateFunction(uniq, UInt64),
    p95    AggregateFunction(quantiles(0.95), Float64)
) ENGINE = AggregatingMergeTree
ORDER BY (day, event);

CREATE MATERIALIZED VIEW events_daily_uv_mv TO events_daily_uv AS
SELECT
    toDate(ts)                    AS day,
    event,
    uniqState(user_id)            AS users,   -- 写入用 -State
    quantilesState(0.95)(value)   AS p95
FROM events
GROUP BY day, event;

-- 查询用 -Merge
SELECT day, event,
       uniqMerge(users)              AS uv,
       quantilesMerge(0.95)(p95)     AS p95
FROM events_daily_uv
GROUP BY day, event;
```

三条铁律：

1. **写入端用 `-State`，读取端用 `-Merge`**，两者必须配对
2. **中间层不能再套聚合函数**：`sum(uniqMerge(users))` 是错的，`uniqMerge` 已经是最终值
3. **`AggregateFunction` 列不能直接 SELECT**，直接查会报二进制无法解析

MV 的两个经典坑：

- **只对创建后的数据生效**。历史数据要手动回填：`INSERT INTO events_daily SELECT ... FROM events WHERE ts < '建视图时间'`
- **`POPULATE` 看起来方便，但会在建视图时锁表并丢数据**（建视图期间写入的行会漏）。官方明确不推荐，宁可手动回填

### 4.6 可刷新物化视图与 Projection

24.x 引入的**可刷新物化视图**解决了「只能增量、不能重算」的问题：

```sql
CREATE MATERIALIZED VIEW mv_daily REFRESH EVERY 1 HOUR
TO events_daily AS
SELECT toDate(ts) AS day, event, count() AS cnt
FROM events
GROUP BY day, event;
```

与普通 MV 的区别：

| | 普通 MV | 可刷新 MV |
|---|---|---|
| 触发 | 每次写入实时触发 | 按 `REFRESH EVERY` 定时全量重算 |
| 历史数据 | 不覆盖（需手动回填） | 首次刷新即覆盖全量 |
| 资源 | 跟随写入 | 独立任务，可能瞬时吃满 CPU |
| 适用 | 高吞吐实时聚合 | 逻辑常变、需要重算的报表 |

**Projection** 是另一条路：同一张表按第二种排序存一份副本，查询优化器自动选。

```sql
ALTER TABLE events ADD PROJECTION p_by_user (
    SELECT * ORDER BY user_id, ts
);
ALTER TABLE events MATERIALIZE PROJECTION p_by_user;  -- 历史数据需要物化
```

两者怎么选：

| 场景 | 选择 |
|---|---|
| 聚合结果与明细不同粒度 | 物化视图 |
| 同一份明细需要两种排序 | Projection |
| 需要跨表 join 后聚合 | 物化视图 |
| 只想加速某个维度过滤 | 跳数索引（最轻） |

Projection 的代价是**存储翻倍 + 写入放大约 1.5~2 倍**，写入密集型表慎用。

### 4.7 JOIN 策略与字典

ClickHouse 的 JOIN 一直是弱项，但四种算法覆盖了大多数场景：

| 算法 | 内存特征 | 适用 |
|---|---|---|
| `hash`（默认） | 右表全量进内存 | 右表小于内存（几百万行以内） |
| `partial_merge` | 两侧排序后归并，可用磁盘 | 两大表 join，内存受限 |
| `grace_hash` | 分桶溢写磁盘 | 中大表，介于两者之间 |
| `direct` | 不建哈希表，直接查右表 | 右表是字典或带索引的小表 |
| `full_sorting_merge` | 全排序归并 | 两表都很大且有序 |

```sql
SET join_algorithm = 'grace_hash';   -- 单查询切换
```

**`join_use_nulls` 的语义陷阱**：默认 `0`，LEFT JOIN 未匹配时右表列填**类型默认值**（`0`、`''`）而不是 NULL。这会让 `WHERE right.col IS NULL` 永远不成立。要么设 `join_use_nulls = 1`（有性能代价），要么用 `right.col = ''` 之类的默认值判断。

**小维度表用字典**，比 JOIN 快一个数量级：

```sql
CREATE DICTIONARY dim_user (
    user_id UInt64,
    city    String,
    level   UInt8
)
PRIMARY KEY user_id
SOURCE(CLICKHOUSE(TABLE 'users' DB 'app'))
LAYOUT(HASHED())
LIFETIME(300);   -- 每 5 分钟自动刷新

-- 查询时像函数一样用
SELECT dictGet('dim_user', 'city', user_id) AS city, count()
FROM events GROUP BY city;
```

字典常驻内存、支持自动刷新，是「维表关联」的标准解法。

**`GLOBAL JOIN`**：分布式表上普通 JOIN 会让每个分片各自执行右表子查询；`GLOBAL` 让右表只在发起节点算一次再广播。

```sql
SELECT ... FROM distributed_events AS e
GLOBAL LEFT JOIN users AS u ON e.user_id = u.user_id;
```

### 4.8 Kafka 摄取与幂等写入

```sql
CREATE TABLE events_queue (
    ts      DateTime64(3),
    user_id UInt64,
    event   String,
    value   Float64
)
ENGINE = Kafka
SETTINGS kafka_broker_list = 'kafka:9092',
         kafka_topic_list   = 'events',
         kafka_group_name   = 'ch_events',
         kafka_format       = 'JSONEachRow',
         kafka_num_consumers = 4,
         kafka_max_block_size = 65536;

CREATE MATERIALIZED VIEW events_consumer TO events AS
SELECT * FROM events_queue;
```

要点：

- **Kafka 表引擎本身是消费者**，`SELECT` 它会消费数据并推进 offset，排查时不要直接查
- **`kafka_num_consumers` 不要超过分区数**，多出来的消费者空闲
- **重复消费是常态**（至少一次语义）。要精确一次，目标表用 `ReplacingMergeTree` + 业务主键，或开 `insert_deduplication_token`
- **监控消费 lag**：`system.kafka_consumers`（25.x+）或看 Kafka 侧 consumer group

**幂等写入**（客户端侧）：

```go
ctx = clickhouse.Context(ctx, clickhouse.WithSettings(clickhouse.Settings{
    "insert_deduplication_token": batchID, // 同一 token 的重复提交只落一次
}))
```

去重窗口由 `replicated_deduplication_window`（副本）或 `non_replicated_deduplication_window`（单机）控制，默认 1000 个块。**超出窗口的重复仍会写入**，所以它是「重试幂等」，不是「永久去重」。

### 4.9 查询优化：EXPLAIN、PREWHERE 与 FINAL 的替代

`EXPLAIN` 有四种用法，各自回答不同问题：

```sql
EXPLAIN indexes = 1 SELECT ...;   -- 索引跳过了多少 granule（最常用）
EXPLAIN PIPELINE SELECT ...;      -- 执行计划与并行度
EXPLAIN PLAN SELECT ...;          -- 逻辑计划
EXPLAIN AST SELECT ...;           -- 语法树（调试奇怪语法时用）
```

`indexes = 1` 的输出要盯这两个数：

```text
Granules:  选中 12 / 总数 8192     ← 跳过率 99.85%，索引有效
Granules:  选中 8100 / 总数 8192   ← 索引基本没用，排序键设计有问题
```

**PREWHERE 自动提升**：默认 `optimize_move_to_prewhere = 1`，优化器会把「过滤效率高、列小」的条件自动挪到 PREWHERE，先过滤再读其他列。手写 PREWHERE 的场景已经很少，但理解它能解释为什么宽表查询有时比预期快。

**FINAL 的替代写法**，这是 `ReplacingMergeTree` 上最常见的优化：

```sql
-- 慢：FINAL 在查询时合并所有 part
SELECT * FROM users FINAL WHERE user_id = 42;

-- 快：用 argMax 取最新版本
SELECT user_id, argMax(city, ver) AS city, argMax(level, ver) AS level
FROM users WHERE user_id = 42 GROUP BY user_id;

-- 另一种：LIMIT 1 BY（每个 key 取第一行，需先排序）
SELECT * FROM users ORDER BY ver DESC LIMIT 1 BY user_id;
```

`optimize_read_in_order`：当 `ORDER BY` 与表排序键一致时，直接流式读，省掉排序与内存：

```sql
-- ORDER BY 是 (event, user_id, ts)，下面这条能走顺序读
SELECT * FROM events WHERE event = 'click' ORDER BY user_id, ts LIMIT 100;
```

**窗口函数**性能取决于 `PARTITION BY` 是否与排序键对齐。`PARTITION BY user_id` 在 `ORDER BY (event, user_id, ts)` 的表上需要重排，代价高；如果窗口分析是主要场景，考虑 Projection。

**`SAMPLE`** 用于近似查询，要求建表时声明 `SAMPLE BY`：

```sql
CREATE TABLE events (...) ENGINE = MergeTree ORDER BY (user_id, ts) SAMPLE BY user_id;
SELECT count() * 10 FROM events SAMPLE 0.1;  -- 10% 采样估算
```

### 4.10 运维：DDL、扩容、备份与监控

**分布式 DDL**：

```sql
CREATE TABLE app.events_local ON CLUSTER 'prod' (...) ENGINE = ReplicatedMergeTree(...);
```

`ON CLUSTER` 的操作是**异步**的，返回成功不代表所有节点都完成。要等待用 `SET distributed_ddl_task_timeout = 180`，或查 `system.distributed_ddl_queue`。

**扩容**（增加分片）的稳妥路径：

```text
① 新分片建表（ON CLUSTER，只在新节点）
② 建新的 Distributed 表指向所有分片（包括旧分片）
③ 双写：应用同时写旧表与新表（或写 Distributed 表 + 旧分片保留）
④ 用 INSERT INTO ... SELECT 迁移历史数据到新分片
⑤ 校验行数与关键指标
⑥ 切换读路径到新 Distributed 表，观察一段时间
⑦ 下线旧表
```

**不要指望 `resharding` 工具一键完成**——数据量大的时候，双写 + 分批迁移是唯一可控的方式。

**备份**（23.x+ 内置 `BACKUP`/`RESTORE`）：

```sql
BACKUP TABLE app.events TO S3('https://bucket.s3.amazonaws.com/ch/events-20261123', 'key', 'secret')
SETTINGS compression_method = 'zstd';

RESTORE TABLE app.events FROM S3('...', 'key', 'secret');
```

也可以备份到 `File('/backups/...')` 本地路径。**备份是异步任务**，进度查 `system.backups`。注意：`BACKUP` 会占用 IO，生产环境放在低峰期。

**必看的四张系统表**：

```sql
-- ① part 数量与大小：写入健康的第一个指标
SELECT table, count() AS parts, sum(rows) AS rows, formatReadableSize(sum(bytes_on_disk)) AS size
FROM system.parts WHERE active GROUP BY table ORDER BY parts DESC;

-- ② merge 积压：持续 > 0 说明合并跟不上写入
SELECT table, elapsed, progress, num_parts FROM system.merges;

-- ③ 副本状态：absolute_delay 持续增长说明副本落后
SELECT table, replica_name, is_readonly, absolute_delay, queue_size
FROM system.replicas WHERE absolute_delay > 10;

-- ④ 慢查询
SELECT query_duration_ms, read_rows, memory_usage, query
FROM system.query_log
WHERE type = 'QueryFinish' AND event_time > now() - INTERVAL 1 HOUR
ORDER BY query_duration_ms DESC LIMIT 20;
```

**副本只读（`is_readonly = 1`）几乎总是 Keeper 问题**：Keeper 不可用或会话丢失时，副本会进入只读模式拒绝写入。排查顺序：Keeper 集群健康 → `system.zookeeper` 能否连接 → 网络与防火墙。

### 4.11 把 ClickHouse 当 Prometheus 长期存储

Prometheus 本地只保留 15~30 天，长期指标可以用 ClickHouse 承接：

```sql
CREATE TABLE metrics (
    name      LowCardinality(String),
    labels    Map(String, String),
    value     Float64 CODEC(Gorilla, ZSTD(1)),
    timestamp DateTime64(3) CODEC(DoubleDelta, ZSTD(1))
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(timestamp)
ORDER BY (name, timestamp)
TTL timestamp + INTERVAL 365 DAY;
```

写入路径有两条：

| 方式 | 说明 |
|---|---|
| Prometheus `remote_write` | Prometheus 配 `remote_write` 指向 ClickHouse 的接收端点（需 `prometheus` 接收器配置） |
| OTel Collector | 用 `clickhouseexporter` 直接写，适合已经上了 [OpenTelemetry](../opentelemetry/opentelemetry-guide.md) 的链路 |

查询侧：

```sql
-- 查询某指标近 1 小时的 P99（替代 PromQL histogram_quantile）
SELECT toStartOfMinute(timestamp) AS t,
       quantile(0.99)(value)      AS p99
FROM metrics
WHERE name = 'http_request_duration_seconds' AND timestamp > now() - INTERVAL 1 HOUR
GROUP BY t ORDER BY t;
```

25.x 起还提供了实验性的 `promql` 函数，可以直接跑一部分 PromQL：

```sql
SELECT * FROM promql('http_request_duration_seconds', now() - 3600, now());
```

> 这条路的收益是**统一存储**（指标、日志、Trace 都在一个库，SQL 直接 join），代价是失去了 Prometheus 的原生告警与 recording rules。**常见做法是两者并存**：Prometheus 管近期与告警，ClickHouse 管长期与跨源分析。

---

## 5. 版本演进速览

| 阶段 | 关键变化与迁移注意点 |
|---|---|
| 早期（20.x 前） | MergeTree 成熟，ZooKeeper 承担副本协调；版本号改为「年.月」式月度发布 |
| 21~22.x | 投影（Projection）、窗口函数、`Lightweight DELETE` 雏形、异步插入、ClickHouse Keeper 替代 ZooKeeper、`BACKUP/RESTORE` 实验 |
| 23.x | **轻量 `DELETE FROM` 稳定**、`BACKUP` 逐步 GA、并行副本实验、JSON 类型预览 |
| 24.x | **JSON 类型与动态子列**、**可刷新物化视图**（`REFRESH EVERY`）、并行副本改进、查询并行度与 JOIN 优化 |
| 25.x | `SharedMergeTree` 与存算分离成熟（Cloud 为主）、`promql` 函数实验、`system.kafka_consumers`、聚合与 JOIN 持续提速 |
| 26.x | 当前主线（26.10）：延续月度发布，重点在存算分离、JSON 类型、查询并行度与资源隔离；升级前逐条核对 Breaking Changes |

**迁移注意**：

- ClickHouse 是**月度发布**，小版本迭代快、废弃项多。生产钉死具体版本，升级前逐条读 CHANGELOG 的 Breaking Changes
- **Keeper 替代 ZooKeeper**：新集群直接用 ClickHouse Keeper，老集群迁移需按官方步骤逐节点切换
- `clickhouse-go` **v1 → v2** 是破坏性升级：包路径改 `/v2`、原生 `driver.Conn` 与 `database/sql` 接口分离、`PrepareBatch` 用法变化
- 服务端与客户端大版本不必严格一致，但新语法（参数化数组、JSON 类型、可刷新 MV）需要较新的客户端
- **升级前必须验证的三件事**：现有 `system.mutations` 队列是否清空、是否有正在跑的 `BACKUP`、副本是否全部同步

---

## 6. 常见坑与最佳实践

**写入侧**

1. **逐条 INSERT**：每次生成一个 part → `Too many parts (300)` 报错、merge 线程打满。批量 1 万行起，客户端攒批。
2. **多客户端各自小批量写**：即使每个客户端都攒批，10 个客户端各写 1000 行，part 数量还是 10 倍。要么集中写入，要么用 Kafka 引擎统一入口。
3. **`async_insert` 当万能药**：它让服务端攒批，能缓解小批量问题，但会引入可见性延迟（`wait_for_async_insert = 0` 时写入成功不等于可查），且批量大时反而多一层开销。
4. **`mutations_sync` 忘记开**：`ALTER ... UPDATE` 返回不代表生效，随后读到的还是旧值。需要立刻可见就设 `mutations_sync = 1`，并接受写入变慢。
5. **Mutation 队列堆积**：大批量 `ALTER DELETE` 会生成大量 mutation 任务，`system.mutations` 里 `is_done = 0` 的数量持续增长，此时写入也会被拖慢。删大量数据优先用 `DROP PARTITION`。

**建模侧**

6. **ORDER BY 选错**：把高基数 `ts` 放首位、或把查询几乎不用的字段放首位，稀疏索引形同虚设。按「高频过滤、低基数优先」设计，用 `EXPLAIN indexes = 1` 验证。
7. **分区粒度过细**：按小时分区会产生海量分区，元数据与 merge 成本爆炸。通常按月，单月超过 1TB 才按天。
8. **`Nullable` 滥用**：每列多一个 null mask 文件、有额外开销。能用默认值（`''` / `0`）表达就不要用 Nullable。
9. **低基数字段用 String**：`event`、`status` 这类用 `LowCardinality(String)` 或 `Enum`，压缩与过滤收益明显。
10. **把 `ReplacingMergeTree` 当唯一约束**：去重发生在后台合并、且只在分片内。用 `argMax` / `GROUP BY`，或查询加 `FINAL`（评估读放大）。
11. **MV 上线后才想起历史数据**：MV 只对创建后的写入生效，历史必须显式 `INSERT ... SELECT` 回填。
12. **`POPULATE` 建 MV**：建视图期间锁表且丢数据，官方不推荐。分两步：建表 → 回填 → 建视图。

**查询侧**

13. **滥用 `FINAL`**：它会在查询时合并所有 part，大表上可能慢一个数量级。优先改写成 `argMax` 或 `LIMIT 1 BY`。
14. **`SELECT *`**：宽表上会读回大量无用列。明确列清单，列存的优势才成立。
15. **JOIN 右表过大**：默认 `hash` 会把右表全量载入内存。用字典、`grace_hash` 或先聚合再 join。
16. **`join_use_nulls` 语义误解**：默认 LEFT JOIN 未匹配填默认值而非 NULL，`IS NULL` 判断永远不成立。
17. **分布式表上普通 JOIN**：每个分片各自执行右表子查询，结果可能放大。需要广播时用 `GLOBAL JOIN`。
18. **高基数 GROUP BY OOM**：设 `max_bytes_before_external_group_by` 允许溢写，但性能会掉 2~5 倍；更好的做法是用 MV 预聚合。
19. **窗口函数 PARTITION BY 与排序键不一致**：需要全量重排，代价高。频繁做窗口分析的表考虑 Projection。

**运维侧**

20. **用 UPDATE/DELETE 做业务更新**：mutation 是异步重写整个 part。要改数据就重新导入分区，或设计成追加 + 查询侧取最新。
21. **建表漏 `ON CLUSTER`**：只在一个节点生效，其他节点查不到表。集群环境所有 DDL 都要带。
22. **不监控 parts 与 merges**：`system.parts` 的 part 数、`system.merges` 的积压是写入健康的第一指标，比 CPU 更早报警。
23. **副本只读不报警**：`system.replicas.is_readonly = 1` 通常意味着 Keeper 失联，此时写入全部失败。必须纳入监控。
24. **无查询配额**：一个即席查询吃光内存拖垮集群。按用户/角色设 `max_memory_usage`、`max_execution_time`、并发限制。
25. **时区与精度**：`DateTime` 秒级、`DateTime64(3)` 毫秒级；Go `time.Time` 与服务端时区不一致会让分区落错月份。统一 UTC 并在建表时显式声明。
26. **拿它当 OLTP / 缓存 / 搜索引擎**：无事务、无点查优势、无相关性排序。分别用 [MySQL](../mysql/mysql-guide.md) / [Redis](../redis/redis-guide.md) / [Elasticsearch](../elasticsearch/elasticsearch-guide.md)。

---

## 7. 选型对比

| 维度 | ClickHouse | Elasticsearch | Apache Doris / StarRocks | Apache Druid | Snowflake / BigQuery | DuckDB |
|---|---|---|---|---|---|---|
| 定位 | 通用 OLAP 明细分析 | 检索 + 日志 | 实时数仓 + 并发点查 | 实时 OLAP 多维 | 云数仓 | 嵌入式/单机分析 |
| 存储 | 自研 MergeTree 列存 | 倒排 + doc_values | 列存（LSM + 段） | 列存 + 预聚合 | 对象存储列存 | 本地列存 |
| 查询 | **完整 SQL** | Query DSL / ES SQL | MySQL 协议兼容 SQL | SQL（有限） | 完整 SQL | 完整 SQL |
| JOIN | 支持（需调优） | 不支持 | **强**（CBO 成熟） | 弱 | **强** | 强 |
| 并发点查 | 弱 | 中 | **强**（数千 QPS） | 弱 | 中 | — |
| 全文检索 | 弱（倒排实验性） | **强** | 弱 | 弱 | 弱 | 弱 |
| 写入吞吐 | **极高（批量）** | 高 | 高 | 极高（实时摄取） | 批式为主 | 单进程 |
| 运维复杂度 | 中（自建）/ 低（Cloud） | 高（JVM） | 中（FE/BE 分离） | 高（多组件） | **极低（托管）** | 极低 |
| 典型场景 | 行为分析、日志明细、BI | 搜索、日志检索 | 实时看板 + 点查混合 | 实时多维看板 | 企业数仓 | 本地分析 / ETL |

**ClickHouse 与 Doris/StarRocks 的关键差异**（这是国内选型最常纠结的一组）：

| | ClickHouse | Doris / StarRocks |
|---|---|---|
| 单表大宽表聚合 | **更强**（向量化 + 稀疏索引极致优化） | 强 |
| 多表 JOIN | 一般（需手工调算法） | **更强**（CBO 优化器成熟） |
| 高并发点查 | 弱（单查询吃满 CPU） | **强**（MPP + 点查优化） |
| 数据更新 | 弱（mutation / 轻量删除） | 强（主键模型、部分列更新） |
| 生态与 SQL 兼容 | 类 SQL 方言，函数极丰富 | MySQL 协议兼容，迁移成本低 |
| 运维 | 单进程，简单 | FE + BE，组件更多 |

一句话：**「单表亿级明细的极致聚合」选 ClickHouse；「多表 join + 高并发点查 + 频繁更新」选 Doris/StarRocks**。

**决策路径**：

```text
你的核心负载是什么？
├─ 单表/宽表明细聚合，QPS 不高（< 50）        → ClickHouse
├─ 多表 join 为主，需要 CBO 自动选计划          → Doris / StarRocks
├─ 高并发点查（几千 QPS）+ 明细分析混合         → Doris / StarRocks
├─ 全文检索与相关性排序                         → Elasticsearch
├─ 纯指标监控与告警                             → Prometheus（长期存储可接 ClickHouse）
├─ 本地/单进程分析、ETL 中间步骤、单元测试       → DuckDB
└─ 不想运维、预算充足                           → Snowflake / BigQuery
```

> 最后一句经验：ClickHouse 的性能几乎完全由「**排序键 + 分区 + 批量写入**」这三件事决定，而这三件事都在建表那一刻就定死了。上线前用真实量级的数据跑一遍 `EXPLAIN indexes = 1` 与 `system.query_log`，比事后加机器有效得多。
