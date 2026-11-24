# 对象存储深度指南：Garage / SeaweedFS / Ceph RGW

> S3 协议已成为对象存储的事实标准，本篇接续 [MinIO 指南](../minio/minio-guide.md) 的归档结论，讲清楚 2026 年三条仍活跃的自建路线怎么选、怎么用。
> 上游：[Garage](https://github.com/garagead/garage) · [SeaweedFS](https://github.com/seaweedfs/seaweedfs) · [Ceph](https://github.com/ceph/ceph)　|　版本基线：Garage 1.x/2.x、SeaweedFS 3.x、Ceph Squid/Reef（整理于 2026-11，具体以官方 release 为准）　|　许可证：AGPL-3.0 / Apache-2.0 / LGPL-2.1（主体）

---

## 1. 项目简介

[MinIO 社区版](../minio/minio-guide.md)于 2026-04 归档停维后，自建 S3 兼容对象存储分化为三条路线：**Garage**（Rust，轻量地理分布）、**SeaweedFS**（Go，海量小文件 + POSIX）、**Ceph RGW**（C++，RADOS 之上的全功能对象层）。三者都讲 S3 方言，设计目标却完全不同——选错方向的代价远大于选错品牌。

为什么是 S3？它已从「AWS 的 API」变成对象存储的事实标准：AWS SDK、aws-cli、rclone、Spark/Trino、Velero 都默认会讲 S3。一个实现只要把 `PUT/GET/DELETE` 语义做对，就能接入整个生态——所以替代 MinIO 不必重写业务代码，只需换 endpoint 与凭证。判断「够不够用」的核心不是跑分，而是**你的应用实际调用了哪些 S3 特性**（见 3.1 清单）。

对象存储、文件存储、块存储是三种抽象，不是同一件事的快慢档：

| 维度 | 块存储 (Block) | 文件存储 (File) | 对象存储 (Object) |
|---|---|---|---|
| 接口 | read/write 扇区，iSCSI/FC | POSIX 路径，NFS/SMB | HTTP REST（S3） |
| 命名空间 | 无（裸 LBA） | 树形目录 | 扁平 bucket + key |
| 修改语义 | 原地覆写 | 原地覆写 | 对象不可变，整体替换 |
| 元数据 | 几乎没有 | 有限（inode） | 丰富且可自定义 |
| 扩展上限 | 单卷 TB 级 | 亿级文件即吃力 | 百亿对象 / EB 级 |
| 典型系统 | 云盘、SAN | NAS（ext4/xfs） | S3、Garage、Ceph RGW |

**一句话记住**：数据库要块存储（低延迟随机写），共享目录要文件存储（POSIX），海量只写不改的数据要对象存储（便宜且无限扩展）。把对象存储当文件系统用，是第 6 章要重点讲的反模式。

典型场景决定该看哪条路线：

- **备份归档**：Velero / restic 后端，写多读少、要生命周期与版本回滚——Ceph RGW 最全，Garage 够用且省资源；
- **图片 / 视频**：上传后基本不改，常配 CDN 与预签名直传——海量小图看 SeaweedFS 的 needle 合并；
- **数据湖**：Parquet/ORC 落对象存储，上层用 [ClickHouse](../clickhouse/clickhouse-guide.md) 或 Trino 查询；注意冷热分层与列存格式；
- **制品库**：CI 产物、Docker/Helm 包，强调并发写与预签名分发——让 CI 用预签名 PUT 直传，绕开应用服务器带宽；
- **事件驱动**：上传事件推到 [Kafka](../kafka/kafka-guide.md) 触发下游，注意各家事件字段与投递语义不完全一致。

本篇不重复 MinIO 的安装与 `mc` 用法，聚焦「迁出之后怎么搭、怎么用、怎么避坑」。

---

## 2. 功能特性总览

三家都能给出「一个 S3 endpoint + 一组 AK/SK」，但能力边界差别很大。这张表是 3.3～3.5 的索引，也是选型第一轮筛选：

| 维度 | Garage | SeaweedFS | Ceph RGW |
|---|---|---|---|
| 架构复杂度 | 低：单二进制，节点对等 | 中：master / volume / filer 三组件 | 高：依赖完整 Ceph（MON/OSD/MGR） |
| S3 兼容性 | 主流 API 够用，企业特性少 | 常用 API 覆盖，版本语义较弱 | 最完整：版本/生命周期/配额/WORM |
| 小文件表现 | 一般：每对象独立元数据 | 优秀：needle 合并 + 内存索引 | 中等：依赖 RADOS 与 PG 分布 |
| 多站点复制 | 原生地理分布（设计目标） | 跨集群同步，配置较重 | multisite（zone/zonegroup）成熟 |
| 运维成本 | 极低：单机也能跑 | 中等：盯 master 与 volume 水位 | 高：需专职存储运维与调参 |
| 适用规模 | TB ~ 百 TB，中小/边缘 | 亿级小文件 ~ PB | PB 级，多协议统一底座 |

怎么读：**架构复杂度**决定谁运维（Garage 一人可上手，Ceph 没专职运维不要碰）；**S3 兼容性不是布尔值**，核心 `PUT/GET/DELETE` 三家都行，差异在 `CopyObject`（>5GB 须分片）、版本控制、对象锁、事件通知、STS，按实际调用清单验证；**小文件**是 SeaweedFS 的 needle 主场（3.4），**多站点**看复制是否一等公民；**适用规模**不是性能上限，而是该规模下运维是否轻松。

> 功能支持范围随版本滚动，**以官方 release 为准**。上线前用真实 SDK 跑一遍 3.1 清单，比看任何表格都可靠。

---

## 3. 核心概念与原理

### 3.1 S3 核心语义

三家实现同一套语义，后续差异都是「在这套语义上做了多少」。

**bucket / object**：bucket 是顶级命名空间，object = key（字符串）+ data（字节流）+ metadata（HTTP header 与 `x-amz-meta-*`）。**没有真实目录**，`a/b/c.jpg` 的斜杠只是 key 的一部分，控制台的「文件夹」是按前缀渲染的假象。

核心动词（都有幂等性）：

| 操作 | 方法 | 语义 |
|---|---|---|
| 上传对象 | `PUT /bucket/key` | 整体替换，返回 `ETag` |
| 下载对象 | `GET /bucket/key` | 返回数据流与元数据 |
| 删除对象 | `DELETE /bucket/key` | 删除（开版本则留 delete marker） |
| 探测存在 | `HEAD /bucket/key` | 只返回 header，不取 body |

**ETag**：单 PUT 的 ETag 通常是内容 MD5（带引号），但**分片上传的 ETag 不是整个对象的 MD5**，而是各 part MD5 拼接后再 MD5、末尾带 `-N`（见坑 2）。完整性校验请用 `Content-MD5` / `ChecksumSHA256`，别拿 ETag 当内容指纹。

**multipart upload**：三段式——`CreateMultipartUpload` 拿 `uploadId` → 并发 `UploadPart`（除末片外每片 ≥5MiB，最多 10000 片，单片 ≤5GB）→ `CompleteMultipartUpload`。失败时要么 `AbortMultipartUpload`，要么保留 `uploadId` 做断点续传（4.3）。这是 GB/TB 级对象与续传的基础。

**list 分页**：`ListObjectsV2` 用 `continuation-token`/`start-after` 分页，`max-keys` 是上限而非保证返回数。必须沿 token 翻到 `IsTruncated=false`，漏一页就漏数据（坑 9）。

对接前的最小兼容清单（用真实 SDK 逐项验证）：

```text
[ ] PutObject / GetObject / HeadObject / DeleteObject
[ ] ListObjectsV2 分页（continuation-token 翻到最后一页）
[ ] Multipart：Initiate / UploadPart / Complete / Abort
[ ] CopyObject（含 >5GB 的分片复制）
[ ] Presigned GET / PUT（含自定义 header 签名）
[ ] 版本控制与 delete marker 语义
[ ] 生命周期（过期、非当前版本过期、清理未完成分片）
[ ] 事件通知目标与字段 / x-amz-meta-* 保真 / STS 临时凭证
```

### 3.2 一致性模型

一致性分两层：**read-after-write**（PUT 成功后立刻 GET 能否读到新值）与 **list-after-write**（PUT 成功后 LIST 能否立刻列出新 key）。

历史背景：AWS S3 在 2020-12 之前对覆盖写/删除是**最终一致**，之后升级为所有 PUT/DELETE **强一致**——这是 S3 语义的分水岭，很多老文档还停在旧模型。

| 实现 | 单集群读己之写 | list-after-write | 跨站点 |
|---|---|---|---|
| Garage | 强一致（Raft 元数据） | 强一致 | 异步，异地读旧值属预期 |
| SeaweedFS | 通常强一致（直落 volume） | 依赖 filer 缓存，可能短暂延迟 | 跨集群异步同步 |
| Ceph RGW | 强一致（RADOS 保证） | 强一致 | multisite 异步复制 |
| AWS S3（2020-12 后） | 强一致 | 强一致 | 跨区复制异步 |

结论：**核心路径三家都强一致**，别被「最终一致」的老印象吓住；真正要防的是**跨站点异步复制**——异地读到旧值是设计如此，不是故障。另外同一 key 并发 PUT 是最后写入者胜（LWW），没有文件锁，两个客户端同时写同一 key 会静默覆盖，这是对象不可变 + 整体替换模型的必然（并发竞态的工程处理可参照 [go-perf 指南](../go-perf/go-perf-guide.md)）。

### 3.3 Garage：轻量与地理分布

Garage 用 Rust 写成单二进制，目标明确：**让任何人用一台小机器跑起 S3 兼容存储，并天然支持跨机房/跨地域部署**。

- **数据模型与 Raft**：对象切块后按 `replication_factor` 复制到多节点，放置策略可指定「一份在 A 机房、一份在 B 机房」（核心能力）；节点间用 Raft 共识维护 bucket/key/元数据，故单集群读己之写与 list-after-write 都强一致。Raft 只承载元数据，数据流节点间直连、不经 leader 转发，避免元数据层成瓶颈。
- **轻量与取舍**：无外部依赖（自带 SQLite），单节点小内存也能跑；但企业特性少——无成熟冷热分层、对象锁较弱、部分高级 API 缺失。痛点是「两三个机房各放一份、又养不起 Ceph 团队」时它是最短路径，不适合「PB 级 + 全企业特性」。

### 3.4 SeaweedFS：master / volume / filer 三层

SeaweedFS 用 Go 编写，三层各解决一个明确问题：

```text
                ┌─────────────────────────────┐
   client ─────►│  master（元数据/调度）       │  Raft 选主，维护 volume→server 映射
                └──────────────┬──────────────┘
                               │ 分配 volume / 定位
                ┌──────────────▼──────────────┐
                │  volume（真正存数据）        │  每个 volume 默认 30GB，存 needle
                └──────────────┬──────────────┘
                ┌──────────────▼──────────────┐
                │  filer（可选抽象层）         │  POSIX/FUSE、S3 网关、元数据持久化
                └─────────────────────────────┘
```

- **master**：不存数据，只用 Raft 维护「哪个 volume 在哪台 volume server」的映射。它像调度中心：客户端或 filer 先问 master 拿位置，再直连 volume 读写。
- **volume**：真正存数据处。每个 volume 是一个大文件，里面是大量 **needle**（小文件记录：id + 偏移 + 数据），内存维护 needle id → 磁盘偏移索引，**一次寻道读出小文件**，避开「一文件一 inode」的元数据爆炸——这是扛亿级小文件的根本原因。
- **filer**：可选层，把对象包装成目录树，支持 FUSE（`-mount`）与 S3 网关（`-s3`）；要 POSIX 就挂它，只要 S3 可绕过。取舍：小文件与 FUSE 是主场，但组件多、大对象吞吐需调 part size 与并发（见 [go-perf 指南](../go-perf/go-perf-guide.md)），版本语义弱于 Ceph。对象是「海量小文件」或「要 POSIX 给不能改的旧应用」时选它。

### 3.5 Ceph RGW：RADOS 之上的完整对象层

Ceph 底层 RADOS 提供可靠、自修复、可扩展的对象存储，**RGW 是在 RADOS 之上实现的 S3/Swift 兼容网关**。

- **站在 RADOS 肩上**：CRUSH 决定数据分布，PG 做复制与恢复，scrub 做一致性校验；RGW 把 S3 语义翻译成 RADOS 操作，继承高可用、自修复与在线扩容。
- **功能最全**：版本控制、生命周期、配额、对象锁/WORM、多站点复制（zone/zonegroup）、完整 IAM 都是成熟能力；需要合规留痕 + 多站点的场景，它是自建阵营里最接近 AWS S3 的。
- **代价与生态**：重——要 MON/OSD/MGR/RGW，还要调 PG 数、CRUSH map、replica size，**没有专职运维不要上**；但块（RBD）/文件（CephFS）/对象（RGW）一体，与 Rook、OpenStack 集成成熟。已有 Ceph 或需 PB 级统一底座时选它，否则运维成本会压过收益。

### 3.6 从 MinIO 迁出：路径与校验

接续 MinIO 结论——**新部署不再选社区版，存量「不动 + 常备退路」**。迁出有三条主流工具路径：

```text
mc mirror   : MinIO Client 原生，支持 --watch 增量、--preserve 元数据/时间戳
rclone      : 云存储「瑞士军刀」，S3→S3 配置简单，支持 --checksum 校验与断点续传
S3 Batch    : AWS 托管批量操作，适合云上 S3 之间或清单驱动的大规模迁移
```

迁移四步法（拿时间换安全）：

```bash
mc mirror local/oldbucket target/newbucket --preserve --overwrite   # 1) 首轮全量，业务不停
mc mirror --watch local/oldbucket target/newbucket --preserve       # 2) 增量追平，直到切换窗口
mc ls --recursive local/oldbucket | wc -l                           # 3) 校验：对象数 + 抽样 ETag
mc ls --recursive target/newbucket | wc -l
```

第 4 步是**双写过渡**：切换期应用同时写两端，确认无误后摘旧端。四个兼容点必须提前确认：`x-amz-meta-*` 与 Last-Modified 是否保真（`--preserve` 只保一部分，要抽样验证）；历史版本与 delete marker 要不要一起迁；>5GB 的 `CopyObject` 须分片复制；事件字段可能变，消费端要兼容（见 [Kafka 指南](../kafka/kafka-guide.md)）。

经验法则：**先迁冷数据、再迁热数据、最后双写切换**——数据始终在两个地方，退出成本才最低。

---

## 4. 使用实战

### 4.1 docker-compose 最小可跑

下面是 Garage 与 SeaweedFS 的最小可跑配置，目的是「先把 endpoint 跑起来验证 SDK」；生产还需补 TLS、备份、资源限制与监控，编排细节见 [Docker/K8s 指南](../docker-k8s/docker-k8s-guide.md)。

Garage（`garage.toml` 以 `text` 展示，它不是 YAML）：

```yaml
services:
  garage:
    image: dxflrs/garage:v2.x          # 固定具体 tag，以官方 release 为准
    container_name: garage
    ports: ["3900:3900", "3901:3901", "3902:3902"]  # S3 / Admin / RPC
    volumes:
      - ./garage.toml:/etc/garage.toml:ro
      - ./data:/var/lib/garage/data
      - ./meta:/var/lib/garage/meta
    command: ["-c", "/etc/garage.toml", "server"]
```

```text
# garage.toml — 单机最小配置
metadata_dir = "/var/lib/garage/meta"
data_dir = "/var/lib/garage/data"
db_engine = "sqlite"
replication_factor = 1
rpc_bind_addr = "[::]:3902"
rpc_public_addr = "127.0.0.1:3902"

[s3_api]
api_bind_addr = "[::]:3900"
s3_region = "us-east-1"
root_credentials = "key:secret"      # 生产用 access_key_id/secret_access_key
```

```bash
docker compose up -d
docker compose exec garage garage bucket create photos
docker compose exec garage garage bucket allow --read --write photos --key dev
AWS_ACCESS_KEY_ID=key AWS_SECRET_ACCESS_KEY=secret \
  aws --endpoint-url http://127.0.0.1:3900 s3 ls
```

SeaweedFS（master / volume / filer，filer 开 S3 网关）：

```yaml
services:
  master:
    image: chrislusf/seaweedfs:3.xx   # 固定具体 tag，以官方 release 为准
    command: master -ip=master -ip.bind=0.0.0.0 -defaultReplication=001
    ports: ["9333:9333"]
  volume:
    image: chrislusf/seaweedfs:3.xx
    command: volume -mserver=master:9333 -ip.bind=0.0.0.0 -dir=/data -max=0
    volumes: ["./weed-data:/data"]
    ports: ["8080:8080"]
    depends_on: [master]
  filer:
    image: chrislusf/seaweedfs:3.xx
    command: filer -master=master:9333 -ip.bind=0.0.0.0 -s3 -s3.config=/etc/s3.json
    volumes: ["./s3.json:/etc/s3.json:ro"]
    ports: ["8888:8888", "8333:8333"]
    depends_on: [volume]
```

```json
{
  "identities": [{
    "name": "dev",
    "credentials": [{ "accessKey": "key", "secretKey": "secret" }],
    "actions": ["Admin", "List", "Read", "Write"]
  }]
}
```

验证：`curl http://127.0.0.1:9333/cluster/status` 看 master；`aws --endpoint-url http://127.0.0.1:8333 s3 mb s3://photos` 建桶成功即通。注意 SeaweedFS 的 S3 端口是 filer 的 8333，不是 master 的 9333。

### 4.2 Go + aws-sdk-go-v2 统一访问

统一用 `aws-sdk-go-v2` 的好处是**同一份代码访问三家与 AWS S3**，只改 endpoint / region / 凭证。关键三件事：custom endpoint、path-style、静态凭证。

```bash
go get github.com/aws/aws-sdk-go-v2/config \
       github.com/aws/aws-sdk-go-v2/credentials \
       github.com/aws/aws-sdk-go-v2/service/s3
```

```go
package main

import (
	"context"
	"log"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/credentials"
	"github.com/aws/aws-sdk-go-v2/service/s3"
)

// newS3Client 用统一方式对接 Garage / SeaweedFS / Ceph RGW。
func newS3Client(endpoint, region, ak, sk string) (*s3.Client, error) {
	cfg, err := config.LoadDefaultConfig(context.Background(),
		config.WithRegion(region),
		config.WithCredentialsProvider(credentials.NewStaticCredentialsProvider(ak, sk, "")),
	)
	if err != nil {
		return nil, err
	}
	return s3.NewFromConfig(cfg, func(o *s3.Options) {
		o.BaseEndpoint = aws.String(endpoint) // 新版用 BaseEndpoint（旧版用 EndpointResolver）
		o.UsePathStyle = true                 // 自建实现普遍需要：/bucket/key
	}), nil
}

func main() {
	cli, err := newS3Client("http://127.0.0.1:3900", "us-east-1", "key", "secret")
	if err != nil {
		log.Fatal(err)
	}
	if _, err := cli.CreateBucket(context.Background(), &s3.CreateBucketInput{
		Bucket: aws.String("photos"),
	}); err != nil {
		log.Fatal(err)
	}
	log.Println("bucket ready")
}
```

三个坑点：

- `UsePathStyle=true` 必须显式设。自建实现通常不支持 `bucket.endpoint` 的 virtual-host 风格，DNS 也未必有泛解析，否则报 404/NoSuchBucket（坑 1）；
- `BaseEndpoint` 是较新 SDK 的字段，老版本用 `EndpointResolver: s3.EndpointResolverFromURL(endpoint)`，按锁定版本选，**以官方 release 为准**；
- region 要跟服务端一致（Garage/SeaweedFS 默认 `us-east-1`），签名失败先查 region。

### 4.3 分片上传与断点续传

大对象（>100MiB）用分片上传提高吞吐并支持续传。Go 实现要点：**保留 uploadId、校对已传分片、失败不 Abort**。

```go
package main

import (
	"bytes"
	"context"
	"fmt"
	"os"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/service/s3"
	"github.com/aws/aws-sdk-go-v2/service/s3/types"
)

const partSize = 16 << 20 // 16 MiB；大对象可调到 64/128 MiB 提升吞吐

// upload 演示断点续传：复用 uploadID，失败时保留现场供下次续传。
func upload(ctx context.Context, cli *s3.Client, bucket, key, file, uploadID string) error {
	if uploadID == "" {
		out, err := cli.CreateMultipartUpload(ctx, &s3.CreateMultipartUploadInput{
			Bucket: aws.String(bucket),
			Key:    aws.String(key),
		})
		if err != nil {
			return err
		}
		uploadID = *out.UploadId
	}
	f, err := os.Open(file)
	if err != nil {
		return err
	}
	defer f.Close()

	var parts []types.CompletedPart
	buf := make([]byte, partSize)
	for i := int32(1); ; i++ {
		n, _ := f.Read(buf)
		if n == 0 {
			break
		}
		out, err := cli.UploadPart(ctx, &s3.UploadPartInput{
			Bucket:     aws.String(bucket),
			Key:        aws.String(key),
			UploadId:   aws.String(uploadID),
			PartNumber: aws.Int32(i),
			Body:       bytes.NewReader(buf[:n]),
		})
		if err != nil {
			return err // 不 Abort：保留 uploadID 供下次续传
		}
		parts = append(parts, types.CompletedPart{PartNumber: aws.Int32(i), ETag: out.ETag})
	}
	_, err = cli.CompleteMultipartUpload(ctx, &s3.CompleteMultipartUploadInput{
		Bucket:          aws.String(bucket),
		Key:             aws.String(key),
		UploadId:        aws.String(uploadID),
		MultipartUpload: &types.CompletedMultipartUpload{Parts: parts},
	})
	return err
}

func main() { fmt.Println("upload() 见上；生产代码请用 ListParts 校对已传分片") }
```

续传的正确姿势：重启后拿持久化的 `uploadID` 调 `ListParts`，得到已完成分片的编号与 ETag，跳过它们只传剩余分片，齐了再 `CompleteMultipartUpload`。若决定放弃，务必 `AbortMultipartUpload`，否则未完成分片一直占空间（坑 6）。分片并发数与 part size 的调优见 [go-perf 指南](../go-perf/go-perf-guide.md)。

### 4.4 预签名 URL：直传与下载

预签名 URL 让客户端**绕过应用服务器直连对象存储**：服务端用自己持有的密钥对请求签名，生成限时 URL，客户端拿它 GET/PUT，服务端不转发数据流。这是图片/视频/制品库的标配。

```go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/service/s3"
)

// presign 生成限时 URL：method 取 GET（下载）或 PUT（直传）。
func presign(cli *s3.Client, method, bucket, key, contentType string, ttl time.Duration) (string, error) {
	ps := s3.NewPresignClient(cli)
	ctx := context.Background()
	switch method {
	case "GET":
		req, err := ps.PresignGetObject(ctx, &s3.GetObjectInput{
			Bucket: aws.String(bucket),
			Key:    aws.String(key),
		}, s3.WithPresignExpires(ttl))
		if err != nil {
			return "", err
		}
		return req.URL, nil
	case "PUT":
		req, err := ps.PresignPutObject(ctx, &s3.PutObjectInput{
			Bucket:      aws.String(bucket),
			Key:         aws.String(key),
			ContentType: aws.String(contentType),
		}, s3.WithPresignExpires(ttl))
		if err != nil {
			return "", err
		}
		return req.URL, nil
	}
	return "", fmt.Errorf("unsupported method: %s", method)
}

func main() {
	fmt.Println("presign(cli, \"PUT\", \"photos\", \"a.png\", \"image/png\", 15*time.Minute)")
}
```

权限边界与过期时间：

- **最小权限**：签名只对单个 key + 单个方法有效，上传方拿 PUT 不能 GET、不能动别的 key；
- **短 TTL**：直传 5～15 分钟，下载按需给几小时，过期即失效，泄漏窗口可控；
- **签名参数固定**：若签名时绑定了 `Content-Type` / `x-amz-meta-*`，客户端必须原样带上，否则校验失败；
- **绝不把预签名 URL 写进日志、前端源码或公开 issue**——拿到 URL 的人在其有效期内就是合法用户（坑 3）。

### 4.5 生命周期与版本控制

两类能力常被混淆：**版本控制**保留历史以便回滚，**生命周期（ILM）**按规则自动清理或转储以控成本。

版本控制：bucket 开启后，覆盖写产生新版本、删除产生 delete marker，旧版本仍占空间但可按 `version-id` 读回。回滚方式：

```bash
aws --endpoint-url http://127.0.0.1:3900 s3api list-object-versions --bucket photos --prefix report.xlsx
aws --endpoint-url http://127.0.0.1:3900 s3api copy-object --bucket photos \
  --copy-source 'photos/report.xlsx?versionId=OLD_VER' --key report.xlsx
```

生命周期规则（各家对 `Transition`/`StorageClass` 支持不一，以官方 release 为准）：

```json
{
  "Rules": [{
    "ID": "logs-policy",
    "Status": "Enabled",
    "Filter": { "Prefix": "logs/" },
    "Expiration": { "Days": 90 },
    "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 },
    "NoncurrentVersionExpiration": { "NoncurrentDays": 30 }
  }]
}
```

```bash
aws --endpoint-url http://127.0.0.1:3900 s3api put-bucket-lifecycle-configuration \
  --bucket photos --lifecycle-configuration file://lifecycle.json
```

三条规则解决大部分成本问题：

- `Expiration`：过期删除，日志/临时文件设 30～90 天；
- `AbortIncompleteMultipartUpload`：**必配**，清理失败残留分片（坑 6）；
- `NoncurrentVersionExpiration`：非当前版本保留 N 天后清理——**开了版本控制一定要配**，否则删除只是加 marker、空间不释放（坑 7）。

冷层迁移（`Transition` 到 IA/GLACIER）在 Ceph RGW 较完整，Garage/SeaweedFS 支持有限；要转储先确认服务端是否实现对应 StorageClass，别把规则写上去却没生效。结构化数据转冷前的分析场景可结合 [ClickHouse 指南](../clickhouse/clickhouse-guide.md) 的冷热分层思路。

### 4.6 监控与容量规划

监控围绕三件事：**可用性、容量水位、数据一致性**。三家都可接入 Prometheus 生态（Ceph 用 mgr prometheus module，SeaweedFS 暴露 metrics，Garage 也有指标），接入见 [Prometheus 指南](../prometheus/prometheus-guide.md)。

| 指标类别 | 关注项 | 告警阈值建议 |
|---|---|---|
| 服务可用性 | S3 endpoint 探活、5xx 错误率 | 连续 3 次失败即告警 |
| 容量水位 | 已用/总容量、磁盘 nearfull | 80% 预警、90% 紧急 |
| 数据健康 | Ceph PG/scrub、SeaweedFS volume 离线、Garage 节点掉线 | 非健康即告警 |
| 请求延迟 | GET/PUT P99 | 突增 2 倍即排查 |
| 复制状态 | 跨站点 lag / 同步队列堆积 | 持续增长即告警 |

容量规划的经验值：

```text
可用容量 ≈ Σ(磁盘容量) × (1 - 副本开销) × (1 - 预留水位)
副本开销：3 副本 ≈ 1/3 可用；EC 4+2 ≈ 1.5x；Garage replication_factor=2 ≈ 2x
预留水位：至少留 15~20% 给重建/再平衡，写满会导致无法自修复
```

扩容方式：Garage 加节点后按 replication factor 自动重平衡；SeaweedFS 加 volume server、master 自动分配新 volume（小文件关注 volume 数与内存索引规模）；Ceph 加 OSD、CRUSH 自动再平衡后确认 PG 数合理。容量要结合增长曲线——若数据来自 Kafka 管道，把 ingress 速率乘保留周期估增量（见 [Kafka 指南](../kafka/kafka-guide.md)）。

---

## 5. 版本与生态

三家的版本线与兼容性注意（整理于 2026-11，**具体版本号与特性支持以官方 release 为准**）：

| 项目 | 版本线 | 许可证 | 兼容性注意 |
|---|---|---|---|
| Garage | 1.x → 2.x | AGPL-3.0 | 2.x 元数据/配置格式有变化，升级前读 release notes |
| SeaweedFS | 3.x | Apache-2.0 | filer/S3 网关行为随版本调整，版本语义弱于 Ceph |
| Ceph | Reef (18.x) → Squid (19.x) | LGPL-2.1（主体） | Squid 为 LTS 主线，跨大版本须按官方路径升级 |

要点：**Garage** 1.x→2.x 元数据布局与配置不兼容，跨大版本先备份 `metadata_dir` 再逐版本验证、别跳版（地理分布是 2.x 重点）；**SeaweedFS** 3.x 迭代快，S3 网关/filer 行为（版本控制、事件通知）可能随小版本变，生产锁固定 tag；**Ceph** Reef 与 Squid 都受支持、Squid 更新，升级须「一次一个版本」，multisite 跨版本有行为差异要验证；**客户端** `aws-sdk-go-v2` 的 `BaseEndpoint` 等字段较新才有，锁版本并升级时跑一遍 3.1 清单。

S3 API 本身也在演进：2006 年上线奠定 bucket/object/PUT/GET 语义；2020-12 全 API 升级为强一致（3.2）；此后陆续加入对象锁、Select、Table 等特性。自建实现通常覆盖「2006～2020 核心语义」，越新的 AWS 专属特性越可能缺席——**用核心子集建应用，兼容性问题最少**。

生态集成速查：应用 SDK（aws-sdk-go-v2 / boto3 / aws-cli）统一走 S3；数据湖用 [ClickHouse](../clickhouse/clickhouse-guide.md) S3 表引擎、Trino、Spark；消息与事件用 [Kafka](../kafka/kafka-guide.md) 接收上传事件；部署用 [Docker/K8s](../docker-k8s/docker-k8s-guide.md) 的 Rook 部署 Ceph；监控用 [Prometheus](../prometheus/prometheus-guide.md)。

---

## 6. 常见坑与最佳实践

1. **path-style vs virtual-host style**：自建实现大多只支持 `http://host/bucket/key`（path-style），不支持 `bucket.host`。Go 里显式设 `UsePathStyle=true`（4.2），否则报 404/NoSuchBucket；上 TLS 还要确认证书覆盖域名。

2. **ETag 不等于 MD5（分片上传）**：单 PUT 的 ETag 通常是内容 MD5，分片上传的 ETag 是「各 part MD5 拼接后再 MD5 + -N」，**不能当整个对象的内容指纹**。完整性用 `Content-MD5`/`ChecksumSHA256`，别拿 ETag 做去重键。

3. **预签名 URL 泄露**：URL 自带签名、有效期内任何人可用，写进日志/前端代码/聊天记录等于交出权限。用短 TTL、绑定单 key 与方法、走 HTTPS；怀疑泄露就轮换 AK/SK 使旧签名失效（4.4）。

4. **小文件把元数据打爆**：海量小文件在「一对象一元数据」实现上会耗尽内存/inode。这是 SeaweedFS 用 needle 合并的动因（3.4）；其他实现要控制对象数、合并小文件（按天打包成 tar/Parquet）再上传。

5. **不一致读导致刚传完读不到**：核心路径都强一致，但**跨站点复制是异步的**——写完立刻从异地读可能读到旧值。要强一致就读写同站点，或显式等复制 lag 归零（3.2）。

6. **分片未清理占用空间**：失败的 multipart 留下未完成分片，持续吃磁盘且不计入对象数。必配 `AbortIncompleteMultipartUpload` 规则（4.5），失败时要么 Abort 要么持久化 uploadId 续传（4.3）。

7. **版本控制开启后删除仍占空间**：删除只加 delete marker，旧版本仍在。必须配 `NoncurrentVersionExpiration` 清理非当前版本，否则账单只增不减（4.5）。

8. **跨区复制时钟/带宽**：复制依赖节点时间一致与足够带宽——时钟漂移导致签名/证书校验失败，带宽不足让 lag 无限增长。配 NTP，为复制链路预留带宽并监控 lag（4.6）。

9. **list 分页漏数据**：`ListObjectsV2` 必须沿 `continuation-token` 翻到 `IsTruncated=false`。只取第一页、或分页中途换前缀/并发写致 token 失效，都会静默漏数据——迁移校验时尤其致命（3.1、3.6）。

10. **把对象存储当文件系统用**：对象不可变、无随机改写、无文件锁，高频小文件随机写是反模式。要 POSIX 就用 SeaweedFS filer 挂载或文件存储，数据库数据文件更不能放对象存储。

11. **region/签名不匹配**：自建实现 region 常默认 `us-east-1`，客户端 region 不一致会报 `SignatureDoesNotMatch`。先核对 region 再查密钥，别盲目换 SDK。

12. **大对象直接 CopyObject**：>5GB 对象不能普通 `CopyObject`，必须走分片复制。迁移或回滚时（4.5）思路同 4.3，工具默认行为要确认，否则报 `EntityTooLarge`。

---

## 7. 选型对比

把第 2 章维度收敛成选型表（方向性判断，**具体支持以官方 release 为准**）：

| 场景 | 首选 | 理由 | 主要代价 |
|---|---|---|---|
| 小团队/单机/边缘/地理分布 | Garage | 单二进制、低运维、原生多站点 | 企业特性少（无冷热分层、对象锁弱） |
| 海量小文件/要 POSIX 挂载 | SeaweedFS | needle 合并 + FUSE，元数据高效 | 三组件运维、版本语义较弱 |
| 已有 Ceph/PB 级/多站点强需求 | Ceph RGW | multisite、配额、生命周期、WORM 齐全 | 重，需专职存储运维 |
| 纯云上/弹性爆发 | 直接用云厂商 S3 | 零运维、弹性、功能最全 | 单价与出口流量费、厂商锁定 |
| 存量 MinIO 集群 | 暂不动 + 备退路 | 归档版仍能跑，`mc mirror` 维持冷备 | 无安全补丁，常备迁移方案 |

决策树（从上到下问，命中即停）：

```text
你的数据主要在哪？
├─ 纯云上、按量付费、不想管运维 ──────────────► 直接用云厂商 S3
├─ 自建 / 混合云 ─► 当前是否已有 Ceph 集群？
│                   ├─ 是 ───────────────────► Ceph RGW
│                   └─ 否 ─► 需要多站点强复制 + 合规(WORM)？
│                             ├─ 是 ──────────► Ceph RGW（或 Garage 轻量替代）
│                             └─ 否 ─► 对象特征？
│                                       ├─ 海量小文件 / 要 POSIX ─► SeaweedFS
│                                       ├─ 中小规模 / 边缘 / 多机房 ─► Garage
│                                       └─ 大文件为主 / 通用 S3 ─► Garage（默认最省心）
└─ 存量 MinIO ─► 新量不添，按 3.6 规划迁出，双写过渡
```

最后一句取舍：**没有「最好的」对象存储，只有「匹配你运维能力与对象特征」的那个**。默认从 Garage 起步（最省心、迁移成本最低），撞到「海量小文件」上 SeaweedFS，撞到「多站点 + 合规 + 已有 Ceph」上 Ceph RGW，云上直接买托管。按 3.1 清单做一次真实 SDK 验证再决定——比任何跑分都靠谱。
