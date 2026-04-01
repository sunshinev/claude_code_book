# 完整命令列表

本文档列出 Claude Code 中的所有 CLI 命令（Commands），提供命令名称、用途、参数和文件位置。

## 概述

Claude Code 提供丰富的 slash 命令系统，用于执行各种操作。命令数量超过 50 个，通过 `/command` 语法在 REPL 中调用。

## 命令分类总览

| 分类 | 命令数量 | 主要功能 |
|------|---------|---------|
| 会话管理 | 8 | Session、历史、重命名、退出 |
| Git/PR | 4 | Commit、PR、分支、推送 |
| 配置/设置 | 6 | Config、MCP、权限、主题 |
| 开发工具 | 5 | Init、Vim、IDE、终端设置 |
| 调试/分析 | 4 | Stats、Usage、Heapdump、Insights |
| 用户交互 | 4 | Feedback、Help、Release-notes、BTW |
| 网络/远程 | 5 | Bridge、Remote-env、Remote-setup |
| 任务管理 | 2 | Tasks、Agents |
| 其他 | 20+ | Compact、Memory、Voice、Fast 等 |

## 完整命令列表

### 会话管理命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/session` | Session 管理 | `list`, `read`, `search`, `info` | `commands/session/index.ts` |
| `/rename` | 重命名 Session | `[name]` | `commands/rename/index.ts` |
| `/copy` | 复制 Session | 无 | `commands/copy/index.ts` |
| `/thinkback` | 回溯思考 | 无 | `commands/thinkback/index.ts` |
| `/thinkback-play` | 回溯播放 | 无 | `commands/thinkback-play/index.ts` |
| `/rewind` | 回退会话 | `[steps]` | `commands/rewind/index.ts` |
| `/exit` | 退出 REPL | 无 | `commands/exit/index.ts` |
| `/clear` | 清除内容 | `conversation`, `caches` | `commands/clear/index.ts` |

### Git/PR 命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/commit` | Git Commit | `[message]` | `commands/commit.ts` |
| `/pr` | 创建 Pull Request | 无 | `commands/commit-push-pr.ts` |
| `/branch` | 分支操作 | `[branch-name]` | `commands/branch/index.ts` |
| `/pr-comments` | 查看 PR 评论 | 无 | `commands/pr_comments/index.ts` |

### 配置/设置命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/config` | 配置管理 | `get`, `set`, `list` | `commands/config/index.ts` |
| `/mcp` | MCP 管理 | `add`, `remove`, `list` | `commands/mcp/index.ts` |
| `/permissions` | 权限设置 | `[rule]` | `commands/permissions/index.ts` |
| `/theme` | 主题切换 | `[theme-name]` | `commands/theme/index.ts` |
| `/keybindings` | 键绑定配置 | 无 | `commands/keybindings/index.ts` |
| `/output-style` | 输出风格 | `[style]` | `commands/output-style/index.ts` |

### 开发工具命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/init` | 初始化项目 | 无 | `commands/init.ts` |
| `/init-verifiers` | 初始化验证器 | 无 | `commands/init-verifiers.ts` |
| `/vim` | Vim 模式切换 | `on`, `off` | `commands/vim/index.ts` |
| `/ide` | IDE 集成 | 无 | `commands/ide/index.ts` |
| `/terminal-setup` | 终端设置 | 无 | `commands/terminalSetup/index.ts` |

### 调试/分析命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/stats` | 统计信息 | 无 | `commands/stats/index.ts` |
| `/usage` | 使用量统计 | 无 | `commands/usage/index.ts` |
| `/extra-usage` | 详细使用量 | 无 | `commands/extra-usage/index.ts` |
| `/heapdump` | 内存堆转储 | 无 | `commands/heapdump/index.ts` |
| `/insights` | 代码洞察 | 无 | `commands/insights.ts` |

### 用户交互命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/help` | 帮助信息 | `[command]` | `commands/help/index.ts` |
| `/feedback` | 提供反馈 | `[message]` | `commands/feedback/index.ts` |
| `/release-notes` | 发布说明 | 无 | `commands/release-notes/index.ts` |
| `/btw` | 额外提示 | 无 | `commands/btw/index.ts` |

### 网络/远程命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/bridge` | Bridge 模式 | `[action]` | `commands/bridge-kick.ts` |
| `/remote-env` | 远程环境 | `[action]` | `commands/remote-env/index.ts` |
| `/remote-setup` | 远程设置 | 无 | `commands/remote-setup/index.ts` |
| `/desktop` | Desktop 集成 | 无 | `commands/desktop/index.ts` |
| `/mobile` | Mobile 集成 | 无 | `commands/mobile/index.ts` |

### 任务管理命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/tasks` | 任务列表 | 无 | `commands/tasks/index.ts` |
| `/agents` | Agent 列表 | 无 | `commands/agents/index.ts` |

### 登录/认证命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/login` | 登录 | 无 | `commands/login/index.ts` |
| `/logout` | 登出 | 无 | `commands/logout/index.ts` |
| `/install-github-app` | 安装 GitHub App | 无 | `commands/install-github-app/index.ts` |
| `/install-slack-app` | 安装 Slack App | 无 | `commands/install-slack-app/index.ts` |

### 内存/记忆命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/memory` | Memory 管理 | `add`, `list`, `clear` | `commands/memory/index.ts` |
| `/compact` | 压缩对话 | 无 | `commands/compact/index.ts` |
| `/context` | 上下文管理 | `show`, `clear` | `commands/context/index.ts` |

### 文件/目录命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/add-dir` | 添加工作目录 | `[path]` | `commands/add-dir/index.ts` |
| `/files` | 文件列表 | 无 | `commands/files/index.ts` |
| `/diff` | 显示差异 | 无 | `commands/diff/index.ts` |

### 模型/版本命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/model` | 切换模型 | `[model-name]` | `commands/model/index.ts` |
| `/version` | 显示版本 | 无 | `commands/version.ts` |
| `/upgrade` | 升级版本 | 无 | `commands/upgrade/index.ts` |
| `/passes` | Passes 管理 | 无 | `commands/passes/index.ts` |

### 特殊模式命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/review` | Review 模式 | `[options]` | `commands/review.ts` |
| `/ultraplan` | Ultraplan 模式 | 无 | `commands/ultraplan.tsx` |
| `/advisor` | Advisor 模式 | 无 | `commands/advisor.ts` |
| `/brief` | Brief 模式 | 无 | `commands/brief.ts` |
| `/fast` | Fast 模式 | 无 | `commands/fast/index.ts` |
| `/plan` | Plan 模式 | 无 | `commands/plan/index.ts` |

### Voice/Vim 命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/voice` | Voice 模式 | `on`, `off` | `commands/voice/index.ts` |
| `/vim` | Vim 模式 | `on`, `off` | `commands/vim/index.ts` |

### Hooks/Skills 命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/hooks` | Hooks 管理 | `add`, `list`, `remove` | `commands/hooks/index.ts` |
| `/skills` | Skills 管理 | `list`, `install` | `commands/skills/index.ts` |
| `/reload-plugins` | 重载插件 | 无 | `commands/reload-plugins/index.ts` |

### Chrome/Web 命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/chrome` | Chrome 集成 | 无 | `commands/chrome/index.ts` |

### 其他命令

| 命令名称 | 用途 | 参数 | 文件路径 |
|---------|------|------|---------|
| `/tag` | 标签管理 | `[tag]` | `commands/tag/index.ts` |
| `/export` | 导出数据 | `[format]` | `commands/export/index.ts` |
| `/sandbox-toggle` | Sandbox 切换 | `on`, `off` | `commands/sandbox-toggle/index.ts` |
| `/rate-limit-options` | 速率限制选项 | 无 | `commands/rate-limit-options/index.ts` |
| `/privacy-settings` | 隐私设置 | 无 | `commands/privacy-settings/index.ts` |
| `/stickers` | Stickers 管理 | 无 | `commands/stickers/index.ts` |
| `/security-review` | 安全审查 | 无 | `commands/security-review.ts` |

## Bundled Skills (内置 Skills)

Skills 是可加载的命令/技能模块：

| Skill 名称 | 用途 | 文件路径 |
|-----------|------|---------|
| `/batch` | 批量执行 | `skills/bundled/batch.js` |
| `/debug` | 调试模式 | `skills/bundled/debug.js` |
| `/keybindings` | 键绑定 Skill | `skills/bundled/keybindings.js` |
| `/lorem-ipsum` | Lorem Ipsum | `skills/bundled/loremIpsum.js` |
| `/remember` | 记忆 Skill | `skills/bundled/remember.js` |
| `/simplify` | 简化 Skill | `skills/bundled/simplify.js` |
| `/skillify` | Skillify | `skills/bundled/skillify.js` |
| `/stuck` | Stuck 帮助 | `skills/bundled/stuck.js` |
| `/update-config` | 更新配置 | `skills/bundled/updateConfig.js` |
| `/verify` | 验证 Skill | `skills/bundled/verify.js` |
| `/dream` | Dream 模式 | `skills/bundled/dream.js` (KAIROS gated) |
| `/loop` | Loop 循环 | `skills/bundled/loop.js` (AGENT_TRIGGERS gated) |
| `/hunter` | Hunter 模式 | `skills/bundled/hunter.js` (REVIEW_ARTIFACT gated) |
| `/schedule-remote-agents` | 调度远程 Agent | `skills/bundled/scheduleRemoteAgents.js` |
| `/claude-api` | Claude API Skill | `skills/bundled/claudeApi.js` |
| `/run-skill-generator` | Skill 生成器 | `skills/bundled/runSkillGenerator.js` |

## 命令调用示例

```bash
# 会话管理
/session list
/session read ses_abc123
/rename my-session

# Git 操作
/commit
/branch feature-xyz

# 配置
/config get apiProvider
/mcp add server-name
/permissions allow Bash(git *)

# 开发工具
/init
/vim on
/terminal-setup

# 调试
/stats
/usage
/heapdump

# 模型切换
/model claude-sonnet-4-5
/version

# 特殊模式
/review
/compact
/brief
/fast
```

## 命令参数说明

### Session 子命令

| 子命令 | 说明 |
|-------|------|
| `list` | 列出所有 Session |
| `read [id]` | 读取指定 Session |
| `search [query]` | 搜索 Session |
| `info [id]` | 获取 Session 信息 |

### Config 子命令

| 子命令 | 说明 |
|-------|------|
| `get [key]` | 获取配置值 |
| `set [key] [value]` | 设置配置值 |
| `list` | 列出所有配置 |

### MCP 子命令

| 子命令 | 说明 |
|-------|------|
| `add [server]` | 添加 MCP 服务器 |
| `remove [server]` | 移除 MCP 服务器 |
| `list` | 列出 MCP 服务器 |

### Hooks 子命令

| 子命令 | 说明 |
|-------|------|
| `add [hook]` | 添加 Hook |
| `list` | 列出 Hooks |
| `remove [id]` | 移除 Hook |

## 总结

1. **命令总数超过 50+**，涵盖会话、Git、配置、开发、调试等领域
2. **命令通过 `/command` 语法调用**
3. **许多命令有子命令**（如 session、config、mcp）
4. **Skills 是可加载的命令模块**，提供扩展能力
5. **某些 Skills/Skills 受特性标志控制**（如 dream、loop）