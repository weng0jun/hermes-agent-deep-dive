# 5.3 跨会话召回 -- Cross-Session Recall

> Agent 的短期记忆靠上下文窗口，长期记忆靠 MEMORY.md，但**中期记忆**呢？上周的调试过程、三天前的架构讨论、昨天的部署步骤 -- 这些太琐碎不值得写入 MEMORY.md，但 Agent 需要在用户说"上次我们怎么做的"时精准召回。session_search 工具填补了这个空白。

## 目录

1. [总体架构](#总体架构)
2. [文件索引](#文件索引)
3. [session_search 工具](#session_search-工具)
4. [FTS5 搜索引擎](#fts5-搜索引擎)
5. [LLM 摘要管线](#llm-摘要管线)
6. [Insights 分析引擎](#insights-分析引擎)
7. [上下文引用系统](#上下文引用系统)
8. [设计洞察](#设计洞察)
9. [导航](#导航)

---

## 总体架构

```mermaid
graph TB
    subgraph UserTrigger["用户触发"]
        U1["'remember when we...'"]
        U2["'what did we do about X?'"]
        U3["'last time we...'"]
        U4["(no query -- browse recent)"]
    end

    subgraph SessionSearch["session_search 工具"]
        MODE{"query<br/>provided?"}
        RECENT["_list_recent_sessions()<br/>metadata only, no LLM"]
        SEARCH["FTS5 search<br/>db.search_messages()"]
        RESOLVE["_resolve_to_parent()<br/>delegation chain"]
        DEDUP["Dedup by<br/>root session_id"]
    end

    subgraph Summarization["并行 LLM 摘要"]
        FORMAT["_format_conversation()"]
        TRUNC["_truncate_around_matches()"]
        SUM1["_summarize_session() #1"]
        SUM2["_summarize_session() #2"]
        SUM3["_summarize_session() #3"]
    end

    subgraph Output["输出"]
        JSON["JSON response<br/>per-session summaries"]
    end

    U1 --> MODE
    U2 --> MODE
    U3 --> MODE
    U4 --> MODE
    MODE -->|no query| RECENT
    MODE -->|has query| SEARCH
    SEARCH --> RESOLVE
    RESOLVE --> DEDUP
    DEDUP --> FORMAT
    FORMAT --> TRUNC
    TRUNC --> SUM1
    TRUNC --> SUM2
    TRUNC --> SUM3
    SUM1 --> JSON
    SUM2 --> JSON
    SUM3 --> JSON
    RECENT --> JSON

    style SessionSearch fill:#e8f4fd,stroke:#2196f3
    style Summarization fill:#fff3e0,stroke:#ff9800
```

---

## 文件索引

| 文件 | 类/函数 | 职责 |
|------|---------|------|
| `tools/session_search_tool.py` | `session_search()` | 工具入口，协调搜索和摘要 |
| `tools/session_search_tool.py:175` | `_summarize_session()` | 单会话 LLM 摘要 |
| `tools/session_search_tool.py:90` | `_truncate_around_matches()` | 匹配位置感知截断 |
| `tools/session_search_tool.py:56` | `_format_conversation()` | 对话格式化 |
| `tools/session_search_tool.py:245` | `_list_recent_sessions()` | 最近会话元数据浏览 |
| `agent/insights.py:93` | `InsightsEngine` | 使用洞察分析 |
| `agent/context_references.py` | `preprocess_context_references()` | @file/@url/@diff 上下文引用 |

---

## session_search 工具

### 双模式设计

`session_search`（`session_search_tool.py:297-481`）有两种模式：

| 模式 | 触发条件 | LLM 调用 | 返回内容 |
|------|---------|---------|---------|
| **Recent** | `query` 为空 | 无 | 最近会话的标题、预览、时间戳 |
| **Search** | `query` 非空 | 每个匹配会话 1 次 | FTS5 匹配会话的 LLM 摘要 |

Recent 模式（`session_search_tool.py:317-318`）是零成本的浏览入口，适合"我们最近在做什么"的场景。Search 模式则调用辅助 LLM 生成聚焦摘要。

### Schema 中的主动使用引导

`SESSION_SEARCH_SCHEMA["description"]`（`session_search_tool.py:492-516`）包含了丰富的触发条件引导：

```
USE THIS PROACTIVELY when:
- The user says 'we did this before', 'remember when', 'last time'
- The user asks about a topic you worked on before
- The user references a project, person, or concept that seems familiar
- You want to check if you've solved a similar problem before
```

关键设计：搜索语法建议使用 `OR` 而非默认的 `AND`，因为 FTS5 默认 `AND` 会漏掉只提及部分关键词的会话。

### 当前会话排除

`session_search_tool.py:373-389` 将当前会话及其整个 lineage（父子链）排除在搜索结果之外。`_resolve_to_parent()` 沿 `parent_session_id` 链向上遍历，找到根会话 ID，确保通过委托（delegation）产生的子会话也被正确排除。

隐藏会话源 `_HIDDEN_SESSION_SOURCES = ("tool",)`（`session_search_tool.py:242`）过滤掉第三方集成产生的会话。

---

## FTS5 搜索引擎

搜索基于 SQLite FTS5 全文索引（由 `hermes_state.py` 管理，本节聚焦使用端）。

### 搜索流程

```
# session_search_tool.py:329-336
raw_results = db.search_messages(
    query=query,
    role_filter=role_list,
    exclude_sources=list(_HIDDEN_SESSION_SOURCES),
    limit=50,          # 取 50 条匹配以找足够多的唯一会话
    offset=0,
)
```

1. FTS5 返回按相关度排序的消息列表（最多 50 条）
2. 通过 `_resolve_to_parent()` 将子会话解析到根会话
3. 按根会话 ID 去重，取前 `limit`（默认 3，最多 5）个唯一会话
4. 加载每个会话的完整对话，格式化后截断

### 搜索语法

| 语法 | 示例 | 说明 |
|------|------|------|
| OR | `docker OR kubernetes` | 广泛召回（推荐） |
| AND (默认) | `docker kubernetes` | 严格匹配 |
| 精确短语 | `"docker networking"` | 精确匹配 |
| NOT | `python NOT java` | 排除 |
| 前缀 | `deploy*` | 前缀匹配 |

---

## LLM 摘要管线

### 对话格式化

`_format_conversation()`（`session_search_tool.py:56-87`）将数据库中的消息列表转换为可读文本：

- `USER`/`ASSISTANT` 标签
- 工具调用显示调用名称列表：`[Called: bash, read_file]`
- 工具输出截断到 500 字符（前 250 + 后 250）

### 匹配位置感知截断

`_truncate_around_matches()`（`session_search_tool.py:90-172`）是一个精巧的窗口选择算法：

```mermaid
graph LR
    subgraph Strategy["截断策略优先级"]
        S1["1. 完整短语匹配"]
        S2["2. 所有词项共现<br/>(200字符窗口内)"]
        S3["3. 单个词项位置"]
        S4["4. 回退: 从头截取"]
    end

    subgraph Window["窗口选择"]
        POS["候选位置列表"]
        WIN["选择覆盖最多<br/>匹配位置的窗口"]
        BIAS["偏移: 25% before<br/>75% after"]
    end

    S1 --> POS
    S2 --> POS
    S3 --> POS
    POS --> WIN
    WIN --> BIAS

    style Strategy fill:#e8f4fd,stroke:#2196f3
    style Window fill:#e8f5e9,stroke:#4caf50
```

算法步骤：

1. **完整短语搜索** -- 在全文中找 query 的精确出现位置
2. **共现搜索** -- 如果没有精确匹配，找所有 query 词项在 200 字符内共现的位置
3. **单词搜索** -- 最后回退到单个词项的位置
4. **窗口选择** -- 遍历所有候选位置，选择 `MAX_SESSION_CHARS`（100,000 字符）窗口覆盖最多匹配位置的起点

窗口偏移（`session_search_tool.py:157`）：25% 在匹配之前，75% 在匹配之后。因为匹配位置之后的上下文（解决方案、结果）通常比之前的上下文（问题描述）更有价值。

### 并行摘要

`_summarize_all()`（`session_search_tool.py:417-423`）使用 `asyncio.gather()` 并行摘要所有匹配会话。单个会话的摘要由 `_summarize_session()`（`session_search_tool.py:175-236`）完成：

摘要提示要求包含：
1. 用户想做什么
2. 采取了什么行动，结果如何
3. 关键决策、解决方案、结论
4. 具体命令、文件、URL、技术细节
5. 未解决的问题

失败处理（`session_search_tool.py:460-466`）：当 summarizer 不可用时，回退到原始对话的前 500 字符预览，而不是默默丢弃匹配结果。

### 重试机制

`_summarize_session()` 内置 3 次重试（`session_search_tool.py:203-235`），带指数退避（`asyncio.sleep(1 * (attempt + 1))`）。`RuntimeError` 直接放弃（表示无可用模型），其他异常触发重试。

---

## Insights 分析引擎

`InsightsEngine`（`agent/insights.py:93-790`）分析历史会话数据，生成使用洞察报告。

### 数据维度

| 维度 | 方法 | 数据源 |
|------|------|--------|
| 概览 | `_compute_overview()` | 总会话数、消息数、token 消耗、成本估算 |
| 模型分布 | `_compute_model_breakdown()` | 按模型统计 token 和成本 |
| 平台分布 | `_compute_platform_breakdown()` | CLI / Telegram / Discord 等 |
| 工具使用 | `_compute_tool_breakdown()` | 工具调用次数排名 |
| 活动模式 | `_compute_activity_patterns()` | 按周几/小时分布、连续天数 |
| 代表会话 | `_compute_top_sessions()` | 最长、最多消息、最多 token |

### 工具使用统计的双数据源

`_get_tool_usage()`（`insights.py:195-285`）融合两个数据源：

1. **`tool_name` 列**（gateway 模式设置） -- `tool` 角色消息上的 `tool_name` 字段
2. **`tool_calls` JSON**（CLI 模式） -- `assistant` 角色消息的 `tool_calls` 字段中解析

两个数据源可能重叠，采用 `max()` 合并策略（`insights.py:274-279`）避免重复计数。

### 成本估算

通过 `agent/usage_pricing.py` 的 `estimate_usage_cost()` 计算。对于有已知定价的模型（如 Claude、GPT），返回估算成本；对于自部署模型，标记为 `N/A`。

### 输出格式

- **CLI**: `format_terminal()` -- ASCII 表格 + 柱状图
- **Gateway**: `format_gateway()` -- Markdown 格式（适合 Telegram/Discord）

---

## 上下文引用系统

`context_references.py` 提供了 `@reference` 语法，让用户在消息中直接引用外部内容。

### 引用类型

| 语法 | 示例 | 说明 |
|------|------|------|
| `@file:<path>` | `@file:src/main.py` | 注入文件内容 |
| `@file:<path>:<lines>` | `@file:main.py:10-20` | 注入指定行范围 |
| `@folder:<path>` | `@folder:src/` | 注入目录清单 |
| `@url:<url>` | `@url:https://example.com` | 抓取并注入网页内容 |
| `@git:<n>` | `@git:3` | 注入最近 n 次 commit 的 diff |
| `@diff` | `@diff` | 注入当前工作区 diff |
| `@staged` | `@staged` | 注入暂存区 diff |

### Token 限制

`preprocess_context_references()`（`context_references.py:105-203`）对注入的 token 总量实施双重限制：

| 限制 | 阈值 | 行为 |
|------|------|------|
| 软限制 | 上下文窗口的 25% | 警告 |
| 硬限制 | 上下文窗口的 50% | 拒绝注入 |

### 安全路径检查

`_ensure_reference_path_allowed()`（`context_references.py:342-360`）阻止注入敏感路径：

- `.ssh/`、`.aws/`、`.gnupg/` 等凭证目录
- `authorized_keys`、`id_rsa`、`.netrc` 等敏感文件
- `$HERMES_HOME/.env`
- `skills/.hub/` 内部目录

即使路径在 `allowed_root` 范围内，这些敏感路径仍然被阻止。

---

## 设计洞察

### 洞察 1: 三层记忆的时间尺度分工

Hermes 的记忆系统隐含了一个清晰的时间尺度分工：

| 层 | 存储 | 时间尺度 | 内容特征 |
|----|------|---------|---------|
| **上下文窗口** | 消息列表 | 当前会话（分钟-小时） | 完整对话、工具输出 |
| **session_search** | SQLite FTS5 | 中期（天-月） | 历史会话的结构化摘要 |
| **MEMORY.md** | 文件 | 长期（永久） | 稳定事实、用户偏好 |

Agent 在 Schema 描述中被明确引导：task progress 和 session outcomes 不应存入 MEMORY.md（"use session_search to recall those from past transcripts"），而 user preferences 和 environment facts 不应依赖 session_search。这种分工避免了信息在错误的层级冗余存储。

### 洞察 2: 摘要而非原始转录

session_search 不返回原始消息，而是返回 LLM 生成的聚焦摘要。这个设计有三个好处：

1. **上下文效率** -- 一个会话可能有数百条消息（10K+ token），但摘要只有 ~1K token
2. **相关性聚焦** -- 摘要围绕搜索关键词展开，过滤无关细节
3. **格式一致性** -- 无论原始对话多混乱（工具输出、错误堆栈），摘要都是结构化的叙述

代价是辅助 LLM 的调用成本，但这被每个会话最多 `MAX_SUMMARY_TOKENS = 10000` token、最多 5 个会话的上限控制。

### 洞察 3: 委托链解析保证去重正确性

`_resolve_to_parent()`（`session_search_tool.py:348-371`）沿 `parent_session_id` 链向上遍历到根会话。这解决了一个微妙问题：当用户通过 `delegate` 工具将任务分发给子 Agent 时，子 Agent 的会话是独立的 session_id。如果不做链解析，同一次工作可能在搜索结果中出现多次（父会话一次、每个子会话一次）。解析到根后按根 ID 去重，确保每次工作只出现一次。

---

## 导航

| 上一节 | 下一章 |
|--------|--------|
| [5.2 上下文压缩](./52-context-compression.md) | [Chapter 6: 网关与平台](../c06-gateway-platforms/README.md) |
