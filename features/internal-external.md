# 内外部差异分析 (Internal vs. External Differences)

## 目录

- [概述](#概述)
- [USER_TYPE 构建标志](#user_type-构建标志)
- [内部专属功能](#内部专属功能)
- [Undercover 模式](#undercover-模式)
- [企业文化体现](#企业文化体现)
- [功能对比表](#功能对比表)
- [代码示例](#代码示例)
- [最佳实践](#最佳实践)
- [总结](#总结)

---

## 概述

Claude Code 通过 **USER_TYPE 构建标志** 区分内部员工版本 (ant) 和外部用户版本 (user)。这种区分不仅体现在编译时特性标志上，还贯穿于运行时行为、安全策略和功能可用性等多个层面。

### 核心区分维度

| 维度 | 内部版本 (ant) | 外部版本 (user) |
|------|----------------|----------------|
| **构建标志** | `USER_TYPE='ant'` | `USER_TYPE='user'` |
| **编译时特性** | 启用所有内部特性 | 禁用内部特性 |
| **运行时配置** | 更频繁刷新 (20分钟) | 较低频率刷新 (6小时) |
| **配置覆盖** | 支持手动覆盖 | 不支持手动覆盖 |
| **Undercover 模式** | 默认启用 | 不存在此概念 |
| **调试日志** | 详细日志 | 简化日志 |
| **安全策略** | 宽松（内部信任） | 严格（需信任对话框） |

### 构建差异示意图

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Claude Code 源码                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   if (process.env.USER_TYPE === 'ant') {                           │
│       // 内部专属代码 - 外部构建会被消除                            │
│   }                                                                 │
│                                                                     │
│   if (feature('KAIROS')) {                                          │
│       // 编译时特性 - 外部构建返回 false                            │
│   }                                                                 │
│                                                                     │
│   if (getFeatureValue_CACHED_MAY_BE_STALE('gate', false)) {        │
│       // 运行时特性 - 两种构建都保留                                │
│   }                                                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
         │                                        │
         │ bun build --define USER_TYPE='ant'     │ bun build --define USER_TYPE='user'
         │ --define feature('KAIROS')=true       │ --define feature('KAIROS')=false
         ↓                                        ↓
┌─────────────────────────┐         ┌─────────────────────────┐
│   内部构建 (ant)         │         │   外部构建 (user)        │
│   • 所有内部特性         │         │   • 仅公共特性           │
│   • Undercover 模式      │         │   • 无内部泄露风险       │
│   • 详细调试日志         │         │   • 简化日志             │
│   • GrowthBook 覆盖      │         │   • 固定配置             │
│   • 20分钟刷新           │         │   • 6小时刷新            │
└─────────────────────────┘         └─────────────────────────┘
```

---

## USER_TYPE 构建标志

### 编译时注入

USER_TYPE 通过 Bun 的 `--define` 参数在编译时注入：

```bash
# 内部构建
bun build --define process.env.USER_TYPE='ant' \
           --define feature('KAIROS')=true \
           --define feature('BUDDY')=true \
           ...

# 外部构建
bun build --define process.env.USER_TYPE='user' \
           --define feature('KAIROS')=false \
           --define feature('BUDDY')=false \
           ...
```

### 编译时折叠

由于 USER_TYPE 是编译时常量，所有相关检查会被常量折叠：

```typescript
// 编译前
if (process.env.USER_TYPE === 'ant') {
  // 内部专属代码
}

// 内部构建编译后 - 保留
// 内部专属代码

// 外部构建编译后 - 删除
// (空 - 代码被消除)
```

### 运行时读取

即使在编译后，USER_TYPE 仍可通过 `process.env.USER_TYPE` 读取（值为编译时注入的字符串）：

```typescript
// utils/user.ts - 用户属性
export const getCoreUserData = memoize(() => {
  return {
    deviceId,
    sessionId: getSessionId(),
    email: getEmail(),
    appVersion: MACRO.VERSION,
    platform: getHostPlatformForAnalytics(),
    userType: process.env.USER_TYPE,  // 'ant' 或 'user'
    ...
  }
})
```

---

## 内部专属功能

### 1. GrowthBook 配置覆盖

内部员工可通过 `/config Gates` tab 或环境变量覆盖运行时配置：

```typescript
// services/analytics/growthbook.ts

// 环境变量覆盖（测试用）
let envOverrides: Record<string, unknown> | null = null

function getEnvOverrides(): Record<string, unknown> | null {
  if (process.env.USER_TYPE === 'ant') {
    const raw = process.env.CLAUDE_INTERNAL_FC_OVERRIDES
    if (raw) {
      envOverrides = JSON.parse(raw)
      logForDebugging(`Using env var overrides for ${Object.keys(envOverrides).length} features`)
    }
  }
  return envOverrides
}

// 配置文件覆盖（UI 操作）
function getConfigOverrides(): Record<string, unknown> | undefined {
  if (process.env.USER_TYPE !== 'ant') return undefined
  return getGlobalConfig().growthBookOverrides
}

export function setGrowthBookConfigOverride(feature: string, value: unknown): void {
  if (process.env.USER_TYPE !== 'ant') return  // 仅内部可用
  saveGlobalConfig(c => ({
    ...c,
    growthBookOverrides: { ...c.growthBookOverrides, [feature]: value },
  }))
  refreshed.emit()  // 触发订阅者更新
}
```

### 2. 更频繁的配置刷新

内部版本配置刷新频率更高，便于快速迭代：

```typescript
// services/analytics/growthbook.ts

const GROWTHBOOK_REFRESH_INTERVAL_MS =
  process.env.USER_TYPE !== 'ant'
    ? 6 * 60 * 60 * 1000   // 外部: 6小时
    : 20 * 60 * 1000       // 内部: 20分钟

setupPeriodicGrowthBookRefresh()
```

### 3. 详细调试日志

内部版本启用详细日志输出：

```typescript
// services/analytics/growthbook.ts

const client = new GrowthBook({
  ...(process.env.USER_TYPE === 'ant' ? {
    log: (msg: string, ctx: Record<string, unknown>) => {
      logForDebugging(`GrowthBook: ${msg} ${jsonStringify(ctx)}`)
    },
  } : {}),
})

// 初始化日志
if (process.env.USER_TYPE === 'ant') {
  logForDebugging(`GrowthBook initialized successfully, source: ${result.source}`)
}

// 特性获取日志
if (process.env.USER_TYPE === 'ant') {
  logForDebugging(`GrowthBook: getFeatureValue("${feature}") = ${jsonStringify(result)}`)
}
```

### 4. Git Email 自动获取

内部版本自动从 Git 配置获取邮箱：

```typescript
// utils/user.ts

function getEmail(): string | undefined {
  const oauthAccount = getOauthAccountInfo()
  if (oauthAccount?.emailAddress) {
    return oauthAccount.emailAddress
  }

  // Ant-only fallback
  if (process.env.USER_TYPE !== 'ant') {
    return undefined
  }

  if (process.env.COO_CREATOR) {
    return `${process.env.COO_CREATOR}@anthropic.com`
  }

  return undefined  // 外部版本直接返回
}

async function getEmailAsync(): Promise<string | undefined> {
  // Ant-only: 通过 git config 获取
  if (process.env.USER_TYPE === 'ant') {
    return getGitEmail()  // 执行 git config --get user.email
  }
  return undefined
}
```

### 5. 宽松的安全环境变量

内部版本允许访问更多环境变量：

```typescript
// tools/BashTool/bashPermissions.ts

const ANT_ONLY_SAFE_ENV_VARS = new Set([
  // 内部安全变量列表
])

if (process.env.USER_TYPE === 'ant' && ANT_ONLY_SAFE_ENV_VARS.has(varName)) {
  // 允许内部员工访问特定变量
}
```

### 6. 遥测详细信息

内部版本记录更详细的遥测数据：

```typescript
// services/analytics/firstPartyEventLogger.ts

if (process.env.USER_TYPE === 'ant') {
  // 记录详细的内部遥测
  logEvent('internal_debug_event', {
    detailedInfo: jsonStringify(context),
    ...
  })
}
```

---

## Undercover 模式

Undercover 模式是 Claude Code 内部版本特有的安全功能，用于保护 Anthropic 内部信息不泄露到外部仓库。

### 激活机制

```typescript
// utils/undercover.ts

export function isUndercover(): boolean {
  if (process.env.USER_TYPE === 'ant') {
    // 强制启用
    if (isEnvTruthy(process.env.CLAUDE_CODE_UNDERCOVER)) return true
    
    // 自动模式：除非确认在内部仓库，否则默认启用
    return getRepoClassCached() !== 'internal'
  }
  return false  // 外部版本不存在此概念
}
```

### 激活条件

| 条件 | Undercover 状态 |
|------|----------------|
| `CLAUDE_CODE_UNDERCOVER=1` | **强制启用** |
| 仓库 remote 在内部白名单 | **禁用** |
| 仓库 remote 不在内部白名单 | **启用** |
| 无 git remote 或未知 | **启用**（安全默认） |

### 安全指令注入

Undercover 模式会在 commit/PR prompt 中注入安全指令：

```typescript
// utils/undercover.ts

export function getUndercoverInstructions(): string {
  if (process.env.USER_TYPE === 'ant') {
    return `## UNDERCOVER MODE — CRITICAL

You are operating UNDERCOVER in a PUBLIC/OPEN-SOURCE repository. Your commit
messages, PR titles, and PR bodies MUST NOT contain ANY Anthropic-internal
information. Do not blow your cover.

NEVER include in commit messages or PR descriptions:
- Internal model codenames (animal names like Capybara, Tengu, etc.)
- Unreleased model version numbers (e.g., opus-4-7, sonnet-4-8)
- Internal repo or project names (e.g., claude-cli-internal, anthropics/…)
- Internal tooling, Slack channels, or short links (e.g., go/cc, #claude-code-…)
- The phrase "Claude Code" or any mention that you are an AI
- Any hint of what model or version you are
- Co-Authored-By lines or any other attribution

Write commit messages as a human developer would — describe only what the code
change does.

GOOD:
- "Fix race condition in file watcher initialization"
- "Add support for custom key bindings"

BAD (never write these):
- "Fix bug found while testing with Claude Capybara"
- "1-shotted by claude-opus-4-6"
- "Generated with Claude Code"
`
  }
  return ''  // 外部版本不注入任何指令
}
```

### 在 Commit/PR 工具中的使用

```typescript
// tools/BashTool/prompt.ts

const undercoverInstructions = 
  process.env.USER_TYPE === 'ant' && isUndercover()
    ? getUndercoverInstructions()
    : ''

// commands/commit-push-pr.ts

if (process.env.USER_TYPE === 'ant' && isUndercover()) {
  // 注入 Undercover 指令
}
```

### 内部仓库白名单

```typescript
// utils/commitAttribution.ts

const INTERNAL_MODEL_REPOS = new Set([
  'github.com/anthropics/claude-cli-internal',
  'github.com/anthropics/...',
  // 其他内部仓库
])

export function getRepoClassCached(): 'internal' | 'external' | 'none' {
  const remote = getGitRemote()
  if (INTERNAL_MODEL_REPOS.has(remote)) return 'internal'
  if (remote) return 'external'
  return 'none'
}
```

---

## 企业文化体现

### 1. 动物代号系统

Anthropic 使用动物代号命名内部项目和模型：

| 代号 | 可能含义 |
|------|----------|
| **Tengu** | 天狗（日本神话） - 可能指某个模型版本 |
| **Capybara** | 水豚 - 模型代号 |
| **Kairos** | 凯罗斯（希腊神话） - 内部助手系统 |
| **Harbor** | 港口 - Channels 系统 |
| **Buddy** | 伙伴 - 伴侣精灵 UI |
| **Willow** | 柳树 - 模式名称 |
| **Marble** | 大理石 - 功能代号 |
| **Amber** | 琥珀 - 功能代号 |
| **Copper** | 铜 - 功能代号 |
| **Slate** | 板岩 - 功能代号 |

### 2. 内部工具集成

```typescript
// 内部员工可能使用的特定工具
if (process.env.USER_TYPE === 'ant') {
  // COO Creator - 内部协作工具
  if (process.env.COO_CREATOR) {
    email = `${process.env.COO_CREATOR}@anthropic.com`
  }
  
  // 内部 MCP 服务器
  // 内部遥测系统
  // 内部调试工具
}
```

### 3. 信任模型差异

```typescript
// 内部版本 - 预信任
const hasTrust = 
  checkHasTrustDialogAccepted() ||
  getSessionTrustAccepted() ||
  getIsNonInteractiveSession()

// 外部版本 - 需要信任对话框
if (!hasTrust) {
  // 显示 Workspace Trust Dialog
}
```

---

## 功能对比表

### 编译时特性对比

| 功能 | 内部版本 (ant) | 外部版本 (user) |
|------|----------------|----------------|
| **KAIROS** | ✅ 启用 | ❌ 禁用 |
| **BUDDY** | ✅ 启用 | ❌ 禁用 |
| **VOICE_MODE** | ✅ 启用 | ❌ 禁用 |
| **COORDINATOR_MODE** | ✅ 启用 | ❌ 禁用 |
| **TEAMMEM** | ✅ 启用 | ❌ 禁用 |
| **PROACTIVE** | ✅ 启用 | ❌ 禁用 |
| **UNDERCOVER_MODE** | ✅ 启用 | ❌ 禁用 |
| **ULTRAPLAN** | ✅ 启用 | ❌ 禁用 |
| **DREAM** | ✅ 启用 | ❌ 禁用 |
| **BG_SESSIONS** | ✅ 启用 | ❌ 禁用 |
| **WEB_BROWSER_TOOL** | ✅ 启用 | ❌ 禁用 |
| **CHICAGO_MCP** | ✅ 启用 | ❌ 禁用 |
| **MCP_SKILLS** | ✅ 启用 | ❌ 禁用 |

### 运行时行为对比

| 行为 | 内部版本 (ant) | 外部版本 (user) |
|------|----------------|----------------|
| **GrowthBook 刷新间隔** | 20 分钟 | 6 小时 |
| **配置覆盖支持** | ✅ 支持 | ❌ 不支持 |
| **环境变量覆盖** | ✅ `CLAUDE_INTERNAL_FC_OVERRIDES` | ❌ 不存在 |
| **Git Email 获取** | ✅ 自动获取 | ❌ 仅 OAuth |
| **详细调试日志** | ✅ 输出 | ❌ 简化 |
| **Undercover 模式** | ✅ 默认启用 | ❌ 不存在 |
| **内部仓库白名单** | ✅ 使用 | ❌ 不存在 |
| **COO_CREATOR 集成** | ✅ 支持 | ❌ 不存在 |
| **GrowthBook 日志** | ✅ 详细 | ❌ 无 |

### 安全策略对比

| 策略 | 内部版本 (ant) | 外部版本 (user) |
|------|----------------|----------------|
| **Workspace Trust** | 预信任或自动接受 | 需要对话框确认 |
| **环境变量访问** | 宽松（更多安全变量） | 严格限制 |
| **API Key Helper** | 可自动执行 | 需要信任确认 |
| **敏感路径访问** | 更宽松 | 严格限制 |
| **Undercover 保护** | 自动启用 | 不适用 |

---

## 代码示例

### 1. USER_TYPE 条件判断

```typescript
// 基本模式
if (process.env.USER_TYPE === 'ant') {
  // 内部专属逻辑
}

// 安全返回模式
function getInternalFeature(): string | undefined {
  if (process.env.USER_TYPE === 'ant') {
    return 'internal_value'
  }
  return undefined  // 外部版本返回 undefined
}
```

### 2. GrowthBook 覆盖

```typescript
// 设置覆盖（仅内部可用）
import { setGrowthBookConfigOverride } from '../services/analytics/growthbook.js'

// 内部员工可通过 UI 或代码覆盖配置
if (process.env.USER_TYPE === 'ant') {
  setGrowthBookConfigOverride('tengu_feature', true)
}

// 外部版本调用会被静默忽略
setGrowthBookConfigOverride('tengu_feature', true)  // 无效
```

### 3. Undercover 模式

```typescript
// tools/BashTool/prompt.ts

// Commit prompt 中的 Undercover 指令注入
const undercoverInstructions = 
  process.env.USER_TYPE === 'ant' && isUndercover()
    ? getUndercoverInstructions()
    : ''

const prompt = `
${undercoverInstructions}

Write a clear commit message...
`
```

### 4. 调试日志控制

```typescript
// services/analytics/growthbook.ts

// 仅内部输出详细日志
if (process.env.USER_TYPE === 'ant') {
  logForDebugging(`GrowthBook: getFeatureValue("${feature}") = ${jsonStringify(result)}`)
}

// 外部版本 - 静默或简化日志
// (不输出详细调试信息)
```

### 5. Email 获取策略

```typescript
// utils/user.ts

async function getEmailAsync(): Promise<string | undefined> {
  // OAuth 优先（两种版本）
  const oauthAccount = getOauthAccountInfo()
  if (oauthAccount?.emailAddress) {
    return oauthAccount.emailAddress
  }

  // Ant-only fallback
  if (process.env.USER_TYPE !== 'ant') {
    return undefined
  }

  // 内部员工特定方式
  if (process.env.COO_CREATOR) {
    return `${process.env.COO_CREATOR}@anthropic.com`
  }

  return getGitEmail()  // git config user.email
}
```

### 6. 环境变量权限

```typescript
// tools/BashTool/bashPermissions.ts

const ANT_ONLY_SAFE_ENV_VARS = new Set([
  'ANTHROPIC_API_KEY',
  'CLAUDE_CODE_*',
  // 其他内部安全变量
])

// 检查环境变量访问权限
function isEnvVarAllowed(varName: string): boolean {
  if (COMMON_SAFE_ENV_VARS.has(varName)) return true
  
  // 内部员工额外权限
  if (process.env.USER_TYPE === 'ant' && ANT_ONLY_SAFE_ENV_VARS.has(varName)) {
    return true
  }
  
  return false
}
```

---

## 最佳实践

### 1. 始终检查 USER_TYPE

```typescript
// ✅ 推荐 - 明确检查
if (process.env.USER_TYPE === 'ant') {
  // 内部逻辑
}

// ❌ 避免 - 假设 USER_TYPE 存在
if (process.env.USER_TYPE) {
  // 可能意外启用某些逻辑
}
```

### 2. 外部版本提供安全默认

```typescript
// ✅ 推荐 - 外部版本安全返回
function getInternalConfig(): string | undefined {
  if (process.env.USER_TYPE === 'ant') {
    return internalConfig
  }
  return undefined  // 安全默认
}

// ❌ 避免 - 外部版本返回值
function getInternalConfig(): string {
  if (process.env.USER_TYPE === 'ant') {
    return internalConfig
  }
  return 'some_value'  // 可能泄露内部信息
}
```

### 3. 内部功能完整隔离

```typescript
// ✅ 推荐 - 模块级隔离
const internalModule = process.env.USER_TYPE === 'ant'
  ? require('./internal/index.js')
  : null

// ❌ 避免 - 内部代码泄露到外部构建
function internalFunction() {
  if (process.env.USER_TYPE === 'ant') {
    // 内部逻辑
  }
  // 外部版本仍会编译此函数（虽然不执行）
}
```

### 4. Undercover 模式安全使用

```typescript
// ✅ 推荐 - 检查 Undercover 状态
if (isUndercover()) {
  // 添加安全指令
}

// ❌ 避免 - 假设 Undercover 启用
// 外部版本不存在 Undercover 概念
```

### 5. 日志分级

```typescript
// ✅ 推荐 - 分级日志
if (process.env.USER_TYPE === 'ant') {
  logForDebugging(detailedInfo)  // 详细日志
} else {
  logForUser(simplifiedInfo)     // 简化日志
}

// ❌ 避免 - 内部日志泄露到外部
logForDebugging(internalDetails)  // 外部版本也会记录
```

---

## 总结

### 内外部差异的本质

| 维度 | 内部版本 | 外部版本 |
|------|----------|----------|
| **定位** | Anthropic 内部员工的开发工具 | 公众用户的 AI 编码助手 |
| **功能** | 完整功能集 + 实验性功能 | 稳定、成熟的公共功能 |
| **安全** | 内部信任 + Undercover 保护 | 严格权限 + Workspace Trust |
| **迭代** | 快速迭代（20分钟刷新） | 稳定迭代（6小时刷新） |
| **调试** | 详细调试信息 | 简化用户体验 |
| **定制** | 支持手动覆盖配置 | 固定配置流程 |

### 构建差异的安全意义

1. **代码隔离**: 内部功能代码不会出现在外部构建中
2. **信息保护**: Undercover 模式防止内部信息泄露
3. **安全默认**: 外部版本采用更严格的安全策略
4. **信任模型**: 不同的信任级别对应不同的权限

### 适用场景

| 场景 | 推荐构建 |
|------|----------|
| Anthropic 内部开发 | **内部构建 (ant)** |
| 公众用户使用 | **外部构建 (user)** |
| 开源仓库贡献 | **内部构建 + Undercover** |
| 内部项目开发 | **内部构建（Undercover 禁用）** |
| 生产环境部署 | **外部构建** |

---

## 相关文档

- [编译时特性标志](./compile-time.md) - Bun 编译时特性系统
- [运行时特性标志](./runtime.md) - GrowthBook 动态配置
- [源码泄露风险](../source-leak.md) - Undercover 模式的安全意义