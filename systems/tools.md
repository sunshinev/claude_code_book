# 工具系统详解

## 目录

- [系统概述](#系统概述)
- [核心概念](#核心概念)
- [buildTool 模式](#buildtool-模式)
- [工具列表](#工具列表)
- [工具生命周期](#工具生命周期)
- [权限检查机制](#权限检查机制)
- [代码示例](#代码示例)
- [总结](#总结)

---

## 系统概述

Claude Code 的工具系统是其核心功能之一，提供了 40+ 个工具，使 AI 能够与文件系统、终端、网络等进行交互。工具系统基于 TypeScript 和 Zod 构建，采用统一的 `buildTool` 模式来定义和管理工具。

工具系统的核心特点：

- **类型安全**：使用 Zod 进行输入验证，TypeScript 提供编译时类型检查
- **统一接口**：所有工具遵循相同的 `Tool` 类型定义
- **权限控制**：每个工具都有细粒度的权限检查机制
- **渲染抽象**：工具可以自定义 UI 渲染逻辑
- **沙箱隔离**：危险操作支持沙箱执行

---

## 核心概念

### Tool 类型定义

工具的核心类型定义在 `Tool.ts` 中：

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  // 工具名称
  readonly name: string
  
  // 工具别名（可选，用于向后兼容）
  aliases?: string[]
  
  // 输入 Schema（Zod）
  readonly inputSchema: Input
  
  // 输出 Schema（可选）
  outputSchema?: z.ZodType<unknown>
  
  // 核心方法
  call(
    args: z.infer<Input>,
    context: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: ToolCallProgress<P>,
  ): Promise<ToolResult<Output>>
  
  // 描述生成
  description(input: z.infer<Input>, options): Promise<string>
  
  // 权限检查
  checkPermissions(input: z.infer<Input>, context: ToolUseContext): Promise<PermissionResult>
  
  // 属性方法
  isEnabled(): boolean
  isConcurrencySafe(input: z.infer<Input>): boolean
  isReadOnly(input: z.infer<Input>): boolean
  isDestructive?(input: z.infer<Input>): boolean
  
  // UI 渲染方法
  renderToolUseMessage(...): React.ReactNode
  renderToolResultMessage?(...): React.ReactNode
  
  // 结果大小限制
  maxResultSizeChars: number
}
```

### ToolUseContext

工具执行时的上下文对象，包含所有必要的信息：

```typescript
export type ToolUseContext = {
  // 配置选项
  options: {
    commands: Command[]
    debug: boolean
    mainLoopModel: string
    tools: Tools
    verbose: boolean
    thinkingConfig: ThinkingConfig
    mcpClients: MCPServerConnection[]
    // ...
  }
  
  // 中断控制
  abortController: AbortController
  
  // 状态访问
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  
  // 文件状态缓存
  readFileState: FileStateCache
  
  // 消息列表
  messages: Message[]
  
  // ...
}
```

---

## buildTool 模式

`buildTool` 是创建工具的工厂函数，提供默认值并确保类型安全：

### 函数签名

```typescript
export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D>
```

### 默认值

`buildTool` 为常用方法提供安全的默认实现：

| 方法 | 默认值 | 说明 |
|------|--------|------|
| `isEnabled` | `() => true` | 默认启用 |
| `isConcurrencySafe` | `() => false` | 默认非并发安全 |
| `isReadOnly` | `() => false` | 默认为写操作 |
| `isDestructive` | `() => false` | 默认非破坏性 |
| `checkPermissions` | `{ behavior: 'allow' }` | 默认允许 |
| `toAutoClassifierInput` | `() => ''` | 默认跳过分类器 |
| `userFacingName` | `() => name` | 默认返回工具名 |

### 完整工具示例

```typescript
export const BashTool = buildTool({
  name: BASH_TOOL_NAME,
  searchHint: 'execute shell commands',
  maxResultSizeChars: 30_000,
  strict: true,
  
  async description({ description }) {
    return description || 'Run shell command';
  },
  
  async prompt() {
    return getSimplePrompt();
  },
  
  isConcurrencySafe(input) {
    return this.isReadOnly?.(input) ?? false;
  },
  
  isReadOnly(input) {
    const compoundCommandHasCd = commandHasAnyCd(input.command);
    const result = checkReadOnlyConstraints(input, compoundCommandHasCd);
    return result.behavior === 'allow';
  },
  
  toAutoClassifierInput(input) {
    return input.command;
  },
  
  async validateInput(input: BashToolInput): Promise<ValidationResult> {
    // 输入验证逻辑
    return { result: true };
  },
  
  async checkPermissions(input, context): Promise<PermissionResult> {
    return bashToolHasPermission(input, context);
  },
  
  async call(input, toolUseContext, canUseTool, parentMessage, onProgress) {
    // 核心执行逻辑
    // ...
    return { data: { stdout, stderr, interrupted: false } };
  },
  
  renderToolUseMessage,
  renderToolResultMessage,
  renderToolUseProgressMessage,
  // ...
} satisfies ToolDef<InputSchema, Out, BashProgress>);
```

---

## 工具列表

### 核心工具

| 工具名称 | 功能描述 | 只读 | 并发安全 |
|----------|----------|------|----------|
| `Read` | 读取文件内容 | ✅ | ✅ |
| `Write` | 写入文件内容 | ❌ | ❌ |
| `Edit` | 编辑文件内容 | ❌ | ❌ |
| `Bash` | 执行 Shell 命令 | 条件 | 条件 |
| `Glob` | 文件模式匹配搜索 | ✅ | ✅ |
| `Grep` | 文件内容搜索 | ✅ | ✅ |

### 网络工具

| 工具名称 | 功能描述 |
|----------|----------|
| `WebFetch` | 获取网页内容 |
| `WebSearch` | 网络搜索 |

### 任务管理工具

| 工具名称 | 功能描述 |
|----------|----------|
| `Task` | 创建后台任务 |
| `TaskOutput` | 获取任务输出 |
| `TaskStop` | 停止任务 |
| `TaskList` | 列出任务 |
| `TaskUpdate` | 更新任务状态 |

### 协作工具

| 工具名称 | 功能描述 |
|----------|----------|
| `Agent` | 创建子代理 |
| `SendMessage` | 发送消息 |
| `TodoWrite` | 管理 Todo 列表 |

### 系统工具

| 工具名称 | 功能描述 |
|----------|----------|
| `Config` | 配置管理 |
| `Skill` | 技能系统 |
| `MCP` | MCP 服务器工具 |
| `LSP` | LSP 语言服务 |

### 计划模式工具

| 工具名称 | 功能描述 |
|----------|----------|
| `EnterPlanMode` | 进入计划模式 |
| `ExitPlanMode` | 退出计划模式 |

### Notebook 工具

| 工具名称 | 功能描述 |
|----------|----------|
| `NotebookEdit` | 编辑 Jupyter Notebook |

### 其他工具

| 工具名称 | 功能描述 |
|----------|----------|
| `AskUserQuestion` | 向用户提问 |
| `ToolSearch` | 工具搜索 |
| `SyntheticOutput` | 合成输出 |
| `EnterWorktree` | 进入 Worktree |
| `ExitWorktree` | 退出 Worktree |

### Cron 工具

| 工具名称 | 功能描述 |
|----------|----------|
| `CronCreate` | 创建定时任务 |
| `CronDelete` | 删除定时任务 |
| `CronList` | 列出定时任务 |

---

## 工具生命周期

### 1. 工具发现与加载

```typescript
// tools.ts
export function getTools(context: ToolUseContext): Tools {
  const tools: Tool[] = [
    BashTool,
    FileReadTool,
    FileWriteTool,
    FileEditTool,
    GlobTool,
    GrepTool,
    // ...
  ];
  
  // 添加 MCP 工具
  tools.push(...getMCPTools(context.mcpClients));
  
  return tools;
}
```

### 2. 工具调用流程

```
用户请求 → API 返回 tool_use → 工具发现
    ↓
输入验证 (validateInput)
    ↓
权限检查 (checkPermissions + hasPermissionsToUseTool)
    ↓
执行调用 (call)
    ↓
结果处理 (mapToolResultToToolResultBlockParam)
    ↓
返回给 API
```

### 3. 权限检查流程

```
1. 检查工具是否被拒绝 (deny rules)
2. 检查工具是否需要询问 (ask rules)
3. 调用工具的 checkPermissions
4. 检查 bypassPermissions 模式
5. 检查工具级别的 allow rules
6. 转换 passthrough → ask
```

---

## 权限检查机制

### PermissionResult 类型

```typescript
export type PermissionResult<Input extends { [key: string]: unknown } = { [key: string]: unknown }> =
  | PermissionAllowDecision<Input>
  | PermissionAskDecision<Input>
  | PermissionDenyDecision
  | {
      behavior: 'passthrough'
      message: string
      // ...
    }
```

### 权限检查示例 (BashTool)

```typescript
// bashPermissions.ts
export async function bashToolHasPermission(
  input: BashToolInput,
  context: ToolUseContext,
): Promise<PermissionResult> {
  const { command } = input;
  const appState = context.getAppState();
  
  // 1. 检查沙箱
  if (shouldUseSandbox(input)) {
    // 沙箱内执行，自动允许
    return { behavior: 'allow' };
  }
  
  // 2. 检查危险命令
  if (isDangerousCommand(command)) {
    return {
      behavior: 'ask',
      message: `Dangerous command detected: ${command}`,
    };
  }
  
  // 3. 检查权限规则
  const ruleResult = checkCommandRules(command, appState);
  if (ruleResult) {
    return ruleResult;
  }
  
  // 4. 默认询问
  return { behavior: 'passthrough', message: 'Command requires approval' };
}
```

---

## 代码示例

### 创建简单的只读工具

```typescript
import { buildTool, type ToolDef } from '../Tool.js';
import { z } from 'zod/v4';

const inputSchema = z.strictObject({
  path: z.string().describe('Path to check'),
});

export const FileExistsTool = buildTool({
  name: 'FileExists',
  maxResultSizeChars: 1000,
  
  async description() {
    return 'Check if a file exists';
  },
  
  async prompt() {
    return 'Check if a file exists at the given path.';
  },
  
  isReadOnly() {
    return true;
  },
  
  isConcurrencySafe() {
    return true;
  },
  
  async call(input, context) {
    const fs = getFsImplementation();
    try {
      await fs.access(input.path);
      return { data: { exists: true } };
    } catch {
      return { data: { exists: false } };
    }
  },
  
  renderToolResultMessage(content) {
    return <Text>{content.exists ? 'File exists' : 'File not found'}</Text>;
  },
} satisfies ToolDef<typeof inputSchema, { exists: boolean }>);
```

### 创建带权限检查的工具

```typescript
export const SecureTool = buildTool({
  name: 'SecureOperation',
  maxResultSizeChars: 10_000,
  
  async checkPermissions(input, context) {
    const appState = context.getAppState();
    
    // 检查用户是否在受保护命名空间
    if (isInProtectedNamespace(input.target)) {
      return {
        behavior: 'ask',
        message: 'This operation affects protected files',
        decisionReason: { type: 'safetyCheck', reason: 'Protected namespace' },
      };
    }
    
    return { behavior: 'allow' };
  },
  
  async call(input, context) {
    // 执行安全操作
    return { data: { success: true } };
  },
} satisfies ToolDef<...>);
```

---

## 总结

Claude Code 的工具系统具有以下特点：

### 架构优势

1. **统一接口**：所有工具遵循相同的 `Tool` 类型，便于扩展和维护
2. **类型安全**：TypeScript + Zod 提供完整的类型检查和运行时验证
3. **权限控制**：细粒度的权限系统，支持规则、模式、沙箱等多种控制方式
4. **渲染抽象**：React 组件化的 UI 渲染，支持自定义样式和布局

### 设计模式

1. **工厂模式**：`buildTool` 函数统一创建工具实例
2. **策略模式**：不同工具实现不同的权限检查策略
3. **模板方法**：工具基类定义骨架，子类实现具体逻辑

### 扩展建议

1. 新建工具时始终使用 `buildTool` 函数
2. 为工具提供清晰的 `description` 和 `prompt`
3. 实现 `isReadOnly` 和 `isConcurrencySafe` 以优化并发
4. 为危险操作实现 `checkPermissions`
5. 使用 `maxResultSizeChars` 限制输出大小