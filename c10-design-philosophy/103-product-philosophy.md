# 10.3 产品哲学 -- Product Philosophy

> 技术选择的背后是产品信念。Hermes Agent 的每一个架构决策都指向同一个愿景：一个不绑定任何提供商、能在任何设备运行、会随着使用变得更好的 AI Agent。这一节提炼这些价值取舍。

## 涉及的文件

| 文件（完整路径） | 体现的哲学 | 规模 |
|------------------|-----------|------|
| `run_agent.py` | 模型无关、平台无关 | 10,829 行 |
| `tools/skill_manager_tool.py` | 自我改进闭环 | ~750 行 |
| `agent/memory_manager.py` | 跨会话记忆 | ~300 行 |
| `gateway/run.py` | 平台统一 | ~600 行 |
| `tools/environments/` | 运行环境无关 | 7 个后端 |
| `environments/tool_call_parsers/` | 模型无关 | 11 个 Parser |
| `batch_runner.py` | 研究-产品一体化 | 1,287 行 |

## 哲学 1: 模型无关 -- "用户拥有选择权"

### 价值主张

大多数 AI Agent 绑定一个模型提供商（Claude Code 绑定 Anthropic，Copilot 绑定 OpenAI）。Hermes 的立场是：用户应该能用任何模型，包括本地部署的开源模型。

### 技术支撑

| 机制 | 实现 | 用户价值 |
|------|------|---------|
| OpenAI SDK 统一客户端 | `run_agent.py` | 一行代码切换模型 |
| Anthropic 双向适配 | `agent/anthropic_adapter.py` | 原生支持 Claude |
| 11 个 Tool Call Parser | `environments/tool_call_parsers/` | 开源模型也能用工具 |
| Model-Adaptive Prompts | `prompt_builder.py` | 自动适配模型差异 |
| `hermes model` 命令 | `hermes_cli/model_switch.py` | 交互式切换，零代码 |
| OpenRouter 集成 | 200+ 模型 | 一个 API key 访问所有 |

### 代价

模型无关意味着 Hermes 不能利用任何模型特有的高级功能（如 Anthropic 的 computer use、OpenAI 的 code interpreter）。它只能使用所有模型的**最大公约数**——文本生成 + 工具调用。

> **设计洞察 -- 最大公约数 vs 最小公倍数**：模型无关要求在"用最少公共功能"和"支持最多模型"之间做取舍。Hermes 选择了最大公约数：只要模型支持 chat completion + function calling，就能接入。这牺牲了深度集成，换来了广度覆盖。对于一个开源项目，广度比深度更重要——用户的模型选择不应该被 Agent 框架限制。

## 哲学 2: 自我改进 -- "Agent 应该越用越好"

### 核心循环

Hermes 的自我改进不是空洞的 buzzword，而是一个具体的闭环：

```
用户完成复杂任务
    ↓
Agent 检测到可复用的模式
    ↓
skill_manage 工具自主创建 SKILL.md
    ↓
下次遇到类似任务时 Skills Index 匹配
    ↓
Agent 自动加载该 Skill
    ↓
任务执行更快更准确
    ↓
Agent 可以进一步改进该 Skill
```

### 三种改进机制

| 机制 | 存储 | 时间尺度 | 人类类比 |
|------|------|---------|---------|
| **Memory** (MEMORY.md) | Markdown 文件 | 分钟-天 | 短期记忆 → 长期记忆 |
| **Skills** (SKILL.md) | Markdown + 脚本 | 天-月 | 程序性记忆（骑自行车） |
| **Session Search** (FTS5) | SQLite 索引 | 天-月 | 情景记忆（回忆过去） |

Memory 记住"用户喜欢什么"，Skills 记住"怎么做某件事"，Session Search 记住"过去做过什么"。三者互补，覆盖不同的认知需求。

### 安全约束

自我改进的风险是 AI 自我放大错误。Hermes 通过几个约束控制：

1. **Skills Guard** 对自动创建的 Skill 做安全扫描（90+ 威胁模式）
2. **Memory 是 Agent 写、人类读**——用户随时可以编辑或删除 MEMORY.md
3. **Skill 是 Markdown**——人类可读、可审计、可版本控制
4. **没有自动执行**——Skill 只在匹配时注入 prompt，不会自动运行脚本

> **设计洞察 -- 可审计的自我改进**：AI 自我改进最大的风险是不透明。Hermes 把所有改进产物存为人类可读的 Markdown 文件（不是向量数据库、不是二进制嵌入），用户可以随时检查 `~/.hermes/skills/` 和 `~/.hermes/MEMORY.md`，看到 Agent "学会了什么"。这个设计牺牲了检索效率（FTS5 vs 向量搜索），换来了完全的透明度。

## 哲学 3: 运行环境无关 -- "$5 VPS 到 GPU 集群"

### 价值主张

AI Agent 不应该被绑定在开发者的笔记本上。Hermes 可以在 $5 VPS 上运行，通过 Telegram 远程对话；也可以在 Modal/Daytona 上按需启动，闲时零成本。

### 技术支撑

7 个终端后端提供了运行环境的光谱：

```
成本低 ←──────────────────────────────→ 能力强

Local → Docker → SSH → Singularity → Daytona → Modal → Managed Modal
(免费)   (隔离)  (远程)  (HPC/GPU)    (Serverless) (GPU)  (全托管)
```

用户通过 `TERMINAL_ENV` 环境变量或配置文件切换后端，Agent 代码完全不变。

### Gateway 的角色

Gateway 让 Agent 脱离终端。用户可以：
1. 在 VPS 上部署 Gateway + Agent
2. 通过 Telegram/Discord/WhatsApp 发消息
3. Agent 在服务器上执行任务
4. 结果通过消息平台返回

这把 Agent 从"开发者工具"变成了"个人助手"。

> **设计洞察 -- 接口层分离是部署灵活性的前提**：Hermes 能在任何环境运行，关键是三个接口层的分离：输入接口（CLI/Gateway）、执行接口（TerminalBackend）、模型接口（OpenAI SDK）。每个接口层独立替换，不影响其他层。这不是过度设计——它直接支撑了"一个代码库，N 种部署模式"的产品需求。

## 哲学 4: 研究与产品一体化 -- "训练管道内置于产品中"

### 独特定位

Hermes 不只是一个产品 Agent，它同时是一个**训练数据管道**。这是 Nous Research 作为 AI 研究公司的独特需求：

| 层 | 产品功能 | 研究功能 |
|----|---------|---------|
| Agent 核心 | 用户对话 | RL 环境中的 Agent Loop |
| 工具系统 | 51 个实用工具 | 训练数据中的 action space |
| 轨迹存储 | Session 历史 | 训练样本（batch_runner 生成） |
| 轨迹压缩 | 上下文压缩 | 训练数据压缩（trajectory_compressor） |
| Tool Call Parser | 多模型兼容 | 不同模型族的数据标注 |

`batch_runner.py` 可以批量运行 Agent 对话，生成训练轨迹。`trajectory_compressor.py` 把冗长的对话压缩成高质量的训练样本。`environments/` 提供 RL 训练环境。

这意味着 Hermes 的每次改进都直接反馈到下一代模型的训练中——产品和研究形成了正循环。

> **设计洞察 -- 产品即研究基础设施**：大多数 AI 公司的研究和产品是分开的团队、分开的代码库。Hermes 把两者合并：同一个 Agent 既是用户产品，又是数据收集管道，又是 RL 训练环境。这不是架构债务，而是战略选择——产品的真实使用数据是最好的训练数据，而研究改进直接提升产品能力。

## 总结：五个"无关"

Hermes Agent 的产品哲学可以用五个"无关"总结：

| 无关 | 含义 | 支撑技术 |
|------|------|---------|
| 模型无关 | 用户自由选择 LLM | OpenAI SDK + 11 Parser + Adaptive Prompts |
| 平台无关 | 在任何消息平台使用 | Gateway + 20 Adapters |
| 环境无关 | 在任何硬件运行 | 7 Terminal Backends |
| 提供商无关 | 不锁定任何供应商 | 多 Provider + Credential Pool |
| 时间无关 | 越用越好 | Skills + Memory + Session Search |

这五个"无关"的共同效果是：**用户的投资（对话历史、技能、记忆）不会因为切换模型、平台或硬件而丢失**。这是 Hermes 对抗锁定效应的核心策略。

> **上一节**：[10.2 工程策略](./102-engineering-strategies.md)
> 返回 [Chapter 10 目录](./README.md) | 返回 [全局总览](../c00-project-overview/README.md)
