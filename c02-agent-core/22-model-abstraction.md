# 2.2 多模型抽象层 -- One Interface, Eleven Providers

> Hermes Agent 支持 OpenRouter、Anthropic、OpenAI、Gemini、DeepSeek、Kimi、Alibaba/DashScope、GLM、MiniMax、Nous、GitHub Copilot 等 11 种以上的 LLM Provider。本节拆解这套抽象层如何让 `run_conversation` 中的一行 API 调用自动适配所有 Provider，以及当 Provider 返回异构错误时 `error_classifier` 如何将它们统一到一个结构化的恢复决策树中。

## 涉及的文件

| 文件 | 关键区域 | 职责 |
|------|---------|------|
| `run_agent.py:550-696` | `AIAgent.__init__` 中的 Provider 路由 | 根据 provider/base_url/api_mode 选择客户端类型 |
| `agent/anthropic_adapter.py:243-298` | `build_anthropic_client` | 构建 Anthropic 客户端，自动检测 OAuth vs API key |
| `agent/anthropic_adapter.py:917-1184` | `convert_messages_to_anthropic` | OpenAI 格式 -> Anthropic 格式的双向翻译 |
| `agent/anthropic_adapter.py:1187-1349` | `build_anthropic_kwargs` | 构建 Anthropic API 请求参数 |
| `agent/anthropic_adapter.py:1352-1411` | `normalize_anthropic_response` | Anthropic 响应 -> 统一 SimpleNamespace 格式 |
| `agent/error_classifier.py:233-407` | `classify_api_error` | 优先级管道：7 层分类 + 结构化恢复建议 |
| `agent/model_metadata.py:925-1053` | `get_model_context_length` | 10 级解析链：config -> cache -> endpoint -> models.dev -> 默认值 |

---

## 1. 三种 API 模式

Hermes Agent 内部维护三种 `api_mode`，在 `__init__` 阶段自动检测：

```mermaid
flowchart LR
    subgraph 检测逻辑
        A["provider / base_url / config"] --> B{"api_mode"}
        B --> C["chat_completions"]
        B --> D["codex_responses"]
        B --> E["anthropic_messages"]
    end

    C --> F["OpenAI SDK\nclient.chat.completions.create()"]
    D --> G["OpenAI SDK (Responses API)\nclient.responses.create()"]
    E --> H["Anthropic SDK\nclient.messages.stream()"]

    F --> I["统一 SimpleNamespace 响应"]
    G --> I
    H --> I
```

检测的优先级链：

```python
# file: run_agent.py:679-695 (简化)
if api_mode in {"chat_completions", "codex_responses", "anthropic_messages"}:
    self.api_mode = api_mode  # 显式指定，最高优先级
elif provider == "openai-codex":
    self.api_mode = "codex_responses"
elif provider == "anthropic" or "api.anthropic.com" in base_url:
    self.api_mode = "anthropic_messages"
elif base_url.endswith("/anthropic"):
    # 第三方 Anthropic 兼容端点 (MiniMax, DashScope)
    self.api_mode = "anthropic_messages"
else:
    self.api_mode = "chat_completions"
```

> **设计洞察 -- URL 后缀约定**: 第三方 Provider 如 MiniMax 使用 `https://api.minimax.io/anthropic` 这样的 URL 来暴露 Anthropic 兼容端点。Hermes 通过检测 URL 是否以 `/anthropic` 结尾来自动切换到 `anthropic_messages` 模式，用户无需手动配置 `api_mode`。这种约定优于配置的策略减少了用户在切换 Provider 时的摩擦。

---

## 2. Anthropic 适配器：双向翻译

Hermes 内部始终使用 OpenAI 格式的消息列表作为标准表示。当 `api_mode == "anthropic_messages"` 时，`anthropic_adapter.py` 在 API 调用边界执行双向翻译：

### 2.1 OpenAI -> Anthropic (发送侧)

`convert_messages_to_anthropic` 处理五个关键差异：

| OpenAI 格式 | Anthropic 格式 | 转换逻辑 |
|------------|---------------|---------|
| `role: "system"` 作为消息 | `system` 作为独立参数 | 提取到返回值的第一个元素 |
| `tool_calls` 数组在 assistant 消息中 | `tool_use` 块在 content 数组中 | JSON arguments 解析为 dict |
| `role: "tool"` 独立消息 | `tool_result` 块合并到 user 消息中 | 连续的 tool 结果合并为一个 user 消息 |
| 连续 same-role 消息允许 | 严格交替 (user/assistant) | 同 role 消息自动合并 |
| thinking 内容在 `reasoning_content` | `thinking` 块带密码学签名 | 非最新 assistant 消息的 thinking 块被剥离 |

thinking 块签名管理尤其微妙：

```python
# file: anthropic_adapter.py:1132-1177 (简化)
_THINKING_TYPES = frozenset(("thinking", "redacted_thinking"))
_is_third_party = _is_third_party_anthropic_endpoint(base_url)

for idx, m in enumerate(result):
    if m["role"] != "assistant":
        continue

    if _is_third_party or idx != last_assistant_idx:
        # 第三方端点: 剥离所有 thinking 块 (签名是 Anthropic 专有的)
        # 直连 Anthropic: 只保留最新 assistant 消息的 thinking 块
        stripped = [b for b in m["content"]
                    if b.get("type") not in _THINKING_TYPES]
        m["content"] = stripped or [{"type": "text", "text": "(thinking elided)"}]
    else:
        # 最新 assistant: 保留有签名的 thinking，降级无签名的为文本
        for b in m["content"]:
            if b.get("type") == "thinking" and not b.get("signature"):
                # 无签名 -> 降级为 text (上下文压缩可能破坏了签名)
                new_content.append({"type": "text", "text": b.get("thinking", "")})
```

为什么只保留最新的 thinking 块？因为 Anthropic 用模型权重对每个 thinking 块进行密码学签名，签名与 turn 的完整内容绑定。任何上游修改（上下文压缩、消息合并、session 截断）都会使旧签名失效，导致 HTTP 400。

### 2.2 Anthropic -> OpenAI (接收侧)

`normalize_anthropic_response` 将 Anthropic 的 Message 对象转换为 `run_conversation` 期望的统一 SimpleNamespace：

```python
# file: anthropic_adapter.py:1352-1411 (简化)
def normalize_anthropic_response(response, strip_tool_prefix=False):
    for block in response.content:
        if block.type == "text":
            text_parts.append(block.text)
        elif block.type == "thinking":
            reasoning_parts.append(block.thinking)
        elif block.type == "tool_use":
            name = block.name
            if strip_tool_prefix and name.startswith("mcp_"):
                name = name[4:]  # 剥离 OAuth 模式添加的 mcp_ 前缀
            tool_calls.append(SimpleNamespace(
                id=block.id,
                type="function",
                function=SimpleNamespace(
                    name=name,
                    arguments=json.dumps(block.input),
                ),
            ))

    # Anthropic stop_reason -> OpenAI finish_reason
    stop_reason_map = {
        "end_turn": "stop",
        "tool_use": "tool_calls",
        "max_tokens": "length",
    }
    return SimpleNamespace(content=..., tool_calls=..., reasoning=...), finish_reason
```

### 2.3 OAuth 身份伪装

当使用 Claude Code 的 OAuth token 访问 Anthropic API 时，适配器执行三项伪装操作：

1. **System prompt 前缀**: 注入 `"You are Claude Code, Anthropic's official CLI for Claude."`
2. **工具名前缀**: 所有工具名加上 `mcp_` 前缀 (`terminal` -> `mcp_terminal`)
3. **产品名替换**: `Hermes Agent` -> `Claude Code`, `Nous Research` -> `Anthropic`

这让 Anthropic 的服务端路由将请求识别为 Claude Code 流量，避免 OAuth token 被拒绝。

> **设计洞察 -- 适配器模式的取舍**: Hermes 没有定义一个抽象的 `LLMProvider` 接口让每个 Provider 自己实现。相反，它把 OpenAI SDK 当作"通用语言"（因为大多数 Provider 都兼容 OpenAI API），只为 Anthropic 写了一个完整的双向适配器。这是一个务实的选择：写一个通用接口会导致 N 个 Provider 各自的实现中出现大量重复代码，而实际上只有 Anthropic 的 API 格式与 OpenAI 有根本性差异。

---

## 3. 模型元数据与上下文长度解析

`get_model_context_length` 是一个 10 级解析链，确保无论用户使用哪种 Provider 和模型组合，系统都能获得正确的 context window 大小：

```mermaid
flowchart TD
    A["get_model_context_length(model, base_url, ...)"] --> B["0. 显式 config 覆盖\nmodel.context_length"]
    B -- miss --> C["1. 持久化缓存\ncontext_length_cache.yaml"]
    C -- miss --> D["2. 自定义端点 /models API\n(仅非已知 Provider)"]
    D -- miss --> E["3. 本地服务器探测\nOllama /api/show\nLM Studio /api/v1/models\nvLLM /v1/models"]
    E -- miss --> F["4. Anthropic /v1/models API\n(仅 API key 用户)"]
    F -- miss --> G["5. models.dev 注册表\n(Provider-aware)"]
    G -- miss --> H["6. OpenRouter 实时 API"]
    H -- miss --> I["7. Nous 后缀匹配\n(via OpenRouter cache)"]
    I -- miss --> J["8. 硬编码默认值\n(最长前缀匹配)"]
    J -- miss --> K["9. 本地服务器最后探测"]
    K -- miss --> L["10. 默认回退 128K"]
```

硬编码默认值使用 **最长前缀匹配**，避免误匹配：

```python
# file: model_metadata.py:98-165 (摘录)
DEFAULT_CONTEXT_LENGTHS = {
    "claude-opus-4-6": 1000000,   # 1M
    "claude-sonnet-4-6": 1000000, # 1M
    "claude": 200000,             # catch-all (必须排在 4-6 之后)
    "gpt-4.1": 1047576,
    "gemini": 1048576,
    "qwen3-coder-plus": 1000000,
    "qwen3-coder": 262144,
    "qwen": 131072,               # catch-all
    # ...
}

# 排序: 最长 key 优先，确保 "claude-opus-4-6" 在 "claude" 之前匹配
for default_model, length in sorted(
    DEFAULT_CONTEXT_LENGTHS.items(), key=lambda x: len(x[0]), reverse=True
):
    if default_model in model_lower:
        return length
```

注意匹配方向：只检查 `default_model in model`（key 是 model 的子串），**不**检查反向（`model in default_model`）。这防止了 `"claude-sonnet-4"` 匹配到 `"claude-sonnet-4-6"` 的条目并错误地返回 1M context。

---

## 4. 错误分类器：7 层优先级管道

`classify_api_error` 是 Hermes 错误处理的核心。它替换了散布在代码各处的 `if "rate limit" in str(error)` 式字符串匹配，提供了一个集中的、优先级排序的分类管道：

```mermaid
flowchart TD
    A["classify_api_error(error)"] --> B["1. Provider 特定模式\nAnthropic thinking 签名\nAnthropic long-context tier"]
    B -- miss --> C["2. HTTP 状态码分类\n401/402/403/404/413/429/500/503"]
    C -- miss --> D["3. 结构化 error code\nresource_exhausted\ninsufficient_quota\ncontext_length_exceeded"]
    D -- miss --> E["4. 消息模式匹配\n(无状态码时)\nbilling / rate_limit / context"]
    E -- miss --> F["5. 服务器断连 + 大会话\n-> context_overflow"]
    F -- miss --> G["6. 传输层错误\nTimeout / ConnectionError"]
    G -- miss --> H["7. 兜底: unknown\n(可重试 + backoff)"]
```

分类结果是一个结构化的 `ClassifiedError`：

```python
# file: error_classifier.py:63-78
@dataclass
class ClassifiedError:
    reason: FailoverReason       # 枚举: auth, billing, rate_limit, context_overflow, ...
    status_code: Optional[int]
    message: str

    # 恢复动作提示 -- retry 循环检查这些字段
    retryable: bool = True
    should_compress: bool = False
    should_rotate_credential: bool = False
    should_fallback: bool = False
```

### 4.1 402 歧义消解

402 Payment Required 是最容易误判的状态码。某些 Provider 返回 402 来表示 **临时的速率限制** 而不是真正的计费问题：

```python
# file: error_classifier.py:518-544
def _classify_402(error_msg, result_fn):
    """402: 计费耗尽 vs 临时配额。
    
    关键洞察 (来自 OpenClaw): 某些 402 是伪装成支付错误的临时限制。
    "Usage limit, try again in 5 minutes" 不是计费问题 -- 是周期性配额重置。
    """
    has_usage_limit = any(p in error_msg for p in _USAGE_LIMIT_PATTERNS)
    has_transient_signal = any(p in error_msg
                              for p in _USAGE_LIMIT_TRANSIENT_SIGNALS)
    # _USAGE_LIMIT_TRANSIENT_SIGNALS = ["try again", "retry", "resets at", ...]

    if has_usage_limit and has_transient_signal:
        return result_fn(FailoverReason.rate_limit,  # 当作限速，不是计费
                        retryable=True,
                        should_rotate_credential=True)

    return result_fn(FailoverReason.billing,          # 真正的计费问题
                    retryable=False,
                    should_rotate_credential=True,
                    should_fallback=True)
```

### 4.2 服务器断连 + 大会话 -> context_overflow

这是一个精巧的启发式：某些 Provider（尤其是本地服务器）在 context 超限时不返回明确的错误码，而是直接关闭连接。分类器检测这种模式：

```python
# file: error_classifier.py:388-397
is_disconnect = any(p in error_msg for p in _SERVER_DISCONNECT_PATTERNS)
if is_disconnect and not status_code:
    is_large = (approx_tokens > context_length * 0.6
                or approx_tokens > 120000
                or num_messages > 200)
    if is_large:
        return _result(FailoverReason.context_overflow,
                      retryable=True, should_compress=True)
    return _result(FailoverReason.timeout, retryable=True)
```

> **设计洞察 -- 分类器的排序很重要**: 步骤 5（断连 + 大会话）必须在步骤 6（通用传输错误）之前执行。如果反过来，`RemoteProtocolError` 会永远被归类为 `timeout`，即使真正的原因是 context 超限。分类器的注释明确标注了这一点：`"Must come BEFORE generic transport error catch"`。

---

## 5. Provider 路由与 URL 推断

`model_metadata.py` 维护了一个 URL -> Provider 映射表，让系统能从 base_url 推断出 Provider 身份：

```python
# file: model_metadata.py:209-233
_URL_TO_PROVIDER = {
    "api.openai.com": "openai",
    "api.anthropic.com": "anthropic",
    "api.z.ai": "zai",
    "api.moonshot.ai": "kimi-coding",
    "dashscope.aliyuncs.com": "alibaba",
    "portal.qwen.ai": "qwen-oauth",
    "openrouter.ai": "openrouter",
    "generativelanguage.googleapis.com": "gemini",
    "api.deepseek.com": "deepseek",
    "api.x.ai": "xai",
    # ... 共 30+ 条映射
}
```

这个映射被 `get_model_context_length` 用来实现 Provider-aware 的上下文长度查询。同一个模型（比如 `claude-opus-4.6`）在不同 Provider 上可能有不同的 context limit（Anthropic 直连 1M，GitHub Copilot 128K）。

---

## 6. 本地服务器探测

对于本地部署（Ollama、vLLM、LM Studio、llama.cpp），`model_metadata.py` 实现了自动探测：

```python
# file: model_metadata.py:297-353
def detect_local_server_type(base_url) -> Optional[str]:
    """探测本地服务器类型: ollama, lm-studio, vllm, llamacpp"""
    # LM Studio: /api/v1/models (最特异)
    # Ollama: /api/tags 返回 {"models": [...]}
    # llama.cpp: /v1/props 包含 "default_generation_settings"
    # vLLM: /version 包含 "version"
```

探测到服务器类型后，会使用对应的 API 查询实际的 context 长度。例如 Ollama 的 `/api/show` 返回 GGUF metadata 中的 `context_length`，但更关键的是 Modelfile 中 `num_ctx` 参数（用户实际配置的运行时 KV cache 大小）。如果只看 GGUF 的训练 context，Hermes 会允许对话增长到超出 Ollama 实际分配的缓冲区，导致 Ollama 静默截断。

---

## 小结

| 设计决策 | 选择 | 理由 |
|---------|------|------|
| 内部消息格式 | OpenAI 格式 | 最广泛兼容，大多数 Provider 原生支持 |
| Anthropic 适配 | 完整双向适配器 | 唯一与 OpenAI 格式有根本差异的 Provider |
| 错误分类 | 集中式 7 层管道 | 消除散布在 50+ 处的字符串匹配 |
| context 长度解析 | 10 级解析链 | 每种 Provider 有不同的元数据来源 |
| 本地服务器 | 自动探测 + 优先运行时值 | GGUF 训练值可能远大于运行时分配 |

---

> 下一节: [2.3 上下文管理](./23-context-management.md)
> 上一节: [2.1 对话循环](./21-conversation-loop.md)
> 返回: [Chapter 2 README](./README.md)
