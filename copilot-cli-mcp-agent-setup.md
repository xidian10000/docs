# Copilot CLI 配置 C/C++ 仓库：从初始化、Instructions、Agent/Skill、MCP（Jira/Confluence/Gerrit）到高效提示词（详细手册）
日期：2026-05-06  
适用环境：Terminal（Copilot CLI）为主，VS Code（Copilot Chat）为辅  
技术栈：C / C++

---

## 目录
- [1. 目标与最终状态](#1-目标与最终状态)
- [2. 核心概念：Instructions / Agent / Skill / MCP](#2-核心概念instructions--agent--skill--mcp)
- [3. 初始化：仓库准备（C/C++ 重点）](#3-初始化仓库准备cc-重点)
- [4. Instructions：文件放哪里、写什么](#4-instructions文件放哪里写什么)
- [5. 推荐目录结构（可直接照抄）](#5-推荐目录结构可直接照抄)
- [6. `.github/copilot-instructions.md` 模板（可复制粘贴）](#6-githubcopilot-instructionsmd-模板可复制粘贴)
- [7. Copilot CLI 工作流：Plan → Execute → Verify → Report](#7-copilot-cli-工作流plan--execute--verify--report)
- [8. MCP：接入 Jira / Confluence / Gerrit 的落地方法](#8-mcp接入-jira--confluence--gerrit-的落地方法)
- [9. MCP 安全与治理（企业内必做）](#9-mcp-安全与治理企业内必做)
- [10. Skill 沉淀：把高频任务写成团队资产](#10-skill-沉淀把高频任务写成团队资产)
- [11. C/C++ 仓库高频技能清单（建议先做 6 个）](#11-cc-仓库高频技能清单建议先做-6-个)
- [12. 高效提示词方法论（含模板库）](#12-高效提示词方法论含模板库)
- [13. 常见坑与对策（C/C++ 特别版）](#13-常见坑与对策cc-特别版)
- [14. 上线路线图（1~2 周落地）](#14-上线路线图12-周落地)
- [15. 你接下来需要提供的信息（我可据此定制为命令级操作手册）](#15-你接下来需要提供的信息我可据此定制为命令级操作手册)

---

## 1. 目标与最终状态

### 1.1 你要达成什么
把 Copilot 的使用“工程化”，让它在你的 C/C++ 仓库里稳定产出：
- **仓库级 instructions** 固化项目规则（编译/测试/风格/约束）
- 日常任务按 **agent 思维**执行：先计划、再实施、能验证、可汇报
- 通过 **MCP** 接 Jira/Confluence/Gerrit，自动拉取需求/设计/评审上下文
- 形成可复用的 **prompt 模板与技能库**，团队一致使用

### 1.2 什么叫“配置好”
新同事 clone 仓库后：
- 能在根目录看到 `.github/copilot-instructions.md`
- 能用固定模板，让 Copilot 输出：计划 → 修改建议 → 验证命令 → 风险点 → 可贴评审系统的总结
- MCP 可用时：能从 Jira/Confluence/Gerrit 拉信息来辅助开发与排障（默认只读）

---

## 2. 核心概念：Instructions / Agent / Skill / MCP

### 2.1 Instructions（指令/规范）
长期有效、跨任务通用的规则。典型内容：
- 如何 build / test / lint / format
- 编码规范：clang-format、命名、错误处理方式、日志规范
- 变更边界：不引入新依赖、不大重构、接口兼容要求
- 输出要求：必须给验证命令、必须列风险点

### 2.2 Agent（代理/执行者）
把任务按固定闭环做完的“角色”：
- **Plan**：先产出步骤与方案
- **Execute**：按步骤实现
- **Verify**：给出可执行验证清单（build/test/lint）
- **Report**：输出变更摘要、风险点、回滚策略

> Agent 不等于工具；agent 会调用工具（含 MCP）来完成任务。

### 2.3 Skill（技能/套路）
可复用的任务配方，让输出更稳定。例如：
- 修 CI 失败
- 添加 gtest
- ASan/UBSan 排障
- CMake 构建问题定位
- 小步重构

### 2.4 MCP（Model Context Protocol）
把外部系统（Jira/Confluence/Gerrit）以“工具”方式提供给 Copilot/Agent 使用的协议/机制。
- 读：检索、查询、拉取页面/issue/评审意见
- 写：评论、改状态等（强烈建议默认禁用或二次确认）

---

## 3. 初始化：仓库准备（C/C++ 重点）

### 3.1 先把工程“可运行入口”确定下来
你需要在仓库中明确这些命令（后面要写进 instructions）：

- 配置/生成：CMake / Autotools / Bazel（任选其一为主）
- 编译：Debug / Release
- 测试：ctest / gtest / 自研 runner
- 静态检查：clang-tidy / cppcheck
- 格式化：clang-format
- Sanitizer（建议）：ASan / UBSan / TSan（按需）

> 最理想的状态：把这些操作封装成 `tools/dev.sh` 或 `make` 目标，减少“命令漂移”。

### 3.2 仓库建议补齐的文件（提高 Copilot 成功率）
- `README.md`：最小可运行（build+test）示例
- `CONTRIBUTING.md`：提交、测试、风格约定
- `.clang-format`：格式统一
- `.clang-tidy`：静态检查规则（可选）
- `CMakePresets.json`：若用 CMake，强烈推荐（统一编译参数）

---

## 4. Instructions：文件放哪里、写什么

### 4.1 放哪里？
放在仓库根目录：
- `.github/copilot-instructions.md`

### 4.2 写什么？
必须包含四类信息：
1. **可执行命令**：build/test/format/tidy 的真实命令或脚本
2. **工程约束**：C/C++ 标准版本、编译器平台、依赖策略
3. **变更原则**：最小改动、先 plan、必须补测试
4. **输出要求**：验证命令清单、风险点、兼容性说明

---

## 5. 推荐目录结构（可直接照抄）

```text
.github/
  copilot-instructions.md

docs/
  copilot/
    prompt-templates.md
    skills/
      fix-ci.md
      add-gtest.md
      refactor-safe.md
      cmake-triage.md
      fix-memory.md
      performance-check.md

tools/ (可选，但非常推荐)
  dev.sh / bootstrap.sh