# 完整工具列表

本文档列出 Claude Code 中的所有工具（Tools），提供工具名称、用途、权限级别和文件位置。

## 概述

Claude Code 使用 `buildTool` 函数定义工具，所有工具遵循统一的结构模式。工具数量超过 40 个，涵盖文件操作、搜索、命令执行、网络请求等功能。

## 工具分类总览

| 分类 | 工具数量 | 主要功能 |
|------|---------|---------|
| 文件操作 | 5 | 读取、编辑、写入、笔记本编辑 |
| 搜索/查找 | 3 | Grep、Glob、文件搜索 |
| 命令执行 | 2 | Bash、PowerShell |
| 网络 | 2 | WebFetch、WebSearch |
| Agent/任务 | 8 | Agent创建、任务管理、后台任务 |
| MCP 相关 | 3 | MCP工具、资源列表、资源读取 |
| 配置/设置 | 2 | Config、权限设置 |
| Skill | 1 | Skill加载 |
| LSP | 1 | 语言服务器协议 |
| 其他 | 10+ | Brief、远程触发、Todo、计划模式等 |

## 完整工具列表

### 文件操作工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `Bash` | 执行 Shell 命令 | 需权限确认 | `tools/BashTool/BashTool.tsx` |
| `Read` | 读取文件内容 | 只读 | `tools/FileReadTool/FileReadTool.ts` |
| `Edit` | 编辑文件（字符串替换） | 需权限确认 | `tools/FileEditTool/FileEditTool.ts` |
| `Write` | 写入文件内容 | 需权限确认 | `tools/FileWriteTool/FileWriteTool.ts` |
| `NotebookEdit` | 编辑 Jupyter Notebook | 需权限确认 | `tools/NotebookEditTool/NotebookEditTool.ts` |

### 搜索工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `Grep` | 正则表达式搜索文件内容 | 只读 | `tools/GrepTool/GrepTool.ts` |
| `Glob` | Glob 模式匹配文件名 | 只读 | `tools/GlobTool/GlobTool.ts` |
| `ToolSearch` | 搜索可用工具 | 只读 | `tools/ToolSearchTool/ToolSearchTool.ts` |

### 网络工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `WebFetch` | 获取网页内容 | 只读 | `tools/WebFetchTool/WebFetchTool.ts` |
| `WebSearch` | 网络搜索 | 只读 | `tools/WebSearchTool/WebSearchTool.ts` |

### Agent/任务工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `Agent` | 创建子 Agent | 需权限确认 | `tools/AgentTool/AgentTool.tsx` |
| `Task` | 创建后台任务 | 需权限确认 | `tools/TaskCreateTool/TaskCreateTool.ts` |
| `TaskUpdate` | 更新任务状态 | 需权限确认 | `tools/TaskUpdateTool/TaskUpdateTool.ts` |
| `TaskGet` | 获取任务信息 | 只读 | `tools/TaskGetTool/TaskGetTool.ts` |
| `TaskStop` | 停止任务 | 需权限确认 | `tools/TaskStopTool/TaskStopTool.ts` |
| `TaskList` | 列出任务 | 只读 | `tools/TaskListTool/TaskListTool.ts` |
| `TodoWrite` | 写入 Todo 列表 | 需权限确认 | `tools/TodoWriteTool/TodoWriteTool.ts` |
| `TeamCreate` | 创建团队 | 需权限确认 | `tools/TeamCreateTool/TeamCreateTool.ts` |
| `TeamDelete` | 删除团队 | 需权限确认 | `tools/TeamDeleteTool/TeamDeleteTool.ts` |

### MCP 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `mcp__*` | MCP 服务器工具 | 依赖服务器 | `tools/MCPTool/MCPTool.ts` |
| `McpAuth` | MCP 认证 | 需权限确认 | `tools/McpAuthTool/McpAuthTool.ts` |
| `ListMcpResources` | 列出 MCP 资源 | 只读 | `tools/ListMcpResourcesTool/ListMcpResourcesTool.ts` |
| `ReadMcpResource` | 读取 MCP 资源 | 只读 | `tools/ReadMcpResourceTool/ReadMcpResourceTool.ts` |

### 配置/设置工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `Config` | 配置管理 | 需权限确认 | `tools/ConfigTool/ConfigTool.ts` |

### LSP 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `lsp_*` | LSP 相关操作 | 只读 | `tools/LSPTool/LSPTool.ts` |

包含的 LSP 子工具：
- `lsp_goto_definition` - 跳转到定义
- `lsp_find_references` - 查找引用
- `lsp_symbols` - 获取符号列表
- `lsp_diagnostics` - 获取诊断信息
- `lsp_prepare_rename` - 准备重命名
- `lsp_rename` - 重命名符号

### Skill 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `Skill` | 加载 Skill | 需权限确认 | `tools/SkillTool/SkillTool.ts` |

### 计划/工作树工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `EnterPlanMode` | 进入计划模式 | 需权限确认 | `tools/EnterPlanModeTool/EnterPlanModeTool.ts` |
| `ExitPlanMode` | 退出计划模式 | 需权限确认 | `tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` |
| `EnterWorktree` | 进入工作树 | 需权限确认 | `tools/EnterWorktreeTool/EnterWorktreeTool.ts` |
| `ExitWorktree` | 退出工作树 | 需权限确认 | `tools/ExitWorktreeTool/ExitWorktreeTool.ts` |

### Cron/调度工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `CronCreate` | 创建 Cron 任务 | 需权限确认 | `tools/ScheduleCronTool/CronCreateTool.ts` |
| `CronList` | 列出 Cron 任务 | 只读 | `tools/ScheduleCronTool/CronListTool.ts` |
| `CronDelete` | 删除 Cron 任务 | 需权限确认 | `tools/ScheduleCronTool/CronDeleteTool.ts` |

### 其他工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `Brief` | 生成简要总结 | 只读 | `tools/BriefTool/BriefTool.ts` |
| `RemoteTrigger` | 远程触发 | 需权限确认 | `tools/RemoteTriggerTool/RemoteTriggerTool.ts` |
| `SendMessage` | 发送消息到 Agent | 需权限确认 | `tools/SendMessageTool/SendMessageTool.ts` |
| `SyntheticOutput` | 合成输出 | 内部 | `tools/SyntheticOutputTool/SyntheticOutputTool.ts` |

### AST-grep 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `ast_grep_search` | AST 搜索 | 只读 | 通过工具系统注册 |
| `ast_grep_replace` | AST 替换 | 需权限确认 | 通过工具系统注册 |

### Session 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `session_list` | 列出 Session | 只读 | 通过工具系统注册 |
| `session_read` | 读取 Session | 只读 | 通过工具系统注册 |
| `session_search` | 搜索 Session | 只读 | 通过工具系统注册 |
| `session_info` | Session 信息 | 只读 | 通过工具系统注册 |

### Background 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `background_output` | 后台任务输出 | 只读 | 通过工具系统注册 |
| `background_cancel` | 取消后台任务 | 需权限确认 | 通过工具系统注册 |

### Look-at 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `look_at` | 分析媒体文件 | 只读 | 通过工具系统注册 |

### OMO Agent 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `call_omo_agent` | 调用 OMO Agent | 需权限确认 | 通过工具系统注册 |

### Interactive 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `interactive_bash` | TMUX 命令 | 需权限确认 | 通过工具系统注册 |

### Web Search (Exa) 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `websearch_web_search_exa` | Exa 网络搜索 | 只读 | 通过工具系统注册 |
| `grep_app_searchGitHub` | GitHub 代码搜索 | 只读 | 通过工具系统注册 |

### Context7 工具

| 工具名称 | 用途 | 权限级别 | 文件路径 |
|---------|------|---------|---------|
| `context7_resolve-library-id` | 解析库 ID | 只读 | 通过工具系统注册 |
| `context7_query-docs` | 查询文档 | 只读 | 通过工具系统注册 |

## 工具定义模式

所有工具使用 `buildTool` 函数定义：

```typescript
import { z } from 'zod/v4'
import { buildTool, type ToolDef } from '../Tool.js'
import { lazySchema } from '../utils/lazySchema.js'

const NAME = 'MyTool'
const inputSchema = lazySchema(() => z.strictObject({ ... }))

export const MyTool = buildTool({
  name: NAME,
  maxResultSizeChars: 100_000,
  async description(input, context) { return '...' },
  async prompt(input, context) { return '...' },
  get inputSchema() { return inputSchema() },
  userFacingName(input) { return NAME },
  isEnabled() { return true },
  isConcurrencySafe() { return true },
  isReadOnly() { return true },
  async checkPermissions(input, context) { return { behavior: 'allow' } },
  async call(input, context) { return { data: '...' } },
  // ... render 方法
} satisfies ToolDef<InputSchema, string>)
```

## 权限级别说明

| 权限级别 | 说明 | 示例工具 |
|---------|------|---------|
| 只读 | 不修改文件/状态 | Read, Grep, Glob, WebFetch |
| 需权限确认 | 可能修改文件/状态 | Bash, Edit, Write, Agent |
| 内部 | 仅内部使用 | SyntheticOutput |
| 依赖服务器 | 权限由 MCP 服务器决定 | mcp__* |

## 工具别名

某些工具有历史别名：

| 主名称 | 别名 | 说明 |
|-------|------|------|
| `Agent` | `Task` | 旧版本使用 Task 名称 |
| `Bash` | - | 无别名 |

## 总结

1. **工具总数超过 40+**，覆盖文件、搜索、命令、网络、Agent、MCP 等领域
2. **所有工具使用 `buildTool` 统一模式**定义
3. **权限分为只读、需确认、内部三种级别**
4. **工具支持别名机制**（如 Agent 别名 Task）
5. **LSP 和 MCP 工具**提供与外部系统的集成能力