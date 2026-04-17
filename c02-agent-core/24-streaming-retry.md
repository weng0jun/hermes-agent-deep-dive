# 2.4 流式响应与重试 -- Staying Alive on Unreliable Networks

> LLM API 调用的持续时间可以从 2 秒到 10 分钟不等。在这段时间里，TCP 连接可能中断、Provider 可能过载、API key 可能过期。本节拆解 Hermes Agent 如何用流式传输保持实时交互感、用 stale 检测发现死连接、用 jittered backoff 避免重试风暴、以及用 fallback chain 在 Provider 之间切换。

## 涉及的文件

| 文件 | 关键区域 | 职责 |
|------|---------|------|
| `run_agent.py:5049-5257` | `_call_chat_completions` | Chat Completions 流式处理 |
| `run_agent.py:5259-5314` | `_call_anthropic` | Anthropic Messages API 流式处理 |
| `run_agent.py:5316-5451` | `_call` (内部 retry wrapper) | 流级别重试：最多 3 次 |
| `run_agent.py:5457-5536` | Stale stream 检测 | 外部监控线程，超时后杀死连接 |
| `run_agent.py:5793-5868` | `_try_recover_primary_transport` | 主 Provider 传输层恢复 |
| `run_agent.py:8237-9400` | API 错误恢复主逻辑 | 分类 -> 恢复策略 -> retry/compress/fallback |
| `agent/retry_utils.py:19-57` | `jittered_backoff` | 去相关指数退避 |
| `agent/error_classifier.py:24-57` | `FailoverReason` 枚举 | 13 种错误原因分类 |

---

## 1. 流式架构：线程 + 监控

Hermes 的流式 API 调用不是简单的 `for chunk in stream`。它使用一个**双线程架构**：一个 daemon 线程执行实际的流式读取，主线程每 300ms 轮询一次，同时执行 stale 检测和中断处理。

```mermaid
sequenceDiagram
    participant Main as 主线程 (run_conversation)
    participant Worker as Daemon 线程 (_call)
    participant Provider as LLM Provider
    participant Display as 显示层 (callbacks)

    Main->>Worker: threading.Thread(target=_call).start()
    Worker->>Provider: client.chat.completions.create(stream=True)
    
    loop 每 300ms
        Main->>Main: t.join(timeout=0.3)
        Main->>Main: 检查 stale timeout
        Main->>Main: 检查 interrupt
    end

    loop 流式事件
        Provider->>Worker: SSE chunk (delta)
        Worker->>Worker: 更新 last_chunk_time
        Worker->>Display: stream_delta_callback(text)
        Worker->>Display: reasoning_callback(thinking)
        Worker->>Display: tool_gen_started(name)
    end

    Provider->>Worker: finish_reason = stop
    Worker->>Main: result["response"] = mock_response
    Main->>Main: t.join() 完成
```

为什么用单独的线程？因为 `httpx` 的流式读取是阻塞的。如果在主线程中读取，中断请求（用户发了新消息）无法被响应 -- 系统会一直等到当前 chunk 到达或超时。双线程架构让主线程保持响应性。

---

## 2. 三层超时体系

流式传输有三个独立的超时层：

```python
# file: run_agent.py:5052-5053, 5457
_base_timeout = float(os.getenv("HERMES_API_TIMEOUT", 1800.0))        # 30 分钟
_stream_read_timeout = float(os.getenv("HERMES_STREAM_READ_TIMEOUT", 120.0))  # 2 分钟
_stream_stale_timeout = float(os.getenv("HERMES_STREAM_STALE_TIMEOUT", 180.0)) # 3 分钟
```

| 超时 | 默认值 | 层级 | 用途 |
|------|--------|------|------|
| `HERMES_API_TIMEOUT` | 1800s (30 min) | httpx write/pool | 整个 HTTP 事务的最大持续时间 |
| `HERMES_STREAM_READ_TIMEOUT` | 120s (2 min) | httpx read | 两个 SSE chunk 之间的最大等待时间 |
| `HERMES_STREAM_STALE_TIMEOUT` | 180s (3 min) | 应用层 | 没有任何实质性数据的最大静默时间 |

三者的区别：`read_timeout` 在 httpx 传输层工作，检测的是 TCP 层面的数据到达；`stale_timeout` 在应用层工作，检测的是 SSE 流中是否有 **有意义的** chunk（某些 Provider 发送 keepalive ping 保持连接存活，但不传递任何模型输出）。

### 本地服务器自适应

对于本地部署的 LLM（Ollama、vLLM、llama.cpp），大 context 的 prefill 阶段可能需要数分钟才能产生第一个 token。系统自动调整超时：

```python
# file: run_agent.py:5058-5063 (简化)
if _stream_read_timeout == 120.0 and is_local_endpoint(self.base_url):
    _stream_read_timeout = _base_timeout  # 提升到 30 分钟
    # 除非用户显式设置了 HERMES_STREAM_READ_TIMEOUT

# file: run_agent.py:5461-5476 (简化)
if _stream_stale_timeout_base == 180.0 and is_local_endpoint(self.base_url):
    _stream_stale_timeout = float("inf")  # 完全禁用 stale 检测
else:
    # 大 context 时动态扩展
    if _est_tokens > 100_000:
        _stream_stale_timeout = max(_stream_stale_timeout_base, 300.0)
    elif _est_tokens > 50_000:
        _stream_stale_timeout = max(_stream_stale_timeout_base, 240.0)
```

> **设计洞察 -- 检测条件的精细控制**: 注意 `if _stream_read_timeout == 120.0` -- 只在用户**没有**手动设置 `HERMES_STREAM_READ_TIMEOUT` 时才自动调整（检查是否还是默认值 120）。如果用户显式设置了 60 秒，说明他们有自己的理由，系统不应该覆盖。这是一个"默认值智能，显式值优先"的模式。

---

## 3. Stale Stream 检测与恢复

stale 检测在主线程的轮询循环中执行：

```python
# file: run_agent.py:5480-5518 (简化)
t = threading.Thread(target=_call, daemon=True)
t.start()

while t.is_alive():
    t.join(timeout=0.3)

    _stale_elapsed = time.time() - last_chunk_time["t"]
    if _stale_elapsed > _stream_stale_timeout:
        logger.warning(
            "Stream stale for %.0fs -- no chunks received. Killing connection.",
            _stale_elapsed,
        )
        # 1. 杀死当前请求的客户端
        rc = request_client_holder.get("client")
        if rc is not None:
            self._close_request_openai_client(rc, reason="stale_stream_kill")

        # 2. 重建主客户端连接池 (可能有死 socket)
        self._replace_primary_openai_client(reason="stale_stream_pool_cleanup")

        # 3. 重置计时器，防止重复杀死
        last_chunk_time["t"] = time.time()
```

杀死连接后，daemon 线程中的 `_call` 函数会收到一个异常（通常是 `ConnectionError` 或 `RemoteProtocolError`），进入内部的流级别重试循环。

---

## 4. 流级别重试

`_call` 函数内部有一个独立的重试循环，处理 **传输层** 错误（超时、连接断开、SSE 错误事件）：

```python
# file: run_agent.py:5316-5451 (简化)
def _call():
    _max_stream_retries = int(os.getenv("HERMES_STREAM_RETRIES", 2))

    for _stream_attempt in range(_max_stream_retries + 1):
        try:
            if self.api_mode == "anthropic_messages":
                result["response"] = _call_anthropic()
            else:
                result["response"] = _call_chat_completions()
            return  # 成功

        except Exception as e:
            if deltas_were_sent["yes"]:
                # 已经有 token 发送到用户 -- 不重试
                result["error"] = e
                return

            _is_timeout = isinstance(e, (ReadTimeout, ConnectTimeout, PoolTimeout))
            _is_conn_err = isinstance(e, (ConnectError, RemoteProtocolError, ...))
            _is_sse_conn_err = _detect_sse_connection_error(e)

            if _is_timeout or _is_conn_err or _is_sse_conn_err:
                if _stream_attempt < _max_stream_retries:
                    # 清理旧客户端，重建连接池
                    self._close_request_openai_client(stale, reason="stream_retry")
                    self._replace_primary_openai_client(reason="stream_retry_pool")
                    continue  # 重试
```

关键决策：**如果已经有 delta 发送到用户，不重试**。因为用户已经看到了部分响应，重试会导致从头开始，产生重复内容。此时让错误传播到主循环的 retry 逻辑，由那里决定是否需要一个全新的 API 调用。

### SSE 错误事件检测

OpenRouter 等代理在上游连接中断时，不是关闭 SSE 流，而是发送一个包含错误信息的 SSE 事件。OpenAI SDK 会将其解析为 `APIError`（没有 status_code），而不是传输层错误。系统通过关键词检测来识别这种情况：

```python
# file: run_agent.py:5361-5376 (简化)
_SSE_CONN_PHRASES = (
    "connection lost", "connection reset", "connection closed",
    "network error", "upstream connect error", "peer closed",
)
_is_sse_conn_err = (
    isinstance(e, APIError)
    and not getattr(e, "status_code", None)
    and any(phrase in str(e).lower() for phrase in _SSE_CONN_PHRASES)
)
```

> **设计洞察 -- 错误来源的不对称性**: SSE 连接错误通过 `APIError` 而不是 `ConnectionError` 到达，因为从 HTTP 层面看连接是正常的（200 OK 已返回，SSE 流正在传输）。只是流中的一个事件说"连接断了"。如果不检测这种模式，这类错误会被归类为"API 格式错误"而非"传输中断"，导致系统不重试。

---

## 5. Jittered Backoff：去相关重试

当多个 gateway 会话同时遇到 Provider 限速并在同一时刻重试，会产生"雷鸣群"效应。`jittered_backoff` 通过随机抖动来去相关：

```python
# file: retry_utils.py:19-57
def jittered_backoff(
    attempt: int,
    *,
    base_delay: float = 5.0,
    max_delay: float = 120.0,
    jitter_ratio: float = 0.5,
) -> float:
    global _jitter_counter
    with _jitter_lock:
        _jitter_counter += 1
        tick = _jitter_counter

    exponent = max(0, attempt - 1)
    delay = min(base_delay * (2 ** exponent), max_delay)
    # delay 序列: 5s, 10s, 20s, 40s, 80s, 120s (cap)

    # 种子: 时间 + 单调计数器的异或
    # 即使时钟精度低 (容器环境)，计数器也确保不同调用得到不同种子
    seed = (time.time_ns() ^ (tick * 0x9E3779B9)) & 0xFFFFFFFF
    rng = random.Random(seed)
    jitter = rng.uniform(0, jitter_ratio * delay)
    # jitter 范围: [0, delay * 0.5]

    return delay + jitter
    # 最终: attempt 1 = [5.0, 7.5]s
    #        attempt 2 = [10.0, 15.0]s
    #        attempt 3 = [20.0, 30.0]s
```

`0x9E3779B9` 是黄金比例的 32 位近似值（Knuth 的乘法散列常数），与单调计数器异或后产生均匀分布的种子，即使两次调用发生在同一纳秒。

---

## 6. Fallback Chain：多 Provider 切换

当主 Provider 不可用时，系统按配置的 `fallback_providers` 链依次尝试：

```mermaid
flowchart LR
    A["Primary: Claude Opus 4.6\n(Anthropic)"] -- "429/billing/timeout" --> B["Fallback 1: Claude Sonnet 4.6\n(OpenRouter)"]
    B -- "429/billing/timeout" --> C["Fallback 2: GPT-4.1\n(OpenAI)"]
    C -- "exhausted" --> D["错误返回"]
```

切换逻辑在主循环的错误恢复路径中：

```python
# file: run_agent.py:9177-9198 (简化)
is_rate_limited = classified.reason in (
    FailoverReason.rate_limit,
    FailoverReason.billing,
)

if is_rate_limited and self._fallback_index < len(self._fallback_chain):
    # 先检查 credential pool 是否还有可用凭据
    pool_may_recover = pool is not None and pool.has_available()
    if not pool_may_recover:
        if self._try_activate_fallback():
            retry_count = 0          # 重置 retry 计数
            compression_attempts = 0 # 重置压缩计数
            continue                 # 用新 Provider 重新尝试
```

注意 `pool_may_recover` 检查：如果 credential pool 中还有未尝试的 API key，不急着切换 Provider -- 先轮换凭据。这避免了在一个 API key 被限速时就放弃整个 Provider。

### Primary Transport Recovery

在 fallback 之前，对于传输层错误（非限速、非计费），系统先尝试**重建主客户端**：

```python
# file: run_agent.py:5793-5868 (简化)
def _try_recover_primary_transport(self, api_error, *, retry_count, max_retries):
    """在 fallback 之前，先尝试重建主 Provider 的连接。

    仅对传输层错误 (Timeout, ConnectionError) 有效。
    跳过聚合器 Provider (OpenRouter, Nous) -- 它们自己管理重试。
    """
    if self._fallback_activated:
        return False
    if error_type not in self._TRANSIENT_TRANSPORT_ERRORS:
        return False
    if self._is_openrouter_url():
        return False  # 聚合器自有重试基础设施

    # 关闭旧客户端 -> 从 primary snapshot 重建 -> 等待 -> 返回 True
    self.client = self._create_openai_client(
        dict(rt["client_kwargs"]), reason="primary_recovery", shared=True,
    )
    wait_time = min(3 + retry_count, 8)
    time.sleep(wait_time)
    return True
```

> **设计洞察 -- 聚合器 vs 直连的不同策略**: OpenRouter 和 Nous 这类聚合器在服务端已经有 Provider 间的负载均衡和重试。如果我们的重试用完了仍然不行，说明问题不在客户端连接池 -- 多建一个连接不会有帮助。但对于直连 Provider（自建 API、Z.AI、Anthropic 直连），TCP 连接可能因为临时的网络抖动而死掉，重建客户端就能恢复。

---

## 7. 错误恢复全景

将 2.2 节的 `error_classifier` 和本节的重试/fallback 机制结合，完整的恢复决策树：

```mermaid
flowchart TD
    E["API 错误发生"] --> CL["classify_api_error()"]
    CL --> R{"classified.reason?"}
    
    R -- "auth (401/403)" --> AUTH["尝试刷新凭据\nCodex / Anthropic OAuth / Nous"]
    AUTH -- success --> RETRY["重试 (不计入 retry_count)"]
    AUTH -- fail --> FALLBACK["切换 fallback Provider"]
    
    R -- "rate_limit (429)" --> POOL{"credential pool\n有可用 key?"}
    POOL -- yes --> ROTATE["轮换 API key"]
    ROTATE --> RETRY
    POOL -- no --> FALLBACK
    
    R -- "billing (402)" --> FALLBACK
    
    R -- "context_overflow" --> COMPRESS["压缩上下文"]
    COMPRESS -- success --> RETRY
    COMPRESS -- "max attempts" --> ABORT["返回错误"]
    
    R -- "thinking_signature" --> STRIP["剥离所有 thinking 块"]
    STRIP --> RETRY
    
    R -- "timeout / server_error" --> BACKOFF["jittered_backoff()"]
    BACKOFF --> INC["retry_count += 1"]
    INC --> CHECK{"retry_count >= 3?"}
    CHECK -- no --> RETRY
    CHECK -- yes --> TRANSPORT["_try_recover_primary_transport"]
    TRANSPORT -- success --> RETRY
    TRANSPORT -- fail --> FALLBACK
    
    FALLBACK -- "chain available" --> SWITCH["激活下一个 fallback"]
    SWITCH --> RETRY
    FALLBACK -- "chain exhausted" --> ABORT
    
    R -- "format_error (4xx)" --> FALLBACK
    R -- "model_not_found" --> FALLBACK
```

恢复动作的优先级：
1. **凭据刷新** -- 最轻量，不改变任何状态
2. **凭据轮换** -- 使用同一 Provider 的另一个 API key
3. **上下文压缩** -- 缩小请求体，同一 Provider 重试
4. **主 Provider 传输恢复** -- 重建连接池
5. **Fallback 切换** -- 最后手段，切换到不同 Provider

---

## 8. Anthropic 特殊处理

Anthropic 的流式 API 与 OpenAI 有两个显著差异：

### 8.1 事件驱动 vs Chunk 驱动

OpenAI 的流式返回是 delta chunk（内容增量），Anthropic 返回的是类型化事件：

```python
# file: run_agent.py:5272-5314 (简化)
with self._anthropic_client.messages.stream(**api_kwargs) as stream:
    for event in stream:
        last_chunk_time["t"] = time.time()

        event_type = getattr(event, "type", None)

        if event_type == "content_block_start":
            block = getattr(event, "content_block", None)
            if block.type == "tool_use":
                self._fire_tool_gen_started(block.name)

        elif event_type == "content_block_delta":
            delta = getattr(event, "delta", None)
            if delta.type == "text_delta":
                self._fire_stream_delta(delta.text)
            elif delta.type == "thinking_delta":
                self._fire_reasoning_delta(delta.thinking)

    return stream.get_final_message()  # 返回完整的 Message 对象
```

### 8.2 OAuth Token 自动刷新

Anthropic OAuth token 有过期时间。在每次 API 调用之前，系统检查并按需刷新：

```python
# file: run_agent.py:5325 (在 _call 内部)
if self.api_mode == "anthropic_messages":
    self._try_refresh_anthropic_client_credentials()
    result["response"] = _call_anthropic()
```

刷新逻辑在 `anthropic_adapter.py` 中，使用 Anthropic 的 OAuth token 端点，并将新 token 写回 `~/.claude/.credentials.json`。

---

## 小结

| 层级 | 机制 | 默认参数 | 可配置 |
|------|------|---------|--------|
| HTTP 传输 | httpx Timeout | connect=30s, read=120s, write=1800s | `HERMES_API_TIMEOUT`, `HERMES_STREAM_READ_TIMEOUT` |
| 流式监控 | Stale 检测线程 | 180s (大 context 自动扩展到 240-300s) | `HERMES_STREAM_STALE_TIMEOUT` |
| 流级别重试 | 内部 for 循环 | 最多 3 次 | `HERMES_STREAM_RETRIES` |
| API 级别重试 | 外部 while 循环 | 最多 3 次 + jittered backoff | 代码内置 |
| 凭据恢复 | 刷新 / 轮换 | 每种类型尝试一次 | credential pool 配置 |
| 传输恢复 | 重建客户端 | 等待 3-8 秒 | 代码内置 |
| Provider 切换 | Fallback chain | 按配置顺序 | `fallback_providers` 配置 |

每一层只处理自己能处理的错误，处理不了就向上传播。这种分层策略确保了简单的网络抖动在底层就被消化（流级别重试），而真正的 Provider 故障才触发上层的 fallback 切换。

---

> 上一节: [2.3 上下文管理](./23-context-management.md)
> 返回: [Chapter 2 README](./README.md)
> 下一章: [c03 -- 工具系统](../c03-tool-system/README.md)
