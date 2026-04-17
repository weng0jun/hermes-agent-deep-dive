# 10.1 架构模式 -- Recurring Architecture Patterns

> 从 Tool Registry 的自注册到 Gateway 的平台抽象，从 Memory Provider 的插件化到 Terminal Backend 的多态——同一组模式反复出现在 Hermes Agent 的每个子系统中。这些不是偶然，而是有意识的架构选择。

## 涉及的文件

本节是跨模块分析，引用贯穿整个代码库。核心证据来源：

| 文件（完整路径） | 体现的模式 | 规模 |
|------------------|-----------|------|
| `tools/registry.py` | Registry 自注册 | 336 行 |
| `gateway/platforms/base.py` | Template Method + 平台抽象 | ~400 行 |
| `agent/memory_provider.py` | Provider 插件化 | ~100 行 |
| `tools/environments/base.py` | Backend 多态 | ~400 行 |
| `run_agent.py` | 巨石核心 | 10,829 行 |
| `toolsets.py` | 组合模式 | 655 行 |
| `agent/context_compressor.py` | 策略模式 | ~700 行 |

## 模式 1: Registry 自注册 -- "让模块自己报到"

### 问题

想象你管理一个拥有 51 个工具的工具箱。传统做法是维护一份中心清单——每增加一个工具就得修改清单文件。当 20 个贡献者同时提交新工具时，清单文件成为合并冲突的热点。

### 解法

Hermes 选择了**自注册模式**：每个工具文件在被 import 时自动调用 `registry.register()`，将自己的 schema、handler、toolset 注册到全局单例。

```python
# tools/registry.py:289（简化版）
registry = ToolRegistry()  # <- 模块级单例

# tools/web_tools.py 尾部（典型注册）
registry.register(
    name="web_search",
    toolset="web",
    schema=WEB_SEARCH_SCHEMA,
    handler=_handle_web_search,
    check_fn=_check_web_reqs,     # <- 运行时可用性检查
    emoji="...",
)
```

### 在哪里反复出现

| 子系统 | 注册机制 | 注册表 |
|--------|---------|--------|
| 工具系统 | `registry.register()` at import | `tools/registry.py` ToolRegistry |
| 消息平台 | `GatewayRunner` 扫描 `platforms/` | `gateway/run.py` adapter dict |
| Memory Provider | `MemoryManager.add_provider()` | `agent/memory_manager.py` |
| Tool Call Parser | `PARSERS` dict in `__init__.py` | `environments/tool_call_parsers/` |
| RL Environments | Atropos 注册 | `environments/` |

> **设计洞察 -- 自注册消除合并冲突**：当 N 个贡献者同时添加新工具时，每人只修改自己的文件，没有共享的"清单文件"需要合并。代价是启动时必须 import 所有工具模块——但对于一个 Agent 系统，启动时间远不如开发效率重要。

### Import Chain 安全

自注册的前提是 **import 不能成环**。Hermes 用单向依赖链解决：

```
tools/registry.py  (无外部 import)
       ^
tools/*.py  (import from tools.registry)
       ^
model_tools.py  (import tools.registry + 所有 tool modules)
       ^
run_agent.py
```

`tools/registry.py:7-14` 的注释明确记录了这条链。任何试图从 registry 反向 import tool 的代码都会触发循环——这个约束通过代码注释而非技术手段强制，依赖团队纪律。

## 模式 2: 巨石核心 + 模块化扩展 -- "心脏必须是一整块"

### 问题

分布式架构的教条说"拆分大文件"。但 `run_agent.py` 有 10,829 行，`cli.py` 有 10,013 行——为什么不拆？

### 解法

Hermes 的架构是一个**心脏（run_agent.py）+ 四肢（tools, skills, platforms, plugins）**的结构。心脏必须完整，因为对话循环的每一步都可能依赖前一步的状态：

- Token 计数影响是否压缩
- 压缩结果影响下一轮 prompt
- 工具执行结果影响是否继续迭代
- 中断信号必须能在任何时刻传播

把这些逻辑拆到不同模块会引入大量跨模块状态同步，复杂度反而更高。

但**四肢是可插拔的**：
- 51 个工具各自独立，增删不影响核心
- 91 个技能是纯 Markdown + 可选脚本
- 20 个平台适配器实现同一个 ABC
- 7 个终端后端实现同一个 BaseEnvironment

> **设计洞察 -- 巨石不等于耦合**：`run_agent.py` 虽大，但它与工具系统的交互只通过 `registry.dispatch()` 一个入口。10,000 行的核心和 51 个独立工具之间的耦合度，可能低于把核心拆成 20 个互相调用的小模块。衡量耦合要看接口数量，不看文件大小。

## 模式 3: 抽象基类 + Template Method -- "定义骨架，开放细节"

### 问题

20 个消息平台各有不同的 API、消息格式、认证机制。如何让它们共享核心逻辑（会话管理、消息拆分、错误重试）而各自处理平台差异？

### 解法

`BasePlatformAdapter` 定义了 Template Method：

```python
# gateway/platforms/base.py（简化版）
class BasePlatformAdapter(ABC):
    @abstractmethod
    async def start(self): ...          # <- 平台自己实现
    @abstractmethod
    async def stop(self): ...
    @abstractmethod
    async def send_response(self, ...): ...

    # 共享逻辑——子类不需要覆盖
    def truncate_message(self, text, limit): ...  # <- 智能拆分
    async def _send_with_retry(self, ...): ...     # <- 重试 + 降级
```

### 在哪里反复出现

| ABC | 文件 | 子类数 | 共享逻辑 |
|-----|------|--------|---------|
| `BasePlatformAdapter` | `gateway/platforms/base.py` | 20 | 消息拆分、重试、UTF-16 计算 |
| `BaseEnvironment` | `tools/environments/base.py` | 7 | CWD 追踪、进程管理、文件同步 |
| `MemoryProvider` | `agent/memory_provider.py` | 7+ | 上下文构建、同步接口 |
| `ContextEngine` | `agent/context_engine.py` | 1 (Compressor) | Token 估算框架 |

> **设计洞察 -- ABC 的价值不在约束，在共享**：Hermes 的 ABC 不只是声明接口（Python 的鸭子类型本可以不需要 ABC），更重要的是在基类中实现了大量共享逻辑（消息拆分算法、文件同步、重试策略）。每个新平台适配器免费获得这些能力，只需实现 3-4 个抽象方法。

## 模式 4: Fail-Closed 安全默认值 -- "忘了配置？那就拒绝"

### 问题

Agent 系统的安全模型比传统软件更复杂——AI 可能被 prompt injection 诱导执行危险操作。

### 解法

Hermes 在多个层面采用 fail-closed 默认值：

| 层面 | Fail-Closed 策略 | 证据 |
|------|-----------------|------|
| 工具可用性 | `check_fn` 返回 False → 工具不可用 | `registry.py:131-139` |
| DM 配对 | 未配对用户 → 拒绝所有消息 | `gateway/pairing.py` |
| 命令审批 | 未匹配审批规则 → 需要人工确认 | `tools/approval.py` |
| Context 文件 | 匹配威胁模式 → 整个文件被阻断 | `prompt_builder.py:37-71` |
| Skill 安装 | 安全扫描失败 → 拒绝安装 | `tools/skills_guard.py` |
| 子 Agent | 5 个工具被硬编码禁止 | `delegate_tool.py:32-38` |

这意味着**遗忘总是安全的**：忘记添加 check_fn → 工具默认可用（这是唯一的 fail-open，因为内部工具被信任）；忘记配对 DM → 用户无法使用 Agent；忘记配置审批 → 每个命令都需要确认。

## 模式 5: 回调驱动的 UI 解耦 -- "引擎不知道自己在哪里运行"

### 问题

同一个 AIAgent 引擎需要在三种环境中运行：CLI（Rich TUI）、Gateway（消息平台）、Batch Runner（无 UI）。引擎如何输出进度信息而不耦合到任何一种 UI？

### 解法

AIAgent.__init__() 接受 11 个回调参数：

```python
# run_agent.py:578-600（简化版）
def __init__(self,
    tool_progress_callback: callable = None,   # 工具执行进度
    tool_start_callback: callable = None,      # 工具开始
    tool_complete_callback: callable = None,   # 工具完成
    thinking_callback: callable = None,        # 推理过程
    stream_delta_callback: callable = None,    # 流式 token
    clarify_callback: callable = None,         # 需要用户确认
    status_callback: callable = None,          # 状态更新
    ...
):
```

CLI 注入 Rich 渲染器，Gateway 注入消息发送器，Batch Runner 传 None（静默运行）。AIAgent 从不 `print()` 或直接操作终端。

> **设计洞察 -- 回调 vs 事件总线**：Hermes 选择显式回调而非事件总线（pub/sub），因为回调让依赖关系在构造函数签名中可见。11 个回调虽多，但每个的用途一目了然；事件总线会隐藏这些依赖，让 debug 变得困难。对于单进程系统，显式优于隐式。

## 总结：模式间的协同

这 5 个模式不是孤立的，它们共同构成了 Hermes 的架构性格：

```
自注册 Registry ──→ 让巨石核心保持纯粹（不需要知道有哪些工具）
       │
       v
ABC + Template Method ──→ 让扩展点标准化（新平台/后端只需实现接口）
       │
       v
Fail-Closed 默认值 ──→ 让安全成为零成本默认（遗忘不会导致漏洞）
       │
       v
回调驱动 UI ──→ 让同一引擎服务多种场景（CLI/Gateway/Batch/ACP）
```

> **下一节**：[10.2 工程策略](./102-engineering-strategies.md)
> 返回 [Chapter 10 目录](./README.md) | 返回 [全局总览](../c00-project-overview/README.md)
