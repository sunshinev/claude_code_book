# 状态管理系统

## 目录

- [系统概述](#系统概述)
- [核心架构](#核心架构)
- [AppState 结构](#appstate-结构)
- [状态更新机制](#状态更新机制)
- [React 集成](#react-集成)
- [代码示例](#代码示例)
- [总结](#总结)

---

## 系统概述

Claude Code 的状态管理系统采用类似 Zustand 的轻量级架构，提供：

- **响应式更新**：基于 React hooks 的细粒度订阅
- **不可变状态**：使用 `DeepImmutable` 类型确保状态不可变
- **双层架构**：Provider 层 + Store 层分离关注点
- **类型安全**：完整的 TypeScript 类型支持

---

## 核心架构

### 文件结构

```
state/
├── AppState.tsx      # React Provider 和 hooks
├── AppStateStore.ts  # AppState 类型定义和默认值
└── store.ts          # 核心 Store 实现
```

### Store 实现

核心 Store 实现（`store.ts`）：

```typescript
type Listener = () => void
type OnChange<T> = (args: { newState: T; oldState: T }) => void

export type Store<T> = {
  getState: () => T
  setState: (updater: (prev: T) => T) => void
  subscribe: (listener: Listener) => () => void
}

export function createStore<T>(
  initialState: T,
  onChange?: OnChange<T>,
): Store<T> {
  let state = initialState
  const listeners = new Set<Listener>()

  return {
    getState: () => state,

    setState: (updater: (prev: T) => T) => {
      const prev = state
      const next = updater(prev)
      // Object.is 检查避免不必要的更新
      if (Object.is(next, prev)) return
      state = next
      onChange?.({ newState: next, oldState: prev })
      for (const listener of listeners) listener()
    },

    subscribe: (listener: Listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    },
  }
}
```

### 设计特点

1. **极简实现**：仅 34 行代码
2. **Object.is 比较**：避免引用相等但不改变的情况触发更新
3. **unsubscribe 函数**：`subscribe` 返回清理函数
4. **onChange 回调**：支持状态变化的副作用

---

## AppState 结构

### 完整类型定义

```typescript
export type AppState = DeepImmutable<{
  // 基础设置
  settings: SettingsJson
  verbose: boolean
  mainLoopModel: ModelSetting
  mainLoopModelForSession: ModelSetting
  statusLineText: string | undefined
  
  // UI 状态
  expandedView: 'none' | 'tasks' | 'teammates'
  isBriefOnly: boolean
  showTeammateMessagePreview?: boolean
  selectedIPAgentIndex: number
  coordinatorTaskIndex: number
  viewSelectionMode: 'none' | 'selecting-agent' | 'viewing-agent'
  footerSelection: FooterItem | null
  
  // 权限上下文
  toolPermissionContext: ToolPermissionContext
  
  // Agent 相关
  agent: string | undefined
  kairosEnabled: boolean
  
  // 远程会话
  remoteSessionUrl: string | undefined
  remoteConnectionStatus: 'connecting' | 'connected' | 'reconnecting' | 'disconnected'
  remoteBackgroundTaskCount: number
  
  // Bridge 模式
  replBridgeEnabled: boolean
  replBridgeConnected: boolean
  replBridgeSessionActive: boolean
  // ...
  
  // MCP
  mcp: {
    clients: MCPServerConnection[]
    tools: Tool[]
    commands: Command[]
    resources: Record<string, ServerResource[]>
    pluginReconnectKey: number
  }
  
  // 插件系统
  plugins: {
    enabled: LoadedPlugin[]
    disabled: LoadedPlugin[]
    commands: Command[]
    errors: PluginError[]
    installationStatus: { ... }
    needsRefresh: boolean
  }
  
  // Agent 定义
  agentDefinitions: AgentDefinitionsResult
  
  // 文件历史
  fileHistory: FileHistoryState
  
  // 归属追踪
  attribution: AttributionState
  
  // Todo 列表
  todos: { [agentId: string]: TodoList }
  
  // 通知
  notifications: {
    current: Notification | null
    queue: Notification[]
  }
  
  // 推测状态
  speculation: SpeculationState
  speculationSessionTimeSavedMs: number
  
  // 技能改进
  skillImprovement: {
    suggestion: { ... } | null
  }
  
  // 认证版本
  authVersion: number
  
  // 初始消息
  initialMessage: {
    message: UserMessage
    clearContext?: boolean
    mode?: PermissionMode
    allowedPrompts?: AllowedPrompt[]
  } | null
  
  // 拒绝追踪
  denialTracking?: DenialTrackingState
  
  // 活动覆盖层
  activeOverlays: ReadonlySet<string>
  
  // 快速模式
  fastMode?: boolean
  
  // Advisor 模型
  advisorModel?: string
  
  // Effort 值
  effortValue?: EffortValue
  
  // ... 更多字段
}> & {
  // 非 DeepImmutable 字段
  tasks: { [taskId: string]: TaskState }
  agentNameRegistry: Map<string, AgentId>
  // ...
}
```

### 默认状态

```typescript
export function getDefaultAppState(): AppState {
  return {
    settings: getInitialSettings(),
    tasks: {},
    agentNameRegistry: new Map(),
    verbose: false,
    mainLoopModel: null,
    mainLoopModelForSession: null,
    statusLineText: undefined,
    expandedView: 'none',
    isBriefOnly: false,
    toolPermissionContext: {
      ...getEmptyToolPermissionContext(),
      mode: initialMode,
    },
    agent: undefined,
    agentDefinitions: { activeAgents: [], allAgents: [] },
    fileHistory: {
      snapshots: [],
      trackedFiles: new Set(),
      snapshotSequence: 0,
    },
    attribution: createEmptyAttributionState(),
    mcp: {
      clients: [],
      tools: [],
      commands: [],
      resources: {},
      pluginReconnectKey: 0,
    },
    plugins: {
      enabled: [],
      disabled: [],
      commands: [],
      errors: [],
      installationStatus: { marketplaces: [], plugins: [] },
      needsRefresh: false,
    },
    todos: {},
    notifications: { current: null, queue: [] },
    thinkingEnabled: shouldEnableThinkingByDefault(),
    promptSuggestionEnabled: shouldEnablePromptSuggestion(),
    sessionHooks: new Map(),
    // ...
  }
}
```

---

## 状态更新机制

### setState 模式

```typescript
// 更新单个字段
setAppState(prev => ({
  ...prev,
  verbose: true,
}));

// 更新嵌套对象
setAppState(prev => ({
  ...prev,
  toolPermissionContext: {
    ...prev.toolPermissionContext,
    mode: 'plan',
  },
}));

// 条件更新
setAppState(prev => {
  if (prev.kairosEnabled) return prev; // 无变化
  return { ...prev, kairosEnabled: true };
});
```

### 更新流程

```
setAppState(updater)
    ↓
执行 updater(prev)
    ↓
Object.is(next, prev) 检查
    ↓ (不同)
更新内部 state
    ↓
触发 onChange 回调
    ↓
通知所有 listeners
    ↓
React 重新渲染
```

---

## React 集成

### AppStateProvider

```typescript
export function AppStateProvider(t0) {
  const { children, initialState, onChangeAppState } = t0;
  
  // 检查嵌套
  const hasAppStateContext = useContext(HasAppStateContext);
  if (hasAppStateContext) {
    throw new Error("AppStateProvider can not be nested");
  }
  
  // 创建 store（只创建一次）
  const [store] = useState(() => 
    createStore(initialState ?? getDefaultAppState(), onChangeAppState)
  );
  
  // 初始化副作用
  useEffect(() => {
    const { toolPermissionContext } = store.getState();
    // ... 初始化逻辑
  }, []);
  
  // 设置变更监听
  const onSettingsChange = useEffectEvent(
    source => applySettingsChange(source, store.setState)
  );
  useSettingsChange(onSettingsChange);
  
  return (
    <HasAppStateContext.Provider value={true}>
      <AppStoreContext.Provider value={store}>
        <MailboxProvider>
          <VoiceProvider>{children}</VoiceProvider>
        </MailboxProvider>
      </AppStoreContext.Provider>
    </HasAppStateContext.Provider>
  );
}
```

### useAppState Hook

```typescript
/**
 * 订阅 AppState 的切片。
 * 只有当选择的值改变时才重新渲染（通过 Object.is 比较）。
 */
export function useAppState<T>(selector: (state: AppState) => T): T {
  const store = useAppStore();
  
  const get = useCallback(() => {
    const state = store.getState();
    return selector(state);
  }, [selector, store]);
  
  return useSyncExternalStore(store.subscribe, get, get);
}
```

### 使用模式

```typescript
// 订阅单个字段
const verbose = useAppState(s => s.verbose);
const model = useAppState(s => s.mainLoopModel);

// 订阅嵌套对象
const mode = useAppState(s => s.toolPermissionContext.mode);

// 订阅多个字段（推荐分开调用）
const verbose = useAppState(s => s.verbose);
const model = useAppState(s => s.mainLoopModel);
// 而不是：
// const { verbose, model } = useAppState(s => ({ verbose: s.verbose, model: s.mainLoopModel }));
```

### useSetAppState Hook

```typescript
/**
 * 获取 setAppState 更新器，不订阅任何状态。
 * 返回一个稳定的引用，组件不会因状态变化而重新渲染。
 */
export function useSetAppState() {
  return useAppStore().setState;
}
```

### useAppStateStore Hook

```typescript
/**
 * 直接获取 store（用于传递给非 React 代码）。
 */
export function useAppStateStore() {
  return useAppStore();
}
```

---

## 代码示例

### 组件中使用状态

```typescript
function MyComponent() {
  // 订阅状态
  const verbose = useAppState(s => s.verbose);
  const mode = useAppState(s => s.toolPermissionContext.mode);
  
  // 获取更新器
  const setAppState = useSetAppState();
  
  const toggleVerbose = useCallback(() => {
    setAppState(prev => ({
      ...prev,
      verbose: !prev.verbose,
    }));
  }, [setAppState]);
  
  return (
    <Box>
      <Text>Verbose: {verbose ? 'ON' : 'OFF'}</Text>
      <Text>Mode: {mode}</Text>
      <Button onPress={toggleVerbose}>Toggle</Button>
    </Box>
  );
}
```

### 非 React 代码中使用状态

```typescript
// 工具执行上下文中
async function someTool(input, context: ToolUseContext) {
  // 读取状态
  const state = context.getAppState();
  const mode = state.toolPermissionContext.mode;
  
  // 更新状态
  context.setAppState(prev => ({
    ...prev,
    statusLineText: `Processing: ${input.name}`,
  }));
  
  // 执行操作...
  
  // 清除状态
  context.setAppState(prev => ({
    ...prev,
    statusLineText: undefined,
  }));
}
```

### 订阅状态变化

```typescript
// 在 useEffect 中订阅
useEffect(() => {
  const store = useAppStateStore();
  
  const unsubscribe = store.subscribe(() => {
    const state = store.getState();
    console.log('State changed:', state.verbose);
  });
  
  return unsubscribe;
}, []);
```

---

## 总结

### 架构特点

| 特性 | 实现 |
|------|------|
| 状态存储 | 极简 Store（34 行代码） |
| 不可变性 | `DeepImmutable` 类型包装 |
| 响应式 | `useSyncExternalStore` |
| 选择器 | 支持细粒度订阅 |
| 更新检测 | `Object.is` 比较 |

### 最佳实践

1. **细粒度订阅**：分开调用 `useAppState` 订阅多个字段
2. **稳定选择器**：避免在 `useAppState` 中创建新对象
3. **使用 useSetAppState**：仅更新状态时使用，避免不必要的渲染
4. **条件更新**：在 `setAppState` 中使用条件返回避免无意义更新

### 与 Zustand 的区别

| 特性 | Claude Code Store | Zustand |
|------|-------------------|---------|
| 代码量 | 34 行 | ~200 行 |
| 中间件 | 无 | 支持 |
| DevTools | 无 | 支持 |
| persist | 无 | 支持 |
| immer | 无 | 支持 |

Claude Code 的状态管理选择了极简实现，满足核心需求的同时保持代码简洁。对于大型应用，可以考虑使用 Zustand 获得更多功能。