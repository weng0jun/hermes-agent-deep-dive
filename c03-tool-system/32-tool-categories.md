# 3.2 工具全景 -- 51 个工具的分类概览

> **定位**: 本节提供 Hermes Agent 全部 51 个注册工具的鸟瞰图。不是 API 文档式的逐一罗列，而是按功能域分类，聚焦每类工具的设计策略、代表性实现，以及工具之间的协作关系。

## 涉及的文件

| 文件 | 角色 | 注册工具数 |
|------|------|-----------|
| `tools/web_tools.py` | Web 搜索与内容提取 | 2 |
| `tools/file_tools.py` | 文件读写、补丁、搜索 | 4 |
| `tools/browser_tool.py` | 浏览器自动化（10 个原子操作） | 10 |
| `tools/terminal_tool.py` | 终端命令执行 | 1 |
| `tools/process_registry.py` | 后台进程管理 | 1 |
| `tools/skills_tool.py` + `tools/skill_manager_tool.py` | Skills CRUD | 3 |
| `tools/memory_tool.py` | 持久化记忆 | 1 |
| `tools/vision_tools.py` | 图像分析 | 1 |
| `tools/image_generation_tool.py` | 图像生成 | 1 |
| `tools/tts_tool.py` | 文本转语音 | 1 |
| `tools/todo_tool.py` | 任务计划 | 1 |
| `tools/session_search_tool.py` | 会话历史搜索 | 1 |
| `tools/clarify_tool.py` | 用户澄清问答 | 1 |
| `tools/code_execution_tool.py` | 程序化工具调用 (PTC) | 1 |
| `tools/delegate_tool.py` | 子 Agent 委托 | 1 |
| `tools/cronjob_tools.py` | 定时任务管理 | 1 |
| `tools/send_message_tool.py` | 跨平台消息发送 | 1 |
| `tools/homeassistant_tool.py` | Home Assistant 智能家居 | 4 |
| `tools/rl_training_tool.py` | 强化学习训练 | 10 |
| `tools/mcp_tool.py` | MCP 外部工具（动态） | 0+ |

---

## 工具全景图

```mermaid
graph LR
    subgraph Information["信息获取"]
        WS["web_search"]
        WE["web_extract"]
        SS["session_search"]
        VA["vision_analyze"]
    end

    subgraph FileOps["文件操作"]
        RF["read_file"]
        WF["write_file"]
        PA["patch"]
        SF["search_files"]
    end

    subgraph Browser["浏览器自动化"]
        BN["browser_navigate"]
        BS["browser_snapshot"]
        BC["browser_click"]
        BT["browser_type"]
        BSC["browser_scroll"]
        BB["browser_back"]
        BP["browser_press"]
        BGI["browser_get_images"]
        BV["browser_vision"]
        BCO["browser_console"]
    end

    subgraph Execution["代码执行"]
        TM["terminal"]
        PR["process"]
        EC["execute_code"]
        DT["delegate_task"]
    end

    subgraph Creative["创作与交互"]
        IG["image_generate"]
        TTS["text_to_speech"]
        SM["send_message"]
        CL["clarify"]
    end

    subgraph Knowledge["知识管理"]
        SL["skills_list"]
        SV["skill_view"]
        SKM["skill_manage"]
        MEM["memory"]
        TODO["todo"]
    end

    subgraph IoT["物联网"]
        HA1["ha_list_entities"]
        HA2["ha_get_state"]
        HA3["ha_list_services"]
        HA4["ha_call_service"]
    end

    subgraph RL["强化学习 (10)"]
        RL1["rl_list_environments"]
        RL2["rl_select_environment"]
        RLN["... (8 more)"]
    end
```

---

## 1. 信息获取工具 (4)

### web_search + web_extract

这两个工具构成信息获取的基础层。设计上有意**拆分**为搜索和提取，而非合并为单一"上网"工具：

- **web_search**: 关键词搜索，返回标题 + URL + 摘要的结构化列表
- **web_extract**: 给定 URL，提取并压缩正文内容为 markdown

拆分的价值在于让 LLM 可以**先搜索再选择性提取**，避免一次性抓取大量无关网页。两个工具支持 4 个后端（Exa, Firecrawl, Parallel, Tavily），通过 `web.backend` 配置切换。

```python
# file: tools/web_tools.py:2079-2089
registry.register(
    name="web_search", toolset="web", schema=WEB_SEARCH_SCHEMA,
    handler=_handle_web_search, check_fn=_check_web_reqs,
    is_async=True, emoji="...",
)
registry.register(
    name="web_extract", toolset="web", schema=WEB_EXTRACT_SCHEMA,
    handler=_handle_web_extract, check_fn=_check_web_reqs,
    is_async=True, emoji="...",
)
```

两者共享 `_check_web_reqs` 检查函数 -- 同一 toolset 内的工具共享可用性。

> **设计洞察 -- LLM 压缩**: web_extract 不是简单的 HTML-to-text。它使用辅助 LLM（通过 `agent.auxiliary_client.async_call_llm`）对原始网页内容进行智能压缩，提取关键摘录并生成 markdown 摘要。这种**LLM-in-the-loop**设计显著减少了返回给主 LLM 的 token 数量。

### session_search

搜索过去的会话历史，支持关键词匹配和 LLM 摘要。注意这是一个**Agent Loop 拦截工具**（在 `model_tools.py:364` 的 `_AGENT_LOOP_TOOLS` 中），dispatch 不经过 registry.dispatch()，而是由 `run_agent.py` 直接处理，因为它需要访问 Agent 级别的 session database。

### vision_analyze

图像分析工具，将图片转为 LLM 可理解的描述。支持 URL 和本地文件路径输入。

---

## 2. 文件操作工具 (4)

`read_file`, `write_file`, `patch`, `search_files` 构成完整的文件操作集：

| 工具 | 功能 | max_result_size_chars |
|------|------|----------------------|
| `read_file` | 读取文件内容（支持 offset/limit 分页） | `float('inf')` (无限制) |
| `write_file` | 创建/覆盖文件 | 100,000 |
| `patch` | 模糊匹配的文本替换 | 100,000 |
| `search_files` | 文件内容搜索 + 文件名搜索 | 100,000 |

```python
# file: tools/file_tools.py:796-799
registry.register(name="read_file", ..., max_result_size_chars=float('inf'))
registry.register(name="write_file", ..., max_result_size_chars=100_000)
registry.register(name="patch", ..., max_result_size_chars=100_000)
registry.register(name="search_files", ..., max_result_size_chars=100_000)
```

`read_file` 的 `max_result_size_chars=float('inf')` 是特例 -- 它有自己内部的截断逻辑（默认 100K 字符，可配置），不需要 registry 层再截断。

> **设计洞察 -- 防御性读取**: `file_tools.py` 包含一个防读取设备路径的 blocklist（`_BLOCKED_DEVICE_PATHS`，第 62 行），屏蔽 `/dev/zero`, `/dev/random`, `/dev/stdin` 等会导致进程挂死的路径。此外还有一个**连续读取检测器**，当 Agent 在没有其他操作的情况下反复读取文件时会触发警告，防止 Agent 陷入无意义的读取循环。

---

## 3. 浏览器自动化工具 (10)

浏览器工具是数量最多的单一类别（10 个），设计为**原子操作**模式：

```
browser_navigate  -> 打开 URL
browser_snapshot  -> 获取当前页面的 accessibility tree
browser_click     -> 点击元素 (@e1, @e2 等 ref selector)
browser_type      -> 向元素输入文本
browser_scroll    -> 页面滚动
browser_back      -> 返回上一页
browser_press     -> 键盘按键
browser_get_images -> 获取页面中的图片 URL 列表
browser_vision    -> 使用 vision model 分析页面截图
browser_console   -> 获取浏览器控制台日志
```

这种**细粒度拆分**（而非一个大的 `browser_action(type="click", ...)` ）是有意为之：每个工具有独立的参数 schema，LLM 可以从工具名直接推断语义，减少参数错误。

10 个工具全部在 `browser_tool.py` 的尾部连续注册：

```python
# file: tools/browser_tool.py:2306-2380
registry.register(name="browser_navigate", toolset="browser", ...)
registry.register(name="browser_snapshot", toolset="browser", ...)
registry.register(name="browser_click", toolset="browser", ...)
# ... 7 more
```

所有工具共享同一个 `check_fn`，该函数检测 `agent-browser` CLI 是否已安装。

---

## 4. 代码执行工具 (4)

这是最复杂的类别，包含四种不同粒度的执行能力：

### terminal (1 tool)

底层命令执行，支持 6 种后端：local, Docker, Modal, SSH, Singularity, Daytona。设计上每个 `task_id` 获得隔离的终端会话（独立工作目录和状态）。

### process (1 tool)

后台进程管理 -- 列出、查看、终止由 `terminal` 工具启动的 `background=True` 进程。与 `terminal` 搭配使用（同属 `"terminal"` toolset）。

### execute_code (1 tool)

**程序化工具调用 (Programmatic Tool Calling)**，让 LLM 编写 Python 脚本来调用其他 Hermes 工具：

```python
# file: tools/code_execution_tool.py:56-63
SANDBOX_ALLOWED_TOOLS = frozenset([
    "web_search", "web_extract",
    "read_file", "write_file", "search_files", "patch",
    "terminal",
])
```

只有这 7 个工具可以在 sandbox 中使用。脚本通过 UDS (Unix Domain Socket) 或文件 RPC 与父进程通信，工具调用在父进程中执行。

### delegate_task (1 tool)

生成子 Agent 的委托工具，将在 [3.4 节](./34-delegation-subagent.md) 详细展开。

```mermaid
graph TB
    subgraph "执行粒度谱"
        T["terminal<br/>单条命令"] --> P["process<br/>后台进程管理"]
        EC["execute_code<br/>多步工具脚本<br/>(7 个 sandbox 工具)"] --> |RPC| T
        DT["delegate_task<br/>完整子 Agent<br/>(独立对话循环)"] --> |子 Agent 内| T
        DT --> |子 Agent 内| EC
    end

    style T fill:#e1f5fe
    style P fill:#e1f5fe
    style EC fill:#fff3e0
    style DT fill:#fce4ec
```

---

## 5. 知识管理工具 (5)

### skills_list + skill_view + skill_manage (3 tools)

Skills 是 Hermes 自我改进的核心机制。三个工具构成完整 CRUD：

- **skills_list**: 列出可用 skills 的元数据（名称、描述、类别）
- **skill_view**: 查看 skill 的完整内容（SKILL.md + 引用文件）
- **skill_manage**: 创建、编辑、删除 skill

本章不展开 Skills 的完整架构，详见 [Chapter 4](../c04-skills-learning/README.md)。

### memory (1 tool)

双存储持久化记忆：

- **MEMORY.md**: Agent 的个人笔记（环境事实、项目约定、工具技巧）
- **USER.md**: Agent 对用户的了解（偏好、沟通风格、工作习惯）

关键设计：**冻结快照模式** -- system prompt 在会话开始时注入快照，会话中的 memory 写入立即持久化到磁盘但**不更新**当前 system prompt，避免破坏 prefix cache。下次会话开始时自动刷新。

### todo (1 tool)

任务计划工具，用于多步骤任务的分解和跟踪。同样是 Agent Loop 拦截工具。

---

## 6. 交互与创作工具 (4)

| 工具 | 功能 | 关键约束 |
|------|------|---------|
| `clarify` | 向用户提出澄清问题（多选/开放） | 子 Agent 不可用 |
| `send_message` | 跨平台发送消息 | 需要 Gateway 运行（`check_fn` 门控） |
| `image_generate` | 图像生成 | 需要 fal_client 或 OpenAI API |
| `text_to_speech` | 文本转语音 | 支持 Edge TTS (免费), ElevenLabs, OpenAI |

`send_message` 是跨平台消息的统一出口 -- Agent 可以向 Telegram 用户发 Discord 消息。它通过 `check_fn` 门控：只有 Gateway 运行时才可用。

---

## 7. 物联网工具 (4) -- Home Assistant

```python
# file: tools/homeassistant_tool.py:479-506
registry.register(name="ha_list_entities", toolset="homeassistant", ...)
registry.register(name="ha_get_state",     toolset="homeassistant", ...)
registry.register(name="ha_list_services", toolset="homeassistant", ...)
registry.register(name="ha_call_service",  toolset="homeassistant", ...)
```

四个工具通过 `HASS_TOKEN` 环境变量门控，连接 Home Assistant 实例进行智能家居控制。设计遵循 HA 的 REST API 结构：先列出 entities/services，再查询状态或调用服务。

---

## 8. 强化学习工具 (10) -- RL Training

```python
# file: tools/rl_training_tool.py:1376-1394
registry.register(name="rl_list_environments", ...)
registry.register(name="rl_select_environment", ...)
registry.register(name="rl_get_current_config", ...)
registry.register(name="rl_edit_config", ...)
registry.register(name="rl_start_training", ...)
registry.register(name="rl_check_status", ...)
registry.register(name="rl_stop_training", ...)
registry.register(name="rl_get_results", ...)
registry.register(name="rl_list_runs", ...)
registry.register(name="rl_test_inference", ...)
```

10 个工具构成完整的 RL 训练生命周期：环境选择 -> 配置 -> 训练 -> 监控 -> 结果。全部属于 `"rl"` toolset，通常不包含在核心工具集中（`_HERMES_CORE_TOOLS` 没有 RL 工具）。

---

## 9. MCP 动态工具 (0+)

MCP (Model Context Protocol) 工具是唯一**运行时动态注册**的类别。配置在 `~/.hermes/config.yaml` 的 `mcp_servers` 下：

```python
# file: tools/mcp_tool.py:1813
registry.register(
    name=tool_name,
    toolset=f"mcp:{server_name}",
    schema=schema,
    handler=handler,
    is_async=True,
    ...
)
```

每个 MCP server 的工具以 `mcp:{server_name}` 作为 toolset 名，支持 stdio 和 HTTP/StreamableHTTP 两种传输方式。当 MCP server 发送 `tools/list_changed` 通知时，旧工具被 `deregister()` 清除，新工具重新注册。

> **设计洞察 -- 开放性边界**: MCP 工具的存在意味着 Hermes 的工具系统不是封闭的 51 个固定工具。任何实现 MCP 协议的外部服务器都可以将自己的能力注入 Agent，且这些工具遵循完全相同的 registry/toolset/dispatch 路径。这是系统可扩展性的关键出口。

---

## 10. 工具协作模式

工具之间不是孤立的，它们通过 Agent 的对话循环形成协作：

| 模式 | 示例 | 说明 |
|------|------|------|
| **搜索-提取** | `web_search` -> `web_extract` | 先搜索再提取相关页面 |
| **浏览-操作** | `browser_navigate` -> `browser_snapshot` -> `browser_click` | 导航-快照-操作循环 |
| **读取-修改** | `read_file` -> `patch` | 先读后改 |
| **搜索-读取** | `search_files` -> `read_file` | 先搜索定位再读取内容 |
| **计划-执行** | `todo` -> `terminal` / `delegate_task` | 先制定计划再逐步执行 |
| **记忆-应用** | `memory` (read) -> 后续工具调用 | 回忆偏好后据此行动 |

---

## 小结

51 个工具按功能域分为 9 个类别，加上 MCP 的开放扩展点。关键设计原则：

1. **原子化** -- 每个工具做一件事（尤其是 browser 的 10 个原子操作），让 LLM 通过组合而非参数配置来表达意图。
2. **门控可用性** -- 通过 `check_fn` 按需隐藏不可用的工具，LLM 永远不会看到它调不了的工具。
3. **结果预算** -- 每个工具有独立的 `max_result_size_chars`，防止单个工具结果撑爆上下文。
4. **开放边界** -- MCP 让工具系统从 51 个固定工具扩展为无限可能。

---

| 上一节 | 下一节 |
|--------|--------|
| [3.1 注册表模式](./31-registry-pattern.md) | [3.3 工具集系统](./33-toolset-system.md) |
