# 3.3 工具集系统 -- Toolset 分组与动态裁剪

> **定位**: 本节解析 Hermes 如何将 51 个工具组织成可组合的工具集（Toolset），并按平台、场景和用户配置动态裁剪工具列表。核心问题是：一个 Discord bot 和一个 VS Code 插件看到的工具为什么不一样？

## 涉及的文件

| 文件 | 角色 | 行数 |
|------|------|------|
| `toolsets.py` | Toolset 定义、组合、解析 | 656 |
| `model_tools.py` | 工具定义获取（调用 toolsets 解析） | 577 |
| `tools/registry.py` | ToolRegistry -- toolset 可用性检查 | 336 |

---

## 1. _HERMES_CORE_TOOLS：共享核心

整个工具集系统的基石是一个 37 项的列表：

```python
# file: toolsets.py:31-63
_HERMES_CORE_TOOLS = [
    # Web
    "web_search", "web_extract",
    # Terminal + process management
    "terminal", "process",
    # File manipulation
    "read_file", "write_file", "patch", "search_files",
    # Vision + image generation
    "vision_analyze", "image_generate",
    # Skills
    "skills_list", "skill_view", "skill_manage",
    # Browser automation
    "browser_navigate", "browser_snapshot", "browser_click",
    "browser_type", "browser_scroll", "browser_back",
    "browser_press", "browser_get_images",
    "browser_vision", "browser_console",
    # Text-to-speech
    "text_to_speech",
    # Planning & memory
    "todo", "memory",
    # Session history search
    "session_search",
    # Clarifying questions
    "clarify",
    # Code execution + delegation
    "execute_code", "delegate_task",
    # Cronjob management
    "cronjob",
    # Cross-platform messaging
    "send_message",
    # Home Assistant
    "ha_list_entities", "ha_get_state", "ha_list_services", "ha_call_service",
]
```

这个列表被 **CLI 和所有消息平台的 toolset 共享**。注释明确说明："Edit this once to update all platforms simultaneously."（第 29 行）。

37 而非 51 的差异来自：**10 个 RL 工具** + **1 个 mixture_of_agents** + **3 个被排除的场景工具** 不在核心列表中。

---

## 2. TOOLSETS 字典：声明式分组

`toolsets.py` 通过一个 Python 字典声明所有 toolset：

```python
# file: toolsets.py:68-391
TOOLSETS = {
    # 原子 toolsets（叶子节点）
    "web":       {"description": "...", "tools": ["web_search", "web_extract"], "includes": []},
    "browser":   {"description": "...", "tools": [10 个 browser_* + "web_search"], "includes": []},
    "file":      {"description": "...", "tools": ["read_file", "write_file", "patch", "search_files"], "includes": []},
    "terminal":  {"description": "...", "tools": ["terminal", "process"], "includes": []},
    "rl":        {"description": "...", "tools": [10 个 rl_* 工具], "includes": []},
    # ... 更多原子 toolsets

    # 组合 toolsets（通过 includes 引用其他 toolset）
    "debugging": {"description": "...", "tools": ["terminal", "process"], "includes": ["web", "file"]},
    "safe":      {"description": "...", "tools": [],                     "includes": ["web", "vision", "image_gen"]},

    # 平台 toolsets（使用 _HERMES_CORE_TOOLS）
    "hermes-cli":       {"description": "...", "tools": _HERMES_CORE_TOOLS, "includes": []},
    "hermes-telegram":  {"description": "...", "tools": _HERMES_CORE_TOOLS, "includes": []},
    "hermes-discord":   {"description": "...", "tools": _HERMES_CORE_TOOLS, "includes": []},
    # ... 15+ 个平台 toolset

    # Gateway 超集
    "hermes-gateway":   {"description": "...", "tools": [], "includes": ["hermes-telegram", "hermes-discord", ...]},
}
```

每个 toolset 有三个字段：

| 字段 | 类型 | 含义 |
|------|------|------|
| `description` | `str` | 人类可读描述 |
| `tools` | `list[str]` | 直接包含的工具名 |
| `includes` | `list[str]` | 引用的其他 toolset（组合） |

### 2.1 Toolset 分层

```mermaid
graph TB
    subgraph Leaf["原子 Toolset (叶子)"]
        WEB["web<br/>2 tools"]
        FILE["file<br/>4 tools"]
        TERM["terminal<br/>2 tools"]
        BROWSER["browser<br/>11 tools"]
        SKILLS["skills<br/>3 tools"]
        RL["rl<br/>10 tools"]
        HA["homeassistant<br/>4 tools"]
        OTHER["tts, todo, memory,<br/>clarify, delegation, ..."]
    end

    subgraph Composite["组合 Toolset"]
        DEBUG["debugging<br/>= terminal + web + file"]
        SAFE["safe<br/>= web + vision + image_gen"]
    end

    subgraph Platform["平台 Toolset"]
        CLI["hermes-cli<br/>= _HERMES_CORE_TOOLS"]
        TG["hermes-telegram<br/>= _HERMES_CORE_TOOLS"]
        DC["hermes-discord<br/>= _HERMES_CORE_TOOLS"]
        ACP["hermes-acp<br/>= coding subset"]
        API["hermes-api-server<br/>= full minus interactive"]
    end

    subgraph Super["超集 Toolset"]
        GW["hermes-gateway<br/>= all platforms union"]
    end

    WEB --> DEBUG
    FILE --> DEBUG
    TERM --> DEBUG
    WEB --> SAFE

    CLI --> GW
    TG --> GW
    DC --> GW
```

> **设计洞察 -- 平台定制与一致性的平衡**: 绝大多数消息平台（Telegram, Discord, Slack, WhatsApp, Signal, 飞书, 钉钉, 微信...共 16 个）使用完全相同的 `_HERMES_CORE_TOOLS`。但两个特殊场景有差异化配置：`hermes-acp`（编辑器集成）去掉了 `image_generate`, `text_to_speech`, `clarify`, `send_message`（编辑器不需要这些交互）；`hermes-api-server` 去掉了 `clarify` 和 `send_message`（API 模式没有交互 UI）。这种"同源异构"策略既保证了 16 个平台的工具一致性，又允许特殊入口做精确裁剪。

---

## 3. resolve_toolset()：递归解析与菱形保护

当系统需要将 toolset 名称转换为实际的工具名列表时，使用 `resolve_toolset()`：

```python
# file: toolsets.py:410-467
def resolve_toolset(name: str, visited: Set[str] = None) -> List[str]:
    if visited is None:
        visited = set()

    # 特殊别名："all" 和 "*" 解析所有 toolset
    if name in {"all", "*"}:
        all_tools: Set[str] = set()
        for toolset_name in get_toolset_names():
            resolved = resolve_toolset(toolset_name, visited.copy())
            all_tools.update(resolved)
        return list(all_tools)

    # 环检测 / 菱形依赖
    if name in visited:
        return []

    visited.add(name)

    toolset = TOOLSETS.get(name)
    if not toolset:
        # 回退到 plugin-provided toolsets
        if name in _get_plugin_toolset_names():
            from tools.registry import registry
            return [e.name for e in registry._tools.values() if e.toolset == name]
        return []

    # 收集直接工具
    tools = set(toolset.get("tools", []))

    # 递归解析 includes
    for included_name in toolset.get("includes", []):
        included_tools = resolve_toolset(included_name, visited)
        tools.update(included_tools)

    return list(tools)
```

三个关键设计点：

1. **`visited` set 共享**（第 463-466 行）：同级 includes 共享 visited set，使得菱形依赖（A includes B and C, both include D）只解析 D 一次。
2. **环静默处理**（第 439-440 行）：检测到 visited 中已存在时静默返回空列表，不抛异常。注释说明这可能是菱形依赖（正常）或循环依赖（安全跳过）。
3. **Plugin 回退**（第 449-452 行）：当 toolset 不在静态 `TOOLSETS` 中时，检查 registry 是否有 plugin 注册的同名 toolset。

---

## 4. get_tool_definitions()：从 Toolset 到 Schema

`model_tools.py` 的 `get_tool_definitions()` 是连接 toolset 系统和 registry 的桥梁：

```python
# file: model_tools.py:234-353
def get_tool_definitions(
    enabled_toolsets: List[str] = None,
    disabled_toolsets: List[str] = None,
    quiet_mode: bool = False,
) -> List[Dict[str, Any]]:
    tools_to_include: set = set()

    if enabled_toolsets is not None:
        # 白名单模式：只包含指定 toolset 的工具
        for toolset_name in enabled_toolsets:
            if validate_toolset(toolset_name):
                resolved = resolve_toolset(toolset_name)
                tools_to_include.update(resolved)
            elif toolset_name in _LEGACY_TOOLSET_MAP:
                # 旧版 "_tools" 后缀名称的兼容
                tools_to_include.update(_LEGACY_TOOLSET_MAP[toolset_name])
    elif disabled_toolsets:
        # 黑名单模式：包含全部工具，排除指定 toolset
        for ts_name in get_all_toolsets():
            tools_to_include.update(resolve_toolset(ts_name))
        for toolset_name in disabled_toolsets:
            resolved = resolve_toolset(toolset_name)
            tools_to_include.difference_update(resolved)
    else:
        # 默认：包含所有工具
        for ts_name in get_all_toolsets():
            tools_to_include.update(resolve_toolset(ts_name))

    # 通过 registry 过滤（check_fn 门控）
    filtered_tools = registry.get_definitions(tools_to_include, quiet=quiet_mode)
```

三种模式的优先级清晰：白名单 > 黑名单 > 全部。

```mermaid
flowchart TD
    START["get_tool_definitions()"]
    START --> CHECK{"enabled_toolsets<br/>is not None?"}

    CHECK -->|Yes| WHITE["白名单模式<br/>只解析指定 toolsets"]
    CHECK -->|No| CHECK2{"disabled_toolsets<br/>is not None?"}

    CHECK2 -->|Yes| BLACK["黑名单模式<br/>全部 - 指定 toolsets"]
    CHECK2 -->|No| ALL["全量模式<br/>解析所有 toolsets"]

    WHITE --> RESOLVE["resolve_toolset()<br/>获取工具名集合"]
    BLACK --> RESOLVE
    ALL --> RESOLVE

    RESOLVE --> REGISTRY["registry.get_definitions()<br/>check_fn 过滤"]
    REGISTRY --> POST["后处理<br/>execute_code schema 重建<br/>browser 交叉引用清理"]
    POST --> RESULT["最终工具定义列表"]
```

### 4.1 Legacy Toolset 兼容

旧版本使用 `_tools` 后缀的 toolset 名称（如 `"web_tools"`, `"browser_tools"`）。`_LEGACY_TOOLSET_MAP` 提供映射：

```python
# file: model_tools.py:204-227
_LEGACY_TOOLSET_MAP = {
    "web_tools": ["web_search", "web_extract"],
    "terminal_tools": ["terminal"],
    "browser_tools": ["browser_navigate", "browser_snapshot", ...],
    # ...
}
```

这保证了旧配置文件和脚本不会因为 toolset 名称变更而失效。

---

## 5. 平台定制实例

以下展示不同入口的工具集差异：

### 5.1 hermes-cli (37 tools)

```python
# file: toolsets.py:278-282
"hermes-cli": {
    "description": "Full interactive CLI toolset",
    "tools": _HERMES_CORE_TOOLS,
    "includes": []
},
```

CLI 使用完整核心工具集，包含 `clarify`（终端交互）、`send_message`（跨平台消息）、`image_generate`（图像生成）等所有交互工具。

### 5.2 hermes-acp (26 tools) -- 编辑器集成

```python
# file: toolsets.py:227-243
"hermes-acp": {
    "description": "Editor integration (VS Code, Zed, JetBrains)",
    "tools": [
        "web_search", "web_extract",
        "terminal", "process",
        "read_file", "write_file", "patch", "search_files",
        "vision_analyze",
        "skills_list", "skill_view", "skill_manage",
        "browser_navigate", "browser_snapshot", "browser_click",
        "browser_type", "browser_scroll", "browser_back",
        "browser_press", "browser_get_images",
        "browser_vision", "browser_console",
        "todo", "memory",
        "session_search",
        "execute_code", "delegate_task",
    ],
    "includes": []
},
```

刻意排除了：`image_generate`（编辑器不展示图片）、`text_to_speech`（编辑器无音频）、`clarify`（编辑器有自己的 UI）、`send_message`（编码场景不需要消息）、`cronjob`（编辑器不管调度）、`ha_*`（编辑器不管智能家居）。

### 5.3 hermes-api-server -- HTTP API

```python
# file: toolsets.py:245-276
"hermes-api-server": {
    "description": "OpenAI-compatible API server",
    "tools": [
        # 与 CLI 类似，但去掉了 clarify 和 send_message
        # 因为 API 模式没有交互 UI
        ...
    ],
    "includes": []
},
```

> **设计洞察 -- check_fn 门控 vs toolset 排除**: 有两种方式让工具不可用：toolset 排除（编译时，工具 schema 根本不发送给 LLM）和 check_fn 门控（运行时，schema 发送前检查条件）。`send_message` 同时使用了两种：API server 通过 toolset 排除它；而在 CLI 中它虽然在 toolset 里，但 check_fn 会检查 Gateway 是否运行，不运行则隐藏。双层防护确保了 LLM 永远不会看到它无法使用的工具。

---

## 6. 运行时 Toolset 操作

### 6.1 create_custom_toolset() -- 动态创建

```python
# file: toolsets.py:566-585
def create_custom_toolset(
    name: str, description: str,
    tools: List[str] = None, includes: List[str] = None
) -> None:
    TOOLSETS[name] = {
        "description": description,
        "tools": tools or [],
        "includes": includes or []
    }
```

直接修改全局 `TOOLSETS` 字典。用于插件或运行时配置动态添加 toolset。

### 6.2 Plugin Toolset 发现

```python
# file: toolsets.py:489-503
def _get_plugin_toolset_names() -> Set[str]:
    try:
        from tools.registry import registry
        return {
            entry.toolset
            for entry in registry._tools.values()
            if entry.toolset not in TOOLSETS
        }
    except Exception:
        return set()
```

通过反向查询 registry 中所有工具的 toolset 字段，找出不在静态 `TOOLSETS` 中的 toolset 名称。这些 toolset 来自 plugin 或 MCP 工具的注册。

---

## 7. 工具集信息查询

```python
# file: toolsets.py:590-614
def get_toolset_info(name: str) -> Dict[str, Any]:
    toolset = get_toolset(name)
    resolved_tools = resolve_toolset(name)
    return {
        "name": name,
        "description": toolset["description"],
        "direct_tools": toolset["tools"],
        "includes": toolset["includes"],
        "resolved_tools": resolved_tools,
        "tool_count": len(resolved_tools),
        "is_composite": bool(toolset["includes"])
    }
```

`is_composite` 标识是否为组合 toolset（有 includes）。UI 层用此区分叶子和组合 toolset 的显示方式。

---

## 8. 数据流总结

从用户启动到工具可用，完整的 toolset 解析路径：

```mermaid
sequenceDiagram
    participant CLI as cli.py / gateway
    participant MT as model_tools.py
    participant TS as toolsets.py
    participant REG as ToolRegistry

    CLI->>MT: get_tool_definitions(enabled_toolsets=["hermes-telegram"])
    MT->>TS: validate_toolset("hermes-telegram")
    TS-->>MT: True
    MT->>TS: resolve_toolset("hermes-telegram")
    TS-->>MT: ["web_search", "web_extract", "terminal", ... ] (37 names)
    MT->>REG: get_definitions(tool_names_set)

    Note over REG: 对每个 name:<br/>1. 查找 ToolEntry<br/>2. 执行 check_fn<br/>3. 构建 OpenAI schema

    REG-->>MT: [{type: "function", function: {...}}, ...] (30+ passed check)

    Note over MT: 后处理:<br/>1. 重建 execute_code schema<br/>2. 清理 browser 交叉引用

    MT-->>CLI: Final tool definitions list
    CLI->>CLI: 传入 AIAgent 构造函数
```

---

## 小结

工具集系统解决了一个核心问题：**同一套 51 个工具，如何按场景提供最合适的子集？**

1. **共享核心 + 平台微调** -- `_HERMES_CORE_TOOLS` 保证 16 个平台行为一致，特殊入口（ACP, API Server）做精确裁剪。
2. **声明式组合** -- `includes` 支持 toolset 间的组合和继承，无需重复列举工具。
3. **三层过滤** -- toolset 选择（编译时）-> check_fn 门控（运行时）-> schema 后处理（动态），层层递进确保 LLM 只看到可用工具。
4. **开放扩展** -- Plugin 和 MCP 工具通过 registry 反向发现融入 toolset 体系。

---

| 上一节 | 下一节 |
|--------|--------|
| [3.2 工具全景](./32-tool-categories.md) | [3.4 委托与子 Agent](./34-delegation-subagent.md) |
