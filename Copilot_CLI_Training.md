# GitHub Copilot CLI 工程师培训手册

> **示例仓库**：GFXReconstruct　｜　**技术栈**：C++ / C  
> **运行环境**：Terminal (Copilot CLI) · VS Code Copilot Chat

---

## 目录

1. [运行环境介绍](#1-运行环境介绍)
2. [初始化与认证](#2-初始化与认证)
3. [copilot-instructions.md 配置](#3-copilot-instructionsmd-配置)
4. [MCP 服务接入（Jira / Confluence / Gerrit）](#4-mcp-服务接入)
5. [Skills 与 Agent 使用](#5-skills-与-agent-使用)
6. [高效提示词技巧](#6-高效提示词技巧)
7. [C++/C 实战案例](#7-cc-实战案例)
8. [最佳实践与总结](#8-最佳实践与总结)

---

## 1. 运行环境介绍

### Terminal（Copilot CLI）

```bash
gh copilot chat       # 启动交互式对话
gh copilot suggest    # 快速命令建议
gh copilot explain    # 解释命令
```

| 适合场景 | 说明 |
|---|---|
| 代码分析与重构建议 | 可直接引用本地文件路径 |
| Jira / Confluence 查询 | 通过 MCP 跨系统联动 |
| 批量自动化任务 | Plan 模式（Shift+Tab）多步骤执行 |
| Skills / Agents 调用 | 完整支持所有扩展能力 |

### VS Code Copilot Chat

| 适合场景 | 说明 |
|---|---|
| 内联代码补全 | Tab 补全，Ghost Text |
| 调试辅助 | `@terminal` 读取错误输出 |
| 整个项目上下文 | `@workspace` 引用所有文件 |
| 快速重构 | 选中代码后 Ctrl+I 内联编辑 |

> **共同点**：两种环境共享同一份 `copilot-instructions.md` 和 MCP 配置。

---

## 2. 初始化与认证

### Step 1：安装 GitHub CLI

```bash
# Windows
winget install GitHub.cli

# macOS
brew install gh

# Ubuntu / Debian
sudo apt install gh
```

### Step 2：安装 Copilot CLI 扩展

```bash
gh extension install github/gh-copilot
gh copilot --version    # 验证安装
```

### Step 3：认证登录

```bash
gh auth login
# 选择 GitHub.com → HTTPS → 浏览器授权

gh auth status          # 验证认证状态
```

### Step 4：VS Code 插件（可选）

在 VS Code 扩展市场搜索并安装：
- **GitHub Copilot** — 内联补全
- **GitHub Copilot Chat** — 对话窗口

> **前提**：需持有 GitHub Copilot 许可（Individual / Business / Enterprise）。

---

## 3. copilot-instructions.md 配置

### 文件位置与作用

```
.github/
└── copilot-instructions.md    ← 每次对话自动注入到 Copilot 上下文
```

此文件让 Copilot 了解项目的构建方式、架构约定和代码规范，**无需每次提问都重复背景信息**。

### 应该包含的内容

| 类别 | 示例内容 |
|---|---|
| 构建/测试命令 | `python scripts/build.py -j 8 --test-apps` |
| 高层架构 | capture pipeline、replay pipeline 的文件和职责 |
| 关键约定 | 使用 `GFXRECON_ASSERT`，ClangFormat 14 |
| 生成代码说明 | `generated_*.cpp/h` 禁止手动编辑 |
| 术语映射 | capture = encode = trace / replay = decode |

### 不应该包含的内容

- 通用编程原则（"写单元测试"、"用有意义的命名"）
- 显而易见的说明
- 冗长的文件清单（Copilot 可自己探索）
- 机密信息 / API Token

### 本仓库（GFXReconstruct）示例结构

```markdown
# GFXReconstruct Copilot Instructions

## Build & Test
python scripts/build.py -j 8 --test-apps
cd build/<platform>/<arch>/cmake_output && make -j 8
build/<platform>/<arch>/output/test/run-tests.sh
git clang-format-14   # 提交前格式化

## Architecture
- layer/ → encode/ → .gfxr file（capture 侧）
- file_processor → decoder → consumer（replay 侧）
- framework/generated/generated_*.cpp/h 禁止手动编辑

## Key Conventions
- 使用 GFXRECON_ASSERT，不用 assert
- 命名空间宏：GFXRECON_BEGIN/END_NAMESPACE(x)
- 指针判空：if (ptr == nullptr)
- ClangFormat 14 强制使用
- capture = encode = trace / replay = decode
```

---

## 4. MCP 服务接入

MCP（Model Context Protocol）让 Copilot 能直接读写 Jira、Confluence、Gerrit 等外部系统。

### 配置文件位置

```
# 项目级（仅当前仓库，推荐提交到 .gitignore）
.vscode/mcp.json

# 用户级（所有仓库）
~/.copilot/mcp.json                              # Linux / macOS
%APPDATA%\GitHub Copilot\mcp.json                # Windows
```

### 4.1 Jira 接入

```json
{
  "servers": {
    "jira": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-jira"],
      "env": {
        "JIRA_URL":       "https://your-company.atlassian.net",
        "JIRA_USERNAME":  "your.email@company.com",
        "JIRA_API_TOKEN": "${JIRA_API_TOKEN}"
      }
    }
  }
}
```

**获取 API Token**：Atlassian 账号 → 安全设置 → 创建 API Token  
**存入环境变量**（Windows PowerShell）：

```powershell
[Environment]::SetEnvironmentVariable("JIRA_API_TOKEN", "your-token", "User")
```

**使用示例提示词**：

```
查询 PROJ-1234 的详细信息和当前状态
列出所有分配给我的 In Progress Bug
根据这个崩溃日志创建一个 Bug ticket：<粘贴日志>
查找所有与 vulkan capture 相关的 Story
```

### 4.2 Confluence 接入

```json
"confluence": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-confluence"],
  "env": {
    "CONFLUENCE_URL":       "https://your-company.atlassian.net/wiki",
    "CONFLUENCE_USERNAME":  "your.email@company.com",
    "CONFLUENCE_API_TOKEN": "${CONFLUENCE_API_TOKEN}",
    "CONFLUENCE_SPACES_FILTER": "DEV,ARCH"
  }
}
```

> `CONFLUENCE_SPACES_FILTER` 限定搜索范围，可大幅提升结果精准度。

**使用示例提示词**：

```
搜索 Confluence 中关于"Vulkan capture layer"的文档
获取 DEV 空间下"架构设计"页面的内容
对比文档与当前代码，找出过时的内容
```

### 4.3 Gerrit 接入

Gerrit 暂无官方 MCP server，推荐两种方案：

#### 方案 A：自建 MCP Proxy（推荐，高频使用）

```bash
# 1. 使用社区 gerrit-mcp-server 实现
git clone https://github.com/example/gerrit-mcp-server
npm install && npm start

# 2. mcp.json 配置
"gerrit": {
  "url": "http://localhost:3333/sse",
  "env": {
    "GERRIT_URL":   "https://gerrit.your-company.com",
    "GERRIT_TOKEN": "${GERRIT_TOKEN}"
  }
}
```

#### 方案 B：直接在提示词中调用 REST API（偶发性使用）

```
调用 Gerrit REST API https://gerrit.company.com/a/changes/12345/detail
获取这个 Change 的 diff，并做代码审查，聚焦 C++ 内存安全问题。
Authorization: Bearer <token>
```

---

## 5. Skills 与 Agent 使用

### 5.1 Skills — 可复用专家技能

Skills 存放在 `.agents/skills/` 目录，每个 Skill 是带有说明文档的提示词模板，用于特定专业任务。

#### 本仓库已有 Skills

| Skill 名称 | 功能 |
|---|---|
| `validate_extension` | 验证 Vulkan 扩展在 GFXReconstruct 中的实现和支持情况 |
| `check_file_upstream` | 检查指定文件在上游合并后是否存在 Bug |
| `check_upstream_merge_commit` | 检查上游合并提交是否引入了问题 |

**调用方式**：

```
# 在 Copilot CLI 对话中直接描述任务，Copilot 会自动识别并调用相关 Skill
帮我验证 VK_EXT_mesh_shader 扩展是否完整支持

检查 framework/decode/vulkan_replay_consumer_base.cpp 的上游合并问题
```

#### 创建自定义 Skill

```
.agents/skills/
└── my-skill/
    ├── SKILL.md       ← 技能描述（触发条件、参数、使用方法）
    └── prompt.md      ← 实际提示词模板
```

### 5.2 Agent 类型与使用场景

| Agent | 用途 | 典型提示词 |
|---|---|---|
| `explore` | 并行探索多个模块，跨文件分析 | "分析 framework/decode/ 中所有 Vulkan Consumer 的继承层次" |
| `rubber-duck` | 方案评审，找出盲点和逻辑错误 | "我计划在 VulkanStateWriter 中新增 X，请评审这个方案" |
| `task` | 执行构建/测试/lint，返回摘要 | "运行 scripts/build.py 并报告构建错误" |
| `code-review` | 审查 diff，只报告真正的 Bug | "审查我的 staged changes，聚焦 C++ 安全问题" |
| `general-purpose` | 复杂多步骤任务 | "完整实现以下功能并更新测试..." |

> **推荐工作流**：`rubber-duck` 评审方案 → `task` 执行构建验证 → `code-review` 审查结果

---

## 6. 高效提示词技巧

### 6.1 CRAG 框架

每条高质量提示词包含四个要素：

```
C — Context  （上下文）  告诉 Copilot 你在哪个文件/函数/模块
R — Role     （角色）    指定专家角色
A — Action   （行动）    明确要做什么，一次一件事
G — Guard    （约束）    说明限制条件、风格要求、输出格式
```

**示例（完整 CRAG 提示词）**：

```
[Context] 我在修改 framework/encode/vulkan_capture_manager.cpp，
          这是 Vulkan 捕获层的核心管理类，负责序列化 API 调用。

[Role]    作为熟悉 Vulkan 图形 API 的 C++ 资深工程师，

[Action]  分析 PreQueueSubmit() 函数的线程安全模型，
          解释 shared_lock 与 unique_lock 的选择原因。

[Guard]   回答引用具体函数和文件名，
          不要修改任何代码，只做分析。
```

### 6.2 C++/C 专项提示词模式

#### 精确定位代码

```
在 `VulkanCaptureManager::PreQueueSubmit()` 函数（framework/encode/vulkan_capture_manager.cpp）中，
解释 std::shared_lock<ApiCallMutexT> 的作用以及为什么不用 unique_lock。
```

#### 代码审查模式

```
审查以下 C++ 代码，检查：
1. 内存泄漏 / Use-After-Free
2. 线程安全问题（注意 capture_mode_ 的访问）
3. 违反 GFXRECON 代码规范的地方（GFXRECON_ASSERT、命名空间宏）

<粘贴代码>
```

#### 重构约束

```
重构 dx12_state_tracker.cpp 中的 AddEntry 方法，要求：
- 不改变对外的模板函数签名
- 保持与 generated_dx12_state_table.h 的接口兼容
- 用 GFXRECON_ASSERT 替换所有 assert
- 不修改 generated_* 文件
```

#### 调试辅助

```
以下 crash stack trace 来自 Vulkan replay，
帮我定位根因并指出哪个文件需要修改：

<粘贴 stacktrace>
```

#### 生成代码骨架

```
参考 custom_vulkan_api_call_encoders.cpp 的模式，
为 vkNewExtensionFunction 生成 encode 和 decode 的 custom 实现骨架。
注意：
- 不要修改 generated_* 文件
- 使用 GFXRECON_BEGIN_NAMESPACE(gfxrecon) / GFXRECON_BEGIN_NAMESPACE(encode)
- 文件头添加 MIT license + LunarG copyright
```

#### 跨模块数据流追踪

```
追踪 VkBuffer 从 vkCreateBuffer（capture 端）到 replay 端重建的完整数据流，
列出涉及的所有文件和关键函数，以及数据在哪个环节发生了格式转换。
```

### 6.3 Plan 模式（多步骤任务）

按 `Shift+Tab` 进入 Plan 模式，Copilot 会先制定计划等待确认，再分步执行：

```
[[PLAN]] 为 GFXReconstruct 新增对 VK_KHR_new_extension 的 capture/replay 支持。
         包括：修改 Python 生成器、重新生成代码、实现 custom 编码/解码逻辑、添加测试。
```

---

## 7. C++/C 实战案例

### 案例一：理解 Trimming 机制

**场景**：新人工程师需要理解"为什么 Trim 能捕获中间帧"。

**提示词**：

```
我在学习 GFXReconstruct 的 trimming 机制。

请解释：
1. CaptureModeFlags 的三种状态（kModeDisabled / kModeTrack / kModeWrite）分别在什么时候激活？
2. 在 trim 开始时，VulkanStateWriter 是如何把当前 GPU 状态重建成 .gfxr 块的？
3. kPageGuard 内存追踪模式的原理是什么？

请结合具体文件和函数名说明（如 capture_manager.h、vulkan_state_writer.cpp）。
```

**期望 Copilot 输出**：
- `kModeTrack` 期间 `VulkanStateTracker` 如何静默记录所有对象变化
- `CheckStartCaptureForTrackMode()` 触发时 `VulkanStateWriter::WriteState()` 的调用链
- PageGuard = shadow allocation + SIGSEGV/guard-page 原理

---

### 案例二：Jira + 代码修复全流程

**完整工作流**（无需切换任何窗口）：

```bash
# Step 1：查询 Jira ticket
查询 GFXR-456 的详细描述和复现步骤

# Step 2：定位代码根因
根据 GFXR-456 描述的 crash，在 framework/decode/ 中定位可能的根因函数

# Step 3：生成修复方案
为上述根因生成修复代码，保持函数签名兼容，使用 GFXRECON_ASSERT

# Step 4：代码审查（调用 code-review agent）
审查我的修复 diff，聚焦安全性和向后兼容性

# Step 5：更新 Jira
把修复摘要写入 GFXR-456 的 comment，并将状态改为 In Review
```

---

### 案例三：新增 Vulkan 扩展支持

```
[Context] 我需要在 GFXReconstruct 中新增 VK_EXT_new_feature 扩展的 capture/replay 支持。
          相关 XML 注册表位于 external/Vulkan-Headers/registry/vk.xml。

[Role]    作为 GFXReconstruct 核心开发者，

[Action]  1. 确认需要修改哪些 Python 生成器文件
          2. 说明 custom_vulkan_*.cpp 中需要手写哪些特殊处理
          3. 给出完整的实现步骤清单

[Guard]   不要修改 generated_* 文件（这些由 generate_vulkan.py 自动生成）
          遵循 CONTRIBUTING.md 中的代码规范
```

---

## 8. 最佳实践与总结

### ✅ 推荐做法

| 实践 | 说明 |
|---|---|
| 持续维护 instructions.md | 与代码变更同步更新，是 Copilot 的"记忆" |
| 提示词包含文件路径 + 函数名 | 比模糊描述精确 10 倍 |
| 复杂任务先 rubber-duck 评审 | 在实现前发现设计缺陷，避免返工 |
| MCP Token 存入环境变量 | 绝对不写入代码仓库或 JSON 文件 |
| 用 Plan 模式处理多步骤任务 | Shift+Tab，先看计划再执行 |
| 人工验证生成的代码 | Copilot 不了解所有运行时约束 |
| 封装重复提示词为 Skill | 提升团队一致性 |

### ❌ 避免做法

| 反模式 | 原因 |
|---|---|
| 在提示词中粘贴密钥/密码 | 安全风险 |
| 不审查就 commit 生成代码 | Copilot 可能忽略项目特定约束 |
| 手动编辑 `generated_*.cpp/h` | 下次生成时会被覆盖 |
| 一次提问过多问题 | 一问一答效果更好，上下文更清晰 |
| instructions.md 写通用原则 | 浪费 context window，无实际帮助 |

### 核心配置清单

```
✅  .github/copilot-instructions.md  — 包含构建命令、架构说明、代码约定
✅  .vscode/mcp.json                 — 配置 Jira / Confluence / Gerrit
✅  .agents/skills/                  — 已有 validate_extension 等专业技能
✅  提示词遵循 Context → Role → Action → Guard 框架
✅  工作流：rubber-duck 评审 → task 执行 → code-review 审查
✅  敏感凭证通过环境变量注入，不写入任何文件
```

### 开始使用

```bash
# 在项目根目录打开终端
cd /path/to/gfxreconstruct
gh copilot chat
```

---

*GitHub Copilot CLI 培训手册 · GFXReconstruct C++/C 项目实战*
