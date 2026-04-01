# Claude Code 源码深度分析

> **声明**: 本文档基于 2026年3月31日 从 npm registry 泄露的 Claude Code 源码进行分析。所有信息均来自公开源码，仅用于技术学习和研究目的。

---

## 📋 项目概述

Claude Code 是 Anthropic 开发的 AI 编码助手工具，采用现代化的技术栈构建，具有完整的工具系统、命令系统和状态管理。

### 技术栈

| 组件 | 技术 |
|------|------|
| **运行时** | Bun |
| **UI 框架** | Ink (CLI 版 React) |
| **编译器** | Bun bundler (支持死代码消除) |
| **类型系统** | TypeScript (品牌类型、Zod v4) |
| **状态管理** | Zustand-like store |
| **文档引擎** | docsify |

### 代码规模

- **主入口文件**: 785KB (`main.tsx`)
- **目录数量**: 100+ 个模块目录
- **工具数量**: 40+ 个工具
- **命令数量**: 50+ 个 CLI 命令
- **特性标志**: 35+ 编译时标志 + 50+ 运行时标志

---

## 🎯 文档导航

本文档站点采用分层组织，由浅入深：

### 第一层：架构分析

了解 Claude Code 的整体设计：

- **[核心架构](architecture/core.md)** - 分层架构、启动流程、设计模式
- **[启动流程](architecture/startup.md)** - 详细的10步初始化过程
- **[依赖关系](architecture/dependencies.md)** - 模块依赖、循环依赖解决方案
- **[模块划分](architecture/modules.md)** - 目录结构、模块职责

### 第二层：系统详解

深入核心子系统：

- **[工具系统](systems/tools.md)** - 40+ 工具、buildTool 模式、权限检查
- **[命令系统](systems/commands.md)** - 50+ CLI 命令、注册机制
- **[状态管理](systems/state.md)** - 双层状态、Zustand-like store
- **[权限系统](systems/permissions.md)** - 权限模式、规则匹配、风险分类

### 第三层：隐藏功能

揭秘未公开的特性：

- **[Buddy 宠物系统](hidden/buddy.md)** - Tamagotchi 电子宠物、18种物种
- **[KAIROS 常驻助手](hidden/kairos.md)** - 长期记忆、Daily log 模式
- **[Dream 记忆整合](hidden/dream.md)** - 3重门控、4阶段整合
- **[Coordinator 多代理](hidden/coordinator.md)** - 多代理编排、任务调度
- **[Undercover 模式](hidden/undercover.md)** - Anthropic 内部模式
- **[ULTRAPLAN 远程规划](hidden/ultraplan.md)** - CCR 容器、30分钟思考

### 第四层：特性标志

理解内外部差异：

- **[编译时标志](features/compile-time.md)** - `feature()` 函数、死代码消除
- **[运行时标志](features/runtime.md)** - GrowthBook 集成、动态配置
- **[内外部差异](features/internal-external.md)** - `USER_TYPE='ant'` 专属功能

### 第五层：附录参考

快速查询手册：

- **[命名规范](appendix/naming.md)** - 类型、组件、函数命名约定
- **[导入风格](appendix/imports.md)** - `.js` 扩展名、类型导入分离
- **[完整工具列表](appendix/tool-list.md)** - 所有工具的详细表格
- **[完整命令列表](appendix/command-list.md)** - 所有 CLI 命令
- **[内部代号列表](appendix/codenames.md)** - 代码中的神秘代号
- **[Beta 特性列表](appendix/betas.md)** - 未发布的功能开关

---

## 🔍 关键发现

### 1. 隐藏功能系统

Claude Code 包含多个未公开的隐藏功能：

#### 🐾 Buddy 宠物系统

一个完整的 Tamagotchi 电子宠物系统：
- **18 种物种**：从普通到传说级（Dragon, Phoenix 等）
- **确定性生成**：基于 seed 的可复现生成
- **触发条件**：累计输出达到阈值时自动出现
- **文件路径**：`buddy/` 目录完整实现

#### 🤖 KAIROS 常驻助手

长期记忆和上下文保持系统：
- **Daily Log 记录**：自动记录每日活动
- **夜间整合**：配合 Dream 系统整理记忆
- **Feature Flags 控制**：`KAIROS`, `KAIROS_LOG_MEMORY`
- **文件路径**：`assistant/` 目录

#### 💭 Dream 记忆整合

类似人类睡眠的记忆整合机制：
- **3 重门控**：检查条件、时间间隔、执行权限
- **4 阶段流程**：读取、处理、整合、写入
- **Fork 执行**：独立进程避免阻塞主程序
- **文件路径**：`services/autoDream/`

#### 🎭 Coordinator 多代理模式

多代理协作系统：
- **角色分工**：Coordinator 编排 + Worker 执行
- **Scratchpad 共享**：代理间通信机制
- **Feature Flag**：`COORDINATOR_MODE`
- **文件路径**：`coordinator/`

#### 🕵️ Undercover 模式

Anthropic 内部员工的特殊模式：
- **激活条件**：邮箱后缀检测
- **功能差异**：禁用部分企业相关提示
- **企业文化**：揭示了 Anthropic 的内部文化
- **文件路径**：`utils/undercover.ts`

#### 🚀 ULTRAPLAN 远程规划

在 CCR 容器中执行长时间思考：
- **思考窗口**：30 分钟深度规划
- **Teleport 回传**：结果返回主进程
- **使用场景**：复杂任务的长程规划
- **文件路径**：`services/ultraplan.ts`

### 2. 内部代号揭秘

源码中隐藏了大量富有想象力的内部代号：

| 代号 | 含义 | 作用 |
|------|------|------|
| **Sisyphus** | 希腊神话：推石上山者 | 持续执行任务的代理 |
| **Prometheus** | 希腊神话：盗火者 | 规划和创建任务的代理 |
| **Hephaestus** | 希腊神话：锻造之神 | 代码构建和修复代理 |
| **Metis** | 希腊神话：智慧女神 | 知识检索代理 |
| **Momus** | 希腊神话：嘲笑之神 | 代码审查代理 |
| **Oracle** | 神谕者 | 预测和预判代理 |
| **Kairos** | 希腊语：恰当时机 | 常驻助手模式 |
| **Dream** | 梦境 | 记忆整合系统 |
| **Buddy** | 伙伴 | 电子宠物系统 |

### 3. 编译时特性控制

Claude Code 使用 Bun bundler 的编译时特性标志实现死代码消除：

```typescript
// 条件导入 - 未启用的功能完全不会被打包
const buddyModule = feature('BUDDY')
  ? require('./buddy/index.js')
  : null

// 条件逻辑 - 不满足条件的分支会被完全移除
if (feature('KAIROS')) {
  // 只有启用 KAIROS 时才存在
  startAssistantMode()
}
```

**关键特性标志**（部分）：
- `BUDDY` - 宠物系统
- `KAIROS` - 常驻助手
- `DREAM` - 记忆整合
- `COORDINATOR_MODE` - 多代理模式
- `VOICE_MODE` - 语音模式
- `BRIDGE_MODE` - Bridge 模式

### 4. Anthropic 内部文化

从源码注释和字符串中可以窥见 Anthropic 的企业文化：

#### 用户类型区分

```typescript
// 内部员工标识
USER_TYPE='ant'  // Anthropic employee
USER_TYPE='user' // External user
```

#### 企业价值观体现

- **安全第一**：多层权限检查、风险评估系统
- **迭代快速**：Feature flags 快速切换、A/B 测试集成
- **代码质量**：品牌类型防止错误、Zod 运行时验证
- **工程文化**：神话代号命名、宠物系统体现趣味性

#### 内部功能

Anthropic 内部员工享有：
- Undercover 模式（隐藏企业相关提示）
- 更快的特性启用
- 内部测试功能

---

## 📚 文档结构

```
claude-code-analysis/
├── index.html              # docsify 站点入口
└── docs/
    ├── README.md           # 本文档
    ├── source-leak.md      # 源码泄露事件分析
    ├── architecture/       # 架构分析
    │   ├── core.md
    │   ├── startup.md
    │   ├── dependencies.md
    │   └── modules.md
    ├── systems/            # 系统详解
    │   ├── tools.md
    │   ├── commands.md
    │   ├── state.md
    │   └── permissions.md
    ├── hidden/             # 隐藏功能
    │   ├── buddy.md
    │   ├── kairos.md
    │   ├── dream.md
    │   ├── coordinator.md
    │   ├── undercover.md
    │   └── ultraplan.md
    ├── features/           # 特性标志
    │   ├── compile-time.md
    │   ├── runtime.md
    │   └── internal-external.md
    └── appendix/           # 附录参考
        ├── naming.md
        ├── imports.md
        ├── tool-list.md
        ├── command-list.md
        ├── codenames.md
        └── betas.md
```

---

## 🚀 快速开始

### 本地浏览

1. **启动静态服务器**：

```bash
cd claude-code-analysis
bun serve . --port 8000
# 或使用 Python
python -m http.server 8000
```

2. **打开浏览器**：

访问 [http://localhost:8000](http://localhost:8000)

### 搜索功能

使用搜索框快速定位文档内容（支持模糊搜索）

### 代码高亮

所有代码块自动语法高亮，支持：
- TypeScript/JavaScript
- Bash
- JSON
- Markdown

---

## 📖 原始资料

本文档基于以下原始资料：

1. **泄露源码**：2026-03-31 npm registry 泄露的完整源码
2. **Kuber's Blog**：[Claude Code 源码泄露分析](https://kuberlog.com/blog/claude-code-source-code-leak/)
3. **源码文件**：`main.tsx` (785KB) 及相关模块

---

## 🤝 贡献

这是静态分析文档，不接受贡献。如有疑问或发现错误，请参考原始源码。

---

## ⚖️ 法律声明

本文档仅供技术学习和研究使用。所有信息均来自公开泄露的源码，不包含任何敏感信息（API keys、用户数据等）。请遵守当地法律法规，不得用于非法用途。

---

**开始探索**: 建议从 [核心架构](architecture/core.md) 开始，或直接跳转到感兴趣的 [隐藏功能](hidden/buddy.md) 章节。