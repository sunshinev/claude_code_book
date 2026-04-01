# 命名规范

本文档详细说明 Claude Code 源码中的命名约定，确保代码风格一致性。

## 概述

Claude Code 项目遵循严格的命名规范，使用 TypeScript/JavaScript 生态系统的最佳实践，并结合项目特有的约定（如品牌类型）。

## 命名约定表格

| 类型 | 约定 | 示例 |
|------|------|------|
| 类型/类 | PascalCase | `AbortError`, `ToolPermissionContext` |
| React 组件 | PascalCase | `Spinner`, `AppStateProvider` |
| 函数 | camelCase | `formatFileSize`, `isAbortError` |
| 变量 | camelCase | `toolPermissionContext` |
| 常量 | UPPER_SNAKE_CASE | `BASH_TOOL_NAME`, `NO_CONTENT_MESSAGE` |
| 文件（组件） | PascalCase | `Spinner.tsx`, `AppState.tsx` |
| 文件（工具） | camelCase | `array.ts`, `format.ts` |
| 文件扩展名 | React 用 `.tsx` | 纯 TypeScript 用 `.ts` |

## 详细规范

### 类型和类命名

类型和类使用 PascalCase 命名：

```typescript
// 正确 ✓
export class ConfigParseError extends Error { ... }
export type ToolPermissionContext = DeepImmutable<{ ... }>

// 错误 ✗
export class configParseError extends Error { ... }
export type tool_permission_context = { ... }
```

### React 组件命名

React 组件同样使用 PascalCase：

```typescript
// 正确 ✓
function Spinner() { ... }
function AppStateProvider() { ... }

// 错误 ✗
function spinner() { ... }
function appStateProvider() { ... }
```

### 函数命名

函数使用 camelCase，以下为常见模式：

| 前缀/模式 | 含义 | 示例 |
|----------|------|------|
| `is*` | 判断函数（返回 boolean） | `isAbortError`, `isENOENT` |
| `get*` | 获取函数 | `getCwd`, `getAppState` |
| `set*` | 设置函数 | `setAppState`, `setToolJSX` |
| `check*` | 检查函数 | `checkPermissions`, `checkReadOnlyConstraints` |
| `validate*` | 验证函数 | `validateInput` |
| `create*` | 创建函数 | `createUserMessage`, `createAgentId` |
| `build*` | 构建函数 | `buildTool`, `buildConsolidationPrompt` |
| `register*` | 注册函数 | `registerAsyncAgent`, `registerForeground` |
| `render*` | 渲染函数 | `renderToolUseMessage`, `renderToolResultMessage` |
| `parse*` | 解析函数 | `parseForSecurity`, `parseSedEditCommand` |
| `extract*` | 提取函数 | `extractTextContent`, `extractClaudeCodeHints` |
| `expand*` | 扩展函数 | `expandPath` |

```typescript
// 正确 ✓
export function formatFileSize(sizeInBytes: number): string { ... }
export function isAbortError(e: unknown): boolean { ... }

// 错误 ✗
export function FormatFileSize(sizeInBytes: number): string { ... }
export function is_abort_error(e: unknown): boolean { ... }
```

### 变量命名

变量使用 camelCase：

```typescript
// 正确 ✓
const toolPermissionContext = appState.toolPermissionContext
const abortController = new AbortController()

// 错误 ✗
const ToolPermissionContext = appState.toolPermissionContext
const abort_controller = new AbortController()
```

### 常量命名

常量使用 UPPER_SNAKE_CASE：

```typescript
// 正确 ✓
export const BASH_TOOL_NAME = 'Bash'
export const NO_CONTENT_MESSAGE = 'No content'
export const PROGRESS_THRESHOLD_MS = 2000

// 错误 ✗
export const bashToolName = 'Bash'
export const NoContentMessage = 'No content'
```

### 文件命名

#### React 组件文件

React 组件文件使用 PascalCase 并带 `.tsx` 扩展名：

```
components/Spinner.tsx
components/Message.tsx
components/PromptInput/PromptInput.tsx
```

#### 工具函数文件

工具函数文件使用 camelCase 并带 `.ts` 扩展名：

```
utils/array.ts
utils/format.ts
utils/messages.ts
utils/permissions/filesystem.ts
```

#### 工具定义文件

工具定义文件使用 PascalCase 前缀：

```
tools/BashTool/BashTool.tsx
tools/GrepTool/GrepTool.ts
tools/FileReadTool/FileReadTool.ts
```

## 特殊命名规范

### 品牌 ID 类型

使用品牌类型防止 ID 类型混淆：

```typescript
// types/ids.ts
export type SessionId = string & { readonly __brand: 'SessionId' }
export type AgentId = string & { readonly __brand: 'AgentId' }
export type MessageId = string & { readonly __brand: 'MessageId' }
export type ToolUseId = string & { readonly __brand: 'ToolUseId' }

// 使用工厂函数创建
export function asSessionId(id: string): SessionId
export function toAgentId(s: string): AgentId | null
export function createAgentId(): AgentId
```

**目的**：品牌类型确保不同类型的 ID 不会被混淆使用，TypeScript 会在编译时检查类型兼容性。

### 错误类命名

错误类应具有描述性名称，包含上下文：

```typescript
// utils/errors.ts
export class ConfigParseError extends Error {
  filePath: string
  defaultConfig: unknown
  
  constructor(message: string, filePath: string, defaultConfig: unknown) {
    super(message)
    this.name = 'ConfigParseError'
    this.filePath = filePath
    this.defaultConfig = defaultConfig
  }
}

export class ShellError extends Error { ... }
export class TelemetrySafeError extends Error { ... }
```

### Schema 命名

Zod schema 变量命名：

```typescript
// 使用 lazySchema 函数包装
const inputSchema = lazySchema(() => z.strictObject({ ... }))
const outputSchema = lazySchema(() => z.object({ ... }))

// 类型推断使用 InputSchema/OutputSchema 别名
type InputSchema = ReturnType<typeof inputSchema>
type OutputSchema = ReturnType<typeof outputSchema>
```

## 私有变量/方法命名

TypeScript 私有成员不使用前缀（依赖 `private` 关键字）：

```typescript
class MyClass {
  private internalState: string  // 不使用 _internalState
  
  private computeInternal(): void { ... }
}
```

## 布尔变量命名

布尔变量使用 `is*`, `has*`, `should*`, `can*` 等前缀：

```typescript
// 正确 ✓
let isLoading: boolean
let hasChanges: boolean
let shouldRunAsync: boolean
let canReadOutputFile: boolean
let isBackgrounded: boolean

// 错误 ✗
let loading: boolean
let changes: boolean
```

## 事件/回调命名

事件处理函数使用 `on*` 或 `handle*` 前缀：

```typescript
// 正确 ✓
function onProgress(data: ProgressData): void { ... }
function handleError(error: Error): void { ... }
function onSubmit(): void { ... }

// Props 中的回调
interface Props {
  onMessage?: (msg: Message) => void
  onError?: (err: Error) => void
}
```

## 总结

1. **严格遵循 PascalCase/camelCase/UPPER_SNAKE_CASE 区分**
2. **使用品牌类型区分不同 ID 类型**
3. **函数命名使用语义化前缀（is, get, set, create 等）**
4. **布尔变量使用 is/has/should/can 前缀**
5. **文件命名与内容类型匹配（组件=tsx, 工具=ts）**