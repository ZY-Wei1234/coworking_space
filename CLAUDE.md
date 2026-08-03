# 共享协作空间

> 这是一个 Claude Code 团队协作的共享工作区。任何克隆此仓库的团队成员都会自动加载这些配置，获得统一的 Claude Code 协作环境。

---

## 工作区用途

本空间用于存放团队共享的 Claude Code 配置，包括：
- 共享的项目上下文和规范（本文件）
- 统一的权限和 Hook 设置（`.claude/settings.json`）
- 团队共用的自定义命令（`.claude/commands/`）
- 自定义 Agent 定义（`.claude/agents/`）
- 共享的 MCP 服务器配置（`.claude/mcp.json`）

## 使用方式

1. Clone 此仓库到本地
2. 在此目录下打开 Claude Code
3. Claude Code 会自动加载 `CLAUDE.md` 和 `.claude/` 下的所有配置
4. 使用 `/deploy`、`/code-reviewer` 等团队共享命令

## 维护约定

- **CLAUDE.md 保持更新**：像维护 README 一样维护它，特别是"当前进行中的工作"部分
- **敏感信息用环境变量**：所有密钥、Token 使用 `$ENV_VAR` 引用，不硬编码
- **新配置先讨论**：对 `.claude/settings.json`、`mcp.json` 的修改应先经过团队讨论
- **命令文档清晰**：每个自定义命令的 `.md` 文件应包含清晰的用途说明和使用示例

## 当前进行中的工作

- 初始化共享协作空间基础结构
