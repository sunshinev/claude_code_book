# Dream 记忆整合系统

## 功能概述

Dream 是 Claude Code 中的后台记忆整合系统，通过定期执行记忆整理任务，将分散的短期记忆提炼为结构化的长期记忆。系统采用三重门控机制（时间、会话、锁）确保只在适当时机触发，并通过四阶段整合流程实现高质量的记忆管理。

核心特点：
- **自动化执行**：后台自动触发，无需用户干预
- **三重门控**：时间、会话数、并发锁三层检查，避免过度执行
- **四阶段整合**：Orient → Gather → Consolidate → Prune and Index
- **Fork 执行**：作为独立子进程运行，不影响主会话性能
- **智能增量**：只处理上次整合后的新增会话

## 目录

- [功能概述](#功能概述)
- [设计原理](#设计原理)
- [三重门控机制](#三重门控机制)
- [四阶段整合流程](#四阶段整合流程)
- [Fork 执行机制](#fork-执行机制)
- [记忆整理算法](#记忆整理算法)
- [实现细节](#实现细节)
- [代码示例](#代码示例)
- [总结](#总结)

## 设计原理

### 核心理念

Dream 系统的设计基于以下原则：

1. **后台异步**：记忆整合是资源密集型任务，应在后台异步执行，避免打断用户工作流
2. **增量处理**：只处理新增的会话，避免重复整理历史数据
3. **结果导向**：整理后的记忆应更结构化、更持久、更易于查询
4. **容错机制**：整合失败时回滚状态，下次重试，不破坏现有记忆

### 系统架构

```
Dream 系统架构：
┌─────────────────┐
│  主会话          │
│  ↓ Turn 结束    │
│  Post-sampling  │
│  hook           │
└─────────────────┘
        ↓
┌─────────────────┐
│  三重门控检查    │
│  1. 时间门控     │
│  2. 会话门控     │
│  3. 锁门控       │
└─────────────────┘
        ↓ 全部通过
┌─────────────────┐
│  Fork 子进程     │
│  ↓              │
│  四阶段整合      │
│  1. Orient       │
│  2. Gather       │
│  3. Consolidate  │
│  4. Prune        │
└─────────────────┘
        ↓ 完成
┌─────────────────┐
│  更新整合时间戳  │
│  释放锁          │
└─────────────────┘
```

## 三重门控机制

Dream 系统通过三层门控确保只在合适时机触发整合：

### 1. 时间门控（Time Gate）

**检查条件**：距离上次整合的时间是否达到最小间隔（默认24 小时）

```typescript
// services/autoDream/autoDream.ts
const DEFAULTS: AutoDreamConfig = {
  minHours: 24,       // 默认最小间隔24 小时
  minSessions: 5,     // 默认最小会话数 5 个
}

// 读取上次整合时间
const lastAt = await readLastConsolidatedAt()
const hoursSince = (Date.now() - lastAt) / 3_600_000

// 检查时间门控
if (!force && hoursSince < cfg.minHours) return
```

**门控目的**：
- 避免过于频繁的整合（资源消耗大）
- 确保有足够的新信息值得整理
- 给用户足够的"沉淀"时间

### 2. 会话门控（Session Gate）

**检查条件**：上次整合后是否有足够的新会话（默认 5 个）

```typescript
// 列出上次整合后修改的会话
const sessionIds = await listSessionsTouchedSince(lastAt)

// 排除当前会话（其 mtime 总是最近）
const currentSession = getSessionId()
sessionIds = sessionIds.filter(id => id !== currentSession)

// 检查会话门控
if (!force && sessionIds.length < cfg.minSessions) {
  logForDebugging(
    `[autoDream] skip — ${sessionIds.length} sessions since last consolidation, need ${cfg.minSessions}`
  )
  return
}
```

**门控目的**：
- 确保有足够的新内容值得整理
- 避免整理过于稀疏的数据（效率低）
- 增量处理，只关注新增会话

**扫描节流**：
```typescript
// 每10 分钟最多扫描一次会话列表
const SESSION_SCAN_INTERVAL_MS = 10 * 60 * 1000

if (!force && sinceScanMs < SESSION_SCAN_INTERVAL_MS) {
  logForDebugging(
    `[autoDream] scan throttle — time-gate passed but last scan was ${Math.round(sinceScanMs / 1000)}s ago`
  )
  return
}
```

### 3. 锁门控（Lock Gate）

**检查条件**：是否有其他进程正在执行整合

```typescript
// 尝试获取锁
const priorMtime = await tryAcquireConsolidationLock()
if (priorMtime === null) return  // 被其他进程持有

// 整合完成后释放锁（成功时不需要，失败时回滚）
await rollbackConsolidationLock(priorMtime)
```

**锁实现**：
```typescript
// services/autoDream/consolidationLock.ts
const LOCK_FILE = '.consolidate-lock'
const HOLDER_STALE_MS = 60 * 60 * 1000  // 1 小时后过期

export async function tryAcquireConsolidationLock(): Promise<number | null> {
  const path = lockPath()
  
  let mtimeMs: number | undefined
  let holderPid: number | undefined
  try {
    const [s, raw] = await Promise.all([stat(path), readFile(path, 'utf8')])
    mtimeMs = s.mtimeMs
    const parsed = parseInt(raw.trim(), 10)
    holderPid = Number.isFinite(parsed) ? parsed : undefined
  } catch {
    // ENOENT — 无现有锁
  }
  
  // 检查锁是否过期或持有者已死亡
  if (mtimeMs !== undefined && Date.now() - mtimeMs < HOLDER_STALE_MS) {
    if (holderPid !== undefined && isProcessRunning(holderPid)) {
      logForDebugging(
        `[autoDream] lock held by live PID ${holderPid} (mtime ${Math.round((Date.now() - mtimeMs) / 1000)}s ago)`
      )
      return null
    }
    // 死 PID或无法解析 —回收
  }
  
  // 写入当前 PID
  await mkdir(getAutoMemPath(), { recursive: true })
  await writeFile(path, String(process.pid))
  
  // 验证竞争（两个进程同时写入）
  const verify = await readFile(path, 'utf8')
  if (parseInt(verify.trim(), 10) !== process.pid) return null
  
  return mtimeMs ?? 0
}
```

**锁文件特性**：
- **路径**：`<autoMemPath>/.consolidate-lock`
- **内容**：持有者的 PID
- **mtime**：上次整合时间戳（锁获取时间）
- **过期**：1 小时后自动失效（防止僵尸锁）
- **竞争检测**：写入后重新读取验证

### 门控总结

| 门控 | 检查项 | 默认阈值 | 目的 |
|------|--------|---------|------|
| **时间门控** | 距离上次整合的时间 | 24 小时 | 避免过于频繁 |
| **会话门控** | 新增会话数量 | 5 个 | 确保有足够新内容 |
| **锁门控** | 是否有进程正在整合 | N/A | 防止并发冲突 |

## 四阶段整合流程

### Phase 1: Orient（定位）

**目标**：了解现有记忆结构，避免重复创建

```typescript
// services/autoDream/consolidationPrompt.ts
`## Phase 1 — Orient

- \`ls\` the memory directory to see what already exists
- Read \`${ENTRYPOINT_NAME}\` to understand the current index
- Skim existing topic files so you improve them rather than creating duplicates
- If \`logs/\` or \`sessions/\` subdirectories exist (assistant-mode layout), review recent entries there`
```

**操作步骤**：
1. 列出记忆目录内容
2. 读取 MEMORY.md 索引
3. 浏览现有主题文件
4. 检查日志目录（KAIROS 模式）

### Phase 2: Gather recent signal（收集信号）

**目标**：收集值得记忆的新信息

```typescript
`## Phase 2 — Gather recent signal

Look for new information worth persisting. Sources in rough priority order:

1. **Daily logs** (\`logs/YYYY/MM/YYYY-MM-DD.md\`) if present — these are the append-only stream
2. **Existing memories that drifted** — facts that contradict something you see in the codebase now
3. **Transcript search** — if you need specific context (e.g., "what was the error message from yesterday's build failure?"), grep the JSONL transcripts for narrow terms:
   \`grep -rn "<narrow term>" ${transcriptDir}/ --include="*.jsonl" | tail -50\`

Don't exhaustively read transcripts. Look only for things you already suspect matter.`
```

**信息源优先级**：
1. **Daily Logs**：追加式日志（KAIROS 模式）
2. **过时记忆**：与当前代码库矛盾的记忆
3. **Transcript 搜索**：特定上下文查询（按需）

**注意事项**：
- 不要全量读取 transcript（文件巨大）
- 只搜索已知的、可疑的内容
- 使用窄搜索词（错误消息、文件路径、函数名）

### Phase 3: Consolidate（整合）

**目标**：创建或更新记忆文件

```typescript
`## Phase 3 — Consolidate

For each thing worth remembering, write or update a memory file at the top level of the memory directory. Use the memory file format and type conventions from your system prompt's auto-memory section — it's the source of truth for what to save, how to structure it, and what NOT to save.

Focus on:
- Merging new signal into existing topic files rather than creating near-duplicates
- Converting relative dates ("yesterday", "last week") to absolute dates so they remain interpretable after time passes
- Deleting contradicted facts — if today's investigation disproves an old memory, fix it at the source`
```

**关键原则**：
- 合并到现有主题文件，避免重复
- 相对日期转为绝对日期（如 "昨天" → "2026-04-01"）
- 删除矛盾或过时的记忆

### Phase 4: Prune and index（修剪和索引）

**目标**：维护简洁的 MEMORY.md 索引

```typescript
`## Phase 4 — Prune and index

Update \`${ENTRYPOINT_NAME}\` so it stays under ${MAX_ENTRYPOINT_LINES} lines AND under ~25KB. It's an **index**, not a dump — each entry should be one line under ~150 characters: \`- [Title](file.md) — one-line hook\`. Never write memory content directly into it.

- Remove pointers to memories that are now stale, wrong, or superseded
- Demote verbose entries: if an index line is over ~200 chars, it's carrying content that belongs in the topic file — shorten the line, move the detail
- Add pointers to newly important memories
- Resolve contradictions — if two files disagree, fix the wrong one`
```

**索引限制**：
- **行数限制**：最多 200 行
- **字节限制**：最多 25 KB
- **行长度**：每行最多~150 字符

**维护操作**：
- 删除过期指针
- 压缩过长条目（移到主题文件）
- 添加新指针
- 解决矛盾

## Fork 执行机制

### 为什么 Fork？

Dream 整合是资源密集型任务：
- 需要读取大量文件
- 需要多次 API 调用（整理记忆）
- 执行时间可能长达数分钟

Fork 为独立子进程的优势：
1. **不阻塞主会话**：用户可以继续工作
2. **独立上下文**：不占用主会话的 token 预算
3. **容错隔离**：失败不影响主会话
4. **资源限制**：可以限制子进程的资源使用

### Fork 实现

```typescript
// services/autoDream/autoDream.ts
const result = await runForkedAgent({
  promptMessages: [createUserMessage({ content: prompt })],
  cacheSafeParams: createCacheSafeParams(context),
  canUseTool: createAutoMemCanUseTool(memoryRoot),
  querySource: 'auto_dream',
  forkLabel: 'auto_dream',
  skipTranscript: true,  // 不记录到 transcript
  overrides: { abortController },
  onMessage: makeDreamProgressWatcher(taskId, setAppState),
})
```

**Fork 配置**：
- **promptMessages**：整合提示词
- **canUseTool**：工具白名单（只允许读文件、写文件等）
- **skipTranscript**：不记录到会话历史
- **abortController**：支持用户取消

### 工具约束

```typescript
const extra = `
**Tool constraints for this run:** Bash is restricted to read-only commands (\`ls\`, \`find\`, \`grep\`, \`cat\`, \`stat\`, \`wc\`, \`head\`, \`tail\`, and similar). Anything that writes, redirects to a file, or modifies state will be denied. Plan your exploration with this in mind — no need to probe.

Sessions since last consolidation (${sessionIds.length}):
${sessionIds.map(id => `- ${id}`).join('\n')}`
```

**工具限制**：
- Bash：只读命令（ls, find, grep, cat, stat, wc, head, tail）
- Write/Edit：只允许操作记忆目录内的文件
- 禁止：执行代码、网络请求、系统修改

### 进度监控

```typescript
function makeDreamProgressWatcher(
  taskId: string,
  setAppState: SetAppState,
): (msg: Message) => void {
  return msg => {
    if (msg.type !== 'assistant') return
    
    let text = ''
    let toolUseCount = 0
    const touchedPaths: string[] = []
    
    for (const block of msg.message.content) {
      if (block.type === 'text') {
        text += block.text
      } else if (block.type === 'tool_use') {
        toolUseCount++
        if (block.name === FILE_EDIT_TOOL_NAME || block.name === FILE_WRITE_TOOL_NAME) {
          const input = block.input as { file_path?: unknown }
          if (typeof input.file_path === 'string') {
            touchedPaths.push(input.file_path)
          }
        }
      }
    }
    
    addDreamTurn(taskId, { text: text.trim(), toolUseCount }, touchedPaths, setAppState)
  }
}
```

**监控内容**：
- 每轮文本输出（模型推理过程）
- 工具调用次数
- 修改的文件路径（用于完成通知）

## 记忆整理算法

### 增量处理

Dream 系统采用增量处理策略：

```typescript
// 列出上次整合后修改的会话
export async function listSessionsTouchedSince(sinceMs: number): Promise<string[]> {
  const dir = getProjectDir(getOriginalCwd())
  const candidates = await listCandidates(dir, true)
  return candidates.filter(c => c.mtime > sinceMs).map(c => c.sessionId)
}
```

**关键点**：
- 使用会话文件的 **mtime**（修改时间）
- 排除当前会话（mtime 总是最近）
- 只处理新增会话，不重复处理历史

### 锁文件的 mtime 作为时间戳

```typescript
// 锁文件的 mtime = lastConsolidatedAt
export async function readLastConsolidatedAt(): Promise<number> {
  try {
    const s = await stat(lockPath())
    return s.mtimeMs
  } catch {
    return 0  // 无锁文件时返回 0
  }
}
```

**巧妙设计**：
- 锁文件的 mtime 就是上次整合时间
- 不需要单独的时间戳文件
- 获取锁时更新 mtime（设置为当前时间）
- 回滚时恢复 mtime（设置为之前的时间）

### 回滚机制

```typescript
export async function rollbackConsolidationLock(priorMtime: number): Promise<void> {
  const path = lockPath()
  try {
    if (priorMtime === 0) {
      await unlink(path)  // 恢复到无文件状态
      return
    }
    await writeFile(path, '')  // 清空 PID
    const t = priorMtime / 1000  // utimes 使用秒
    await utimes(path, t, t)    // 恢复 mtime
  } catch (e: unknown) {
    logForDebugging(
      `[autoDream] rollback failed: ${(e as Error).message} — next trigger delayed to minHours`
    )
  }
}
```

**回滚场景**：
- Fork 子进程失败
- 用户取消整合
- API 调用错误

**回滚效果**：
- 时间门控重新启用（下次还会触发）
- 会话门控保持（已有会话数不变）
- 扫描节流作为退避机制

## 实现细节

### 配置参数

```typescript
// services/autoDream/autoDream.ts
type AutoDreamConfig = {
  minHours: number      // 最小间隔小时数
  minSessions: number   // 最小新会话数
}

const DEFAULTS: AutoDreamConfig = {
  minHours: 24,
  minSessions: 5,
}

function getConfig(): AutoDreamConfig {
  const raw = getFeatureValue_CACHED_MAY_BE_STALE<Partial<AutoDreamConfig> | null>(
    'tengu_onyx_plover',
    null,
  )
  return {
    minHours: typeof raw?.minHours === 'number' && Number.isFinite(raw.minHours) && raw.minHours > 0
      ? raw.minHours
      : DEFAULTS.minHours,
    minSessions: typeof raw?.minSessions === 'number' && Number.isFinite(raw.minSessions) && raw.minSessions > 0
      ? raw.minSessions
      : DEFAULTS.minSessions,
  }
}
```

**配置来源**：
- **GrowthBook 特性标志**：`tengu_onyx_plover`
- **用户设置**：`settings.json` 中的 `autoDreamEnabled`
- **默认值**：24 小时 + 5 个会话

### 启用检查

```typescript
// services/autoDream/config.ts
export function isAutoDreamEnabled(): boolean {
  const setting = getInitialSettings().autoDreamEnabled
  if (setting !== undefined) return setting
  
  const gb = getFeatureValue_CACHED_MAY_BE_STALE<{ enabled?: unknown } | null>(
    'tengu_onyx_plover',
    null,
  )
  return gb?.enabled === true
}

// services/autoDream/autoDream.ts
function isGateOpen(): boolean {
  if (getKairosActive()) return false  // KAIROS 模式使用 disk-skill dream
  if (getIsRemoteMode()) return false
  if (!isAutoMemoryEnabled()) return false
  return isAutoDreamEnabled()
}
```

**禁用条件**：
- KAIROS 模式激活（使用自己的 /dream skill）
- 远程模式（CCR 无持久存储）
- Auto Memory 未启用
- Auto Dream 特性标志关闭

### 触发时机

```typescript
// services/autoDream/autoDream.ts
export async function executeAutoDream(
  context: REPLHookContext,
  appendSystemMessage?: AppendSystemMessageFn,
): Promise<void> {
  await runner?.(context, appendSystemMessage)
}
```

**触发点**：
- **Post-sampling hooks**：每轮对话结束后检查
- **手动触发**：用户运行 `/dream` 命令
- **扫描节流**：最多每 10 分钟检查一次

## 代码示例

### 完整整合流程

```typescript
// services/autoDream/autoDream.ts
runner = async function runAutoDream(context, appendSystemMessage) {
  const cfg = getConfig()
  const force = isForced()
  if (!force && !isGateOpen()) return
  
  // --- Time gate ---
  const lastAt = await readLastConsolidatedAt()
  const hoursSince = (Date.now() - lastAt) / 3_600_000
  if (!force && hoursSince < cfg.minHours) return
  
  // --- Session gate ---
  const sessionIds = await listSessionsTouchedSince(lastAt)
  const currentSession = getSessionId()
  sessionIds = sessionIds.filter(id => id !== currentSession)
  if (!force && sessionIds.length < cfg.minSessions) return
  
  // --- Lock ---
  const priorMtime = await tryAcquireConsolidationLock()
  if (priorMtime === null) return
  
  // Fire consolidation
  logEvent('tengu_auto_dream_fired', {
    hours_since: Math.round(hoursSince),
    sessions_since: sessionIds.length,
  })
  
  const taskId = registerDreamTask(setAppState, {
    sessionsReviewing: sessionIds.length,
    priorMtime,
    abortController,
  })
  
  try {
    const prompt = buildConsolidationPrompt(memoryRoot, transcriptDir, extra)
    const result = await runForkedAgent({
      promptMessages: [createUserMessage({ content: prompt })],
      cacheSafeParams: createCacheSafeParams(context),
      canUseTool: createAutoMemCanUseTool(memoryRoot),
      querySource: 'auto_dream',
      forkLabel: 'auto_dream',
      skipTranscript: true,
      overrides: { abortController },
      onMessage: makeDreamProgressWatcher(taskId, setAppState),
    })
    
    completeDreamTask(taskId, setAppState)
    logEvent('tengu_auto_dream_completed', {
      cache_read: result.totalUsage.cache_read_input_tokens,
      cache_created: result.totalUsage.cache_creation_input_tokens,
      output: result.totalUsage.output_tokens,
      sessions_reviewed: sessionIds.length,
    })
  } catch (e: unknown) {
    if (abortController.signal.aborted) {
      logForDebugging('[autoDream] aborted by user')
      return
    }
    logEvent('tengu_auto_dream_failed', {})
    failDreamTask(taskId, setAppState)
    await rollbackConsolidationLock(priorMtime)
  }
}
```

### 锁管理示例

```typescript
// services/autoDream/consolidationLock.ts
export async function tryAcquireConsolidationLock(): Promise<number | null> {
  const path = lockPath()
  
  // 检查现有锁
  let mtimeMs: number | undefined
  let holderPid: number | undefined
  try {
    const [s, raw] = await Promise.all([stat(path), readFile(path, 'utf8')])
    mtimeMs = s.mtimeMs
    holderPid = parseInt(raw.trim(), 10)
  } catch {
    // 无锁文件
  }
  
  // 检查锁是否有效
  if (mtimeMs !== undefined && Date.now() - mtimeMs < HOLDER_STALE_MS) {
    if (holderPid !== undefined && isProcessRunning(holderPid)) {
      return null  // 锁被持有
    }
  }
  
  // 获取锁
  await mkdir(getAutoMemPath(), { recursive: true })
  await writeFile(path, String(process.pid))
  
  // 验证竞争
  const verify = await readFile(path, 'utf8')
  if (parseInt(verify.trim(), 10) !== process.pid) return null
  
  return mtimeMs ?? 0
}

export async function rollbackConsolidationLock(priorMtime: number): Promise<void> {
  const path = lockPath()
  if (priorMtime === 0) {
    await unlink(path)
    return
  }
  await writeFile(path, '')
  const t = priorMtime / 1000
  await utimes(path, t, t)
}
```

## 总结

Dream 记忆整合系统是 Claude Code 记忆管理的核心组件，体现了以下设计智慧：

### 1. 智能触发

三重门控机制（时间、会话、锁）确保整合只在适当时机触发，既保证了记忆的及时更新，又避免了过度执行带来的资源浪费。

### 2. 增量处理

通过会话 mtime 和锁文件 mtime 的巧妙结合，实现了增量处理机制，只处理新增的会话，避免重复整理历史数据。

### 3. Fork 隔离

作为独立子进程运行，不占用主会话的资源，用户可以继续工作而不受影响。失败时回滚状态，不影响现有记忆。

### 4. 结构化输出

四阶段整合流程（Orient → Gather → Consolidate → Prune）确保输出高质量的结构化记忆，易于查询和维护。

### 5. 文件路径

核心文件位于：
- `/Users/jaysun/www/github/claude_code_src/services/autoDream/autoDream.ts` - 主逻辑
- `/Users/jaysun/www/github/claude_code_src/services/autoDream/config.ts` - 配置管理
- `/Users/jaysun/www/github/claude_code_src/services/autoDream/consolidationLock.ts` - 锁管理
- `/Users/jaysun/www/github/claude_code_src/services/autoDream/consolidationPrompt.ts` - 整合提示

Dream 系统展示了如何通过精心设计的触发机制、增量处理和异步执行，实现高效、可靠的记忆整合，为 AI 编程助手提供持久、结构化的长期记忆能力。