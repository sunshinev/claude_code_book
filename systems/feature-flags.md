# 特性标志系统

## 目录

- [系统概述](#系统概述)
- [双层标志架构](#双层标志架构)
- [编译时标志](#编译时标志)
- [运行时标志](#运行时标志)
- [标志分类](#标志分类)
- [代码示例](#代码示例)
- [总结](#总结)

---

## 系统概述

Claude Code 采用**双层特性标志系统**：

1. **编译时标志**：使用 Bun 的 `feature()` 函数，实现死代码消除（DCE）
2. **运行时标志**：使用 GrowthBook SDK，支持动态配置和 A/B 测试

这种设计允许：
- Ant 内部构建包含所有功能
- 外部构建只包含公开功能
- 运行时动态调整特性，无需重新部署

---

## 双层标志架构

```
┌─────────────────────────────────────────────────────────────┐
│                    特性标志决策流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 环境变量覆盖 (CLAUDE_INTERNAL_FC_OVERRIDES)              │
│     ↓                                                       │
│  2. 配置文件覆盖 (/config Gates tab)                         │
│     ↓                                                       │
│  3. 编译时标志 (feature()) - 静态检查                        │
│     ↓                                                       │
│  4. 运行时标志 (GrowthBook) - 动态获取                        │
│     ↓                                                       │
│  5. 默认值                                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 编译时标志

### feature() 函数

Bun 的 `feature()` 函数在编译时评估，实现死代码消除：

```typescript
import { feature } from 'bun:bundle';

// 条件导入
const VoiceProvider = feature('VOICE_MODE')
  ? require('../context/voice.js').VoiceProvider
  : ({ children }) => children;

// 条件执行
if (feature('COORDINATOR_MODE')) {
  // Coordinator 特定代码
  // 这段代码在外部构建中会被完全移除
}

// 条件对象扩展
const config = {
  ...baseConfig,
  ...(feature('KAIROS') ? { proactiveEnabled: true } : {}),
};

// 三元表达式
const timeout = feature('TRANSCRIPT_CLASSIFIER') ? 5000 : 10000;
```

### 编译时标志列表

| 标志名称 | 功能描述 | Ant Only |
|----------|----------|----------|
| `KAIROS` | Assistant/Kairos 模式 | ✅ |
| `VOICE_MODE` | 语音模式 | ✅ |
| `COORDINATOR_MODE` | 协调器模式 | ✅ |
| `TRANSCRIPT_CLASSIFIER` | 自动模式分类器 | ✅ |
| `CHICAGO_MCP` | Computer Use MCP | ✅ |
| `BUDDY` | 伙伴系统 | ✅ |
| `ULTRAPLAN` | Ultraplan 功能 | ✅ |
| `PROACTIVE` | 主动模式 | ✅ |
| `WEB_BROWSER_TOOL` | WebBrowser 工具 | ✅ |
| `AGENT_TRIGGERS` | Agent 触发器 | ✅ |
| `TEAMMEM` | Team Memory | ✅ |
| `WORKFLOW_SCRIPTS` | 工作流脚本 | ✅ |
| `BRIDGE_MODE` | Bridge 模式 | ✅ |
| `BG_SESSIONS` | 后台会话 | ✅ |
| `TOKEN_BUDGET` | Token 预算 | ✅ |
| `MESSAGE_ACTIONS` | 消息操作 | ✅ |
| `TERMINAL_PANEL` | 终端面板 | ✅ |
| `QUICK_SEARCH` | 快速搜索 | ✅ |
| `COMMIT_ATTRIBUTION` | 提交归属 | ✅ |
| `CONTEXT_COLLAPSE` | 上下文折叠 | ✅ |
| `AWAY_SUMMARY` | 离开摘要 | ✅ |
| `HOOK_PROMPTS` | Hook 提示 | ✅ |
| `CACHED_MICROCOMPACT` | 缓存微压缩 | ✅ |
| `HISTORY_SNIP` | 历史剪裁 | ✅ |
| `POWERSHELL_AUTO_MODE` | PowerShell 自动模式 | ✅ |
| `MONITOR_TOOL` | Monitor 工具 | ✅ |
| `BASH_CLASSIFIER` | Bash 分类器 | ✅ |
| `COWORKER_TYPE_TELEMETRY` | 同事类型遥测 | ✅ |
| `ANTI_DISTILLATION_CC` | 反蒸馏 | ✅ |
| `PROMPT_CACHE_BREAK_DETECTION` | Prompt 缓存破坏检测 | ✅ |
| `CONNECTOR_TEXT` | 连接器文本 | ✅ |

### 死代码消除示例

```typescript
// 编译前
if (feature('KAIROS')) {
  console.log('Kairos mode enabled');
  enableProactiveFeatures();
}

// Ant 构建后
console.log('Kairos mode enabled');
enableProactiveFeatures();

// 外部构建后
// (代码被完全移除)
```

---

## 运行时标志

### GrowthBook 集成

运行时标志通过 GrowthBook SDK 实现：

```typescript
// services/analytics/growthbook.ts

// 初始化
const client = new GrowthBook({
  apiHost: 'https://api.anthropic.com/',
  clientKey: getGrowthBookClientKey(),
  attributes: {
    id: user.deviceId,
    sessionId: user.sessionId,
    organizationUUID: user.organizationUuid,
    // ...
  },
  remoteEval: true, // 服务端评估
  cacheKeyAttributes: ['id', 'organizationUUID'],
});

await client.init({ timeout: 5000 });
```

### 获取标志值

```typescript
// 阻塞式获取（等待初始化）
const value = await getFeatureValue_DEPRECATED('tengu_feature', false);

// 非阻塞式获取（使用缓存）
const value = getFeatureValue_CACHED_MAY_BE_STALE('tengu_feature', false);

// 缓存 + 定期刷新
const value = getFeatureValue_CACHED_WITH_REFRESH('tengu_feature', false, 60000);
```

### 标志缓存机制

```
初始化流程:
1. 尝试从内存缓存读取 (remoteEvalFeatureValues)
   ↓ (未命中)
2. 尝试从磁盘缓存读取 (cachedGrowthBookFeatures)
   ↓ (未命中)
3. 使用默认值
   ↓
4. 后台初始化 GrowthBook
   ↓
5. 更新内存和磁盘缓存
```

### 运行时标志列表

| 标志名称 | 功能描述 | 类型 |
|----------|----------|------|
| `tengu_auto_mode_enabled` | 自动模式开关 | boolean |
| `tengu_iron_gate_closed` | 分类器失败时拒绝策略 | boolean |
| `tengu_ant_model_override` | Ant 模型覆盖 | string |
| `tengu_max_version_config` | 最大版本配置 | object |
| `tengu_sandbox_disabled_commands` | 沙箱禁用命令 | string[] |
| `tengu_1p_event_batch_config` | 事件批处理配置 | object |
| `tengu_thinking_budget_tokens` | Thinking 预算 | number |
| `tengu_auto_memory_enabled` | 自动内存开关 | boolean |
| `tengu_context_cache_enabled` | 上下文缓存开关 | boolean |
| `tengu_max_bash_output_bytes` | Bash 输出限制 | number |
| `tengu_git_commit_timeout_ms` | Git commit 超时 | number |
| `tengu_streaming_mode` | 流式模式 | string |
| `tengu_tool_result_budget` | 工具结果预算 | number |

### 覆盖机制

```typescript
// 1. 环境变量覆盖（最高优先级）
CLAUDE_INTERNAL_FC_OVERRIDES='{"tengu_feature": true}'

// 2. 配置文件覆盖（/config Gates tab）
setGrowthBookConfigOverride('tengu_feature', true);

// 3. 清除覆盖
clearGrowthBookConfigOverrides();
```

### 刷新机制

```typescript
// 定期刷新（Ant: 20分钟，外部: 6小时）
setupPeriodicGrowthBookRefresh();

// 手动刷新
await refreshGrowthBookFeatures();

// 认证变更后刷新
refreshGrowthBookAfterAuthChange();
```

---

## 标志分类

### 按可用性分类

| 类别 | 说明 | 示例 |
|------|------|------|
| Ant Only | 仅内部构建可用 | `KAIROS`, `VOICE_MODE` |
| Public | 公开可用 | 基础工具、配置 |
| Controlled | 需要权限/订阅 | 某些高级功能 |

### 按功能分类

#### 模式类

| 标志 | 功能 |
|------|------|
| `KAIROS` | Assistant 模式 |
| `COORDINATOR_MODE` | 多 Agent 协调 |
| `VOICE_MODE` | 语音交互 |
| `TRANSCRIPT_CLASSIFIER` | 自动分类器 |
| `BRIDGE_MODE` | 远程 Bridge |

#### 工具类

| 标志 | 功能 |
|------|------|
| `WEB_BROWSER_TOOL` | 浏览器工具 |
| `MONITOR_TOOL` | Monitor 工具 |
| `WORKFLOW_SCRIPTS` | 工作流脚本 |

#### 性能类

| 标志 | 功能 |
|------|------|
| `CACHED_MICROCOMPACT` | 缓存压缩 |
| `CONTEXT_COLLAPSE` | 上下文折叠 |
| `TOKEN_BUDGET` | Token 预算 |
| `PROMPT_CACHE_BREAK_DETECTION` | 缓存检测 |

#### 用户体验类

| 标志 | 功能 |
|------|------|
| `BUDDY` | 伙伴系统 |
| `MESSAGE_ACTIONS` | 消息操作 |
| `TERMINAL_PANEL` | 终端面板 |
| `QUICK_SEARCH` | 快速搜索 |

---

## 代码示例

### 条件导入模式

```typescript
// 使用 require 实现条件导入
/* eslint-disable @typescript-eslint/no-require-imports */
const VoiceProvider: (props: { children: React.ReactNode }) => React.ReactNode = 
  feature('VOICE_MODE') 
    ? require('../context/voice.js').VoiceProvider 
    : ({ children }) => children;
/* eslint-enable @typescript-eslint/no-require-imports */
```

### 条件渲染模式

```typescript
// React 组件中的条件渲染
function MyComponent() {
  return (
    <Box>
      {feature('BUDDY') && <CompanionSprite />}
      {feature('WEB_BROWSER_TOOL') && <WebBrowserPanel />}
      {feature('VOICE_MODE') ? <VoiceIndicator /> : null}
    </Box>
  );
}
```

### 运行时标志使用

```typescript
// 获取运行时配置
const maxOutputBytes = getFeatureValue_CACHED_MAY_BE_STALE(
  'tengu_max_bash_output_bytes',
  1024 * 1024 // 默认 1MB
);

// 条件逻辑
const classifierEnabled = feature('TRANSCRIPT_CLASSIFIER') && 
  getFeatureValue_CACHED_MAY_BE_STALE('tengu_auto_mode_enabled', false);

if (classifierEnabled) {
  // 执行分类器逻辑
}
```

### 组合使用

```typescript
// 编译时 + 运行时组合
if (feature('KAIROS') && getKairosActive()) {
  // 编译时确保代码存在，运行时检查是否激活
  enableProactiveFeatures();
}

// 多标志组合
const enableAdvanced = 
  feature('TRANSCRIPT_CLASSIFIER') &&
  feature('KAIROS') &&
  getFeatureValue_CACHED_MAY_BE_STALE('tengu_auto_mode_enabled', false);
```

---

## 总结

### 架构优势

| 特性 | 编译时标志 | 运行时标志 |
|------|------------|------------|
| 死代码消除 | ✅ | ❌ |
| 动态配置 | ❌ | ✅ |
| A/B 测试 | ❌ | ✅ |
| 热更新 | ❌ | ✅ |
| 零运行时开销 | ✅ | ❌ |

### 使用建议

1. **编译时标志**：用于区分 Ant/External 构建，移除不必要代码
2. **运行时标志**：用于动态配置、A/B 测试、功能开关
3. **组合使用**：编译时决定代码是否存在，运行时决定是否激活

### 最佳实践

1. 使用 `getFeatureValue_CACHED_MAY_BE_STALE` 避免阻塞
2. 在启动关键路径使用缓存版本
3. 敏感检查使用 `checkSecurityRestrictionGate`
4. 定期刷新确保配置最新
5. 环境变量覆盖仅用于测试/调试