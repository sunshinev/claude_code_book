# Beta 特性列表

本文档列出 Claude Code 源码中的所有 Beta/实验特性，提供特性名称、状态、描述和触发条件。

## 概述

Claude Code 使用 Beta headers 机制启用新功能和实验特性。Beta headers 通过 API 请求发送，控制特定功能的启用状态。部分 Beta 特性受 GrowthBook A/B 测试控制。

## Beta Headers 定义

### constants/betas.ts 中定义的 Beta Headers

| Beta Header | 描述 | 状态 | 触发条件 |
|-------------|------|------|---------|
| `claude-code-20250219` | Claude Code 基础功能 | 稳定 | 非 Haiku 模型默认启用 |
| `interleaved-thinking-2025-05-14` | 交错思考模式 | 稳定 | `modelSupportsISP()` 返回 true |
| `context-1m-2025-08-07` | 1M 上下文窗口 | 稳定 | `has1mContext()` 返回 true |
| `context-management-2025-06-27` | 上下文管理 | 稳定 | FirstParty + modelSupportsContextManagement |
| `structured-outputs-2025-12-15` | 结构化输出 | Beta | FirstParty + modelSupportsStructuredOutputs + tengu_tool_pear |
| `web-search-2025-03-05` | 网络搜索 | 稳定 | Vertex/Foundry Claude 4+ |
| `advanced-tool-use-2025-11-20` | 高级工具使用（1P） | Beta | FirstParty/Foundry |
| `tool-search-tool-2025-10-19` | 工具搜索（3P） | Beta | Vertex/Bedrock |
| `effort-2025-11-24` | Effort 控制 | Beta | 通过 API 启用 |
| `task-budgets-2026-03-13` | 任务预算 | Beta | 通过 API 启用 |
| `prompt-caching-scope-2026-01-05` | Prompt 缓存范围 | 稳定 | FirstParty 默认启用 |
| `fast-mode-2026-02-01` | Fast 模式 | Beta | GrowthBook 控制 |
| `redact-thinking-2026-02-12` | 思考摘要压缩 | Beta | FirstParty + 非交互 + !showThinkingSummaries |
| `token-efficient-tools-2026-03-28` | Token 高效工具 | Beta | Ant + FirstParty + tengu_amber_json_tools |
| `summarize-connector-text-2026-03-13` | Connector 文本压缩 | Beta | Ant + CONNECTOR_TEXT feature + tengu_slate_prism |
| `afk-mode-2026-01-31` | AFK 模式 | Beta | TRANSCRIPT_CLASSIFIER feature |
| `cli-internal-2026-02-09` | CLI 内部特性 | 内部 | USER_TYPE=ant + CLI entrypoint |
| `advisor-tool-2026-03-01` | Advisor 工具 | Beta | 通过 API 启用 |
| OAuth Beta Header | OAuth 认证 | 稳定 | Claude AI Subscriber |

## 特性标志（Feature Flags）

### Bun 编译时特性标志

| 特性标志 | 描述 | 状态 | 代码位置 |
|---------|------|------|---------|
| `KAIROS` | Assistant/Kairos 模式 | Beta | 全项目 |
| `KAIROS_DREAM` | Dream 记忆整合 | Beta | `services/autoDream/` |
| `KAIROS_CHANNELS` | Channels 功能 | Beta | `services/mcp/` |
| `COORDINATOR_MODE` | Coordinator 模式 | Beta | `coordinator/` |
| `TRANSCRIPT_CLASSIFIER` | Transcript 分类器 | Beta | 分类逻辑 |
| `VOICE_MODE` | Voice 模式 | Beta | `voice/`, `commands/voice/` |
| `AGENT_TRIGGERS` | Agent triggers | Beta | `skills/bundled/loop.js` |
| `AGENT_TRIGGERS_REMOTE` | 远程 Agent triggers | Beta | `skills/bundled/scheduleRemoteAgents.js` |
| `WEB_BROWSER_TOOL` | Web browser 工具 | Beta | `tools/WebBrowserTool/` |
| `REVIEW_ARTIFACT` | Review artifact | Beta | `skills/bundled/hunter.js` |
| `BUILDING_CLAUDE_APPS` | Claude Apps 构建 | Beta | `skills/bundled/claudeApi.js` |
| `RUN_SKILL_GENERATOR` | Skill 生成器 | Beta | `skills/bundled/runSkillGenerator.js` |
| `CHICAGO_MCP` | Chicago MCP | Beta | MCP 相关 |
| `TEAMMEM` | Team Memory | Beta | `services/teamMemorySync/` |
| `BUDDY` | Buddy 功能 | Beta | REPL 相关 |
| `LODESTONE` | Lodestone | Beta | `interactiveHelpers.tsx` |
| `REACTIVE_COMPACT` | Reactive Compact | Beta | Compact 相关 |
| `CONTEXT_COLLAPSE` | Context Collapse | Beta | Compact 相关 |
| `EXPERIMENTAL_SKILL_SEARCH` | Skill 搜索实验 | Beta | Compact 相关 |
| `TEMPLATES` | Templates | Beta | Job classifier |
| `HISTORY_SNIP` | History Snip | Beta | Query 相关 |
| `BG_SESSIONS` | 后台 Session | Beta | Query 相关 |
| `TOKEN_BUDGET` | Token Budget | Beta | Budget tracker |
| `CACHED_MICROCOMPACT` | Cached Microcompact | Beta | Compact 相关 |
| `PROMPT_CACHE_BREAK_DETECTION` | Cache Break 检测 | Beta | Compact 相关 |
| `BASH_CLASSIFIER` | Bash Classifier | Beta | Retry 相关 |
| `UNATTENDED_RETRY` | Unattended Retry | Beta | Retry 相关 |
| `CONNECTOR_TEXT` | Connector Text | Beta | API 相关 |
| `ANTI_DISTILLATION_CC` | Anti Distillation | Beta | API 相关 |
| `MESSAGE_ACTIONS` | Message Actions | Beta | REPL 相关 |
| `AWAY_SUMMARY` | Away Summary | Beta | REPL 相关 |
| `BRIDGE_MODE` | Bridge Mode | Beta | Bridge 相关 |
| `ULTRAPLAN` | Ultraplan | Beta | REPL 相关 |
| `HOOK_PROMPTS` | Hook Prompts | Beta | REPL 相关 |
| `PROACTIVE` | Proactive | Beta | `proactive/` |
| `MONITOR_TOOL` | Monitor 工具 | Beta | BashTool 相关 |

## GrowthBook 实验参数

### Tengu 前缀参数

| 参数名称 | 描述 | 用途 |
|---------|------|------|
| `tengu_onyx_plover` | AutoDream 配置 | minHours/minSessions 设置 |
| `tengu_auto_mode_config` | Auto mode 配置 | allowModels 列表 |
| `tengu_tool_pear` | Tool pear | Structured outputs |
| `tengu_amber_json_tools` | Amber JSON tools | Token-efficient tools |
| `tengu_slate_prism` | Slate prism | Connector text summarization |
| `tengu_auto_background_agents` | Auto background | Agent 后台执行 |
| `tengu_auto_dream_fired` | Auto dream fired | Dream 事件记录 |
| `tengu_auto_dream_completed` | Auto dream completed | Dream 完成事件 |
| `tengu_auto_dream_failed` | Auto dream failed | Dream 失败事件 |

## 模型能力检查函数

| 函数名称 | 描述 | 返回条件 |
|---------|------|---------|
| `modelSupportsISP()` | 交错思考支持 | Claude 4+ / Foundry |
| `modelSupportsContextManagement()` | 上下文管理支持 | Claude 4+ / Foundry |
| `modelSupportsStructuredOutputs()` | 结构化输出支持 | Claude 4.5+/4.6+ |
| `modelSupportsAutoMode()` | Auto mode 支持 | TRANSCRIPT_CLASSIFIER + 特定模型 |
| `has1mContext()` | 1M 上下文支持 | 特定模型 |

## Beta 功能详细说明

### interleaved-thinking（交错思考）

**描述**：允许模型在生成回复时交替进行思考和文本输出。

**启用条件**：
- 非 Haiku 模型
- `modelSupportsISP()` 返回 true
- `!isEnvTruthy(process.env.DISABLE_INTERLEAVED_THINKING)`

**代码示例**：
```typescript
if (!isEnvTruthy(process.env.DISABLE_INTERLEAVED_THINKING) && modelSupportsISP(model)) {
  betaHeaders.push(INTERLEAVED_THINKING_BETA_HEADER)
}
```

### context-management（上下文管理）

**描述**：支持工具清除和思考保留功能。

**启用条件**：
- FirstParty provider
- `modelSupportsContextManagement()` 返回 true
- 或 Ant 用户 + `USE_API_CONTEXT_MANAGEMENT=1`

**代码示例**：
```typescript
if (shouldIncludeFirstPartyOnlyBetas() && (antOptedIntoToolClearing || thinkingPreservationEnabled)) {
  betaHeaders.push(CONTEXT_MANAGEMENT_BETA_HEADER)
}
```

### structured-outputs（结构化输出）

**描述**：支持 Zod schema 严格验证的工具输出。

**启用条件**：
- FirstParty provider
- `modelSupportsStructuredOutputs()` 返回 true
- `checkStatsigFeatureGate('tengu_tool_pear')` 启用

**代码示例**：
```typescript
if (includeFirstPartyOnlyBetas && modelSupportsStructuredOutputs(model) && strictToolsEnabled) {
  betaHeaders.push(STRUCTURED_OUTPUTS_BETA_HEADER)
}
```

### token-efficient-tools（Token 高效工具）

**描述**：使用 JSON tool_use 格式（FC v3），减少约 4.5% 输出 token。

**启用条件**：
- USER_TYPE=ant
- FirstParty provider
- `getFeatureValue('tengu_amber_json_tools', false)` 启用

**代码示例**：
```typescript
if (process.env.USER_TYPE === 'ant' && includeFirstPartyOnlyBetas && tokenEfficientToolsEnabled) {
  betaHeaders.push(TOKEN_EFFICIENT_TOOLS_BETA_HEADER)
}
```

### fast-mode（Fast 模式）

**描述**：快速响应模式，优化延迟。

**启用条件**：
- 通过 Beta header `fast-mode-2026-02-01`
- GrowthBook 实验控制

**代码位置**：
```typescript
// utils/fastMode.ts
// commands/fast/index.ts
```

### redact-thinking（思考压缩）

**描述**：服务器端思考摘要，减少 token 消耗。

**启用条件**：
- FirstParty provider
- `modelSupportsISP()` 返回 true
- 非交互会话
- `showThinkingSummaries !== true`

**代码示例**：
```typescript
if (includeFirstPartyOnlyBetas && modelSupportsISP(model) && !getIsNonInteractiveSession() && getInitialSettings().showThinkingSummaries !== true) {
  betaHeaders.push(REDACT_THINKING_BETA_HEADER)
}
```

## SDK Beta 支持

SDK 用户可通过 `sdkBetas` 参数传递 Beta headers：

```typescript
// 允许的 SDK Betas
const ALLOWED_SDK_BETAS = [CONTEXT_1M_BETA_HEADER]

// SDK Beta 过滤
function filterAllowedSdkBetas(sdkBetas: string[] | undefined): string[] | undefined {
  // 仅允许特定 Betas
  // Claude AI Subscriber 无法使用自定义 Betas
}
```

## Bedrock/Vertex 特殊处理

### Bedrock Extra Params

某些 Beta headers 需通过 `extraBodyParams` 发送：

```typescript
const BEDROCK_EXTRA_PARAMS_HEADERS = new Set([
  INTERLEAVED_THINKING_BETA_HEADER,
  CONTEXT_1M_BETA_HEADER,
  TOOL_SEARCH_BETA_HEADER_3P,
])
```

### Vertex Count Tokens

Vertex countTokens API 仅支持有限 Beta headers：

```typescript
const VERTEX_COUNT_TOKENS_ALLOWED_BETAS = new Set([
  CLAUDE_CODE_20250219_BETA_HEADER,
  INTERLEAVED_THINKING_BETA_HEADER,
  CONTEXT_MANAGEMENT_BETA_HEADER,
])
```

## 禁用实验性 Betas

可通过环境变量禁用所有实验性 Betas：

```bash
CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1
```

**代码逻辑**：
```typescript
export function shouldIncludeFirstPartyOnlyBetas(): boolean {
  return (
    (getAPIProvider() === 'firstParty' || getAPIProvider() === 'foundry') &&
    !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS)
  )
}
```

## 自定义 Beta Headers

可通过环境变量添加自定义 Beta headers：

```bash
ANTHROPIC_BETAS=custom-beta-1,custom-beta-2
```

**代码逻辑**：
```typescript
if (process.env.ANTHROPIC_BETAS) {
  betaHeaders.push(
    ...process.env.ANTHROPIC_BETAS.split(',')
      .map(_ => _.trim())
      .filter(Boolean),
  )
}
```

## 总结

1. **Beta headers 数量超过 15+**，控制各种实验特性
2. **特性标志（feature）数量超过 30+**，控制编译时功能
3. **GrowthBook tengu_* 参数**控制 A/B 测试配置
4. **部分 Beta 需特定模型/Provider 支持**
5. **可通过环境变量禁用或添加 Beta headers**
6. **SDK Beta 支持有限**，仅允许 context-1m