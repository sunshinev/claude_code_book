# 模块划分

> 本文档详细分析 Claude Code 源码的目录结构和模块职责划分。

---

## 目录结构概览

Claude Code 源码包含 36+ 个模块目录，按功能职责清晰划分：

```
/Users/jaysun/www/github/claude_code_src/
├── commands/       # CLI 命令实现
├── components/     # React/Ink UI 组件
├── constants/      # 静态常量和配置
├── context/        # React context 提供者
├── hooks/          # React hooks
├── services/       # API 客户端、分析、MCP
├── state/          # 状态管理（store）
├── tools/          # 工具实现（Bash、Read 等）
├── types/          # 类型定义（打破循环）
├── utils/          # 工具函数
├── ink/            # Ink 终端 UI 工具
├── bootstrap/      # 应用初始化状态
├── migrations/     # 数据迁移脚本
├── bridge/         # Bridge 模式功能
├── assistant/      # Assistant/Kairos 模式
├── coordinator/    # Coordinator 模式
├── skills/         # Skills 系统
├── plugins/        # Plugin 系统
├── vim/            # Vim 模拟
├── voice/          # Voice 模式
├── buddy/          # Buddy 宠物系统（隐藏功能）
├── cli/            # CLI 入口点
├── entrypoints/    # 多入口点配置
├── keybindings/    # 键盘绑定
├── memdir/         # 内存目录管理
├── moreright/      # 权限扩展
├── native-ts/      # Native TypeScript 模块
├── outputStyles/   # 输出样式定义
├── query/          # 查询系统
├── remote/         # 远程执行
├── schemas/        # Zod schemas 定义
├── screens/        # 屏幕组件
├── server/         # 本地服务器
├── tasks/          # 任务管理
├── upstreamproxy/  # 上游代理
└── migrations/     # 数据迁移
```

---

## 核心模块详解

### 1. 命令层 (`commands/`)

CLI 命令的实现目录，包含 50+ 个命令：

| 子目录/文件 | 职责 | 关键命令 |
|-------------|------|----------|
| `index.ts` | 命令注册入口 | 注册所有命令 |
| `ultraplan.tsx` | ULTRAPLAN 规划 | 30分钟深度思考 |
| `startWork.tsx` | 开始工作 | 从 Prometheus plan 启动 |
| `git*.ts` | Git 操作 | commit、rebase、squash 等 |
| `voice*.ts` | 语音模式 | Voice 相关命令 |

**命令系统特点**：
- 每个命令独立文件
- 使用统一的命令注册机制
- 支持子命令和参数解析

---

### 2. UI 层 (`components/` + `ink/`)

终端 UI 的实现，基于 Ink（React for CLI）：

| 目录 | 职责 | 关键组件 |
|------|------|----------|
| `components/` | React 组件 | Spinner、MessageList、PromptInput 等 |
| `ink/` | Ink 工具 | Box、Text、useInput 等 Ink 封装 |

**组件特点**：
- 使用 React Compiler 优化
- 支持 React hooks
- 终端渲染优化

**示例组件**：

```typescript
// components/Spinner.tsx
import { c as _c } from "react/compiler-runtime";
import { Box, Text } from '../ink.js'

function Spinner(props) {
  const $ = _c(3);  // Compiler 缓存
  // ...
}
```

---

### 3. 工具层 (`tools/`)

40+ 工具的实现目录：

| 子目录 | 职责 | 工具数量 |
|--------|------|----------|
| `BashTool/` | Bash 命令执行 | 1 + 多个辅助文件 |
| `FileReadTool/` | 文件读取 | 1 |
| `FileWriteTool/` | 文件写入 | 1 |
| `GrepTool/` | 内容搜索 | 1 |
| `GlobTool/` | 文件模式匹配 | 1 |
| `LSPTool/` | LSP 操作 | 1 + 辅助文件 |
| `WebFetchTool/` | 网页获取 | 1 |
| `WebSearchTool/` | 网络搜索 | 1 |
| `MCPTool/` | MCP 协议 | 1 |
| `TaskCreateTool/` | 创建任务 | 1 |
| `TaskUpdateTool/` | 更新任务 | 1 |
| `TaskListTool/` | 列出任务 | 1 |
| `SkillTool/` | Skills 调用 | 1 |
| `PowerShellTool/` | PowerShell 命令 | 1 + 多个辅助文件 |

**每个工具目录结构**：

```
tools/BashTool/
├── bashPermissions.ts    # 权限检查
├── shouldUseSandbox.ts   # Sandbox 决策
├── pathValidation.ts     # 路径验证
├── readOnlyValidation.ts # 只读验证
├── commandSemantics.ts   # 命令语义分析
├── destructiveCommandWarning.ts # 危险命令警告
├── prompt.ts             # Prompt 生成
├── toolName.ts           # 工具名称常量
└── utils.ts              # 辅助函数
```

---

### 4. 服务层 (`services/`)

后端服务和 API 集成：

| 子目录 | 职责 |
|--------|------|
| `tools/` | 工具执行服务 |
| `api/` | API 客户端 |
| `autoDream/` | Dream 记忆整合服务 |
| `analytics/` | 遥测和分析 |
| `mcp/` | MCP 服务器管理 |
| `git/` | Git 操作服务 |
| `clipboard/` | 剪贴板操作 |
| `voice/` | 语音服务 |

**关键服务**：

```typescript
// services/tools/toolExecution.ts
export async function executeTool(
  toolName: string,
  input: unknown,
  context: ToolContext
): Promise<ToolResult>

// services/autoDream/autoDream.ts
export async function runDreamConsolidation(
  sessions: Session[]
): Promise<ConsolidationResult>
```

---

### 5. 状态层 (`state/`)

全局状态管理：

| 文件 | 职责 |
|------|------|
| `AppState.tsx` | 主状态 store |
| `toolPermissionContext.ts` | 权限上下文状态 |
| `messageContext.ts` | 消息上下文状态 |
| `sessionContext.ts` | 会话上下文状态 |

**状态管理特点**：
- Zustand-like store 实现
- React hooks 集成 (`useAppState`)
- 双层状态架构（全局 + 局部）

---

### 6. 类型层 (`types/`)

纯类型定义，用于打破循环依赖：

| 文件 | 职责 |
|------|------|
| `ids.ts` | 品牌类型 ID（SessionId、AgentId） |
| `message.ts` | 消息类型定义 |
| `tool.ts` | 工具类型定义 |
| `utils.ts` | DeepImmutable 等工具类型 |
| `session.ts` | 会话类型定义 |
| `permission.ts` | 权限类型定义 |

**品牌类型示例**：

```typescript
// types/ids.ts
export type SessionId = string & { readonly __brand: 'SessionId' }
export type AgentId = string & { readonly __brand: 'AgentId' }

export function asSessionId(id: string): SessionId {
  return id as SessionId
}
```

---

## 隐藏功能模块

### Buddy 系统 (`buddy/`)

电子宠物系统：

| 文件 | 职责 |
|------|------|
| `sprites.ts` | 18种物种 ASCII 精灵定义 |
| `companion.ts` | 宠物生成和管理 |
| `types.ts` | 物种和稀有度类型 |
| `prompt.ts` | Prompt 注入 |
| `CompanionSprite.tsx` | 渲染组件 |
| `useBuddyNotification.tsx` | 通知 hook |

---

### KAIROS 系统 (`assistant/`)

常驻助手模式：

| 文件 | 职责 |
|------|------|
| `index.ts` | 主入口 |
| `sessionHistory.ts` | 会话历史管理 |
| `kairosPrompt.ts` | Kairos prompt |
| `dailyLog.ts` | Daily log 管理 |

---

### Coordinator 系统 (`coordinator/`)

多代理编排：

| 文件 | 职责 |
|------|------|
| `coordinatorMode.ts` | Coordinator 模式入口 |
| `scratchpad.ts` | Scratchpad 共享存储 |
| `taskScheduler.ts` | 任务调度 |

---

### Dream 系统 (`services/autoDream/`)

记忆整合服务：

| 文件 | 职责 |
|------|------|
| `autoDream.ts` | 主服务入口 |
| `config.ts` | 配置（时间门控等） |
| `consolidationLock.ts` | 锁机制 |
| `consolidationPrompt.ts` | 整合 prompt |

---

## 模块依赖关系

### 依赖层级

```
Layer 0 (基础层):
  types/ → 无依赖，纯类型定义

Layer 1 (工具层):
  utils/ → 依赖 types/
  constants/ → 依赖 types/

Layer 2 (服务层):
  services/ → 依赖 utils/, types/
  
Layer 3 (状态层):
  state/ → 依赖 services/, utils/, types/

Layer 4 (UI层):
  components/ → 依赖 state/, services/
  ink/ → 依赖 utils/

Layer 5 (命令层):
  commands/ → 依赖所有下层
  tools/ → 依赖所有下层

Layer 6 (特性层):
  buddy/ → 编译时条件导入
  assistant/ → 编译时条件导入
  coordinator/ → 编译时条件导入
  voice/ → 编译时条件导入
```

### 循环依赖解决方案

使用 `types/` 目录打破循环：

```typescript
// 问题：services/message.ts 需要 state/AppState.ts，后者也需要 services/

// 解决：将共享类型移到 types/
// types/message.ts - 纯类型，无导入
export type Message = { ... }

// services/message.ts - 导入类型
import type { Message } from '../types/message.js'

// state/AppState.ts - 导入类型
import type { Message } from '../types/message.js'
```

---

## 模块职责矩阵

| 模块 | 核心职责 | 依赖级别 | 特性标志控制 |
|------|----------|----------|--------------|
| `commands/` | CLI 入口 | 最高层 | 部分 |
| `tools/` | 工具实现 | 高层 | 无 |
| `services/` | 后端服务 | 中层 | 部分 |
| `state/` | 状态管理 | 中层 | 无 |
| `components/` | UI 渲染 | 中层 | 无 |
| `types/` | 类型定义 | 基础层 | 无 |
| `utils/` | 工具函数 | 基础层 | 无 |
| `buddy/` | 隐藏功能 | 特性层 | `BUDDY` |
| `assistant/` | 隐藏功能 | 特性层 | `KAIROS` |
| `coordinator/` | 隐藏功能 | 特性层 | `COORDINATOR_MODE` |
| `voice/` | 隐藏功能 | 特性层 | `VOICE_MODE` |
| `bridge/` | 隐藏功能 | 特性层 | `BRIDGE_MODE` |

---

## 总结

### 模块设计特点

1. **清晰的分层架构**：从基础 types 到高层 commands，职责明确
2. **循环依赖解决**：通过 types 目录隔离共享类型
3. **特性标志控制**：隐藏功能通过编译时标志隔离
4. **单一职责原则**：每个模块职责清晰，边界明确
5. **工具模块化**：每个工具独立目录，包含权限、验证、prompt 等

### 最佳实践

- 新增模块时明确所属层级
- 类型定义放在 types/ 打破循环
- 隐藏功能使用特性标志隔离
- 工具实现遵循 buildTool 模式
- 组件使用 React Compiler 优化

---

**相关文档**：
- [核心架构](core.md) - 整体架构设计
- [依赖关系](dependencies.md) - 详细依赖分析
- [启动流程](startup.md) - 模块加载顺序