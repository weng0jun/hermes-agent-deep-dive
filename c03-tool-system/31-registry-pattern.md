# 3.1 注册表模式 -- ToolRegistry 单例与自注册机制

> **定位**: 本节解析 Hermes Agent 工具系统的骨架 -- `ToolRegistry` 单例。51 个工具如何在没有中心配置文件的情况下安全注册？循环 import 如何被架构性地消除？schema 获取与工具分发的两条核心路径如何工作？

## 涉及的文件

| 文件 | 角色 | 行数 |
|------|------|------|
| `tools/registry.py` | ToolRegistry 单例定义、ToolEntry 数据类、tool_error/tool_result 辅助函数 | 336 |
| `model_tools.py` | 工具发现触发器、schema 提供者、dispatch 入口 | 577 |
| `tools/file_tools.py` | 自注册范例 -- 4 个工具的 register 调用 | ~800 |
| `tools/browser_tool.py` | 自注册范例 -- 10 个工具的 register 调用 | ~2400 |

---

## 1. 三层 Import 链：循环安全的根基

Hermes 的工具注册面临一个经典问题：每个工具文件需要访问 `registry` 单例来注册自己，而 `model_tools.py` 需要导入所有工具文件来触发注册，同时 `registry.py` 又被两层依赖。解法是一个**严格分层的 import 链**：

```
tools/registry.py    (第 0 层 -- 不 import 任何 tool 文件或 model_tools)
       ^
tools/*.py           (第 1 层 -- 仅 import tools.registry)
       ^
model_tools.py       (第 2 层 -- import tools.registry + 所有 tools/*.py)
       ^
run_agent.py, cli.py (第 3 层 -- import model_tools)
```

这段设计在 `tools/registry.py` 文件头部被明确文档化：

```python
# file: tools/registry.py:7-13
"""
Import chain (circular-import safe):
    tools/registry.py  (no imports from model_tools or tool files)
           ^
    tools/*.py  (import from tools.registry at module level)
           ^
    model_tools.py  (imports tools.registry + all tool modules)
"""
```

> **设计洞察 -- 零依赖锚点**: `registry.py` 是整条 import 链的锚点，它不导入任何业务模块（仅用 `json`, `logging`, `typing`）。这种零依赖设计让任何工具文件都可以安全地在模块级别执行 `from tools.registry import registry`，无论 import 顺序如何。唯一的"逆向"依赖出现在 `dispatch()` 方法内部的延迟导入 `from model_tools import _run_async`（第 162 行），它仅在运行时首次被触发，此时 `model_tools.py` 已完成加载。

---

## 2. ToolEntry：工具的元数据结构

每个注册工具被抽象为一个 `ToolEntry` 实例：

```python
# file: tools/registry.py:24-45
class ToolEntry:
    """Metadata for a single registered tool."""

    __slots__ = (
        "name", "toolset", "schema", "handler", "check_fn",
        "requires_env", "is_async", "description", "emoji",
        "max_result_size_chars",
    )
```

10 个字段各司其职：

| 字段 | 类型 | 用途 |
|------|------|------|
| `name` | `str` | 工具唯一标识符，如 `"browser_navigate"` |
| `toolset` | `str` | 所属工具集，如 `"browser"`, `"file"` |
| `schema` | `dict` | OpenAI function calling 格式的 JSON Schema |
| `handler` | `Callable` | 实际执行函数 |
| `check_fn` | `Callable` | 可用性检查函数（返回 bool） |
| `requires_env` | `list` | 依赖的环境变量列表 |
| `is_async` | `bool` | 是否为 async handler |
| `description` | `str` | 工具描述（从 schema 提取或覆盖） |
| `emoji` | `str` | UI 显示用 emoji |
| `max_result_size_chars` | `int/float/None` | 结果截断上限 |

使用 `__slots__` 而非普通 dict 是性能优化：51 个工具实例省去了 per-instance `__dict__`，同时也防止了运行时意外添加属性。

---

## 3. 注册流程：Module-Level Self-Registration

工具注册发生在 **Python module import 时**，不需要任何中心编排。以 `file_tools.py` 为例：

```python
# file: tools/file_tools.py:796-799
registry.register(name="read_file",    toolset="file", schema=READ_FILE_SCHEMA,
                  handler=_handle_read_file,  check_fn=_check_file_reqs,
                  emoji="...", max_result_size_chars=float('inf'))
registry.register(name="write_file",   toolset="file", schema=WRITE_FILE_SCHEMA,
                  handler=_handle_write_file, check_fn=_check_file_reqs,
                  emoji="...", max_result_size_chars=100_000)
registry.register(name="patch",        toolset="file", schema=PATCH_SCHEMA,
                  handler=_handle_patch,      check_fn=_check_file_reqs,
                  emoji="...", max_result_size_chars=100_000)
registry.register(name="search_files", toolset="file", schema=SEARCH_FILES_SCHEMA,
                  handler=_handle_search_files, check_fn=_check_file_reqs,
                  emoji="...", max_result_size_chars=100_000)
```

注册方法的核心逻辑：

```python
# file: tools/registry.py:59-93
def register(self, name, toolset, schema, handler, check_fn=None,
             requires_env=None, is_async=False, description="",
             emoji="", max_result_size_chars=None):
    existing = self._tools.get(name)
    if existing and existing.toolset != toolset:
        logger.warning(
            "Tool name collision: '%s' (toolset '%s') is being "
            "overwritten by toolset '%s'", name, existing.toolset, toolset)
    self._tools[name] = ToolEntry(...)
    if check_fn and toolset not in self._toolset_checks:
        self._toolset_checks[toolset] = check_fn
```

三个关键细节：

1. **名称冲突检测**（第 73-79 行）：当一个工具名被不同 toolset 的工具覆盖时，发出 warning 而非抛异常。这种宽容策略支持 MCP 工具的动态覆盖场景。
2. **check_fn 缓存**（第 92-93 行）：同一 toolset 的 check_fn 只保存第一个。这意味着同 toolset 内所有工具共享一个可用性检查。
3. **requires_env 默认空列表**（第 86 行）：避免 None 值在后续遍历中引发 TypeError。

### 3.1 发现触发器

注册本身是惰性的 -- 只有 module 被 import 时才执行。发现过程由 `model_tools.py` 的 `_discover_tools()` 主动触发：

```python
# file: model_tools.py:132-170
def _discover_tools():
    _modules = [
        "tools.web_tools",
        "tools.terminal_tool",
        "tools.file_tools",
        # ... 21 modules total
    ]
    import importlib
    for mod_name in _modules:
        try:
            importlib.import_module(mod_name)
        except Exception as e:
            logger.warning("Could not import tool module %s: %s", mod_name, e)

_discover_tools()  # 在 model_tools.py module level 执行
```

> **设计洞察 -- 容错发现**: `_discover_tools()` 用 try/except 包裹每个 import，使得单个工具模块加载失败（例如缺少 `fal_client` 依赖）不会阻止其余 50 个工具正常注册。这是一种**渐进降级**策略，系统总是以最大可用工具集运行。

发现之后还有两个额外的发现阶段：

```python
# file: model_tools.py:172-184
# MCP tool discovery (external MCP servers from config)
try:
    from tools.mcp_tool import discover_mcp_tools
    discover_mcp_tools()
except Exception as e:
    logger.debug("MCP tool discovery failed: %s", e)

# Plugin tool discovery (user/project/pip plugins)
try:
    from hermes_cli.plugins import discover_plugins
    discover_plugins()
except Exception as e:
    logger.debug("Plugin discovery failed: %s", e)
```

三阶段发现的全景：

```mermaid
sequenceDiagram
    participant MT as model_tools.py
    participant REG as ToolRegistry
    participant TOOL as tools/*.py (21 modules)
    participant MCP as tools/mcp_tool.py
    participant PLG as hermes_cli/plugins.py

    Note over MT: Phase 1: Built-in Tools
    MT->>MT: _discover_tools()
    loop 21 modules
        MT->>TOOL: importlib.import_module()
        TOOL->>REG: registry.register(name, toolset, schema, handler, ...)
    end

    Note over MT: Phase 2: MCP External Tools
    MT->>MCP: discover_mcp_tools()
    MCP->>REG: registry.register() (dynamic, per-server)

    Note over MT: Phase 3: Plugin Tools
    MT->>PLG: discover_plugins()
    PLG->>REG: registry.register() (plugin-provided)

    Note over REG: 51+ tools registered
```

---

## 4. Schema 获取：get_definitions() 的过滤逻辑

当 `AIAgent` 需要构建 API 请求时，通过 `get_definitions()` 获取可用工具的 OpenAI-format schema：

```python
# file: tools/registry.py:116-143
def get_definitions(self, tool_names: Set[str], quiet: bool = False) -> List[dict]:
    result = []
    check_results: Dict[Callable, bool] = {}
    for name in sorted(tool_names):
        entry = self._tools.get(name)
        if not entry:
            continue
        if entry.check_fn:
            if entry.check_fn not in check_results:
                try:
                    check_results[entry.check_fn] = bool(entry.check_fn())
                except Exception:
                    check_results[entry.check_fn] = False
            if not check_results[entry.check_fn]:
                continue
        schema_with_name = {**entry.schema, "name": entry.name}
        result.append({"type": "function", "function": schema_with_name})
    return result
```

两个值得注意的设计：

1. **check_fn 结果缓存**（`check_results` dict）：同一个 check_fn 只执行一次。由于同 toolset 的工具共享 check_fn，10 个 browser_* 工具只需一次 browser 可用性检查。
2. **异常 = 不可用**：check_fn 抛异常时直接标记为 False，永远不会因为检查失败而崩溃。

### 4.1 model_tools.py 的后处理

`get_definitions()` 返回的 schema 列表会被 `model_tools.py` 进一步加工：

```python
# file: model_tools.py:314-341
# 动态重建 execute_code schema，只列出当前可用的 sandbox tools
if "execute_code" in available_tool_names:
    from tools.code_execution_tool import SANDBOX_ALLOWED_TOOLS, build_execute_code_schema
    sandbox_enabled = SANDBOX_ALLOWED_TOOLS & available_tool_names
    dynamic_schema = build_execute_code_schema(sandbox_enabled)
    # replace in filtered_tools...

# 当 web_search/web_extract 不可用时，从 browser_navigate 描述中移除交叉引用
if "browser_navigate" in available_tool_names:
    web_tools_available = {"web_search", "web_extract"} & available_tool_names
    if not web_tools_available:
        # strip "prefer web_search or web_extract" from description
```

这种后处理消除了 schema 间的**幽灵引用** -- 如果 `execute_code` 的描述里说"你可以用 `web_search`"但 `web_search` 实际不可用，LLM 就会幻觉调用它。

---

## 5. 工具分发：dispatch() 的同步/异步桥接

当 LLM 产生 tool call 后，执行路径通过 `dispatch()` 进入：

```python
# file: tools/registry.py:149-166
def dispatch(self, name: str, args: dict, **kwargs) -> str:
    entry = self._tools.get(name)
    if not entry:
        return json.dumps({"error": f"Unknown tool: {name}"})
    try:
        if entry.is_async:
            from model_tools import _run_async
            return _run_async(entry.handler(args, **kwargs))
        return entry.handler(args, **kwargs)
    except Exception as e:
        logger.exception("Tool %s dispatch error: %s", name, e)
        return json.dumps({"error": f"Tool execution failed: {type(e).__name__}: {e}"})
```

三个关键点：

1. **统一返回 JSON 字符串**：无论成功还是失败，返回值始终是 JSON 字符串。这保证了 LLM 收到的 tool result 格式一致。
2. **延迟导入 `_run_async`**：避免 `registry.py` -> `model_tools.py` 的循环依赖。`from model_tools import _run_async` 只在第一次执行异步工具时触发。
3. **异常兜底**：任何未预期异常都被捕获并转换为 JSON error，agent 循环永远不会因工具执行失败而 crash。

### 5.1 异步桥接的三条路径

`_run_async()` 是 sync->async 桥接的**单一真相来源**，处理三种上下文：

```mermaid
flowchart TD
    START["_run_async(coro)"] --> CHECK{"当前线程有<br/>running event loop?"}

    CHECK -->|Yes| THREAD["在 ThreadPoolExecutor<br/>中 asyncio.run(coro)"]
    CHECK -->|No| MAIN{"是主线程?"}

    MAIN -->|Yes| TOOL_LOOP["使用持久化 _tool_loop<br/>run_until_complete(coro)"]
    MAIN -->|No| WORKER_LOOP["使用线程级持久化<br/>_worker_loop<br/>run_until_complete(coro)"]

    THREAD --> RESULT["返回结果"]
    TOOL_LOOP --> RESULT
    WORKER_LOOP --> RESULT
```

```python
# file: model_tools.py:81-125
def _run_async(coro):
    try:
        loop = asyncio.get_running_loop()
    except RuntimeError:
        loop = None

    if loop and loop.is_running():
        # Gateway/RL async context -- spawn fresh thread
        with concurrent.futures.ThreadPoolExecutor(max_workers=1) as pool:
            future = pool.submit(asyncio.run, coro)
            return future.result(timeout=300)

    if threading.current_thread() is not threading.main_thread():
        # Worker thread (delegate_task parallel execution)
        worker_loop = _get_worker_loop()
        return worker_loop.run_until_complete(coro)

    # Main thread CLI path
    tool_loop = _get_tool_loop()
    return tool_loop.run_until_complete(coro)
```

> **设计洞察 -- 持久化 Event Loop 的必要性**: 使用持久化 loop（而非 `asyncio.run()` 每次创建新 loop）的原因是：许多工具内部缓存了 httpx/AsyncOpenAI 客户端，这些客户端的 transport 绑定在创建时的 event loop 上。如果 loop 被关闭再创建，缓存的客户端会在 GC 清理时触发 "Event loop is closed" 错误。持久化 loop 确保缓存客户端在整个进程生命周期内始终有效。

---

## 6. 动态注销：deregister() 与 MCP 的 Nuke-and-Repave

Registry 不仅支持注册，也支持运行时注销：

```python
# file: tools/registry.py:95-110
def deregister(self, name: str) -> None:
    entry = self._tools.pop(name, None)
    if entry is None:
        return
    # Drop the toolset check if this was the last tool in that toolset
    if entry.toolset in self._toolset_checks and not any(
        e.toolset == entry.toolset for e in self._tools.values()
    ):
        self._toolset_checks.pop(entry.toolset, None)
```

这个方法主要服务于 MCP 工具的动态更新场景：当 MCP server 发送 `notifications/tools/list_changed` 时，客户端会先 deregister 该 server 的所有旧工具，再 register 新发现的工具 -- 即"nuke-and-repave"策略（注释第 99 行）。

注销时的 toolset check 清理逻辑很精细：只有当该 toolset 下**没有其他工具**时才删除 check_fn，避免误杀同 toolset 的存活工具。

---

## 7. 辅助函数：tool_error() 和 tool_result()

Registry 模块还提供两个序列化辅助函数，消除工具文件中反复出现的 `json.dumps({"error": ...})` 样板代码：

```python
# file: tools/registry.py:309-335
def tool_error(message, **extra) -> str:
    result = {"error": str(message)}
    if extra:
        result.update(extra)
    return json.dumps(result, ensure_ascii=False)

def tool_result(data=None, **kwargs) -> str:
    if data is not None:
        return json.dumps(data, ensure_ascii=False)
    return json.dumps(kwargs, ensure_ascii=False)
```

使用方式：

```python
from tools.registry import registry, tool_error, tool_result

# 错误场景
return tool_error("file not found")
return tool_error("bad input", success=False)

# 成功场景
return tool_result(success=True, data=payload)
return tool_result({"key": "value"})
```

`ensure_ascii=False` 保证中文等非 ASCII 字符在 JSON 中不被转义为 `\uXXXX`，这对于中文用户和中文内容处理至关重要。

---

## 8. 参数类型强制转换：coerce_tool_args()

LLM 经常把数字和布尔值作为字符串返回（`"42"` 而非 `42`，`"true"` 而非 `true`）。`model_tools.py` 在 dispatch 前进行自动修正：

```python
# file: model_tools.py:372-408
def coerce_tool_args(tool_name: str, args: Dict[str, Any]) -> Dict[str, Any]:
    schema = registry.get_schema(tool_name)
    if not schema:
        return args
    properties = (schema.get("parameters") or {}).get("properties")
    if not properties:
        return args
    for key, value in args.items():
        if not isinstance(value, str):
            continue
        prop_schema = properties.get(key)
        expected = prop_schema.get("type")
        coerced = _coerce_value(value, expected)
        if coerced is not value:
            args[key] = coerced
    return args
```

支持的转换：`"integer"`, `"number"`, `"boolean"`, 以及 union 类型 `["integer", "string"]`。转换失败时保留原始字符串值，永远不会因为类型转换而丢失数据。

---

## 小结

ToolRegistry 的设计遵循三个原则：

1. **去中心化注册** -- 每个工具文件自己负责注册，不存在"一个大的配置文件列出所有工具"。
2. **渐进降级** -- import 失败、check_fn 失败、dispatch 异常都被优雅处理，系统始终以最大可用能力运行。
3. **零依赖锚点** -- `registry.py` 不依赖任何业务模块，是整条 import 链的稳定基础。

---

| 上一节 | 下一节 |
|--------|--------|
| [Chapter 3 README](./README.md) | [3.2 工具全景](./32-tool-categories.md) |
