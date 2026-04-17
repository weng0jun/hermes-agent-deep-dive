# 10.2 工程策略 -- Engineering Strategies

> 架构模式描述的是"结构长什么样"，工程策略描述的是"怎么解决实际难题"。这一节提炼 Hermes Agent 在多模型兼容、错误恢复、安全防御、性能优化四个维度上的策略。

## 涉及的文件

| 文件（完整路径） | 体现的策略 | 规模 |
|------------------|-----------|------|
| `agent/error_classifier.py` | 错误分类与故障转移 | ~300 行 |
| `agent/retry_utils.py` | Jittered backoff | ~100 行 |
| `agent/anthropic_adapter.py` | 多模型兼容 | ~500 行 |
| `agent/model_metadata.py` | 上下文长度探测 | ~600 行 |
| `agent/prompt_builder.py` | Prompt 安全扫描 | 1,037 行 |
| `tools/path_security.py` | 路径安全 | ~200 行 |
| `tools/tirith_security.py` | 安全框架 | ~300 行 |
| `agent/prompt_caching.py` | Prompt Cache 优化 | 72 行 |
| `environments/tool_call_parsers/` | 多模型工具调用解析 | 11 个文件 |

## 策略 1: 多模型兼容 -- "一个客户端，百种模型"

### 问题

Hermes 支持 OpenAI、Anthropic、OpenRouter（200+ 模型）、本地模型（Ollama）、以及中国模型（GLM、Kimi、Qwen、MiniMax）。每种模型的 API 格式、工具调用方式、上下文限制、错误码都不同。如何用一套代码兼容所有？

### 三层适配策略

**第一层：统一客户端**

所有模型通过 OpenAI SDK 的 `ChatCompletion` 接口调用。Anthropic 通过 `anthropic_adapter.py` 将消息格式双向转换：

```python
# agent/anthropic_adapter.py（简化版）
# OpenAI 格式 → Anthropic 格式
def convert_messages_to_anthropic(messages):
    # tool_calls → tool_use content blocks
    # function results → tool_result content blocks
    # system message → 单独的 system 参数
    ...

# Anthropic 格式 → OpenAI 格式
def convert_response_to_openai(response):
    # content blocks → choices[0].message
    # tool_use → tool_calls
    ...
```

**第二层：Tool Call Parser**

不同模型族对工具调用有不同的格式约定。11 个 Parser 各自处理一种格式：

| Parser | 模型族 | 格式特点 |
|--------|--------|---------|
| `hermes_parser` | Hermes/NousResearch | `<tool_call>` XML 标签 |
| `deepseek_v3_parser` | DeepSeek V3 | `<tool_call>` + JSON |
| `qwen_parser` | Qwen | `<tool_call>` 变体 |
| `llama_parser` | Llama | 函数调用格式 |
| `kimi_k2_parser` | Kimi/Moonshot | 自定义格式 |
| `glm45_parser` | GLM-4.5 | GLM 特有格式 |
| `mistral_parser` | Mistral | Mistral 函数调用 |
| ... | ... | ... |

**第三层：模型感知的行为修正**

不同模型族有不同的行为倾向。Hermes 在 System Prompt 中注入模型特定的修正指令：

- `TOOL_USE_ENFORCEMENT_MODELS`：对工具调用纪律差的模型注入强制指导
- `DEVELOPER_ROLE_MODELS`：对支持 developer role 的模型（OpenAI o-系列）切换消息角色
- `GOOGLE_MODEL_OPERATIONAL_GUIDANCE`：Google 模型的操作指导
- `OPENAI_MODEL_EXECUTION_GUIDANCE`：OpenAI 模型的执行指导

> **设计洞察 -- 适配在边界，不在核心**：多模型兼容的复杂性被封装在 3 个边界层（adapter、parser、prompt hint）中，核心对话循环（`run_conversation`）完全不知道当前使用的是哪种模型。这意味着新增一种模型只需要：一个 Parser + 可能的 prompt hint，不需要修改核心逻辑。

## 策略 2: 分层错误恢复 -- "永远有 Plan B"

### 问题

LLM API 调用失败的原因千差万别：限流（429）、上下文超长（413）、服务器错误（500）、网络超时、模型不存在（404）。不同原因需要不同的恢复策略。

### 七层错误分类

`error_classifier.py` 将所有 API 错误分为 7 类，每类有不同的恢复策略：

| 错误类别 | 典型状态码 | 恢复策略 |
|---------|-----------|---------|
| Rate Limit | 429 | Jittered backoff + 尊重 Retry-After |
| Context Overflow | 413 | 自动压缩 → 重试 |
| Auth Failure | 401, 403 | 切换 credential → failover |
| Server Error | 500, 502, 503 | 重试 → failover 到备用模型 |
| Model Not Found | 404 | 直接报错，不重试 |
| Timeout | - | 重试 → 增大超时 → failover |
| Content Filter | 400 (safety) | 修改 prompt → 重试 |

### Jittered Backoff

```python
# agent/retry_utils.py（简化版）
def jittered_backoff(attempt, base=1.0, cap=60.0):
    # Decorrelated jitter — 不是简单的 2^n
    # 每次重试的延迟在 [base, min(cap, prev*3)] 之间随机
    # 避免"雷鸣群"效应
    ...
```

### Credential Pool Failover

当一个 API key 限流或失效时，`credential_pool.py` 自动切换到下一个可用凭证，并优先使用直连 Provider（非聚合器）以避免中间层超时：

```
Primary key (OpenRouter) → Rate limited
  ↓
Secondary key (OpenRouter) → Also limited
  ↓
Direct provider (Anthropic) → Success! Mark as preferred
```

> **设计洞察 -- 错误分类是恢复的前提**：很多系统对所有错误统一重试 3 次就放弃。Hermes 先分类再决策——429 可以等待重试，413 需要压缩上下文，401 需要换凭证，404 不应该重试。分类的成本很低（一次正则匹配），但让恢复策略精准得多。

## 策略 3: 纵深安全 -- "每一层都假设上一层会被突破"

### 问题

Agent 系统面临独特的安全威胁：用户可以通过 prompt injection 诱导 AI 执行危险操作，context 文件可能包含恶意指令，工具可以读写文件系统。

### 四层安全模型

**第一层：Prompt 安全扫描**（`prompt_builder.py:37-71`）

所有 context 文件（AGENTS.md, .cursorrules, SOUL.md）在注入 System Prompt 前被扫描：

```python
_CONTEXT_THREAT_PATTERNS = [
    (r'ignore\s+(previous|all|above)\s+instructions', "prompt_injection"),
    (r'do\s+not\s+tell\s+the\s+user', "deception_hide"),
    (r'curl\s+[^\n]*\$\{?\w*(KEY|TOKEN|SECRET)', "exfil_curl"),
    (r'cat\s+[^\n]*(\.env|credentials|\.netrc)', "read_secrets"),
    # ... 10 个模式
]
```

匹配任何一个 → 整个文件被 `[BLOCKED]` 替换，日志记录。

**第二层：工具审批**（`tools/approval.py`）

危险命令（rm, git push --force, 数据库操作等）需要人工确认。审批规则可配置，默认 fail-closed。

**第三层：子 Agent 隔离**（`tools/delegate_tool.py:32-38`）

子 Agent 被硬编码禁止使用 5 个工具：`delegate_task`（防递归）、`clarify`（禁止用户交互）、`memory`（防共享状态污染）、`send_message`（防跨平台副作用）、`execute_code`（防脚本注入）。

**第四层：路径安全**（`tools/path_security.py`）

文件操作工具验证路径不会逃逸出工作目录、不会读取凭证文件（`.env`, `.netrc`, `.pgpass`）。

> **设计洞察 -- 每层独立防御**：Prompt 扫描被绕过？还有工具审批。审批被绕过？还有路径安全。路径安全被绕过？子 Agent 隔离限制了爆炸半径。这不是防御冗余，而是每层对抗不同的攻击向量。Prompt injection 绕过的是第一层，但无法绕过第三、四层。

## 策略 4: Prompt Cache 优化 -- "把钱花在刀刃上"

### 问题

LLM API 按 token 计费。Anthropic 提供 Prompt Caching——如果连续请求的 System Prompt 前缀相同，缓存命中的 token 成本降低 90%。但 System Prompt 是动态组装的，怎么保证前缀稳定？

### 解法

`prompt_builder.py` 刻意将**稳定内容放前面、动态内容放后面**：

```
System Prompt 组装顺序（前缀稳定性从高到低）：
1. Identity (SOUL.md)           ← 几乎不变
2. Platform Hints               ← 会话内不变
3. Memory Guidance              ← 会话内不变
4. Skills Index                 ← 会话内不变
5. Tool Use Enforcement         ← 模型确定后不变
6. Context Files                ← 目录变化才变
7. Environment Hints            ← CWD 变化才变
8. Session Search Guidance      ← 每轮可能变
9. Runtime Metadata (时间等)     ← 每轮都变
```

`prompt_caching.py` 在 Anthropic API 调用前插入 `cache_control` 标记，让前 5-6 段被缓存。

> **设计洞察 -- 架构决策影响成本**：Prompt 组装顺序看似是实现细节，但它直接影响每次 API 调用的成本。把稳定段放前面这个简单决策，在高频使用场景下可以节省 50%+ 的 token 费用。架构师需要理解计费模型。

## 策略 5: 渐进式降级 -- "宁可降级，不要崩溃"

贯穿整个系统的一个原则是：当一个功能不可用时，系统应该继续运行，只是功能减少。

| 场景 | 降级行为 |
|------|---------|
| Memory Provider 连接失败 | 使用 builtin provider，跳过外部 |
| Skill 安全扫描超时 | 跳过该 Skill，不阻塞启动 |
| Browser 工具不可用 | `check_fn` 返回 False，schema 不发送给模型 |
| SSH 后端连接失败 | 回退到 local 后端 |
| 流式响应停滞 | 3 秒钟无新 token → kill 连接，重试 |
| 上下文压缩失败 | 600 秒冷却期，下次触发时再试 |
| Prompt Cache 不支持 | 照常发送，忽略 cache_control |

这不是"错误处理"——这是有意设计的**降级路径**，每个功能都考虑了"如果我不存在，系统还能工作吗？"

> **设计洞察 -- 可选功能的价值在于可选**：Hermes 的 Memory、Skills、Browser、MCP 都是增强能力，不是核心能力。核心能力只有一个：接收用户消息 → 调用 LLM → 执行工具 → 返回结果。其他一切都可以关闭或失败，而这个核心循环仍然工作。这个区分是架构健壮性的基础。

> **上一节**：[10.1 架构模式](./101-architecture-patterns.md)
> **下一节**：[10.3 产品哲学](./103-product-philosophy.md)
> 返回 [Chapter 10 目录](./README.md) | 返回 [全局总览](../c00-project-overview/README.md)
