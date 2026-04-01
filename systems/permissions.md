# 权限系统

## 目录

- [系统概述](#系统概述)
- [权限模式](#权限模式)
- [权限规则](#权限规则)
- [权限检查流程](#权限检查流程)
- [风险分类](#风险分类)
- [代码示例](#代码示例)
- [总结](#总结)

---

## 系统概述

Claude Code 的权限系统是一个多层次的访问控制系统，确保 AI 代理在执行操作时遵守用户的安全策略。系统支持：

- **多种权限模式**：从严格到宽松的安全等级
- **细粒度规则**：支持工具级别和命令级别的权限控制
- **动态决策**：基于上下文的权限检查
- **沙箱隔离**：危险操作的可控执行环境

---

## 权限模式

### 模式定义

```typescript
// types/permissions.ts

export const EXTERNAL_PERMISSION_MODES = [
  'acceptEdits',
  'bypassPermissions',
  'default',
  'dontAsk',
  'plan',
] as const;

export type ExternalPermissionMode = typeof EXTERNAL_PERMISSION_MODES[number];

// 内部模式（包含 Ant-only 模式）
export type InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble';
export type PermissionMode = InternalPermissionMode;
```

### 模式说明

| 模式 | 说明 | 安全等级 | 适用场景 |
|------|------|----------|----------|
| `default` | 默认模式，每次操作需确认 | 🔒🔒🔒 | 正常使用 |
| `plan` | 计划模式，只读操作 | 🔒🔒🔒 | 规划阶段 |
| `acceptEdits` | 自动接受文件编辑 | 🔒🔒 | 信任环境 |
| `dontAsk` | 不询问，自动拒绝未知操作 | 🔒🔒 | 批量处理 |
| `bypassPermissions` | 绕过所有权限检查 | 🔓 | 完全信任 |
| `auto` | AI 分类器自动决策 | 🔒🔒 | Ant-only |

### 模式配置

```typescript
// PermissionMode.ts

const PERMISSION_MODE_CONFIG = {
  default: {
    title: 'Default',
    symbol: '',
    color: 'text',
  },
  plan: {
    title: 'Plan Mode',
    symbol: '⏸',
    color: 'planMode',
  },
  acceptEdits: {
    title: 'Accept edits',
    symbol: '⏵⏵',
    color: 'autoAccept',
  },
  bypassPermissions: {
    title: 'Bypass Permissions',
    symbol: '⏵⏵',
    color: 'error',
  },
  dontAsk: {
    title: "Don't Ask",
    symbol: '⏵⏵',
    color: 'error',
  },
  auto: {
    title: 'Auto mode',
    symbol: '⏵⏵',
    color: 'warning',
  },
};
```

### 模式转换

```typescript
// 外部 API 使用的模式
export function toExternalPermissionMode(mode: PermissionMode): ExternalPermissionMode {
  return PERMISSION_MODE_CONFIG[mode]?.external ?? 'default';
}

// 从字符串解析模式
export function permissionModeFromString(str: string): PermissionMode {
  return PERMISSION_MODES.includes(str) ? str as PermissionMode : 'default';
}
```

---

## 权限规则

### 规则类型

```typescript
// types/permissions.ts

export type PermissionBehavior = 'allow' | 'deny' | 'ask';

export type PermissionRuleValue = {
  toolName: string;
  ruleContent?: string;  // 可选的内容匹配
};

export type PermissionRule = {
  source: PermissionRuleSource;
  ruleBehavior: PermissionBehavior;
  ruleValue: PermissionRuleValue;
};

export type PermissionRuleSource =
  | 'userSettings'
  | 'projectSettings'
  | 'localSettings'
  | 'flagSettings'
  | 'policySettings'
  | 'cliArg'
  | 'command'
  | 'session';
```

### 规则示例

```json
{
  "alwaysAllow": [
    "Read",
    "Glob",
    "Grep",
    "Bash(git *)",
    "Bash(npm run:*)"
  ],
  "alwaysDeny": [
    "Bash(rm -rf /*)",
    "Bash(sudo:*)"
  ],
  "alwaysAsk": [
    "Bash(npm publish:*)",
    "Write"
  ]
}
```

### 规则匹配

```typescript
// permissions.ts

// 工具名称匹配
function toolMatchesRule(
  tool: Pick<Tool, 'name' | 'mcpInfo'>,
  rule: PermissionRule,
): boolean {
  // 规则没有内容，匹配整个工具
  if (rule.ruleValue.ruleContent !== undefined) {
    return false;
  }
  
  // 直接工具名匹配
  if (rule.ruleValue.toolName === tool.name) {
    return true;
  }
  
  // MCP 服务器级别匹配
  // "mcp__server1" 匹配 "mcp__server1__tool1"
  const ruleInfo = mcpInfoFromString(rule.ruleValue.toolName);
  const toolInfo = mcpInfoFromString(tool.name);
  
  return (
    ruleInfo !== null &&
    toolInfo !== null &&
    (ruleInfo.toolName === undefined || ruleInfo.toolName === '*') &&
    ruleInfo.serverName === toolInfo.serverName
  );
}
```

### 规则优先级

```
1. deny 规则（最高优先级）
   ↓
2. ask 规则
   ↓
3. allow 规则
   ↓
4. 模式默认行为
```

---

## 权限检查流程

### 完整流程图

```
┌─────────────────────────────────────────────────────────────────┐
│                     hasPermissionsToUseTool                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Step 1: 规则检查                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 1a. 工具是否被 deny 规则拒绝？                            │   │
│  │     ↓ 是 → 返回 { behavior: 'deny' }                     │   │
│  │ 1b. 工具是否有 ask 规则？                                 │   │
│  │     ↓ 是 → 返回 { behavior: 'ask' }                      │   │
│  │ 1c. 调用工具的 checkPermissions()                        │   │
│  │ 1d. 工具是否拒绝？                                        │   │
│  │     ↓ 是 → 返回 { behavior: 'deny' }                     │   │
│  │ 1e. 工具需要用户交互？                                    │   │
│  │     ↓ 是 → 返回 { behavior: 'ask' }                      │   │
│  │ 1f. 内容特定的 ask 规则？                                 │   │
│  │     ↓ 是 → 返回 { behavior: 'ask' }                      │   │
│  │ 1g. 安全检查（bypass-immune）？                          │   │
│  │     ↓ 是 → 返回 { behavior: 'ask' }                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Step 2: 模式检查                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 2a. bypassPermissions 模式？                             │   │
│  │     ↓ 是 → 返回 { behavior: 'allow' }                    │   │
│  │ 2b. 工具级别 allow 规则？                                 │   │
│  │     ↓ 是 → 返回 { behavior: 'allow' }                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Step 3: 后处理                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 3a. dontAsk 模式？                                        │   │
│  │     ↓ 是 → 转换为 { behavior: 'deny' }                   │   │
│  │ 3b. auto 模式？                                           │   │
│  │     ↓ 是 → 运行 AI 分类器                                 │   │
│  │ 3c. headless 模式？                                       │   │
│  │     ↓ 是 → 运行 PermissionRequest hooks，然后 auto-deny  │   │
│  │ 3d. 转换 passthrough → ask                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 核心检查函数

```typescript
// permissions.ts

export const hasPermissionsToUseTool: CanUseToolFn = async (
  tool,
  input,
  context,
  assistantMessage,
  toolUseID,
): Promise<PermissionDecision> => {
  const result = await hasPermissionsToUseToolInner(tool, input, context);
  
  // 成功操作时重置拒绝计数
  if (result.behavior === 'allow') {
    resetDenialCountOnSuccess(context);
    return result;
  }
  
  // dontAsk 模式：转换为拒绝
  if (result.behavior === 'ask') {
    const appState = context.getAppState();
    
    if (appState.toolPermissionContext.mode === 'dontAsk') {
      return {
        behavior: 'deny',
        decisionReason: { type: 'mode', mode: 'dontAsk' },
        message: DONT_ASK_REJECT_MESSAGE(tool.name),
      };
    }
    
    // auto 模式：运行分类器
    if (appState.toolPermissionContext.mode === 'auto') {
      return await runAutoModeClassifier(tool, input, context, result);
    }
    
    // headless 模式：运行 hooks 然后 auto-deny
    if (appState.toolPermissionContext.shouldAvoidPermissionPrompts) {
      return await handleHeadlessMode(tool, input, context, result);
    }
  }
  
  return result;
};
```

### 自动模式分类器

```typescript
// auto 模式下的分类器逻辑
async function runAutoModeClassifier(
  tool: Tool,
  input: unknown,
  context: ToolUseContext,
  result: PermissionDecision,
): Promise<PermissionDecision> {
  // 1. 检查 acceptEdits 快速路径
  const acceptEditsResult = await checkAcceptEdits(tool, input, context);
  if (acceptEditsResult.behavior === 'allow') {
    return { behavior: 'allow', decisionReason: { type: 'mode', mode: 'auto' } };
  }
  
  // 2. 检查安全工具白名单
  if (isAutoModeAllowlistedTool(tool.name)) {
    return { behavior: 'allow', decisionReason: { type: 'mode', mode: 'auto' } };
  }
  
  // 3. 运行 YOLO 分类器
  const classifierResult = await classifyYoloAction(
    context.messages,
    formatActionForClassifier(tool.name, input),
    context.options.tools,
    context.getAppState().toolPermissionContext,
    context.abortController.signal,
  );
  
  // 4. 处理分类器结果
  if (classifierResult.shouldBlock) {
    // 检查拒绝限制
    if (shouldFallbackToPrompting(denialState)) {
      return { ...result, /* 用户审查 */ };
    }
    return {
      behavior: 'deny',
      decisionReason: { type: 'classifier', classifier: 'auto-mode', reason: classifierResult.reason },
      message: buildYoloRejectionMessage(classifierResult.reason),
    };
  }
  
  return {
    behavior: 'allow',
    decisionReason: { type: 'classifier', classifier: 'auto-mode', reason: classifierResult.reason },
  };
}
```

---

## 风险分类

### PermissionDecisionReason 类型

```typescript
export type PermissionDecisionReason =
  | { type: 'rule'; rule: PermissionRule }
  | { type: 'mode'; mode: PermissionMode }
  | { type: 'subcommandResults'; reasons: Map<string, PermissionResult> }
  | { type: 'permissionPromptTool'; permissionPromptToolName: string; toolResult: unknown }
  | { type: 'hook'; hookName: string; hookSource?: string; reason?: string }
  | { type: 'asyncAgent'; reason: string }
  | { type: 'sandboxOverride'; reason: 'excludedCommand' | 'dangerouslyDisableSandbox' }
  | { type: 'classifier'; classifier: string; reason: string }
  | { type: 'workingDir'; reason: string }
  | { type: 'safetyCheck'; reason: string; classifierApprovable: boolean }
  | { type: 'other'; reason: string };
```

### RiskLevel 定义

```typescript
export type RiskLevel = 'LOW' | 'MEDIUM' | 'HIGH';

export type PermissionExplanation = {
  riskLevel: RiskLevel;
  explanation: string;
  reasoning: string;
  risk: string;
};
```

### 敏感路径检查

```typescript
// bypass-immune 的安全检查
const PROTECTED_PATHS = [
  '.git',
  '.claude',
  '.vscode',
  '.ssh',
  '.bashrc',
  '.zshrc',
  '.profile',
];

function checkPathSafetyForAutoEdit(path: string): PermissionDecisionReason | null {
  for (const protected of PROTECTED_PATHS) {
    if (path.includes(protected)) {
      return {
        type: 'safetyCheck',
        reason: `${protected} is a protected path`,
        classifierApprovable: true,
      };
    }
  }
  return null;
}
```

---

## 代码示例

### 定义工具权限检查

```typescript
// FileReadTool.ts

async checkPermissions(input, context): Promise<PermissionResult> {
  const { file_path } = input;
  const appState = context.getAppState();
  
  // 1. 检查路径安全
  const safetyCheck = checkPathSafety(file_path);
  if (safetyCheck) {
    return {
      behavior: 'ask',
      message: safetyCheck.reason,
      decisionReason: { type: 'safetyCheck', reason: safetyCheck.reason, classifierApprovable: true },
    };
  }
  
  // 2. 检查文件系统权限规则
  const ruleResult = checkReadPermissionForTool(file_path, appState.toolPermissionContext);
  if (ruleResult) {
    return ruleResult;
  }
  
  // 3. 默认通过
  return { behavior: 'passthrough', message: 'File read requires approval' };
}
```

### 权限更新

```typescript
// 添加权限规则
await applyPermissionUpdate(toolPermissionContext, {
  type: 'addRules',
  destination: 'userSettings',
  rules: [{ toolName: 'Bash', ruleContent: 'git *' }],
  behavior: 'allow',
});

// 删除权限规则
await deletePermissionRule({
  rule: {
    source: 'userSettings',
    ruleBehavior: 'allow',
    ruleValue: { toolName: 'Bash', ruleContent: 'git *' },
  },
  initialContext,
  setToolPermissionContext,
});
```

### 自定义权限提示

```typescript
// 创建权限请求消息
function createPermissionRequestMessage(
  toolName: string,
  decisionReason?: PermissionDecisionReason,
): string {
  if (!decisionReason) {
    return `Claude requested permissions to use ${toolName}.`;
  }
  
  switch (decisionReason.type) {
    case 'rule':
      return `Permission rule '${decisionReason.rule.ruleValue}' requires approval.`;
    case 'hook':
      return `Hook '${decisionReason.hookName}' requires approval.`;
    case 'classifier':
      return `Classifier '${decisionReason.classifier}' blocked: ${decisionReason.reason}`;
    case 'safetyCheck':
      return `Safety check: ${decisionReason.reason}`;
    default:
      return `Current mode requires approval for ${toolName}.`;
  }
}
```

---

## 总结

### 权限系统特点

| 特性 | 说明 |
|------|------|
| 多模式支持 | 6 种权限模式适应不同场景 |
| 细粒度控制 | 工具级、命令级权限规则 |
| 多来源规则 | 用户、项目、策略等多种来源 |
| 安全优先 | deny 规则最高优先级 |
| 分类器集成 | AI 辅助权限决策 |
| 沙箱支持 | 危险操作隔离执行 |

### 权限决策优先级

```
1. deny 规则（最高）
2. 安全检查（bypass-immune）
3. ask 规则
4. 模式默认行为
5. allow 规则
6. passthrough → ask
```

### 最佳实践

1. **最小权限原则**：默认拒绝，显式允许
2. **使用规则而非模式**：细粒度控制更安全
3. **审计敏感操作**：记录权限决策原因
4. **定期审查规则**：清理过时的权限规则
5. **利用沙箱**：危险操作在沙箱中执行