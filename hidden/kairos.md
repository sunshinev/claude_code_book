# KAIROS 常驻助手模式

## 功能概述

KAIROS 是 Claude Code 中的常驻助手模式，专为长期运行的编程会话设计。与传统的短期交互模式不同，KAIROS 模式下的会话是"永久性"的，通过独特的日志式记忆系统（Daily Log）和夜间整合机制，实现跨天、跨周甚至跨月的连续工作。

核心特点：
- **长期会话**：会话不因终端关闭而结束，支持持续数天甚至数周的工作流
- **日志式记忆**：每日新增记忆追加到日期日志文件，而非维护单一索引
- **夜间整合**：通过 /dream skill 定期整理日志，提炼为结构化记忆
- **会话历史**：支持浏览和恢复历史会话上下文

## 目录

- [功能概述](#功能概述)
- [设计原理](#设计原理)
- [Daily Log 记忆模式](#daily-log-记忆模式)
- [夜间整合机制](#夜间整合机制)
- [长期记忆系统](#长期记忆系统)
- [启动流程](#启动流程)
- [实现细节](#实现细节)
- [代码示例](#代码示例)
- [总结](#总结)

## 设计原理

### 核心理念

KAIROS 模式的设计基于以下洞察：

1. **连续性优于碎片化**：编程工作往往是连续的、多日的，频繁启动新会话会丢失上下文
2. **追加优于重写**：记录新信息时，追加到日志比修改结构化索引更自然、更安全
3. **异步整合优于同步维护**：让后台进程在夜间整理记忆，避免打断白天的工作流

### 与传统记忆系统的对比

| 特性 | 传统 Auto Memory | KAIROS 模式 |
|------|-----------------|------------|
| **记忆写入** | 维护 MEMORY.md 索引 + 主题文件 | 追加到 Daily Log（YYYY-MM-DD.md） |
| **记忆结构** | 结构化、分类清晰 | 时间序列、流水账式 |
| **整合方式** | 实时更新索引 | 夜间 /dream 批量整理 |
| **会话生命周期** | 短期（单次终端会话） | 长期（多日、跨终端） |
| **适用场景** | 临时任务、快速问答 | 长期项目、持续开发 |

### 系统架构

```
KAIROS 工作流程：
┌─────────────────┐
│  白天工作        │
│  ↓ 追加到日志   │
│  YYYY-MM-DD.md  │
└─────────────────┘
        ↓ 夜间触发
┌─────────────────┐
│  /dream 整合     │
│  ↓ 提炼主题      │
│  MEMORY.md      │
│  topic-*.md     │
└─────────────────┘
        ↓ 次日加载
┌─────────────────┐
│  新会话启动      │
│  ↓ 读取 MEMORY.md│
│  恢复上下文      │
└─────────────────┘
```

## Daily Log 记忆模式

### 文件结构

Daily Log 文件按照年/月组织，具体路径模式：

```
<autoMemPath>/logs/YYYY/MM/YYYY-MM-DD.md
```

**示例**：
```
~/.claude/projects/my-project/memory/logs/2026/04/2026-04-01.md
~/.claude/projects/my-project/memory/logs/2026/04/2026-04-02.md
~/.claude/projects/my-project/memory/logs/2026/04/2026-04-03.md
```

### 写入方式

```typescript
// memdir/paths.ts
export function getAutoMemDailyLogPath(date: Date = new Date()): string {
  const yyyy = date.getFullYear().toString()
  const mm = (date.getMonth() + 1).toString().padStart(2, '0')
  const dd = date.getDate().toString().padStart(2, '0')
  return join(getAutoMemPath(), 'logs', yyyy, mm, `${yyyy}-${mm}-${dd}.md`)
}
```

**关键特性**：
1. **追加模式**：新的记忆条目追加到文件末尾，不重写历史
2. **时间戳标记**：每个条目包含时间戳，便于追踪和回溯
3. **自动创建**：首次写入时自动创建文件和父目录
4. **跨日切换**：午夜日期变更时，自动切换到新日期的日志文件

### 记录内容

Daily Log 记录以下类型的信息：

```markdown
# 2026-04-01

## 09:15 - 项目初始化
- 用户偏好：使用 bun 而非 npm 作为包管理器
- 项目目标：构建一个 REST API，使用 Express + TypeScript

## 10:30 - 架构决策
- 采用分层架构：Controller → Service → Repository
- 数据库选择：PostgreSQL（用户已有实例在 localhost:5432）

## 14:22 - 用户纠正
- 用户明确表示不喜欢 diff 摘要，希望看到完整的代码变更
- 以后直接展示完整 diff，不做精简

## 16:45 - 外部系统
- CI/CD 流程：使用 GitHub Actions，配置文件在 .github/workflows/
- 监控仪表盘：https://grafana.company.com/d/my-project

## 18:00 - 待办事项
- 明天需要完成：用户认证模块、错误处理中间件
- 技术债务：考虑将日志系统从 console.log 迁移到 winston
```

### 提示词示例

```typescript
// memdir/memdir.ts
function buildAssistantDailyLogPrompt(skipIndex = false): string {
  const memoryDir = getAutoMemPath()
  const logPathPattern = join(memoryDir, 'logs', 'YYYY', 'MM', 'YYYY-MM-DD.md')
  
  const lines: string[] = [
    '# auto memory',
    '',
    `You have a persistent, file-based memory system found at: \`${memoryDir}\``,
    '',
    "This session is long-lived. As you work, record anything worth remembering by **appending** to today's daily log file:",
    '',
    `\`${logPathPattern}\``,
    '',
    "Substitute today's date (from `currentDate` in your context) for `YYYY-MM-DD`. When the date rolls over mid-session, start appending to the new day's file.",
    '',
    'Write each entry as a short timestamped bullet. Create the file (and parent directories) on first write if it does not exist. Do not rewrite or reorganize the log — it is append-only. A separate nightly process distills these logs into `MEMORY.md` and topic files.',
    '',
    '## What to log',
    '- User corrections and preferences ("use bun, not npm"; "stop summarizing diffs")',
    '- Facts about the user, their role, or their goals',
    '- Project context that is not derivable from the code (deadlines, incidents, decisions and their rationale)',
    '- Pointers to external systems (dashboards, Linear projects, Slack channels)',
    '- Anything the user explicitly asks you to remember',
    '',
    ...WHAT_NOT_TO_SAVE_SECTION,
    '',
    `## ${ENTRYPOINT_NAME}`,
    `\`${ENTRYPOINT_NAME}\` is the distilled index (maintained nightly from your logs) and is loaded into your context automatically. Read it for orientation, but do not edit it directly — record new information in today's log instead.`,
  ]
  
  return lines.join('\n')
}
```

## 夜间整合机制

### 整合流程

KAIROS 模式通过 /dream skill 在夜间（或定期）执行以下整合流程：

```
Phase 1: Orient（定位）
  ├─ ls memory 目录
  ├─ 读取 MEMORY.md
  └─ 浏览现有主题文件

Phase 2: Gather recent signal（收集信号）
  ├─ 读取 logs/YYYY/MM/YYYY-MM-DD.md
  ├─ 检查现有记忆的过时信息
  └─ 搜索 transcript（如需要）

Phase 3: Consolidate（整合）
  ├─ 创建/更新主题文件
  ├─ 合并重复记忆
  └─ 删除矛盾或过时信息

Phase 4: Prune and index（修剪和索引）
  ├─ 更新 MEMORY.md（限制200行、25KB）
  ├─ 删除过期指针
  └─ 添加新指针
```

### 整合提示词

```typescript
// services/autoDream/consolidationPrompt.ts
export function buildConsolidationPrompt(
  memoryRoot: string,
  transcriptDir: string,
  extra: string,
): string {
  return `# Dream: Memory Consolidation

You are performing a dream — a reflective pass over your memory files. Synthesize what you've learned recently into durable, well-organized memories so that future sessions can orient quickly.

Memory directory: \`${memoryRoot}\`
${DIR_EXISTS_GUIDANCE}

Session transcripts: \`${transcriptDir}\` (large JSONL files — grep narrowly, don't read whole files)

---

## Phase 1 — Orient

- \`ls\` the memory directory to see what already exists
- Read \`${ENTRYPOINT_NAME}\` to understand the current index
- Skim existing topic files so you improve them rather than creating duplicates
- If \`logs/\` or \`sessions/\` subdirectories exist (assistant-mode layout), review recent entries there

## Phase 2 — Gather recent signal

Look for new information worth persisting. Sources in rough priority order:

1. **Daily logs** (\`logs/YYYY/MM/YYYY-MM-DD.md\`) if present — these are the append-only stream
2. **Existing memories that drifted** — facts that contradict something you see in the codebase now
3. **Transcript search** — if you need specific context (e.g., "what was the error message from yesterday's build failure?"), grep the JSONL transcripts for narrow terms:
   \`grep -rn "<narrow term>" ${transcriptDir}/ --include="*.jsonl" | tail -50\`

Don't exhaustively read transcripts. Look only for things you already suspect matter.

## Phase 3 — Consolidate

For each thing worth remembering, write or update a memory file at the top level of the memory directory. Use the memory file format and type conventions from your system prompt's auto-memory section — it's the source of truth for what to save, how to structure it, and what NOT to save.

Focus on:
- Merging new signal into existing topic files rather than creating near-duplicates
- Converting relative dates ("yesterday", "last week") to absolute dates so they remain interpretable after time passes
- Deleting contradicted facts — if today's investigation disproves an old memory, fix it at the source

## Phase 4 — Prune and index

Update \`${ENTRYPOINT_NAME}\` so it stays under ${MAX_ENTRYPOINT_LINES} lines AND under ~25KB. It's an **index**, not a dump — each entry should be one line under ~150 characters: \`- [Title](file.md) — one-line hook\`. Never write memory content directly into it.

- Remove pointers to memories that are now stale, wrong, or superseded
- Demote verbose entries: if an index line is over ~200 chars, it's carrying content that belongs in the topic file — shorten the line, move the detail
- Add pointers to newly important memories
- Resolve contradictions — if two files disagree, fix the wrong one

---

Return a brief summary of what you consolidated, updated, or pruned. If nothing changed (memories are already tight), say so.${extra ? `\n\n## Additional context\n\n${extra}` : ''}`
}
```

### 与 Auto Dream 的协作

KAIROS 模式的夜间整合与系统的 Auto Dream 机制协同工作：

```typescript
// services/autoDream/autoDream.ts
function isGateOpen(): boolean {
  if (getKairosActive()) return false // KAIROS 模式使用 disk-skill dream
  if (getIsRemoteMode()) return false
  if (!isAutoMemoryEnabled()) return false
  return isAutoDreamEnabled()
}
```

**关键点**：KAIROS 模式下，Auto Dream 会被禁用，因为 KAIROS 有自己的 /dream skill 机制。

## 长期记忆系统

### 记忆类型

KAIROS 模式支持四种记忆类型（与 Auto Memory 一致）：

| 类型 | 描述 | 示例文件名 |
|------|------|-----------|
| **User** | 用户偏好、角色、工作习惯 | `user_preferences.md` |
| **Feedback** | 用户纠正、改进建议 | `feedback_testing.md` |
| **Project** | 项目特定的架构决策、技术栈 | `project_architecture.md` |
| **Reference** | 指向外部系统的链接、文档 | `reference_dashboards.md` |

### 不应保存的内容

以下内容**不应**保存到记忆：

1. **可从代码推导的信息**：代码模式、架构（直接阅读代码即可）
2. **Git 历史**：提交历史、分支结构（git log 可查）
3. **临时任务**：当前会话的待办事项（用 Plan 或 Tasks）
4. **敏感信息**：密码、密钥、认证令牌

### 记忆加载流程

```typescript
// memdir/memdir.ts
export async function loadMemoryPrompt(): Promise<string | null> {
  const autoEnabled = isAutoMemoryEnabled()
  
  const skipIndex = getFeatureValue_CACHED_MAY_BE_STALE('tengu_moth_copse', false)
  
  // KAIROS daily-log mode takes precedence
  if (feature('KAIROS') && autoEnabled && getKairosActive()) {
    logMemoryDirCounts(getAutoMemPath(), {
      memory_type: 'auto' as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS,
    })
    return buildAssistantDailyLogPrompt(skipIndex)
  }
  
  // ... 其他分支（TEAMMEM、Auto Memory 等）
}
```

## 启动流程

### KAIROS 模式激活

```typescript
// bootstrap/state.ts
export function getKairosActive(): boolean {
  return STATE.kairosActive
}

export function setKairosActive(value: boolean): void {
  STATE.kairosActive = value
}
```

**激活条件**：
1. 编译时特性标志：`feature('KAIROS')` 为 true
2. 运行时状态：`getKairosActive()` 返回 true
3. Auto Memory 已启用：`isAutoMemoryEnabled()` 返回 true

### 会话恢复流程

```
启动时：
1. 检测 KAIROS 模式激活
2. 加载 MEMORY.md 到上下文
3. 读取最近的 Daily Log（可选）
4. 恢复工作状态

运行中：
1. 用户交互 → 追加到当前日期的 Daily Log
2. 日期变更 → 自动切换到新日期日志
3. 用户请求 → 查询 MEMORY.md 或主题文件

结束/休眠：
1. 触发 /dream 整理（用户手动或定时）
2. 更新 MEMORY.md 和主题文件
3. 保存会话状态
```

### 日期变更处理

KAIROS 模式通过 `date_change` 附件检测午夜日期变更：

```typescript
// memdir/memdir.ts
// 这个提示词被 systemPromptSection('memory', ...) 缓存
// 不会在日期变更时失效
// 模型通过 date_change 附件（在尾部追加）获取当前日期
// 而不是通过 user-context message（后者保持陈旧以保留提示缓存前缀）
```

**关键机制**：
- 提示词描述路径模式（`logs/YYYY/MM/YYYY-MM-DD.md`），而非具体路径
- 当前日期从 `date_change` 附件动态获取
- 午夜时自动开始写入新日期的日志文件

## 实现细节

### 文件路径计算

```typescript
// memdir/paths.ts
export function getAutoMemDailyLogPath(date: Date = new Date()): string {
  const yyyy = date.getFullYear().toString()
  const mm = (date.getMonth() + 1).toString().padStart(2, '0')
  const dd = date.getDate().toString().padStart(2, '0')
  return join(getAutoMemPath(), 'logs', yyyy, mm, `${yyyy}-${mm}-${dd}.md`)
}
```

### 会话历史管理

```typescript
// assistant/sessionHistory.ts
export async function createHistoryAuthCtx(
  sessionId: string,
): Promise<HistoryAuthCtx> {
  const { accessToken, orgUUID } = await prepareApiRequest()
  return {
    baseUrl: `${getOauthConfig().BASE_API_URL}/v1/sessions/${sessionId}/events`,
    headers: {
      ...getOAuthHeaders(accessToken),
      'anthropic-beta': 'ccr-byoc-2025-07-29',
      'x-organization-uuid': orgUUID,
    },
  }
}

export async function fetchLatestEvents(
  ctx: HistoryAuthCtx,
  limit = HISTORY_PAGE_SIZE,
): Promise<HistoryPage | null> {
  return fetchPage(ctx, { limit, anchor_to_latest: true }, 'fetchLatestEvents')
}

export async function fetchOlderEvents(
  ctx: HistoryAuthCtx,
  beforeId: string,
  limit = HISTORY_PAGE_SIZE,
): Promise<HistoryPage | null> {
  return fetchPage(ctx, { limit, before_id: beforeId }, 'fetchOlderEvents')
}
```

### 记忆目录结构

```
~/.claude/projects/<project-slug>/memory/
├── MEMORY.md                    # 整合后的索引（由 /dream 维护）
├── user_preferences.md          # 主题文件
├── project_architecture.md      # 主题文件
├── feedback_testing.md          # 主题文件
├── reference_dashboards.md      # 主题文件
└── logs/                        # Daily Log 目录
    ├── 2026/
    │   ├── 03/
    │   │   ├── 2026-03-31.md
    │   ├── 04/
    │   │   ├── 2026-04-01.md
    │   │   ├── 2026-04-02.md
    │   │   ├── 2026-04-03.md
    │   ├── 05/
    │   │   ├── 2026-05-01.md
```

## 代码示例

### Daily Log 写入示例

```typescript
// 模型在 KAIROS 模式下的行为
async function recordMemory(content: string): Promise<void> {
  const logPath = getAutoMemDailyLogPath() // 获取今天的日志路径
  const timestamp = new Date().toLocaleTimeString('en-US', { hour12: false })
  const entry = `\n## ${timestamp} - ${content}\n`
  
  // 追加到日志文件（不重写历史）
  await fs.appendFile(logPath, entry)
}
```

### 夜间整合示例

```typescript
// services/autoDream/autoDream.ts
async function runConsolidation(memoryRoot: string, transcriptDir: string): Promise<void> {
  // Phase 1: 定位
  const existingFiles = await fs.readdir(memoryRoot)
  const memoryMd = await fs.readFile(join(memoryRoot, 'MEMORY.md'), 'utf-8')
  
  // Phase 2: 收集信号
  const logFiles = await findRecentLogs(memoryRoot)
  const recentLogs = await Promise.all(
    logFiles.map(f => fs.readFile(f, 'utf-8'))
  )
  
  // Phase 3: 整合
  const memories = extractMemories(recentLogs)
  await updateTopicFiles(memoryRoot, memories)
  
  // Phase 4: 修剪和索引
  const index = buildIndex(existingFiles, memories)
  await fs.writeFile(join(memoryRoot, 'MEMORY.md'), index)
}
```

### 会话恢复示例

```typescript
// 启动时加载记忆
async function loadSession(): Promise<void> {
  const memoryPrompt = await loadMemoryPrompt()
  if (memoryPrompt) {
    // 注入到系统提示
    systemPrompt.addSection('memory', memoryPrompt)
  }
  
  // 可选：加载最近的 Daily Log
  const recentLogs = await loadRecentDailyLogs(3) // 最近3 天
  if (recentLogs.length > 0) {
    systemPrompt.addSection('recent_logs', recentLogs.join('\n\n'))
  }
}
```

## 总结

KAIROS 常驻助手模式是 Claude Code 为长期编程工作设计的创新功能，体现了以下设计智慧：

### 1. 连续性优先

通过长期会话和日志式记忆，避免了传统短期会话的上下文丢失问题，支持跨天、跨周的连续工作流。

### 2. 追加式记录

Daily Log 采用追加模式，避免修改历史记录，既保证了记录的完整性，又降低了写入成本。

### 3. 异步整合

通过夜间 /dream skill 整理记忆，将繁重的组织工作放到后台，不打断白天的工作流。

### 4. 结构与时间并存

Daily Log 提供时间序列记录，MEMORY.md 提供结构化索引，两者互补，满足不同场景的查询需求。

### 5. 文件路径

核心文件位于：
- `/Users/jaysun/www/github/claude_code_src/assistant/sessionHistory.ts` - 会话历史管理
- `/Users/jaysun/www/github/claude_code_src/memdir/memdir.ts` - 记忆提示构建
- `/Users/jaysun/www/github/claude_code_src/memdir/paths.ts` - 路径计算
- `/Users/jaysun/www/github/claude_code_src/bootstrap/state.ts` - KAIROS 状态管理
- `/Users/jaysun/www/github/claude_code_src/services/autoDream/` - 夜间整合机制

KAIROS 模式展示了如何通过精心设计的记忆系统和异步整合机制，实现真正的长期 AI 助手，为用户提供连续、个性化的编程支持。