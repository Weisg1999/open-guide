# 告警系统工程指南

> 告警系统的通用工程方法论：判定、去重收敛、抑制、升级、通知、恢复闭环。
> 仓库：<https://github.com/prometheus/alertmanager>　|　当前主线：v0.35.1（2026-11；Apache-2.0）

---

## 1. 项目简介

一句话：**告警系统是把「指标异常」翻译成「有人处理的动作」的中间层**。它不生产指标，也不修复故障；它决定什么时候算异常、合并成几条、压掉哪些、发给谁、多久再发、什么时候宣布恢复。

链路六个环节：判定 → 去重收敛 → 抑制 → 升级 → 通知 → 恢复闭环。任一环缺失，结果不是漏报就是骚扰。本篇讲通用模式与工程实现，不是某个工具的配置手册。

### 1.1 告警 ≠ 监控

监控回答「系统现在怎么样」：采集、存储、可视化、排障。告警回答「现在要不要叫人」：判定、收敛、路由、通知、闭环。

| 维度 | 监控 | 告警 |
| --- | --- | --- |
| 核心问题 | 系统现在怎么样 | 现在要不要叫人 |
| 主要输入 | 指标、日志、链路 | 查询结果与标签集合 |
| 主要输出 | 看板、查询、排障证据 | 通知、静默、工单、恢复记录 |
| 时效要求 | 秒级查询，分钟级看板 | 分钟级判定，秒级送达 |
| 失败代价 | 看不见 | 漏报或骚扰 |

### 1.2 控制面与数据面

数据面负责事实：采集完整、查询不超时、连续几次满足、状态何时迁移；贴近指标，代码量小，要求高可靠。控制面负责策略：谁该收到、什么时候不发、多久重复、如何升级；贴近组织，配置量大，变更频繁。链路是 `exporter → TSDB → 规则评估 → firing / resolved → 去重 → 分组 → 抑制 → 静默 → 路由 → 通知 → 人 / 工单 / 复盘`。

Prometheus 同时承担采集与规则评估，Alertmanager 只做控制面。Nightingale 把控制面做成带权限与审计的平台，数据面仍交给外部 TSDB。自研判定层通常是「自己写数据面，复用现成控制面」。

### 1.3 与相邻篇目的分工

- [Prometheus 篇](../prometheus/prometheus-guide.md)：规则语法、PromQL、Alertmanager 基础配置。本篇不重复。
- [Nightingale 篇](../nightingale/nightingale-guide.md)：控制面产品形态、业务组、事件管道、边缘告警。概念映射见 4.6。
- 本篇：判定状态机、指纹与收敛模型、抑制与静默边界、通知幂等、恢复闭环、质量治理。

### 1.4 什么时候该自研判定层

默认答案是不要。Prometheus 规则评估 + Alertmanager 覆盖大多数场景。以下情形才值得自己写数据面：

- 判定逻辑不是简单阈值：同比环比、跨数据源关联、业务日历、anomaly 分数；
- 规模大到单实例评估扛不住，需要按租户分片、按优先级调度；
- 判定嵌进业务进程，例如支付服务直接判定成功率跌破基线；
- 多租户隔离与计费，规则与通知策略按客户切分；
- 已有事件总线，希望告警与变更、发布事件做因果关联。

自研的代价是补齐状态持久化、HA、去重与恢复语义。只写「查一下大于阈值就发 HTTP」不算判定层，那是噪声源。

---

## 2. 功能特性总览

按「输入—处理—输出」拆成九类能力。缺哪一类，就在对应环节漏一次。

| 能力 | 输入 | 处理 | 输出 |
| --- | --- | --- | --- |
| 判定 | 查询样本、阈值、持续时间 | 连续 N 次比较，状态迁移 | pending / firing / resolved 事件 |
| 去重 | 事件与标签集合 | 标签规范化，指纹计算 | 唯一 fingerprint |
| 收敛 | firing 事件流 | group_by 分桶，时间窗合并 | 聚合组与组序号 |
| 抑制 | 源告警与目标告警 | equal 匹配，源存在即压制 | 被抑制的目标告警 |
| 静默 | matcher 与时间窗 | 窗口内命中即丢弃通知 | 静默记录与状态 |
| 路由升级 | 告警标签、时间段 | 路由树匹配、接收人轮值 | 通知目标列表 |
| 通知 | 聚合组与模板 | 渲染、幂等发送、限流重试 | 送达回执与失败原因 |
| 恢复闭环 | resolved 事件 | 关联工单、留存通知历史 | 可复盘的事件链 |
| 质量治理 | 历史告警与响应数据 | 噪声统计、可行动性评审 | 规则归档与 SLO 关联 |

### 2.1 六个必备状态

| 状态 | 含义 | 发通知 | 关键字段 |
| --- | --- | --- | --- |
| inactive | 查询无结果或条件不满足 | 否 | 无 |
| pending | 条件已满足，等待 for 或连续次数 | 否 | pendingAt、streak |
| firing | 条件持续满足，进入通知流程 | 是 | fingerprint、startedAt、seq |
| silenced | 命中静默，通知被丢弃 | 否 | silenceID、endsAt |
| inhibited | 被源告警压制 | 否 | sourceFingerprint |
| resolved | 条件消失，进入恢复流程 | 取决于 send_resolved | endedAt、seq |

---

## 3. 核心概念与原理

### 3.1 告警生命周期：状态机与滞后

Prometheus 规则实例有 inactive → pending → firing 三态；resolved 是通知侧对事件结束的表达，由 endsAt 落在当前时刻之前表示。条件满足进入 pending，连续满足且超过 for 才 firing；条件短暂消失退回 inactive，持续消失才 resolved。

- for：首次命中到 firing 的等待期，期间为 pending，不发通知，用于过滤瞬时毛刺。
- keep_firing_for：for 的镜像，条件最后一次满足后继续保持 firing，对抗 flapping 与缺数据导致的假恢复。
- 连续次数与持续时间必须同时表达：只看「持续 5 分钟」而评估周期 5 分钟，中间抖动一次就重新计时；只看「连续 3 次」则与采样节奏强耦合。

经验取值：for 至少覆盖 2 个评估周期；keep_firing_for 取 for 的 1～2 倍。两者均为经验值，以业务容忍度为准。

状态持久化是刚需。进程重启后 streak 与 pendingAt 从零开始，等待期重新计时；更糟的是丢失 firing 状态，恢复通知永远发不出去。最小字段：fingerprint、state、pendingAt、firingAt、streak、seq。多副本时按 fingerprint 做 CAS 更新或分片独占。

### 3.2 判定引擎：四类条件与一次评估的语义

| 类型 | 表达式形态 | 典型陷阱 |
| --- | --- | --- |
| 阈值 | metric > N、up == 0 | 没有 for，单次采样即告警 |
| 缺票 | absent(metric)、absent_over_time(metric[10m]) | 端点下线时指标消失，反而风暴 |
| 同比环比 | rate(x[5m]) / rate(x[1h] offset 1d) > 2 | 基线跨发布或促销，误判 |
| 多条件组合 | A 与 B 做算术或逻辑与 | 一侧无数据导致结果为空，静默漏报 |

一次评估的严格语义：查询成功 → 逐 series 比较 → 满足则 streak 加一 → 未满足则归零 → 只在「连续次数达标且等待期届满」时迁移状态。查询失败不能当作「没有异常」，应保留上一状态并记录判定延迟。把 err 吞成空结果是漏报主要来源。

评估周期与查询超时必须匹配：超时大于周期时两次评估重叠，慢查询返回后覆盖状态。约束是查询超时小于评估周期，同一 fingerprint 串行处理。社区常设超时为周期一半，属经验值。

HA 两模式：主备由单实例评估，靠租约接管，无重复但接管窗口可能漏评估；分片按哈希分配规则 owner，可扩展但 owner 切换后必须继承状态，否则 streak 归零。切换瞬间的重复告警由通知层 fingerprint + seq 幂等兜底。

### 3.3 告警指纹与标签规范化

labels 是唯一身份，annotations 只用于展示。

| 字段 | 参与指纹 | 理由 |
| --- | --- | --- |
| labels 键值对 | 是 | 决定是不是同一条告警 |
| annotations | 否 | 文案变化不应改变身份 |
| generatorURL | 否 | 链接是展示信息 |
| startsAt / endsAt | 否 | 只表示本次实例生命周期 |
| `__` 前缀内部标签 | 否 | relabel 中间产物，发送前移除 |

指纹计算：标签名排序，按「名 + 分隔符 + 值 + 分隔符」写入字节流再做哈希。排序保证输入顺序无关。哈希实现随版本演进（早期 FNV 系列，较新代码路径出现 xxhash），属内部细节，业务侧不应依赖其字节表示。

三个推论：改一个 label 就产生新告警，把 version 放进 labels 会让每次发版生成全新指纹，旧告警等不到 resolved；空值与缺标签在匹配语义上常等价，在指纹上未必，规范化必须统一；label 爆炸导致基数问题，trace_id 塞进 labels 会让告警数随请求量线性增长，高基数信息应放 annotations。

### 3.4 去重与分组：fingerprint、group_by 与时序窗口

四个参数共同回答：何时发、发几条、多久重复。

| 参数 | 默认值 | 决定什么 |
| --- | --- | --- |
| group_by | 无显式默认，未设置时继承父路由 | 按哪些标签分桶，桶内合并成一条通知 |
| group_wait | 30s | 首次 firing 后等多久发第一条 |
| group_interval | 5m | 组内变化时两次通知的最小间隔 |
| repeat_interval | 4h | 组内容不变且仍 firing 时的重发周期 |

默认值来自官方配置文档，截至 2026-11。match / match_re 在 route 与 inhibit 规则中已弃用，统一用 matchers。group_by: ['...'] 表示按全部标签分组，等价于不收敛。

```text
t0              首个成员 firing，进入组，启动 group_wait
t0 + 30s        到期，发送第 1 条通知（seq = 1）
t0+30s 之后     同组新成员到达，只更新组内容，不单独发通知
t0+30s + 5m     group_interval 到期，组内确有变化才发第 2 条
t0 + 4h         repeat_interval 到期，组仍 firing，发重复通知
t_end           全部成员 resolved，send_resolved 为真时发恢复通知
```

group_wait 决定延迟，值越大越能等到同一波故障的其他告警一起到达；group_interval 决定抖动上限，组内变化频率不会高于此值；repeat_interval 决定提醒强度，必须显著大于 group_interval。三者都从属于某个 group，改变 group_by 会重新分桶，旧桶与新桶无继承关系，同一告警可能在新桶里被当作首次 firing。

跨实例去重依赖共享状态。Alertmanager 集群通过 gossip 同步通知日志与静默，避免多副本重复发送；自研通知层需把「group + seq 是否已发送」写入共享存储并用唯一键兜底。仅靠进程内 map，扩副本瞬间必然重复。

### 3.5 抑制与静默：两种「不要发」的差别

抑制是关系，静默是时间窗。前者表达「上游故障导致下游告警无意义」，后者表达「这段时间不要打扰我」。

| 维度 | inhibition rule | silence |
| --- | --- | --- |
| 触发条件 | 存在匹配的源告警 | 当前时间落在 matcher 命中的窗口内 |
| 作用对象 | target_matchers 命中的告警 | 所有匹配 matcher 的告警 |
| 标签约束 | equal 列表要求源与目标值相等 | 无 |
| 生命周期 | 随源告警出现与消失 | 到 endsAt 自动失效，可提前删除 |
| 典型用途 | 集群宕机压掉实例告警 | 发布、备份、演练维护窗口 |

matcher 语法：name = value、name != value、name =~ regex、name !~ regex。后两者按正则匹配，整条表达式要求所有 matcher 同时成立。YAML 引号与 matcher 内部引号是两层，复杂正则建议用单引号包裹整个字符串。

维护窗口设计：matcher 必须比告警更窄，最窄应带 cluster、service 与环境标签；一条通配静默等于关掉告警系统。startsAt 留提前量，endsAt 留回收量，结束后主动删除。createdBy 与 comment 必填并写清变更单号，这是事后追溯「谁压掉了告警」的唯一线索。

抑制成环的风险：A 抑制 B，B 又抑制 A，两条都不送达，排查时界面显示都正常。抑制图必须是有向无环图，评审新规则时沿 equal 标签追溯上游。

### 3.6 路由与升级：从标签到值班人

路由是按 label matcher 匹配的树，根路由兜底、子路由细化：severity = critical 进电话通道，team = db 进 IM 群，15 分钟未 ack 升级给值班主管。matcher 决定进哪个分支；continue: true 允许一条告警进入多个接收端实现扇出，扇出放大重复通知，需接收端幂等。时间段分两类：mute_time_intervals 静默某些时段，active_time_intervals 只在时段内发送；两者都不从父路由继承，必须逐条声明。升级由值班系统承担：Alertmanager 把事件送到 on-call 平台，平台按轮值表找人，超时未 ack 升级；Alertmanager 本身不提供值班表与升级链。兜底通道必须独立于主通道，同一供应商的多个渠道不算兜底。升级策略要写清「什么算 ack」，通知送达不等于 ack，只有接收端显式确认才停止计时。

### 3.7 通知渠道与幂等发送

通知是唯一有外部副作用的环节，也是唯一必须幂等的环节。

| 渠道 | 幂等键 | 主要风险 |
| --- | --- | --- |
| webhook | group key + seq | 接收端重复处理，落库重复 |
| 邮件 | 消息 ID + seq | 重试造成同一事件多封邮件 |
| IM 群机器人 | group key + seq | 频率限制导致整批丢弃 |
| PagerDuty / Opsgenie | dedup key | 反复触发电话，值班人麻木 |

模板只引用 labels 与 annotations，不引用易变字段；渲染失败视为发送失败并计入指标。重试用指数退避加抖动，避免一批告警同时重试形成二次风暴。限流分两层：按接收人限制单位时间条数，超出聚合成摘要；按渠道限制并发发送数，防止打爆 IM 或耗尽短信额度。被限流丢弃的通知必须记录为「被限流」，不能静默消失。

### 3.8 恢复闭环：resolved 的语义

resolved 表示判定条件不再成立，不表示故障已修复，两者之间往往隔着人工确认。

1. resolved 通知携带与 firing 相同的 fingerprint 与 startedAt，接收端据此归并到同一事件。关闭 send_resolved 会让事件永远处于未恢复状态。
2. 自动建工单用 fingerprint + 首次 firing 时间做关联键，重复通知更新同一工单。
3. 复盘数据至少保存：谁在何时被通知、渠道、是否被静默或抑制、是否 ack、失败原因、升级路径。只保留当前告警列表无法满足复盘。

常见反例是恢复消息被抑制误伤：恢复告警 labels 与源告警不完全一致，equal 失配导致恢复被压制，界面显示源告警已消失但下游收不到恢复。抑制规则应显式排除恢复事件，或保证恢复事件继承相同身份标签。

### 3.9 告警质量治理：信号、噪声与评审

| 指标 | 含义 | 参考目标 |
| --- | --- | --- |
| 可行动率 | 需要人工行动的告警占比 | 越高越好，低于 50% 应治理 |
| 静默率 | 被静默或抑制的告警占比 | 高值说明规则或拓扑有问题 |
| 重复率 | 同一 fingerprint 重发次数 | 由 repeat_interval 与故障时长决定 |
| MTTA | firing 到 ack 的时间 | 按业务 SLO 设定 |
| 误报率 | 无需行动且无法复盘原因的告警占比 | 越低越好 |

SLO-based alerting 用错误预算燃烧率代替固定阈值：燃烧率高说明预算消耗快，才值得叫人；慢速燃烧用工单，快速燃烧用电话。这把「阈值多少合适」转化为「预算还剩多少」。

可行动性检查清单：收到告警能否在 5 分钟内说出第一步操作；是否有 runbook 链接且不是空页；告警对应哪个用户可见症状而非内部计数器；上次触发采取了什么动作、是否仍有效；长期不触发是否需要保留。

评审流程：每月统计触发次数为零和异常高的规则，前者归档，后者拆分或加 for；连续两个评审周期无人认领的规则下线；归档留墓碑记录，避免反复重建。

---

## 4. 使用实战（Go）

### 4.1 Prometheus 规则 + Alertmanager 完整配置

规则片段演示 for、keep_firing_for 与标签设计：

```yaml
groups:
  - name: slo
    rules:
      - alert: APIHighErrorRate
        expr: |
          sum(rate(http_requests_total{job="api",code=~"5.."}[5m]))
          / sum(rate(http_requests_total{job="api"}[5m])) > 0.05
        for: 10m
        keep_firing_for: 15m
        labels: {severity: critical, team: sre, service: api}
        annotations:
          summary: "API 5xx 错误率超过 5%"
          runbook: "https://wiki.example.com/runbook/api-5xx"
```

Alertmanager 配置，默认值在 3.4 已列出，这里显式写出便于审阅：

```yaml
global:
  resolve_timeout: 5m
  smtp_from: 'alert@example.com'
  smtp_smarthost: 'smtp.example.com:587'
route:
  receiver: 'default-webhook'
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - receiver: 'pagerduty-critical'
      matchers:
        - severity = "critical"
      group_by: ['alertname', 'service']
      group_wait: 10s
      repeat_interval: 30m
    - receiver: 'email-warning'
      matchers:
        - severity = "warning"
      repeat_interval: 12h
      active_time_intervals:
        - workhours
inhibit_rules:
  - source_matchers:
      - alertname = "ClusterDown"
      - severity = "critical"
    target_matchers:
      - severity = "warning"
    equal: ['cluster', 'service']
receivers:
  - name: 'default-webhook'
    webhook_configs:
      - url: 'http://alert-gateway:8080/webhook'
        send_resolved: true
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - routing_key: 'REPLACE_ME'
        send_resolved: true
  - name: 'email-warning'
    email_configs:
      - to: 'sre@example.com'
        send_resolved: true
time_intervals:
  - name: workhours
    time_intervals:
      - times: [{start_time: '09:00', end_time: '19:00'}]
        weekdays: ['monday:friday']
```

注意：matchers 是推荐写法，match / match_re 已弃用；active_time_intervals 不从父路由继承；equal 要求源与目标告警的 cluster、service 值相等。

### 4.2 Go：带状态机的判定器

自洽的最小实现：查询 → 连续 N 次判定 → 状态迁移 → 生成带 fingerprint 的事件。状态按 fingerprint 独占，配合 3.2 的分片模式。

```go
package main
import (
	"context"
	"crypto/sha256"
	"encoding/hex"
	"sort"
	"strings"
	"time"
)
type Labels map[string]string
// Fingerprint 排序标签名后写入 分隔符、名、分隔符、值，再哈希；规范化须与接收端一致。
func (l Labels) Fingerprint() string {
	keys := make([]string, 0, len(l))
	for k, v := range l {
		if v == "" || strings.HasPrefix(k, "__") {
			continue
		}
		keys = append(keys, k)
	}
	sort.Strings(keys)
	var b strings.Builder
	for _, k := range keys {
		b.WriteString(k)
		b.WriteByte(0xff)
		b.WriteString(l[k])
		b.WriteByte(0xff)
	}
	sum := sha256.Sum256([]byte(b.String()))
	return hex.EncodeToString(sum[:8])
}
type Alert struct {
	Labels      Labels
	Value       float64
	Fingerprint string
	State       string
	StartedAt   time.Time
	Seq         uint64
}
type QueryFunc func(context.Context, string) ([]Alert, error)
type seriesState struct {
	state     string
	streak    int
	pendingAt time.Time
	firingAt  time.Time
	seq       uint64
	last      Labels
	value     float64
}
type Rule struct {
	Expr    string
	For     time.Duration
	KeepFor time.Duration
	Need    int
	states  map[string]*seriesState
}
func NewRule(expr string, forDur, keepFor time.Duration, need int) *Rule {
	if need < 1 {
		need = 1
	}
	return &Rule{Expr: expr, For: forDur, KeepFor: keepFor, Need: need, states: make(map[string]*seriesState)}
}
// Evaluate 执行一轮评估，返回状态变化的事件。
func (r *Rule) Evaluate(ctx context.Context, q QueryFunc, now time.Time) ([]Alert, error) {
	rows, err := q(ctx, r.Expr)
	if err != nil {
		return nil, err // 查询失败不等于无异常，保留上一状态
	}
	seen := make(map[string]Alert, len(rows))
	for _, s := range rows {
		seen[s.Labels.Fingerprint()] = s
	}
	var out []Alert
	for fp, s := range seen {
		st, ok := r.states[fp]
		if !ok {
			st = &seriesState{state: "inactive"}
			r.states[fp] = st
		}
		st.last, st.value = s.Labels, s.Value
		st.streak++
		if st.state == "inactive" || st.state == "resolved" {
			st.state, st.pendingAt = "pending", now
		}
		if st.streak >= r.Need && now.Sub(st.pendingAt) >= r.For && st.state != "firing" {
			st.state, st.firingAt = "firing", now
		}
		if st.state == "firing" {
			st.seq++
			out = append(out, Alert{s.Labels, s.Value, fp, "firing", st.firingAt, st.seq})
		}
	}
	for fp, st := range r.states {
		_, present := seen[fp]
		if present || st.state == "inactive" || st.state == "resolved" {
			continue
		}
		if st.state == "firing" && r.KeepFor > 0 && now.Before(st.firingAt.Add(r.KeepFor)) {
			continue
		}
		st.streak, st.state = 0, "resolved"
		st.seq++
		out = append(out, Alert{st.last, st.value, fp, "resolved", st.firingAt, st.seq})
	}
	return out, nil
}
```

工程补充：states 换成共享存储记录，键为 ruleName + fingerprint；每次评估先 CAS 读取再写回。seq 单调递增，通知层用它做幂等。

### 4.3 webhook 接收端：幂等落库与 ack

唯一键 fingerprint + state + seq，同一事件重放不会生成第二条记录。

```sql
CREATE TABLE notified (
  fingerprint TEXT        NOT NULL,
  state       TEXT        NOT NULL,
  seq         BIGINT      NOT NULL,
  received_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (fingerprint, state, seq)
);
```

以 PostgreSQL 为例：

```go
package main
import (
	"database/sql"
	"encoding/json"
	"net/http"
)
type payload struct {
	Alerts []struct {
		Fingerprint string `json:"fingerprint"`
		Status      string `json:"status"`
		Seq         uint64 `json:"seq"`
	} `json:"alerts"`
}
func webhook(db *sql.DB) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		var in payload
		if err := json.NewDecoder(r.Body).Decode(&in); err != nil {
			http.Error(w, "bad json", http.StatusBadRequest)
			return
		}
		for _, a := range in.Alerts {
			_, err := db.ExecContext(r.Context(),
				`INSERT INTO notified(fingerprint, state, seq) VALUES($1,$2,$3)
				 ON CONFLICT(fingerprint, state, seq) DO NOTHING`,
				a.Fingerprint, a.Status, a.Seq)
			if err != nil {
				http.Error(w, "db error", http.StatusInternalServerError)
				return
			}
		}
		w.WriteHeader(http.StatusAccepted)
	}
}
```

ack 语义：2xx 表示接收端已持久化，发送方停止重试；非 2xx 触发重试，退避由发送方配置决定。重试安全的前提是落库与业务动作同事务，或在业务动作侧再做幂等。只把 webhook 当转发器、落库与发消息分两步，重试就会造成重复电话。

### 4.4 静默 / 维护窗口 API 操作

创建静默，matcher 字段与官方 /api/v2/silences 契约一致：

```bash
curl -XPOST http://alertmanager:9093/api/v2/silences \
  -H 'Content-Type: application/json' \
  -d '{
    "matchers": [
      {"name": "alertname", "value": "DeployInProgress", "isRegex": false, "isEqual": true},
      {"name": "cluster", "value": "prod", "isRegex": false, "isEqual": true}
    ],
    "startsAt": "2026-11-25T10:00:00Z",
    "endsAt": "2026-11-25T11:00:00Z",
    "createdBy": "release-bot",
    "comment": "prod 发布维护窗口 CHG-1024"
  }'
```

查询、核对状态与撤销：

```bash
curl -s 'http://alertmanager:9093/api/v2/silences?filter=createdBy%3D%22release-bot%22' | jq '.[].id'
SID="9f1c0e6a-1b2c-4d3e-8f40-112233445566"
curl -s "http://alertmanager:9093/api/v2/silence/$SID" | jq '.status.state'
curl -s -XDELETE "http://alertmanager:9093/api/v2/silence/$SID"
```

Go 客户端封装：

```go
package main
import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)
type Matcher struct {
	Name    string `json:"name"`
	Value   string `json:"value"`
	IsRegex bool   `json:"isRegex"`
	IsEqual bool   `json:"isEqual"`
}
type Silence struct {
	ID        string    `json:"id,omitempty"`
	Matchers  []Matcher `json:"matchers"`
	StartsAt  time.Time `json:"startsAt"`
	EndsAt    time.Time `json:"endsAt"`
	CreatedBy string    `json:"createdBy"`
	Comment   string    `json:"comment"`
}
func createSilence(ctx context.Context, cli *http.Client, base string, s Silence) (string, error) {
	body, err := json.Marshal(s)
	if err != nil {
		return "", err
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, base+"/api/v2/silences", bytes.NewReader(body))
	if err != nil {
		return "", err
	}
	req.Header.Set("Content-Type", "application/json")
	resp, err := cli.Do(req)
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return "", fmt.Errorf("create silence: %s", resp.Status)
	}
	var out struct {
		SilenceID string `json:"silenceID"`
	}
	if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
		return "", err
	}
	return out.SilenceID, nil
}
```

API 路径以官方 openapi 定义为准：GET/POST /api/v2/silences、GET/DELETE /api/v2/silence/{id}、GET /api/v2/status。发布系统保存返回的 silenceID，维护结束后调用 DELETE，避免静默过期无人清理。

### 4.5 告警风暴演练：1000 条告警验证收敛

用 /api/v2/alerts 批量灌入不同 fingerprint 的告警；每条 labels 必须不同，否则会被去重成一条。

```python
import json, urllib.request
alerts = [{"labels": {"alertname": "StormTest", "instance": f"node-{i}",
          "severity": "warning", "cluster": "drill", "service": "demo"},
          "annotations": {"summary": "storm drill"}} for i in range(1000)]
req = urllib.request.Request("http://alertmanager:9093/api/v2/alerts",
      data=json.dumps(alerts).encode(), headers={"Content-Type": "application/json"}, method="POST")
print(urllib.request.urlopen(req).status)
```

观察组数、通知条数与失败次数：

```bash
curl -s http://alertmanager:9093/api/v2/alerts/groups | jq 'length'
curl -s http://alertmanager:9093/metrics | grep 'alertmanager_notifications_total'
curl -s http://alertmanager:9093/metrics | grep 'alertmanager_notifications_failed_total'
```

预期：组数远小于 1000（由 group_by 决定），通知条数等于组数乘以重发次数。若接近 1000，检查 group_by 是否包含 instance 这类高基数字段。演练后撤销测试告警与静默，否则污染历史质量指标。

### 4.6 映射到 Nightingale / Grafana Alerting

| 通用概念 | Alertmanager / Prometheus | Nightingale v9.x | Grafana Alerting |
| --- | --- | --- | --- |
| 规则 | alerting rule | 规则（rule_config） | alert rule |
| 判定实例 | 告警样本 | 事件 | alert instance |
| 指纹 | fingerprint | 事件哈希 | labels 哈希 |
| 分组 | group_by + 时序窗口 | 聚合规则 | notification grouping |
| 抑制 | inhibit_rules | 事件管道 + 规则间屏蔽 | 无直接对应 |
| 静默 | silence API | 屏蔽（mute） | silence |
| 周期静默 | mute_time_intervals | 生效时间段 | mute timing |
| 路由 | route tree | 通知规则 | notification policy |
| 通知端 | receiver | 通知渠道 | contact point |
| 升级 | 外部 on-call | 外部 on-call | 外部 IRM |

版本基准截至 2026-11，以各项目发布说明为准。最大语义差异是抑制：Grafana Alerting 没有等价于 inhibit_rules 的原语，需用业务标签与 silence 组合模拟。

### 4.7 告警系统的自监控

| 失效模式 | 观测信号 | 检测方式 |
| --- | --- | --- |
| 丢通知 | 发送失败计数上升、ack 率下降 | 成功率按 receiver 分组 |
| 判定延迟 | 评估开始到结束的耗时 | 直方图 P99 超过评估周期 |
| 静默泄漏 | 活跃静默数量单调增长 | 按 createdBy 与 age 统计 |
| 状态丢失 | 重启后大量 firing 变 pending | 状态持久化成功率 |

```promql
sum by (receiver) (rate(alertmanager_notifications_failed_total[5m])) > 0
histogram_quantile(0.99, sum by (le, rule) (rate(alert_evaluation_duration_seconds_bucket[5m]))) > 60
```

自监控告警走独立通道：主通道故障时至少通知到外部邮箱或另一家供应商。把「告警系统挂了」仍交给告警系统通知，等于没有自监控。

### 4.8 症状告警与 SLO burn rate

先回答「CPU 高为什么不直接报警」。CPU 是原因指标，用户感知的是延迟、错误和不可用。原因指标数量多、组合爆炸，同一次容量问题会在几十个实例上同时触发；症状指标数量少，与体验一一对应，且不需要值班人在凌晨做「CPU 高到底影响谁」这层翻译。

| 告警对象 | 例子 | 与用户的关系 | 适合 page |
| --- | --- | --- | --- |
| 症状 | 成功率、P99 延迟、可用性 | 直接对应体验 | 是 |
| 原因 | CPU、连接数、GC 次数 | 需要推断 | 否，做看板与容量规划 |

SLO 化的四个词要先统一口径：

| 术语 | 定义 | 示例 |
| --- | --- | --- |
| SLI | 可量化的服务质量指标 | 成功请求数 / 总请求数 |
| SLO | SLI 在一段时间内的目标 | 30 天滚动 99.9% |
| error budget | 允许的错误量 = 1 − SLO | 0.1% 的请求可失败 |
| burn rate | 当前错误率 / 预算率 | 14.4 表示 1 小时烧掉月预算的 2% |

多窗口多燃烧率的价值在于同时解决「灵敏」与「稳定」：长窗平滑噪声，短窗让恢复和升级更快，两者同时越线才触发。以 30 天 SLO 为例：

| 长窗 | 短窗 | burn rate 阈值 | 1 次触发消耗预算 | 分级 | 动作 |
| --- | --- | --- | --- | --- | --- |
| 1h | 5m | 14.4 | 约 2% | P0 | 立即 page |
| 6h | 30m | 6 | 约 5% | P1 | page，值班处理 |
| 3d | 6h | 1 | 约 10% | P2 | 工单，工作时间处理 |

阈值随 SLO 窗口换算：14.4 ≈ 720h / 1h × 2%。改 SLO 周期必须重算阈值，直接抄数字是最常见的错配。

```yaml
groups:
  - name: slo-burn-rate
    rules:
      - record: job:http_errors:ratio_rate1h
        expr: |
          sum by (job) (rate(http_requests_total{code=~"5.."}[1h]))
          / sum by (job) (rate(http_requests_total[1h]))
      - record: job:http_errors:ratio_rate5m
        expr: |
          sum by (job) (rate(http_requests_total{code=~"5.."}[5m]))
          / sum by (job) (rate(http_requests_total[5m]))
      - alert: SLOBurnRateFast
        expr: |
          job:http_errors:ratio_rate1h / 0.001 > 14.4
          and
          job:http_errors:ratio_rate5m / 0.001 > 14.4
        for: 2m
        labels: {severity: critical, page: "true", slo: api-availability}
        annotations:
          summary: "API 1h 燃烧率 {{ $value }}，远超 14.4"
          runbook_url: "https://wiki.example.com/runbook/api-slo"
```

预算接近耗尽时应冻结非必要发布，这比再加一条电话告警有效。

### 4.9 分级与路由

分级按影响面和紧迫度，不按指标数值。CPU 90% 不是级别，用户不可用才是。

| 级别 | 判定依据 | 响应时限 | 通道 | 升级 |
| --- | --- | --- | --- | --- |
| P0 | 大面积不可用、数据丢失、资金错误；SLO 快速燃烧 | 5 分钟，7×24 | 电话 + IM | 15 分钟未 ack 升级主管 |
| P1 | 部分功能降级；SLO 中速燃烧 | 30 分钟 | IM + 工单 | 1 小时未 ack 升级 |
| P2 | 单实例异常、容量预警 | 工作日 | 工单 | 不自动升级 |

page 与 ticket 的分界要写成可判断的规则，避免每次争论：

| 条件 | page | ticket |
| --- | --- | --- |
| 用户可见影响 | 是 | 否 |
| 能否自动恢复 | 否 | 是或待观察 |
| 时效 | 分钟级 | 小时到天级 |
| 夜间是否值得叫醒 | 是 | 否 |
| 是否有可执行 runbook 且需人工介入 | 是 | 视情况 |

标签是路由的输入，命名要稳定：

| 标签 | 取值 | 用途 |
| --- | --- | --- |
| severity | critical / warning / info | 路由主键 |
| page | "true" / "false" | 是否打断，与 severity 解耦 |
| team | sre / db / pay | 归属与升级 |
| service、env、cluster | 枚举值 | 分组与抑制 equal |
| runbook_url | 固定 URL | 处置入口 |

```yaml
route:
  receiver: ticket-queue
  group_by: ['alertname', 'service', 'env']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - receiver: pager-primary
      matchers: ['severity="critical"', 'page="true"']
      group_wait: 10s
      group_interval: 2m
      repeat_interval: 30m
    - receiver: im-warning
      matchers: ['severity="warning"']
inhibit_rules:
  - source_matchers: ['severity="critical"']
    target_matchers: ['severity="warning"']
    equal: ['service', 'env', 'cluster']
  - source_matchers: ['alertname="ServiceDown"']
    target_matchers: ['severity=~"warning|info"']
    equal: ['service', 'env']
```

group_by 选择直接影响通知条数与认领效率：

| 维度 | 是否纳入 | 理由 |
| --- | --- | --- |
| alertname | 是 | 不同故障不混在一条通知里 |
| service | 是 | 责任边界清晰 |
| env、cluster | 是 | 环境隔离，避免跨环境误判 |
| instance、pod | 否 | 高基数，一条故障炸成几十条 |
| user_id、order_id | 否 | 超高基数，属于 annotations |
| severity | 一般否 | 同组混级别会让路由与抑制失效 |

### 4.10 恢复与抖动

resolved 表示判定条件不再成立，不表示故障已修复，也不表示有人验证过。三类「假恢复」要分别处理：

| 假恢复来源 | 表现 | 对策 |
| --- | --- | --- |
| 抖动 | firing 与 resolved 交替 | for 与 keep_firing_for 形成双滞后 |
| 采集中断 | series 消失，条件「不成立」 | 用 absent_over_time 显式检测缺数据 |
| 评估失败 | 查询报错被吞成空结果 | 保留上一状态，上报判定失败 |

keep_firing_for 是 for 的镜像：条件最后一次满足后继续保持 firing，期间再次满足不重置计时，到期才发 resolved。它吸收抖动，代价是真实恢复的通知延迟。

```yaml
- alert: APIHighErrorRate
  expr: |
    sum(rate(http_requests_total{code=~"5.."}[5m]))
    / sum(rate(http_requests_total[5m])) > 0.05
  for: 10m
  keep_firing_for: 20m
  labels: {severity: critical, page: "true", service: api}
```

flapping 没有原生检测，只能从状态迁移次数观察。webhook 侧按 fingerprint 记录 state 变化；PromQL 侧用 `sum by (alertname) (changes(ALERTS[24h])) > 5` 做粗筛，系列消失后重建会低估次数，最终以事件库为准。

| 24h 迁移次数 | 判定 | 动作 |
| --- | --- | --- |
| 0–2 | 正常 | 保持现状 |
| 3–5 | 疑似抖动 | 提高 for 或 keep_firing_for |
| ≥6 | flapping | 转治理：合并规则、降级为 info 或改工单 |

恢复通知是否发送，按「谁在等这条消息」决定，而不是全局一刀切：

| 场景 | 发 resolved | 理由 |
| --- | --- | --- |
| P0 已 ack、有人处置 | 发 | 告诉处理人事件结束 |
| P2 只有工单、从未打断 | 发，并入同一工单 | 工单闭环 |
| 抖动被 keep_firing_for 吸收 | 不发 | 本就没有 firing 通知 |
| 从未送达的自动恢复 | 不发 | 无人在等，纯噪声 |
| 关键交易链路 | 必发 | 恢复本身是重要状态 |

### 4.11 告警质量度量

质量度量要能回答两个问题：这条告警值不值得叫人，以及下一次同类故障能否更快。指标定义先固定，再谈目标：

| 指标 | 定义 | 采集方式 | 参考目标 |
| --- | --- | --- | --- |
| precision | 需行动的告警 / 总告警 | 每条告警标注 actionable | > 80% |
| actionability | 5 分钟内能说出第一步的比例 | 每月抽检 20 条 | > 90% |
| MTTA | 首次 ack − firing | on-call 平台回调 | P0 < 5 分钟 |
| MTTR | 恢复 − firing | 事件库 | 按 SLO 设定 |
| alert-to-incident | 生成事故的告警 / 总告警 | 工单关联 | 观察项，不追高 |
| 噪声率 | 无需行动且无复盘价值的占比 | 人工标注 | < 20% |

数据来自四个系统，字段要在接入时就对齐，否则月底对不上账：

| 数据 | 来源 | 必存字段 |
| --- | --- | --- |
| 告警事件 | Alertmanager webhook | fingerprint、alertname、severity、started_at、resolved_at、group_key |
| ack | on-call 平台回调 | fingerprint、user、ack_at |
| 工单与事故 | 工单系统 | incident_id、fingerprint、opened_at、closed_at、cause |
| 处置动作 | runbook 执行记录 | action、idem_key、result、rollback |

```sql
SELECT alertname,
       count(*) AS total,
       avg(CASE WHEN actionable THEN 1.0 ELSE 0.0 END) AS precision,
       avg(EXTRACT(EPOCH FROM (a.ack_at - e.started_at))) AS mtta_seconds
FROM alert_events e
LEFT JOIN acks a USING (fingerprint)
WHERE e.started_at >= now() - interval '30 days'
GROUP BY alertname
ORDER BY total DESC;
```

评审节奏固定下来，治理才不是一次性运动：

| 周期 | 内容 | 输出 |
| --- | --- | --- |
| 每周 | 新增与删除的规则、Top 噪声规则 | 规则变更单 |
| 每月 | precision、actionability 抽检、零触发规则 | 归档与拆分清单 |
| 每季 | SLO 与告警映射、值班负担、升级链有效性 | 治理计划 |

### 4.12 Runbook 与自动处置

runbook 必须能从告警一键到达，且页面本身可执行，不是 wiki 首页。

| annotation | 必填 | 说明 |
| --- | --- | --- |
| runbook_url | 是 | 直达具体故障的处置页 |
| dashboard_url | 否 | 与告警同口径的看板 |
| playbook_id | 否 | 自动处置剧本编号 |

一页合格的 runbook 至少包含：判定口径与误报可能、影响面、第一分钟动作、验证命令、升级路径、回滚方式。少于这六项，值班人仍然要靠猜。

enrichment 把「人找信息」变成「信息找人」：

| 增强信息 | 来源 | 用途 |
| --- | --- | --- |
| 当前版本与最近发布 | 部署系统 | 判断是否变更引入 |
| 上游依赖状态 | 服务目录 | 区分自身故障与外部故障 |
| 近 1 小时同类告警 | 事件库 | 是否已知问题 |
| 当班人 | on-call API | 直接 @，减少转派 |

自动处置的前提是能安全失败：

| 约束 | 做法 |
| --- | --- |
| 审批 | P0/P1 需人工确认；仅 P2 允许全自动 |
| 幂等 | 幂等键 = fingerprint + action + version |
| 爆炸半径 | 单次只处理一个实例或一个批次，设比例上限 |
| 灰度 | 新剧本先 dry-run 只记录不执行 |
| 回滚 | 每个动作自带逆向操作，失败或超时自动回滚 |
| 审计 | 记录触发人、时间、参数、结果 |

```go
package main
import (
	"context"
	"encoding/json"
	"log"
	"net/http"
	"time"
)
type Alert struct {
	Labels      map[string]string `json:"labels"`
	Fingerprint string            `json:"fingerprint"`
	Status      string            `json:"status"`
}
type Remediation interface {
	Execute(ctx context.Context, idemKey, action string, labels map[string]string) (string, error)
}
func allowed(a Alert) bool {
	return a.Labels["auto_remediate"] == "true" &&
		a.Labels["severity"] == "P2" &&
		a.Labels["env"] == "prod"
}
func webhook(rm Remediation) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		var in struct{ Alerts []Alert `json:"alerts"` }
		if err := json.NewDecoder(r.Body).Decode(&in); err != nil {
			http.Error(w, "bad json", http.StatusBadRequest)
			return
		}
		for _, a := range in.Alerts {
			if a.Status != "firing" || !allowed(a) {
				continue
			}
			ctx, cancel := context.WithTimeout(r.Context(), 5*time.Minute)
			key := a.Fingerprint + ":restart:" + a.Labels["version"]
			result, err := rm.Execute(ctx, key, "restart", a.Labels)
			cancel()
			if err != nil {
				log.Printf("remediate %s failed: %v", key, err)
				continue
			}
			log.Printf("remediate %s result=%s", key, result)
		}
		w.WriteHeader(http.StatusAccepted)
	}
}
```

关键点：恢复事件不走自动处置；超时即中止；幂等键含版本，避免滚动发布期间重复执行。

### 4.13 事故复盘与行动项闭环

时间线用统一锚点，否则每次复盘都在争论「到底几点开始的」：

| 锚点 | 记录内容 |
| --- | --- |
| T0 | 首个异常信号，含未触发告警的指标拐点 |
| T1 | 首条告警送达 |
| T2 | 首次 ack |
| T3 | 首次有效操作，含失败尝试 |
| T4 | 影响开始缓解 |
| T5 | 完全恢复 |

贡献因素按链路归类，比追单一「根因」更接近可改进项：

| 类别 | 示例 | 对应行动 |
| --- | --- | --- |
| 触发 | 一次发布引入慢查询 | 发布门禁与灰度 |
| 放大 | 客户端重试无退避 | 指数退避加抖动 |
| 检测 | 只按原因告警，症状无人知 | 补 SLI 告警 |
| 响应 | runbook 过期，值班人靠猜 | 季度演练 |
| 恢复 | 回滚脚本未验证 | 回滚演练 |

行动项必须可验证，否则「已修复」只是口头结论：

| 级别 | 判据 | 时限 | 验证方式 |
| --- | --- | --- | --- |
| P0 | 阻断同类事故复发的必要修复 | 7 天 | 演练或单测通过 |
| P1 | 显著缩短 MTTA / MTTR | 30 天 | 对应指标下降 |
| P2 | 体验、文档、可观测性改进 | 90 天 | 抽检确认 |

每个行动项固定字段：id、描述、级别、owner、due、验证方式、状态、关联事故。没有 owner 或没有验证方式的行动项不进入跟踪列表；连续两次延期的自动升级；月度看板只展示未闭环项，避免复盘文档写完即结束。

---

## 5. 版本与生态

以下基准整理于 2026-11，以各项目官方发布说明为准。

| 组件 | 版本基准（截至 2026-11） | 定位 |
| --- | --- | --- |
| Alertmanager | v0.35.1（2026-11 发布） | 控制面参考实现，协议 Apache-2.0 |
| Prometheus | 3.x 主线 | 规则评估与 TSDB，内置推送 |
| Nightingale | v9.3.x | 组织级告警治理，多数据源与权限 |
| Grafana Alerting | 随 Grafana 主版本 | 与看板一体的统一告警 |
| PagerDuty / Opsgenie | SaaS | 轮值、升级、事件响应与 MTTA 统计 |
| VictoriaMetrics vmalert | 随 VM 主线 | 配置文件或 CRD 形式的评估器 |

生态演进两个方向：统一告警以 Grafana Alerting 或 Nightingale 为单一入口，治理一致但与平台绑定；多套并存由业务线各跑 Prometheus + Alertmanager，中心再用事件总线汇聚，自治与隔离换来规则重复与口径不一。选择取决于组织规模：小团队统一，大组织分层。

---

## 6. 常见坑与最佳实践

按判定 / 收敛 / 通知 / 治理分组，每条给症状、根因、对策。

### 判定

1. for 太短导致抖动：症状是同一服务反复触发与恢复，IM 被刷屏。根因是 for 小于评估周期或只覆盖一次采样。对策是 for 至少覆盖 2 个评估周期，并配 keep_firing_for 做滞后。
2. 查询超时大于评估周期：症状是状态偶发回退、恢复通知错乱。根因是两次评估重叠，慢查询覆盖后写。对策是超时小于周期，同一 fingerprint 串行处理。
3. 查询失败被当成无异常：症状是数据源抖动期间告警沉默。根因是把 err 吞成空结果。对策是保留上一状态并上报判定失败指标。
4. 缺票告警在采集下线时风暴：症状是端点批量失联，告警暴涨。根因是 absent() 对每个消失 series 都成立。对策是按服务或集群聚合，不按实例。
5. 判定器单点：症状是重启后状态归零、漏发恢复。根因是状态只在内存。对策是状态持久化 + 分片独占，见 3.1。

### 收敛

6. label 里塞 trace_id 造成指纹爆炸：症状是告警条数与请求量同阶。根因是高基数字段进入 labels。对策是高基数信息放 annotations。
7. 改 label 导致老告警永不恢复：症状是发版后出现新告警，旧告警一直 firing。根因是 version 这类易变字段进了 labels。对策是易变字段移出身份集合。
8. group_by 过粗导致无关服务被合并：症状是一条通知混着十几个服务的告警，无人认领。根因是分组键缺少 service 或 team。对策是至少包含 alertname 与业务归属维度。
9. group_by 包含 instance 等于没分组：症状是演练后通知数接近告警数。根因是实例标签基数太高。对策是移除实例维度，改用 cluster 与 service。
10. repeat_interval 小于 group_interval：症状是组内每次微调都重发。根因是窗口关系颠倒。对策是 repeat_interval 至少为 group_interval 的数倍。

### 通知

11. 静默过期无人清理：症状是告警消失数周后才发现。根因是维护窗口只创建不删除，createdBy 留空无法追溯。对策是保存 silenceID，结束即 DELETE，定期清点。
12. 抑制关系成环：症状是两条告警互相压制，界面显示都正常。根因是抑制图存在环。对策是沿 equal 标签追溯上游，保持有向无环。
13. 通知重试造成重复电话：症状是同一事件叫醒三次。根因是首次已发送但非 2xx 触发重试。对策是唯一键 fingerprint + state + seq 幂等落库，落库与发送同事务。
14. 恢复消息被抑制：症状是故障结束后仍显示未恢复。根因是恢复告警 labels 与源告警不完全相等，equal 失配。对策是抑制规则显式排除 resolved，或让恢复事件继承相同身份标签。
15. 一次风暴打爆 IM：症状是渠道被限流，后续真实告警全丢。根因是没有接收端与系统级限流。对策是按接收人聚合摘要，渠道并发设上限，记录被限流条数。

### 治理

16. 只告警不自监控：症状是告警系统故障期间无人察觉。根因是通知链路没有独立出口与失败指标。对策是自建成功率、判定延迟、静默泄漏三类告警，走独立通道。
17. 只按原因告警，没有症状告警：症状是 CPU、内存、连接数都正常，用户错误率却在上升，无人知晓。根因是规则绑定内部计数器，把「原因」当成「影响」。对策是按 4.8 建立 SLI 症状告警，原因指标只做看板与容量规划。
18. SLO 窗口太短：症状是每天都因一次短暂抖动被 page，月度预算其实充裕。根因是用 1h 级窗口配 14.4 阈值，阈值与 SLO 周期错配。对策是固定 30 天滚动 SLO，用多窗口（长窗判定、短窗确认）并重算阈值。
19. 恢复不通知：症状是故障早已结束，事件和工单长期挂着。根因是 send_resolved 关闭，或恢复事件被抑制规则误伤。对策是逐接收端开启恢复通知，恢复事件继承与 firing 相同的身份标签。
20. 自动处置没有回滚：症状是脚本执行失败后故障面扩大，比重试前更糟。根因是只写了动作，没有超时、爆炸半径和逆向操作。对策是幂等键、单实例上限、超时自动回滚，新剧本先 dry-run。
21. 标签带业务高基数：症状是告警条数随用户量或订单量线性增长，分组失效。根因是把 user_id、order_id、request_id 放进 labels。对策是这类信息移入 annotations，检索走日志或链路，身份标签只保留低基数维度。

---

## 7. 选型对比

| 方案 | 部署形态 | 规则表达力 | 收敛模型 | 抑制 | 升级 | 生态集成 | 运维成本 | 适用规模 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Alertmanager | 二进制 / 容器，集群 gossip | 依赖 Prometheus 规则，PromQL 强 | group_by + 三窗口 | 原生 inhibit_rules | 无，需外部 on-call | Prometheus 生态最紧 | 低 | 中小到中大规模 |
| Nightingale | 中心 + 边缘，依赖 MySQL / Redis | 多数据源，UI 与 JSON 双形态 | 聚合规则 + 事件管道 | 屏蔽 + 管道 | 无，接 PagerDuty 等 | 国内 IM 与信创友好 | 中 | 中大规模、多团队 |
| Grafana Alerting | Grafana 内置，无额外组件 | 多数据源，查询加表达式 | 通知策略分组 | 无直接对应 | 接 IRM | 与看板一体 | 低 | 已有 Grafana 的团队 |
| 自研判定层 | 服务化，按规则分片 | 完全自定义 | 自行实现 | 自行实现 | 自行实现 | 取决于对接 | 高 | 超大规模或特殊判定 |
| PagerDuty 托管 | SaaS | 不负责判定 | 事件去重 | 事件规则 | 原生轮值与升级 | 广泛 | 低但按量计费 | 需要专业响应流程 |

一句话决策：判定用 Prometheus 或 vmalert，收敛用 Alertmanager，组织治理用 Nightingale 或 Grafana Alerting，响应流程用 PagerDuty；只有判定逻辑无法用现有规则表达时才自研数据面。

何时不该自研：规则能用 PromQL 表达且总量在几百条以内；团队没有专职人力维护状态持久化、HA 与升级链；需求本质是「换个通知渠道」或「按团队分组」，这些是配置问题；还没跑通告警质量治理，自研只会更快产出噪声。

自研门槛不是写出判定函数，而是补齐状态机、幂等、分片与可观测性四件事。缺任何一件，自研系统的告警可信度都低于现成方案。

参考：<https://github.com/prometheus/alertmanager> · <https://prometheus.io/docs/alerting/latest/configuration/> · <https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/> · <https://github.com/ccfos/nightingale> · <https://grafana.com/docs/grafana/latest/alerting/fundamentals/>
