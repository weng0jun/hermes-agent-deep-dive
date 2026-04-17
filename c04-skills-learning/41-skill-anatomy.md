# 4.1 技能解剖 -- Skill Anatomy

> **定位**: 本节拆解一个 Skill 的完整内部结构。读完之后你会知道 SKILL.md 的格式规范、Frontmatter 的每个字段含义、条件激活机制，以及辅助文件的组织方式。

## 涉及的文件

| 文件 | 角色 |
|---|---|
| `agent/skill_utils.py` | Frontmatter 解析、平台匹配、条件提取、配置变量解析 |
| `tools/skills_tool.py` | `_parse_frontmatter()`、`_parse_tags()`、渐进式披露 |
| `skills/research/arxiv/SKILL.md` | 典型 Skill 示例 |
| `skills/research/arxiv/scripts/` | 辅助脚本目录 |

---

## 一个 Skill 的目录结构

每个 Skill 是一个目录，包含必需的 `SKILL.md` 和可选的辅助子目录：

```
skills/
  research/                    # 类别目录（Category）
    arxiv/                     # 技能目录
      SKILL.md                 # 主文件（必需）-- 指令 + 元数据
      scripts/                 # 可选 -- 可执行脚本
        search.py
      references/              # 可选 -- 参考文档
        api-guide.md
      templates/               # 可选 -- 输出模板
        report-template.md
      assets/                  # 可选 -- 补充资源（agentskills.io 标准）
        config.yaml
```

类别目录可以包含一个 `DESCRIPTION.md`，为该类别提供说明文字。`prompt_builder.py` 在构建技能索引时会读取它。

---

## SKILL.md 文件格式

一个 SKILL.md 由两部分组成：**YAML Frontmatter**（结构化元数据）和 **Markdown Body**（自然语言指令）。

### 完整示例

```yaml
---
name: arxiv                           # 必需，最长 64 字符
description: >-                       # 必需，最长 1024 字符
  Search and retrieve academic papers from arXiv
  using their free REST API.
version: 1.0.0                        # 可选
author: Hermes Agent                  # 可选
license: MIT                          # 可选（agentskills.io 兼容）
platforms: [macos, linux]             # 可选 -- 限定操作系统
prerequisites:                        # 可选 -- 遗留运行时需求
  env_vars: [ARXIV_API_KEY]
  commands: [curl, jq]
required_environment_variables:       # 可选 -- 新版环境变量声明
  - name: API_KEY
    prompt: "Enter your API key"
    help: "https://example.com/keys"
setup:                                # 可选 -- 交互式密钥收集
  help: "Visit https://example.com"
  collect_secrets:
    - env_var: API_KEY
      prompt: "Enter API key"
      provider_url: "https://example.com"
metadata:                             # 可选 -- 扩展元数据
  hermes:
    tags: [Research, Papers, API]
    related_skills: [ocr-and-documents]
    fallback_for_toolsets: []          # 条件激活：当指定 toolset 可用时隐藏
    requires_toolsets: [terminal]      # 条件激活：要求指定 toolset 存在才显示
    fallback_for_tools: []
    requires_tools: []
    config:                            # 配置变量声明
      - key: wiki.path
        description: Path to wiki dir
        default: "~/wiki"
        prompt: Wiki directory path
---

# arXiv Research

Search and retrieve academic papers via their free REST API.

## Quick Reference
| Action | Command |
|--------|---------|
| Search | `curl "https://export.arxiv.org/api/query?..."` |

## Steps
1. 构造搜索查询
2. 发送 HTTP 请求
3. 解析 XML 响应
...
```

---

## Frontmatter 解析流程

`agent/skill_utils.py` 中的 `parse_frontmatter()` 是所有 Frontmatter 解析的统一入口：

```
SKILL.md 原文
    |
    v
parse_frontmatter()                    # file: agent/skill_utils.py:52
    |-- 检测 "---" 开头
    |-- 正则定位闭合 "---"
    |-- yaml_load() 解析 YAML          # file: agent/skill_utils.py:34
    |       |-- 优先使用 CSafeLoader（性能）
    |       '-- 降级到 SafeLoader
    |-- 解析失败？回退到逐行 key:value
    '-- 返回 (frontmatter_dict, body)
```

> **设计洞察 -- 优雅降级**: 解析器在 YAML 解析失败时会回退到简单的 `key: value` 逐行分割（`skill_utils.py:80-84`）。这确保即使 YAML 格式有误，基本的 `name` 和 `description` 仍然可以提取，技能不会完全不可见。

---

## 平台匹配

`skill_matches_platform()` 决定一个技能是否在当前操作系统上可用：

```python
# file: agent/skill_utils.py:92-115
PLATFORM_MAP = {
    "macos": "darwin",
    "linux": "linux",
    "windows": "win32",
}

def skill_matches_platform(frontmatter):
    platforms = frontmatter.get("platforms")
    if not platforms:
        return True           # 未声明 = 全平台兼容
    current = sys.platform    # e.g. "darwin"
    for platform in platforms:
        mapped = PLATFORM_MAP.get(normalized, normalized)
        if current.startswith(mapped):
            return True
    return False
```

关键规则：
- `platforms` 字段缺失或为空 -> 所有平台可见（向后兼容）
- 使用 `startswith` 匹配 -> `"darwin"` 匹配 `"darwin"` 和 `"darwinX"`（未来兼容）

---

## 条件激活

除了平台过滤，Skill 还支持基于工具可用性的条件激活。这通过 `metadata.hermes` 下的四个字段控制：

```
metadata:
  hermes:
    fallback_for_toolsets: [mcp-browser]   # 当 mcp-browser 可用时，隐藏此技能
    requires_toolsets: [terminal, files]    # 要求 terminal 和 files 都可用
    fallback_for_tools: [web_browse]       # 当 web_browse 工具可用时，隐藏
    requires_tools: [execute_code]         # 要求 execute_code 工具可用
```

```python
# file: agent/skill_utils.py:241-255
def extract_skill_conditions(frontmatter):
    hermes = metadata.get("hermes") or {}
    return {
        "fallback_for_toolsets": hermes.get("fallback_for_toolsets", []),
        "requires_toolsets": hermes.get("requires_toolsets", []),
        "fallback_for_tools": hermes.get("fallback_for_tools", []),
        "requires_tools": hermes.get("requires_tools", []),
    }
```

`prompt_builder.py` 中的 `_skill_should_show()` 使用这些条件决定是否在索引中显示：

```python
# file: agent/prompt_builder.py:544-572
def _skill_should_show(conditions, available_tools, available_toolsets):
    # fallback_for: 主工具可用时隐藏此降级技能
    for ts in conditions.get("fallback_for_toolsets", []):
        if ts in ats:
            return False
    # requires: 必需工具不可用时隐藏
    for t in conditions.get("requires_tools", []):
        if t not in at:
            return False
    return True
```

> **设计洞察 -- Fallback 模式**: `fallback_for` 实现了一种优雅的能力降级。例如一个 "web-scraping" 技能可以声明 `fallback_for_toolsets: [mcp-browser]` -- 当 MCP Browser 工具可用时，Agent 使用更强大的原生浏览工具；当不可用时，这个基于 curl 的降级技能自动浮出。这让技能生态可以平滑适配不同的工具配置。

---

## 配置变量声明

Skill 可以通过 `metadata.hermes.config` 声明它依赖的配置项：

```python
# file: agent/skill_utils.py:261-317
def extract_skill_config_vars(frontmatter):
    """提取 config 变量声明列表。
    每个条目包含: key, description, default, prompt
    """
```

这些配置变量存储在 `~/.hermes/config.yaml` 的 `skills.config.<key>` 路径下。当技能被加载时，`skill_commands.py` 中的 `_inject_skill_config()` 会将解析后的配置值注入消息中：

```python
# file: agent/skill_commands.py:82-118
def _inject_skill_config(loaded_skill, parts):
    """将技能声明的 config 值注入消息。
    格式: [Skill config (from ~/.hermes/config.yaml):
             wiki.path = /Users/xxx/wiki
           ]
    """
```

---

## 环境变量与密钥收集

Skill 可以声明运行所需的环境变量。系统支持三种声明方式（按优先级合并）：

```
                                    _get_required_environment_variables()
                                    file: tools/skills_tool.py:209-272
                                                |
                    +---------------------------+---------------------------+
                    |                           |                           |
      required_environment_variables    setup.collect_secrets     prerequisites.env_vars
           (新版，推荐)                 (交互式收集)              (遗留格式)
```

加载技能时，系统会：
1. 从 `~/.hermes/.env` 和 `os.environ` 检查哪些变量已设置
2. 对缺失的变量触发交互式收集（CLI 模式）或提示手动配置（Gateway 模式）
3. 将已设置的变量注册到 `env_passthrough`，使其在沙箱环境（Docker/Modal）中也可用

---

## 辅助文件：渐进式披露的第三层

SKILL.md 加载后，`skill_view()` 会扫描辅助子目录并在响应中列出：

```python
# file: tools/skills_tool.py:966-1003
if skill_dir:
    for subdir in ("references", "templates", "assets", "scripts"):
        subdir_path = skill_dir / subdir
        if subdir_path.exists():
            # 收集文件列表 -> linked_files
```

Agent 收到形如以下的提示，按需加载：

```
[This skill has supporting files you can load with the skill_view tool:]
- references/api-guide.md
- scripts/search.py

To view any of these, use: skill_view(name="arxiv", file_path="references/api-guide.md")
```

这实现了三层渐进式披露 (Progressive Disclosure)：

```
Layer 1: skills_list()         -> 名称 + 描述（token 高效，适合索引）
Layer 2: skill_view(name)      -> 完整 SKILL.md（含 Frontmatter + 指令）
Layer 3: skill_view(name, fp)  -> 辅助文件内容（references/templates/scripts）
```

> **设计洞察 -- Token 经济学**: 91 个 Skill 的完整内容可能消耗数十万 token。渐进式披露将默认消耗压缩到仅 Layer 1（每个 Skill 约 10-20 token 的名称+描述），让 Agent 在需要时才加载完整指令。这是参考 Anthropic Claude Skills 系统设计的 token 优化策略。

---

## 禁用技能

用户可以通过 `~/.hermes/config.yaml` 禁用特定技能：

```yaml
skills:
  disabled: [skill-a, skill-b]        # 全局禁用
  platform_disabled:                   # 按平台禁用
    telegram: [skill-c]
    cli: []
```

```python
# file: agent/skill_utils.py:121-168
def get_disabled_skill_names(platform=None):
    """读取 config.yaml 中的禁用列表。
    优先使用平台特定列表，回退到全局列表。
    """
```

`hermes_cli/skills_config.py` 提供了交互式的 `hermes skills` 命令，让用户以 TUI 界面批量启用/禁用技能。

---

## 外部技能目录

除了默认的 `~/.hermes/skills/`，系统支持挂载外部技能目录：

```yaml
# ~/.hermes/config.yaml
skills:
  external_dirs:
    - ~/my-custom-skills
    - /shared/team-skills
```

```python
# file: agent/skill_utils.py:174-235
def get_external_skills_dirs():
    """读取 external_dirs，展开 ~ 和 $VAR，去重，验证存在性。"""

def get_all_skills_dirs():
    """本地目录优先，外部目录追加。"""
    dirs = [get_skills_dir()]       # ~/.hermes/skills/ 始终第一
    dirs.extend(get_external_skills_dirs())
    return dirs
```

本地目录始终优先：当名称冲突时，本地技能遮蔽外部技能。外部目录是只读的 -- 新技能始终创建在本地目录中。

---

## 小结

一个 Skill 的完整结构可以用下图概括：

```mermaid
graph TB
    subgraph "SKILL.md"
        FM["YAML Frontmatter<br/>name, description, platforms,<br/>metadata.hermes, setup, ..."]
        BODY["Markdown Body<br/>步骤、命令、示例、注意事项"]
    end

    subgraph "辅助目录"
        REF["references/<br/>参考文档"]
        TPL["templates/<br/>输出模板"]
        SCR["scripts/<br/>可执行脚本"]
        AST["assets/<br/>补充资源"]
    end

    FM -->|解析| PARSE["parse_frontmatter()<br/>skill_utils.py"]
    PARSE --> PLAT["平台匹配"]
    PARSE --> COND["条件激活"]
    PARSE --> DESC["描述提取"]
    PARSE --> CFG["配置变量"]
    PARSE --> ENV["环境变量"]

    BODY -->|按需加载| L2["Layer 2: skill_view()"]
    REF --> L3["Layer 3: skill_view(fp)"]
    TPL --> L3
    SCR --> L3
    AST --> L3
```

---

## 导航

| 方向 | 链接 |
|------|------|
| 上一节 | [Chapter 4 README](./README.md) |
| 下一节 | [4.2 技能生命周期](./42-skill-lifecycle.md) |
