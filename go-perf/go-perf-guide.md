# Go 性能剖析技术指南

> 性能问题不能靠猜：pprof 告诉你时间花在哪，trace 告诉你 goroutine 在等什么，benchmark 告诉你改动是否真的更快。
> 工具链：`runtime/pprof` / `net/http/pprof` / `runtime/trace`，适用 **Go 1.27.4**（2026-11-10）　|　文档：<https://pkg.go.dev/runtime/pprof>　|　协议：BSD-3-Clause

---

## 1. 项目简介

[Prometheus 篇](../prometheus/prometheus-guide.md)解决「系统整体趋势是否异常」，本篇解决更下一层的问题：**这 200ms 花在哪一行代码、这次分配为什么上了堆、这个 goroutine 为什么三个月没被调度**。指标告诉你「病了」，剖析告诉你「病灶在哪」。

性能剖析不是调参玄学，而是**有采样误差、有观测开销、需要对照实验**的测量方法：输出是概率分布而不是精确计时，所以必须配合统计工具才能下结论。该做剖析的信号是——要优化但只有猜测（「大概是 JSON 慢」，采 30 秒往往结论相反）、P99 抖动而均值正常（排队或 GC）、RSS 单调上升或 GC 占比超 5%、改完要证明有效、容量规划前找饱和点。反过来，没有 baseline 就改代码、线上不隔离不鉴权就开 profile、只采 5 秒就下结论，都是浪费时间的做法。

| 症状 | 第一手段 | 说明 |
|---|---|---|
| CPU 高、吞吐上不去 | CPU profile | 找热点函数与调用链，区分 flat / cum |
| 延迟高但 CPU 不高 | `go tool trace` / block profile | 在等锁、等网络、等调度，不是在算 |
| 内存涨、GC 频繁 | heap profile + `GODEBUG=gctrace=1` | 先分清「泄漏」还是「分配太快」 |
| goroutine 数持续上涨 | goroutine profile | 直接看几万个 goroutine 卡在哪一行 |

### 工具链与最小示例

`pprof` / `trace` / `bench` 都随工具链分发，唯一要装的是 benchstat：`go install golang.org/x/perf/cmd/benchstat@latest`。

```go
package main

import (
	"os"
	"runtime/pprof"
)

func work() { // 假装是被测逻辑
	var s float64
	for i := 0; i < 5e7; i++ {
		s += float64(i % 7)
	}
	_ = s
}

func main() {
	f, _ := os.Create("cpu.pprof")
	defer f.Close()
	if err := pprof.StartCPUProfile(f); err != nil {
		panic(err) // 同一时刻只能有一个 CPU profile
	}
	defer pprof.StopCPUProfile() // 必须调用，否则文件不完整
	work()
}
```

```bash
go run main.go && go tool pprof -top cpu.pprof
```

---

## 2. 能力总览

| 能力 | 观测对象 | 采样方式与开销 | 默认状态 | 典型入口 |
|---|---|---|---|---|
| **CPU profile** | on-CPU 时间分布（调用栈） | 100Hz 信号采样，约 5% 开销 | 按需开启 | `/debug/pprof/profile?seconds=30` |
| **heap profile** | 堆上存活 / 累计分配 | 平均每 512KB 分配采一次，开销低 | 常开（低频） | `/debug/pprof/heap?gc=1` |
| **block profile** | 阻塞在同步原语上的时长 | 按时间间隔采样，开销随采样率上升 | **关闭** | `runtime.SetBlockProfileRate` |
| **mutex profile** | 锁竞争等待时长 | 按事件 1/n 采样 | **关闭** | `runtime.SetMutexProfileFraction` |
| **goroutine profile** | 全量 goroutine 栈快照 | 无采样，快照时短暂 STW | 常开 | `/debug/pprof/goroutine?debug=2` |
| **trace** | 调度、GC、syscall、阻塞事件 | 事件流，文件大、开销高 | 按需开启 | `/debug/pprof/trace?seconds=5` |
| **benchmark** | 单测级别的耗时 / 分配 / 吞吐 | 无额外开销（独立进程） | 测试时 | `go test -bench=. -benchmem` |
| **benchstat** | 两组 benchmark 的显著性差异 | 纯离线统计（Mann-Whitney U） | — | `benchstat old.txt new.txt` |
| **PGO** | 用真实 profile 指导编译优化 | 构建变慢，运行时零额外开销 | 放 `default.pgo` 即自动生效 | `go build -pgo=auto` |

两点补充：`allocs` profile 是 heap 的 `alloc_*` 视图（同一份数据换 `sample_index`）；`threadcreate` 只在怀疑系统线程泄漏时用。**pprof 只统计 Go 代码的时间**，cgo 里的耗时会算到调用点但看不到内部，纯 C 热点要靠 `perf` 转 pprof。

---

## 3. 核心概念与原理

### 3.1 CPU profile：100Hz 采样与采样偏差

runtime 用 `setitimer(ITIMER_PROF)` 每 **10ms** 发一次 `SIGPROF`，信号处理器抓取**当前正在运行的 goroutine** 的调用栈并累加。跑 1 秒 ≈ 100 个样本，由此带来三个后果：

**它是统计，不是计时**：只跑 3ms 的函数单次命中概率约 30%，连续错过几十次完全可能——短函数天然被低估，甚至从火焰图上消失。**内联会改写归属**（被内联的函数记在调用者名下），**且只看得到 on-CPU 时间**（阻塞、等锁、syscall 不在里面，别拿它解释「CPU 不高但慢」）。

```text
flat  flat%   sum%        cum   cum%
0.42s 42.00% 42.00%      0.42s 42.00%  runtime.memmove          ← flat：自身耗时
0.11s 11.00% 53.00%      0.63s 63.00%  codec.(*Encoder).Write   ← cum：含被调函数
```

纪律：**至少采 30 秒**；两版本之间 5% 的差异别用 profile 判断（置信区间比差异大），交给 benchmark + benchstat；排查先 `-cum` 找链路，再 `-flat` 找自身热点。`SetCPUProfileRate` 理论上能改采样率，但受内核定时器精度限制，**保持 100Hz**。

### 3.2 heap profile：MemProfileRate 与两个 space

heap profile 也是采样：`runtime.MemProfileRate` 默认 **512 × 1024 字节**，含义是「平均每分配 512KB 采一个样本」。采样点按指数分布随机选取，不是每 512KB 一刀切，所以小对象要靠**加权估算**（样本自带权重）。

```text
alloc_space ──────────────────────────────► 进程启动至今累计分配（只增不减）
inuse_space      ┌────┐          ┌───────► 最近一次 GC 时仍存活（随 GC 回落）
```

`inuse_space` 高 → 对象**长期活着**：全局 map 只增不删、缓存无上限、切片持有大底层数组、goroutine 泄漏带住栈上变量；`alloc_space` 高但 `inuse_space` 平稳 → **分配风暴**，不是泄漏：优化方向是 `sync.Pool`、预分配、减少拷贝、避免 `fmt.Sprintf`。

两个必踩细节：heap profile 是**上一次 GC 的快照**，抓之前先 `runtime.GC()` 或加 `?gc=1`；`MemProfileRate = 1` 能精确到每次分配，但开销大到只能本地短跑。

### 3.3 block / mutex / goroutine：三个默认关掉的视角

| profile | 记录什么 | 开启方式 | 什么时候看 | 陷阱 |
|---|---|---|---|---|
| block | 阻塞在 channel / select / Mutex / Cond / WaitGroup 上的**时长** | `SetBlockProfileRate(ns)`，`1` = 全记 | CPU 不高但延迟高 | 全量记录会明显拉低吞吐 |
| mutex | 锁**竞争**导致的等待时长 | `SetMutexProfileFraction(n)`，1/n 采样 | 怀疑锁粒度太粗 | 只记竞争，不记临界区执行时长 |
| goroutine | 所有 goroutine 的栈快照 | 默认开启 | goroutine 数单调上升 | 快照需要短暂 STW |

**mutex 只覆盖锁，block 覆盖所有同步原语**：「写无缓冲 channel 卡住」在 mutex profile 里完全看不见。生产建议 `SetBlockProfileRate(1e6)`（平均每 1ms 阻塞时间采一个样本，更短的事件按比例抽样），排障窗口开、结束归零。goroutine profile 是查泄漏最直接的工具：`?debug=1` 按栈聚合出「同一种栈有 8000 个」，`?debug=2` 打出完整栈；**压测后 goroutine 数回不到基线就是泄漏**，不用等内存涨。

### 3.4 逃逸分析：栈还是堆，是编译器决定的

Go 没有「堆对象」语法，变量放哪由编译器决定。栈分配代价接近于零（函数返回整块回收），堆分配要付出分配 + GC 扫描 + 可能的 assist。

```bash
go build -gcflags='-m' ./...        # 结论：escapes to heap / moved to heap
go build -gcflags='-m -m' ./...     # 原因：为什么逃逸
go build -gcflags='-m -l' ./...     # 关内联，避免「被内联后看不见」
```

常见原因：**返回局部变量指针**（语言要求，无法避免）、**赋给 `interface{}` 装箱**、**被逃逸的闭包捕获**、**放进 channel / 全局 map / 逃出函数的 slice**、**对象过大超过栈上限**。反直觉的是 `defer` 在开放编码后基本不产生额外逃逸，而 `fmt.Println(x)` 里的 `x` 几乎一定逃逸——参数是 `...any`。

```go
package main

import "fmt"

type Point struct{ X, Y int }

func onStack() Point { return Point{1, 2} }  // 值返回，通常留在栈上
func onHeap() *Point { return &Point{1, 2} } // 逃逸：指针被返回给调用者
func boxed() any     { return Point{1, 2} }  // 逃逸：装箱进 interface

func noEscape() int {
	p := &Point{3, 4}
	return p.X + p.Y // 没传出函数，编译器可把它放栈上
}

func main() { fmt.Println(onStack(), *onHeap(), boxed(), noEscape()) }
```

隐性成本是**栈扩容**：goroutine 栈从 2KB 起，不够就翻倍并整体拷贝（上限 1GB）。深递归、大栈帧会反复触发拷贝，这也是「把大函数拆小反而更快」的原因之一。

### 3.5 GC 模型：三色标记、写屏障、GOGC 与 GOMEMLIMIT

```text
标记准备(STW, 几十µs) → 并发标记(占 25% CPU，写屏障记录新指针) → 标记终止(STW, 几十µs) → 并发清扫
```

三色抽象：**白**（未访问，回收候选）、**灰**（已发现，子对象未扫完）、**黑**（自身扫完）。不变式是「黑对象不能指向白对象」，破坏它就丢对象，所以并发标记期间靠**混合写屏障**（Dijkstra 插入 + Yuasa 删除）在指针写入时把新对象染灰、把旧对象保活。

**STW 不是长尾主因**：只在标记开始/终止，通常几十微秒；百毫秒尖刺多半来自 **assist**（分配太快的 goroutine 被抓去帮忙扫描）或内存归还 OS。**`GOGC=100`** 表示下次 GC 目标堆为存活堆的 2 倍，调大省 CPU 费内存，`GOGC=off` 只在配了 `GOMEMLIMIT` 时才敢用。**`GOMEMLIMIT`（1.19+）是软上限**：接近时 GC 更激进甚至突破 GOGC 目标，但栈、runtime 元数据、cgo 内存不受控，仍可能 OOM。

```bash
GODEBUG=gctrace=1 ./app
# gc 12 @3.421s 2%: 0.021+1.8+0.003 ms clock, 0.17+0.4/1.2/0.1+0.02 ms cpu, 42->44->21 MB, 48 MB goal, 8 P
#        ↑第12轮 ↑启动秒 ↑GC占总CPU ↑STW ↑并发标记 ↑STW              ↑标记前→标记后→存活  ↑下次目标
```

`2%` 是 GC 占总 CPU 比例，超过 5% 就值得优化；`21` 一直涨说明存活对象在累积（回到 3.2）。

```go
package main

import "runtime/debug"

func main() {
	debug.SetMemoryLimit(900 << 20) // 容器 limit 1GiB，留 10% 给栈与元数据
	debug.SetGCPercent(200)         // 用内存换 CPU，让 GOMEMLIMIT 兜底
}
```

### 3.6 trace：看 goroutine 在等什么

CPU profile 回答「算了什么」，trace 回答「**没在算的时候在等什么**」。它记录每个 goroutine 的状态迁移（running / runnable / blocked）、每个 P 的调度、GC 周期、syscall 与网络阻塞，精度到微秒。

- **Goroutine analysis**：按栈聚合，直接给出「这种 goroutine 平均阻塞 800ms」，泄漏与慢调用一眼可见；
- **Scheduler latency**：runnable → running 的间隔。持续 >1ms 说明 P 不够，或有长耗时 goroutine 长期不让出（1.14 后有异步抢占，但 syscall 与 cgo 仍可能拖住）；
- **时间线**：每个 G 一条轨道，能看出「醒了却排不上队」和「有 8 个 P 却只有一个在跑」。

开销比 CPU profile 大一个量级（几十 MB/秒），**生产只开 1–5 秒**，或用 `trace.NewFlightRecorder` 的环形缓冲保留最近 N 秒、出事再落盘。进程内采集只需 `trace.Start(f)` 与 `defer trace.Stop()`，注意同一时刻只能有一个 trace；HTTP 服务直接打 `/debug/pprof/trace?seconds=5` 即可。

```bash
go tool trace -http=:8080 trace.out   # 优先看 Goroutine analysis 与 Scheduler latency
```

---

## 4. 使用实战

### 4.1 `net/http/pprof` 接入与鉴权

标准做法是**独立端口 + 独立 mux + 鉴权 + 只监听回环**。直接 `import _ "net/http/pprof"` 会注册到 `DefaultServeMux`，业务一旦也用默认 mux，pprof 就跟着业务端口裸奔。

```go
package main

import (
	"crypto/subtle"
	"log"
	"net/http"
	"net/http/pprof"
)

func requireToken(token string, next http.Handler) http.Handler {
	want := []byte("Bearer " + token)
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if subtle.ConstantTimeCompare([]byte(r.Header.Get("Authorization")), want) != 1 {
			http.Error(w, "unauthorized", http.StatusUnauthorized)
			return
		}
		next.ServeHTTP(w, r)
	})
}

func main() {
	mux := http.NewServeMux() // 独立 mux，不污染业务路由
	mux.HandleFunc("/debug/pprof/", pprof.Index)
	mux.HandleFunc("/debug/pprof/profile", pprof.Profile) // CPU，默认 30s
	mux.HandleFunc("/debug/pprof/trace", pprof.Trace)     // 轨迹，默认 1s

	srv := &http.Server{
		Addr:    "127.0.0.1:6060", // 只监听回环，外部走跳板机 / kubectl port-forward
		Handler: requireToken("change-me", mux),
	}
	log.Fatal(srv.ListenAndServe()) // 业务服务在另一端口，互不影响
}
```

> 更稳：pprof 端口不要出现在 Service 上，只走 `port-forward`；或用 sidecar 反代做 IP allowlist + mTLS。token 放 Header 而非 URL query，避免被 access log 与浏览器历史留存。

### 4.2 采 CPU 与生成火焰图

```bash
# 直接起 Web UI（内置火焰图、调用图、源码视图）
go tool pprof -http=:8081 'http://127.0.0.1:6060/debug/pprof/profile?seconds=30'
curl -s -o cpu.pprof 'http://127.0.0.1:6060/debug/pprof/profile?seconds=30'
go tool pprof -top -nodecount=25 cpu.pprof && go tool pprof -list='codec.*Write' cpu.pprof
```

火焰图读法：**横轴是样本占比，不是时间顺序**；自下而上是调用链，每层宽度是该函数（含子调用）的占比。找「宽而平顶」的帧——宽说明耗时长，平顶说明耗时在自身。若顶层出现 `runtime.memmove`、`runtime.mallocgc`、`runtime.gcAssistAlloc`，根因在**分配**而不是算法，往下找谁在分配。

### 4.3 benchmark 前后对比与 benchstat

```go
package codec

import (
	"bytes"
	"testing"
)

var sink []byte // 包级变量接收结果，防止编译器把循环整个优化掉

func BenchmarkEncode(b *testing.B) {
	payload := bytes.Repeat([]byte("go"), 4096)
	var buf bytes.Buffer

	b.ReportAllocs()
	b.SetBytes(int64(len(payload))) // 让输出带 MB/s
	b.ResetTimer()                  // 丢掉 setup 的时间

	for i := 0; i < b.N; i++ {
		buf.Reset()
		if err := Encode(&buf, payload); err != nil {
			b.Fatal(err)
		}
	}
	sink = buf.Bytes()
}
```

```bash
go test -run='^$' -bench='BenchmarkEncode$' -benchmem -count=6 ./codec > old.txt
# 改完代码后
go test -run='^$' -bench='BenchmarkEncode$' -benchmem -count=6 ./codec > new.txt
benchstat old.txt new.txt
```

```text
                 │   old.txt    │               new.txt                │
                 │    sec/op    │    sec/op     vs base                │
Encode-8            412.5µs ± 2%   288.1µs ± 1%  -30.16% (p=0.002 n=6)
                 │   allocs/op  │   allocs/op    vs base                │
Encode-8             128 ± 0%        12 ± 0%    -90.62% (p=0.002 n=6)
```

`-count=6` 是底线（benchstat 需要多样本算分布）；`p<0.05` 才算显著，`~` 表示差异在噪声内；`±2%` 是本机抖动，**跨机器比较毫无意义**。分配从 128 降到 12 通常收益最大——它同时降 CPU 与 GC 压力，而 `sec/op` 只反映前者。

### 4.4 内存泄漏定位流程

第一步永远是**区分泄漏与高分配**：`inuse_space` 单调涨是泄漏，`alloc_space` 涨而 `inuse` 平稳是分配风暴。

```bash
# 1) 抓基线（?gc=1 先强制 GC，避免陈旧快照）；业务量稳定时等 15~30 分钟再抓第二份
curl -s 'http://127.0.0.1:6060/debug/pprof/heap?gc=1' -o heap-1.pprof
curl -s 'http://127.0.0.1:6060/debug/pprof/heap?gc=1' -o heap-2.pprof

# 2) 相减：只看两份之间「新增且未释放」的对象，再定位到行
go tool pprof -sample_index=inuse_space -base heap-1.pprof -top heap-2.pprof
go tool pprof -sample_index=inuse_space -base heap-1.pprof -list='.*' heap-2.pprof

# 3) 对照 alloc_space，区分泄漏与分配太快
go tool pprof -sample_index=alloc_space -top heap-2.pprof
```

在 `-top` 里对照下面的签名，通常一眼就能定位：

```text
inuse_space 涨 + 栈顶 net/http.(*persistConn)   → resp.Body 没 Close，连接与 buffer 一起被带住
inuse_space 涨 + 栈顶 time.NewTicker/time.After → 循环里起了永不停止的定时器
inuse 平 + inuse_objects 暴涨                   → 每请求新建 buffer / logger / regexp
goroutine 数单调涨 + 栈停在 chan receive        → 消费者已退出，生产者永久阻塞
```

最后是**验证**：修复后同样跑 30 分钟，`heap_objects` 与 RSS 应回到平台期。heap profile 不含 goroutine 栈（每个至少 2KB）、cgo 分配与 mmap，RSS 涨而 heap 平的时候去查 goroutine 数与外部组件。

### 4.5 CPU 突增定位

CPU 突增先分三步：**确认是不是本进程**（`top -H` 看线程，Go 的线程名带 `go`）、**确认哪段代码变了**（两个 profile 差分）、**确认是哪次提交**（压测 + bisect）。跳过第一步，很容易在业务代码里找一个其实是邻居容器造成的尖峰。

```go
package main

import (
	"context"
	"flag"
	"fmt"
	"io"
	"net/http"
	"os"
	"sort"
	"sync"
	"time"
)

func main() {
	url := flag.String("url", "http://127.0.0.1:8080/api", "target URL")
	conc := flag.Int("c", 16, "concurrency")
	total := flag.Int("n", 2000, "total requests")
	timeout := flag.Duration("timeout", 2*time.Second, "per request timeout")
	flag.Parse()

	client := &http.Client{Timeout: *timeout}
	jobs := make(chan struct{}, *total)
	for i := 0; i < *total; i++ {
		jobs <- struct{}{}
	}
	close(jobs)

	var (
		mu   sync.Mutex
		lats = make([]time.Duration, 0, *total)
		errs int
		wg   sync.WaitGroup
	)
	start := time.Now()
	for i := 0; i < *conc; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for range jobs {
				t0 := time.Now()
				req, err := http.NewRequestWithContext(context.Background(), http.MethodGet, *url, nil)
				if err == nil {
					resp, derr := client.Do(req)
					if err = derr; err == nil {
						_, _ = io.Copy(io.Discard, resp.Body)
						_ = resp.Body.Close()
					}
				}
				mu.Lock()
				if err != nil {
					errs++
				} else {
					lats = append(lats, time.Since(t0))
				}
				mu.Unlock()
			}
		}()
	}
	wg.Wait()

	sort.Slice(lats, func(i, j int) bool { return lats[i] < lats[j] })
	pct := func(q float64) time.Duration {
		if len(lats) == 0 {
			return 0
		}
		return lats[int(float64(len(lats)-1)*q)]
	}
	fmt.Fprintf(os.Stdout, "ok=%d err=%d wall=%s p50=%s p95=%s p99=%s\n",
		len(lats), errs, time.Since(start).Round(time.Millisecond), pct(0.5), pct(0.95), pct(0.99))
}
```

固定并发 `-c`、固定总量 `-n`，输出带分位数，才能和 profile 对齐：**压测的同时抓 profile**，否则采到的是空闲态。

```bash
curl -s -o before.pprof 'http://127.0.0.1:6060/debug/pprof/profile?seconds=30'
# 部署可疑版本，按同样参数重压
curl -s -o after.pprof 'http://127.0.0.1:6060/debug/pprof/profile?seconds=30'
go tool pprof -top -base before.pprof after.pprof          # 正数=新增开销
go tool pprof -http=:8081 -diff_base before.pprof after.pprof
```

`-base` 做差后，`flat` 为正的函数就是新增的 CPU 来源；如果 top 里冒出 `encoding/json`、`regexp`、`runtime.mallocgc`，说明不是算法变慢而是**新增了一条编解码或分配路径**。定位到提交用二分，把压测压成可判定的脚本：

```bash
git bisect start v1.9.0 v1.8.0
git bisect run ./scripts/bench-gate.sh   # 脚本内跑压测，超阈值 exit 1
```

`-benchtime=2s` 的 benchmark 比 HTTP 压测更稳定，适合进 bisect；HTTP 压测用来确认「用户能感知到」。

### 4.6 P99 抖动

均值正常、P99 抖，四类原因按出现频率排序：

| 原因 | 典型证据 | 采集方式 |
|---|---|---|
| GC（assist 或标记） | `gctrace` 的 `2%` 突增、P99 与 GC 周期对齐 | `GODEBUG=gctrace=1` |
| 调度延迟 | runnable → running > 1ms，P 数不足 | `go tool trace` 的 Scheduler latency |
| 锁竞争 | mutex profile 中某把锁等待占比高 | `mutex?seconds=10` |
| 下游超时/重试 | 自己 CPU 不高，客户端超时集中在下游调用 | 依赖的 P99 指标 + trace |

trace 里看 **Goroutine analysis**：同一种栈的 goroutine 平均阻塞时间、最大阻塞时间一目了然。若「平均 2ms、最大 2s」，说明长尾来自个别请求占住了资源，而不是整体变慢。

```bash
go tool trace -http=:8082 trace.out
# 面板顺序：Goroutine analysis（谁在等）→ Scheduler latency（等多久）→ 时间线（何时发生）
```

判据要写死，避免每次凭感觉：GC 占 CPU > 5%、Scheduler latency P99 > 1ms、单次 GC 的 assist 占比 > 20%，三条命中任一条才继续往下查。

### 4.7 内存上涨与 GC 尖刺

先分清三件事：`inuse_space` 涨（泄漏）、`alloc_space` 涨而 `inuse` 平（分配风暴）、两者都平但 RSS 涨（栈、cgo、mmap）。前两者看 heap profile，第三者看 `threadcreate` 与进程 RSS 明细。

```go
var cache = make(map[string][]byte) // 1) 全局 map 只增不删

func Put(k string, v []byte) {
	cache[k] = v // 无 TTL、无淘汰，key 越多越接近 OOM
}

// 2) goroutine 捕获大对象后长期休眠：big 随闭包留在堆上
func spawn(big []byte) {
	go func() {
		time.Sleep(time.Hour)
		_ = big
	}()
}

// 3) 循环里 time.After：每轮新建定时器（Go 1.23 前未引用的 timer 也不回收）
func first(chs []<-chan int, d time.Duration) int {
	for _, ch := range chs {
		select {
		case v := <-ch:
			return v
		case <-time.After(d):
			return 0
		}
	}
	return 0
}
```

对应修法：**有界 + TTL** 的缓存（`xsync` 的 map 或 `lru`），或至少加长度上限；goroutine 里只捕获必要的小对象，大 buffer 在启动前拷贝或改用 `sync.Pool`；循环里复用 `time.NewTimer` 并 `Reset`（Go 1.23+ 也可以让未引用的 timer 被回收，但复用仍然是零分配写法）。

```bash
GOGC=200 GOMEMLIMIT=900MiB ./app        # 换 CPU 省内存；limit 要低于容器上限
go tool pprof -sample_index=inuse_space -base heap-1.pprof -top heap-2.pprof
go tool pprof -sample_index=alloc_space -base heap-1.pprof -top heap-2.pprof
```

GC 尖刺的常见误判：看到 `STW` 就以为停顿来自标记终止，实际上百毫秒级尖刺多来自 **assist**（分配太快，goroutine 被拉去帮忙扫描）或内存归还 OS。`gctrace` 里 `1.8+0.003 ms clock` 的第二段才是并发标记，`0.17+0.4/1.2/0.1` 里的 assist 比例更能解释长尾。

### 4.8 benchstat 与 CI 性能门禁

门禁要解决三个问题：样本够不够（`-count=10`）、差异是否显著（benchstat 的 `p` 值）、基线存在哪（主分支构建产物，不要每次现跑）。每次现跑两份基线，等于把两次噪声当差异。

```yaml
name: bench
on:
  pull_request:
    paths: ["**/*.go", "go.mod", "go.sum"]
jobs:
  bench:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/setup-go@v5
        with: { go-version: "1.27.4", cache: true }
      - name: baseline (merge-base)
        run: |
          git worktree add /tmp/base origin/main
          cd /tmp/base
          go test -run='^$' -bench=. -benchmem -count=10 ./... > /tmp/old.txt
      - name: candidate
        run: go test -run='^$' -bench=. -benchmem -count=10 ./... > /tmp/new.txt
      - name: benchstat
        run: |
          go install golang.org/x/perf/cmd/benchstat@latest
          benchstat -format=csv /tmp/old.txt /tmp/new.txt > /tmp/b.csv
          benchstat /tmp/old.txt /tmp/new.txt | tee /tmp/report.txt
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: bench-report, path: /tmp/report.txt }
```

门禁判定不要用 `sec/op` 的绝对阈值（机器不同值不同），只卡**相对主分支的退化**：

```bash
# 只看统计显著且变慢超过 5% 的行；~ 表示差异在噪声内
grep -E '\+[5-9]\.[0-9]+%|\+[1-9][0-9]+\.[0-9]+%' /tmp/report.txt | grep -v '~' \
  && { echo "perf regression"; exit 1; } || echo "perf ok"
```

两个工程细节：同一 runner 上跑基线与候选，跨机器比较没有意义；`p<0.05` 且 `n=10` 才允许卡门禁，否则先修基准的稳定性。存储基线还有一个更省事的做法——把 `old.txt` 作为 artifact 挂在主分支最近一次成功构建上，PR 直接下载。

### 4.9 PGO 工作流

PGO 是「不改代码的最后一档优化」，前提是 profile 代表生产负载。流程只有四步：采、转、构建、验证。

```bash
# 1) 从真实实例采 30s（已鉴权、限时，见 4.1）
curl -s -H "Authorization: Bearer $TOKEN" -o cpu.pprof \
  'http://127.0.0.1:6060/debug/pprof/profile?seconds=30'

# 2) 转成 pprof proto，放到主包目录的 default.pgo
go tool pprof -proto -output default.pgo cpu.pprof

# 3) 构建（default.pgo 在主包目录时自动启用）
go build -pgo=auto -o app ./cmd/app
go version -m app | grep -- '-pgo'          # 确认构建参数生效

# 4) 同机、同参数对比
go test -run='^$' -bench=. -benchmem -count=10 ./... > pgo.txt
benchstat before-pgo.txt pgo.txt
```

注意：`-pgo=off` 是对照组；profile 采到的是**旧版本**代码，大改后必须重采；多实例要合并 profile（`go tool pprof -proto old.pgo new.pgo > merged.pgo`），否则只优化了一个分片的热点。典型收益 2%~7%，如果 benchstat 显示 `~`，说明负载不匹配，不要为了「开了 PGO」而保留它。

### 4.10 生产 profiling 开销与安全

| 类型 | 建议时长 | 开销 | 安全措施 |
|---|---|---|---|
| CPU profile | 30 s | 约 5% CPU | 鉴权 + 内网 + 单实例串行 |
| trace | 1~5 s | 高（几十 MB/s） | FlightRecorder 环形缓冲，出事再落盘 |
| heap | 瞬时（`?gc=1`） | 一次 GC + 快照 STW | 只对单 Pod，避免全量并发抓 |
| mutex / block | 10~30 s | 中~高，取决于采样率 | 用完把 fraction 归零 |
| goroutine | 瞬时 | 短暂 STW | `debug=1` 先看聚合，避免大文件 |

三条硬约束：**端口不出 Service**（只走 port-forward）；**token 放 Header**，不放 query（会被 access log 留存）；**采集有上限**（并发数、总时长、单次大小），profile 接口本身可被用来打 DoS。长期趋势用 Pyroscope / Parca 的持续剖析，单次细节才开手动 profile。

### 4.11 一页排障表

| 现象 | 先看什么 | 命令 | 判定 | 处理 |
|---|---|---|---|---|
| CPU 高、QPS 掉 | CPU profile 的 flat | `go tool pprof -top cpu.pprof` | 热点在业务函数 | 优化算法或减少调用 |
| CPU 高但 top 是 `mallocgc` | alloc profile | `-sample_index=alloc_space` | 分配风暴 | 预分配、Pool、减拷贝 |
| 延迟高、CPU 低 | trace 的 Goroutine analysis | `go tool trace` | 阻塞在锁/网络/调度 | 分别查 mutex、下游、P 数 |
| 周期性尖刺 | `gctrace` 与 throttling | `GODEBUG=gctrace=1` | 与 GC 或 CFS 同周期 | 调 GOGC/GOMEMLIMIT、降 P |
| RSS 单调涨 | heap 差分 | `-base heap-1.pprof` | `inuse_space` 涨 | 找全局 map / goroutine |
| 每次发布后变慢 | 两版本 profile 差分 | `-diff_base` | 新增调用链 | 回滚或定点优化 |
| benchmark 抖动大 | `-count=10` 与 benchstat | `benchstat old new` | `p>0.05` | 先修基准，别改代码 |

排障顺序固定为「指标定类型 → profile 定函数 → trace 定等待 → 差分定提交」，每一步都留下文件（`.pprof`、`trace.out`、`report.txt`），下次同类问题可以直接复用基线。

---

## 5. 版本演进速览

| 版本 | 与性能剖析相关的关键变化 |
|---|---|
| Go 1.8 | 并发 GC 改用**混合写屏障**，STW 从毫秒级降到通常几十微秒；`go tool trace` 已能看调度时间线 |
| Go 1.14 | **异步抢占**（基于信号），长循环不再拖住调度与 GC，profile 更贴近真实 |
| Go 1.16 | `runtime/metrics` 稳定，可结构化读取 GC / 堆 / 调度指标 |
| Go 1.19 | **`GOMEMLIMIT`** 软内存上限（`debug.SetMemoryLimit`），容器场景的关键拼图 |
| Go 1.20 | PGO 预览（`-pgo`），需显式指定 profile 文件 |
| Go 1.21 | **PGO 正式 GA**：主包目录放 `default.pgo` 即自动启用，典型 CPU 收益 2%~7% |
| Go 1.22 | 循环变量改为每轮独立，闭包捕获的逃逸行为随之变化，升级后应重跑 benchmark |
| Go 1.24 | `testing.B.Loop` 简化基准写法；map 改用 Swiss table，查找与扩容行为变化 |
| 近年 1.2x | trace 支持环形缓冲（FlightRecorder）、容器感知的 `GOMAXPROCS` 默认值、PGO 内联策略增强 |

> PGO 的采集：把生产 CPU profile 存成主包目录下的 `default.pgo`，`go build` 自动启用（`-pgo=off` 关闭）。收益高度依赖 profile 是否代表生产负载——mock 流量可能零收益甚至负优化，算法级问题永远优先。

---

## 6. 常见坑与最佳实践

1. **没有 baseline 就动手**：一次改三处再一起测，无法归因。一次只改一个变量，先存 `old.txt`。
2. **benchmark 失真**：setup 算进计时（漏 `b.ResetTimer`）、结果没被使用而被编译器整个删掉（用包级 `sink` 或 `b.Loop`）、`b.N` 太小导致启动成本占比过高。
3. **微基准不代表真实负载**：单 goroutine、无锁竞争、数据全在 L1、没有 GC 压力。基准里快 3 倍，线上可能因为多一层指针跳转变慢。互补手段是压测 + trace。
4. **只看平均值不看分位数**：`go test -bench` 报的是均值，SLO 看的是 P99/P999。均值 5ms、P99 800ms 的服务「平均很快」，体感极差。
5. **把 CPU 打满当成容量足够**：70% 之后排队延迟非线性上升，再叠上 GC assist、连接池与 fd 上限，真正饱和点远早于 100%。容量规划看延迟拐点。
6. **pprof 端口裸奔**：heap 与 goroutine 快照里有函数名、包路径、栈上的参数值（可能含 token），profile 接口还能被反复调用来打 DoS。必须独立端口 + 鉴权 + 内网。
7. **线上开 profile 不设限**：CPU profile 约 5% 开销、30 秒通常几百 KB 到数 MB（`go tool trace` 才是几十 MB 量级），并发请求还能把采样器拖垮；`SetBlockProfileRate(1)` 会让每次 channel 操作都记一笔，吞吐可能掉一半。限时、限流、用完归零。
8. **混淆 `inuse_space` 与 `alloc_space`**：拿 `alloc_space` 的 top 去修「泄漏」，改半天 RSS 不降；抓 heap 不加 `?gc=1`，看到的是旧快照。
9. **只盯业务代码不看 GC**：`gcAssistAlloc` 占比高说明分配速率超过回收速率，加机器没用，要减少分配或调 `GOGC/GOMEMLIMIT`。
10. **容器里不看 CPU limit**：Go 1.25+ 已默认容器感知，但旧版本或显式设置 `GOMAXPROCS` 时仍按宿主机核数推导；2 核 limit 的 Pod 以为自己有 64 核，结果是海量 assist 与调度延迟。
11. **PGO 用错样本**：拿 mock 或旧版本代码的 profile，收益归零甚至负优化。大改后重采，多实例 profile 用 `pprof -proto` 合并。
12. **把火焰图宽度当因果**：宽只代表耗时多，不代表该优化。先确认它在关键路径上、且复杂度可降。

---

## 7. 选型对比

| 工具 | 回答什么问题 | 时间尺度 | 开销 | 生产可用 | 盲区 |
|---|---|---|---|---|---|
| **pprof（cpu/heap）** | 时间花在哪个函数、内存是谁占的 | 秒~分钟 | 低（~5%） | 可，短时开启 | 阻塞、调度、syscall 内部 |
| **block / mutex profile** | 在等哪把锁、哪个 channel | 秒~分钟 | 中~高 | 谨慎，短窗口 | 网络 IO、无竞争的锁 |
| **goroutine profile** | 几万个 goroutine 卡在哪一行 | 瞬时快照 | 低（短暂 STW） | 可，常开 | 生命周期与因果 |
| **`go tool trace`** | 为什么延迟高但 CPU 不高 | 毫秒~秒 | 高（事件流） | 谨慎，1~5s | 函数内部耗时 |
| **benchmark + benchstat** | 改动是否真的更快、差异是否显著 | 纳秒~毫秒 | 无 | 只在 CI/本地 | 真实并发与长尾 |
| **PGO** | 不改代码还能不能再榨几个点 | 编译期 | 构建变慢 | 是，零运行时开销 | 算法与内存问题 |
| **持续剖析（Pyroscope / Parca）** | 长期趋势、哪次发布引入回归 | 分钟~天 | 低（采样） | 是 | 单次请求细节 |
| **eBPF（Pixie / btrace）** | 无侵入看 syscall、网络、锁 | 微秒~秒 | 低~中 | 是 | Go 用户态语义、内联函数 |

一句话决策：

- **默认顺序**：`GODEBUG=gctrace=1` + 指标判断类型 → CPU 高上 CPU profile，延迟高上 trace，内存涨上 heap profile → 效果用 benchmark + benchstat 验证。
- **线上排障**：pprof 独立端口 + 鉴权 + 限时；集群层面叠 Pyroscope / Parca 做持续剖析，回答「哪次发布变慢了」。
- **不想改代码、要看 syscall 与网络**：eBPF 工具，但 Go 的内联与用户态调度仍要靠 pprof / trace 补。
- **性能治理常态化**：把 benchmark 放进 CI，用 benchstat 卡住 >5% 的回归，比事后救火便宜得多。
- **PGO 是加分项**：先把分配降下来、锁粒度调对，再谈那 2%~7%。

参考：<https://pkg.go.dev/runtime/pprof>、<https://pkg.go.dev/runtime/trace>、<https://go.dev/doc/pgo>、<https://github.com/google/pprof>
