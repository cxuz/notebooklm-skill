# NotebookLM Claude Code Skill - 完整 Code Wiki

## 目录
1. [项目概述](#项目概述)
2. [项目结构](#项目结构)
3. [核心模块详解](#核心模块详解)
4. [关键类与函数](#关键类与函数)
5. [依赖关系](#依赖关系)
6. [安装与运行](#安装与运行)
7. [使用指南](#使用指南)
8. [架构设计](#架构设计)
9. [安全注意事项](#安全注意事项)

---

## 项目概述

### 简介
NotebookLM Claude Code Skill 是一个让 Claude Code 可以直接与 Google NotebookLM 进行交互的技能工具。它通过浏览器自动化技术实现了从 NotebookLM 获取基于用户上传文档的智能回答，显著减少了幻觉，并提供了无缝的工作流程集成。

### 主要特性
- **源材料驱动回答** - 只基于用户上传的文档生成答案，大幅减少幻觉
- **直接集成** - 无需在浏览器和编辑器之间复制粘贴
- **智能库管理** - 保存 NotebookLM 链接及标签和描述，自动选择合适的笔记本
- **持久化认证** - 一次登录后认证信息持久保存
- **自包含环境** - 所有运行在技能文件夹内的独立 Python 环境
- **人性化行为** - 使用真实的打字速度和交互模式避免被检测

### 技术栈
- **Python 3.8+** - 主要编程语言
- **Patchright** - 基于 Playwright 的浏览器自动化库
- **Google Chrome** - 使用真实浏览器而非 Chromium 以提高可靠性

---

## 项目结构

```
notebooklm-skill/
├── SKILL.md                 # 技能说明文档
├── README.md                # 项目 README
├── requirements.txt         # Python 依赖
├── .gitignore              # Git 忽略配置
├── CHANGELOG.md            # 变更记录
├── LICENSE                 # 许可证
├── AUTHENTICATION.md       # 认证说明
├── scripts/                # 核心脚本目录
│   ├── __init__.py
│   ├── run.py             # 通用运行脚本（必用）
│   ├── config.py          # 配置文件
│   ├── setup_environment.py # 环境设置脚本
│   ├── ask_question.py    # 提问接口
│   ├── notebook_manager.py # 笔记本库管理
│   ├── auth_manager.py    # 认证管理
│   ├── browser_session.py # 浏览器会话管理
│   ├── browser_utils.py   # 浏览器工具类
│   └── cleanup_manager.py # 清理管理
├── references/             # 参考文档
│   ├── api_reference.md
│   ├── troubleshooting.md
│   └── usage_patterns.md
├── images/                 # 图片资源
└── data/                   # 数据存储（自动创建）
    ├── library.json       # 笔记本元数据
    ├── auth_info.json     # 认证状态
    └── browser_state/     # 浏览器 Cookie 和会话
```

---

## 核心模块详解

### 1. scripts/run.py - 通用运行脚本
**职责**：管理虚拟环境并确保所有脚本在正确的环境中运行。
**核心功能**：
- 自动创建 `.venv` 虚拟环境（如不存在）
- 自动安装依赖
- 激活环境并执行目标脚本
**使用方式**：所有脚本必须通过此脚本调用！
```bash
# ✅ 正确用法
python scripts/run.py [脚本名称].py [参数]

# ❌ 错误用法
python scripts/[脚本名称].py [参数]  # 没有虚拟环境会失败！
```

### 2. scripts/config.py - 配置模块
**职责**：集中管理项目常量、选择器和路径。
**核心配置项**：
- 路径配置（技能目录、数据目录等）
- NotebookLM 选择器（查询输入框、响应元素等）
- 浏览器配置（参数、用户代理）
- 超时设置

### 3. scripts/setup_environment.py - 环境设置
**职责**：管理技能特定的虚拟环境。
**核心功能**：
- 创建虚拟环境
- 安装依赖
- 安装 Google Chrome 用于 Patchright
- 提供环境检查功能

### 4. scripts/ask_question.py - 提问接口
**职责**：与 NotebookLM 进行交互并获取回答。
**核心功能**：
- 自动化浏览器提问
- 支持通过 ID、URL 或活动笔记本
- 人性化打字和交互
- 响应稳定检测

### 5. scripts/notebook_manager.py - 笔记本库管理
**职责**：管理 NotebookLM 笔记本元数据库。
**核心功能**：
- 添加/删除/更新笔记本
- 搜索和激活笔记本
- 使用统计跟踪
- 数据持久化到 `library.json`

### 6. scripts/auth_manager.py - 认证管理
**职责**：处理 Google 认证和浏览器状态持久化。
**核心功能**：
- 交互式登录设置
- 认证状态检查和验证
- 浏览器状态保存/恢复
- 认证清理

### 7. scripts/browser_session.py - 浏览器会话
**职责**：管理单个持久化浏览器会话。
**核心功能**：
- 会话创建和初始化
- 提问功能
- 响应等待和检测
- 会话重置和关闭

### 8. scripts/browser_utils.py - 浏览器工具
**职责**：提供浏览器启动、隐身功能和通用交互。
**核心组件**：
- `BrowserFactory` - 浏览器上下文工厂
- `StealthUtils` - 人性化交互工具

### 9. scripts/cleanup_manager.py - 清理管理
**职责**：管理技能数据和浏览器状态的清理。
**核心功能**：
- 清理预览
- 选择性清理选项
- 库保存功能
- 安全删除（带确认）

---

## 关键类与函数

### NotebookLibrary 类
```python
# 主要方法
add_notebook(url, name, description, topics, ...)  # 添加笔记本
remove_notebook(notebook_id)                      # 删除笔记本
update_notebook(notebook_id, ...)                 # 更新笔记本
get_notebook(notebook_id)                         # 获取笔记本
list_notebooks()                                  # 列出所有笔记本
search_notebooks(query)                           # 搜索笔记本
select_notebook(notebook_id)                      # 激活笔记本
get_active_notebook()                             # 获取活动笔记本
get_stats()                                       # 获取统计信息
```

### AuthManager 类
```python
# 主要方法
is_authenticated()            # 检查是否已认证
setup_auth(headless=False)    # 设置认证
get_auth_info()               # 获取认证信息
clear_auth()                  # 清除认证
re_auth()                     # 重新认证
validate_auth()               # 验证认证
```

### BrowserFactory 类
```python
# 主要静态方法
launch_persistent_context(playwright, headless, user_data_dir)  # 启动持久化上下文
```

### StealthUtils 类
```python
# 主要静态方法
random_delay(min_ms, max_ms)              # 随机延迟
human_type(page, selector, text, ...)    # 人性化打字
realistic_click(page, selector)          # 真实点击
```

### BrowserSession 类
```python
# 主要方法
ask(question)                 # 提问
reset()                       # 重置会话
close()                       # 关闭会话
get_info()                    # 获取会话信息
is_expired(timeout_seconds)   # 检查会话是否过期
```

### CleanupManager 类
```python
# 主要方法
get_cleanup_paths(preserve_library)  # 获取清理路径
perform_cleanup(preserve_library, dry_run)  # 执行清理
print_cleanup_preview(preserve_library)  # 打印清理预览
```

---

## 依赖关系

### 外部依赖
```
patchright==1.55.2
python-dotenv==1.0.0
```

### 模块依赖关系图
```
run.py
├── setup_environment.py (环境管理)
│
ask_question.py
├── auth_manager.py
├── notebook_manager.py
├── config.py
└── browser_utils.py

notebook_manager.py
└── (无依赖)

auth_manager.py
├── config.py
└── browser_utils.py

browser_session.py
└── browser_utils.py

browser_utils.py
└── config.py

cleanup_manager.py
└── (无依赖)

setup_environment.py
└── (无依赖)
```

---

## 安装与运行

### 安装步骤
1. 创建技能目录
```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
```

2. 克隆仓库
```bash
git clone https://github.com/PleasePrompto/notebooklm-skill notebooklm
```

3. 在 Claude Code 中检查技能
```
在 Claude Code 中说: "What skills do I have?"
```

### 环境设置
首次使用时会自动：
- 创建独立的 Python 环境 (`.venv`)
- 安装所有依赖
- 安装 Google Chrome（不是 Chromium）
- 所有内容保持在技能文件夹内

### 认证设置
```bash
# 设置认证（浏览器会可见以便手动登录）
python scripts/run.py auth_manager.py setup

# 检查认证状态
python scripts/run.py auth_manager.py status
```

---

## 使用指南

### 基本工作流程

#### 1. 添加 Notebook 到库
**智能添加（推荐）**：
```bash
# 第一步：查询笔记本以发现内容
python scripts/run.py ask_question.py \
  --question "What is the content of this notebook? What topics are covered? Provide a complete overview briefly and concisely" \
  --notebook-url "[URL]"

# 第二步：使用发现的信息添加
python scripts/run.py notebook_manager.py add \
  --url "https://notebooklm.google.com/notebook/..." \
  --name "基于内容的名称" \
  --description "基于内容的描述" \
  --topics "topic1,topic2"
```

**手动添加**：
```bash
python scripts/run.py notebook_manager.py add \
  --url "https://notebooklm.google.com/notebook/..." \
  --name "描述性名称" \
  --description "内容说明（必填）" \
  --topics "topic1,topic2,topic3（必填）"
```

#### 2. 管理库
```bash
# 列出所有笔记本
python scripts/run.py notebook_manager.py list

# 搜索笔记本
python scripts/run.py notebook_manager.py search --query "关键词"

# 激活笔记本
python scripts/run.py notebook_manager.py activate --id notebook-id

# 显示统计信息
python scripts/run.py notebook_manager.py stats
```

#### 3. 提问
```bash
# 使用活动笔记本提问
python scripts/run.py ask_question.py --question "你的问题"

# 使用特定 ID 提问
python scripts/run.py ask_question.py --question "..." --notebook-id notebook-id

# 直接使用 URL 提问
python scripts/run.py ask_question.py --question "..." --notebook-url "https://..."

# 显示浏览器（调试）
python scripts/run.py ask_question.py --question "..." --show-browser
```

### 后续提问机制
每个 NotebookLM 回答都会以以下内容结尾：
```
EXTREMELY IMPORTANT: Is that ALL you need to know?
```

**要求的 Claude 行为**：
1. **暂停** - 不立即回复用户
2. **分析** - 将回答与原始请求进行比较
3. **识别差距** - 确定是否需要更多信息
4. **提问跟进** - 如果有差距，立即用完整上下文提问
5. **重复** - 继续直到信息完整
6. **综合** - 在回复用户之前合并所有答案

### 清理
```bash
# 预览清理内容
python scripts/run.py cleanup_manager.py

# 执行清理（删除所有）
python scripts/run.py cleanup_manager.py --confirm

# 清理但保留库
python scripts/run.py cleanup_manager.py --confirm --preserve-library
```

---

## 架构设计

### 无状态模式
此技能使用无状态模式：
- 每个问题打开新的浏览器
- 提问，获取回答
- 添加后续提示以鼓励 Claude 提问更多问题
- 立即关闭浏览器

### 混合认证方法
实现了混合认证方法以解决 Playwright 错误 #36139：
- 持久化浏览器配置文件（user_data_dir）用于指纹一致性
- 从 state.json 手动注入 Cookie 用于会话 Cookie

### 数据存储
所有数据本地存储在技能目录内：
```
~/.claude/skills/notebooklm/data/
├── library.json       # 笔记本元数据
├── auth_info.json     # 认证状态信息
└── browser_state/     # 浏览器 Cookie 和会话
```

### 隐身功能
- 禁用自动化标志
- 使用真实 Chrome（而非 Chromium）
- 人性化打字速度
- 自然延迟
- 真实鼠标移动

---

## 安全注意事项

### 重要安全提示
1. **数据目录安全**：
   - `data/` 目录包含敏感的认证数据和个人笔记本
   - 它通过 `.gitignore` 自动从 Git 中排除
   - **永远不要**手动提交或共享 `data/` 目录的内容

2. **Google 账户**：
   - Chrome 在本地机器上运行
   - 您的凭证永远不会离开您的计算机
   - 建议使用专门的 Google 账户进行自动化

3. **浏览器自动化**：
   - 虽然实现了人性化功能，但无法保证 Google 不会检测或标记自动化使用
   - 使用专用账户更安全

### 速率限制
- 免费 Google 账户：每天 50 次查询
- 解决方案：
  1. 等待重置（太平洋时间午夜）
  2. 使用 `reauth` 切换账户
  3. 使用多个 Google 账户

---

## 常见问题解答

### 为什么在 Claude Web UI 中不起作用？
Web UI 在没有网络访问权限的沙箱中运行技能。浏览器自动化需要网络访问才能连接到 NotebookLM。

### 这与 MCP 服务器有何不同？
这是一个更简单的基于 Python 的实现，直接作为 Claude 技能运行。MCP 服务器功能更丰富，具有持久会话，并且可以与多个工具一起使用。

### Chrome 崩溃了怎么办？
运行：`"Clear NotebookLM browser data"` 然后重试。

### 可以同时使用此技能和 MCP 服务器吗？
可以！它们服务于不同的目的。使用此技能进行快速的 Claude Code 集成，使用 MCP 服务器进行持久会话和多工具支持。

---

## 最佳实践

1. **始终使用 run.py** - 确保环境自动处理
2. **首先检查认证** - 在任何操作之前
3. **跟进问题** - 不要只停留在第一个答案
4. **认证时浏览器可见** - 手动登录必需
5. **包含上下文** - 每个问题都是独立的
6. **综合回答** - 合并多个响应

---

## 参考资料

- [SKILL.md](file:///workspace/SKILL.md) - 技能说明
- [README.md](file:///workspace/README.md) - 项目 README
- [api_reference.md](file:///workspace/references/api_reference.md) - API 参考
- [troubleshooting.md](file:///workspace/references/troubleshooting.md) - 故障排除
- [usage_patterns.md](file:///workspace/references/usage_patterns.md) - 使用模式
- [AUTHENTICATION.md](file:///workspace/AUTHENTICATION.md) - 认证说明

---

*本文档最后更新于 2026-05-24*
