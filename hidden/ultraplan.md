# ULTRAPLAN 远程规划模式

## 功能概述

ULTRAPLAN 是 Claude Code 中的高级远程规划模式，通过将规划任务发送到云端 CCR（Claude Code Remote）容器，使用最强大的模型（Opus）进行深度思考和多代理探索，生成高质量的实施计划。用户可以在本地终端继续工作，待计划完成后选择在云端执行或传回本地。

核心特点：
- **30 分钟思考窗口**：充足时间进行深度规划和多代理探索
- **CCR 容器执行**：在云端容器中运行，不占用本地资源
- **Teleport 回传**：计划完成后可选择传回本地执行
- **并行工作**：规划期间本地终端完全可用
- **实时监控**：通过浏览器实时查看规划进度

## 目录

- [功能概述](#功能概述)
- [设计原理](#设计原理)
- [30 分钟思考窗口](#30-分钟思考窗口)
- [CCR 容器机制](#ccr-容器机制)
- [Teleport 回传流程](#teleport-回传流程)
- [使用场景](#使用场景)
- [实现细节](#实现细节)
- [代码示例](#代码示例)
- [总结](#总结)

## 设计原理

### 核心理念

ULTRAPLAN 的设计基于以下原则：

1. **深度规划**：复杂任务需要充足时间进行多角度思考，避免草率决策
2. **资源隔离**：规划是资源密集型任务，应在独立容器中执行
3. **并行工作**：规划期间用户应能继续其他工作，不被阻塞
4. **灵活执行**：计划完成后可选择在云端或本地执行，适应不同场景

### 系统架构

```
ULTRAPLAN 架构：
┌─────────────────┐
│  Local CLI       │
│  ↓ /ultraplan    │
│  Launch Request  │
└─────────────────┘
        ↓ Teleport
┌─────────────────┐
│  CCR Container   │
│  (云端容器)      │
│  ↓               │
│  Opus Model      │
│  ↓               │
│  Multi-agent     │
│  Exploration     │
└─────────────────┘
        ↓ Poll (30min)
┌─────────────────┐
│  Plan Ready      │
│  ↓ User Choice   │
│  ┌─────────┐     │
│  │Execute  │     │
│  │in CCR   │     │
│  └─────────┘     │
│  or              │
│  ┌─────────┐     │
│  │Teleport │     │
│  │Back     │     │
│  └─────────┘     │
└─────────────────┘
```

## 30 分钟思考窗口

### 超时设计

```typescript
// commands/ultraplan.tsx
const ULTRAPLAN_TIMEOUT_MS = 30 * 60 * 1000  // 30 分钟

// utils/ultraplan/ccrSession.ts
export async function pollForApprovedExitPlanMode(
  sessionId: string,
  timeoutMs: number,
  onPhaseChange?: (phase: UltraplanPhase) => void,
  shouldStop?: () => boolean,
): Promise<PollResult> {
  const deadline = Date.now() + timeoutMs
  
  while (Date.now() < deadline) {
    // Poll every 3 seconds
    const resp = await pollRemoteSessionEvents(sessionId, cursor)
    // ... 处理事件 ...
    
    await sleep(POLL_INTERVAL_MS)
  }
  
  throw new UltraplanPollError(
    scanner.everSeenPending
      ? `no approval after ${timeoutMs / 1000}s`
      : `ExitPlanMode never reached after ${timeoutMs / 1000}s`,
    scanner.everSeenPending ? 'timeout_pending' : 'timeout_no_plan',
    scanner.rejectCount,
  )
}
```

**超时原因**：
- **深度规划**：需要探索多个角度、阅读大量代码
- **多代理协作**：可能启动多个子代理并行研究
- **迭代优化**：用户可能在浏览器中迭代计划
- **网络延迟**：云端执行需要考虑网络往返时间

### 阶段跟踪

```typescript
// utils/ultraplan/ccrSession.ts
export type UltraplanPhase = 'running' | 'needs_input' | 'plan_ready'

const phase: UltraplanPhase = scanner.hasPendingPlan
  ? 'plan_ready'
  : quietIdle
    ? 'needs_input'
    : 'running'

if (phase !== lastPhase) {
  logForDebugging(`[ultraplan] phase ${lastPhase} → ${phase}`)
  lastPhase = phase
  onPhaseChange?.(phase)
}
```

**阶段转换**：
- **running** → **needs_input**：云端请求澄清
- **needs_input** → **running**：用户在浏览器回复
- **running** → **plan_ready**：计划生成完成，等待审批

## CCR 容器机制

### CCR 是什么？

CCR（Claude Code Remote）是 Claude Code 的云端执行环境，提供：
- **独立容器**：每个会话一个独立容器
- **持久存储**：容器内文件系统持久化
- **浏览器访问**：通过 Web UI 实时监控和交互
- **完整工具链**：支持所有 Claude Code 工具

### 会话创建

```typescript
// commands/ultraplan.tsx
const session = await teleportToRemote({
  initialMessage: prompt,
  description: blurb || 'Refine local plan',
  model,
  permissionMode: 'plan',  // Plan 模式
  ultraplan: true,
  signal,
  useDefaultEnvironment: true,
  onBundleFail: msg => {
    bundleFailMsg = msg
  }
})

const url = getRemoteSessionUrl(session.id, process.env.SESSION_INGRESS_URL)
```

**关键参数**：
- **initialMessage**：初始提示（包含任务描述）
- **model**：使用的模型（默认 Opus 4.6）
- **permissionMode**：'plan'（规划模式）
- **ultraplan**：true（标记为 ULTRAPLAN 会话）
- **useDefaultEnvironment**：true（使用默认环境配置）

### 模型选择

```typescript
// commands/ultraplan.tsx
function getUltraplanModel(): string {
  return getFeatureValue_CACHED_MAY_BE_STALE(
    'tengu_ultraplan_model',
    ALL_MODEL_CONFIGS.opus46.firstParty
  )
}
```

**默认模型**：Opus 4.6（最强大的模型）

**原因**：
- 复杂规划需要深度推理能力
- 多代理协作需要强大的编排能力
- 30 分钟窗口允许使用更慢但更准确的模型

### 浏览器访问

```
URL 格式：
https://code.claude.com/session/<session-id>?ingress=<ingress-url>

示例：
https://code.claude.com/session/abc123?ingress=https://api.claude.com
```

**浏览器功能**：
- 实时查看规划进度
- 与云端模型交互（回答澄清问题）
- 编辑生成的计划
- 审批或拒绝计划

## Teleport 回传流程

### Teleport Sentine l

```typescript
// utils/ultraplan/ccrSession.ts
export const ULTRAPLAN_TELEPORT_SENTINEL = '__ULTRAPLAN_TELEPORT_LOCAL__'

function extractTeleportPlan(
  content: ToolResultBlockParam['content'],
): string | null {
  const text = contentToText(content)
  const marker = `${ULTRAPLAN_TELEPORT_SENTINEL}\n`
  const idx = text.indexOf(marker)
  if (idx === -1) return null
  return text.slice(idx + marker.length).trimEnd()
}
```

**Teleport 标记**：
- 浏览器 Plan Modal 包含特殊标记
- 用户选择"传回本地"时嵌入
- 本地 CLI 检测标记并提取计划

### 执行目标

```typescript
// utils/ultraplan/ccrSession.ts
export type PollResult = {
  plan: string
  rejectCount: number
  executionTarget: 'local' | 'remote'
}
```

**两种选择**：
1. **'remote'（在云端执行）**：
   - 用户在浏览器选择"在 CCR 中执行"
   - 云端容器开始编码
   - 结果最终以 PR 形式返回
   - 本地 CLI 无需操作

2. **'local'（传回本地）**：
   - 用户在浏览器选择"传回本地"
   - 计划文本通过 Teleport Sentinel 传回
   - 本地 CLI 显示选择对话框
   - 用户选择后开始本地执行

### 选择对话框

```typescript
// commands/ultraplan.tsx
setAppState(prev => {
  const task = prev.tasks?.[taskId]
  if (!task || task.status !== 'running') return prev
  
  return {
    ...prev,
    ultraplanPendingChoice: {
      plan,
      sessionId,
      taskId
    }
  }
})
```

**对话框内容**：
- 显示生成的计划
- 提供"开始执行"按钮
- 提供"取消"选项
- 计划文本可编辑

## 使用场景

### 适用场景

| 场景 | ULTRAPLAN优势 | 示例 |
|------|--------------|------|
| **大规模重构** | 多代理并行探索，深度规划 | 重构认证系统涉及 50+ 文件 |
| **架构迁移** | 充足时间评估多种方案 | 从 REST 迁移到 GraphQL |
| **复杂Bug修复** | 多角度分析根因 | 性能问题涉及多个模块 |
| **新功能设计** | 深度思考最佳实践 | 设计插件系统架构 |
| **跨模块影响** | 全面分析依赖关系 | 修改核心 API 影响 10+ 模块 |

### 不适用场景

| 场景 | 建议 | 原因 |
|------|------|------|
| **简单修改** | 直接使用本地 CLI | 30 分钟等待不值得 |
| **紧急修复** | 使用快速模式 | 时间敏感 |
| **明确任务** | 直接执行 | 无需深度规划 |
| **资源有限** | 本地执行 | 云端资源费用 |

### 典型工作流

```
1. 用户在 CLI 中运行：
   /ultraplan "重构认证系统以支持 OAuth 2.0"

2. CLI 显示：
   ◇ ultraplan
   Starting Claude Code on the web…

3. CLI 显示会话 URL：
   ◇ ultraplan · Monitor progress in Claude Code on the web
   https://code.claude.com/session/abc123

4. 用户在浏览器中：
   - 查看模型探索代码
   - 回答澄清问题
   - 编辑生成的计划
   - 审批计划

5. 用户选择：
   选项 A：在云端执行（结果以 PR 返回）
   选项 B：传回本地执行（本地 CLI 开始工作）

6. CLI 显示：
   Ultraplan approved — executing in Claude Code on the web.
   或
   Plan received. Starting local execution…
```

## 实现细节

### 提示词设计

```typescript
// commands/ultraplan.tsx
const DEFAULT_INSTRUCTIONS: string = `
You are a planning agent tasked with creating a comprehensive implementation plan.

## Your Task

Create a detailed, step-by-step plan for implementing the requested feature or change. Your plan should:

1. **Break down the work** into discrete, manageable tasks
2. **Identify dependencies** between tasks
3. **Consider edge cases** and potential issues
4. **Suggest testing strategies**
5. **Estimate complexity** for each task

## Format

Structure your plan as:

### Overview
Brief summary of the change and its goals.

### Prerequisites
Any setup or dependencies needed before starting.

### Implementation Steps
1. [Task 1]
   - Details
   - Files affected
   - Estimated complexity (Low/Medium/High)

2. [Task 2]
   ...

### Testing Strategy
How to verify the implementation works correctly.

### Risks and Mitigations
Potential issues and how to handle them.

---

Take your time to explore the codebase thoroughly before finalizing the plan. Use multiple agents in parallel if helpful.
`
```

### Polling 机制

```typescript
// utils/ultraplan/ccrSession.ts
const POLL_INTERVAL_MS = 3000
const MAX_CONSECUTIVE_FAILURES = 5

while (Date.now() < deadline) {
  if (shouldStop?.()) {
    throw new UltraplanPollError(
      'poll stopped by caller',
      'stopped',
      scanner.rejectCount,
    )
  }
  
  try {
    const resp = await pollRemoteSessionEvents(sessionId, cursor)
    newEvents = resp.newEvents
    cursor = resp.lastEventId
    sessionStatus = resp.sessionStatus
    failures = 0
  } catch (e) {
    const transient = isTransientNetworkError(e)
    if (!transient || ++failures >= MAX_CONSECUTIVE_FAILURES) {
      throw new UltraplanPollError(
        e instanceof Error ? e.message : String(e),
        'network_or_unknown',
        scanner.rejectCount,
        { cause: e },
      )
    }
    await sleep(POLL_INTERVAL_MS)
    continue
  }
  
  const result = scanner.ingest(newEvents)
  
  if (result.kind === 'approved') {
    return {
      plan: result.plan,
      rejectCount: scanner.rejectCount,
      executionTarget: 'remote',
    }
  }
  
  if (result.kind === 'teleport') {
    return {
      plan: result.plan,
      rejectCount: scanner.rejectCount,
      executionTarget: 'local',
    }
  }
  
  // ... 其他处理 ...
}
```

**容错设计**：
- 每3 秒轮询一次
- 最多允许5 次连续失败
- 瞬时网络错误自动重试
- 持久错误立即失败

### 状态管理

```typescript
// commands/ultraplan.tsx
export async function launchUltraplan(opts: {
  blurb: string;
  seedPlan?: string;
  getAppState: () => AppState;
  setAppState: (f: (prev: AppState) => AppState) => void;
  signal: AbortSignal;
  disconnectedBridge?: boolean;
  onSessionReady?: (msg: string) => void;
}): Promise<string> {
  const { ultraplanSessionUrl: active, ultraplanLaunching } = getAppState()
  
  if (active || ultraplanLaunching) {
    return buildAlreadyActiveMessage(active)
  }
  
  // 防止重复启动
  setAppState(prev => prev.ultraplanLaunching ? prev : {
    ...prev,
    ultraplanLaunching: true
  })
  
  // ... 启动逻辑 ...
}
```

**状态字段**：
- **ultraplanLaunching**：正在启动（防止重复）
- **ultraplanSessionUrl**：会话 URL（用于监控）
- **ultraplanPendingChoice**：等待用户选择（对话框）

## 代码示例

### 完整启动流程

```typescript
// commands/ultraplan.tsx
async function launchDetached(opts: {
  blurb: string;
  seedPlan?: string;
  getAppState: () => AppState;
  setAppState: (f: (prev: AppState) => AppState) => void;
  signal: AbortSignal;
  onSessionReady?: (msg: string) => void;
}): Promise<void> {
  let sessionId: string | undefined
  
  try {
    const model = getUltraplanModel()
    const eligibility = await checkRemoteAgentEligibility()
    
    if (!eligibility.eligible) {
      const reasons = eligibility.errors.map(formatPreconditionError).join('\n')
      enqueuePendingNotification({
        value: `ultraplan: cannot launch remote session —\n${reasons}`,
        mode: 'task-notification'
      })
      return
    }
    
    const prompt = buildUltraplanPrompt(blurb, seedPlan)
    const session = await teleportToRemote({
      initialMessage: prompt,
      description: blurb || 'Refine local plan',
      model,
      permissionMode: 'plan',
      ultraplan: true,
      signal,
      useDefaultEnvironment: true,
    })
    
    if (!session) {
      enqueuePendingNotification({
        value: `ultraplan: session creation failed. See --debug for details.`,
        mode: 'task-notification'
      })
      return
    }
    
    sessionId = session.id
    const url = getRemoteSessionUrl(session.id, process.env.SESSION_INGRESS_URL)
    
    setAppState(prev => ({
      ...prev,
      ultraplanSessionUrl: url,
      ultraplanLaunching: undefined
    }))
    
    onSessionReady?.(buildSessionReadyMessage(url))
    
    const { taskId } = registerRemoteAgentTask({
      remoteTaskType: 'ultraplan',
      session: { id: session.id, title: blurb || 'Ultraplan' },
      command: blurb,
      context: { abortController: new AbortController(), getAppState, setAppState },
      isUltraplan: true
    })
    
    startDetachedPoll(taskId, session.id, url, getAppState, setAppState)
    
  } catch (e) {
    logError(e)
    enqueuePendingNotification({
      value: `ultraplan: unexpected error — ${errorMessage(e)}`,
      mode: 'task-notification'
    })
    
    if (sessionId) {
      void archiveRemoteSession(sessionId).catch(err => 
        logForDebugging('ultraplan: failed to archive orphaned session', err)
      )
      setAppState(prev => prev.ultraplanSessionUrl ? {
        ...prev,
        ultraplanSessionUrl: undefined
      } : prev)
    }
  } finally {
    setAppState(prev => prev.ultraplanLaunching ? {
      ...prev,
      ultraplanLaunching: undefined
    } : prev)
  }
}
```

### 事件扫描器

```typescript
// utils/ultraplan/ccrSession.ts
export class ExitPlanModeScanner {
  private exitPlanCalls: string[] = []
  private results = new Map<string, ToolResultBlockParam>()
  private rejectedIds = new Set<string>()
  private terminated: { subtype: string } | null = null
  private rescanAfterRejection = false
  everSeenPending = false
  
  get rejectCount(): number {
    return this.rejectedIds.size
  }
  
  get hasPendingPlan(): boolean {
    const id = this.exitPlanCalls.findLast(c => !this.rejectedIds.has(c))
    return id !== undefined && !this.results.has(id)
  }
  
  ingest(newEvents: SDKMessage[]): ScanResult {
    for (const m of newEvents) {
      if (m.type === 'assistant') {
        for (const block of m.message.content) {
          if (block.type !== 'tool_use') continue
          const tu = block as ToolUseBlock
          if (tu.name === EXIT_PLAN_MODE_V2_TOOL_NAME) {
            this.exitPlanCalls.push(tu.id)
          }
        }
      } else if (m.type === 'user') {
        const content = m.message.content
        if (!Array.isArray(content)) continue
        for (const block of content) {
          if (block.type === 'tool_result') {
            this.results.set(block.tool_use_id, block)
          }
        }
      } else if (m.type === 'result' && m.subtype !== 'success') {
        this.terminated = { subtype: m.subtype }
      }
    }
    
    // ... 扫描逻辑 ...
    
    return { kind: 'approved', plan: extractApprovedPlan(tr.content) }
  }
}
```

## 总结

ULTRAPLAN 远程规划模式是 Claude Code 为复杂任务设计的高级功能，体现了以下设计智慧：

### 1. 深度规划

30 分钟思考窗口允许模型进行深度推理和多代理探索，生成高质量的实施计划。

### 2. 资源隔离

CCR 容器提供独立执行环境，不占用本地资源，用户可继续其他工作。

### 3. 灵活执行

计划完成后可选择云端或本地执行，适应不同场景和需求。

### 4. 实时监控

通过浏览器实时查看规划进度，与云端模型交互，保持透明度和控制力。

### 5. 文件路径

核心文件位于：
- `/Users/jaysun/www/github/claude_code_src/commands/ultraplan.tsx` - 主逻辑
- `/Users/jaysun/www/github/claude_code_src/utils/ultraplan/ccrSession.ts` - CCR 会话管理
- `/Users/jaysun/www/github/claude_code_src/utils/teleport.ts` - Teleport 机制
- `/Users/jaysun/www/github/claude_code_src/tasks/RemoteAgentTask/` - 任务管理

ULTRAPLAN 模式展示了如何通过云端计算资源、长时间窗口和灵活执行机制，实现高质量的任务规划，为复杂编程任务提供强大的决策支持。