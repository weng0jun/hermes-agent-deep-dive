# 1.2 配置系统

> Hermes 的配置系统由三个层次组成：`config.yaml`（37 个顶层节、版本号 17）、`.env`（100+ 个环境变量）和运行时 Provider 解析（889 行的 `runtime_provider.py`）。三者在启动时合并为一个统一的运行时上下文，驱动 Agent 的所有行为。

## 涉及的文件

| 文件 | 职责 | 规模 |
|------|------|------|
| `hermes_cli/config.py` | config.yaml 加载/保存/迁移、.env 管理、目录初始化 | 3306 行 |
| `hermes_cli/env_loader.py` | .env 加载逻辑与文件消毒 | 94 行 |
| `hermes_cli/runtime_provider.py` | 运行时 Provider/凭证解析 | 889 行 |
| `hermes_cli/providers.py` | Provider 注册表与元数据 | 553 行 |
| `hermes_cli/auth.py` | 认证状态管理、OAuth 流程 | -- |
| `hermes_constants.py` | `HERMES_HOME` 解析、路径常量 | 294 行 |

---

## 1. HERMES_HOME：所有路径的根

所有配置文件的路径都基于一个单一的根目录 `HERMES_HOME`，由 `hermes_constants.py` 定义：

```python
# file: hermes_constants.py:11-17

def get_hermes_home() -> Path:
    """Return the Hermes home directory (default: ~/.hermes)."""
    return Path(os.getenv("HERMES_HOME", Path.home() / ".hermes"))
```

这个函数是整个系统的"路径之源"。`config.py` 和其他 7+ 个文件都从这里 re-export：

```
HERMES_HOME (默认 ~/.hermes)
  |-- config.yaml       # 主配置文件
  |-- .env              # API 密钥与秘密
  |-- SOUL.md           # Agent 人格指令
  |-- auth.json         # OAuth 令牌存储
  |-- memories/          # 持久化记忆
  |-- sessions/          # 会话历史
  |-- skills/            # 已安装技能
  |-- logs/              # 日志文件
  |-- cron/              # 定时任务
  `-- home/              # 子进程 HOME（Profile 隔离）
```

---

## 2. config.yaml 结构

### 2.1 DEFAULT_CONFIG：37 个顶层配置节

`config.py` 定义了一个 `DEFAULT_CONFIG` 字典作为所有配置的基线。当用户的 `config.yaml` 缺少某个键时，系统从这里填充默认值：

```python
# file: hermes_cli/config.py:311-703 (精简展示)

DEFAULT_CONFIG = {
    "model": "",                        # 模型标识符或 dict
    "providers": {},                    # 自定义 Provider 端点
    "fallback_providers": [],           # 故障转移 Provider 链
    "credential_pool_strategies": {},   # 凭证池轮转策略
    "toolsets": ["hermes-cli"],         # 默认启用的工具集

    "agent": {
        "max_turns": 90,                # 单次对话最大工具调用轮次
        "gateway_timeout": 1800,        # 网关 Agent 不活跃超时（秒）
        "restart_drain_timeout": 60,    # 网关优雅关闭超时
        "tool_use_enforcement": "auto", # 工具使用强制模式
        ...
    },

    "terminal": {
        "backend": "local",             # local | ssh | docker | singularity | modal | daytona
        "timeout": 180,                 # 命令执行超时
        "docker_image": "nikolaik/python-nodejs:python3.11-nodejs20",
        "container_memory": 5120,       # MB
        ...
    },

    "auxiliary": {                      # 辅助模型配置（7 个子任务）
        "vision":        {"provider": "auto", "model": "", "timeout": 120},
        "web_extract":   {"provider": "auto", "model": "", "timeout": 360},
        "compression":   {"provider": "auto", "model": "", "timeout": 120},
        "session_search":{"provider": "auto", "model": "", "timeout": 30},
        "skills_hub":    {"provider": "auto", "model": "", "timeout": 30},
        "approval":      {"provider": "auto", "model": "", "timeout": 30},
        "mcp":           {"provider": "auto", "model": "", "timeout": 30},
        "flush_memories":{"provider": "auto", "model": "", "timeout": 30},
    },

    "delegation": {                     # 子 Agent 委托配置
        "model": "",                    # 空 = 继承父 Agent 模型
        "provider": "",                 # 空 = 继承父 Agent Provider
        "max_iterations": 50,           # 每个子 Agent 独立的迭代预算
    },

    "memory": {
        "memory_enabled": True,
        "memory_char_limit": 2200,      # ~800 tokens
        "user_char_limit": 1375,        # ~500 tokens
        "provider": "",                 # 外部记忆插件
    },

    "compression": {
        "enabled": True,
        "threshold": 0.50,              # 上下文使用率达到 50% 时压缩
        "protect_last_n": 20,           # 保护最近 20 条消息
    },

    # ... 共 37 个顶层节
    "_config_version": 17,
}
```

> **设计洞察 -- auxiliary 的"provider: auto"策略**
>
> `auxiliary` 节为 8 个辅助任务（视觉分析、网页提取、上下文压缩、会话搜索等）各自配置独立的 provider/model/timeout。所有任务默认 `provider: "auto"`，由 `runtime_provider.py` 在运行时根据可用凭证自动选择最佳 Provider。这种设计允许用户将主模型设为昂贵的 Claude，同时将压缩和搜索等辅助任务路由到便宜的 Gemini Flash，实现成本优化。

### 2.2 配置加载与合并

`load_config()` 从磁盘读取 `config.yaml`，与 `DEFAULT_CONFIG` 进行深度合并：

```python
# file: hermes_cli/config.py (概念简化)

def load_config() -> dict:
    config_path = get_hermes_home() / "config.yaml"
    if not config_path.exists():
        return dict(DEFAULT_CONFIG)

    with open(config_path) as f:
        user_config = yaml.safe_load(f) or {}

    # 深度合并：用户值覆盖默认值
    merged = deep_merge(DEFAULT_CONFIG, user_config)
    return merged
```

### 2.3 配置版本迁移

`_config_version` 字段（当前值 17）用于跟踪配置 schema 的演进。当用户的配置版本低于当前版本时，`check_config_version()` 会提示新增的环境变量：

```python
# file: hermes_cli/config.py:710-718

ENV_VARS_BY_VERSION: Dict[int, List[str]] = {
    3: ["FIRECRAWL_API_KEY", "BROWSERBASE_API_KEY", ...],
    4: ["VOICE_TOOLS_OPENAI_KEY", "ELEVENLABS_API_KEY"],
    5: ["WHATSAPP_ENABLED", "WHATSAPP_MODE", "SLACK_BOT_TOKEN", ...],
    10: ["TAVILY_API_KEY"],
    11: ["TERMINAL_MODAL_MODE"],
}
```

---

## 3. .env 文件系统

### 3.1 加载优先级

`env_loader.py` 实现了一个两层 .env 加载策略：

```python
# file: hermes_cli/env_loader.py:63-94

def load_hermes_dotenv(*, hermes_home=None, project_env=None) -> list[Path]:
    """
    加载行为:
    - ~/.hermes/.env 存在时: override=True (覆盖旧的 shell 导出)
    - project/.env 作为开发回退: 仅填充缺失值 (override=False)
    - 如果用户 .env 不存在: project/.env 也使用 override=True
    """
    user_env = home_path / ".env"
    if user_env.exists():
        _load_dotenv_with_fallback(user_env, override=True)
    if project_env_path and project_env_path.exists():
        _load_dotenv_with_fallback(project_env_path, override=not loaded)
```

```mermaid
flowchart LR
    ENV1["~/.hermes/.env<br/>(用户配置)"] -->|override=True| PROC["进程环境变量"]
    ENV2["project/.env<br/>(开发回退)"] -->|override=仅填充缺失| PROC
    SHELL["Shell 导出<br/>(可能过期)"] -->|被用户 .env 覆盖| PROC
```

### 3.2 .env 文件消毒

`env_loader.py` 在加载前会执行一个消毒步骤，修复损坏的 .env 文件（如多个 KEY=VALUE 对被连接在同一行）。这是 issue #8908 的修复：

```python
# file: hermes_cli/env_loader.py:18-60

def _sanitize_env_file_if_needed(path: Path) -> None:
    """修复损坏的 .env 行 -- 多个 KEY=VALUE 被连接在同一行。
    委托给 config._sanitize_env_lines 执行实际的行分割。"""
    from hermes_cli.config import _sanitize_env_lines
    original = f.readlines()
    sanitized = _sanitize_env_lines(original)
    if sanitized != original:
        # 原子写入：写到临时文件，然后 os.replace
        os.replace(tmp, path)
```

### 3.3 环境变量分类

`config.py` 中定义了 100+ 个环境变量，分为 4 个类别：

| 类别 | 数量 | 示例 |
|------|------|------|
| `provider` | 30+ | `OPENROUTER_API_KEY`、`ANTHROPIC_API_KEY`、`DEEPSEEK_API_KEY` |
| `tool` | 20+ | `TAVILY_API_KEY`、`FAL_KEY`、`BROWSERBASE_API_KEY` |
| `platform` | 40+ | `DISCORD_HOME_CHANNEL`、`TELEGRAM_HOME_CHANNEL`、`WEIXIN_ACCOUNT_ID` |
| `advanced` | 若干 | `HERMES_HOME_MODE`、`HERMES_MANAGED`、`HERMES_DEV` |

---

## 4. Provider 配置与运行时解析

### 4.1 model 配置的两种形态

`config.yaml` 中的 `model` 字段支持两种写法：

```yaml
# 形态 1: 简单字符串
model: "anthropic/claude-sonnet-4"

# 形态 2: 完整字典 (setup wizard 生成)
model:
  default: "anthropic/claude-sonnet-4"
  provider: "openrouter"
  base_url: "https://openrouter.ai/api/v1"
  api_mode: "chat_completions"
  api_key: ""  # 通常留空，从 .env 读取
```

`runtime_provider.py` 的 `_get_model_config()` 负责将这两种形态统一为字典：

```python
# file: hermes_cli/runtime_provider.py:70-89

def _get_model_config() -> Dict[str, Any]:
    config = load_config()
    model_cfg = config.get("model")
    if isinstance(model_cfg, dict):
        cfg = dict(model_cfg)
        if not cfg.get("default") and cfg.get("model"):
            cfg["default"] = cfg["model"]  # 兼容 model.model 写法
        # 本地模型自动检测
        if is_local and is_fallback and base_url:
            detected = _auto_detect_local_model(base_url)
            if detected:
                cfg["default"] = detected
        return cfg
    if isinstance(model_cfg, str) and model_cfg.strip():
        return {"default": model_cfg.strip()}
    return {}
```

### 4.2 运行时 Provider 解析

`runtime_provider.py` 是配置到 Agent 参数之间的桥梁。它将 config.yaml 中的声明式配置转换为 `AIAgent` 需要的运行时参数（`base_url`、`api_key`、`api_mode`）：

```mermaid
flowchart TD
    CONFIG["config.yaml<br/>model.provider = 'openrouter'"] --> RTP["runtime_provider.py"]
    ENV[".env<br/>OPENROUTER_API_KEY=sk-..."] --> RTP
    AUTH["auth.json<br/>OAuth tokens"] --> RTP
    POOL["credential_pool<br/>多凭证轮转"] --> RTP
    
    RTP --> RESOLVE{"resolve_provider()"}
    RESOLVE --> |"openrouter"| OR["base_url: openrouter.ai/api/v1<br/>api_mode: chat_completions"]
    RESOLVE --> |"anthropic"| AN["base_url: api.anthropic.com<br/>api_mode: anthropic_messages"]
    RESOLVE --> |"openai-codex"| OC["base_url: chatgpt.com/backend-api/codex<br/>api_mode: codex_responses"]
    RESOLVE --> |"nous"| NO["base_url: (Portal 端点)<br/>api_mode: chat_completions"]
    RESOLVE --> |"copilot"| CP["base_url: (GitHub Copilot)<br/>api_mode: 按模型自动检测"]
    
    OR --> AGENT["AIAgent(base_url, api_key, api_mode, provider)"]
    AN --> AGENT
    OC --> AGENT
    NO --> AGENT
    CP --> AGENT
```

### 4.3 api_mode 的 3 种协议

`api_mode` 决定了 Agent 与 LLM API 的通信协议：

| api_mode | 协议 | 典型 Provider |
|----------|------|---------------|
| `chat_completions` | OpenAI Chat Completions API | OpenRouter、DeepSeek、Gemini、本地模型 |
| `codex_responses` | OpenAI Responses API | OpenAI Codex、GPT-5.x 系列 |
| `anthropic_messages` | Anthropic Messages API | Anthropic 直连、MiniMax/DashScope 的 /anthropic 端点 |

> **设计洞察 -- 多协议统一的代价**
>
> Hermes 通过 OpenAI SDK 发起所有 API 调用，但需要支持 3 种不同的 wire protocol。`api_mode` 的选择不仅影响请求格式，还影响 prompt caching 策略（`chat_completions` 不支持 Anthropic cache control）、推理配置（`codex_responses` 有自己的 reasoning 参数格式）、以及错误恢复逻辑。`runtime_provider.py` 中有 127 行代码仅用于正确检测和设置 `api_mode`，包括 URL 模式匹配（`/anthropic` 后缀检测）和模型名推断（GPT-5.x 自动升级到 Responses API）。

---

## 5. 目录初始化与安全

`ensure_hermes_home()` 在首次运行时创建目录结构并设置安全权限：

```python
# file: hermes_cli/config.py:265-286

def ensure_hermes_home():
    home = get_hermes_home()
    if is_managed():
        # NixOS 管理模式：目录由 activation script 创建
        # 设置 umask(0o007) 使文件为 group-writable (0660)
        _ensure_hermes_home_managed(home)
    else:
        home.mkdir(parents=True, exist_ok=True)
        _secure_dir(home)                    # chmod 0700
        for subdir in ("cron", "sessions", "logs", "memories"):
            d = home / subdir
            d.mkdir(parents=True, exist_ok=True)
            _secure_dir(d)
        _ensure_default_soul_md(home)        # 种子 SOUL.md
```

权限模型区分两种部署方式：

| 模式 | 目录权限 | 文件权限 | 触发条件 |
|------|----------|----------|----------|
| 标准 (self-hosted) | `0700` | `0600` | 默认 |
| 管理 (NixOS/Homebrew) | `2770` (setgid) | `0660` | `HERMES_MANAGED` 环境变量或 `.managed` 文件 |
| 自定义 | `HERMES_HOME_MODE` 指定 | -- | `HERMES_HOME_MODE=0701`（Web 服务器穿透） |

---

## 6. 配置到 Agent 的流转

以下表格总结了关键配置项从 config.yaml 到 AIAgent 参数的映射关系：

| config.yaml 路径 | AIAgent 参数 | 转换逻辑 |
|------------------|-------------|----------|
| `model.default` | `model` | 直传，支持 Provider 专属模型名归一化 |
| `model.provider` | `provider` | 经 `resolve_provider()` 解析，可能触发 OAuth |
| `model.base_url` | `base_url` | 经 Provider 默认值填充 |
| `model.api_mode` | `api_mode` | 经协议检测，可能被 URL 模式或模型名覆盖 |
| `agent.max_turns` | `max_iterations` | 直传，默认 90 |
| `agent.service_tier` | `service_tier` | 直传（OpenAI service tier） |
| `compression.*` | 内部 `ContextCompressor` | Agent 内部读取 config |
| `memory.*` | `skip_memory` 的反面 | CLI 层传入 |
| `delegation.*` | 子 Agent 构造参数 | Agent 在 `delegate_task` 时读取 |

---

## 要点回顾

| 概念 | 细节 |
|------|------|
| 配置根 | `HERMES_HOME`（默认 `~/.hermes`），由 `hermes_constants.py` 统一定义 |
| config.yaml | 37 个顶层节，版本号 17，支持自动迁移 |
| .env 加载 | 两层优先级：用户 .env (override) > 项目 .env (fill)，带损坏修复 |
| Provider 解析 | `runtime_provider.py` 将声明式配置转换为 `(base_url, api_key, api_mode)` 三元组 |
| api_mode | 3 种协议：chat_completions / codex_responses / anthropic_messages |
| 目录安全 | 标准模式 0700/0600，NixOS 管理模式 2770/0660 |

---

[上一篇: <- 1.1 CLI 入口与命令路由](./11-cli-entry.md) | [下一篇: 1.3 Agent 初始化 ->](./13-agent-init.md)

[返回章节目录](./README.md)
