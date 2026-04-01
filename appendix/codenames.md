# 内部代号列表

本文档列出 Claude Code 源码中的内部代号（Codenames），解释其神话来源和实际作用。

## 概述

Claude Code 项目使用希腊神话中的角色作为内部代号，代表不同的系统模块和功能。这种命名方式提供了独特的标识系统，便于区分不同的组件和功能。

## 代号总览表

| 代号 | 神话来源 | 实际作用 | 主要代码位置 |
|------|---------|---------|-------------|
| **Sisyphus** | 推石上山者 | 执行循环/任务执行器 | `tasks/`, 工具调用 |
| **Prometheus** | 预知者 | 计划制定/任务规划 | `commands/plan/`, `ultraplan.tsx` |
| **Oracle** | 神谕者 | 查询引擎/决策 | `QueryEngine.ts`, 搜索工具 |
| **Metis** | 智慧女神 | 搜索/查找系统 | 工具（Grep、Glob） |
| **Hephaestus** | 工匠之神 | 代码生成/构建 | `skills/`, 工具定义 |
| **Momus** | 批评之神 | Review/审查模式 | `commands/review.ts` |
| **Kairos** | 时机之神 | Assistant 模式 | `assistant/`, `proactive/` |
| **Dream** | 梦境 | Memory consolidation | `services/autoDream/`, `memdir/` |
| **Tengu** | 日本妖怪 | GrowthBook 实验 | `tengu_*` 配置参数 |
| **Ralph** | - | Ralph 循环 | `/ralph-loop` 命令 |

## 详细代号说明

### Sisyphus（西西弗斯）

**神话来源**：希腊神话中受罚永无止境推石上山的人物。

**实际作用**：
- 任务执行循环的核心标识
- 代表持续执行的工作循环
- 用于标识执行器 Agent 类型

**代码位置**：
```typescript
// 执行循环和任务处理
// 任务执行、工具调用的持续循环
```

**相关引用**：
- `Sisyphus-Junior` - 执行器 Agent 的角色标识
- 任务执行循环的命名

---

### Prometheus（普罗米修斯）

**神话来源**：希腊神话中的预知者，为人类带来火种。

**实际作用**：
- 计划制定系统
- 任务规划模块
- Ultraplan 命令

**代码位置**：
```typescript
// commands/plan/index.ts
// commands/ultraplan.tsx
```

**相关引用**：
- `/plan` - 进入计划模式
- `/ultraplan` - Ultraplan 模式
- Prometheus plan 概念

---

### Oracle（神谕者）

**神话来源**：Delphi 的神谕者，预言和智慧的来源。

**实际作用**：
- 查询引擎核心
- 决策系统
- 搜索和查询功能

**代码位置**：
```typescript
// QueryEngine.ts
// 搜索工具
```

**相关引用**：
- `Oracle` Agent 类型
- 查询处理

---

### Metis（墨提斯）

**神话来源**：希腊智慧女神，宙斯的第一任妻子。

**实际作用**：
- 搜索系统标识
- 查找和索引功能
- Grep/Glob 工具关联

**代码位置**：
```typescript
// GrepTool/GrepTool.ts
// GlobTool/GlobTool.ts
// 搜索相关工具
```

**相关引用**：
- `Metis` Agent 类型
- 搜索和查找功能

---

### Hephaestus（赫菲斯托斯）

**神话来源**：希腊工匠之神，锻造和制造。

**实际作用**：
- 代码生成功能
- Skills 系统构建
- 工具定义模式

**代码位置**：
```typescript
// skills/bundled/
// 工具定义和构建
```

**相关引用**：
- `Hephaestus` Agent 类型
- 构建和生成功能

---

### Momus（莫莫斯）

**神话来源**：希腊批评之神，嘲笑和讽刺。

**实际作用**：
- Review/审查模式
- 代码审查功能
- Security review

**代码位置**：
```typescript
// commands/review.ts
// commands/security-review.ts
```

**相关引用**：
- Review 模式
- 代码审查功能

---

### Kairos（卡伊洛斯）

**神话来源**：希腊时机之神，代表正确的时机和关键时刻。

**实际作用**：
- Assistant 模式核心标识
- Proactive 功能
- 自动化助手

**代码位置**：
```typescript
// assistant/
// proactive/
// feature('KAIROS') 特性标志
```

**相关引用**：
- `feature('KAIROS')` - 特性标志
- `getKairosActive()` - 激活状态检查
- `assistant/` 目录
- `/dream` Skill (KAIROS gated)

**关键代码**：
```typescript
// 检查 Kairos 激活状态
import { getKairosActive } from '../../bootstrap/state.js'

if (feature('KAIROS') && getKairosActive()) {
  // Kairos 特定代码
}

// Assistant 模式
const proactiveModule = feature('PROACTIVE') || feature('KAIROS')
  ? require('../../proactive/index.js')
  : null
```

---

### Dream（梦境）

**神话来源**：希腊梦神 Morpheus 的概念延伸。

**实际作用**：
- Memory consolidation（记忆整合）
- 后台记忆处理
- Session 会话压缩和整合

**代码位置**：
```typescript
// services/autoDream/autoDream.ts
// memdir/
// tasks/DreamTask/DreamTask.ts
```

**相关引用**：
- `autoDream` 服务
- `DreamTask` 任务类型
- `feature('KAIROS_DREAM')` 特性标志
- `/dream` Skill

**关键代码**：
```typescript
// services/autoDream/autoDream.ts
// Background memory consolidation. Fires the /dream prompt as a forked
// subagent when time-gate passes AND enough sessions have accumulated.

// Gate order (cheapest first):
//   1. Time: hours since lastConsolidatedAt >= minHours
//   2. Sessions: transcript count >= minSessions
//   3. Lock: no other process mid-consolidation
```

---

### Tengu（天狗）

**神话来源**：日本民间传说中的妖怪。

**实际作用**：
- GrowthBook 实验参数命名
- A/B 测试配置标识
- 功能开关参数

**代码位置**：
```typescript
// services/analytics/growthbook.ts
// tengu_* 配置参数
```

**相关引用**：
- `tengu_onyx_plover` - AutoDream 配置
- `tengu_auto_dream_fired` - Dream 事件
- `tengu_auto_mode_config` - Auto mode 配置
- `tengu_tool_pear` - Tool 配置
- `tengu_amber_json_tools` - JSON tools
- `tengu_slate_prism` - Connector text
- `tengu_auto_background_agents` - Auto background

**关键代码**：
```typescript
// utils/betas.ts
const config = getFeatureValue_CACHED_MAY_BE_STALE<{
  allowModels?: string[]
}>('tengu_auto_mode_config', {})
```

---

### Ralph

**神话来源**：内部命名（非神话）。

**实际作用**：
- Ralph 循环机制
- 自引用开发循环

**代码位置**：
```typescript
// /ralph-loop 命令
```

**相关引用**：
- `/ralph-loop` - 启动 Ralph 循环
- `/cancel-ralph` - 取消 Ralph 循环

---

## Agent 类型对应表

| Agent 类型 | 对应代号 | 用途 |
|-----------|---------|------|
| `explore` | Metis/Oracle | 探索和搜索 |
| `librarian` | Metis | 文档查找 |
| `oracle` | Oracle | 查询和决策 |
| `hephaestus` | Hephaestus | 构建和生成 |
| `metis` | Metis | 搜索和查找 |
| `momus` | Momus | Review 和审查 |
| `multimodal-looker` | - | 多模态分析 |

## 特性标志对应表

| 特性标志 | 对应代号/功能 | 说明 |
|---------|-------------|------|
| `KAIROS` | Kairos | Assistant 模式 |
| `KAIROS_DREAM` | Dream | Dream 功能 |
| `KAIROS_CHANNELS` | - | Channels 功能 |
| `COORDINATOR_MODE` | - | Coordinator 模式 |
| `TRANSCRIPT_CLASSIFIER` | - | Transcript 分类器 |
| `VOICE_MODE` | - | Voice 模式 |
| `AGENT_TRIGGERS` | Sisyphus | Agent triggers |
| `PROACTIVE` | Kairos | Proactive 功能 |

## 总结

1. **代号源自希腊神话**，提供独特的命名系统
2. **Kairos 是核心代号**，代表 Assistant 模式
3. **Sisyphus 代表执行循环**，持续任务处理
4. **Dream 代表 Memory consolidation**，记忆整合
5. **Tengu 是实验参数前缀**，用于 GrowthBook 配置
6. **代号与 Agent 类型对应**，便于识别功能模块