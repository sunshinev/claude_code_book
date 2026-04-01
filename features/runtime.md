# 运行时特性标志 (Runtime Feature Flags)

## 目录

- [概述](#概述)
- [机制详解](#机制详解)
  - [GrowthBook 集成](#growthbook-集成)
  - [动态配置获取](#动态配置获取)
  - [缓存与刷新机制](#缓存与刷新机制)
  - [A/B 测试支持](#ab-测试支持)
- [运行时标志列表](#运行时标志列表)
- [代码示例](#代码示例)
- [最佳实践](#最佳实践)
- [总结](#总结)

---

## 概述

Claude Code 使用 **GrowthBook** 作为运行时特性标志和动态配置系统。GrowthBook 允许在运行时动态调整功能开关，支持 A/B 测试、用户定向、灰度发布等高级功能。

### 核心特点

| 特点 | 描述 |
|------|------|
| **远程评估** | 特性值由服务器预先计算，客户端直接使用结果 |
| **动态调整** | 可在运行时更新配置，无需重新部署 |
| **用户定向** | 基于用户属性（组织、订阅类型等）进行定向 |
| **A/B 测试** | 支持实验分流和效果追踪 |
| **磁盘缓存** | 配置持久化，支持离线和快速启动 |

### 与编译时标志的对比

```typescript
// 运行时标志 - 可动态调整，两种分支都保留在产物中
if (getFeatureValue_CACHED_MAY_BE_STALE('tengu_feature', false)) {
  // A 分支
} else {
  // B 分支 - 两者都保留
}

// 编译时标志 - 编译后只保留一个分支
if (feature('KAIROS')) {
  // A 分支 - 编译后保留
} else {
  // B 分支 - 编译后被删除
}
```

---

## 机制详解

### GrowthBook 集成

#### GrowthBook 客户端初始化

```typescript
// services/analytics/growthbook.ts

import { GrowthBook } from '@growthbook/growthbook'

// 创建 GrowthBook 客户端
const client = new GrowthBook({
  apiHost: 'https://api.anthropic.com/',
  clientKey: getGrowthBookClientKey(), // 根据构建类型不同
  attributes: getUserAttributes(),     // 用户定向属性
  remoteEval: true,                    // 启用远程评估
  cacheKeyAttributes: ['id', 'organizationUUID'], // 缓存键属性
})
```

#### 用户属性 (User Attributes)

GrowthBook 使用以下属性进行用户定向：

```typescript
// services/analytics/growthbook.ts

export type GrowthBookUserAttributes = {
  id: string                 // 设备 ID
  sessionId: string          // 会话 ID
  deviceID: string           // 设备 ID（重复用于兼容性）
  platform: 'win32' | 'darwin' | 'linux'  // 操作系统平台
  apiBaseUrlHost?: string    // API 基础 URL 主机（企业代理）
  organizationUUID?: string  // 组织 UUID（OAuth）
  accountUUID?: string       // 账户 UUID（OAuth）
  userType?: string          // 用户类型（'ant' | 'user'）
  subscriptionType?: string  // 订阅类型
  rateLimitTier?: string     // 速率限制层级
  firstTokenTime?: number    // 首次使用时间
  email?: string             // 电子邮件
  appVersion?: string        // 应用版本
  github?: GitHubActionsMetadata  // GitHub Actions 元数据
}
```

### 动态配置获取

#### 主要 API

```typescript
// services/analytics/growthbook.ts

// 1. 从缓存获取（非阻塞，推荐用于启动）
export function getFeatureValue_CACHED_MAY_BE_STALE<T>(
  feature: string,
  defaultValue: T,
): T

// 2. 阻塞获取（等待初始化完成）
export async function getFeatureValue_DEPRECATED<T>(
  feature: string,
  defaultValue: T,
): Promise<T>

// 3. 动态配置获取（语义包装）
export function getDynamicConfig_CACHED_MAY_BE_STALE<T>(
  configName: string,
  defaultValue: T,
): T

// 4. 安全门检查（带重初始化等待）
export async function checkSecurityRestrictionGate(
  gate: string,
): Promise<boolean>

// 5. 缓存或阻塞获取（true 快速返回，false 阻塞）
export async function checkGate_CACHED_OR_BLOCKING(
  gate: string,
): Promise<boolean>
```

#### 缓存优先级

配置获取遵循以下优先级：

1. **环境变量覆盖** (`CLAUDE_INTERNAL_FC_OVERRIDES`)
2. **配置文件覆盖** (`growthBookOverrides`)
3. **内存缓存** (`remoteEvalFeatureValues`)
4. **磁盘缓存** (`cachedGrowthBookFeatures`)
5. **默认值**

```typescript
// 实际实现
export function getFeatureValue_CACHED_MAY_BE_STALE<T>(
  feature: string,
  defaultValue: T,
): T {
  // 1. 环境变量覆盖（内部员工测试用）
  const overrides = getEnvOverrides()
  if (overrides && feature in overrides) {
    return overrides[feature] as T
  }
  
  // 2. 配置文件覆盖（/config Gates tab）
  const configOverrides = getConfigOverrides()
  if (configOverrides && feature in configOverrides) {
    return configOverrides[feature] as T
  }
  
  // 3. 内存缓存（最新）
  if (remoteEvalFeatureValues.has(feature)) {
    return remoteEvalFeatureValues.get(feature) as T
  }
  
  // 4. 磁盘缓存（持久化）
  const cached = getGlobalConfig().cachedGrowthBookFeatures?.[feature]
  if (cached !== undefined) {
    return cached as T
  }
  
  // 5. 默认值
  return defaultValue
}
```

### 缓存与刷新机制

#### 内存缓存

```typescript
// 运行时内存缓存 - processRemoteEvalPayload() 更新
const remoteEvalFeatureValues = new Map<string, unknown>()

// 实验数据存储 - 用于 A/B 测试日志
const experimentDataByFeature = new Map<string, StoredExperimentData>()

// 已记录的实验 - 防止重复日志
const loggedExposures = new Set<string>()
```

#### 磁盘缓存

```typescript
// ~/.claude.json 文件中的缓存字段
type GlobalConfig = {
  cachedGrowthBookFeatures: Record<string, unknown>
  cachedStatsigGates: Record<string, boolean>  // 旧系统兼容
  growthBookOverrides: Record<string, unknown> // 用户手动覆盖
}

// 初始化成功后同步写入磁盘
function syncRemoteEvalToDisk(): void {
  saveGlobalConfig(current => ({
    ...current,
    cachedGrowthBookFeatures: Object.fromEntries(remoteEvalFeatureValues),
  }))
}
```

#### 定期刷新

```typescript
// services/analytics/growthbook.ts

// 刷新间隔配置
const GROWTHBOOK_REFRESH_INTERVAL_MS =
  process.env.USER_TYPE !== 'ant'
    ? 6 * 60 * 60 * 1000   // 外部用户: 6小时
    : 20 * 60 * 1000       // 内部员工: 20分钟

// 定期刷新
export function setupPeriodicGrowthBookRefresh(): void {
  refreshInterval = setInterval(() => {
    void refreshGrowthBookFeatures()
  }, GROWTHBOOK_REFRESH_INTERVAL_MS)
  
  // 不阻塞进程退出
  refreshInterval.unref?.()
}
```

#### 刷新监听器

```typescript
// 订阅配置刷新事件
export function onGrowthBookRefresh(
  listener: GrowthBookRefreshListener,
): () => void {
  // 返回取消订阅函数
  return refreshed.subscribe(() => callSafe(listener))
}

// 使用示例 - 模型切换
useEffect(() => {
  const unsubscribe = onGrowthBookRefresh(() => {
    // 配置刷新时重新计算模型
    const newModel = getFeatureValue_CACHED_MAY_BE_STALE('tengu_model_override', null)
    if (newModel !== currentModel) {
      setModel(newModel)
    }
  })
  return unsubscribe
}, [currentModel])
```

### A/B 测试支持

#### 实验分流机制

```typescript
// GrowthBook 使用 remoteEval 进行服务器端分流
const client = new GrowthBook({
  remoteEval: true,  // 服务器预先计算分流结果
})

// 实验结果存储
type StoredExperimentData = {
  experimentId: string
  variationId: number
  inExperiment?: boolean
  hashAttribute?: string
  hashValue?: string
}

// 从 payload 提取实验数据
if (f.source === 'experiment' && f.experimentResult) {
  experimentDataByFeature.set(key, {
    experimentId: exp.key,
    variationId: expResult.variationId,
  })
}
```

#### 实验日志记录

```typescript
// 记录实验曝光 - 每个会话最多一次
function logExposureForFeature(feature: string): void {
  // 防重复
  if (loggedExposures.has(feature)) return
  
  const expData = experimentDataByFeature.get(feature)
  if (expData) {
    loggedExposures.add(feature)
    logGrowthBookExperimentTo1P({
      experimentId: expData.experimentId,
      variationId: expData.variationId,
      userAttributes: getUserAttributes(),
      experimentMetadata: { feature_id: feature },
    })
  }
}
```

---

## 运行时标志列表

### 主要运行时标志 (50+)

以下是源码中发现的主要运行时特性标志：

#### 模型与能力

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_ant_model_override` | 内部员工模型覆盖 | null |
| `tengu_ultraplan_model` | Ultraplan 模型配置 | opus46 |
| `tengu_immediate_model_command` | 即时模型命令 | false |
| `tengu_fgts` | Fast Global Tool Search | false |

#### Bridge 与远程控制

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_ccr_bridge` | CCR Bridge 启用 | false |
| `tengu_bridge_repl_v2` | Bridge REPL V2 | false |
| `tengu_cobalt_harbor` | Cobalt Harbor | false |
| `tengu_ccr_mirror` | CCR Mirror | false |
| `tengu_bridge_system_init` | Bridge System Init | false |
| `tengu_copper_bridge` | Copper Bridge | false |
| `tengu_remote_backend` | 远程后端 | false |

#### Agent 与子代理

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_auto_background_agents` | 自动后台 Agent | false |
| `tengu_slim_subagent_claudemd` | Slim Subagent CLAUDE.md | true |
| `tengu_agent_list_attach` | Agent List Attachment | false |
| `tengu_amber_flint` | Amber Flint (Agent Swarms) | true |
| `tengu_amber_stoat` | Amber Stoat | true |
| `tengu_hive_evidence` | Hive Evidence | false |

#### Memory 与团队记忆

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_session_memory` | Session Memory | false |
| `tengu_herring_clock` | Herring Clock | false |
| `tengu_passport_quail` | Passport Quail | false |
| `tengu_coral_fern` | Coral Fern | false |
| `tengu_slate_thimble` | Slate Thimble | false |
| `tengu_pebble_leaf_prune` | Pebble Leaf Prune | false |

#### Compact 与压缩

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_cobalt_raccoon` | Cobalt Raccoon (Compact) | false |
| `tengu_bramble_lintel` | Bramble Lintel | 1 |

#### UI 与显示

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_willow_mode` | Willow 模式 | 'off' |
| `tengu_terminal_sidebar` | Terminal Sidebar | false |
| `tengu_terminal_panel` | Terminal Panel | false |
| `tengu_kairos_brief` | Kairos Brief 模式 | false |
| `tengu_slate_prism` | Slate Prism | true/false |
| `tengu_destructive_command_warning` | 破坏性命令警告 | false |

#### 文件与编辑

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_quartz_lantern` | Quartz Lantern (文件编辑) | false |
| `tengu_collage_kaleidoscope` | Collage Kaleidoscope | true |

#### Hooks 与集成

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_copper_panda` | Copper Panda (Skill Improvement) | false |
| `tengu_basalt_3kr` | Basalt 3kr (MCP Instructions Delta) | false |

#### Chrome 与浏览器

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_chrome_auto_enable` | Chrome 自动启用 | false |
| `tengu_lodestone_enabled` | Lodestone 启用 | false |

#### 远程 Agent

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_cobalt_lantern` | Cobalt Lantern (Remote Setup) | false |
| `tengu_surreal_dali` | Surreal Dali | false |

#### Channels 与 Harbor

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_harbor` | Harbor 启用 | false |
| `tengu_harbor_permissions` | Harbor 权限 | false |

#### 遥测与追踪

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_trace_lantern` | Trace Lantern | false |
| `enhanced_telemetry_beta` | Enhanced Telemetry | false |

#### 工具搜索

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_glacier_2xr` | Glacier 2xr (Tool Search) | false |

#### 消息与提示

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_amber_prism` | Amber Prism (Messages) | false |
| `tengu_amber_json_tools` | Amber JSON Tools | false |
| `tengu_chomp_inflection` | Chomp Inflection | false |
| `tengu_moth_copse` | Moth Copse | false |
| `tengu_marble_fox` | Marble Fox | false |

#### 认证与用户

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_attribution_header` | Attribution Header | true |
| `tengu_strap_foyer` | Strap Foyer | false |

#### 其他功能

| 标志名称 | 功能描述 | 默认值 |
|----------|----------|--------|
| `tengu_turtle_carbon` | Turtle Carbon (Thinking) | true |
| `tengu_marble_sandcastle` | Marble Sandcastle (Fast Mode) | false |
| `tengu_lapis_finch` | Lapis Finch (Plugin Hint) | false |
| `tengu_birch_trellis` | Birch Trellis | true |
| `tengu_miraculo_the_bard` | Miraculo The Bard | false |
| `tengu_cicada_nap_ms` | Cicada Nap MS | 0 |
| `tengu_otk_slot_v1` | OTK Slot V1 | false |

---

## 代码示例

### 1. 基本使用

```typescript
// 简单布尔标志
const isFeatureEnabled = getFeatureValue_CACHED_MAY_BE_STALE('tengu_feature', false)

if (isFeatureEnabled) {
  // 功能启用时的逻辑
}

// 数值配置
const threshold = getFeatureValue_CACHED_MAY_BE_STALE('tengu_bramble_lintel', 1)

// 字符串配置
const mode = getFeatureValue_CACHED_MAY_BE_STALE('tengu_willow_mode', 'off')

// 对象配置
const config = getDynamicConfig_CACHED_MAY_BE_STALE('tengu_model_config', {
  model: 'default',
  temperature: 0.7,
})
```

### 2. 安全门检查

```typescript
// 需要确保使用最新值的场景（如权限检查）
async function checkPermission(): Promise<boolean> {
  // 等待重初始化完成，获取最新值
  const isAllowed = await checkSecurityRestrictionGate('tengu_security_gate')
  return isAllowed
}

// 缓存优先，必要时阻塞
async function checkFeatureAccess(): Promise<boolean> {
  // 快速路径: 缓存已显示 true，直接返回
  // 慢路径: 缓存显示 false，阻塞获取最新值
  return await checkGate_CACHED_OR_BLOCKING('tengu_feature_access')
}
```

### 3. 订阅配置刷新

```typescript
// hooks/useMainLoopModel.ts - 模型切换示例

useEffect(() => {
  const unsubscribe = onGrowthBookRefresh(() => {
    // 配置刷新时重新计算模型
    const modelOverride = getFeatureValue_CACHED_MAY_BE_STALE(
      'tengu_ant_model_override',
      null
    )
    
    if (modelOverride && modelOverride !== currentModel) {
      // 切换模型
      setCurrentModel(modelOverride)
      logEvent('model_switched_via_gb', {
        from: currentModel,
        to: modelOverride,
      })
    }
  })
  
  return unsubscribe
}, [currentModel])
```

### 4. 内部员工覆盖

```typescript
// 通过环境变量覆盖（测试用）
// CLAUDE_INTERNAL_FC_OVERRIDES='{"tengu_feature": true}'

// 通过 /config Gates tab 覆盖
// 仅内部员工可用

import { setGrowthBookConfigOverride } from '../services/analytics/growthbook.js'

// 设置覆盖
setGrowthBookConfigOverride('tengu_feature', true)

// 清除覆盖
setGrowthBookConfigOverride('tengu_feature', undefined)

// 清除所有覆盖
clearGrowthBookConfigOverrides()
```

### 5. 条件渲染与功能

```typescript
// screens/REPL.tsx - 功能开关渲染

// Willow 模式
const willowMode = getFeatureValue_CACHED_MAY_BE_STALE('tengu_willow_mode', 'off')

// Terminal Sidebar
const tabStatusGateEnabled = getFeatureValue_CACHED_MAY_BE_STALE(
  'tengu_terminal_sidebar',
  false
)

// Settings 配置
const settingsTabs = [
  { name: 'General', key: 'general' },
  ...(getFeatureValue_CACHED_MAY_BE_STALE('tengu_chomp_inflection', false)
    ? [{ name: 'Advanced', key: 'advanced' }]
    : []),
]
```

### 6. 工具权限

```typescript
// tools/AgentTool/AgentTool.tsx

// 自动后台 Agent
if (isEnvTruthy(process.env.CLAUDE_AUTO_BACKGROUND_TASKS) ||
    getFeatureValue_CACHED_MAY_BE_STALE('tengu_auto_background_agents', false)) {
  // 启用自动后台执行
}

// Agent Swarms
if (!getFeatureValue_CACHED_MAY_BE_STALE('tengu_amber_flint', true)) {
  // 禁用 Agent Swarms
}
```

### 7. Thinking 功能

```typescript
// utils/thinking.ts

export function isThinkingEnabled(): boolean {
  return getFeatureValue_CACHED_MAY_BE_STALE('tengu_turtle_carbon', true)
}
```

---

## 最佳实践

### 1. 启动时使用缓存版本

```typescript
// ✅ 推荐 - 启动时使用非阻塞版本
const featureEnabled = getFeatureValue_CACHED_MAY_BE_STALE('tengu_feature', false)

// ❌ 避免 - 启动时阻塞等待
const featureEnabled = await getFeatureValue_DEPRECATED('tengu_feature', false)
```

### 2. 提供合理的默认值

```typescript
// ✅ 推荐 - 安全默认值
const isDestructiveEnabled = getFeatureValue_CACHED_MAY_BE_STALE(
  'tengu_destructive_command_warning',
  false  // 默认禁用破坏性功能
)

// ❌ 避免 - 不安全的默认值
const isDestructiveEnabled = getFeatureValue_CACHED_MAY_BE_STALE(
  'tengu_destructive_command_warning',
  true  // 默认启用不安全
)
```

### 3. 使用订阅而非轮询

```typescript
// ✅ 推荐 - 订阅刷新事件
useEffect(() => {
  return onGrowthBookRefresh(() => {
    // 响应配置更新
  })
}, [])

// ❌ 避免 - 定时轮询
useEffect(() => {
  const interval = setInterval(() => {
    const value = getFeatureValue_CACHED_MAY_BE_STALE(...)
  }, 1000)
  return () => clearInterval(interval)
}, [])
```

### 4. 安全敏感场景使用阻塞版本

```typescript
// ✅ 推荐 - 权限检查使用阻塞版本
async function checkPermission(): Promise<boolean> {
  return await checkSecurityRestrictionGate('tengu_permission_gate')
}

// ❌ 避免 - 安全敏感场景使用缓存版本
const isAllowed = getFeatureValue_CACHED_MAY_BE_STALE('tengu_permission_gate', false)
```

### 5. 变化检测在订阅者中完成

```typescript
// ✅ 推荐 - 订阅者自行检测变化
useEffect(() => {
  return onGrowthBookRefresh(() => {
    const newValue = getFeatureValue_CACHED_MAY_BE_STALE('tengu_feature', null)
    if (newValue !== currentValue) {
      // 只有变化时才执行
    }
  })
}, [currentValue])
```

### 6. 使用语义化 API

```typescript
// ✅ 推荐 - 使用语义明确的函数
const isGateEnabled = checkStatsigFeatureGate_CACHED_MAY_BE_STALE('gate_name')
const config = getDynamicConfig_CACHED_MAY_BE_STALE('config_name', defaultValue)

// ❌ 避免 - 使用底层通用函数（语义不清）
const value = getFeatureValue_CACHED_MAY_BE_STALE('gate_name', false)
```

---

## 总结

### 运行时特性标志的优势

| 优势 | 说明 |
|------|------|
| **动态调整** | 可在运行时更新配置，无需重新部署 |
| **用户定向** | 基于用户属性（组织、订阅等）进行个性化配置 |
| **A/B 测试** | 支持实验分流和效果追踪 |
| **灰度发布** | 逐步推送功能，降低风险 |
| **快速迭代** | 配置变更即时生效 |

### 适用场景

- ✅ **用户可配置功能**: 需要根据用户属性调整的功能
- ✅ **灰度发布**: 需要逐步推送的新功能
- ✅ **A/B 测试**: 需要运行时分流的实验
- ✅ **紧急开关**: 需要快速关闭的功能（killswitch）
- ✅ **订阅差异**: 不同订阅级别的功能差异

### 不适用场景

- ❌ **零开销要求**: 需要完全消除运行时判断的场景
- ❌ **代码瘦身**: 需要移除未使用代码的场景
- ❌ **内部专用功能**: 不应出现在外部构建的代码

---

## 相关文档

- [编译时特性标志](./compile-time.md) - Bun 编译时特性系统
- [内外部差异分析](./internal-external.md) - USER_TYPE 构建差异
- [源码泄露风险](../source-leak.md) - 运行时标志的安全考量