# Undercover 模式

## 功能概述

Undercover 模式是 Claude Code 为Anthropic 内部员工设计的特殊模式，用于在公共/开源仓库中安全地贡献代码，避免泄露内部模型代号、项目名称或其他敏感信息。该模式通过编译时特性标志和环境变量双重控制，确保外部构建中完全不可用。

核心特点：
- **Anthropic 内部专属**：仅对 `USER_TYPE='ant'` 构建可用
- **自动检测激活**：根据仓库 remote 自动判断是否需要启用
- **安全指令注入**：在 commit/PR 提示中添加安全约束
- **归因剥离**：移除所有可能泄露内部信息的归因
- **企业安全文化**：体现 Anthropic 对信息安全的重视

## 目录

- [功能概述](#功能概述)
- [设计原理](#设计原理)
- [Anthropic 内部模式](#anthropic-内部模式)
- [激活条件](#激活条件)
- [功能差异](#功能差异)
- [企业文化体现](#企业文化体现)
- [实现细节](#实现细节)
- [代码示例](#代码示例)
- [总结](#总结)

## 设计原理

### 核心理念

Undercover 模式的设计基于以下安全原则：

1. **默认安全**：除非明确确认为内部仓库，否则始终启用 Undercover保护
2. **编译时隔离**：外部构建中相关代码完全被移除（死代码消除）
3. **最小泄露**：即使误启用，也只影响 commit/PR 提示，不影响核心功能
4. **透明操作**：用户收到一次性通知，了解模式激活

### 安全威胁模型

Undercover 模式防范以下信息泄露风险：

| 风险类型 | 泄露内容 | 后果 |
|---------|---------|------|
| **模型代号** | "Capybara", "Tengu", "Opus 4.6" | 暴露未发布产品信息 |
| **内部项目名** | "claude-cli-internal", "anthropics/..." | 泄露内部代码库名称 |
| **工具渠道** | "go/cc", "#claude-code-..." | 暴露内部工具链 |
| **AI 归因** | "Generated with Claude Code" | 在公开仓库中暴露 AI 辅助 |
| **Co-Author** | "Co-Authored-By: Claude..." | 明确标识 AI 参与 |

## Anthropic 内部模式

### USER_TYPE 构建

Undercover 模式是 Anthropic 内部构建的一部分，通过编译时特性标志控制：

```typescript
// utils/undercover.ts
/**
 * All code paths are gated on process.env.USER_TYPE === 'ant'. Since USER_TYPE is
 * a build-time --define, the bundler constant-folds these checks and dead-code-
 * eliminates the ant-only branches from external builds. In external builds every
 * function in this file reduces to a trivial return.
 */
```

**构建时行为**：
- **内部构建（`USER_TYPE='ant'`）**：所有 Undercover 代码正常编译
- **外部构建（`USER_TYPE='external'`）**：所有 Undercover 代码被完全移除（DCE）

### 检测逻辑

```typescript
// utils/undercover.ts
export function isUndercover(): boolean {
  if (process.env.USER_TYPE === 'ant') {
    if (isEnvTruthy(process.env.CLAUDE_CODE_UNDERCOVER)) return true
    // Auto: active unless we've positively confirmed we're in an allowlisted
    // internal repo. 'external', 'none', and null (check not yet run) all
    // resolve to ON. The check is primed in setup.ts; only 'internal' → OFF.
    return getRepoClassCached() !== 'internal'
  }
  return false
}
```

**检测优先级**：
1. **强制启用**：`CLAUDE_CODE_UNDERCOVER=1`（显式启用）
2. **自动检测**：`getRepoClassCached() !== 'internal'`（非内部仓库）
3. **默认关闭**：仅对明确标记为内部仓库关闭

**注意**：**无强制关闭选项**。这是安全特性 — 如果不确定是否为内部仓库，保持 Undercover 启用。

## 激活条件

### 自动激活流程

```
启动时：
1. setup.ts 调用 getRepoClassCached()
2. 检查 git remote URL
3. 匹配内部仓库白名单（INTERNAL_MODEL_REPOS）
4. 缓存结果（'internal', 'external', 'none'）

运行时：
1. isUndercover() 检查缓存
2. 如果未缓存或为 'external' → 启用 Undercover
3. 如果为 'internal' → 禁用 Undercover
```

### 仓库分类

```typescript
// utils/commitAttribution.ts (推测)
const INTERNAL_MODEL_REPOS = [
  'github.com/anthropics/claude-cli-internal',
  'github.com/anthropics/...',
  // ... 其他内部仓库
]

export function getRepoClassCached(): 'internal' | 'external' | 'none' {
  // 检查 git remote URL
  // 匹配白名单 → 'internal'
  // 不匹配或无 remote → 'external' 或 'none'
}
```

**分类逻辑**：
- **'internal'**：仓库 remote 匹配白名单
- **'external'**：仓库 remote 不匹配白名单
- **'none'**：无 git remote（临时目录、crash repro）

### 一次性通知

```typescript
// utils/undercover.ts
export function shouldShowUndercoverAutoNotice(): boolean {
  if (process.env.USER_TYPE === 'ant') {
    // If forced via env, user already knows; don't nag.
    if (isEnvTruthy(process.env.CLAUDE_CODE_UNDERCOVER)) return false
    if (!isUndercover()) return false
    if (getGlobalConfig().hasSeenUndercoverAutoNotice) return false
    return true
  }
  return false
}
```

**触发条件**：
- 自动检测激活（非强制环境变量）
- 用户未见过通知
- Undercover 模式激活

**通知内容**：告知用户 Undercover 模式已启用，commit/PR 将剥离敏感信息。

## 功能差异

### Commit/PR 提示注入

Undercover 模式激活时，在 commit 和 PR 提示中注入安全指令：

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
- "Refactor parser for better error messages"

BAD (never write these):
- "Fix bug found while testing with Claude Capybara"
- "1-shotted by claude-opus-4-6"
- "Generated with Claude Code"
- "Co-Authored-By: Claude Opus 4.6 <…>"
`
  }
  return ''
}
```

### 归因剥离

**正常模式**：
- Commit消息可能包含 "Generated with Claude Code"
- Co-Authored-By 行可能包含 AI 模型信息

**Undercover 模式**：
- 完全移除所有归因
- Commit 消息仅描述代码变更
- 不提及 AI 参与或模型信息

### 功能对比表

| 功能 | 正常模式 | Undercover 模式 |
|------|---------|----------------|
| **模型代号** | 可能提及 | 完全禁止 |
| **内部项目名** | 可能提及 | 完全禁止 |
| **内部工具链接** | 可能提及 | 完全禁止 |
| **AI 归因** | 可能包含 | 完全剥离 |
| **Co-Author 行** | 可能包含 | 完全移除 |
| **Commit 风格** | 可提及 AI 辅助 | 纯人工风格 |

## 企业文化体现

### 安全优先

Undercover 模式体现了 Anthropic 对信息安全的重视：

1. **默认启用**：除非明确确认为内部仓库，否则启用保护
2. **无强制关闭**：用户无法强制关闭，避免误操作
3. **编译时隔离**：外部构建完全移除相关代码，零泄露风险

### 透明沟通

通过一次性通知，让用户了解模式激活，既保证了安全，又保持了透明度。

### 企业责任

Undercover 模式展示了 Anthropic 作为 AI 公司的负责任态度：
- 保护未发布产品信息
- 避免在公开场合过度宣传 AI
- 尊重开源社区的贡献文化

## 实现细节

### 编译时消除

```typescript
// utils/undercover.ts
if (process.env.USER_TYPE === 'ant') {
  // 内部构建：正常执行
  // ... undercover 逻辑 ...
}
// 外部构建：条件为 false，整个分支被 DCE
return false  // 或 return ''
```

**Bundler 行为**：
- `USER_TYPE` 是构建时 `--define` 参数
- Bundler 常量折叠（constant-folding）
- 死代码消除（DCE）移除不可达分支
- 外部构建中函数体仅为 `return false` 或 `return ''`

### 缓存机制

```typescript
// utils/commitAttribution.ts (推测)
let repoClassCache: 'internal' | 'external' | 'none' | null = null

export function getRepoClassCached(): 'internal' | 'external' | 'none' {
  if (repoClassCache !== null) return repoClassCache
  
  // 执行检测
  const remote = getGitRemote()
  const result = INTERNAL_MODEL_REPOS.includes(remote) ? 'internal' : 'external'
  
  repoClassCache = result
  return result
}
```

**缓存策略**：
- 一次性检测，会话期间缓存
- 避免重复执行 git remote 查询
- setup.ts 中预填充缓存

### 通知持久化

```typescript
// 用户看到通知后，标记为已读
if (shouldShowUndercoverAutoNotice()) {
  // 显示通知...
  // 用户确认后：
  updateGlobalConfig({ hasSeenUndercoverAutoNotice: true })
}
```

## 代码示例

### 完整激活流程

```typescript
// setup.ts
import { getRepoClassCached } from './utils/commitAttribution.js'

// 启动时预填充缓存
export function setup() {
  if (process.env.USER_TYPE === 'ant') {
    const repoClass = getRepoClassCached()
    console.log(`[setup] Repository class: ${repoClass}`)
  }
  // ... 其他初始化 ...
}

// utils/undercover.ts
export function isUndercover(): boolean {
  if (process.env.USER_TYPE === 'ant') {
    if (isEnvTruthy(process.env.CLAUDE_CODE_UNDERCOVER)) return true
    return getRepoClassCached() !== 'internal'
  }
  return false
}

// commands/commit.ts
import { getUndercoverInstructions, isUndercover } from '../utils/undercover.js'

export function buildCommitPrompt(): string {
  let prompt = `
Write a commit message for the following changes...
`
  
  if (isUndercover()) {
    prompt += '\n\n' + getUndercoverInstructions()
  }
  
  return prompt
}
```

### 外部构建结果

```typescript
// 外部构建编译后的代码（伪代码）
export function isUndercover(): boolean {
  return false  // 整个 if分支被移除
}

export function getUndercoverInstructions(): string {
  return ''  // 整个 if分支被移除
}

export function shouldShowUndercoverAutoNotice(): boolean {
  return false  // 整个 if分支被移除
}
```

## 总结

Undercover 模式是 Claude Code 中体现企业安全文化的特色功能，展示了以下设计智慧：

### 1. 默认安全

除非明确确认为内部仓库，否则启用 Undercover 保护，确保不会误泄露敏感信息。

### 2. 编译时隔离

通过编译时特性标志和死代码消除，外部构建中完全移除相关代码，零泄露风险。

### 3. 透明操作

通过一次性通知让用户了解模式激活，既保证安全又保持透明度。

### 4. 企业责任

展示 Anthropic 作为 AI 公司的负责任态度，保护未发布产品信息，尊重开源社区文化。

### 5. 文件路径

核心文件位于：
- `/Users/jaysun/www/github/claude_code_src/utils/undercover.ts` - 主逻辑
- `/Users/jaysun/www/github/claude_code_src/utils/commitAttribution.ts` - 仓库分类
- `/Users/jaysun/www/github/claude_code_src/setup.ts` - 缓存预填充

Undercover 模式展示了如何在技术层面实现企业安全策略，既保护了敏感信息，又不影响用户体验，是负责任 AI 开发的典范。