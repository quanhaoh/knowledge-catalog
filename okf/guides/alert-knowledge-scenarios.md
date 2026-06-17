# OKF 告警知识库——三种使用场景

> 本文档描述一个分析多团队告警的 agent 如何利用 OKF 构建持久化的告警知识库，
> 涵盖三种场景：告警类型沉淀、跨团队关联图构建、告警降噪知识积累。
>
> 每场景按"知识库长什么样 → Agent 怎么用 → 团队怎么看"展开。

---

## 场景一：每个告警类型变成一篇 OKF 概念文档

### 动机

告警事件在被处理后，其经验（root cause、排查步骤、关联因素）通常只在聊天记录或 on-call 工程师的记忆中短暂存在。下一次同类告警触发时，这些经验需要被重新发现。

本场景的目标是：**让每个告警类型拥有一个持续累积的概念文档，agent 每次处理告警时先读取历史，再追加新发现。**

### 知识库长什么样

Agent 在共享 git repo 中维护一个 OKF bundle：

```
alert-knowledge/
├── index.md                          ← 自动生成：列出所有团队、告警概览
├── log.md                            ← agent 每次更新都追加记录
├── teams/
│   ├── payment/
│   │   ├── index.md
│   │   ├── payment-timeout.md
│   │   ├── settlement-failed.md
│   │   └── ...
│   ├── order-service/
│   │   ├── index.md
│   │   ├── high-latency.md
│   │   └── db-connection-pool.md
│   ├── checkout/
│   │   ├── index.md
│   │   └── checkout-timeout.md
│   └── infra/
│       ├── index.md
│       ├── disk-usage-warning.md
│       └── certificate-expiry.md
└── cross-cutting/
    ├── index.md
    ├── dependency-chain-failures.md
    └── seasonal-noise-patterns.md
```

每篇告警概念文档的结构：

```
teams/payment/payment-timeout.md
```

```markdown
---
type: Alert Pattern
title: Payment Timeout
description: Payment API 调用超过 3s 的告警，通常与下游银行网关延迟有关。
tags: [team-payment, p99-latency, external-dependency]
severity: warning
first_seen: 2026-03-12T08:15:00Z
last_seen: 2026-06-17T14:32:00Z
total_occurrences: 47
auto_recovery_rate: 0.72
---

# 典型表现

Payment API 在 3s–8s 之间超时，通常自动恢复，偶发级联。

# 已知模式

- **模式 A**（约 60%）：银行网关短暂抖动，2–3 次重试后恢复。无需人工介入。
- **模式 B**（约 25%）：与 order-service 数据库连接池耗尽同时出现，说明订单流量异常。
- **模式 C**（约 15%）：真实问题——银行端证书过期或 routing 配置变更。

# 历史记录

## 2026-06-17

- 触发 3 次，均为模式 A，自动恢复。无需 action。
- 关联：[2026-06-15 订单脉冲 incident](/cross-cutting/incidents/2026-06-15-order-surge.md)

## 2026-06-15

- 触发 2 次，与 db-connection-pool 同时出现（模式 B）。
- 根因：订单量脉冲导致连接池满，payment 积压超时。
- 解决：order-service 扩容后恢复。

# 排查步骤

1. 检查 auto_recovery_rate（> 70% → 大概率模式 A）
2. 查看 order-service 连接池是否告警
3. 如持续，检查银行端证书有效期
4. 升级路径：[Payment on-call runbook](/runbooks/payment-timeout.md)

# 相关资源

- [Grafana: Payment P99 Latency](https://grafana.example.com/d/payment-latency)
- [Runbook](/runbooks/payment-timeout.md)
```

### Agent 怎么用

Agent 收到告警时的核心流程是一个三步循环：**读历史 → 匹配模式 → 追写发现**。

```
on_alert(alert):

    # Step 1: 标准化告警名称 → concept_id
    concept_id = normalize(alert.name)
                 → "teams/payment/payment-timeout"

    # Step 2: 读已有知识
    existing = read_existing_doc(concept_id)

    if existing is None:
        # 首次出现：创建新文档，初始化为 Alert Pattern
        doc = create_initial_doc(alert)
    else:
        # 已有文档：读取已知模式，匹配当前告警
        patterns = existing.body["已知模式"]
        matched = match_pattern(alert, patterns)

    # Step 3: 分析（可结合 LLM 或其他推理）
    root_cause = analyze(alert, history=existing)

    # Step 4: 更新文档
    doc = update_document(existing or doc,
        new_entry = {
            "timestamp": now,
            "pattern": matched.pattern,
            "root_cause": root_cause,
            "auto_recovered": alert.resolved_automatically,
        }
    )
    write_concept_doc(concept_id, doc.frontmatter, doc.body)

    # Step 5: 决策是否 escalation
    if matched in ("模式 C", "新未知模式"):
        escalate_to_oncall(alert, context=doc)
```

关键细节：

- **匹配已知模式**：agent 将当前告警的特征与文档中记录的已知模式做对比（持续时间、恢复方式、同时触发的关联告警），判断属于已知类型还是新模式。新模式会被 agent 提示人工确认。
- **自动恢复率自动调整**：每次自动恢复触发，total_occurrences 和 auto_recovery_rate 自动更新。当 auto_recovery_rate 缓慢升高时，agent 自动降低对此告警的关注度。
- **escalation 决策**：agent 根据匹配到的模式决定行为——模式 A 直接记录后静默关闭；模式 B 建议检查关联服务；模式 C 或未知模式则需要通知 on-call。

### 团队怎么看

团队有三种方式消费这些告警知识：

**方式 A：git clone + 编辑器。** 工程师 `git pull`，在 VS Code 或 Obsidian 中浏览目录树。每篇文档就是一个告警类型的完整档案。git log 清晰显示"上周 agent 记录了一次新模式 C 的 payment timeout"。

**方式 B：viz.html。** `enrichment-agent visualize --bundle ./alert-knowledge` 生成单文件 HTML。打开后看到力导向图——每个节点是一个告警类型，颜色按 type 区分。选中节点，右侧面板展示 frontmatter 数据（total_occurrences、auto_recovery_rate）和渲染后的 markdown body。链接在图中表现为边。搜索框、type 过滤、图布局切换都是即开即用。

**方式 C：CI 周报。** 一个简单的脚本每周日检查 log.md，提取本周新增和更新的告警概念，生成摘要发给值班团队。不需要任何额外的存储或展示系统。

---

## 场景二：多团队告警的关联图自动构建

### 动机

在一次真实故障中，三个不同团队的告警可能是同一起因的不同侧面。但每个团队只看自己的监控面板，告警之间的因果关系被团队的边界切断了。

本场景的目标是：**agent 在分析告警时自动发现并记录跨团队的关联关系，最终形成一张全局的告警关联图。**

### 知识库怎么构建

关联不是由人事后补的，是 agent 在分析过程中**自然写出来的**。

**写 cross-link。** Agent 在处理 payment-timeout 时发现时间窗口与 order-service 的 db-connection-pool 告警重叠，它在 body 中写：

```markdown
# 历史记录

## 2026-06-15

- 触发 2 次，与 [db-connection-pool](/teams/order-service/db-connection-pool.md) 同时出现（模式 B）。
- 根因：订单量脉冲导致连接池满，payment 积压超时。
```

反过来，agent 在更新 db-connection-pool 时也会写：

```markdown
## 2026-06-15

- 触发 1 次，与此时间段的 [payment-timeout](/teams/payment/payment-timeout.md) 和
  [checkout-timeout](/teams/checkout/checkout-timeout.md) 形成级联。
```

这些链接一旦存在，viz.html 渲染时自动将 payment-timeout 节点和 db-connection-pool 节点之间画一条边。

**创建 Incident 聚合概念。** 当 agent 发现三个以上不同团队的告警在重叠时间窗口内同时触发，它创建一个更高层级的 Incident 概念：

```
cross-cutting/
├── index.md
└── incidents/
    ├── index.md
    └── 2026-06-15-order-surge.md
```

```markdown
---
type: Incident
title: 6/15 订单量脉冲级联故障
description: 订单流量异常导致 order-service 连接池耗尽，进而引发 payment 和 checkout 超时。
timestamp: 2026-06-15T10:30:00Z
tags: [incident, cascade, auto-recovered]
---

# 涉事告警

- [payment-timeout](/teams/payment/payment-timeout.md) — 触发 2 次，自动恢复
- [db-connection-pool](/teams/order-service/db-connection-pool.md) — 触发 1 次，自动恢复
- [checkout-timeout](/teams/checkout/checkout-timeout.md) — 触发 1 次，未恢复

# 时间线

- 10:15 — order-service 连接池使用率激增到 95%
- 10:17 — payment timeout 首次触发
- 10:18 — checkout timeout 触发
- 10:22 — order-service 扩容完成
- 10:25 — 所有告警恢复
```

这个 Incident 概念在 viz.html 中成为一个 hub 节点，连接三个不同团队的告警节点。

**跨目录链接不破坏 OKF 的可渲染性。** `[]()` 以 bundle 绝对路径（以 `/` 开头）书写。viz.html 的 `rewriteInternalLinks` 函数在浏览器中将它们转为内联导航；在 VS Code 和 GitHub 中它们是可直接点击的文件链接。

### Agent 怎么用

Agent 在处理告警时，不只分析当前告警自身——它还**遍历关联图**：

```
on_alert(alert):

    # Step 1: 标准处理——读、匹配、写
    concept_id = normalize(alert.name)
    doc = read_existing_doc(concept_id)

    # Step 2: 关联发现
    if doc:
        # 读取 body 中的 cross-link，去读取关联告警的最近状态
        linked_ids = extract_links(doc.body)
        for linked_id in linked_ids:
            linked_doc = read_existing_doc(linked_id)
            if linked_doc and linked_doc.last_seen in recent_window:
                # 发现关联告警也在最近触发——确认关联
                correlation = confirm_correlation(alert, linked_doc)
                if correlation:
                    doc.add_cross_link(linked_id, correlation.type)

    # Step 3: 检查是否有集群触发（3+ 不同团队告警在同一窗口）
    if count_recent_alerts_across_teams(window=30min) >= 3:
        if not matching_incident_exists():
            create_incident_concept(
                title=f"{today} {root_cause_summary}",
                alerts=[concept_id, linked_ids...],
                timeline=build_timeline(),
            )

    # Step 4: 写回
    write_concept_doc(concept_id, doc.frontmatter, doc.body)
```

以上步骤不依赖任何图数据库。agent 通过 `read_existing_doc` 读取关联文档——此函数底层只是 `cat` 一个 markdown 文件并解析 YAML。500 篇概念文档的遍历在毫秒级完成。

### 团队怎么看

还是同一个 viz.html，但这次它呈现的信息维度更多了：

- **跨团队关联可见。** 在图上，payment-timeout 连接到 db-connection-pool，后者连接到 checkout-timeout。图中出现了一个以这些告警为节点的聚类。不需要事先知道"这些告警有关系"——图暴露了这种关系。

- **Incident 作为结构锚点。** Incidents 节点（不同颜色）在图中成为 hub——它连接多个告警节点。新 on-call 的工程师打开 viz.html，选中一个 Incident 节点，右侧面板展示完整时间线：warning → 首次告警 → 级联 → 恢复。五分钟就理解了上周发生了什么。

- **"Cited by" 反向索引。** 选中 payment-timeout 节点，右侧面板底部有一个 "Cited by" 区，列出所有其他引用了此文档的概念。工程师会看到它被 db-connection-pool 以及一个 Incident 引用。这揭示了一个可能被忽略的信息："哦，我们 payment-timeout 原来还跟那个 incident 有关。"

- **搜索。** 在搜索框输入 "order-surge"，直接定位到那次 incident。这是 agent 在一个季度前自动创建的，工程师不需要自己记住时间和关键词。

---

## 场景三：告警降噪的知识沉淀

### 动机

每个 on-call 工程师都有一个心照不宣的经验："那个 disk-usage 告警永远在自动扩容之前触发，从来不用看。"但这份经验是口口相传的，新人不知道，改版时被遗忘。

本场景的目标是：**agent 持续分析告警历史，识别噪音模式，将降噪知识写回知识库。**

### 知识库怎么构建

Bundle 中有一个 `learning/` 目录，agent 每日离线运行时在此写入噪声分析结论。它的内容不是日志，是经过归因分析后的结构化知识：

```
alert-knowledge/
├── learning/
│   ├── index.md                          ← 自动生成，列出所有噪音模式
│   ├── known-false-positives.md          ← 高确信度误报
│   ├── low-signal-patterns.md            ← 常触发但自动恢复，很少需要人工介入
│   ├── seasonal-patterns.md              ← 按时间规律触发的告警
│   ├── auto-recovery-profiles.md         ← 每个告警类型的自动恢复率统计
│   └── suggested-rule-changes.md         ← agent 推荐调整的规则
```

`known-false-positives.md`：

```markdown
---
type: Noise Profile
title: 已知误报告警
description: Agent 识别出的高确信度噪音告警，建议调整阈值或禁用。
tags: [noise-reduction, auto-generated]
last_updated: 2026-06-17T00:00:00Z
---

# 建议禁用的告警

## disk-usage-warning (team: infra)

- 上周触发 23 次，人工确认 0 次
- 原因：阈值设为 80%，但自动扩容在 85% 时触发。此告警永远比扩容早 2 分钟
- 建议：将阈值改为 90%，或直接删除此告警
- 相关概念：[disk-usage-warning](/teams/infra/disk-usage-warning.md)

历史模式：自 3 个月前首次记录以来，此告警共触发 312 次，人工确认次数为 0。
```

`seasonal-patterns.md`：

```markdown
---
type: Noise Profile
title: 周期性噪音模式
description: 按固定时间规律触发的告警。
tags: [noise-reduction, seasonal]
---

## 月初结算 batch (teams: infra, data-engineering)

- 触发时间：每月 1–3 日，CPU / 内存告警集中触发
- 原因：月初结算 batch 作业
- 预计持续：3 天
- 建议：此 3 天自动提高阈值或抑制通知
- 相关概念：[cpu-spike](/teams/infra/cpu-spike.md)、[mem-high](/teams/infra/mem-high.md)

## 每日 ETL batch (team: data-engineering)

- 触发时间：每日 09:00–09:05，CPU 告警固定触发
- 原因：每日 ETL 启动
- 建议：确认此告警是否仍有意义
```

`suggested-rule-changes.md`：

```markdown
---
type: Suggestion
title: Agent 推荐的告警规则变更
description: 基于过去 90 天的告警数据分析，以下规则调整建议可供各团队 review。
tags: [suggestion, auto-generated]
---

# 建议禁用的告警

| 告警 | 团队 | 理由 | 置信度 |
|------|------|------|--------|
| disk-usage-warning | infra | 永远被自动扩容覆盖，0 次人工处理 | 高 |
| batch-cpu-spike | data-engineering | 每周固定触发，从未被确认 | 中 |

# 建议调整阈值的告警

| 告警 | 当前阈值 | 建议值 | 理由 |
|------|----------|--------|------|
| payment-timeout | 3s | 5s | 72% 自动恢复，3s 过于敏感。提高后可减少 60% 触发量，且不会漏过真实问题 |
| cpu-spike | 70% | 85% | 自动扩容在 80% 触发，此告警从未在扩容前被人工处理过 |

# 建议新增的告警

（当前无建议）
```

### Agent 怎么用

Agent 有两个入口使用降噪知识：**在线使用**和**离线归纳**。

**在线使用（收到告警时）：**

```
on_alert(alert):
    concept_id = normalize(alert.name)
    doc = read_existing_doc(concept_id)

    # Step 1: 查降噪知识库
    noise = read_existing_doc("learning/known-false-positives")
    if noise and alert.name in noise.body["建议禁用的告警"]:
        # 被标记为已知误报——不 escalation，只记录
        record_silent(alert, reason="known false positive")
        doc.add_history_entry(now, "known false positive, suppressed")
        write_concept_doc(concept_id, doc.frontmatter, doc.body)
        return  # 直接结束，不通知 on-call

    # Step 2: 查周期模式
    seasonal = read_existing_doc("learning/seasonal-patterns")
    if seasonal:
        match = match_seasonal(alert, seasonal)
        if match:
            # 在 escalation 或记录中标注"此告警符合已知周期模式"
            doc.add_history_entry(now, f"matches seasonal pattern: {match.name}")
            if match.confidence == "high":
                record_silent(alert, reason="seasonal pattern")
                write_concept_doc(...)
                return

    # Step 3: 正常处理
    ...
```

**离线归纳（每日一次）：**

```
maintenance_daily():

    # Step 1: 遍历所有 Alert Pattern 概念
    for each doc in bundle where type == "Alert Pattern":

        # 高自动恢复率 + 零人工介入 → 潜在误报
        if doc.auto_recovery_rate > 0.9 and doc.human_ack_count == 0:
            add_to_false_positive_candidate(doc)

        # 触发时间有规律 → 潜在周期模式
        if detect_seasonal_pattern(doc.history):
            add_to_seasonal_candidate(doc)

        # 自动恢复率缓慢上升 → 建议调阈值
        if trending_up(doc.auto_recovery_rate, window=30days):
            add_to_threshold_suggestion(doc)

    # Step 2: 写 learning/ 文档
    write_concept_doc("learning/known-false-positives", ...)
    write_concept_doc("learning/low-signal-patterns", ...)
    write_concept_doc("learning/seasonal-patterns", ...)
    write_concept_doc("learning/auto-recovery-profiles", ...)
    write_concept_doc("learning/suggested-rule-changes", ...)

    # Step 3: 更新 log.md
    append_log(f"Daily noise analysis: {len(false_positives)} false positives, "
               f"{len(seasonal)} seasonal patterns, "
               f"{len(suggestions)} rule change suggestions")
```

### 团队怎么看

**方式 A：值班工程师每天第一件事看 learning/index.md。** `cat` 或打开浏览器，看到当前被标记为噪音的告警列表。如果看到自己的告警被标记为误报，可以决定要不要采纳 agent 的建议。

**方式 B：PR review。** Agent 对 `learning/` 目录的改动走 PR。Team lead 在 PR diff 中看到："这周 agent 标记了 disk-usage-warning 为高置信度误报，理由是 312 次触发 0 次人工确认。" 同意则 approve，不同意可以在评论区说明原因。Agent 可以在下次离线运行时读取 PR 评论作为反馈信号。

**方式 C：规则变更的决策流程。** `suggested-rule-changes.md` 中的每一条建议，都可以作为讨论的起点。Infra 团队看到 "suggest to disable disk-usage-warning"，内部讨论 5 分钟，确认"我们半年前就想改这个但一直没人动手"，直接在监控系统中修改规则。下次维护运行，agent 检测到告警不再触发，自动更新噪音知识库。

**方式 D：viz.html 中只看降噪相关。** 在 type 下拉菜单中选择 "Noise Profile"，图上只显示 learning/ 下的节点。选中一个，右侧展示具体噪音模式和各篇相关告警链接。工程师可以看到 "disk-usage-warning" 节点在 "Cited by" 中被 `auto-recovery-profiles.md` 引用——agent 给出了数据依据：不是"感觉它在吵"，而是"312 次触发、0 次人工确认、auto_recovery_rate 100%"。

---


---

## 场景四：交接班报告与日报周报

### 动机

告警知识库只按"告警类型"积累是不够的——on-call 交接时，接班工程师需要知道的是"我值班这 8 小时发生了什么"。每次交接打开聊天记录翻找、或者在多个系统间拼凑信息，是知识在组织内丢失的关键环节。

本场景的目标是：**agent 在每个班次或周末结束时自动生成一份结构化的交接报告，作为 bundle 中一个独立的概念文档。报告的结论不是孤立的——它链接到具体的告警文档、Incident 和噪音知识，提供完整的追溯路径。**

### 知识库长什么样

交接报告位于 bundle 的 `shift-reports/` 和 `weekly-reports/` 目录下：

```
alert-knowledge/
├── shift-reports/
│   ├── index.md                            ← 自动生成，按日期列出所有报告
│   ├── 2026-06-17T08-00-00Z.md             ← 早班
│   ├── 2026-06-17T16-00-00Z.md             ← 晚班
│   ├── 2026-06-16T22-00-00Z.md             ← 夜班
│   └── ...
├── weekly-reports/
│   ├── index.md
│   ├── 2026-w24.md                         ← 第 24 周
│   └── ...
├── teams/...
└── learning/...
```

一份早班报告：

```
shift-reports/2026-06-17T08-00-00Z.md
```

```markdown
---
type: Shift Report
title: 2026-06-17 早班交接
description: 早班期间告警活跃度低，payment-timeout 触发一次已知模式 C 需跟踪。
shift: morning
date: 2026-06-17
author: alert-agent
period_start: 2026-06-17T08:00:00Z
period_end: 2026-06-17T16:00:00Z
tags: [shift-handover, report]
---

# 概览

- 触发告警总数：12
- 自动恢复：11（91.7%）
- 人工介入：1
- escalation：0

# 活跃告警

- [payment-timeout](/teams/payment/payment-timeout.md) — 触发 3 次，模式 A 自动恢复 2 次，
  模式 C 人工处理 1 次
- [db-connection-pool](/teams/order-service/db-connection-pool.md) — 触发 1 次，自动恢复
- [disk-usage-warning](/teams/infra/disk-usage-warning.md) — 触发 8 次，已被标记为
  [已知误报](/learning/known-false-positives.md)

# 人工处理事件

## 10:32 payment-timeout（模式 C — 银行证书）

第三次触发未自动恢复，排查发现银行 B 的证书已过期。已通知银行更换，
预计 1 个工作日内生效。期间开启手动重试保护，无客户影响。

# 待办移交

- 银行 B 证书更换预计明天完成，关注明天 payment-timeout 是否复现
- 如复现，联系银行确认生效时间

# 相关报告

- [前一班次：2026-06-16 晚班](/shift-reports/2026-06-16T22-00-00Z.md)
- [本周周报](/weekly-reports/2026-w24.md)
```

一份周报：

```
weekly-reports/2026-w24.md
```

```markdown
---
type: Weekly Report
title: 2026 年第 24 周告警回顾
description: 本周告警总量下降 15%，payment-timeout 和 disk-usage 是两大贡献来源。
week: W24
year: 2026
period_start: 2026-06-08T00:00:00Z
period_end: 2026-06-14T23:59:59Z
author: alert-agent
tags: [weekly-review, report]
---

# 本周概览

- 告警总量：187（较上周 -15%）
- 自动恢复率：78%（较上周 +3%）
- 噪音告警占比：41%
- 人工处理事件：3
- Incidents：1

# 核心趋势

## payment-timeout 触发量上升 +22%

主要增量来自模式 A（银行网关短暂抖动），本月银行端有两起已知故障公告。
暂无需规则调整，但建议关注下月银行端维护期间适当放宽阈值。

相关概念：[payment-timeout](/teams/payment/payment-timeout.md)

## disk-usage-warning 持续为第一大噪音源（63 次，0 次确认）

建议：[infra 团队 review 此告警的必要性](/learning/suggested-rule-changes.md)

# 本周 Incidents

- [6/12 订单脉冲级联](/cross-cutting/incidents/2026-06-12-order-surge.md)
  — payment、order、checkout 三团队告警同时触发，根因为上游促销流量。
  扩容后 12 分钟自愈。

# 规则变更建议总结

来自 [learning/suggested-rule-changes.md](/learning/suggested-rule-changes.md)：

| 告警 | 建议 | 置信度 | 是否已采纳 |
|------|------|--------|-----------|
| disk-usage-warning | 禁用 | 高 | 待 infra review |
| payment-timeout | 阈值 3s → 5s | 中 | 待 payment review |
| batch-cpu-spike | 确认是否需要保留 | 中 | 已确认，暂时保留 |

# 本周期报告

- [2026-w23 周报](/weekly-reports/2026-w23.md)
- [2026-w24 日报索引](/shift-reports/index.md)
```

交接报告中的每一条内容都不是 free-text——它链接到 bundle 中已有的概念文档。Agent 在写报告时不从零生成，而是**遍历过去一个时间窗口内更新过的概念文档，汇总并引用**。

### Agent 怎么用

交接报告的生成是 agent 在线处理告警之外的另一个**定时任务**。它不依赖额外输入——输入已经在 bundle 里。

```
on_shift_end(shift_type):

    # Step 1: 确定时间窗口
    if shift_type == "morning":
        window = 8h ending now
        target = f"shift-reports/{now.ISO8601}.md"
    elif shift_type == "week":
        window = 7d ending now
        target = f"weekly-reports/{now.week_id}.md"

    # Step 2: 从 bundle 中聚合知识（不调用任何外部系统）
    recent_alerts = scan_recently_updated(
        bundle_root="alert-knowledge",
        dirs=["teams/"],
        window=window,
    )
    recent_incidents = scan_recently_created(
        bundle_root="alert-knowledge",
        dirs=["cross-cutting/incidents/"],
        window=window,
    )
    rule_suggestions = read_existing_doc("learning/suggested-rule-changes")

    # Step 3: 分类统计
    stats = compute_statistics(recent_alerts)
    # 自动恢复率、噪音占比、人工介入数、escalation 数

    # Step 4: 撰写报告 body
    report = compose_shift_report(
        stats=stats,
        alerts=recent_alerts,
        incidents=recent_incidents,
        suggestions=rule_suggestions,
        previous_report=get_previous_report(shift_type),
    )

    # Step 5: 写入
    write_concept_doc(target, frontmatter={
        "type": "Shift Report" | "Weekly Report",
        "title": ...,
        "description": stats.summary,
        "period_start": window.start,
        "period_end": window.end,
        "tags": [shift_type, "report"],
    }, body=report)
```

Step 2 的"扫描"不是全文索引——是检查 `teams/` 下各概念文档的 `last_seen` frontmatter 是否落在时间窗口内。这个字段每次 `write_concept_doc` 都会自动更新。Agent 遍历目录时只需解析 frontmatter 的 `last_seen` 值做过滤，不需要打开完整的 body。

### 团队怎么看

**方式 A：接班工程师在前往工位的路上打开 viz.html。** 在同一切面中，搜索框输入 `shift-report`，找到最新的交接报告。节点在图中是一个与告警和 incident 关联的枢纽节点。点击后右侧面板显示：今天有 12 个告警、1 个人工处理事件、证书问题需跟踪。

**方式 B：跨时间维度的追溯。** 如果接班时遇到付款超时告警，但发现这跟昨天人工处理的事件可能是同一个问题——打开昨天的交接报告，顺着"银行 B 证书"这条记录，跳到对应的 `payment-timeout.md` 看详细历史。整个链条都在 viz.html 里，不需要切换到聊天工具。

**方式 C：周报作为向上汇报的输入。** 周五 agent 自动生成的周报，本身是一份结构化的 OKF 文档。工程师可以直接用它作为周报素材，或者检查其中的数据是否准确。报告中的数据不是 agent 独立估算的——每个数字都可以通过文档内部的链接追溯到原始告警记录。

**方式 D：目录本身就是时间索引。** `shift-reports/index.md` 自动列出所有历史报告。要查某一周的情况，打开对应日期的报告，往下翻到"相关报告"区，点进周报——从日到周的时间维度切换不需要切换系统。

---

## 四个场景的关系

这四个场景不是各自独立的方案，它们是同一套 OKF bundle 的不同切面：

```
alert-knowledge/                    ← 同一 repo、同一 bundle
├── teams/*/                        ← 场景一：每个告警类型一篇概念文档
│   └── payment-timeout.md          ← 有历史、有模式、有 cross-link
├── cross-cutting/incidents/        ← 场景二：Incident 聚合多个告警
│   └── 2026-06-15-order-surge.md  ← 链接到 teams/ 下的告警文档
├── learning/                       ← 场景三：降噪知识
│   └── known-false-positives.md    ← 链接到 teams/ 下的告警文档
├── shift-reports/                  ← 场景四：时间窗口的知识摘要
│   └── 2026-06-17T08-00-00Z.md    ← 链接到 teams/、learning/、cross-cutting/
└── weekly-reports/
    └── 2026-w24.md                 ← 更高层的时间维度聚合
          ↑                              ↑
          同一层格式，同一套工具，同一个 viewer
```

- `teams/payment/payment-timeout.md` 通过 `[]()` 链接到 `teams/order-service/db-connection-pool.md`
- `cross-cutting/incidents/2026-06-15-order-surge.md` 通过 `[]()` 链接到以上两者
- `learning/known-false-positives.md` 通过 `[]()` 链接到 `teams/infra/disk-usage-warning.md`
- `shift-reports/2026-06-17T08-00-00Z.md` 通过 `[]()` 链接到活跃告警、incidents、learning
- `weekly-reports/2026-w24.md` 通过 `[]()` 链接到 shift-reports、suggestions、incidents
- viz.html 一次渲染全部文件，自动画出图——你在图中同时看到告警类型、Incident、噪音模式、时间报告四种节点

四类操作的维度不同，但操作的是同一套东西：

| 操作 | 写入位置 | 触发时机 | 聚合维度 |
|---|---|---|---|
| 告警处理 | teams/ | 收到告警时 | 按告警类型 |
| 关联发现 | cross-cutting/incidents/ | 检测到跨团队重叠时 | 按事件 |
| 降噪维护 | learning/ | 每日离线 | 按统计模式 |
| 报告生成 | shift-reports/、weekly-reports/ | 班次/周结束时 | 按时间窗口 |

操作的输入和输出都是同一套格式、同一套工具（`read_existing_doc`、`write_concept_doc`、`regenerate_indexes`），共享同一个 viz.html。告警历史为报告提供素材，噪音知识帮助告警分析降噪，Incident 为周报提供上层事件——四者形成正向循环，而不是各自独立的数据孤岛。
