# 1.3 Agent 初始化

> `AIAgent.__init__()` 接受 55 个参数，是整个系统中参数最多的构造函数。这些参数不是由一个调用者一次性提供的，而是由 CLI 和 Gateway 两条截然不同的路径分别组装。理解这 55 个参数的分组逻辑，就是理解 Hermes 如何在"交互终端"和"消息网关"两种运行模式间保持统一 Agent 核心的关键。

## 涉及的文件

| 文件 | 职责 | 规模 |
|------|------|------|
| `run_agent.py` | `AIAgent` 类定义，对话循环，工具执行 | 10829 行 |
| `cli.py` | CLI 交互层，`_init_agent()` 组装 Agent | -- |
| `hermes_cli/callbacks.py` | 3 个 TUI 回调：clarify / secret / approval | 242 行 |
| `hermes_cli/runtime_provider.py` | 运行时 Provider 解析 | 889 行 |
| `agent/prompt_builder.py` | System prompt 构建 | -- |
| `agent/memory_manager.py` | 记忆上下文注入 | -- |
| `agent/context_compressor.py` | 上下文压缩器 | -- |

---

## 1. 55 个参数的 7 大分组

`AIAgent.__init__()` 的 55 个参数按职责可分为 7 组：

```mermaid
graph TD
    INIT["AIAgent.__init__(55 个参数)"]
    
    INIT --> G1["模型与连接 (8)"]
    INIT --> G2["行为控制 (9)"]
    INIT --> G3["工具与技能 (4)"]
    INIT --> G4["回调系统 (11)"]
    INIT --> G5["Provider 路由 (6)"]
    INIT --> G6["会话与持久化 (8)"]
    INIT --> G7["高级选项 (9)"]
    
    G1 --- G1D["base_url, api_key, provider,<br/>api_mode, model, max_tokens,<br/>reasoning_config, service_tier"]
    G2 --- G2D["max_iterations, tool_delay,<br/>save_trajectories, verbose_logging,<br/>quiet_mode, ephemeral_system_prompt,<br/>log_prefix_chars, log_prefix,<br/>request_overrides"]
    G3 --- G3D["enabled_toolsets,<br/>disabled_toolsets,<br/>prefill_messages,<br/>skip_context_files"]
    G4 --- G4D["tool_progress_callback,<br/>tool_start_callback,<br/>tool_complete_callback,<br/>thinking_callback,<br/>reasoning_callback,<br/>clarify_callback,<br/>step_callback,<br/>stream_delta_callback,<br/>interim_assistant_callback,<br/>tool_gen_callback,<br/>status_callback"]
    G5 --- G5D["providers_allowed,<br/>providers_ignored,<br/>providers_order,<br/>provider_sort,<br/>provider_require_parameters,<br/>provider_data_collection"]
    G6 --- G6D["session_id, platform,<br/>user_id, session_db,<br/>parent_session_id,<br/>pass_session_id,<br/>persist_session,<br/>skip_memory"]
    G7 --- G7D["iteration_budget,<br/>fallback_model,<br/>credential_pool,<br/>checkpoints_enabled,<br/>checkpoint_max_snapshots,<br/>acp_command, acp_args,<br/>command, args"]
```

### 1.1 模型与连接（8 个）

这组参数定义了"Agent 和哪个 LLM 对话"：

```python
# file: run_agent.py:550-606 (参数声明)

def __init__(
    self,
    base_url: str = None,          # API 端点 URL
    api_key: str = None,           # 认证密钥
    provider: str = None,          # Provider 标识 (openrouter/anthropic/nous/...)
    api_mode: str = None,          # 协议: chat_completions/codex_responses/anthropic_messages
    model: str = "",               # 模型标识符
    max_tokens: int = None,        # 最大输出 token
    reasoning_config: Dict = None, # 推理配置 (effort level)
    service_tier: str = None,      # OpenAI service tier
    ...
```

### 1.2 回调系统（11 个）

这是参数最多的一组，也是 CLI 和 Gateway 两种模式差异最大的地方：

| 回调参数 | 触发时机 | CLI 实现 | Gateway 实现 |
|----------|----------|----------|--------------|
| `tool_progress_callback` | 工具调用开始时 | 终端彩色输出 | 平台消息推送 |
| `tool_start_callback` | 工具执行前 | spinner 动画 | 消息编辑/reaction |
| `tool_complete_callback` | 工具执行后 | 结果预览 | 移除 reaction |
| `thinking_callback` | 模型"思考"时 | 思考指示器 | 静默/可选推送 |
| `reasoning_callback` | 推理输出时 | 推理面板显示 | 日志记录 |
| `clarify_callback` | 需要用户确认时 | TUI 选择菜单 | 平台交互消息 |
| `step_callback` | 每轮迭代结束 | 状态栏更新 | 指标上报 |
| `stream_delta_callback` | 流式 token 到达 | 实时渲染 | 消息拼接 |
| `interim_assistant_callback` | Agent 发出中间消息 | 打印到终端 | 发送到平台 |
| `tool_gen_callback` | 工具调用 JSON 生成时 | 实时预览 | 日志 |
| `status_callback` | 状态变更时 | 底部状态栏 | 平台状态消息 |

---

## 2. __init__() 的内部初始化逻辑

### 2.1 api_mode 自动检测

构造函数内的 `api_mode` 检测是一段复杂的级联逻辑（第 679-724 行），它综合 4 个信号源来确定最终协议：

```python
# file: run_agent.py:679-724 (简化)

# 信号 1: 显式传入
if api_mode in {"chat_completions", "codex_responses", "anthropic_messages"}:
    self.api_mode = api_mode

# 信号 2: Provider 标识
elif self.provider == "openai-codex":
    self.api_mode = "codex_responses"

# 信号 3: URL 模式匹配
elif "chatgpt.com/backend-api/codex" in self._base_url_lower:
    self.api_mode = "codex_responses"
    self.provider = "openai-codex"
elif self.provider == "anthropic" or "api.anthropic.com" in self._base_url_lower:
    self.api_mode = "anthropic_messages"
elif self._base_url_lower.rstrip("/").endswith("/anthropic"):
    self.api_mode = "anthropic_messages"  # MiniMax/DashScope /anthropic 端点

# 信号 4: 默认
else:
    self.api_mode = "chat_completions"

# 后置检查: GPT-5.x 强制 Responses API
if self.api_mode == "chat_completions" and self._model_requires_responses_api(self.model):
    self.api_mode = "codex_responses"
```

### 2.2 Prompt Caching 自动启用

```python
# file: run_agent.py:787-791

is_openrouter = self._is_openrouter_url()
is_claude = "claude" in self.model.lower()
is_native_anthropic = self.api_mode == "anthropic_messages" and self.provider == "anthropic"
self._use_prompt_caching = (is_openrouter and is_claude) or is_native_anthropic
self._cache_ttl = "5m"  # 5 分钟 TTL，1.25x 写入成本
```

Prompt caching 仅在两种情况下自动启用：
1. 通过 OpenRouter 访问 Claude 模型
2. 直连 Anthropic API

### 2.3 模型元数据预热

对于 OpenRouter Provider，构造函数在后台线程预热模型元数据缓存：

```python
# file: run_agent.py:729-733

if self.provider == "openrouter" or self._is_openrouter_url():
    threading.Thread(
        target=lambda: fetch_model_metadata(),  # 缓存 1 小时
        daemon=True,
    ).start()
```

---

## 3. 迭代预算机制

`IterationBudget` 是一个线程安全的计数器，控制 Agent 的工具调用轮次上限：

```python
# file: run_agent.py:170-211

class IterationBudget:
    """线程安全的迭代计数器。

    - 父 Agent: max_iterations=90 (默认)
    - 子 Agent: max_iterations=delegation.max_iterations (默认 50)
    - execute_code 迭代通过 refund() 退还，不占用预算
    """
    def __init__(self, max_total: int):
        self.max_total = max_total
        self._used = 0
        self._lock = threading.Lock()

    def consume(self) -> bool:
        """消耗一次迭代。返回 True 表示允许。"""
        with self._lock:
            if self._used >= self.max_total:
                return False
            self._used += 1
            return True

    def refund(self) -> None:
        """退还一次迭代（用于 execute_code 工具）。"""
        with self._lock:
            if self._used > 0:
                self._used -= 1
```

> **设计洞察 -- 预算隔离 vs 预算共享**
>
> 早期设计中父子 Agent 共享同一个 IterationBudget，导致子 Agent 的工具调用会耗尽父 Agent 的预算，在复杂委托场景下提前终止。当前设计中每个子 Agent 获得独立的 `IterationBudget(delegation.max_iterations)`，意味着总迭代次数可以超过父级上限。用户通过 `delegation.max_iterations` 控制每个子 Agent 的预算，而非限制全局总量。`execute_code` 工具的迭代会被退还（`refund()`），因为程序化工具调用不应消耗 LLM 的推理预算。

---

## 4. CLI 与 Gateway 的注入路径对比

### 4.1 CLI 路径

```
cmd_chat(args)
    -> cli_main(**kwargs)
        -> _init_agent(config, args)
            -> resolve_runtime_provider(config)  # 解析 Provider
            -> AIAgent(
                base_url=resolved.base_url,
                api_key=resolved.api_key,
                model=resolved.model,
                provider=resolved.provider,
                api_mode=resolved.api_mode,
                # CLI 特有回调
                clarify_callback=lambda q, c: clarify_callback(cli, q, c),
                tool_progress_callback=cli.show_tool_progress,
                stream_delta_callback=cli.handle_stream_delta,
                ...
               )
```

### 4.2 Gateway 路径

```
gateway/adapter_base.py -> handle_message()
    -> _create_agent_for_message(platform, user_id, message)
        -> resolve_runtime_provider(config)
        -> AIAgent(
            base_url=resolved.base_url,
            api_key=resolved.api_key,
            model=resolved.model,
            provider=resolved.provider,
            api_mode=resolved.api_mode,
            platform="telegram",            # Gateway 特有
            user_id="12345",                # Gateway 特有
            session_id=session_id,          # 从数据库恢复
            # Gateway 特有回调
            clarify_callback=platform_clarify,
            tool_progress_callback=platform_progress,
            status_callback=platform_status,
            ...
           )
```

### 4.3 参数来源对比

```mermaid
flowchart LR
    subgraph CLI["CLI 路径"]
        A1["argparse args"] --> M1["model/provider/toolsets"]
        C1["config.yaml"] --> M1
        CB1["callbacks.py"] --> K1["clarify/approval/secret"]
        PT1["prompt_toolkit"] --> K1
    end
    
    subgraph GW["Gateway 路径"]
        MSG["Platform 消息"] --> M2["platform/user_id"]
        C2["config.yaml"] --> M2
        DB["SessionDB"] --> S2["session_id/resume"]
        PA["Platform Adapter"] --> K2["platform 回调"]
    end
    
    M1 --> AGENT["AIAgent(55 params)"]
    K1 --> AGENT
    M2 --> AGENT
    S2 --> AGENT
    K2 --> AGENT
```

---

## 5. 回调系统详解

### 5.1 clarify_callback

`clarify_callback` 是最关键的回调 -- 它是 Agent 向用户提问的唯一通道：

```python
# file: hermes_cli/callbacks.py:18-63 (简化)

def clarify_callback(cli, question, choices):
    """通过 TUI 提示用户选择。"""
    timeout = CLI_CONFIG.get("clarify", {}).get("timeout", 120)
    response_queue = queue.Queue()

    # 设置 TUI 交互状态
    cli._clarify_state = {
        "question": question,
        "choices": choices,
        "selected": 0,
        "response_queue": response_queue,
    }
    cli._clarify_deadline = _time.monotonic() + timeout

    # 阻塞等待用户响应
    while True:
        result = response_queue.get(timeout=1)
        if result:
            return result
        if _time.monotonic() > cli._clarify_deadline:
            return "Use your best judgement to proceed."
```

### 5.2 approval_callback

`approval_callback` 处理危险命令的审批，提供 4 个选项：

| 选项 | 含义 |
|------|------|
| `once` | 允许本次执行 |
| `session` | 本次会话内允许同类命令 |
| `always` | 永久加入允许列表 (写入 `command_allowlist`) |
| `deny` | 拒绝执行 |

当命令超过 70 字符时，额外提供 `view` 选项查看完整命令文本。

### 5.3 回调的线程安全

`approval_callback` 使用 `cli._approval_lock`（`threading.Lock`）序列化并发的审批请求。这在子 Agent 委托场景下至关重要 -- 多个并行子任务可能同时请求审批：

```python
# file: hermes_cli/callbacks.py:186-242

def approval_callback(cli, command, description):
    lock = getattr(cli, "_approval_lock", None)
    if lock is None:
        cli._approval_lock = threading.Lock()
        lock = cli._approval_lock

    with lock:  # 序列化并发审批
        ...
```

---

## 6. _SafeWriter：守护标准输出

`AIAgent` 构造的第一行代码是 `_install_safe_stdio()`，它用 `_SafeWriter` 包装 `sys.stdout` 和 `sys.stderr`：

```python
# file: run_agent.py:113-167 (简化)

class _SafeWriter:
    """透明的 stdio 包装器，捕获损坏管道的 OSError/ValueError。

    当 Hermes 作为 systemd 服务、Docker 容器或无头守护进程运行时，
    stdout/stderr 管道可能变得不可用。任何 print() 调用都会引发
    OSError，可能导致 Agent 崩溃 -- 特别是 except 处理器中的
    双重故障。
    """
    def write(self, data):
        try:
            return self._inner.write(data)
        except (OSError, ValueError):
            return len(data) if isinstance(data, str) else 0
```

> **设计洞察 -- 防御性编程的层次**
>
> `_SafeWriter` 解决的不是"正常的"异常，而是基础设施级别的故障：管道断裂、线程间的文件句柄关闭竞态。它捕获 `OSError`（I/O 错误）和 `ValueError`（closed file）两种异常，覆盖了 systemd 服务（管道超时）和 ThreadPoolExecutor（线程 teardown 竞态）两种场景。这种"写入失败静默降级"的策略确保了 Agent 核心逻辑不会因为日志输出而崩溃。

---

## 7. 完整初始化时序

```mermaid
sequenceDiagram
    participant CLI as cli_main()
    participant RTP as runtime_provider
    participant AGENT as AIAgent.__init__()
    participant LOG as hermes_logging
    participant META as model_metadata
    
    CLI->>RTP: resolve_runtime_provider(config)
    RTP->>RTP: _get_model_config()
    RTP->>RTP: resolve_provider(provider_name)
    RTP->>RTP: 凭证池查询 / OAuth 刷新
    RTP-->>CLI: {base_url, api_key, api_mode, provider, model}
    
    CLI->>AGENT: AIAgent(55 个参数)
    AGENT->>AGENT: _install_safe_stdio()
    AGENT->>AGENT: api_mode 自动检测（4 级级联）
    AGENT->>AGENT: 模型名归一化
    AGENT->>AGENT: GPT-5.x Responses API 升级检查
    AGENT->>META: 后台线程预热模型元数据
    AGENT->>AGENT: 设置 11 个回调
    AGENT->>AGENT: prompt caching 决策
    AGENT->>AGENT: 创建 IterationBudget
    AGENT->>LOG: setup_logging(hermes_home)
    AGENT->>AGENT: 初始化活动追踪器
    AGENT-->>CLI: Agent 就绪
```

---

## 要点回顾

| 概念 | 细节 |
|------|------|
| 参数总数 | 55 个，分 7 组：模型连接(8)、行为控制(9)、工具(4)、回调(11)、Provider 路由(6)、会话(8)、高级(9) |
| 两条注入路径 | CLI 路径（argparse + callbacks.py）和 Gateway 路径（平台消息 + 适配器回调） |
| api_mode 检测 | 4 级级联：显式参数 > Provider 标识 > URL 模式匹配 > 默认 chat_completions |
| 回调系统 | 11 个回调参数，CLI 用 prompt_toolkit TUI 实现，Gateway 用平台消息 API 实现 |
| 迭代预算 | 父子 Agent 独立预算，execute_code 可退还，线程安全 |
| _SafeWriter | 防御管道断裂和线程竞态，确保 stdio 故障不会崩溃 Agent |

---

[上一篇: <- 1.2 配置系统](./12-config-system.md)

[返回章节目录](./README.md) | [下一章: c02 Agent 核心引擎 ->](../c02-agent-core/README.md)
