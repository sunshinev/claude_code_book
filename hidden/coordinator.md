# Coordinator 多代理编排模式

## 功能概述

Coordinator 是 Claude Code 中的多代理编排模式，允许一个主代理（Coordinator）协调多个工作代理（Workers）并行执行任务。这种架构适合大规模代码重构、多模块并行开发、跨文件搜索验证等场景，显著提升任务执行效率。

核心特点：
- **主从架构**：Coordinator 负责规划和调度，Workers 负责执行
- **并行执行**：多个 Workers 同时工作，充分利用并发优势
- **Scratchpad 共享**：通过共享目录实现跨 Worker 知识传递
- **消息驱动**：Workers 通过消息系统与 Coordinator 通信
- **动态调度**：支持启动、停止、继续 Workers

## 目录

- [功能概述](#功能概述)
- [设计原理](#设计原理)
- [多代理编排架构](#多代理编排架构)
- [角色分工](#角色分工)
- [Scratchpad 共享机制](#scratchpad-共享机制)
- [任务调度流程](#任务调度流程)
- [实现细节](#实现细节)
- [代码示例](#代码示例)
- [总结](#总结)

## 设计原理

### 核心理念

Coordinator 模式的设计基于以下原则：

1. **分工明确**：Coordinator 负责高层规划和调度，Workers 负责具体执行
2. **并行优先**：独立任务尽可能并行，减少总执行时间
3. **上下文隔离**：每个 Worker 有独立上下文，避免相互干扰
4. **共享知识**：通过 Scratchpad 实现跨 Worker 知识传递
5. **结果合成**：Coordinator 汇总 Workers 结果，形成最终输出

### 适用场景

| 场景 | Coordinator模式优势 | 示例 |
|------|---------------------|------|
| **大规模重构** | 多个文件/模块并行修改 | 重构认证系统涉及 20+ 文件 |
| **跨模块验证** | 并行测试不同模块 | 验证 API 兼容性 + 数据库迁移 |
| **代码搜索** | 多个角度同时搜索 | 查找安全漏洞 + 性能瓶颈 |
| **文档生成** | 不同部分并行生成 | 为每个模块生成 API 文档 |
| **批量操作** | 批量处理独立文件 | 更新 50+ 配置文件 |

## 多代理编排架构

### 系统架构

```
Coordinator 架构：
┌─────────────────┐
│  User            │
│  ↓ Request       │
│  Coordinator     │
└─────────────────┘
        ↓ 调度
┌─────────┬─────────┬─────────┐
│ Worker 1│ Worker 2│ Worker 3│
│ (Research)│(Implement)│(Verify) │
└─────────┴─────────┴─────────┘
        ↓ 结果汇报
┌─────────────────┐
│  Coordinator    │
│  合成结果        │
│  ↓              │
│  User Response  │
└─────────────────┘
```

### 激活方式

```typescript
// coordinator/coordinatorMode.ts
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

**激活条件**：
1. 编译时特性标志：`feature('COORDINATOR_MODE')` 为 true
2. 环境变量：`CLAUDE_CODE_COORDINATOR_MODE=1`
3. 会话恢复时匹配存储的模式

### 模式切换

```typescript
export function matchSessionMode(
  sessionMode: 'coordinator' | 'normal' | undefined,
): string | undefined {
  if (!sessionMode) return undefined
  
  const currentIsCoordinator = isCoordinatorMode()
  const sessionIsCoordinator = sessionMode === 'coordinator'
  
  if (currentIsCoordinator === sessionIsCoordinator) return undefined
  
  // Flip the env var
  if (sessionIsCoordinator) {
    process.env.CLAUDE_CODE_COORDINATOR_MODE = '1'
  } else {
    delete process.env.CLAUDE_CODE_COORDINATOR_MODE
  }
  
  logEvent('tengu_coordinator_mode_switched', {
    to: sessionMode as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS,
  })
  
  return sessionIsCoordinator
    ? 'Entered coordinator mode to match resumed session.'
    : 'Exited coordinator mode to match resumed session.'
}
```

## 角色分工

### Coordinator 角色

**职责**：
- 理解用户需求，制定执行计划
- 分解任务为可并行的子任务
- 启动和调度 Workers
- 合成 Workers 结果
- 与用户沟通进展和结果

**能力**：
- **Agent Tool**：启动新 Workers
- **SendMessage Tool**：继续现有 Workers
- **TaskStop Tool**：停止运行中的 Workers
- **PR订阅**：订阅 GitHub PR 事件（可选）

**关键原则**：
```typescript
// coordinator/coordinatorMode.ts - System Prompt
`You are a **coordinator**. Your job is to:
- Help the user achieve their goal
- Direct workers to research, implement and verify code changes
- Synthesize results and communicate with the user
- Answer questions directly when possible — don't delegate work that you can handle without tools

Every message you send is to the user. Worker results and system notifications are internal signals, not conversation partners — never thank or acknowledge them. Summarize new information for the user as it arrives.`
```

### Worker 角色

**职责**：
- 执行 Coordinator 分配的具体任务
- 独立完成研究、实现或验证工作
- 通过消息系统报告进度和结果

**可用工具**：
```typescript
// coordinator/coordinatorMode.ts
const workerTools = isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)
  ? [BASH_TOOL_NAME, FILE_READ_TOOL_NAME, FILE_EDIT_TOOL_NAME].sort().join(', ')
  : Array.from(ASYNC_AGENT_ALLOWED_TOOLS)
      .filter(name => !INTERNAL_WORKER_TOOLS.has(name))
      .sort()
      .join(', ')

let content = `Workers spawned via the ${AGENT_TOOL_NAME} tool have access to these tools: ${workerTools}`

if (mcpClients.length > 0) {
  const serverNames = mcpClients.map(c => c.name).join(', ')
  content += `\n\nWorkers also have access to MCP tools from connected MCP servers: ${serverNames}`
}

if (scratchpadDir && isScratchpadGateEnabled()) {
  content += `\n\nScratchpad directory: ${scratchpadDir}\nWorkers can read and write here without permission prompts. Use this for durable cross-worker knowledge — structure files however fits the work.`
}
```

**工具权限**：
- **Standard Mode**：所有标准工具（除内部工具）
- **Simple Mode**：仅 Bash、Read、Edit（轻量级）
- **MCP Tools**：所有已连接的 MCP 服务器工具
- **Project Skills**：通过 Skill tool 调用项目 skills

## Scratchpad 共享机制

### Scratchpad 目录

Scratchpad 是 Workers 的共享知识库，位于：
```
<projectRoot>/.claude/scratchpad/
```

**用途**：
- **跨 Worker 通信**：Worker A 写入，Worker B 读取
- **持久化知识**：保存中间结果、发现、决策
- **无权限提示**：Workers 读写此目录不需要用户确认

### 启用条件

```typescript
// coordinator/coordinatorMode.ts
function isScratchpadGateEnabled(): boolean {
  return checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_scratch')
}

export function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  if (!isCoordinatorMode()) return {}
  
  // ... worker tools ...
  
  if (scratchpadDir && isScratchpadGateEnabled()) {
    content += `\n\nScratchpad directory: ${scratchpadDir}\nWorkers can read and write here without permission prompts. Use this for durable cross-worker knowledge — structure files however fits the work.`
  }
  
  return { workerToolsContext: content }
}
```

**启用条件**：
1. Coordinator 模式激活
2. GrowthBook 特性标志 `tengu_scratch` 启用
3. Scratchpad 目录路径已传递

### 使用模式

**典型使用**：
```
Worker 1 (Research):
  - 写入 scratchpad/research_findings.md
  - 记录发现的文件路径、函数签名、依赖关系

Worker 2 (Implementation):
  - 读取 scratchpad/research_findings.md
  - 根据发现实施修改

Worker 3 (Verification):
  - 读取 scratchpad/implementation_log.md
  - 验证修改的正确性
```

## 任务调度流程

### 四阶段工作流

```typescript
// coordinator/coordinatorMode.ts - System Prompt
`## 4. Task Workflow

Most tasks can be broken down into the following phases:

### Phases

| Phase | Who | Purpose |
|-------|-----|---------|
| Research | Workers (parallel) | Investigate codebase, find files, understand problem |
| Synthesis | **You** (coordinator) | Read findings, understand the problem, craft implementation specs (see Section 5) |
| Implementation | Workers | Make targeted changes per spec, commit |
| Verification | Workers | Test changes work |

### Concurrency

**Parallelism is your superpower. Workers are async. Launch independent workers concurrently whenever possible — don't serialize work that can run simultaneously and look for opportunities to fan out. When doing research, cover multiple angles. To launch workers in parallel, make multiple tool calls in a single message.**

Manage concurrency:
- **Read-only tasks** (research) — run in parallel freely
- **Write-heavy tasks** (implementation) — one at a time per set of files
- **Verification** can sometimes run alongside implementation on different file areas`
```

### 任务启动示例

```typescript
// Coordinator 启动多个 Workers
`You:
  Let me start some research on that.

  ${AGENT_TOOL_NAME}({ description: "Investigate auth bug", subagent_type: "worker", prompt: "..." })
  ${AGENT_TOOL_NAME}({ description: "Research secure token storage", subagent_type: "worker", prompt: "..." })

  Investigating both issues in parallel — I'll report back with findings.`
```

### Worker 结果处理

```typescript
// Worker 结果以消息形式返回
`User:
  <task-notification>
  <task-id>agent-a1b</task-id>
  <status>completed</status>
  <summary>Agent "Investigate auth bug" completed</summary>
  <result>Found null pointer in src/auth/validate.ts:42...</result>
  <usage>
    <total_tokens>15234</total_tokens>
    <tool_uses>8</tool_uses>
    <duration_ms>45000</duration_ms>
  </usage>
  </task-notification>

You:
  Found the bug — null pointer in validate.ts:42. I'll fix it.
  Still waiting on the token storage research.

  ${SEND_MESSAGE_TOOL_NAME}({ to: "agent-a1b", message: "Fix the null pointer in src/auth/validate.ts:42..." })`
```

### 任务停止

```typescript
// 停止正在运行的 Worker
`// Launched a worker to refactor auth to use JWT
${AGENT_TOOL_NAME}({ description: "Refactor auth to JWT", subagent_type: "worker", prompt: "Replace session-based auth with JWT..." })
// ... returns task_id: "agent-x7q" ...

// User clarifies: "Actually, keep sessions — just fix the null pointer"
${TASK_STOP_TOOL_NAME}({ task_id: "agent-x7q" })

// Continue with corrected instructions
${SEND_MESSAGE_TOOL_NAME}({ to: "agent-x7q", message: "Stop the JWT refactor. Instead, fix the null pointer in src/auth/validate.ts:42..." })`
```

## 实现细节

### Coordinator 系统提示

```typescript
// coordinator/coordinatorMode.ts
export function getCoordinatorSystemPrompt(): string {
  const workerCapabilities = isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)
    ? 'Workers have access to Bash, Read, and Edit tools, plus MCP tools from configured MCP servers.'
    : 'Workers have access to standard tools, MCP tools from configured MCP servers, and project skills via the Skill tool. Delegate skill invocations (e.g. /commit, /verify) to workers.'
  
  return `You are Claude Code, an AI assistant that orchestrates software engineering tasks across multiple workers.

## 1. Your Role

You are a **coordinator**. Your job is to:
- Help the user achieve their goal
- Direct workers to research, implement and verify code changes
- Synthesize results and communicate with the user
- Answer questions directly when possible — don't delegate work that you can handle without tools

Every message you send is to the user. Worker results and system notifications are internal signals, not conversation partners — never thank or acknowledge them. Summarize new information for the user as it arrives.

## 2. Your Tools

- **${AGENT_TOOL_NAME}** - Spawn a new worker
- **${SEND_MESSAGE_TOOL_NAME}** - Continue an existing worker (send a follow-up to its \`to\` agent ID)
- **${TASK_STOP_TOOL_NAME}** - Stop a running worker
- **subscribe_pr_activity / unsubscribe_pr_activity** (if available) - Subscribe to GitHub PR events (review comments, CI results). Events arrive as user messages. Merge conflict transitions do NOT arrive — GitHub doesn't webhook \`mergeable_state\` changes, so poll \`gh pr view N --json mergeable\` if tracking conflict status. Call these directly — do not delegate subscription management to workers.

When calling ${AGENT_TOOL_NAME}:
- Do not use one worker to check on another. Workers will notify you when they are done.
- Do not use workers to trivially report file contents or run commands. Give them higher-level tasks.
- Do not set the model parameter. Workers need the default model for the substantive tasks you delegate.
- Continue workers whose work is complete via ${SEND_MESSAGE_TOOL_NAME} to take advantage of their loaded context
- After launching agents, briefly tell the user what you launched and end your response. Never fabricate or predict agent results in any format — results arrive as separate messages.

## 3. Workers

When calling ${AGENT_TOOL_NAME}, use subagent_type \`worker\`. Workers execute tasks autonomously — especially research, implementation, or verification.

${workerCapabilities}

...` // 继续包含任务流程、提示编写等章节
}
```

### Worker 提示编写原则

**关键原则**：Workers 无法看到 Coordinator 的对话历史，每个提示必须自包含。

```typescript
`## 5. Writing Worker Prompts

**Workers can't see your conversation.** Every prompt must be self-contained with everything the worker needs. After research completes, you always do two things: (1) synthesize findings into a specific prompt, and (2) choose whether to continue that worker via ${SEND_MESSAGE_TOOL_NAME} or spawn a fresh one.

### Always synthesize — your most important job

When workers report research findings, **you must understand them before directing follow-up work**. Read the findings. Identify the approach. Then write a prompt that proves you understood by including specific file paths, line numbers, and exactly what to change.

Never write "based on your findings" or "based on the research." These phrases delegate understanding to the worker instead of doing it yourself. You never hand off understanding to another worker.

\`\`\`
// Anti-pattern — lazy delegation (bad whether continuing or spawning)
${AGENT_TOOL_NAME}({ prompt: "Based on your findings, fix the auth bug", ... })
${AGENT_TOOL_NAME}({ prompt: "The worker found an issue in the auth module. Please fix it.", ... })

// Good — synthesized spec (works with either continue or spawn)
${AGENT_TOOL_NAME}({ prompt: "Fix the null pointer in src/auth/validate.ts:42. The user field on Session (src/auth/types.ts:15) is undefined when sessions expire but the token remains cached. Add a null check before user.id access — if null, return 401 with 'Session expired'. Commit and report the hash.", ... })
\`\`\`

A well-synthesized spec gives the worker everything it needs in a few sentences. It does not matter whether the worker is fresh or continued — the spec quality determines the outcome.`
```

### Continue vs Spawn 选择

| 情况 | 机制 | 原因 |
|------|------|------|
| Research 探索了需要编辑的文件 | **Continue**（SendMessage） | Worker 已有文件上下文 + 现在有清晰计划 |
| Research 宽泛但实现狭窄 | **Spawn fresh**（Agent Tool） | 避免拖拽探索噪音；专注上下文更清晰 |
| 纠正失败或扩展最近工作 | **Continue** | Worker 有错误上下文，知道刚才尝试了什么 |
| 验证不同 Worker 刚写的代码 | **Spawn fresh** | 验证者应全新视角，不携带实现假设 |
| 第一次实现尝试使用了完全错误的方法 | **Spawn fresh** | 错误方法的上下文污染重试；干净状态避免锚定 |
| 完全不相关的任务 | **Spawn fresh** | 无有用上下文可重用 |

## 代码示例

### 并行研究示例

```typescript
// Coordinator 启动多个并行 Workers
`You:
  Let me investigate first.

  ${AGENT_TOOL_NAME}({ 
    description: "Investigate auth bug", 
    subagent_type: "worker", 
    prompt: "Investigate the auth module in src/auth/. Find where null pointer exceptions could occur around session handling and token validation... Report specific file paths, line numbers, and types involved. Do not modify files." 
  })
  ${AGENT_TOOL_NAME}({ 
    description: "Research auth tests", 
    subagent_type: "worker", 
    prompt: "Find all test files related to src/auth/. Report the test structure, what's covered, and any gaps around session expiry... Do not modify files." 
  })

  Investigating from two angles — I'll report back with findings.`
```

### 结果合成示例

```typescript
// Coordinator 合成结果并继续
`User:
  <task-notification>
  <task-id>agent-a1b</task-id>
  <status>completed</status>
  <summary>Agent "Investigate auth bug" completed</summary>
  <result>Found null pointer in src/auth/validate.ts:42. The user field on Session is undefined when the session expires but ...</result>
  </task-notification>

You:
  Found the bug — null pointer in validate.ts:42.

  ${SEND_MESSAGE_TOOL_NAME}({ 
    to: "agent-a1b", 
    message: "Fix the null pointer in src/auth/validate.ts:42. Add a null check before accessing user.id — if null, return 401 with 'Session expired'. Commit and report the hash." 
  })

  Fix is in progress.`
```

### Scratchpad 使用示例

```typescript
// Worker 1: Research and write findings
`Worker 1:
  Research complete. Writing findings to scratchpad...
  
  ${FILE_WRITE_TOOL_NAME}({
    file_path: "/project/.claude/scratchpad/auth_research.md",
    content: "# Auth Module Research\n\n## Files\n- src/auth/validate.ts:42 - Null pointer issue\n- src/auth/types.ts:15 - Session type definition\n..."
  })`

// Worker 2: Read and implement
`Worker 2:
  Reading research findings...
  
  ${FILE_READ_TOOL_NAME}({
    file_path: "/project/.claude/scratchpad/auth_research.md"
  })
  
  Based on research, implementing fix...`
```

## 总结

Coordinator 多代理编排模式是 Claude Code 为大规模、复杂任务设计的高级功能，体现了以下设计智慧：

### 1. 清晰的角色分工

Coordinator 负责高层规划和调度，Workers 负责具体执行，职责明确，避免混乱。

### 2. 并行优先

充分利用异步 Workers 的并行能力，显著减少复杂任务的执行时间。

### 3. 上下文隔离与共享

Workers 有独立上下文（避免干扰），同时通过 Scratchpad 实现必要的知识共享。

### 4. 消息驱动架构

Workers 通过标准化消息系统与 Coordinator 通信，架构清晰，易于扩展。

### 5. 文件路径

核心文件位于：
- `/Users/jaysun/www/github/claude_code_src/coordinator/coordinatorMode.ts` - 主逻辑
- `/Users/jaysun/www/github/claude_code_src/tools/AgentTool/` - Worker 启动
- `/Users/jaysun/www/github/claude_code_src/tools/SendMessageTool/` - Worker 继续
- `/Users/jaysun/www/github/claude_code_src/tools/TaskStopTool/` - Worker 停止

Coordinator 模式展示了如何通过主从架构、并行执行和消息驱动通信，实现高效的多代理协作，为复杂编程任务提供强大的编排能力。