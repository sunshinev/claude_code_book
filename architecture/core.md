# 核心架构总览

> Claude Code 采用现代化的分层架构，结合 Bun 运行时的性能优势和 React/Ink 的 UI 组件化思想，构建了一个高度模块化的 AI 编码助手系统。

---

## 目录

- [分层架构](#分层架构)
- [技术栈选择](#技术栈选择)
- [设计模式](#设计模式)
- [整体架构图示](#整体架构图示)
- [总结](#总结)

---

## 分层架构

Claude Code 的架构可以清晰地划分为五层，每层都有明确的职责和依赖关系：

```
┌─────────────────────────────────────────────────────┐
│                 CLI 层 (CLI Layer)                  │
│  命令解析、参数处理、用户交互入口                    │
│  main.tsx, entrypoints/, commands/                  │
└─────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────┐
│               应用层 (Application Layer)            │
│  REPL、状态管理、对话历史、会话管理                 │
│  REPL.tsx, state/, history/, bootstrap/             │
└─────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────┐
│               服务层 (Service Layer)                │
│  API 调用、分析遥测、MCP、LSP、权限                 │
│  services/, remote/, query/                         │
└─────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────┐
│               工具层 (Tool Layer)                   │
│  40+ 工具实现、权限检查、沙箱系统                   │
│  tools/, Tool.ts, utils/permissions/                │
└─────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────┐
│               基础层 (Foundation Layer)             │
│  类型系统、工具函数、配置管理、文件系统             │
│  types/, utils/, constants/, context/               │
└─────────────────────────────────────────────────────┘
```

### 各层职责详解

| 层级 | 目录 | 核心职责 | 关键特性 |
|------|------|----------|----------|
| **CLI 层** | `main.tsx`, `entrypoints/`, `commands/` | 命令解析、CLI 参数处理、用户交互入口 | Commander.js 集成、多命令支持 |
| **应用层** | `REPL.tsx`, `state/`, `bootstrap/` | REPL 主循环、状态管理、应用初始化 | Ink UI、Zustand-like store |
| **服务层** | `services/`, `remote/` | API 客户端、分析遥测、MCP 协议 | Anthropic API、OpenTelemetry |
| **工具层** | `tools/` | 40+ 工具实现、权限检查 | buildTool 模式、沙箱系统 |
| **基础层** | `types/`, `utils/`, `constants/` | 类型定义、工具函数、配置管理 | 品牌类型、Zod v4 验证 |

---

## 技术栈选择

Claude Code 的技术栈体现了现代 TypeScript 应用的发展趋势：

### 核心技术栈

| 技术 | 版本/说明 | 选择理由 |
|------|----------|----------|
| **Bun** | 运行时 | 快速启动（比 Node 快 4x）、内置 bundler、原生 TypeScript 支持 |
| **Ink** | CLI UI 框架 | React-like 组件化开发、声明式 UI、hooks 支持 |
| **TypeScript** | 类型系统 | 强类型约束、品牌类型防止混淆、编译时检查 |
| **Zod v4** | 运行时验证 | 严格的 schema 验证、类型推断、API 输入验证 |
| **Commander.js** | CLI 解析 | 强类型命令定义、参数解析、子命令支持 |

### 特色技术

| 技术 | 用途 | 特点 |
|------|------|------|
| **Bun Bundler** | 编译打包 | 编译时 feature flags、死代码消除、条件导入 |
| **OpenTelemetry** | 遥测追踪 | 分布式追踪、指标收集、日志聚合 |
| **GrowthBook** | 特性开关 | 运行时特性标志、A/B 测试、动态配置 |
| **docsify** | 文档站点 | 无构建静态站点、Markdown 渲染 |

### 为什么选择 Bun？

从 `main.tsx` 的启动代码可以看出 Bun 的性能优势被充分利用：

```typescript
// 这些 side-effect imports 在 Bun 中可以并行执行
import { profileCheckpoint, profileReport } from './utils/startupProfiler.js';
profileCheckpoint('main_tsx_entry');  // 标记启动时间点

import { startMdmRawRead } from './utils/settings/mdm/rawRead.js';
startMdmRawRead();  // 并行启动 MDM subprocesses

import { startKeychainPrefetch } from './utils/secureStorage/keychainPrefetch.js';
startKeychainPrefetch();  // 并行预读 keychain
```

**关键优势**：
1. **并行初始化**：MDM 和 keychain 预读可并行执行，节省 ~135ms
2. **编译时优化**：`feature()` 函数实现死代码消除
3. **原生 TypeScript**：无需编译步骤，直接运行 `.ts` 文件
4. **快速启动**：比 Node.js 快 4x，对 CLI 工具至关重要

---

## 设计模式

Claude Code 采用多种经过验证的设计模式，确保代码质量和可维护性：

### 1. buildTool 工具构建模式

所有工具使用统一的 `buildTool` 函数构建，确保一致的结构和行为：

```typescript
import { buildTool, type ToolDef } from '../Tool.js'
import { z } from 'zod/v4'

const NAME = 'MyTool'
const inputSchema = lazySchema(() => z.strictObject({
  path: z.string(),
  options: z.object({ recursive: z.boolean().optional() }).optional()
}))

export const MyTool = buildTool({
  name: NAME,
  maxResultSizeChars: 100_000,
  
  async description(input, context) {
    return `Execute ${NAME} on ${input.path}`
  },
  
  async prompt(input, context) {
    return `Detailed prompt for tool execution...`
  },
  
  get inputSchema() { return inputSchema() },
  
  userFacingName(input) { return NAME },
  
  isEnabled() { return true },
  isConcurrencySafe() { return true },
  isReadOnly() { return true },
  
  async checkPermissions(input, context) {
    return { behavior: 'allow' }
  },
  
  async call(input, context) {
    return { data: 'result' }
  },
  
  // render 方法用于 UI 显示
  renderInProgress(input) {
    return { component: ToolInProgressDisplay, props: { input } }
  }
} satisfies ToolDef<InputSchema, string>)
```

**模式优势**：
- ✅ **一致性**：所有工具遵循相同的结构
- ✅ **类型安全**：TypeScript 强类型约束
- ✅ **可测试性**：每个组件可独立测试
- ✅ **可扩展性**：新增工具只需实现接口

### 2. 品牌类型模式

使用品牌类型防止 ID 类型混淆，这是 TypeScript 高级模式的典范：

```typescript
// types/ids.ts
export type SessionId = string & { readonly __brand: 'SessionId' }
export type AgentId = string & { readonly __brand: 'AgentId' }
export type MessageId = string & { readonly __brand: 'MessageId' }

// 工厂函数确保类型转换的正确性
export function asSessionId(id: string): SessionId {
  return id as SessionId  // 仅在明确知道是 SessionId 时使用
}

export function toAgentId(s: string): AgentId | null {
  // 验证逻辑
  if (isValidAgentIdFormat(s)) {
    return s as AgentId
  }
  return null
}
```

**实际使用示例**（来自 `bootstrap/state.ts`）：

```typescript
import type { SessionId } from 'src/types/ids.js'

type State = {
  sessionId: SessionId
  parentSessionId: SessionId | undefined
  // ... 其他状态
}

// 不会混淆不同类型的 ID
function setSessionId(id: SessionId) { ... }
function setAgentId(id: AgentId) { ... }  // 类型错误：SessionId 不能用作 AgentId
```

**模式优势**：
- ✅ **防止混淆**：编译时防止 SessionId/AgentId 混用
- ✅ **类型安全**：即使底层都是 string，类型系统保证正确性
- ✅ **可维护性**：代码意图明确，易于理解

### 3. Feature Flags 特性标志模式

Claude Code 使用两层特性标志系统：

#### 编译时特性标志（Bun bundler）

```typescript
import { feature } from 'bun:bundle'

// 条件导入 - 未启用的功能不会被打包
const buddyModule = feature('BUDDY')
  ? require('./buddy/index.js')
  : null

// 条件逻辑 - 分支会被死代码消除移除
if (feature('KAIROS')) {
  startAssistantMode()
}
```

**关键特性标志**：
- `BUDDY` - 宠物系统
- `KAIROS` - 常驻助手
- `COORDINATOR_MODE` - 多代理模式
- `VOICE_MODE` - 语音模式

#### 运行时特性标志（GrowthBook）

```typescript
import { checkStatsigFeatureGate_CACHED_MAY_BE_STALE } from './services/analytics/growthbook.js'

// 动态查询特性状态
if (checkStatsigFeatureGate_CACHED_MAY_BE_STALE('some-feature-flag')) {
  // 启用功能
}
```

### 4. 状态管理模式

采用 Zustand-like 的简单状态管理：

```typescript
// state/AppStateStore.ts
import { createStore } from './store.js'

export type AppState = {
  // 主循环状态
  mainLoopModel: ModelSetting
  isInteractive: boolean
  
  // 工具权限状态
  toolPermissionContext: ToolPermissionContext
  
  // UI 状态
  isSpinnerActive: boolean
  currentAgentType: AgentType | null
  
  // 成本追踪
  totalCostUSD: number
  modelUsage: { [modelName: string]: ModelUsage }
}

// 创建 store
export const appStore = createStore<AppState>(getDefaultAppState())

// React hooks 使用
export function useAppState<T>(selector: (state: AppState) => T): T {
  return appStore.useStore(selector)
}
```

**使用示例**：

```typescript
// components/SomeComponent.tsx
import { useAppState } from '../state/AppState.js'

function SomeComponent() {
  const mode = useAppState(s => s.toolPermissionContext.mode)
  const cost = useAppState(s => s.totalCostUSD)
  
  // 渲染逻辑
}
```

### 5. 命令注册模式

CLI 命令采用 Commander.js 的注册模式：

```typescript
// commands.ts
import { Command } from '@commander-js/extra-typings'

export function getCommands(): Command[] {
  return [
    // 主命令
    new Command('chat')
      .description('Start interactive chat')
      .option('-m, --model <model>', 'Model to use')
      .action(async (options) => {
        // 命令处理
      }),
    
    // 子命令
    new Command('mcp')
      .description('MCP server management')
      .addCommand(registerMcpAddCommand())
      .addCommand(registerMcpRemoveCommand())
  ]
}
```

---

## 整体架构图示

### 组件交互流程图

```
┌──────────────────────────────────────────────────────────┐
│                      main.tsx                            │
│  (启动入口、命令解析、初始化协调)                        │
└──────────────────────────────────────────────────────────┘
         │                    │                    │
         ↓                    ↓                    ↓
    ┌─────────          ┌─────────          ┌─────────
    │ init() │          │ REPL   │          │Commands│
    │(初始化)│          │(主循环)│          │(CLI命令)│
    └─────────          └─────────          └─────────
         │                    │
         ↓                    ↓
    ┌──────────────────────────────────────┐
    │         bootstrap/state.ts           │
    │  (全局状态管理、Session ID、配置)    │
    └──────────────────────────────────────┘
         │                    │
         ↓                    ↓
    ┌─────────          ┌─────────
    │Services │         │ Tools   │
    │(API/MCP)│         │(40+工具)│
    └─────────          └─────────
         │                    │
         └────────────┬───────┘
                      ↓
    ┌──────────────────────────────────────┐
    │         types/ + utils/              │
    │  (类型定义、工具函数、验证逻辑)      │
    └──────────────────────────────────────┘
```

### 数据流图

```
User Input (CLI)
      │
      ↓
┌─────────────┐
│ Command     │
│ Parser      │
└─────────────┘
      │
      ↓
┌─────────────┐     ┌─────────────┐
│ init()      │────→│ bootstrap/  │
│             │     │ state       │
└─────────────┘     └─────────────┘
      │
      ↓
┌─────────────┐
│ REPL.tsx    │
│ (Ink UI)    │
└─────────────┘
      │
      ↓
┌─────────────┐     ┌─────────────┐
│ AppState    │────→│ Tool        │
│ (state/)    │     │ Selection   │
└─────────────┘     └─────────────┘
      │                    │
      │                    ↓
      │             ┌─────────────┐
      │             │ Tool        │
      │             │ Execution   │
      │             └─────────────┘
      │                    │
      │                    ↓
      │             ┌─────────────┐
      │             │ Permission  │
      │             │ Check       │
      │             └─────────────┘
      │                    │
      │                    ↓
      │             ┌─────────────┐
      │             │ Sandbox     │
      │             │ (if enabled)│
      │             └─────────────┘
      │                    │
      └────────────────────┘
                │
                ↓
        ┌─────────────┐
        │ API Client  │
        │ (services/) │
        └─────────────┘
                │
                ↓
        Anthropic API
```

---

## 总结

Claude Code 的架构设计体现了现代 TypeScript 应用的最佳实践：

### 架构优势

1. **清晰的分层**：五层架构确保职责分离，降低耦合度
2. **类型安全**：品牌类型 + Zod 验证，双重类型保障
3. **性能优化**：Bun 运行时 + 编译时特性标志，启动快 4x
4. **可扩展性**：buildTool 模式和命令注册模式，易于扩展新功能
5. **可维护性**：明确的导入风格和命名规范，代码一致性强

### 关键设计决策

| 决策 | 原因 |
|------|------|
| 选择 Bun 运行时 | CLI 工具需要快速启动，Bun 比 Node 快 4x |
| 使用 Ink UI 框架 | React 组件化思想，声明式 UI 易于维护 |
| 采用品牌类型 | 防止 ID 类型混淆，编译时捕获错误 |
| 实现 feature flags | 死代码消除减少包体积，动态配置支持 A/B 测试 |
| 分离 types 目录 | 打破循环依赖，纯类型文件可安全导入 |

### 下一章

继续阅读：
- **[启动流程详解](startup.md)** - 深入理解 10 步初始化过程
- **[依赖关系分析](dependencies.md)** - 模块依赖图和循环依赖解决方案
- **[模块划分说明](modules.md)** - 目录结构和职责详解

---

**返回**: [文档导航](../README.md#-文档导航)