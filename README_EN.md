<div align="center">

# open-guide

**In-depth, hands-on guides for the Go backend ecosystem**

Manuals you can read, search, and copy working code from — not another Hello World.

[![Docs](https://img.shields.io/badge/docs-74%20guides-16a34a?style=for-the-badge)](./README_EN.md)
[![Lines](https://img.shields.io/badge/text-43%2C300%20lines-0ea5e9?style=for-the-badge)](./README_EN.md)
[![Format](https://img.shields.io/badge/format-Markdown%20%2B%20HTML-f59e0b?style=for-the-badge)](./README_EN.md)

[![License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](./LICENSE)
[![Online](https://img.shields.io/badge/read-online-14b8a6?style=flat-square)](https://weisg1999.github.io/open-guide/)
[![CI](https://img.shields.io/github/actions/workflow/status/Weisg1999/open-guide/check-html.yml?style=flat-square&label=CI)](./.github/workflows/check-html.yml)
[![Last commit](https://img.shields.io/github/last-commit/Weisg1999/open-guide?style=flat-square)](https://github.com/Weisg1999/open-guide/commits/main)
[![Go](https://img.shields.io/badge/Go-1.27.4-00ADD8?style=flat-square&logo=go)](https://go.dev)
[![中文](https://img.shields.io/badge/README-中文-red?style=flat-square)](./README.md)

[Read online](https://weisg1999.github.io/open-guide/) · [Guide Index](#2-guide-index) · [Reading Paths](#3-suggested-reading-paths) · [How to Read](#4-two-ways-to-read) · [Writing Rules](#5-required-elements-of-every-guide) · [Contributing](#7-contributing)

</div>

> 📌 Note: the guides themselves are written in Chinese. This English README exists so non-Chinese readers can navigate the repo, understand its structure, and find the right guide (machine translation works well on these pages).

---

<div align="center">

| 📚 Guides | 📝 Text | 📄 Offline manuals | 🖼️ Diagrams | ✅ Writing rules | ⚖️ License |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **74** | **≈ 43,300 lines** | **74 pages** | **127 SVG** | **7 required elements** | **MIT** |

</div>

---

## 1. What this is

`open-guide` is a **documentation-only repository** covering the open-source libraries and language features that Go backend engineers reach for most — and get bitten by most. Each guide is *not* a translation of a project's README; it is a rewrite following one consistent structure:

<div align="center">

`Overview` → `Feature Matrix` → `Internals` → `Hands-on` → `Versions` → `Pitfalls` → `Comparison`

</div>

| 🎯 Problem | ✅ How this repo addresses it |
| --- | --- |
| Official docs are scattered, dated, or just an API list | Reorganized as *internals → code → pitfalls → trade-offs*, so one sitting is enough to get productive |
| Blog posts are version-blind and their conclusions feel risky | Every guide states the **exact upstream version and release date** it was written against |
| You learn the API but never the "why" | Every feature comes with the mechanism behind it (etcd's Raft/MVCC, asynq's Redis data structures, generics' GC Shape, ClickHouse's MergeTree) |

**Who it's for**

| You are | What you get |
| --- | --- |
| New to Go, or filling gaps | The 9 language-core guides: generics → reflection → concurrency → profiling → testing → time zones, each with runnable code |
| Choosing a stack | A head-to-head comparison at the end of every guide, plus cross-guide tables for messaging, data stores and observability |
| Debugging production | Jump straight to "Pitfalls"; the 9 observability guides explain the logs / metrics / traces / alerting split |
| Writing internal standards | The 7-element template plus the build script — fork it, swap the topics, get your own handbook |

> This repo contains **no third-party source code** — only curated explanation. All copyright belongs to the respective upstream projects. See [LICENSE](./LICENSE) and Section 8 below.

---

## 2. Guide Index

<div align="center">

| 🔤 Language | 🌐 Frameworks | 🗄️ Data & Search | 📨 Messaging | 🔭 Observability | 🐳 Deployment |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **14** | **15** | **22** | **8** | **9** | **6** |

</div>

Every guide ships as `MD` (searchable, copyable, PR-friendly) and `HTML` (a dependency-free, single-file offline manual).

### 🔤 Go Language Core <sub>14 guides</sub>

| Topic | What's covered | Files |
| --- | --- | --- |
| **Go Generics** | Type parameters, constraints, generic types & methods, how GC Shape Stenciling actually works, the limits and footguns of generics, hands-on: a type-safe generic cache | [MD](./go-generics/go-generics-tutorial.md) · [HTML](./go-generics/go-generics-tutorial.html) |
| **Go Reflection** | The three laws of reflection, `reflect.Type` / `reflect.Value`, dynamic invocation & mutation, struct tags in depth (how `encoding/json` and ORMs work), performance cost, reflection vs. generics | [MD](./go-reflection/go-reflection-tutorial.md) · [HTML](./go-reflection/go-reflection-tutorial.html) |
| **Go Concurrency & Context** | GMP scheduling, channel internals and select, context cancellation trees, happens-before and atomics, errgroup / singleflight, goroutine leak hunting | [MD](./go-concurrency/go-concurrency-guide.md) · [HTML](./go-concurrency/go-concurrency-guide.html) |
| **Go Profiling** | The five pprof profiles, escape analysis, GC with GOGC / GOMEMLIMIT, `go tool trace`, benchmarks and benchstat, PGO | [MD](./go-perf/go-perf-guide.md) · [HTML](./go-perf/go-perf-guide.html) |
| **Go Testing & Testability** | Table-driven tests and `t.Run`, `t.Parallel` and loop variables, httptest, fake / stub / mock, sqlmock, testcontainers, fuzzing, race and coverage caveats | [MD](./go-testing/go-testing-guide.md) · [HTML](./go-testing/go-testing-guide.html) |
| **Time Zones & Time Handling** | Instant vs civil time, `time.Time` internals, IANA tzdata in containers, nonexistent and repeated DST hours, database time semantics, cross-zone scheduling and daily cut-offs | [MD](./go-time/go-time-guide.md) · [HTML](./go-time/go-time-guide.html) |
| **Go GC & memory** | Tricolor marking and hybrid write barrier, GC trigger and pacer, GOGC / GOMEMLIMIT, escape analysis, size classes and allocation path, stack growth, four goroutine-leak patterns, pprof memory view, `sync.Pool` and arena, diagnosing production GC spikes | [MD](./go-gc/go-gc-guide.md) · [HTML](./go-gc/go-gc-guide.html) |
| **Go 1.2x Modern Features** | 1.22 loop-variable semantics, range-over-func and iter, generic type aliases, unique / weak, slices / maps / slog, toolchain and PGO | [MD](./go-modern/go-modern-guide.md) · [HTML](./go-modern/go-modern-guide.html) |
| **samber/lo** | The Lodash-style generics toolkit: the full slice / map / channel / string / function helper catalog, and how it relates to the stdlib `slices` / `maps` packages | [MD](./samber-lo/samber-lo-guide.md) · [HTML](./samber-lo/samber-lo-guide.html) |
| **Cobra / sqlc** | Command trees and RunE, PersistentFlags vs LocalFlags, Viper binding, the sqlc compilation model and query annotations, NULL type mapping, goose migrations | [MD](./cobra-sqlc/cobra-sqlc-guide.md) · [HTML](./cobra-sqlc/cobra-sqlc-guide.html) |
| **ants** | Goroutine pool scheduling, cap vs queue semantics, blocking and non-blocking failure modes, Invoke and timeouts, panic handling, Running / Free / Waiting metrics | [MD](./ants/ants-guide.md) · [HTML](./ants/ants-guide.html) |
| **google/wire** | Compile-time dependency injection, Provider / ProviderSet, `wire.Bind` / `Struct` / `Value`, cleanup ordering, type uniqueness, trade-offs vs fx / dig | [MD](./wire/wire-guide.md) · [HTML](./wire/wire-guide.html) |
| **Excelize** | OOXML layout, the shared-strings memory bill, plain API vs `StreamWriter`, style pooling, iterator reads, 100k-row exports and template filling | [MD](./excelize/excelize-guide.md) · [HTML](./excelize/excelize-guide.html) |
| **Go Design Patterns** | Which GoF patterns disappear or morph in Go, functional options, middleware chains, strategy as func values, observer as channels, concurrency vs design patterns, when not to use them | [MD](./golang-design-pattern/golang-design-pattern-guide.md) · [HTML](./golang-design-pattern/golang-design-pattern-guide.html) |

### 🌐 Web, Microservices & Governance <sub>15 guides</sub>

| Topic | What's covered | Files |
| --- | --- | --- |
| **Gin** | Radix-tree routing, middleware chain, binding & validation, response rendering, graceful shutdown, v1.10 → v1.12 evolution | [MD](./gin/gin-guide.md) · [HTML](./gin/gin-guide.html) |
| **Kratos** (Bilibili) | API-first / Protobuf-driven development, unified HTTP + gRPC transport, pluggable components (registry / config / log / middleware), v3.0 highlights and the v2 migration path | [MD](./kratos/kratos-guide.md) · [HTML](./kratos/kratos-guide.html) |
| **go-zero** (TAL) | `.api` DSL + `goctl` code generation, built-in adaptive circuit breaking / rate limiting / load shedding, web and RPC in one framework | [MD](./go-zero/go-zero-guide.md) · [HTML](./go-zero/go-zero-guide.html) |
| **gRPC-Go** | HTTP/2 multiplexing and Protobuf encoding, `.proto` contracts and codegen, four streaming modes, interceptor chains, deadline propagation, resolver/balancer | [MD](./grpc/grpc-guide.md) · [HTML](./grpc/grpc-guide.html) |
| **Viper** | Configuration precedence (Set / flag / env / file / remote KV / defaults), `AutomaticEnv` and key replacers, `Unmarshal` + mapstructure, `WatchConfig` hot reload, concurrency and zero-value traps | [MD](./viper/viper-guide.md) · [HTML](./viper/viper-guide.html) |
| **Casbin** | The PERM meta-model and evaluation flow, ACL / RBAC / ABAC / RESTful, `g` role inheritance and multi-tenant domains, adapters and watchers for policy sync, enforcer concurrency and caching, boundaries with OPA | [MD](./casbin/casbin-guide.md) · [HTML](./casbin/casbin-guide.html) |
| **Authentication: JWT / OAuth2 / OIDC** | JWT structure and signing algorithms, the full validation checklist (alg allowlist / iss / aud / exp), JWKS rotation, OAuth2 flows and PKCE, OIDC, refresh rotation and revocation | [MD](./auth/auth-guide.md) · [HTML](./auth/auth-guide.html) |
| **Service Governance** | Four rate-limiting algorithms, per-node vs cluster limits, circuit-breaker states and sliding windows, adaptive limits, retry budgets and idempotency, bulkheads and fallbacks | [MD](./service-governance/service-governance-guide.md) · [HTML](./service-governance/service-governance-guide.html) |
| **Config Center & Dynamic Delivery** | Long polling / Watch / Streaming, versions and rollback, canary delivery with stable keys, local cache and disk fallback, secret isolation and audit, atomic hot reload, cross-service ack and version conflicts | [MD](./config-center/config-center-guide.md) · [HTML](./config-center/config-center-guide.html) |
| **gorilla/websocket** | Handshake and Origin checks, frames vs messages, single reader / single writer model, deadlines and heartbeats, close handshake, read limits and backpressure, horizontal scaling | [MD](./websocket/websocket-guide.md) · [HTML](./websocket/websocket-guide.html) |
| **Sentinel-Go** | Resource / Entry lifecycle, LeapArray sliding window, fail-fast / warm-up / queuing, slow-call and error-ratio breakers, hot-param limiting, rules pushed from etcd / Nacos, Gin / gRPC middleware | [MD](./sentinel/sentinel-guide.md) · [HTML](./sentinel/sentinel-guide.html) |
| **Distributed Locks** | Mutex vs lease vs fencing token, Redis SETNX with Lua release, the Redlock debate, etcd Lease / Txn / revision, storage-side token validation, leader election and renewal, why reentrant locks are a trap, fault injection | [MD](./distributed-lock/distributed-lock-guide.md) · [HTML](./distributed-lock/distributed-lock-guide.html) |
| **Idempotency** | HTTP idempotency semantics and Idempotency-Key, key design, Redis middleware with response caching, DB unique constraints and conditional updates, state-machine CAS, dedup windows and TTL, MQ consumer idempotency, cross-service Saga and transactional messages | [MD](./idempotency/idempotency-guide.md) · [HTML](./idempotency/idempotency-guide.html) |
| **GraphQL (gqlgen)** | Schema-first codegen, field-level resolver execution, N+1 and DataLoader, Relay cursor pagination, error extensions, subscriptions over graphql-ws, depth and complexity limits | [MD](./graphql/graphql-guide.md) · [HTML](./graphql/graphql-guide.html) |
| **Go Layering** | Dependency inversion and interface ownership, domain / application / infrastructure / interface responsibilities, invariants over anemic models, repository boundaries, transactions in use cases, modular monolith | [MD](./architecture/architecture-guide.md) · [HTML](./architecture/architecture-guide.html) |

### 🗄️ Data Stores & Search <sub>22 guides</sub>

| Topic | What's covered | Files |
| --- | --- | --- |
| **MySQL** | B+ tree clustered indexes and table lookups, leftmost-prefix and covering indexes, MVCC / ReadView and isolation levels, next-key locks and deadlocks, `EXPLAIN` for slow queries, replication lag, `database/sql` connection pooling | [MD](./mysql/mysql-guide.md) · [HTML](./mysql/mysql-guide.html) |
| **PostgreSQL** | Tuple-based MVCC and VACUUM, default READ COMMITTED and SSI, B-tree / GIN / GiST / BRIN indexes, `jsonb` with GIN, WAL logical replication, pgx v5 pooling and `CopyFrom`, SQLSTATE-based retries | [MD](./postgresql/postgresql-guide.md) · [HTML](./postgresql/postgresql-guide.html) |
| **Distributed Transactions** | The cost of 2PC / XA, TCC and its three failure modes, Saga orchestration and compensation, the Outbox pattern, transactional messaging, idempotency and reconciliation | [MD](./distributed-transaction/distributed-transaction-guide.md) · [HTML](./distributed-transaction/distributed-transaction-guide.html) |
| **DTM** | Saga with reverse compensation, TCC and empty rollback / suspension, sub-transaction barrier, two-phase messages, XA limits, workflow orchestration | [MD](./dtm/dtm-guide.md) · [HTML](./dtm/dtm-guide.html) |
| **GORM** | Chained API, associations & preloading, transactions and savepoints, hooks, migrator, soft delete, read/write-splitting plugin, generics-based interfaces | [MD](./gorm/gorm-guide.md) · [HTML](./gorm/gorm-guide.html) |
| **go-redis** | Connection pool & `Cmdable`, Pipeline vs TxPipeline, `redis.Nil` semantics, Lua and distributed locks, Stream consumer groups, Cluster slots and hash tags, cache-stampede defences | [MD](./redis/redis-guide.md) · [HTML](./redis/redis-guide.html) |
| **etcd** | Raft consensus, MVCC, the bbolt B+ tree, leases / watches / distributed locks, clientv3 in practice, what's new in v3.6 | [MD](./etcd/etcd-guide.md) · [HTML](./etcd/etcd-guide.html) |
| **InfluxDB 2.x** | Bucket / token model, the TSM engine and TSI index, shard groups and retention, Flux table-stream semantics, tasks & alerting, backup / restore, Flux → SQL migration | [MD](./influxdb-v2/influxdb-v2-guide.md) · [HTML](./influxdb-v2/influxdb-v2-guide.html) |
| **InfluxDB 3** | The Rust rewrite: FDAP stack, catalog and Parquet tiers (gen1 → gen2 → gen3), last value cache, SQL / Flight SQL, processing-engine plugins, Core vs. Enterprise | [MD](./influxdb-v3/influxdb-v3-guide.md) · [HTML](./influxdb-v3/influxdb-v3-guide.html) |
| **MinIO** | S3-compatible object storage, erasure coding, bucket / object model, multipart upload, presigned URLs, the 2025 product-line changes | [MD](./minio/minio-guide.md) · [HTML](./minio/minio-guide.html) |
| **Elasticsearch** | Inverted index and `text`/`keyword` fields, analyzers and IK for Chinese, NRT refresh and segment merge, shard routing and BM25, Bool Query DSL and aggregations, `search_after` + PIT, Alias/Rollover/ILM for time-series indices | [MD](./elasticsearch/elasticsearch-guide.md) · [HTML](./elasticsearch/elasticsearch-guide.html) |
| **MongoDB** | BSON document model and `bson.D` ordering, WiredTiger document-level concurrency, replica sets and oplog, shard-key rules and routing, aggregation pipelines and ESR indexes, transactions and Change Streams | [MD](./mongodb/mongodb-guide.md) · [HTML](./mongodb/mongodb-guide.html) |
| **Object Storage Trio** | The S3 ecosystem after MinIO's archival, Garage / SeaweedFS / Ceph RGW architecture comparison, S3 semantics and consistency, which scale each fits, migrating off MinIO, unified Go SDK access, multipart upload and presigned URLs, lifecycle and capacity planning | [MD](./object-storage/object-storage-guide.md) · [HTML](./object-storage/object-storage-guide.html) |
| **ClickHouse** | part / granule / mark layout, PRIMARY KEY vs ORDER BY, engine family and merge semantics, skip indexes and projections, column codecs and compression, write path with mutations and lightweight deletes, TTL tiering, shards and replicas with Keeper, schema anti-patterns, backpressured batch writer, AggregatingMergeTree combinators, refreshable materialized views, JOIN algorithms and dictionaries, idempotent Kafka ingestion, EXPLAIN and FINAL alternatives, resharding and backup, Prometheus long-term storage | [MD](./clickhouse/clickhouse-guide.md) · [HTML](./clickhouse/clickhouse-guide.html) |
| **OpenSearch** | The ES 7.10 fork and Apache-2.0 licensing, Lucene inverted index and NRT, shard routing, k-NN vector search, ISM and Data Streams, the `opensearch-go` client, compatibility boundaries with Elasticsearch | [MD](./opensearch/opensearch-guide.md) · [HTML](./opensearch/opensearch-guide.html) |
| **TimescaleDB** | Hypertables and chunk partitioning, chunk exclusion and planner behaviour, continuous aggregates, columnar compression, retention and tiering, write concurrency and chunk locks, JOIN boundaries with regular tables, backup and `pg_upgrade` | [MD](./timescaledb/timescaledb-guide.md) · [HTML](./timescaledb/timescaledb-guide.html) |
| **Vector Databases** | Distance metrics and normalization, HNSW's M / efConstruction / efSearch, IVF / PQ, pre-filter vs post-filter, RRF hybrid search, pgvector / Milvus / Qdrant in practice | [MD](./vector-database/vector-database-guide.md) · [HTML](./vector-database/vector-database-guide.html) |
| **golang-migrate** | Version table and dirty semantics, up / down / steps, `embed` + `iofs`, concurrency and advisory locks, irreversible migrations, vs goose / atlas | [MD](./migrate/migrate-guide.md) · [HTML](./migrate/migrate-guide.html) |
| **CDC (Debezium / Canal)** | Row-based binlog, snapshot-to-stream handoff (GTID / file+pos), Debezium envelope, Canal as a fake replica, outbox routing, schema evolution, lag monitoring, large transactions | [MD](./cdc/cdc-guide.md) · [HTML](./cdc/cdc-guide.html) |
| **Sharding** | Vertical vs horizontal split, shard key and gene method, modulo / range / consistent-hash routing, three ways around cross-shard queries, dual-write migration, ShardingSphere-Proxy and Vitess | [MD](./sharding/sharding-guide.md) · [HTML](./sharding/sharding-guide.html) |
| **Local Cache** | TinyLFU vs LRU, bigcache sharding without GC pressure, freecache off-heap storage, singleflight against stampede, two-level invalidation order, cross-instance broadcast | [MD](./local-cache/local-cache-guide.md) · [HTML](./local-cache/local-cache-guide.html) |
| **Distributed ID** | Snowflake layout and clock rollback, worker-id allocation via etcd, segment double-buffer, UUIDv7 and B-tree inserts, gene method, int64 precision and unpredictability | [MD](./distributed-id/distributed-id-guide.md) · [HTML](./distributed-id/distributed-id-guide.html) |

> 💡 Elasticsearch wears two hats: business full-text search and log search. For logs, pair the `trace_id` from the [Zap guide](./zap/zap-guide.md) with [OpenTelemetry](./opentelemetry/opentelemetry-guide.md) traces.

### 📨 Messaging, Tasks & Scheduling <sub>8 guides</sub>

| Topic | What's covered | Files |
| --- | --- | --- |
| **asynq** ⭐ | The flagship guide (1,300+ lines). Redis-backed distributed task queue: task lifecycle, delayed jobs, retries & dead letters, weighted / strict priority queues, deduplication, task aggregation, timeouts and deadlines, Prometheus metrics, deploying the Asynqmon web UI | [MD](./asynq/asynq技术文档与使用手册.md) · [HTML](./asynq/asynq技术文档与使用手册.html) |
| **Apache Kafka** | Partitions and replicas, consumer groups and offsets, ISR and ack semantics, hands-on with `segmentio/kafka-go`, Kafka 4.x dropping ZooKeeper | [MD](./kafka/kafka-guide.md) · [HTML](./kafka/kafka-guide.html) |
| **NATS / JetStream** | Subject addressing and queue groups, JetStream streams and the three retention policies, ack semantics and redelivery control, consumer variants, dead letters and consumer-side idempotency, accounts / TLS, Kubernetes deployment | [MD](./nats/nats-guide.md) · [HTML](./nats/nats-guide.html) |
| **MQTT / EMQX** | Packet and connection lifecycle, QoS 0/1/2 handshakes, sessions and Session Expiry, retained and will messages, shared subscriptions, paho in practice, EMQX 6.x and the BSL licence | [MD](./mqtt/mqtt-guide.md) · [HTML](./mqtt/mqtt-guide.html) |
| **robfig/cron** | 5-field and 6-field cron expressions, parser extensions (`@every`, `@daily`, …), job wrappers (`SkipIfStillRunning`, …), time zones and concurrency, custom jobs | [MD](./robfig-cron/robfig-cron-guide.md) · [HTML](./robfig-cron/robfig-cron-guide.html) |
| **RabbitMQ / RocketMQ** | Exchange/Queue routing, publisher confirms and manual ACKs, Quorum Queues and DLX, CommitLog sequential writes, ordered / transactional / scheduled messages, at-least-once idempotency, and the boundaries with Kafka / NATS / asynq | [MD](./rabbitmq/rabbitmq-guide.md) · [HTML](./rabbitmq/rabbitmq-guide.html) |
| **Temporal** | Durable execution and event-history replay, determinism constraints, durable timers, Activity idempotency and layered retries, Signal / Query / Update, Saga compensation, `GetVersion` and `Continue-As-New`, WorkflowReplayer tests | [MD](./temporal/temporal-guide.md) · [HTML](./temporal/temporal-guide.html) |
| **Watermill** | Publisher / Subscriber abstraction, Router execution model, ack timing and at-least-once, middleware onion ordering, partial publish failures, outbox and idempotency, CQRS, gochannel unit tests and testcontainers integration, dead-letter governance, graceful shutdown on K8s | [MD](./watermill/watermill-guide.md) · [HTML](./watermill/watermill-guide.html) |

> 💡 The five messaging / task guides (Kafka / NATS / asynq / RabbitMQ·RocketMQ / Temporal) each end with a **head-to-head comparison table** — start there if you're making a technology decision.

### 🔭 Observability <sub>9 guides</sub>

| Topic | What's covered | Files |
| --- | --- | --- |
| **Zap** | Zero-allocation hot path and typed Fields, `Logger` vs `SugaredLogger`, the four-layer `zapcore` pipeline (Encoder / WriteSyncer / LevelEnabler), Tee fan-out, sampling and `AtomicLevel`, and how it relates to stdlib `log/slog` | [MD](./zap/zap-guide.md) · [HTML](./zap/zap-guide.html) |
| **log/slog** | Standard-library structured logging in practice: the Logger / Handler / Record / Attr layers, `LevelVar`, a custom ContextHandler injecting `trace_id`, `ReplaceAttr` redaction, fan-out handlers, and bridges to Zap / OTel | [MD](./slog/slog-guide.md) · [HTML](./slog/slog-guide.html) |
| **Prometheus** | Pull model and labelled time series, the four metric types and `rate()`, TSDB inverted index, PromQL / recording rules / Alertmanager, the high-cardinality trap, boundaries with InfluxDB and OTel Metrics | [MD](./prometheus/prometheus-guide.md) · [HTML](./prometheus/prometheus-guide.html) |
| **OpenTelemetry** | Trace/Span model and W3C `traceparent` propagation, Sampler / BatchSpanProcessor / OTLP, Resource and semantic conventions, Gin/gRPC/asynq instrumentation, writing `trace_id` into Zap logs | [MD](./opentelemetry/opentelemetry-guide.md) · [HTML](./opentelemetry/opentelemetry-guide.html) |
| **Grafana Loki** | Label-only indexing cost model, chunks + TSDB index on object storage, Distributor/Ingester/Querier paths, two-stage LogQL and parsers, the high-cardinality trap, compactor and retention, Alloy collection | [MD](./loki/loki-guide.md) · [HTML](./loki/loki-guide.html) |
| **VictoriaMetrics / Thanos** | Prometheus local-TSDB retention and single-node limits, VM single-binary vs. cluster (vminsert / vmselect / vmstorage), MetricsQL, Thanos Sidecar / Store / Query / Compactor, object-storage downsampling and replica dedup, how to choose | [MD](./victoriametrics/victoriametrics-guide.md) · [HTML](./victoriametrics/victoriametrics-guide.html) |
| **Nightingale** | Alerting control plane, business group / target / label model, `rule_config` and `cron_pattern`, alert-engine sharding and heartbeat, mute / subscribe / notify chain, event pipelines, v9 embedded TSDB and AI / MCP | [MD](./nightingale/nightingale-guide.md) · [HTML](./nightingale/nightingale-guide.html) |
| **Alerting Engineering** | State machine and `for`, fingerprint and `group_by` convergence, inhibition and silences, routing and escalation, idempotent notifications, resolution loop, SLO burn rate and alert quality | [MD](./alerting-engineering/alerting-engineering-guide.md) · [HTML](./alerting-engineering/alerting-engineering-guide.html) |
| **OpenTelemetry Collector** | receivers / processors / exporters / connectors pipeline, agent vs gateway topology, consistent-hash tail sampling, spanmetrics and exemplar correlation, sending queues and self-observability | [MD](./otel-collector/otel-collector-guide.md) · [HTML](./otel-collector/otel-collector-guide.html) |

> 💡 `Zap` / `slog` produce logs, `Loki` retrieves them, `Prometheus` handles metrics and `OpenTelemetry` traces — all linked by a shared `service.name` and `trace_id`.

### 🐳 Deployment & Orchestration <sub>6 guides</sub>

| Topic | What's covered | Files |
| --- | --- | --- |
| **Docker / Kubernetes** | Image layers and multi-stage builds, namespaces/cgroups, the declarative reconcile loop, Pod/Deployment/Service, three probes and QoS classes, rolling updates and graceful shutdown, client-go and RBAC | [MD](./docker-k8s/docker-k8s-guide.md) · [HTML](./docker-k8s/docker-k8s-guide.html) |
| **Kubernetes Operator** | Declarative reconciliation and level-triggered design, CRD / Scheme, idempotent Reconcile, resourceVersion conflicts, ownerReference and finalizers, envtest and e2e | [MD](./k8s-operator/k8s-operator-guide.md) · [HTML](./k8s-operator/k8s-operator-guide.html) |
| **Helm** | Chart layout, `.Values` / `.Release` / `.Capabilities` contexts, values merging and `--set` type traps, `_helpers.tpl`, hooks and ordering, dependency toggles, helm diff / rollback, helm-unittest | [MD](./helm/helm-guide.md) · [HTML](./helm/helm-guide.html) |
| **ArgoCD** | GitOps reconciliation, Application / AppProject / ApplicationSet, selfHeal and prune, sync waves and hooks, multi-cluster, SOPS / Sealed Secrets, drift detection and rollback | [MD](./argocd/argocd-guide.md) · [HTML](./argocd/argocd-guide.html) |
| **Release Strategy** | Blue-green / canary / A-B / traffic mirroring, Ingress annotations and APISIX traffic-split, Argo Rollouts analysis, traffic tagging, expand-contract schema changes, cache and MQ pitfalls | [MD](./release-strategy/release-strategy-guide.md) · [HTML](./release-strategy/release-strategy-guide.html) |
| **Service Mesh (Istio / Envoy)** | Sidecar injection and iptables redirection, Envoy xDS objects, VirtualService and DestinationRule, mTLS and authorization, mesh telemetry into OTel, multi-cluster and Ambient, SDK governance vs mesh governance | [MD](./service-mesh/service-mesh-guide.md) · [HTML](./service-mesh/service-mesh-guide.html) |

---

## 3. Suggested Reading Paths

Start with the shape: **Go language and engineering practice form the base; services, data, and messaging are three parallel tracks; reliability and observability cut across all three; everything lands in deployment**.

```mermaid
flowchart TB
    subgraph S0["1. Foundation - Go language and engineering (14 guides)"]
        BASE["Go core<br/>generics · reflection · concurrency · GC/perf<br/>testing · time zones · layering · patterns"]
    end

    subgraph S1["2. Three tracks"]
        direction LR
        SVC["Services (15)<br/>Gin · gRPC · Kratos / go-zero<br/>GraphQL · Casbin · config center · auth"]
        DATA["Data & search (22)<br/>MySQL / PG · Redis · ClickHouse<br/>ES / vectors · time series · object storage"]
        ASYNC["Messaging (8)<br/>Kafka · NATS · RabbitMQ<br/>asynq · Temporal · Watermill"]
    end

    subgraph S2["3. Reliability, cross-cutting"]
        REL["Distributed transactions · CDC · sharding<br/>distributed locks · idempotency · IDs · local cache"]
    end

    subgraph S3["4. Observability (9 guides)"]
        OBS["Zap / slog · Prometheus · OTel<br/>Loki · VM / Thanos · Nightingale<br/>Alerting engineering · OTel Collector"]
    end

    subgraph S4["5. Deployment & delivery (6 guides)"]
        DEP["Docker / K8s · Operator<br/>Helm · ArgoCD · release strategies · service mesh"]
    end

    BASE --> SVC
    BASE --> DATA
    BASE --> ASYNC
    SVC --> REL
    DATA --> REL
    ASYNC --> REL
    REL --> OBS
    OBS --> DEP

    classDef base fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef main fill:#e0f2fe,stroke:#0369a1,color:#075985
    classDef rel fill:#ede9fe,stroke:#7c3aed,color:#5b21b6
    classDef obs fill:#cffafe,stroke:#0891b2,color:#155e75
    classDef dep fill:#f1f5f9,stroke:#475569,color:#1e293b
    class BASE base
    class SVC,DATA,ASYNC main
    class REL rel
    class OBS obs
    class DEP dep
```

With a concrete problem in mind, use this decision graph instead:

```mermaid
flowchart LR
    Q{"What are you solving?"}
    Q -->|"build a service"| A["Gin -> gRPC -> Viper / Casbin"]
    Q -->|"store business data"| B["MySQL / PostgreSQL -> GORM -> go-redis"]
    Q -->|"OLAP / log detail"| C["ClickHouse -> Kafka table engine"]
    Q -->|"async jobs / long flows"| D["asynq (jobs)<br/>Temporal (multi-day flows)"]
    Q -->|"cross-service consistency"| E["Distributed transactions -> Outbox / DTM<br/>then idempotency"]
    Q -->|"slow / memory growth"| F["Go profiling -> Go GC & memory"]
    Q -->|"debugging"| G["Zap / slog -> OTel -> Prometheus -> Loki"]
    Q -->|"ship it"| H["Docker / K8s -> Helm -> ArgoCD -> release strategies"]
```

### Getting started

| Goal | Suggested order |
| --- | --- |
| Solid Go fundamentals | Generics -> Reflection -> **Concurrency & Context** -> **Profiling** -> samber/lo |
| Upgrade Go | **Go 1.2x features** -> behavior changes first, then minor-by-minor |
| Maintainable code | **Go testing** -> table-driven -> httptest -> testcontainers |
| Cross-timezone business | **Time zones** -> store UTC, render in target zone, test DST |
| Slow service / growing memory | **Go profiling** to find hotspots -> **Go GC & memory** for allocation and limits |
| Learn design patterns | **Go design patterns** -> see which patterns vanish first |
| CLI / type-safe SQL | **Cobra / sqlc** -> command tree and generated queries |
| Bound goroutines | **ants** -> cap is concurrency; handle `ErrPoolOverload` |
| Untangled wiring | **google/wire** -> compile-time generation, not startup reflection |
| First API service | **Viper** -> Gin -> **MySQL** -> GORM -> robfig/cron -> **Zap** |
| Excel export | **Excelize** -> use `StreamWriter` beyond ~100k rows |
| Database migrations | **golang-migrate** -> version table and dirty state; dedicated Job in production |

### Services, data, and search

| Goal | Suggested order |
| --- | --- |
| Add authentication | **Auth: JWT / OAuth2 / OIDC** -> validation checklist, then Casbin for authorization |
| Permissions / multi-tenancy | **Casbin** -> PERM model and domain isolation, then OPA / ReBAC trade-offs |
| Microservices platform | Gin -> **gRPC** -> Kratos vs go-zero -> etcd -> asynq -> **Casbin** |
| Real-time push | **gorilla/websocket** -> single writer + heartbeat, NATS for cluster broadcast |
| Data-layer fundamentals | **MySQL** (indexes / transactions / locks) -> GORM -> **go-redis** |
| PostgreSQL as primary | **PostgreSQL** -> compare isolation levels with MySQL -> GORM PG dialect |
| Cache / distributed lock | **go-redis** -> [Distributed Locks](./distributed-lock/distributed-lock-guide.md) for fencing tokens -> etcd for strong coordination |
| Search / log retrieval | **Elasticsearch** / **OpenSearch** (fork and license first) -> Zap `trace_id` + OTel |
| Semi-structured data | **MongoDB** -> alongside MySQL (primary) and ES (search replica) |
| IoT / time series | InfluxDB 2.x -> InfluxDB 3 -> **TimescaleDB** (when joining business tables) -> **MQTT / EMQX** |
| OLAP / log detail | **ClickHouse** -> sort key / partition / batch writes -> Kafka table engine |
| After MinIO archival | [Object Storage Trio](./object-storage/object-storage-guide.md) -> Garage / SeaweedFS / Ceph RGW by scale |
| Semantic search / RAG | **Vector databases** -> start with pgvector, evaluate dedicated stores later |

### Async, consistency, and reliability

| Goal | Suggested order |
| --- | --- |
| Flaky dependencies / spikes | **Service governance** -> rate limit -> circuit break -> retry budget; timeouts first |
| Cross-service writes | **Distributed transactions** -> can you avoid it? -> Outbox / Saga -> **Idempotency** |
| Consistency framework | **DTM** -> read the transaction guide first, then the framework |
| Decoupling / ordered messages | **RabbitMQ / RocketMQ** -> vs asynq for job execution |
| Change brokers without rewriting | **Watermill** -> Router + middleware + outbox; idempotency is still yours |
| Multi-day workflows | **Temporal** -> vs asynq for single async jobs |
| Locks / leader election | [Distributed Locks](./distributed-lock/distributed-lock-guide.md) -> Redis single instance / etcd / fencing token |
| Multi-service config and canaries | **Config Center** -> push/pull models -> stable canary keys and ack -> degradation when the center is down |
| Sharding | **Sharding** -> shard key and gene method -> dual-write migration; **CDC** for sync |
| Change data capture | **CDC** -> binlog format -> snapshot handoff -> Debezium / Canal envelope |
| Unified alerting | **Nightingale** -> rules and notifications; escalate to PagerDuty / FlashDuty |
| Alerting from detection to resolution | **Alerting Engineering** -> fingerprint / `group_by` -> inhibition and escalation -> resolution notices |

### Observability, deployment, and selection

| Goal | Suggested order |
| --- | --- |
| Build observability | **Zap** -> **Prometheus** -> **OpenTelemetry** -> **Loki**, joined by `trace_id` |
| Route and shape telemetry | **OTel Collector** -> pipeline assembly -> tail sampling -> spanmetrics / redaction -> self-observability |
| Low-cost log search | **slog / Zap** -> **Loki** -> jump to OTel via `trace_id` |
| Long-term metrics | **VictoriaMetrics / Thanos** -> single-node scale vs global multi-cluster query |
| Ship and release | **Docker / K8s** -> stdout logs, probes, graceful shutdown |
| Move governance to the infrastructure | **Service mesh** -> injection and redirection -> traffic routing -> mTLS / authorization -> telemetry into Collector |
| Extend K8s API | **Kubernetes Operator** -> CRD + Reconcile; check if Helm is enough |
| Manage env differences | **Helm** -> values merge -> `_helpers.tpl` -> hooks -> `helm diff` |
| GitOps and progressive delivery | **ArgoCD** -> selfHeal / prune -> **Release strategies** canary and rollback |
| Technology selection | Jump to each guide's comparison chapter; cross-read Kafka / NATS / asynq |

> 🔭 **Cross-cutting note**: `Zap` / `slog` emit logs, `Loki` searches them, `Prometheus` holds metrics, and `OpenTelemetry` carries traces — joined by `service.name` and `trace_id`. Every path eventually lands in deployment and release.

---

## 4. Two Ways to Read

| | 📝 Markdown | 📄 Single-file HTML |
| --- | --- | --- |
| **Best for** | Searching, copying code, sending PRs | Reading cover-to-cover, offline manual |
| **Highlights** | Native GitHub rendering, language-tagged code | Sidebar TOC + Hero + syntax highlighting, **zero dependencies, no network, no build step** |
| **Open** | Click any `MD` link in the index | Double-click `*-guide.html`, or serve the folder locally |

<details>
<summary><b>Local preview & maintainer commands</b></summary>

```bash
# Serve the folder locally (recommended for navigation)
cd open-guide
python -m http.server 8000
# then open http://localhost:8000

# Rebuild every HTML page
python tools/build_html.py
python tools/build_html.py --topic gin     # rebuild one guide
python tools/build_html.py --check         # fail if HTML is stale (used by CI)
python tools/build_html.py --audit         # check the 7 required elements
python tools/build_html.py --stats         # structure stats + internal-anchor check
python tools/build_index.py                   # Regenerate the landing page index.html
python tools/build_index.py --check           # Verify the landing page is in sync
```

</details>

> ⚠️ HTML is a **build artifact**, generated from the matching Markdown by `tools/build_html.py`. **Do not edit HTML by hand.** If they ever disagree, **the Markdown file is authoritative**.

The builder uses only the Python 3 standard library — no third-party packages. **All body text comes from Markdown**; the three files below carry presentation data only, and are version-controlled so every HTML page is fully reproducible:

| File | Purpose |
|---|---|
| [`tools/themes.json`](./tools/themes.json) | Per-guide colours, hero subtitle and tags |
| [`tools/fragments.json`](./tools/fragments.json) | SVG architecture diagrams, feature cards and callouts that have no Markdown equivalent, injected by chapter anchor (474 blocks / 127 diagrams) |
| [`tools/anchor_map.json`](./tools/anchor_map.json) | Legacy semantic anchors -> heading slugs, so links inside those blocks keep working |

A new topic needs no build configuration: the script auto-discovers `*/*.md` and assigns a stable palette from the directory name. CI ([`.github/workflows/check-html.yml`](./.github/workflows/check-html.yml)) runs `--check --audit` on every push / PR, which mechanically prevents MD/HTML drift.

---

## 5. Required Elements of Every Guide

The original convention was a strict "7-section" layout. In practice, a deep manual like asynq reads better as nine chapters, while language tutorials naturally progress by difficulty. Forcing a fixed section count hurt the content. The convention is therefore a **checklist of 7 required elements**: numbering and headings are free, the elements are not.

| # | Element | Acceptance criteria | Common equivalent headings |
|---|---|---|---|
| 1 | Positioning | What it is, the problem it solves, key selling points, when *not* to use it | Overview / What is X / Why generics |
| 2 | Capability matrix | A scannable table of capabilities | Feature matrix / Feature catalog / Data model |
| 3 | Internals | Mechanisms — architecture, data structures, execution flow — not an API list | Core concepts / Architecture / Implementation |
| 4 | Runnable hands-on | Language-tagged Go code + commands, copy-paste ready | Hands-on / Full example / Deployment |
| 5 | Versions & evolution | Documented upstream version, recent major changes, migration notes | Version history / Release highlights / Product-line changes |
| 6 | Pitfalls & best practices | Things that actually bite in production, with mitigations | Pitfalls / Common traps / Caveats |
| 7 | Comparison | Head-to-head table against alternatives + a one-line decision rule | Comparison / How to choose / Relation to X |

**Form rules**

- Chapter numbering (`1.`, `一、`, or none) and exact wording are free. One element may span several chapters (asynq splits #4 into feature deep-dive / full example / deployment), or merge with a neighbour.
- **#6 and #7 must be standalone chapters at the end** — they are the most-jumped-to sections and what separates this repo from an API translation.
- Language-feature tutorials (Go Generics, Go Reflection) have no upstream release; #5 may be satisfied by "applicable Go version + language evolution notes". All other elements still apply.
- The opening `>` blockquote (one-line positioning + upstream repo + documented version + license) is the minimum bar for #5.

**Self-check**: `python tools/build_html.py --audit` prints a per-guide element matrix and lists anything missing. CI runs both `--check` and `--audit`.

---

## 6. Upstream Projects & Versions

<details>
<summary><b>Expand the full version table (74 entries)</b></summary>

| Guide | Upstream repo | Version documented |
| --- | --- | --- |
| asynq | [hibiken/asynq](https://github.com/hibiken/asynq) | v0.26.0 · asynqmon v0.7.x |
| etcd | [etcd-io/etcd](https://github.com/etcd-io/etcd) | v3.7 |
| Gin | [gin-gonic/gin](https://github.com/gin-gonic/gin) | v1.12.0 |
| go-zero | [zeromicro/go-zero](https://github.com/zeromicro/go-zero) | v1.10.3 |
| GORM | [go-gorm/gorm](https://github.com/go-gorm/gorm) | v1.31.2 |
| InfluxDB | [influxdata/influxdb](https://github.com/influxdata/influxdb) | 2.10.1（2.x 维护线）/ 3.12 |
| Kafka | [apache/kafka](https://github.com/apache/kafka) | 4.x |
| Kratos | [go-kratos/kratos](https://github.com/go-kratos/kratos) | v3.0.0 |
| MinIO | [minio/minio](https://github.com/minio/minio) | 社区版已归档（2026-04，最后 2025-10-15） |
| NATS | [nats-io/nats-server](https://github.com/nats-io/nats-server) | v2.15 |
| robfig/cron | [robfig/cron](https://github.com/robfig/cron) | v3 |
| samber/lo | [samber/lo](https://github.com/samber/lo) | v1 |
| go-redis | [redis/go-redis](https://github.com/redis/go-redis) | v9 (module path `/v9`) |
| gRPC-Go | [grpc/grpc-go](https://github.com/grpc/grpc-go) | v1.x (stable API, continuous releases) |
| Zap | [uber-go/zap](https://github.com/uber-go/zap) | v1.28.x |
| MySQL | [mysql/mysql-server](https://github.com/mysql/mysql-server) | 9.7 LTS / 26.x Innovation · go-sql-driver v1.x |
| Prometheus | [prometheus/prometheus](https://github.com/prometheus/prometheus) | 3.x · client_golang v1.x |
| OpenTelemetry | [open-telemetry/opentelemetry-go](https://github.com/open-telemetry/opentelemetry-go) | Go SDK v1.x · OTLP |
| OpenTelemetry Collector | [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) | core / contrib v0.166.0 |
| Elasticsearch | [elastic/elasticsearch](https://github.com/elastic/elasticsearch) | 9.x · go-elasticsearch v9 |
| MongoDB | [mongodb/mongo](https://github.com/mongodb/mongo) | 9.0 · mongo-go-driver v2.x |
| ClickHouse | [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) | 26.x · clickhouse-go v2 |
| Docker / Kubernetes | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | Engine 29+ / K8s 1.37 · client-go v0.37 |
| RabbitMQ / RocketMQ | [rabbitmq/rabbitmq-server](https://github.com/rabbitmq/rabbitmq-server) | 4.x / 5.x · amqp091-go / rocketmq-client-go v2 |
| PostgreSQL | [postgres/postgres](https://github.com/postgres/postgres) | 16 / 17 / 18 · pgx v5 |
| Loki | [grafana/loki](https://github.com/grafana/loki) | 3.x · Grafana Alloy |
| Temporal | [temporalio/temporal](https://github.com/temporalio/temporal) | Server 1.3x · sdk-go v1.x |
| log/slog | [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog) | Go 1.21+ (stdlib) |
| Go Generics / Reflection | [Official Go proposal & blog](https://go.dev/blog/laws-of-reflection) | Go 1.18+ |
| Authentication: JWT / OAuth2 / OIDC | [golang-jwt/jwt](https://github.com/golang-jwt/jwt) · [coreos/go-oidc](https://github.com/coreos/go-oidc) | jwt v5 · go-oidc v3 · x/oauth2 |
| Kubernetes Operator | [kubernetes-sigs/controller-runtime](https://github.com/kubernetes-sigs/controller-runtime) | v0.25 · client-go v0.37 · kubebuilder v4.16 |
| Cobra / sqlc | [spf13/cobra](https://github.com/spf13/cobra) · [sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc) | cobra v1.10.2 · sqlc v1.31.1 · goose v3.30 |
| Go 1.2x Modern Features | [go.dev/doc/devel/release](https://go.dev/doc/devel/release) | Go 1.21 → 1.27.4 |
| Go Testing & Testability | [pkg.go.dev/testing](https://pkg.go.dev/testing) | Go 1.27.4 · testify v1.x · testcontainers-go v0.4x |
| Time Zones & Time Handling | [pkg.go.dev/time](https://pkg.go.dev/time) | Go 1.27.4 · IANA tzdata 2026 |
| Service Governance | [alibaba/sentinel-golang](https://github.com/alibaba/sentinel-golang) · [sony/gobreaker](https://github.com/sony/gobreaker) | x/time/rate v0.16 · gobreaker v2.4 · sentinel v1.x |
| Config Center | [alibaba/nacos](https://github.com/alibaba/nacos) · [etcd-io/etcd](https://github.com/etcd-io/etcd) | Nacos 3.3.x · Apollo 2.4.x · etcd v3.7 · Consul 2.0.x |
| Vector Databases | [pgvector](https://github.com/pgvector/pgvector) · [milvus](https://github.com/milvus-io/milvus) · [qdrant](https://github.com/qdrant/qdrant) | pgvector 0.8 · Milvus 2.x · Qdrant 1.x |
| Go Concurrency & Context | [pkg.go.dev/context](https://pkg.go.dev/context) | Go 1.21+ (examples on Go 1.27.4) |
| Go Profiling | [runtime/pprof](https://pkg.go.dev/runtime/pprof) | Go 1.27.4 |
| Distributed Transactions | [temporalio/temporal](https://github.com/temporalio/temporal) · [apache/rocketmq](https://github.com/apache/rocketmq) | Temporal 1.3x · Kafka 4.x · RocketMQ 5.x |
| MQTT / EMQX | [emqx/emqx](https://github.com/emqx/emqx) | 6.3 (5.10 maintained; 5.9+ BSL 1.1) |
| Viper | [spf13/viper](https://github.com/spf13/viper) | v1.21.0 |
| OpenSearch | [opensearch-project/OpenSearch](https://github.com/opensearch-project/OpenSearch) | 3.9.0 (Apache-2.0) |
| VictoriaMetrics / Thanos | [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) · [thanos-io/thanos](https://github.com/thanos-io/thanos) | v1.156.0 / v0.42.5 |
| TimescaleDB | [timescale/timescaledb](https://github.com/timescale/timescaledb) | 2.32.1 (PG 16 / 17 / 18) |
| Alerting Engineering | [prometheus/alertmanager](https://github.com/prometheus/alertmanager) | v0.35.1 · compared with Grafana Alerting / Nightingale |
| Casbin | [casbin/casbin](https://github.com/casbin/casbin) | v3.11.0 |
| Nightingale | [ccfos/nightingale](https://github.com/ccfos/nightingale) | v9.3.0 · Apache-2.0 (donated to CCF ODC in 2022) |
| gorilla/websocket | [gorilla/websocket](https://github.com/gorilla/websocket) | v1.5.3 (maintenance mode) · RFC 6455 |
| Excelize | [qax-os/excelize](https://github.com/qax-os/excelize) | v2.9 |
| golang-migrate | [golang-migrate/migrate](https://github.com/golang-migrate/migrate) | v4.20.1 |
| ants | [panjf2000/ants](https://github.com/panjf2000/ants) | v2.12.1 |
| google/wire | [google/wire](https://github.com/google/wire) | v0.6 |
| DTM | [dtm-labs/dtm](https://github.com/dtm-labs/dtm) | v1.19.0 |
| Watermill | [ThreeDotsLabs/watermill](https://github.com/ThreeDotsLabs/watermill) | v1.5.3 |
| Go Design Patterns | [senghoo/golang-design-pattern](https://github.com/senghoo/golang-design-pattern) | Go 1.22+ |
| Helm | [helm/helm](https://github.com/helm/helm) | Helm 3.19 / 4.x |
| ArgoCD | [argoproj/argo-cd](https://github.com/argoproj/argo-cd) | v3.x |
| Release Strategy | Ingress-NGINX / [apache/apisix](https://github.com/apache/apisix) / [argoproj/argo-rollouts](https://github.com/argoproj/argo-rollouts) | Ingress 1.11+ · APISIX 3.x · Rollouts 1.7+ |
| Service Mesh | [istio/istio](https://github.com/istio/istio) · [envoyproxy/envoy](https://github.com/envoyproxy/envoy) | Istio 1.31.x · Envoy 1.40.x |
| CDC | [debezium/debezium](https://github.com/debezium/debezium) · [alibaba/canal](https://github.com/alibaba/canal) | Debezium 3.x · Canal 1.1.8 |
| Sharding | [apache/shardingsphere](https://github.com/apache/shardingsphere) · [vitessio/vitess](https://github.com/vitessio/vitess) | 5.5.x · 21.x |
| Sentinel-Go | [alibaba/sentinel-golang](https://github.com/alibaba/sentinel-golang) | v1.0.4 |
| Local Cache | [dgraph-io/ristretto](https://github.com/dgraph-io/ristretto) · [allegro/bigcache](https://github.com/allegro/bigcache) · [coocood/freecache](https://github.com/coocood/freecache) | v0.2 · v3.3 · v1.0 |
| GraphQL | [99designs/gqlgen](https://github.com/99designs/gqlgen) | v0.17.x |
| Go Layering | DDD / Clean Architecture / Hexagonal (community practice) | Go 1.24+ |
| Distributed ID | [google/uuid](https://github.com/google/uuid) · [sony/sonyflake](https://github.com/sony/sonyflake) | v1.6 · v2.2 |
| Distributed Locks | [redis/redis](https://github.com/redis/redis) · [etcd-io/etcd](https://github.com/etcd-io/etcd) | Redis 7.x · etcd 3.7 / go-redis v9 |
| Idempotency | [golang/go](https://github.com/golang/go) · Redis / MySQL ecosystem | Go 1.24+ |
| Go GC & Memory | [golang/go](https://github.com/golang/go) | Go 1.24 / 1.27 (stable 1.27.4) |
| Object Storage Trio | [garagead/garage](https://github.com/garagead/garage) · [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) · [ceph/ceph](https://github.com/ceph/ceph) | Garage 1.x/2.x · SeaweedFS 3.x · Ceph Squid/Reef |

</details>

> ⏱ **On freshness:** these projects move fast. Always cross-check against the latest upstream release. If you spot an outdated version or a stale conclusion, an Issue or PR is very welcome.

---

## 7. Contributing

Contributions are very welcome, especially:

| Type | Details |
| --- | --- |
| 🆕 New topics | Supply-chain security (Trivy / SBOM), Apache Pulsar, Iceberg / Paimon, Zanzibar-style ReBAC, … |
| 🔄 Version bumps | Sync a guide after an upstream release |
| 🐛 Corrections | Wrong internals, broken code, outdated conclusions |
| 🛠 Build script | Improve parsing/rendering in `tools/build_html.py` (never hand-edit HTML) |

<details>
<summary><b>Contribution steps</b></summary>

```bash
git clone https://github.com/Weisg1999/open-guide.git
cd open-guide
git checkout -b feat/your-topic
# add your-topic/your-topic-guide.md (cover the 7 required elements)
python tools/build_html.py --topic your-topic
git commit -m "docs: add xxx guide"
git push origin feat/your-topic
```

</details>

<details>
<summary><b>How this repo is maintained</b></summary>

- **Version sweeps**: guides are re-checked against upstream releases (the latest pass covered etcd v3.7, Kafka 4.x, MySQL 9.7, K8s 1.37, Go 1.27.4). Outdated conclusions get rewritten, not patched with addenda.
- **CI as the gate**: every push / PR runs `--check --audit`. Drifted HTML, a missing required element, or an out-of-date index/counter turns the pipeline red.
- **Cost of one guide**: write the Markdown (7 elements) → `build_html.py --topic` → update the index and counters → open a PR.
- **What we don't do**: no third-party source code, no machine-translated API dumps, no splitting one topic into filler pages.

</details>

<details>
<summary><b>FAQ</b></summary>

| Question | Answer |
| --- | --- |
| Why are the guides in Chinese? | They target Chinese-speaking Go developers; this English README covers navigation and structure. |
| Is there a sample project? | No. Code lives inline and can be copied section by section; keeping the repo documentation-only avoids drift between samples and prose. |
| Will the guides go stale? | Every guide states its upstream version, and CI keeps HTML in sync. PRs that bump versions are welcome. |
| Can I reuse this for training? | Yes — MIT, just keep the copyright notice. Upstream projects' licenses are their own. |
| The HTML page is blank or unstyled. | HTML is a build artifact: rerun `python tools/build_html.py`. Never hand-edit it. |

</details>

**Writing conventions** (consistency is what makes the collection readable):

1. Open with a `>` blockquote: one-line positioning + upstream repo link + documented version & license.
2. Cover the 7 required elements in [Section 5](#5-required-elements-of-every-guide) (numbering/headings are flexible, the elements are not).
3. Tag every code block with its language (``` ```go ```, ``` ```bash ```) and make it runnable.
4. End with two standalone chapters: "Pitfalls & Best Practices" and "Comparison" (the latter needs a head-to-head table and a one-line decision rule).
5. HTML is built with `python tools/build_html.py` from the Markdown — **never hand-edit HTML**. Keep the naming convention `<topic>/<topic>-guide.{md,html}`.

---

## 8. License & Disclaimer

**This repository**: the documentation content — the original explanations, structure and diagrams in the Markdown and HTML files — is released under the **MIT License**. See [LICENSE](./LICENSE).

```
MIT License

Copyright (c) 2026 Weisg1999
```

You are free to use, copy, modify, merge, publish and distribute these documents (including for commercial purposes), provided the copyright notice and this permission notice are retained.

**Regarding upstream projects**

- This repository contains **no source code from the upstream projects** — only educational notes and explanations.
- Copyright for each upstream project belongs to its respective authors; their licenses (mostly MIT / Apache-2.0, MinIO Community Edition is AGPLv3) are authoritative in their own repositories. **The MIT license covers only the original compilation in this repo, not the upstream projects themselves.**
- Code samples and architectural explanations are compiled from the projects' official READMEs, Wikis, godocs and public source code.
- The content is provided for reference only. Validate against official documentation and your own benchmarks before relying on it in production.

---

<div align="center">

**If these guides helped you, a ⭐ would mean a lot — and feel free to share the repo with a teammate who writes Go.**

[Guide Index](#2-guide-index) · [Reading Paths](#3-suggested-reading-paths) · [Contributing](#7-contributing) · [中文](./README.md)

<sub>Markdown is the single source of truth · HTML is a build artifact · 74 guides / 43,300 lines · © 2026 Weisg1999</sub>

</div>
