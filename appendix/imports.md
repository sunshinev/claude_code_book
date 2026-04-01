# 导入风格

本文档详细说明 Claude Code 源码中的导入风格规范，确保 ES 模块解析正确。

## 概述

Claude Code 基于 Bun 运行时构建，使用 ES 模块系统。所有导入必须遵循特定的扩展名和类型导入规则。

## 核心规范

### 1. `.js` 扩展名规则（关键）

**所有本地模块导入都必须使用 `.js` 扩展名，即使是 `.ts` 源文件**。这是 Bun/ES 模块解析的要求。

```typescript
// 正确 ✓ - 使用 .js 扩展名
import { count } from './utils/array.js'
import type { Message } from './types/message.js'
import { formatFileSize } from './utils/format.js'
import { useAppState } from '../state/AppState.js'

// 错误 ✗ - 缺少 .js 扩展名
import { count } from './utils/array'
import type { Message } from './types/message'
import { count } from './utils/array.ts'  // 也错误，不使用 .ts
```

**原因**：
- Bun 使用 ES 模块解析，需要明确的扩展名
- `.js` 扩展名会在运行时自动映射到 `.ts` 文件
- 使用 `.ts` 扩展名会导致运行时错误

### 2. 类型导入分离

**类型导入必须使用 `import type` 语法，与常规导入分开**：

```typescript
// 正确 ✓ - 类型导入分离
import type { Message } from './types/message.js'
import type { z } from 'zod/v4'
import { createMessage } from './utils/messages.js'  // 常规导入

// 正确 ✓ - 多个类型导入
import type { SessionId, AgentId } from './types/ids.js'
import type { AppState } from './state/AppState.js'
import { useAppState } from '../state/AppState.js'  // 同文件的常规导入

// 错误 ✗ - 混合导入
import { Message, createMessage } from './utils/messages.js'  // Message 是类型
```

**例外情况**：某些库允许混合导入：

```typescript
// React hooks 可以混合导入
import { useEffect, useState, useCallback, type ReactNode } from 'react'

// Zod 可以混合导入
import { z, type ZodType } from 'zod/v4'
```

### 3. 导入顺序

某些文件有特殊的导入顺序标记，**不得重新排序**：

```typescript
// biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered
import { profileCheckpoint } from './utils/startupProfiler.js'
// 这些导入必须保持确切顺序用于启动性能分析
```

**规则**：
- 带有 `biome-ignore-all assist/source/organizeImports` 注释的文件不可重新排序导入
- 这类注释通常出现在需要特定初始化顺序的文件中

## 导入分组

推荐的导入分组顺序：

```typescript
// 1. 外部依赖（npm 包）
import { z } from 'zod/v4'
import * as React from 'react'
import memoize from 'lodash-es/memoize.js'

// 2. Bun/Node 内置模块
import { feature } from 'bun:bundle'
import { copyFile, stat } from 'fs/promises'

// 3. 项目内部模块（相对路径）
import type { ToolUseContext } from '../../Tool.js'
import { buildTool } from '../../Tool.js'
import { getCwd } from '../../utils/cwd.js'

// 4. 类型导入（分开或合并，视库而定）
import type { Message } from '../../types/message.js'
```

## 特殊导入模式

### 特性标志导入

使用 Bun 的编译时特性标志进行条件导入：

```typescript
import { feature } from 'bun:bundle'

// 死代码消除 - 条件导入
const module = feature('KAIROS')
  ? require('./assistant/index.js')
  : null

// 条件逻辑
if (feature('COORDINATOR_MODE')) {
  // Coordinator 特定代码
}
```

**可用特性标志**：
- `KAIROS` - Assistant/Kairos 模式
- `KAIROS_DREAM` - Dream 功能
- `KAIROS_CHANNELS` - Channels 功能
- `COORDINATOR_MODE` - Coordinator 模式
- `TRANSCRIPT_CLASSIFIER` - Transcript 分类器
- `VOICE_MODE` - Voice 模式
- `AGENT_TRIGGERS` - Agent triggers
- `AGENT_TRIGGERS_REMOTE` - Remote agent triggers
- `WEB_BROWSER_TOOL` - Web browser tool
- `REVIEW_ARTIFACT` - Review artifact
- `BUILDING_CLAUDE_APPS` - Building Claude apps
- 等等...

### React Compiler 导入

组件使用 React Compiler 运行时：

```typescript
import { c as _c } from "react/compiler-runtime";

function MyComponent(props) {
  const $ = _c(3);  // Compiler 缓存
  // ...
}
```

### ESLint 抑制导入

用于 `require` 调用：

```typescript
/* eslint-disable @typescript-eslint/no-require-imports */
const module = require('./someModule.js')
/* eslint-enable @typescript-eslint/no-require-imports */
```

## 常见错误示例

### 错误 1：缺少 .js 扩展名

```typescript
// 错误 ✗
import { formatFileSize } from './utils/format'

// 正确 ✓
import { formatFileSize } from './utils/format.js'
```

### 错误 2：使用 .ts 扩展名

```typescript
// 错误 ✗
import { formatFileSize } from './utils/format.ts'

// 正确 ✓
import { formatFileSize } from './utils/format.js'
```

### 错误 3：类型未分离

```typescript
// 错误 ✗ - ToolUseContext 是类型
import { ToolUseContext } from '../../Tool.js'

// 正确 ✓
import type { ToolUseContext } from '../../Tool.js'
import { buildTool } from '../../Tool.js'
```

### 错误 4：路径别名问题

```typescript
// 项目有时使用 'src/' 路径别名
import { getCwd } from 'src/utils/cwd.js'  // 可接受

// 相对路径更明确
import { getCwd } from '../../utils/cwd.js'  // 推荐
```

## 路径约定

### 相对路径层级

```typescript
// 同级目录
import { helper } from './helper.js'

// 上级目录
import { parent } from '../parent.js'

// 多级上级
import { root } from '../../root.js'
import { deep } from '../../../deep/module.js'
```

### 目录导入

导入目录时指向 index 文件（隐式或显式）：

```typescript
// 隐式 index
import { something } from './commands/index.js'

// 显式指定
import { something } from './commands/index.js'  // 推荐，更明确
```

## Biome Lint 抑制

### 忽略导入排序

```typescript
// biome-ignore-all assist/source/organizeImports: 保持导入顺序
import { first } from './first.js'
import { second } from './second.js'  // 必须保持此顺序
```

### 忽略特定行

```typescript
// biome-ignore lint/correctness/useHookAtTopLevel: feature() 是编译时常量
const briefEnvEnabled = useMemo(() => isEnvTruthy(process.env.CLAUDE_CODE_BRIEF), []);
```

## 总结

1. **所有本地导入使用 `.js` 扩展名**（即使源文件是 `.ts`）
2. **类型导入使用 `import type`**，与常规导入分开
3. **特殊导入顺序不得重新排序**（带 `biome-ignore-all` 注释的文件）
4. **特性标志使用 `feature('FLAG_NAME')`** 进行条件导入
5. **相对路径优于路径别名**（更明确）
6. **遵循导入分组顺序**：外部依赖 → 内置模块 → 内部模块 → 类型导入