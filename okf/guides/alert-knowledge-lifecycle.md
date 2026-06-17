# OKF 告警知识库生命周期管理指南

> 讨论背景：一个分析多团队告警的 agent，在将告警模式沉淀为 OKF 概念文档时，
> 如何应对文档自然膨胀、跨团队关联、自动化归档/拆分等生命周期问题。

---

## 1. 问题描述

一个告警分析 agent 监控"非常多团队"的告警。典型的组织方式是：

- 每个告警面板（latency-monitor）监控多个依赖方（payment-api、order-api、fulfillment-api……）
- 同一面板下、同一依赖方在不同时间触发的告警可能有完全不同的根因
- 每个告警类型的历史信息（root cause、排查步骤、关联告警、自动恢复率）需要被持久化

自然产生的问题是：

- **一篇文档对应一个面板** → body 随依赖方增多而膨胀
- **一篇文档只持续增补** → 半年后 body 上万行
- **不同团队的告警相互关联** → 关联信息散落在各自的文档里，难以形成全局图
- **告警噪音需要被识别和归档** → 没有地方沉淀"这个告警已经没用了"的知识

---

## 2. 分层设计：格式 vs 行为

OKF 对"文档膨胀"和"生命周期"问题不作标准化的规定，这是刻意的分层设计。

| 层 | 职责 | 定义位置 | 对"膨胀"的回应 |
|---|---|---|---|
| OKF 格式层 | 什么是合法的概念文档 | SPEC.md | "你想怎么拆都合法——目录、链接、index 都早已支持" |
| Agent 行为层 | 什么时候拆、归档、compact | prompt 指令 + 代码 | "你在 prompt 里定义策略，在工具层实现它" |

两者的关系是：**格式层确保拆完依然是合法可消费的 bundle；行为层决定"拆不拆、怎么拆"。**

### 2.1 格式层已提供的原语

现有的 `enrichment_agent` 提供了以下能力（不论使用者是谁）：

- `OKFDocument.parse()` / `.serialize()` — 读写单篇概念文档
- `read_existing_doc(concept_id)` — 在操作前获知是否有存量文档
- `write_concept_doc(concept_id, frontmatter, body)` — 写入（含 schema 保留、citations 保护等约束）
- `concept_id_to_path()` / `path_to_concept_id()` — 概念 ID 与文件路径的可靠映射
- `regenerate_indexes(bundle_root)` — 遍历 bundle，自动生成所有 index.md
- `generate_visualization(bundle_root, out_path)` — 渲染交互式图，自动解析 markdown 链接为边

这些原语不决定"何时拆分文档"——但它们是任何维护操作（拆分、合并、归档、compact）的构建块。

### 2.2 行为层需要自己决定什么

以告警场景为例，以下策略不在 OKF spec 中，应定义在 agent 的 prompt 或配置层：

- **拆分阈值**：body 超过 30KB，或 history 条目超过 50 条时触发拆分
- **归档条件**：last_seen 超过 90 天且 total_occurrences < 3 时归档
- **关联发现**：时间窗口重叠的告警，在各自 body 中添加 cross-link
- **Incident 聚合**：同时触发 >= 3 个不同团队的告警时，创建 Incident 概念

---

## 3. 避免膨胀的结构模式

以下四种模式可以单独或组合使用，均不违反 OKF conformance。

### 3.1 目录展开（推荐）

将一个面板从一篇文档展开为一个子目录，每个依赖方作为独立的子概念。

```
# Before: 一篇文档承载所有依赖方
panels/latency-monitor.md       ← 随时间膨胀

# After: 面板变成目录
panels/latency-monitor/
├── index.md                    ← 自动生成；列出下方所有子概念
├── overview.md                 ← type: Alert Panel, 面板级元数据
└── dependencies/
    ├── index.md
    ├── payment-api.md          ← type: Dependency Alert, 只记 payment-api 的记录
    ├── order-api.md
    └── fulfillment-api.md
```

目录结构由 agent 在运行中创建，OKF 格式层不作任何限制。viz.html 递归遍历所有 `.md` 文件，不会漏掉子目录的内容。

### 3.2 链接替代复制

聚合文档（overview、incidents）不需复制子概念的完整内容。

`overview.md` 只做索引和聚合分析：

```markdown
---
type: Alert Panel
title: P99 Latency Monitor
description: 统一监控 7 个下游依赖的 P99 延迟。
---

# 依赖方

- [payment-api](dependencies/payment-api.md) — 上月 12 次，auto-recovery 72%
- [order-api](dependencies/order-api.md) — 上月 3 次
- [fulfillment-api](dependencies/fulfillment-api.md) — 上月 0 次

# 聚合模式

- 单个依赖方抖动 → 重试后自愈
- 多个依赖方同时告警 → 检查 incidents/
```

viz.html 遇到 `[]()` 链接自动画成图边；overview 节点在图中成为连接到多个依赖方节点的中心。

### 3.3 Index + 渐进式披露

当子概念数量很大（几十个依赖方），index.md 的作用体现出来。

```
panels/latency-monitor/dependencies/
├── index.md          ← "包含 47 个依赖方 |
│                       最近 7 天活跃的：
│                       payment-api, order-api, fulfillment-api, ..."
├── payment-api.md
├── order-api.md
├── ...
└── archives/         ← 长期不活跃的依赖方移入
    ├── index.md
    └── old-dep-name.md
```

Agent 在浏览时只读 index.md 做导航决策，不把全部 47 个子概念加载进 context。OKF 的 index.md 格式为这种渐进式加载提供了原生支持。

### 3.4 事件级粒度（进阶）

适合"同一个依赖方不同次触发根因差异很大"的场景——将每次告警事件作为独立概念。

```
occurrences/
├── index.md
├── 2026-06-17T10-15-00Z.md
├── 2026-06-17T10-22-00Z.md
└── ...
```

每篇 event 文档通过 frontmatter 标签（panel、dependency、root_cause_type、auto_recovered）区分。Agent 查询时按标签过滤，而非遍历目录。

通常与 3.1 或 3.2 组合使用：有高层的聚合概念（依赖方、面板）作为导航入口，同时又有事件级数据供 agent 做统计分析和模式发现。

---

## 4. Agent 驱动的维护模式

### 4.1 维护工具

在 agent 的工具集中，增加一个专用的维护工具（类似现有的 `write_concept_doc`）：

```python
def compact_concept(
    concept_id: str,
    *,
    strategy: str = "by_subfield",
    subfield_key: str = "",
    max_body_bytes: int = 30000,
) -> dict:
    """将一篇膨胀的概念文档拆分为子目录结构。

    Args:
        concept_id: 要拆分的概念 ID，如 "panels/latency-monitor"
        strategy: 
            - "by_subfield": 按 frontmatter 或 body 中某字段分组（如 dependency_name）
            - "by_date": 按时间线归档，旧记录移入 archives/
            - "by_tag": 按 frontmatter tags 分组
        subfield_key: strategy="by_subfield" 时生效，指定分组依据

    Returns:
        {"status": "ok"|"skipped"|"error", "created": int, "archived": int}
    
    操作：
    1. 读取原文档的 body，解析历史记录
    2. 按子字段分组（如：按 dependency_name 将 history 条目分配到各依赖方）
    3. 为每组创建一个子概念文档
    4. 创建或更新 overview.md（面板级元数据 + 链接索引）
    5. 原文档原地替换为 overview，不在根 level 保留重复内容
    6. 更新 log.md
    7. 调用 regenerate_indexes()
    """
```

此工具不侵入 OKF 格式层——它只是 `read_existing_doc` + `write_concept_doc` × N + `regenerate_indexes` 的组合。

### 4.2 Agent prompt 中的维护策略

Agent 的 instruction prompt 应包含一段维护策略：

```
## 知识库维护

在每日离线运行结束时，执行以下维护检查：

1. **拆分检查**：遍历 type 为 "Alert Pattern" 或 "Dependency Alert" 的概念文档。
   - 如果 body 超过 30KB，或 entries 超过 50 条
   - 调用 compact_concept(strategy="by_subfield", subfield_key="dependency_name")

2. **归档检查**：遍历所有 type 为 "Dependency Alert" 的概念文档。
   - 如果 last_seen 大于 90 天前且 total_occurrences < 3
   - 将文档移入 archives/ 子目录
   - 在父级 index.md 中添加 "已归档" 标注

3. **关联发现**：对过去 24 小时更新的概念文档：
   - 检查触发时间窗口重叠的其他概念
   - 如果在重叠窗口内 >= 3 个不同团队的告警同时触发
   - 创建一个 type 为 "Incident" 的聚合概念，链接所有相关告警

4. **索引重建**：调用 regenerate_indexes()

5. **日志更新**：在 log.md 追加本次维护摘要
```

### 4.3 Agent 操作的端到端流程

```
收到告警事件
    │
    ├─→ 标准化为 concept_id（如 "teams/payment/payment-timeout"）
    │
    ├─→ read_existing_doc() → 获取历史
    │       │   ├ null → 首次创建
    │       │   └ doc  → 匹配已知模式，追加新条目
    │
    ├─→ 分析当前告警上下文 → 发现与其他团队告警时间重叠
    │   └─→ 在本次 body 中添加 cross-link
    │       （如 "关联：db-connection-pool 此时间点同时触发"）
    │
    ├─→ write_concept_doc() → 写入更新

    ↓ 一天多次后

每日离线维护
    │
    ├─→ 遍历 bundle，检查 body 大小 / 条目数
    │   └─→ compact_concept("teams/payment") → 展开为 teams/payment/<子概念>/
    │
    ├─→ 检查 last_seen / 活跃度
    │   └─→ 归档长期不活跃的告警
    │
    ├─→ 检查跨团队告警的时间重叠
    │   └─→ 创建 Incident 概念文档
    │
    ├─→ regenerate_indexes()
    ├─→ 更新 log.md
    └─→ 结束
```

---

## 5. 三个场景的完整画面

### 场景 1：每个告警或事件类型变成一篇 OKF 概念文档

**构造方式：** agent 每次收到告警时调用 `write_concept_doc`。初始时每个告警类型是根 level 的一篇文档。当单篇文档膨胀到阈值（如 50 条历史记录或 30KB），agent 调用 `compact_concept(strategy="by_subfield")` 将其展开为子目录结构。展开后保持不变的是跨文档链接和 index.md 导航——消费侧无感。

**Agent 使用方式：**

```
收到 payment-timeout 告警
1. read_existing_doc("teams/payment/payment-timeout")
2. 匹配已知模式（模式 A：银行网关抖动 → 重试恢复）
3. 追加新历史记录
4. write_concept_doc(...)
```

重复 47 次后 body 接近阈值。

```
第 48 次收到 payment API 告警时（离线维护阶段）：
1. 检测到 body 超过 30KB
2. 解析历史记录，按 dependency 字段分组：
   - 银行 A 证书过期 → 12 条
   - 银行 B 网关抖动 → 20 条
   - 银行 C 路由变更 → 15 条
3. 写出 3 篇子概念文档
4. overview.md 链接到所有子概念
5. 原文档原地替换为 overview.md
```

**团队查看方式：**
- 工程师在 VS Code 中看到的是一棵经过良好组织的目录树，而非一篇上万行的 markdown
- viz.html 图上的节点数变多，但通过 type 过滤可以只看 "Dependency Alert"
- 索引自动更新，不会出现断链

### 场景 2：多团队告警的关联图自动构建

**构造方式：** agent 在写文档时，通过 markdown 链接表达关联关系。`[]()` 链接即构成图边。viz.html 自动提取这些边，无需额外配置。此外，agent 可以创建 type 为 "Incident" 的聚合节点，将多个告警链接到一起。

**Agent 使用方式：**

```
分析 payment-timeout 时发现 order-service 同时触发 db-connection-pool 告警：
1. read_existing_doc("teams/payment/payment-timeout")
2. 在 body 中添加：
   "关联告警：[order-service 数据库连接池耗尽](/teams/order-service/db-connection-pool.md)"
3. write_concept_doc(...)

同时，由于 3+ 团队告警同时触发：
1. 创建一个 Incident 概念：
   incidents/2026-06-15-order-surge.md
2. 引用所有涉事告警文档
3. 在 log.md 追加记录
```

**团队查看方式：**
- viz.html 上能看到 payment-timeout 节点连着 db-connection-pool 节点
- incidents 节点成为 hub node，把多个游离的告警节点串成 cluster
- 选中 incident，右侧面板显示时间线和根因
- "Cited by" 区显示哪些文档引用过这个告警

### 场景 3：告警降噪的知识沉淀

**构造方式：** bundle 中有一个 `learning/` 目录，agent 每日离线运行时在此写入噪声分析。

```
alert-knowledge/
├── learning/
│   ├── index.md
│   ├── known-false-positives.md    ← 高确信度误报，可直接禁用的告警
│   ├── seasonal-patterns.md         ← 周期性噪声（每日 batch、月初结算）
│   ├── auto-recovery-profiles.md    ← 自动恢复率 > 90% 的告警统计
│   └── suggested-rule-changes.md    ← agent 建议的规则调整
```

**Agent 使用方式：**

```
每日离线运行：
1. 遍历 type 为 "Dependency Alert" 的概念
2. 对每篇文档读取 auto_recovery_rate、total_occurrences、first_seen、last_seen
3. 按规则分类：
   - auto_recovery_rate > 0.9 且 0 次人工介入 → known-false-positives
   - 触发时间固定在每天/每周特定时段 → seasonal-patterns
4. write_concept_doc("learning/known-false-positives", ...)
5. 在 suggested-rule-changes.md 写入具体的规则调整建议

在线处理告警时：
1. 收到告警，标准化 concept_id
2. 先读取 learning/known-false-positives.md
3. 如果当前告警被标记为误报 → 不 escalation，只追加一条"符合已知误报模式"
4. 否则正常分析、写文档
```

**团队查看方式：**
- on-call 工程师每天第一件事看 `learning/index.md` 了解当前噪音概况
- viz.html 中 type 过滤选择 "Noise Profile"，只显示降噪相关节点
- agent 的降噪建议通过 PR 提交，team lead review 后 merge，走现有 git 工作流
- 误报标记可以被人工修正——agent 的结论不是权威，是建议

---

## 6. 总结

| 问题 | OKF 的回应 | 实际做法 |
|---|---|---|
| 单篇文档膨胀 | 不禁止，但提供目录展开原语 | Agent 在 body 超过阈值时自动展开为子目录，同时保证 index 和跨文档链接不丢失 |
| 拆分的规则是什么 | 不定义 | 你在 prompt 里写：30KB 或 50 entries 触发拆分 |
| 归档怎么处理 | 目录 + index.md 原生支持"不删除但不可见" | Agent 检查 last_seen，长期不活跃的移入 archives/，index 标注"已归档" |
| 谁来做这些事 | 不负责 | 你给 agent 加一个 compact_concept 工具 + 一段维护策略 prompt |
| 关联关系怎么维护 | `[]()` 链接即关系，viz.html 自动画图 | Agent 在分析中发现重叠时自动写 cross-link，创建 Incident 概念 |
| 团队怎么看到这些变化 | 已有 viz.html + git diff + index.md | 零额外基础设施——viz.html 单文件、git diff 走代码 review、index.md 随时更新 |

核心观点：**OKF 不帮你做维护决策，但让你做了决策之后不需要修 parser、改 viewer、更新 CI 配置。**
