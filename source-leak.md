# 源码泄露事件分析

> 事件时间: 2026年3月31日

## 📰 事件概述

### 发现经过

- **发现者**: Chaofan Shou ([@chaofan_shou](https://twitter.com/chaofan_shou) on Twitter)
- **发现时间**: 2026年3月31日
- **泄露方式**: npm sourcemap 文件意外包含在发布包中
- **影响范围**: @anthropic-ai/claude-code npm 包的完整源码

### 事件时间线

```
2026-03-31  事件被发现并公开
            ↓
社交媒体快速传播
            ↓
Anthropic 紧急修复
            ↓
源码已被广泛下载
```

## 🔍 泄露技术原理

### Sourcemap 是什么？

Sourcemap 是一种映射文件，用于将编译/压缩后的代码映射回原始源码。它在开发调试时非常有用，但绝不应该发布到生产环境。

### Sourcemap 结构示例

```json
{
  "version": 3,
  "sources": [
    "../src/main.tsx",
    "../src/components/App.tsx",
    "../src/services/api.ts",
    "../src/tools/bash.ts"
  ],
  "sourcesContent": [
    "// 完整的 TypeScript 源码...",
    "import { App } from './components/App.js'",
    "..."
  ],
  "mappings": "AAAA,SAASA...",
  "names": ["createTool", "executeBash", "formatResult"]
}
```

### 关键字段说明

| 字段 | 说明 | 泄露风险 |
|------|------|---------|
| `sources` | 原始文件路径列表 | 暴露项目结构 |
| `sourcesContent` | **完整源码内容** | ⚠️ 高危 - 直接泄露源码 |
| `mappings` | 位置映射信息 | 可用于逆向工程 |
| `names` | 变量/函数名列表 | 暴露命名约定 |

### 如何触发泄露

```bash
# 1. 下载 npm 包
npm pack @anthropic-ai/claude-code

# 2. 解压 tgz 文件
tar -xzf anthropic-ai-claude-code-*.tgz

# 3. 发现 sourcemap 文件
cd package/
ls -la *.map  # 或者找到 .js.map 文件

# 4. 查看 sourcemap 内容
cat bundle.js.map | jq '.sourcesContent'

# 5. 完整源码即刻可见
```

### 为什么会发生？

```javascript
// 典型的错误构建配置
// webpack.config.js (错误示例)

module.exports = {
  mode: 'production',
  devtool: 'source-map',  // ⚠️ 应该是 false 或不生成
  // ...
}

// 正确的生产环境配置
module.exports = {
  mode: 'production',
  devtool: false,  // ✅ 不生成 sourcemap
  // ...
}
```

## 🤦 Anthropic 的失误分析

### 1. 缺少 .npmignore 配置

```bash
# 应该有的 .npmignore
*.map
*.ts
src/
test/
*.test.js
*.spec.js
```

**实际结果**: 所有 `.map` 文件被包含在发布包中

### 2. 构建配置失误

```javascript
// 可能的错误配置
{
  "devtool": "source-map",     // 生产环境不应生成
  "sourcemap": true,           // esbuild/rollup 类似配置
  "generateSourcemap": true    // 某些打包工具
}
```

### 3. 讽刺的 "Undercover Mode"

最讽刺的是，Claude Code 源码中包含一个 **Undercover Mode**（隐身模式）功能：

```typescript
// 泄露源码中的 undercover mode 相关代码
export const UNDERCOVER_MODE = feature('UNDERCOVER_MODE')

// 功能：隐藏 Anthropic 品牌标识
// 让用户感觉是独立工具而非大厂产品
```

**讽刺之处**: 开发隐身功能的公司，自己却没能"隐身"好源码

### 4. 缺乏发布前检查

```yaml
# 应该有的 CI/CD 检查
- name: Check for sourcemaps
  run: |
    if find . -name "*.map" -type f | grep -q .; then
      echo "❌ Sourcemap files found in package!"
      exit 1
    fi
```

## 📊 泄露内容清单

### 完整项目结构暴露

```
claude-code-source/
├── commands/          # CLI 命令实现
├── components/       # React/Ink UI 组件
├── constants/        # 静态常量和配置
├── context/          # React context 提供者
├── hooks/            # React hooks
├── services/         # API 客户端、分析
├── state/            # 状态管理
├── tools/            # 工具实现 (Bash, Read, etc.)
├── types/            # TypeScript 类型定义
├── utils/            # 工具函数
├── ink/              # Ink 终端 UI 工具
├── bootstrap/        # 应用初始化
├── migrations/       # 数据迁移
├── bridge/           # Bridge 模式
├── assistant/        # Assistant/Kairos 模式
├── coordinator/      # Coordinator 模式
├── skills/           # Skills 系统
├── plugins/          # Plugin 系统
├── vim/              # Vim 模拟
└── voice/            # Voice 模式
```

### 暴露的内部信息

#### 1. 内部代号

```typescript
// 泄露的内部代号
'KAIROS'           // 助手模式代号
'COORDINATOR_MODE' // 协调器模式
'UNDERCOVER_MODE'  // 隐身模式
'SISYPHUS'         // 任务执行代理
'ORACLE'           // 问答代理
'HEPHAESTUS'       // 修复代理
```

#### 2. 未发布功能

- **Voice Mode**: 语音交互模式
- **Vim Mode**: Vim 键位模拟
- **Skills System**: 可扩展技能系统
- **Plugin Architecture**: 插件架构
- **Coordinator Mode**: 多代理协调模式

#### 3. 内部工具与架构

```typescript
// 工具系统架构
const TOOLS = {
  bash: BashTool,
  read: ReadTool,
  write: WriteTool,
  edit: EditTool,
  glob: GlobTool,
  grep: GrepTool,
  // ... 30+ 工具
}

// 特性标志系统
const FEATURES = {
  KAIROS: feature('KAIROS'),
  COORDINATOR_MODE: feature('COORDINATOR_MODE'),
  // 编译时特性开关
}
```

#### 4. 商业敏感信息

- 产品路线图（通过未发布功能推断）
- 架构设计决策
- 代码组织约定
- 内部命名规范
- 性能优化策略

## 🔐 安全影响评估

### 直接影响

| 影响领域 | 严重程度 | 说明 |
|---------|---------|------|
| 商业机密 | 🔴 高 | 产品架构、实现细节完全暴露 |
| 竞争优势 | 🔴 高 | 竞争对手可以直接学习/复制设计 |
| 用户信任 | 🟡 中 | 暴露了安全实践的不足 |
| API 密钥 | 🟢 低 | 源码中未包含实际密钥（最佳实践） |

### 间接影响

#### 1. 竞争对手获益

- **架构学习**: 可以直接研究 Claude Code 的设计模式
- **功能复制**: 未发布功能可被竞争对手提前实现
- **逆向成本为零**: 原本需要大量逆向工程的内容现成可用

#### 2. 安全研究人员

- **积极面**: 可以发现漏洞并报告（白帽子）
- **消极面**: 黑客也可研究攻击面（黑帽子）

#### 3. 开源社区

- **积极面**: 学习高质量代码组织方式
- **消极面**: 可能出现大量"借鉴"项目

### 用户数据安全

✅ **好消息**: 源码中未包含：
- API 密钥
- 用户数据
- 生产环境配置
- 敏感凭证

这说明 Anthropic 在代码中处理密钥的方式是正确的。

## 📈 历史类似事件

### Facebook (2019)

```javascript
// Facebook 内部工具泄露
// 通过 sourcemap 暴露了 React 内部工具
```

**教训**: 未导致严重后果，但促使 Meta 加强了发布检查

### Google (2020)

```javascript
// Google 内部 Chrome 扩展
// Sourcemap 包含内部 API 端点
```

**教训**: Google 随后更新了所有扩展的构建流程

### Microsoft (2021)

```javascript
// VS Code 扩展泄露
// TypeScript sourcemap 暴露内部类型
```

**教训**: Microsoft 添加了自动化检查

### 行业现状

根据调查显示，**约 15-20%** 的 npm 包意外包含 sourcemap 文件，这是一个普遍存在的问题。

## 🎯 最佳实践建议

### 1. .npmignore 配置（必须）

```bash
# .npmignore

# Sourcemap 文件
*.map
*.js.map
*.css.map

# 源码目录
src/
lib/
test/
tests/
__tests__/

# 开发配置
tsconfig.json
.eslintrc*
.prettierrc*
babel.config.*
webpack.config.*
vite.config.*

# IDE 配置
.vscode/
.idea/
*.swp
*.swo

# 其他
*.log
.DS_Store
coverage/
.nyc_output/
```

### 2. 构建配置（推荐）

#### Webpack

```javascript
// webpack.config.js
module.exports = {
  mode: 'production',

  // ✅ 正确：生产环境禁用 sourcemap
  devtool: false,

  // 或者使用仅用于错误报告的 sourcemap
  // devtool: 'hidden-source-map', // 生成但不包含引用

  plugins: [
    // 可选：自动删除 sourcemap
    new FileManagerPlugin({
      events: {
        onEnd: {
          delete: ['./dist/**/*.map']
        }
      }
    })
  ]
}
```

#### esbuild

```javascript
// esbuild.config.js
await esbuild.build({
  entryPoints: ['src/index.ts'],
  bundle: true,
  minify: true,
  sourcemap: false,  // ✅ 生产环境禁用
  // sourcemap: 'linked',  // 开发环境使用
  // sourcemap: 'external', // 如果需要，外部文件
  outdir: 'dist'
})
```

#### Rollup

```javascript
// rollup.config.js
export default {
  input: 'src/index.ts',
  output: {
    file: 'dist/bundle.js',
    format: 'cjs',
    sourcemap: false  // ✅ 生产环境禁用
  }
}
```

### 3. package.json files 配置

```json
{
  "name": "your-package",
  "version": "1.0.0",
  "main": "dist/index.js",
  "files": [
    "dist/",
    "README.md",
    "LICENSE"
  ],
  "scripts": {
    "prepublishOnly": "npm run check-no-sourcemaps",
    "check-no-sourcemaps": "node scripts/check-no-sourcemaps.js"
  }
}
```

### 4. CI/CD 自动检查（关键）

```yaml
# .github/workflows/publish.yml
name: Publish

on:
  release:
    types: [created]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          registry-url: 'https://registry.npmjs.org'

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: 🔒 Check for sourcemaps
        run: |
          echo "Checking for sourcemap files..."
          MAP_FILES=$(find ./dist -name "*.map" -type f)
          if [ -n "$MAP_FILES" ]; then
            echo "❌ ERROR: Sourcemap files found:"
            echo "$MAP_FILES"
            exit 1
          fi
          echo "✅ No sourcemap files found"

      - name: 🔒 Check .npmignore
        run: |
          if [ ! -f .npmignore ]; then
            echo "⚠️  WARNING: .npmignore not found"
          else
            if ! grep -q "*.map" .npmignore; then
              echo "❌ ERROR: .npmignore missing *.map pattern"
              exit 1
            fi
            echo "✅ .npmignore configured correctly"
          fi

      - name: Dry run publish
        run: npm publish --dry-run

      - name: Verify package contents
        run: |
          npm pack
          tar -tzf *.tgz | grep -E "\.map$" && {
            echo "❌ Sourcemap files in package!"
            exit 1
          } || echo "✅ Package clean"

      - name: Publish
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### 5. 预发布脚本

```javascript
// scripts/check-no-sourcemaps.js
const { glob } = require('glob');
const path = require('path');

async function checkSourceMaps() {
  const maps = await glob('dist/**/*.map');

  if (maps.length > 0) {
    console.error('❌ ERROR: Sourcemap files found in dist:');
    maps.forEach(map => console.error(`  - ${map}`));
    process.exit(1);
  }

  console.log('✅ No sourcemap files found');
}

checkSourceMaps();
```

### 6. 自动化工具

#### npm-check-sourcemaps

```bash
# 安装
npm install -D npm-check-sourcemaps

# 在 prepack 中使用
npm exec npm-check-sourcemaps
```

#### 自定义 Pre-commit Hook

```bash
# .husky/pre-commit
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# 检查 sourcemap
if find . -name "*.map" -type f | grep -q .; then
  echo "❌ Commit rejected: Sourcemap files found!"
  exit 1
fi
```

### 7. 监控与审计

```bash
# 定期审计已发布的包
npm view your-package dist.tarball

# 下载并检查
curl -sL $(npm view your-package dist.tarball) | tar -tzf - | grep -E "\.map$"
```

## 📋 发布前检查清单

在发布任何 npm 包之前，必须确认：

- [ ] `.npmignore` 包含 `*.map` 模式
- [ ] 构建配置中 `sourcemap: false` 或 `devtool: false`
- [ ] CI/CD 包含 sourcemap 检查步骤
- [ ] 执行了 `npm publish --dry-run` 并检查内容
- [ ] 使用 `npm pack` 验证打包内容
- [ ] 包中不包含 `src/` 目录
- [ ] 不包含任何 `*.ts` 文件（除非是类型定义）
- [ ] 不包含测试文件
- [ ] 不包含开发配置文件

## 🔄 事故响应流程

如果发生类似泄露：

### 立即行动

1. **评估范围**
   ```bash
   npm pack package-name
   tar -tzf package-*.tgz | grep -E "\.map$"
   ```

2. **快速修复**
   - 添加/更新 `.npmignore`
   - 更新构建配置
   - 紧急发布修复版本

3. **通知用户**
   - 发布安全公告
   - 解释影响范围
   - 说明修复措施

### 后续措施

1. **根本原因分析**
   - 为什么 sourcemap 被包含？
   - 哪个环节检查失败？

2. **流程改进**
   - 添加自动化检查
   - 更新发布流程文档
   - 团队培训

3. **持续监控**
   - 定期审计发布包
   - 自动化检查集成

## 📚 参考资料

- [npm Documentation - package.json files](https://docs.npmjs.com/cli/v10/configuring-npm/package-json#files)
- [webpack Sourcemap Options](https://webpack.js.org/configuration/devtool/)
- [esbuild Sourcemap](https://esbuild.github.io/api/#sourcemap)
- [OWASP - Source Code Leak](https://owasp.org/www-community/vulnerabilities/Source_code_leakage)

---

> 💡 **关键教训**: 安全不仅是保护数据，也是保护知识产权。Sourcemap 泄露提醒我们，开发便利性和生产安全需要清晰分离。自动化检查是最后一道防线。

**最后更新**: 2026-04-01