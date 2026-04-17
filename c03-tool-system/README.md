# Chapter 3: 工具系统 -- Tool System

> Hermes Agent 的 51 个注册工具是 Agent 与外部世界交互的全部接口。本章深入工具自身的架构：自注册模式、分类全景、动态工具集，以及子 Agent 委托的隔离机制。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [3.1 注册表模式](./31-registry-pattern.md) | ToolRegistry 单例与自注册机制 | 51 个工具如何在无中心编排的情况下安全注册？ |
| [3.2 工具全景](./32-tool-categories.md) | 51 个工具分类概览 | 每类工具的设计策略和代表性实现是什么？ |
| [3.3 工具集系统](./33-toolset-system.md) | toolsets.py 分组与动态裁剪 | 如何按场景/平台定制工具集合？ |
| [3.4 委托与子 Agent](./34-delegation-subagent.md) | delegate_tool 隔离架构 | 父 Agent 如何安全地 fork 子 Agent 并行工作？ |

## 关键数字

- **51 个** `registry.register()` 调用（含 10 个 RL 工具）
- **37 个** `_HERMES_CORE_TOOLS` 核心工具
- **21 个** 工具文件（`tools/*.py`）
- **`_MAX_TOOL_WORKERS = 8`** -- 并行工具执行上限
- **`DELEGATE_BLOCKED_TOOLS`** = 5 个被禁止的子 Agent 工具
- **`MAX_DEPTH = 2`** -- 委托递归深度上限

## 与邻章的关系

- **Chapter 2 (Agent Core)** 覆盖了对话循环和工具调度（`run_agent.py` 的 `_invoke_tool` / `_handle_parallel_tool_calls`），本章聚焦工具自身的注册、分类和组织。
- **Chapter 4 (Skills & Learning)** 将深入 `skills_tool` / `skill_manager_tool` 的完整生命周期，本章仅概述它们作为工具的注册和接口。
- **Chapter 7 (Terminal Environments)** 将深入终端后端（local / Docker / SSH / Modal），本章只涉及 `terminal_tool` 的注册和 schema 设计。

## 核心架构图

```mermaid
graph TB
    subgraph Discovery["工具发现 (Import-time)"]
        MT["model_tools.py<br/>_discover_tools()"] -->|importlib.import_module| TF1["tools/web_tools.py"]
        MT -->|importlib.import_module| TF2["tools/terminal_tool.py"]
        MT -->|importlib.import_module| TF3["tools/file_tools.py"]
        MT -->|importlib.import_module| TFN["tools/*.py (21 modules)"]
        MT -->|discover_mcp_tools| MCP["tools/mcp_tool.py"]
    end

    subgraph Registry["ToolRegistry 单例"]
        REG["registry = ToolRegistry()"]
        REG -->|_tools dict| TE["51 x ToolEntry"]
        REG -->|_toolset_checks| TC["toolset check_fn cache"]
    end

    subgraph Toolsets["工具集系统 (toolsets.py)"]
        TS["TOOLSETS dict"] -->|resolve_toolset()| CORE["_HERMES_CORE_TOOLS<br/>37 tools"]
        TS -->|resolve_toolset()| PLAT["hermes-telegram<br/>hermes-discord<br/>..."]
        TS -->|resolve_toolset()| CUST["debugging / safe<br/>custom toolsets"]
    end

    TF1 -->|registry.register()| REG
    TF2 -->|registry.register()| REG
    TF3 -->|registry.register()| REG
    TFN -->|registry.register()| REG
    MCP -->|registry.register()| REG

    REG -->|get_definitions()| MT
    TS -->|tool names set| MT
    MT -->|"get_tool_definitions()"| ENGINE["AIAgent<br/>(run_agent.py)"]
    REG -->|dispatch()| ENGINE
```

## 导航

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 2: Agent 引擎](../c02-agent-core/README.md) | [Chapter 4: Skills 与学习](../c04-skills-learning/README.md) |
