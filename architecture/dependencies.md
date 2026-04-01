# 依赖关系分析

> Claude Code 的依赖管理采用了严格的策略，通过分离类型目录、惰性导入和品牌类型，有效解决了循环依赖问题，同时保持类型安全。

---

## 目录

- [依赖关系概览](#依赖关系概览)
- [导入风格规范](#导入风格规范)
- [循环依赖解决方案](#循环依赖解决方案)
- [types 目录的作用](#types-目录的作用)
- [依赖层级分析](#依赖层级分析)
- [总结](#总结)

---

## 依赖关系概览

Claude Code 的依赖关系遵循清晰的层级结构，确保模块间的解耦和可维护性：

```
┌─────────────────────────────────────────────────────┐
│                   main.tsx                          │
│              (顶级入口点)                            │
└─────────────────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
   ┌─────────      ┌─────────      ┌─────────
   │ commands│     │ REPL     │     │ init()  │
   └─────────      └─────────      └─────────
        │                │                │
        └────────────────┼────────────────┘
                         ↓
    ┌──────────────────────────────────────┐
    │         bootstrap/state.ts           │
    │       (全局状态管理)                 │
    └──────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
   ┌─────────      ┌─────────      ┌─────────
   │services │     │ tools    │     │ utils   │
   └─────────      └─────────      └─────────
        │                │                │
        └────────────────┼────────────────┘
                         ↓
    ┌──────────────────────────────────────┐
    │            types/                    │
    │     (纯类型定义，无依赖)             │
    └──────────────────────────────────────┘
```

### 依赖层级表

| 层级 | 目录 | 依赖层级 | 可导入 |
|------|------|----------|--------|
| **Level 0** | `types/` | 最底层 | 无依赖（纯类型） |
| **Level 1** | `utils/`, `constants/` | 基础层 | Level 0 |
| **Level 2** | `bootstrap/`, `context/` | 状态层 | Level 0-1 |
| **Level 3** | `services/`, `tools/` | 服务层 | Level 0-2 |
| **Level 4** | `state/`, `components/` | 应用层 | Level 0-3 |
| **Level 5** | `commands/`, `entrypoints/` | CLI 层 | Level 0-4 |
| **Level 6** | `main.tsx` | 顶层入口 | Level 0-5 |

---

## 导入风格规范

Claude Code 遵循严格的导入风格规范，确保代码一致性和避免模块解析问题。

### 1. 带 `.js` 扩展名的 ES 模块导入

所有导入必须使用 `.js` 扩展名，即使源文件是 `.ts`：

```typescript
// ✅ 正确 - 使用 .js 扩展名
import { count } from './utils/array.js'
import type { Message } from './types/message.js'

// ❌ 错误 - 缺少 .js 扩展名
import { count } from './utils/array'
import type { Message } from './types/message'
```

**原因**：
- Bun/ES 模块解析要求明确扩展名
- 避免模块解析歧义
- 确保跨平台一致性

### 2. 类型导入分离

将类型导入与常规导入分开，使用 `import type`：

```typescript
// ✅ 正确 - 类型导入分离
import type { Message } from './types/message.js'
import type { z } from 'zod/v4'
import { createMessage } from './utils/messages.ts'  // 常规导入

// ❌ 错误 - 混合导入
import { Message, createMessage } from './utils/messages.js'
```

**好处**：
- 编译器可以区分类型和值
- 更好的类型擦除优化
- 避免循环依赖（类型导入不会执行代码）

### 3. 特殊导入标记

某些文件有特殊的导入标记，**不得重新排序**：

```typescript
// biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered
import { profileCheckpoint } from './utils/startupProfiler.js'
// 这些导入必须保持确切顺序用于启动性能分析
```

**原因**：
- 启动性能分析依赖精确的时间点
- Side-effect imports 需要特定顺序
- 导入顺序影响初始化时机

### 4. 惰性导入（避免循环依赖）

使用 `require()` 延迟加载模块，避免循环依赖：

```typescript
// ✅ 正确 - 惰性导入避免循环依赖
const getTeammateUtils = () => require('./utils/teammate.js') as typeof import('./utils/teammate.js');
const getTeammatePromptAddendum = () => require('./utils/swarm/teammatePromptAddendum.js') as typeof import('./utils/swarm/teammatePromptAddendum.js');

// 调用时才加载
const teammateUtils = getTeammateUtils();
```

### 5. 条件导入（Feature Flags）

使用编译时特性标志进行条件导入：

```typescript
// ✅ 正确 - 条件导入（未启用的功能不会被打包）
const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js') as typeof import('./coordinator/coordinatorMode.js')
  : null;

const assistantModule = feature('KAIROS')
  ? require('./assistant/index.js') as typeof import('./assistant/index.js')
  : null;

// 使用前检查
if (feature('COORDINATOR_MODE') && coordinatorModeModule) {
  coordinatorModeModule.startCoordinatorMode();
}
```

---

## 循环依赖解决方案

循环依赖是大型 TypeScript 项目的常见问题。Claude Code 采用多种策略解决。

### 1. 分离 types 目录

最核心的策略是将纯类型定义分离到独立的 `types/` 目录：

```
types/
├── ids.ts           # SessionId, AgentId, MessageId 等品牌类型
├── message.ts       # Message 类型定义
├── logs.ts          # LogOption 类型
├── hooks.ts         # Hook 相关类型
├── textInputTypes.ts # TextInput 相关类型
└── utils.ts         # DeepImmutable 等工具类型
```

**原则**：`types/` 目录中的文件**不导入任何其他模块**（除了外部类型库）：

```typescript
// types/ids.ts - 纯类型定义，无依赖

export type SessionId = string & { readonly __brand: 'SessionId' }
export type AgentId = string & { readonly __brand: 'AgentId' }
export type MessageId = string & { readonly __brand: 'MessageId' }

export function asSessionId(id: string): SessionId {
  return id as SessionId
}

export function toAgentId(s: string): AgentId | null {
  if (isValidAgentIdFormat(s)) {
    return s as AgentId
  }
  return null
}

// 仅导入外部类型库
import type { z } from 'zod/v4'
```

### 2. 惰性导入打破循环

当两个模块相互依赖时，使用惰性导入打破循环：

```typescript
// main.tsx 依赖 teammate.ts
// teammate.ts 依赖 AppState.tsx
// AppState.tsx 可能依赖 main.tsx（循环）

// 解决方案：在 main.tsx 中使用惰性导入
const getTeammateUtils = () => require('./utils/teammate.js') as typeof import('./utils/teammate.js');

// 只有在需要时才加载，避免了初始化时的循环
```

### 3. 接口分离（依赖倒置）

使用接口定义，让依赖方向倒置：

```typescript
// ✅ 正确 - 定义接口，让实现依赖接口
// types/tool.ts
export interface ToolContext {
  cwd: string
  sessionId: SessionId
  permissionMode: PermissionMode
}

// tools/BashTool.ts - 依赖接口
import type { ToolContext } from '../types/tool.js'

export async function executeBash(context: ToolContext) {
  // 实现
}

// ❌ 错误 - 直接依赖具体实现
import { AppState } from '../state/AppState.js'  // 可能造成循环
```

### 4. 依赖注入

通过参数传递依赖，而不是直接导入：

```typescript
// ✅ 正确 - 通过参数传递依赖
function executeTool(
  tool: Tool,
  context: ToolContext,
  permissionChecker: PermissionChecker  // 依赖注入
) {
  // 使用传入的 permissionChecker
}

// ❌ 错误 - 直接导入依赖
import { checkPermissions } from '../utils/permissions.js'  // 可能循环
function executeTool(tool: Tool, context: ToolContext) {
  checkPermissions(tool, context);
}
```

### 5. bootstrap 隔离规则

`bootstrap/` 目录有特殊的隔离规则，防止状态管理造成循环：

```typescript
// bootstrap/state.ts

// ❌ 禁止 - 不能导入其他内部模块
import { getCwd } from '../utils/cwd.js'  // 触发 lint 错误

// ✅ 允许 - 仅导入类型和外部库
import type { SessionId } from 'src/types/ids.js'
import { randomUUID } from 'src/utils/crypto.js'  // 有 eslint-disable 注释

// eslint-disable-next-line custom-rules/bootstrap-isolation
import { randomUUID } from 'src/utils/crypto.js'
```

**bootstrap 隔离原则**：
- `bootstrap/` 只导入 `types/` 和外部库
- 其他模块可以导入 `bootstrap/`
- 确保 bootstrap 是依赖图的叶子节点

---

## types 目录的作用

`types/` 目录是打破循环依赖的核心机制，以下是详细分析。

### 目录结构

```
types/
├── ids.ts              # 品牌类型定义
├── message.ts          # Message 类型
├── logs.ts             # LogOption 类型
├── hooks.ts            # Hook 相关类型
├── textInputTypes.ts   # TextInput 类型
├── utils.ts            # DeepImmutable 等工具类型
└── tool.ts             # Tool 相关类型
```

### 设计原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **无内部依赖** | types/ 文件不导入其他内部模块 | `import type { z } from 'zod/v4'` 仅导入外部 |
| **纯类型定义** | 仅定义类型，不包含实现逻辑 | `export type SessionId = string & { ... }` |
| **品牌类型** | 使用品牌类型防止混淆 | `SessionId`, `AgentId`, `MessageId` |
| **类型工厂函数** | 提供类型转换的工厂函数 | `asSessionId()`, `toAgentId()` |

### 典型类型定义

#### 品牌类型

```typescript
// types/ids.ts

export type SessionId = string & { readonly __brand: 'SessionId' }
export type AgentId = string & { readonly __brand: 'AgentId' }
export type MessageId = string & { readonly __brand: 'MessageId' }
export type TaskId = string & { readonly __brand: 'TaskId' }

// 工厂函数
export function asSessionId(id: string): SessionId {
  return id as SessionId
}

export function toAgentId(s: string): AgentId | null {
  // 验证逻辑
  if (s && s.length > 0) {
    return s as AgentId
  }
  return null
}

// 类型守卫
export function isSessionId(value: unknown): value is SessionId {
  return typeof value === 'string' && value.length > 0
}
```

#### 深度不可变类型

```typescript
// types/utils.ts

export type DeepImmutable<T> = {
  readonly [P in keyof T]: T[P] extends Function
    ? T[P]
    : T[P] extends Array<infer U>
    ? ReadonlyArray<DeepImmutable<U>>
    : T[P] extends object
    ? DeepImmutable<T[P]>
    : T[P]
}

// 使用示例
export type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode
  rules: ToolPermissionRulesBySource
}>
```

#### Zod Schema 类型

```typescript
// types/message.ts

import type { z } from 'zod/v4'

export const MessageSchema = z.strictObject({
  id: z.string(),
  role: z.enum(['user', 'assistant', 'system']),
  content: z.string(),
  timestamp: z.number().optional()
})

export type Message = z.infer<typeof MessageSchema>
```

### types 目录的依赖图

```
types/
  ├─ ids.ts          → 无依赖
  ├─ message.ts      → zod/v4 (外部)
  ├─ logs.ts         → 无依赖
  ├─ hooks.ts        → 无依赖
  ├─ textInputTypes.ts → 无依赖
  ├─ utils.ts        → 无依赖
  └─ tool.ts         → ids.ts (types 内部)
```

**关键特点**：
- `types/` 内部文件可以相互导入（同层级）
- `types/` 不导入任何 Level 1+ 的模块
- `types/` 是整个项目的"叶子节点"

---

## 依赖层级分析

### Level 0: types/ (基础类型)

**职责**：定义核心类型，无任何依赖

```typescript
// Level 0 示例 - types/ids.ts
export type SessionId = string & { readonly __brand: 'SessionId' }
// 无导入，纯类型定义
```

### Level 1: utils/, constants/ (工具和常量)

**职责**：提供工具函数和常量，依赖 Level 0

```typescript
// Level 1 示例 - utils/array.ts
import type { Message } from '../types/message.js'  // Level 0

export function count(arr: unknown[]): number {
  return arr.length
}
```

### Level 2: bootstrap/, context/ (状态和上下文)

**职责**：管理全局状态和上下文，依赖 Level 0-1

```typescript
// Level 2 示例 - bootstrap/state.ts
import type { SessionId } from 'src/types/ids.js'  // Level 0
// 仅导入类型和外部库，遵循 bootstrap-isolation 规则

type State = {
  sessionId: SessionId
  cwd: string
}
```

### Level 3: services/, tools/ (服务和工具)

**职责**：实现核心功能，依赖 Level 0-2

```typescript
// Level 3 示例 - tools/BashTool/BashTool.ts
import type { ToolContext } from '../../types/tool.js'  // Level 0
import { getCwd } from '../../utils/cwd.js'              // Level 1
import { getSessionId } from '../../bootstrap/state.js'  // Level 2

export async function executeBash(input: BashInput, context: ToolContext) {
  // 实现
}
```

### Level 4: state/, components/ (状态和 UI)

**职责**：应用状态管理和 UI 组件，依赖 Level 0-3

```typescript
// Level 4 示例 - state/AppState.tsx
import type { AppState } from './AppStateStore.js'      // 同层级
import { useAppState } from './AppState.js'             // 同层级
import type { ToolPermissionContext } from '../Tool.js' // Level 3
import { getSessionId } from '../bootstrap/state.js'    // Level 2

function AppStateProvider({ children }) {
  const sessionId = getSessionId();
  // ...
}
```

### Level 5: commands/, entrypoints/ (CLI 和入口)

**职责**：命令实现和入口点，依赖 Level 0-4

```typescript
// Level 5 示例 - commands/init.ts
import { init } from '../entrypoints/init.js'           // 同层级
import { getCwd } from '../utils/cwd.js'                // Level 1
import { getSessionId } from '../bootstrap/state.js'    // Level 2

export function registerInitCommand() {
  // 命令实现
}
```

### Level 6: main.tsx (顶层入口)

**职责**：启动入口，依赖所有层级

```typescript
// Level 6 示例 - main.tsx
import { init } from './entrypoints/init.js'            // Level 5
import { getCommands } from './commands.js'             // Level 5
import { useAppState } from './state/AppState.js'       // Level 4
import { getTools } from './tools.js'                   // Level 3
import { getSessionId } from './bootstrap/state.js'     // Level 2
import { getCwd } from './utils/cwd.js'                 // Level 1
import type { SessionId } from './types/ids.js'         // Level 0
```

---

## 依赖规则总结

### 允许的依赖方向

```
Level 6 → Level 5 → Level 4 → Level 3 → Level 2 → Level 1 → Level 0
 ↓       ↓         ↓         ↓         ↓         ↓         ↓
可以直接导入所有低于自己层级的模块
```

### 禁止的依赖方向

```
Level 0 → Level 1-6  ❌ 禁止（types 不能导入其他模块）
Level 1 → Level 2-6  ❌ 禁止（utils 不能导入上层）
Level 2 → Level 3-6  ❌ 禁止（bootstrap 不能导入上层，特殊规则）
Level 3 → Level 4-6  ❌ 禁止（services/tools 不能导入上层）
```

### 同层级导入规则

| 层级 | 同层级导入 | 说明 |
|------|------------|------|
| Level 0 | ✅ 允许 | `types/` 文件可以相互导入 |
| Level 1 | ✅ 允许 | `utils/` 文件可以相互导入 |
| Level 2 | ❌ 禁止 | `bootstrap/` 不能导入其他 Level 2（隔离规则） |
| Level 3 | ✅ 允许 | `services/` 和 `tools/` 可以相互导入 |
| Level 4 | ✅ 允许 | `state/` 和 `components/` 可以相互导入 |
| Level 5 | ✅ 允许 | `commands/` 和 `entrypoints/` 可以相互导入 |

---

## 总结

Claude Code 的依赖管理策略确保了大型 TypeScript 项目的可维护性：

### 核心策略

1. **分离 types 目录**：纯类型定义，无依赖，是整个项目的叶子节点
2. **惰性导入**：使用 `require()` 延迟加载，打破循环依赖
3. **品牌类型**：防止 ID 类型混淆，编译时捕获错误
4. **bootstrap 隔离**：状态管理模块不导入上层，避免循环

### 依赖层级

| 层级 | 核心原则 |
|------|----------|
| **Level 0** | 无依赖（纯类型） |
| **Level 1** | 仅依赖 Level 0 |
| **Level 2** | 仅依赖 Level 0-1，有特殊隔离规则 |
| **Level 3** | 依赖 Level 0-2 |
| **Level 4** | 依赖 Level 0-3 |
| **Level 5** | 依赖 Level 0-4 |
| **Level 6** | 依赖所有层级（顶层入口） |

### 导入风格

- ✅ 使用 `.js` 扩展名（即使源文件是 `.ts`）
- ✅ 分离类型导入（`import type`）
- ✅ 惰性导入打破循环（`require()`）
- ✅ 条件导入（`feature()` flags）
- ✅ 遵循层级规则（不导入上层）

### 下一章

继续阅读：
- **[模块划分说明](modules.md)** - 目录结构和职责详解
- **[核心架构总览](core.md)** - 分层架构和设计模式

---

**返回**: [文档导航](../README.md#-文档导航)