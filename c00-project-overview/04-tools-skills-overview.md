# 0.4 工具与技能概览 -- Tools & Skills Overview

> **定位**: 本节从全局视角解析 Hermes Agent 的两大能力系统 -- 51 个注册工具（Tools）和 91 个技能目录（Skills）。重点回答：工具如何注册与分发？技能如何被发现和执行？Agent 如何自主创建新技能实现自我改进？

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `tools/registry.py` | ~336 | ToolRegistry 单例：注册、schema 查询、dispatch |
| `toolsets.py` | ~656 | 工具集分组定义与递归解析 |
| `model_tools.py` | ~577 | 工具发现、schema 提供、函数调用分发的桥梁层 |
| `tools/__init__.py` | ~26 | 包命名空间，延迟导入策略 |
| `tools/skill_manager_tool.py` | -- | Agent 自主创建/编辑/删除 Skill |
| `agent/skill_utils.py` | -- | Skill 元数据解析（frontmatter、平台过滤） |
| `tools/*.py`（53 个文件） | -- | 各工具的 schema + handler 实现 |
| `skills/`（91 个目录） | -- | Markdown 技能文档 + 可选脚本 |

---

## 1. Tool Registry 模式

Hermes 的工具系统采用**自注册单例模式**：每个工具文件在模块导入时主动向全局 `ToolRegistry` 注册自己，而非由某个中心文件硬编码工具列表。

### 1.1 ToolEntry 数据结构

每个工具注册后在 Registry 内部以 `ToolEntry` 对象存储，包含以下核心字段：

| 字段 | 类型 | 作用 |
|------|------|------|
| `name` | `str` | 工具唯一标识，如 `"web_search"` |
| `toolset` | `str` | 所属工具集，如 `"web"` |
| `schema` | `dict` | OpenAI function-calling 格式的 JSON Schema |
| `handler` | `Callable` | 实际执行函数 |
| `check_fn` | `Callable` | 可用性检查（环境变量、依赖是否就绪） |
| `requires_env` | `list` | 所需环境变量列表 |
| `is_async` | `bool` | 是否为异步 handler |
| `max_result_size_chars` | `int/None` | 单工具结果大小上限 |

### 1.2 注册流程

工具文件在模块级别调用 `registry.register()`，无需任何装饰器或配置文件：

```python
# tools/web_tools.py（简化示例）
from tools.registry import registry

registry.register(
    name="web_search",
    toolset="web",
    schema={...},           # OpenAI function-calling schema
    handler=handle_search,  # 实际执行函数
    check_fn=check_web,     # 检查 API key 是否配置
    requires_env=["SERPER_API_KEY"],
)
```

`model_tools.py` 中的 `_discover_tools()` 函数通过 `importlib.import_module()` 依次导入 21 个工具模块，每次导入触发模块级 `register()` 调用。导入失败（如可选依赖缺失）不会阻断其他工具的加载。

### 1.3 Schema 查询与可用性过滤

`get_definitions(tool_names)` 是 Registry 提供 schema 的核心方法。它不仅按名称过滤，还执行 `check_fn()` 动态检查：

- `check_fn` 返回 `True` -- 工具可用，schema 被包含
- `check_fn` 返回 `False` 或抛异常 -- 工具被静默跳过
- 同一 toolset 的多个工具共享同一个 `check_fn`，结果被缓存避免重复调用

这意味着**工具列表是运行时动态计算的**：同一份代码在不同环境配置下会暴露不同的工具集。

### 1.4 Dispatch 执行

`registry.dispatch(name, args)` 负责实际执行工具调用：

- 同步 handler 直接调用
- 异步 handler 通过 `model_tools._run_async()` 桥接，使用持久化 event loop 避免 "Event loop is closed" 错误
- 所有异常被捕获并转为 `{"error": "..."}` JSON 字符串，保证调用方永远收到合法响应

> **设计洞察 -- 自注册 vs 中心配置**: 自注册模式让每个工具文件自包含（schema + handler + 元数据），新增工具只需在 `_discover_tools()` 中加一行 import。代价是注册顺序取决于 import 顺序，且必须处理循环导入（registry.py 不导入任何工具文件，工具文件不导入 model_tools.py）。这种分层的 import 拓扑是整个系统无需依赖注入框架的基础。

---

## 2. 工具集（Toolset）分组机制

`toolsets.py` 在 Registry 之上建立了一层**逻辑分组**，解决"哪些工具应该在什么场景下启用"的问题。

### 2.1 _HERMES_CORE_TOOLS

一个包含 37 个工具名的列表，被 CLI 和所有消息平台共享：

```
web_search, web_extract, terminal, process, read_file, write_file, patch,
search_files, vision_analyze, image_generate, skills_list, skill_view,
skill_manage, browser_navigate, browser_snapshot, browser_click, browser_type,
browser_scroll, browser_back, browser_press, browser_get_images, browser_vision,
browser_console, text_to_speech, todo, memory, session_search, clarify,
execute_code, delegate_task, cronjob, send_message, ha_list_entities,
ha_get_state, ha_list_services, ha_call_service
```

### 2.2 Toolset 分类

`TOOLSETS` 字典定义了约 30 个工具集，分为两类：

**原子工具集**（`includes: []`）-- 直接包含工具名：

| 工具集 | 工具 | 场景 |
|--------|------|------|
| `web` | web_search, web_extract | 网页搜索与内容提取 |
| `file` | read_file, write_file, patch, search_files | 文件读写与搜索 |
| `terminal` | terminal, process | 命令执行与进程管理 |
| `browser` | 10 个 browser_* + web_search | 浏览器自动化 |
| `skills` | skills_list, skill_view, skill_manage | 技能管理 |
| `memory` | memory | 跨会话持久记忆 |
| `delegation` | delegate_task | 子 Agent 派遣 |
| `rl` | 10 个 rl_* | 强化学习训练 |
| `homeassistant` | 4 个 ha_* | 智能家居控制 |

**复合工具集**（通过 `includes` 组合其他工具集）：

| 工具集 | 组合方式 | 场景 |
|--------|---------|------|
| `debugging` | terminal + web + file | 调试排错 |
| `safe` | web + vision + image_gen | 无终端访问的安全模式 |
| `hermes-cli` | _HERMES_CORE_TOOLS | CLI 完整工具集 |
| `hermes-telegram` | _HERMES_CORE_TOOLS | Telegram 平台 |
| `hermes-gateway` | 所有 hermes-* 平台的并集 | 网关模式 |

### 2.3 递归解析

`resolve_toolset()` 递归展开 `includes` 引用，带环检测（`visited` 集合）和菱形依赖去重。支持特殊别名 `"all"` / `"*"` 展开所有工具集。

---

## 3. 主要工具类别一览

51 个注册工具按功能可归为以下类别：

| 类别 | 工具数 | 代表工具 | 说明 |
|------|--------|---------|------|
| Web | 2 | web_search, web_extract | 搜索引擎 + 网页内容提取 |
| File | 4 | read_file, write_file, patch, search_files | 文件操作，patch 支持模糊匹配 |
| Terminal | 2 | terminal, process | 命令执行 + 后台进程管理 |
| Browser | 10 | browser_navigate, browser_click... | Playwright 驱动的浏览器自动化 |
| Vision | 1 | vision_analyze | 图片分析（多模态） |
| Image Gen | 1 | image_generate | AI 图片生成 |
| Skills | 3 | skills_list, skill_view, skill_manage | 技能发现、查看、创建/编辑 |
| Memory | 2 | memory, session_search | 持久记忆 + 历史会话搜索 |
| Planning | 1 | todo | 多步任务规划与跟踪 |
| Delegation | 1 | delegate_task | 子 Agent 并行执行 |
| Code Exec | 1 | execute_code | Python 沙箱执行（减少 LLM 轮次） |
| TTS | 1 | text_to_speech | 文本转语音 |
| Messaging | 1 | send_message | 跨平台消息发送 |
| Cronjob | 1 | cronjob | 定时任务管理 |
| RL Training | 10 | rl_start_training, rl_get_results... | 强化学习环境管理 |
| Smart Home | 4 | ha_list_entities, ha_call_service... | Home Assistant 集成 |
| MoA | 1 | mixture_of_agents | 多 Agent 混合推理 |
| Clarify | 1 | clarify | 向用户提问澄清 |
| MCP | 动态 | 由 MCP 服务器提供 | 外部 MCP 协议工具 |

---

## 4. 工具注册与分发流程

```mermaid
flowchart TD
    subgraph "Import Time -- Tool Discovery"
        MT["model_tools._discover_tools()"]
        MT -->|importlib.import_module| T1["tools/web_tools.py"]
        MT -->|importlib.import_module| T2["tools/file_tools.py"]
        MT -->|importlib.import_module| T3["tools/browser_tool.py"]
        MT -->|"...21 个模块"| TN["tools/*.py"]
        T1 -->|"registry.register()"| REG["ToolRegistry 单例"]
        T2 -->|"registry.register()"| REG
        T3 -->|"registry.register()"| REG
        TN -->|"registry.register()"| REG
    end

    subgraph "Runtime -- Schema 提供"
        RA["run_agent.py"] -->|"get_tool_definitions(enabled_toolsets)"| MTD["model_tools"]
        MTD -->|"resolve_toolset()"| TS["toolsets.py"]
        TS -->|"返回 tool_names 集合"| MTD
        MTD -->|"get_definitions(tool_names)"| REG
        REG -->|"check_fn() 过滤"| SCHEMA["OpenAI-format schemas"]
        SCHEMA --> LLM["发送给 LLM"]
    end

    subgraph "Runtime -- Tool Dispatch"
        LLM -->|"tool_call: web_search"| HC["handle_function_call()"]
        HC -->|"coerce_tool_args()"| HC
        HC -->|"registry.dispatch()"| REG
        REG -->|"handler(args)"| RESULT["JSON 结果"]
        RESULT --> LLM
    end
```

---

## 5. Skills 系统

Skills 是 Hermes 的**程序性记忆**：将经过验证的任务执行方法沉淀为可复用的 Markdown 文档。与声明性的 Memory（记住用户偏好）不同，Skill 记录的是"如何做某类事情"的具体步骤。

### 5.1 Skill 结构

每个 Skill 是一个目录，核心文件为 `SKILL.md`：

```
skills/
  software-development/
    test-driven-development/
      SKILL.md              # 技能正文（Markdown + YAML frontmatter）
      scripts/              # 可选：辅助脚本
      templates/            # 可选：模板文件
      references/           # 可选：参考资料
```

`SKILL.md` 的 YAML frontmatter 定义元数据（名称、描述、标签、平台限制等），由 `skill_utils.parse_frontmatter()` 使用 CSafeLoader 解析。

### 5.2 Skill 发现

91 个 Skill 目录跨 18 个类别（如 `software-development`, `research`, `devops`, `creative`, `smart-home` 等）。`agent/skill_utils.py` 负责：

- 扫描 skills 目录树，排除 `.git`, `.github`, `.hub` 等目录
- 解析每个 `SKILL.md` 的 frontmatter 提取元数据
- 按平台过滤（macOS / Linux / Windows）
- 构建 Skill 索引供 `skills_list` 工具使用

### 5.3 Skill 执行

Agent 通过三个工具与 Skill 系统交互：

| 工具 | 作用 |
|------|------|
| `skills_list` | 列出可用 Skill，支持按类别/关键词过滤 |
| `skill_view` | 读取指定 Skill 的完整内容 |
| `skill_manage` | 创建、编辑、删除 Skill（Agent 自主调用） |

### 5.4 自我改进闭环

`skill_manage` 工具（`tools/skill_manager_tool.py`）赋予 Agent 自主创建和改进 Skill 的能力：

1. Agent 在执行任务过程中发现一种有效的方法
2. Agent 调用 `skill_manage` 的 `create` action，生成结构化的 `SKILL.md`
3. 新 Skill 写入 `~/.hermes/skills/`，自动纳入后续会话的 Skill 索引
4. Agent 可通过 `edit` / `patch` action 持续改进已有 Skill
5. 安全扫描模块 `skills_guard` 对 Agent 创建的 Skill 执行与社区 Hub 安装相同的安全检查

> **设计洞察 -- Skill 作为程序性记忆**: Hermes 将 Agent 的知识分为两层：Memory（`MEMORY.md`、`USER.md`）存储事实和偏好，Skill 存储过程和方法。这种分离让 Agent 既能记住"用户喜欢 TypeScript"（Memory），也能记住"如何用 TDD 写 TypeScript"（Skill）。更关键的是，Skill 可被 Agent 自主创建，形成 **经验 -> 技能 -> 更好的经验** 的正反馈循环。

---

## 6. model_tools.py -- 桥梁层

`model_tools.py`（577 行）是 Tool Registry 与 `run_agent.py` 之间的中间层，提供三个核心职责：

1. **工具发现**: `_discover_tools()` 触发所有工具模块的导入和自注册，外加 MCP 工具发现和插件工具发现
2. **Schema 提供**: `get_tool_definitions()` 组合 toolset 解析 + check_fn 过滤 + 动态 schema 重建（如 `execute_code` 的沙箱工具列表）
3. **调用分发**: `handle_function_call()` 执行参数类型强制转换（`coerce_tool_args`），然后委托给 `registry.dispatch()`

此外，它维护向后兼容的常量（`TOOL_TO_TOOLSET_MAP`, `TOOLSET_REQUIREMENTS`）供 `cli.py` 和 `doctor.py` 等模块使用。

---

## 小结

Hermes 的工具与技能系统体现了两个核心设计选择：

- **工具层面**: 自注册单例 + 动态可用性检查，让系统在不同环境下自动适配能力边界
- **技能层面**: Markdown 作为知识载体 + Agent 自主创建能力，将一次性的任务执行经验转化为持久的可复用知识

下一节将解析网关与平台系统，看这 51 个工具如何通过 20 个消息平台触达最终用户。

---

| 上一节 | 当前 | 下一节 |
|--------|------|--------|
| [0.3 Agent 引擎概览](./03-agent-engine-overview.md) | **0.4 工具与技能概览** | [0.5 网关与平台概览](./05-gateway-platforms-overview.md) |
