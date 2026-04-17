# Chapter 4: 技能与自我改进 -- Skills & Self-Improvement

> 如果说工具 (Tools) 是 Agent 的双手，那么技能 (Skills) 就是 Agent 的程序性记忆 (Procedural Memory) -- 它捕获的不是事实，而是"如何完成某类任务"的可复用方法论。更重要的是，Hermes Agent 能在运行时自主创建和改进技能，形成真正的自我改进闭环。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [4.1 技能解剖](./41-skill-anatomy.md) | SKILL.md 结构与 Frontmatter 规范 | 一个 Skill 的内部结构是什么？Agent 如何理解它？ |
| [4.2 技能生命周期](./42-skill-lifecycle.md) | 发现、注入、执行、同步 | Skill 从磁盘到 System Prompt 经历了哪些环节？ |
| [4.3 自我改进闭环](./43-self-improvement-loop.md) | skill_manage 工具与经验沉淀 | Agent 如何从经验中创建新技能、改进旧技能？ |

## 关键数字

- **78 个 SKILL.md 文件**，分布在 26 个类别目录中
- **4 个核心模块**: `skill_utils.py`（解析）、`skills_tool.py`（查询）、`skill_manager_tool.py`（管理）、`skills_guard.py`（安全）
- **6 种 skill_manage 动作**: create / edit / patch / delete / write_file / remove_file
- **3 层渐进式披露**: 列表（名称+描述） -> 全文（SKILL.md） -> 关联文件（references/templates/scripts）
- **4 级信任等级**: builtin / trusted / community / agent-created
- **90+ 条威胁检测正则**: skills_guard.py 的安全扫描规则

## Skills vs Tools vs Memory

| 维度 | Tools | Skills | Memory |
|------|-------|--------|--------|
| 本质 | 可执行能力 | 程序性知识 | 声明性知识 |
| 存储 | Python 代码 + Registry | Markdown + YAML frontmatter | JSON / Honcho |
| 创建者 | 开发者 | 开发者 / Agent 自身 | Agent 自身 |
| 加载时机 | 启动时全量注册 | System Prompt 索引 + 按需加载 | 每轮注入 |
| 运行时修改 | 不可修改 | Agent 可 create/edit/patch/delete | Agent 可 save/delete |
| 典型内容 | `execute_code()`、`web_search()` | "如何微调 LLM"、"如何搜索 arXiv" | "用户偏好 vim"、"项目用 Python 3.12" |

> **设计洞察 -- 三维能力模型**: Tools 提供"能做什么"（能力边界），Skills 提供"怎么做"（方法论），Memory 提供"为谁做"（上下文）。三者正交组合，让 Agent 在不同场景下产生不同行为。这种分离使得 Agent 可以在不修改代码的情况下，通过积累 Skills 和 Memory 来持续提升解决问题的能力。

## 文件地图

```
hermes-agent/
  agent/
    skill_utils.py          # Skill 发现、Frontmatter 解析、平台匹配（轻量核心）
    skill_commands.py        # Slash command 处理（/skill-name 调用）
    prompt_builder.py        # build_skills_system_prompt() -- 技能索引注入
  tools/
    skills_tool.py           # skills_list + skill_view（渐进式披露）
    skill_manager_tool.py    # skill_manage（Agent 自主创建/改进技能）
    skills_guard.py          # 安全扫描器（90+ 威胁模式）
    skills_hub.py            # Skills Hub 注册表适配器
    skills_sync.py           # 捆绑技能同步（manifest-based seeding）
  hermes_cli/
    skills_config.py         # CLI 技能配置（启用/禁用/平台过滤）
  skills/                    # 78 个 SKILL.md，26 个类别目录
    apple/                   # apple-reminders, imessage, findmy, apple-notes
    research/                # arxiv, polymarket, llm-wiki, blogwatcher
    mlops/                   # axolotl, lora, ...
    creative/                # creative-ideation, ...
    devops/                  # ...
    ...
```

## 导航

| 方向 | 链接 |
|------|------|
| 上一章 | [Chapter 3: 工具系统](../c03-tool-system/README.md) |
| 下一章 | [Chapter 5: 记忆与上下文](../c05-memory-context/README.md) |
| 全书目录 | [Chapter 0: 全局架构总览](../c00-project-overview/README.md) |
