# 编译时特性标志 (Compile-Time Feature Flags)

## 目录

- [概述](#概述)
- [机制详解](#机制详解)
  - [Bun 编译时特性系统](#bun-编译时特性系统)
  - [死代码消除机制](#死代码消除机制)
  - [条件导入模式](#条件导入模式)
- [编译时标志列表](#编译时标志列表)
- [代码示例](#代码示例)
- [最佳实践](#最佳实践)
- [总结](#总结)

---

## 概述

Claude Code 使用 **Bun 的编译时特性标志系统** 实现零成本的功能开关。这些标志在编译时通过 `--define` 参数注入，由 Bun 的 bundler 在编译阶段进行常量折叠和死代码消除。

### 核心特点

| 特点 | 描述 |
|------|------|
| **编译时决定** | 标志值在编译阶段已确定，不会产生运行时开销 |
| **死代码消除** | 未启用的功能代码会被完全移除，不出现在最终产物中 |
| **类型安全** | TypeScript 能正确推断条件分支的类型 |
| **模块级隔离** | 可通过条件导入完全排除未启用模块 |

### 与运行时标志的区别

```typescript
// 编译时标志 - 编译后代码要么包含 A 要么包含 B
if (feature('KAIROS')) {
  // A 分支
} else {
  // B 分支 - 编译后会被删除
}

// 运行时标志 - 两种分支都会编译进产物，运行时判断
if (getFeatureValue_CACHED_MAY_BE_STALE('tengu_feature', false)) {
  // A 分支
} else {
  // B 分支 - 两者都保留在产物中
}
```

---

## 机制详解

### Bun 编译时特性系统

#### `feature()` 函数

`feature()` 函数来自 Bun 的 `bun:bundle` 内置模块：

```typescript
import { feature } from 'bun:bundle'

// 编译时检查特性是否启用
if (feature('KAIROS')) {
  // 这段代码只有在 KAIROS 特性启用时才会编译进产物
}
```

#### 编译注入原理

Bun 通过 `--define` 参数在编译时注入特性标志值：

```bash
# 内部构建 - 启用所有内部特性
bun build --define feature('KAIROS')=true --define feature('BUDDY')=true ...

# 外部构建 - 禁用内部特性
bun build --define feature('KAIROS')=false --define feature('BUDDY')=false ...
```

编译器会将 `feature('FLAG_NAME')` 替换为注入的布尔值，然后进行常量折叠。

### 死代码消除机制

#### 基本原理

当 `feature()` 返回 `false` 时，Bun 会：

1. **常量折叠**: `if (false) { ... }` → 整个 if 块变为不可达代码
2. **死代码消除**: 移除所有不可达代码
3. **条件表达式简化**: `false ? A : B` → 直接保留 `B`

#### 代码示例对比

**编译前**:
```typescript
import { feature } from 'bun:bundle'

function getMessage(): string {
  if (feature('KAIROS')) {
    return 'Internal: Kairos mode active'
  } else {
    return 'External: Standard mode'
  }
}
```

**编译后 (KAIROS=false)**:
```typescript
function getMessage(): string {
  return 'External: Standard mode'
}
```

### 条件导入模式

#### require() 条件导入

使用 `require()` 可实现模块级别的条件导入：

```typescript
// screens/REPL.tsx
const useVoiceIntegration = feature('VOICE_MODE') 
  ? require('../hooks/useVoiceIntegration.js').useVoiceIntegration 
  : () => ({
      // stub implementation
    })
```

当 `VOICE_MODE=false` 时：
- `useVoiceIntegration.js` 模块不会被打包
- stub 实现作为替代
- 零运行时开销

#### 模块级常量导出

```typescript
// constants/betas.ts
export const SUMMARIZE_CONNECTOR_TEXT_BETA_HEADER = feature('CONNECTOR_TEXT')
export const AFK_MODE_BETA_HEADER = feature('TRANSCRIPT_CLASSIFIER')
```

这些常量在编译时已确定值，无需运行时判断。

---

## 编译时标志列表

### 主要特性标志 (35+)

| 标志名称 | 功能描述 | 内部构建 | 外部构建 |
|----------|----------|----------|----------|
| **KAIROS** | Kairos 内部助手模式 | ✅ true | ❌ false |
| **BUDDY** | Buddy 伴侣精灵 UI | ✅ true | ❌ false |
| **VOICE_MODE** | 语音输入模式 | ✅ true | ❌ false |
| **COORDINATOR_MODE** | Coordinator 协调者模式 | ✅ true | ❌ false |
| **TEAMMEM** | 团队记忆功能 | ✅ true | ❌ false |
| **DREAM** | Dream 自动化功能 | ✅ true | ❌ false |
| **PROACTIVE** | 主动助手功能 | ✅ true | ❌ false |
| **BG_SESSIONS** | 后台会话支持 | ✅ true | ❌ false |
| **ULTRAPLAN** | Ultralan 计划系统 | ✅ true | ❌ false |
| **UNDERCOVER_MODE** | Undercover 隐身模式 | ✅ true | ❌ false |
| **BRIDGE_MODE** | Bridge 模式 | ✅ true | ❌ false |
| **WEB_BROWSER_TOOL** | Web 浏览器工具 | ✅ true | ❌ false |
| **CHICAGO_MCP** | Chicago MCP 集成 | ✅ true | ❌ false |
| **MCP_SKILLS** | MCP Skills 系统 | ✅ true | ❌ false |
| **AGENT_TRIGGERS** | Agent 触发器系统 | ✅ true | ❌ false |
| **HOOK_PROMPTS** | Hook Prompt 功能 | ✅ true | ❌ false |
| **LODESTONE** | Lodestone 功能 | ✅ true | ❌ false |
| **EXTRACT_MEMORIES** | 记忆提取功能 | ✅ true | ❌ false |
| **WORKFLOW_SCRIPTS** | 工作流脚本 | ✅ true | ❌ false |
| **MONITOR_TOOL** | 监控工具 | ✅ true | ❌ false |

### 性能与实验性标志

| 标志名称 | 功能描述 |
|----------|----------|
| **CACHED_MICROCOMPACT** | 缓存 Microcompact |
| **PROMPT_CACHE_BREAK_DETECTION** | Prompt 缓存中断检测 |
| **CONTEXT_COLLAPSE** | Context 折叠功能 |
| **REACTIVE_COMPACT** | 响应式 Compact |
| **TOKEN_BUDGET** | Token 预算管理 |
| **EXPERIMENTAL_SKILL_SEARCH** | 实验性 Skill 搜索 |
| **HISTORY_SNIP** | History Snip 功能 |
| **BASH_CLASSIFIER** | Bash 分类器 |
| **TRANSCRIPT_CLASSIFIER** | Transcript 分类器 |
| **CONNECTOR_TEXT** | Connector Text 支持 |
| **ANTI_DISTILLATION_CC** | 反蒸馏功能 |
| **UNATTENDED_RETRY** | 无值守重试 |
| **FILE_PERSISTENCE** | 文件持久化 |
| **MESSAGE_ACTIONS** | 消息操作 |
| **AUTO_THEME** | 自动主题 |
| **UDS_INBOX** | UDS 收件箱 |

### Kairos 子特性

| 标志名称 | 功能描述 |
|----------|----------|
| **KAIROS_BRIEF** | Kairos Brief 模式 |
| **KAIROS_CHANNELS** | Kairos Channels 功能 |

### 平台相关标志

| 标志名称 | 功能描述 |
|----------|----------|
| **IS_LIBC_MUSL** | MUSL libc 环境 |
| **IS_LIBC_GLIBC** | glibc 环境 |

### 配置同步标志

| 标志名称 | 功能描述 |
|----------|----------|
| **UPLOAD_USER_SETTINGS** | 上传用户设置 |
| **DOWNLOAD_USER_SETTINGS** | 下载用户设置 |
| **STREAMLINED_OUTPUT** | 简化输出 |

---

## 代码示例

### 1. 条件导入完整示例

```typescript
// screens/REPL.tsx - REPL 主屏幕的条件导入

import { feature } from 'bun:bundle'

// Voice Integration - 语音模式专用
const useVoiceIntegration = feature('VOICE_MODE') 
  ? require('../hooks/useVoiceIntegration.js').useVoiceIntegration 
  : () => ({
      interimRange: null,
      handleKeyEvent: () => {},
      stripTrailing: () => '',
      resetAnchor: () => {},
    })

const VoiceKeybindingHandler = feature('VOICE_MODE') 
  ? require('../hooks/useVoiceIntegration.js').VoiceKeybindingHandler 
  : () => null

// Coordinator 模块 - 内部专用
const getCoordinatorUserContext = feature('COORDINATOR_MODE') 
  ? require('../coordinator/coordinatorMode.js').getCoordinatorUserContext 
  : () => ({})

// Buddy 伴侣精灵 - 内部专用
const buddyModule = feature('BUDDY')
  ? require('../buddy/index.js')
  : null

// Proactive 主动助手
const proactiveModule = feature('PROACTIVE') || feature('KAIROS')
  ? require('../proactive/index.js')
  : null
```

### 2. 功能开关示例

```typescript
// services/compact/compact.ts

import { feature } from 'bun:bundle'

// 编译时决定是否启用 Session Transcript
const sessionTranscriptModule = feature('KAIROS')
  ? require('./sessionTranscript.js')
  : null

// 实验性 Skill 搜索
if (feature('EXPERIMENTAL_SKILL_SEARCH')) {
  // 只有启用时才执行
  const skillPrefetch = require('./skillPrefetch.js')
}

// Prompt 缓存中断检测
if (feature('PROMPT_CACHE_BREAK_DETECTION')) {
  // 性能优化功能
}
```

### 3. UI 组件条件渲染

```typescript
// screens/REPL.tsx - UI 条件渲染

// Voice 模式 UI
{feature('VOICE_MODE') ? (
  <VoiceKeybindingHandler 
    voiceHandleKeyEvent={voice.handleKeyEvent}
    stripTrailing={voice.stripTrailing}
    resetAnchor={voice.resetAnchor}
    isActive={!toolJSX?.isLocalJSXCommand}
  />
) : null}

// Buddy 伴侣精灵
{feature('BUDDY') && companionVisible ? (
  <CompanionSprite />
) : null}

// Web Browser Panel
{feature('WEB_BROWSER_TOOL') ? (
  WebBrowserPanelModule && <WebBrowserPanelModule.WebBrowserPanel />
) : null}

// Ultraplan Dialog
{feature('ULTRAPLAN') ? (
  focusedInputDialog === 'ultraplan-choice' && ultraplanPendingChoice && (
    <UltraplanChoiceDialog plan={ultraplanPendingChoice.plan} />
  )
) : null}
```

### 4. 逻辑组合使用

```typescript
// 多个标志的组合判断

// Proactive 或 Kairos 之一启用即可
if (feature('PROACTIVE') || feature('KAIROS')) {
  // 执行主动助手功能
}

// Kairos 或 KAIROS_CHANNELS 组合
if (feature('KAIROS') || feature('KAIROS_CHANNELS')) {
  // Channels 功能
}

// 编译时短路求值
const useProactive = feature('PROACTIVE') || feature('KAIROS')
  ? require('../proactive/useProactive.js').useProactive
  : null
```

### 5. 常量导出

```typescript
// constants/betas.ts

import { feature } from 'bun:bundle'

// 编译时确定 beta header 启用状态
export const SUMMARIZE_CONNECTOR_TEXT_BETA_HEADER = feature('CONNECTOR_TEXT')
export const AFK_MODE_BETA_HEADER = feature('TRANSCRIPT_CLASSIFIER')
```

---

## 最佳实践

### 1. 模块隔离优先

对于大型功能模块，优先使用条件导入而非条件逻辑：

```typescript
// ✅ 推荐 - 完全隔离模块
const voiceModule = feature('VOICE_MODE')
  ? require('./voice/index.js')
  : null

// ❌ 不推荐 - 功能代码仍会编译
if (feature('VOICE_MODE')) {
  // 大量功能代码
}
```

### 2. 使用 TypeScript 类型收窄

```typescript
// TypeScript 能正确推断类型
const handler = feature('KAIROS')
  ? require('./kairosHandler.js').handler // 类型: KairosHandler
  : () => {} // 类型: () => void

// handler 的类型会被正确收窄
```

### 3. Stub 实现策略

```typescript
// 为外部构建提供 stub 实现
const useVoice = feature('VOICE_MODE')
  ? require('./useVoice.js').useVoice
  : () => ({
      // stub - 空实现，零开销
      interimRange: null,
      handleKeyEvent: () => {},
      stripTrailing: () => '',
      resetAnchor: () => {},
    })
```

### 4. 注释标记条件导入

```typescript
// 明确标记条件导入的原因
// voiceStreamSTT.ts
// Only reachable in ant builds (gated by feature('VOICE_MODE') in useVoice.ts import).
```

### 5. 避免过度嵌套

```typescript
// ✅ 推荐 - 提前退出
if (!feature('TEAMMEM')) {
  return
}
// 主要逻辑

// ❌ 不推荐 - 深层嵌套
if (feature('TEAMMEM')) {
  if (feature('KAIROS')) {
    if (feature('PROACTIVE')) {
      // 深层逻辑
    }
  }
}
```

---

## 总结

### 编译时特性标志的优势

| 优势 | 说明 |
|------|------|
| **零运行时开销** | 标志值在编译时已确定，无运行时判断成本 |
| **代码瘦身** | 未启用功能被完全移除，产物体积更小 |
| **安全性** | 内部功能代码不会泄露到外部构建 |
| **性能优化** | 减少运行时分支判断，提高执行效率 |
| **类型安全** | TypeScript 能正确推断条件分支类型 |

### 适用场景

- ✅ **内部专用功能**: 如 Kairos、Buddy、Coordinator 等内部工具
- ✅ **大型功能模块**: 需要完全隔离的模块，如 Voice Mode
- ✅ **性能敏感代码**: 需要消除运行时分支的代码路径
- ✅ **平台差异**: 如 IS_LIBC_MUSL 等编译时已知的环境差异

### 不适用场景

- ❌ **需要动态调整的功能**: 需要运行时开关的功能
- ❌ **用户可配置的功能**: 用户需要自主启用的功能
- ❌ **A/B 测试**: 需要运行时分流的实验

---

## 相关文档

- [运行时特性标志](./runtime.md) - GrowthBook 动态配置系统
- [内外部差异分析](./internal-external.md) - USER_TYPE 构建差异
- [源码泄露风险](../source-leak.md) - 编译时标志的安全意义