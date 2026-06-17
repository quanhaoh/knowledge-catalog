# OKF Viewer 架构设计：从全量注入到按需渲染

> 本文档描述 OKF bundle viewer 的两种架构模式：当前的单文件静态渲染方案，
> 以及面向大规模知识库的动态按需渲染方案。后者适用于告警知识库等 bundle 持续增长的使用场景。

---

## 1. 当前架构：静态单文件渲染

### 1.1 构建过程

当前的 viewer 入口是 `generate_visualization()`（`viewer/generator.py`），执行流程：

```
bundle_root  (目录)
    │
    ▼
_walk_concepts()
    ├── 递归遍历 bundle 下所有 .md 文件
    ├── 跳过 index.md
    ├── 用 OKFDocument.parse() 解析 frontmatter + body
    ├── 用正则提取 body 中所有 []() 链接
    └── 返回 list[Concept]
    │
    ▼
_build_graph()
    ├── concepts → nodes（id, label, type, color, size, tags, description）
    ├── links_to  → edges（source, target）
    ├── bodies    → {concept_id: 完整 markdown 正文}
    └── 返回 {nodes, edges, bodies, types, palette}
    │
    ▼
generate_visualization()
    ├── graph = _build_graph(concepts)
    ├── template = viz.html
    ├── 将 CSS、JS 内联到 HTML 中
    ├── 将 graph 序列化为 JSON，注入为 window.BUNDLE
    └── 写出单个 HTML 文件（viz.html）
```

### 1.2 产物的结构

最终的 viz.html 是一个**完全自包含的单文件**：

```
viz.html
├── <style>/*__VIZ_CSS__*/</style>       ← 视图可见
├── <script src="cytoscape.js CDN">      ← 运行时从 CDN 加载
├── <script src="marked.js CDN">         ← 运行时从 CDN 加载
├── <script>
│   window.BUNDLE_NAME = "alert-knowledge"
│   window.BUNDLE = {                    ← 嵌入的完整 bundle 数据
│       nodes: [...],                    ← 所有概念节点
│       edges: [...],                    ← 所有链接关系
│       bodies: {                        ← 所有概念文档的完整 body
│           "teams/payment/payment-timeout": "## 历史记录...全文...",
│           "teams/order-service/db-connection-pool": "全文...",
│           ...                          ← 全部文档的 body
│       },
│       types: ["Alert Pattern", "Incident", ...],
│       palette: {...}
│   }
│ </script>
└── <script>/*__VIZ_JS__*/</script>     ← 交互逻辑
```

### 1.3 适用量级

当前设计适合几十篇文档的知识库。在此量级下，整个 bundle 在构建时序列化为 JSON，运行时一次加载到浏览器，体验简单直接。

### 1.4 局限性

| 问题 | 表现 | 影响 |
|---|---|---|
| 全量数据嵌入 | 所有文档的完整 body 都被编入 HTML | bundle 增长时 HTML 文件线性膨胀（几百篇告警文档可达数 MB） |
| 按需加载缺失 | 用户只查看少数节点，但浏览器加载了全部 | 首屏加载超时或内存占用偏高 |
| 更新不灵活 | 每次 bundle 变化都要重新运行生成命令 | 无法实时反映最新告警记录 |
| 搜索范围受限 | 当前仅搜索 title / id / tags | description、body 无法搜索 |

这些问题在小型知识库（当前 BigQuery 示例 bundle，几十篇文档）中不存在，但在告警知识库场景（持续增长、定期更新、多团队消费）中变得突出。

---

## 2. 演进架构：按需渲染

### 2.1 核心思路

保持 OKF bundle 作为单一的元数据来源，不修改格式，不修改 agent 行为。只在消费端将渲染策略从**构建时全量注入**改为**运行时按需加载**。

变化发生在 viewer 端，不改变：

- OKF 格式层（SPEC.md）
- Bundle 目录结构
- Agent 的 `write_concept_doc` 行为
- Cross-link 语法和语义

### 2.2 总体架构

```
┌─────────────────────────────────────────────────┐
│                  前端（浏览器）                    │
│                                                  │
│  ┌─────────┐   ┌──────────┐   ┌──────────────┐  │
│  │ 图渲染   │   │ 搜索/过滤 │   │ 详情面板     │  │
│  │(cytoscape│   │(浏览器端) │   │(marked.js)  │  │
│  └────┬────┘   └─────┬────┘   └──────┬───────┘  │
│       │              │               │           │
│       └──────────────┼───────────────┘           │
│                      │ fetch /api/...            │
│                      ▼                           │
└──────────────────────┼───────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              轻量 API / 静态文件服务               │
│                                                  │
│  /api/graph      → 返回 nodes/edges/types        │
│  /api/concepts   → 支持 ?q=、?type=、?tag=       │
│  /api/concepts/:id → 单篇完整文档                 │
│                                                  │
│  或直接 serve 静态文件：                            │
│  /index.json     → 轻量元数据索引                  │
│  /teams/...md    → 单篇 markdown                  │
└──────────────────────┼───────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│               Backend（可选）                      │
│                                                  │
│  bundle_reader = _walk_concepts(bundle_root)     │
│  + build_graph()                                 │
│  + cache layer                                   │
│                                                  │
│  或者无后端：静态文件服务器 serve bundle 目录          │
└─────────────────────────────────────────────────┘
```

### 2.3 方案 A：静态文件模式（推荐起步）

不需要 API 服务。在 bundle 的基础上增加一个构建产物 `index.json`，由静态文件服务器统一 serve。

**目录结构：**

```
serve_root/
├── index.json                           ← 轻量元数据索引（~50-100 KB）
├── index.html                           ← 前端页面
├── teams/
│   ├── index.md
│   └── payment/
│       ├── index.md
│       └── payment-timeout.md           ← 单篇文档，按需 fetch
├── shift-reports/
│   ├── index.md
│   └── 2026-06-17T08-00-00Z.md
└── learning/
    └── known-false-positives.md
```

**`index.json` 的结构（由类似 `_build_graph` 的工具生成）：**

```json
{
  "nodes": [
    {
      "id": "teams/payment/payment-timeout",
      "type": "Alert Pattern",
      "title": "Payment Timeout",
      "description": "Payment API 调用超过 3s 的告警...",
      "tags": ["team-payment", "latency"],
      "color": "#3b82f6",
      "size": 42,
      "last_seen": "2026-06-17T14:32:00Z"
    }
  ],
  "edges": [
    { "source": "teams/payment/payment-timeout", "target": "teams/order-service/db-connection-pool" }
  ],
  "types": ["Alert Pattern", "Incident", "Shift Report", "Noise Profile"],
  "palette": {
    "Alert Pattern": "#3b82f6",
    "Incident": "#ef4444",
    "Shift Report": "#10b981",
    "Noise Profile": "#94a3b8"
  }
}
```

每个节点约 200-300 字节，不含 body。500 个节点 + 400 条边约 **100 KB**。

**前端的加载流程：**

```
1. 页面初始化
   fetch("/index.json")
   → 拿到 nodes/edges/types
   → 渲染力导向图
   → 搜索框、type 过滤全部在浏览器内存中完成
   （此时不加载任何正文）

2. 用户点击节点
   fetch("/teams/payment/payment-timeout.md")
   → 返回纯 Markdown
   → 用 marked.js 渲染到右侧详情面板
   → 解析 []() 链接，rewrite 为内联导航

3. 用户搜索
   在已加载的 index.json 节点中做 includes 匹配
   title / id / tags / description（全部在索引中）
   → 不产生后端请求

4. 用户切换 type 过滤
   同 3，浏览器端操作
```

**这个方案的好处：**

- 不需要写任何后端代码——nginx、GitHub Pages、Cloud Storage 都能 serve
- 首屏数据量从几 MB 降到 ~100 KB
- 每次页面刷新看到的都是最新数据（只要 `index.json` 随 bundle 更新）
- bundle 的增长不增加首屏加载开销

**`index.json` 的生成：**

在 CI/CD 或 bundle 维护流程中加入一步：

```bash
# 每次 bundle 更新后运行
python -m enrichment_agent build-index --bundle ./alert-knowledge

# 或者作为 regenerate_indexes 的一部分
# 写入 alert-knowledge/index.json
```

这个工具的核心代码就是现有 viewer generator 的前半段——`_walk_concepts` + `_build_graph`，最后输出 JSON 而不是 HTML：

```python
def build_graph_index(bundle_root: Path) -> dict:
    concepts = _walk_concepts(bundle_root)
    graph = _build_graph(concepts)
    # 不包含 bodies，节点去掉 body 相关字段
    return {"nodes": graph["nodes"], "edges": graph["edges"], "types": graph["types"], "palette": graph["palette"]}
```

### 2.4 方案 B：轻量 API 模式（进阶）

当需要更强的查询能力（全文搜索、时间范围过滤、跨节点聚合）时，加一个极轻的 API 服务。

**API 设计：**

```
GET /api/graph
    返回：nodes + edges + types（同 index.json）

GET /api/concepts
    参数：?q=payment     ← title、description、tags 模糊匹配
          ?type=Alert    ← 按 type 前缀过滤
          ?tag=latency   ← 按标签过滤
          ?window_start=2026-06-01&window_end=2026-06-17  ← 按 last_seen 时间范围
    返回：匹配的概念列表（含 frontmatter，不含 body）

GET /api/concepts/:id
    返回：单篇概念的完整 frontmatter + body

GET /api/edges
    参数：?source=teams/payment/payment-timeout
          ?target=teams/order-service/db-connection-pool
    返回：匹配的边列表
```

**实现核心：**

```python
# api.py
from pathlib import Path
from enrichment_agent.viewer.generator import _walk_concepts, _build_graph

bundle_root = Path(os.environ["BUNDLE_ROOT"])
concepts = _walk_concepts(bundle_root)
graph = _build_graph(concepts)
# graph 中包含 nodes, edges, bodies, types, palette
# 可作为 in-memory cache 使用
```

这个服务的代码量 **50 行以内**（FastAPI + 现有的 `_walk_concepts` / `_build_graph`）。

因为没有数据库、没有 ORM、没有 migration——你的"数据库"是一个在 git 中的目录，API 服务只是在每次启动时把它扫描到内存。

**对比方案 A：**

| | 方案 A：静态 index.json | 方案 B：API 服务 |
|---|---|---|
| 部署 | 任何静态文件服务器 | Python 进程或容器 |
| 单篇文档获取 | `fetch /teams/payment/payment-timeout.md` | `GET /api/concepts/:id` |
| 搜索能力 | 仅 title / id / tags / description | 同上 + 可扩展到全文搜索 |
| 时间范围过滤 | 客户端过滤 | 服务端过滤，只返回命中数据 |
| 实时性 | 每次 bundle 更新后重新生成 index.json | 每次请求实时读取或访问缓存 |
| 并发 | 无状态，随便扩 | 无状态，随便扩 |

### 2.5 前端实现示意

两种方案共享同一个前端 `index.html`，只是数据来源不同：

```javascript
// 方案 A：从静态文件获取
async function initGraph() {
    const res = await fetch("/index.json");
    const data = await res.json();
    renderGraph(data);
}

// 方案 B：从 API 获取
async function initGraph() {
    const res = await fetch("/api/graph");
    const data = await res.json();
    renderGraph(data);
}

async function showDetail(conceptId) {
    // 方案 A
    const res = await fetch(`/${conceptId}.md`);
    // 方案 B
    const res = await fetch(`/api/concepts/${conceptId}`);
    const doc = await (方案A ? res.text() : res.json());
    renderDetail(doc);
}
```

实际的 `index.html` 可以设计为同时支持两种模式——通过启动时的一个配置变量来决定请求路径的格式。

---

## 3. 与现有架构的兼容性

两版 viewer 可以共存，不需要迁移：

```
alert-knowledge/
├── viz.html                   ← 旧版：单文件全量渲染（仍可用）
├── index.json                 ← 新版：轻量索引（用于动态渲染）
├── index.html                 ← 新版：前端入口
├── teams/
│   └── payment/
│       └── payment-timeout.md
└── ...
```

- 不打开 viz.html 的用户不受影响
- 使用新版 viewer 的用户也不需要改动 bundle 结构
- Agent 照常写 `write_concept_doc`，不需要知道 consumer 是哪个 viewer
- 旧版 viz.html 和新版 index.json 可以由同一个构建脚本同时产出

---

## 4. 演进路线

```
阶段 1（现在）        阶段 2（推荐）           阶段 3（可选）
┌─────────────┐      ┌──────────────┐        ┌──────────────┐
│ viz.html    │      │ index.json   │        │ API 服务     │
│ 自包含单文件 │ ──▶  │ + index.html │  ──▶   │ + 前端       │
│ 全量数据嵌入 │      │ 按需 fetch    │        │ 全文搜索     │
│ 数十篇 scale│      │ 数百篇 scale  │        │ 数千篇 scale │
└─────────────┘      └──────────────┘        └──────────────┘
                           │                        │
                           │                        │
                    ┌──────┴──────┐         ┌──────┴──────┐
                    │ 无需后端    │         │ 50行服务端  │
                    │ 任何静态FS  │         │ 无需数据库  │
                    └─────────────┘         └─────────────┘
```

阶段 2 是推荐的起步点——它解决了告警场景的核心限制（数据体积、按需加载、搜索覆盖面），同时不需要引入后端依赖。如果未来需要跨文档全文搜索或更复杂的聚合查询，阶段 3 的 API 服务可以在同一套 bundle 上无缝叠加。
