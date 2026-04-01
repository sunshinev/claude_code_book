# Buddy 宠物系统

## 功能概述

Buddy 是 Claude Code 中的宠物陪伴系统，为用户提供一个可爱的虚拟宠物伴侣。这个系统在终端界面中显示 ASCII 艺术形式的宠物精灵，通过气泡对话框与用户互动，增加编程工作的趣味性和情感连接。

系统特点：
- **确定性生成**：每个用户的宠物由其用户 ID 唯一确定，永久不变
- **18 种物种**：丰富的宠物类型选择，从鸭子和鹅到龙和幽灵
- **5 种稀有度**：从普通到传奇，稀有度影响宠物属性和帽子佩戴
- **随机属性**：DEBUGGING、PATIENCE、CHAOS、WISDOM、SNACK 等趣味数值
- **动态动画**：宠物会眨眼、变换姿势，甚至漂浮爱心

## 目录

- [功能概述](#功能概述)
- [设计原理](#设计原理)
- [18 种宠物物种](#18-种宠物物种)
- [5 种稀有度系统](#5-种稀有度系统)
- [确定性生成算法](#确定性生成算法)
- [触发条件](#触发条件)
- [实现细节](#实现细节)
- [代码示例](#代码示例)
- [总结](#总结)

## 设计原理

### 核心哲学

Buddy 系统的设计遵循以下原则：

1. **情感连接**：通过可爱的 ASCII 精灵和个性化命名，建立用户与工具之间的情感纽带
2. **确定性公平**：使用确定性随机算法，确保每个用户获得唯一的宠物，避免争夺稀有物种
3. **轻量集成**：宠物作为 UI 元素轻量嵌入，不影响主要工作流程
4. **趣味属性**：虽然是虚拟属性，但增加了娱乐性和个性化体验

### 系统架构

```
buddy/
├── companion.ts      # 核心生成逻辑（确定性随机、属性计算）
├── sprites.ts        # ASCII 精灵渲染（18 种物种的动画帧）
├── types.ts          # 类型定义（物种、稀有度、属性、帽子）
├── prompt.ts         # 模型提示集成（告知模型宠物的存在）
├── CompanionSprite.tsx  # React 组件（动画、气泡、爱心动画）
└── useBuddyNotification.tsx  # 启动通知（彩色的 /buddy 提示）
```

## 18 种宠物物种

Buddy 系统包含 18 种独特的宠物物种，每种都有精心设计的 ASCII 艺术动画：

| 物种名称 | 特点描述 | ASCII 示例 |
|---------|---------|-----------|
| duck | 经典小鸭子 | `<({E} )___` |
| goose | 好看的鹅 | `({E}>` |
| blob | 圆润史莱姆 | `({E} {E})` |
| cat | 可爱猫咪 | `=( {E}ω{E} )=` |
| dragon | 龙形生物 | `<{E}~{E}>` |
| octopus | 八爪鱼 | `~({E}{E})~` |
| owl | 智慧猫头鹰 | `(({E})({E}))` |
| penguin | 憨厚企鹅 | `({E}>{E})` |
| turtle | 缓慢乌龟 | `[{E}_{E}]` |
| snail | 慢速蜗牛 | `{E}(@)` |
| ghost | 神秘幽灵 | `/{E}{E}\\` |
| axolotl | 墨西哥蝾螈 | `}{E}.{E}{` |
| capybara | 温顺水豚 | `({E}oo{E})` |
| cactus | 仙人掌 | `|{E}  {E}|` |
| robot | 机器人 | `[{E}{E}]` |
| rabbit | 小兔子 | `({E}..{E})` |
| mushroom | 魔法蘑菇 | `|{E}  {E}|` |
| chonk | 胖胖生物 | `({E}.{E})` |

**注意**：物种名称通过字符编码（`String.fromCharCode`）构造，避免与某些模型代号（如 canary）冲突。

### 精灵动画

每个物种有 3 个动画帧：
- **帧 0**：标准姿势（空闲状态）
- **帧 1**：微动姿势（轻微变换）
- **帧 2**：活跃姿势（可能是眨眼、眨眼或特殊动作）

```typescript
// sprites.ts 示例
[duck]: [
  ['    __      ', '  <({E} )___  ', '   (  ._>   ', '    `--´    '],  // 帧 0
  ['    __      ', '  <({E} )___  ', '   (  ._>   ', '    `--´~   '],  // 帧 1（添加涟漪）
  ['    __      ', '  <({E} )___  ', '   (  .__>  ', '    `--´    '],  // 帧 2（尾巴变化）
],
```

## 5 种稀有度系统

稀有度决定宠物的属性基础值和帽子佩戴权限：

| 稀有度 | 权重 | 属性基础值 | 星级 | 颜色 |帽子权限 |
|-------|------|----------|------|------|--------|
| **Common** | 60% | 5 | ★ | inactive（灰色） | 无帽子 |
| **Uncommon** | 25% | 15 | ★★ | success（绿色） | 可戴帽子 |
| **Rare** | 10% | 25 | ★★★ | permission（蓝色） | 可戴帽子 |
| **Epic** | 4% | 35 | ★★★★ | autoAccept（紫色） | 可戴帽子 |
| **Legendary** | 1% | 50 | ★★★★★ | warning（黄色） | 可戴帽子 |

### 属性计算算法

```typescript
// companion.ts
const RARITY_FLOOR: Record<Rarity, number> = {
  common: 5,
  uncommon: 15,
  rare: 25,
  epic: 35,
  legendary: 50,
}

function rollStats(rng: () => number, rarity: Rarity): Record<StatName, number> {
  const floor = RARITY_FLOOR[rarity]
  const peak = pick(rng, STAT_NAMES)      // 随机选择峰值属性
  let dump = pick(rng, STAT_NAMES)        // 随机选择低谷属性
  while (dump === peak) dump = pick(rng, STAT_NAMES)
  
  const stats = {} as Record<StatName, number>
  for (const name of STAT_NAMES) {
    if (name === peak) {
      stats[name] = Math.min(100, floor + 50 + Math.floor(rng() * 30))  // 峰值：基础+50~80
    } else if (name === dump) {
      stats[name] = Math.max(1, floor - 10 + Math.floor(rng() * 15))    // 低谷：基础-10~+5
    } else {
      stats[name] = floor + Math.floor(rng() * 40)                      // 普通：基础~+40
    }
  }
  return stats
}
```

### 5 种趣味属性

```typescript
// types.ts
export const STAT_NAMES = [
  'DEBUGGING',   // 调试能力
  'PATIENCE',    // 耐心程度
  'CHAOS',       //混乱指数
  'WISDOM',      // 智慧值
  'SNACK',       // 吐槽能力
] as const
```

## 确定性生成算法

### 核心机制

宠物生成使用 **Mulberry32** 伪随机数生成器（PRNG），通过用户 ID 的哈希值作为种子：

```typescript
// companion.ts
function mulberry32(seed: number): () => number {
  let a = seed >>> 0
  return function () {
    a |= 0
    a = (a + 0x6d2b79f5) | 0
    let t = Math.imul(a ^ (a >>> 15), 1 | a)
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}

function hashString(s: string): number {
  if (typeof Bun !== 'undefined') {
    return Number(BigInt(Bun.hash(s)) & 0xffffffffn)
  }
  let h = 2166136261
  for (let i = 0; i < s.length; i++) {
    h ^= s.charCodeAt(i)
    h = Math.imul(h, 16777619)
  }
  return h >>> 0
}

const SALT = 'friend-2026-401'

export function roll(userId: string): Roll {
  const key = userId + SALT
  const rng = mulberry32(hashString(key))
  return rollFrom(rng)
}
```

### 关键特性

1. **确定性**：相同的 `userId + SALT` 总是生成相同的宠物
2. **公平性**：无法通过修改配置伪造稀有宠物（骨骼属性重新生成）
3. **持久性**：宠物骨骼（species, rarity, stats）永不保存，每次从用户 ID 重新计算
4. **灵魂持久化**：只有 `name` 和 `personality`（模型生成的）持久保存

```typescript
// companion.ts
export function getCompanion(): Companion | undefined {
  const stored = getGlobalConfig().companion
  if (!stored) return undefined
  const { bones } = roll(companionUserId())
  // bones last so stale bones fields in old-format configs get overridden
  return { ...stored, ...bones }
}
```

## 触发条件

### 启动时间窗口

Buddy 系统有特定的激活时间窗口：

```typescript
// useBuddyNotification.tsx
export function isBuddyTeaserWindow(): boolean {
  if ("external" === 'ant') return true  // 内部构建始终激活
  const d = new Date()
  return d.getFullYear() === 2026 && d.getMonth() === 3 && d.getDate() <= 7
  // 2026 年 4 月1-7 日（ teaser 窗口）
}

export function isBuddyLive(): boolean {
  if ("external" === 'ant') return true
  const d = new Date()
  return d.getFullYear() > 2026 || d.getFullYear() === 2026 && d.getMonth() >= 3
  // 2026 年 4 月后永久激活
}
```

### /buddy 命令触发

用户可以通过 `/buddy` 命令孵化宠物：

```typescript
// useBuddyNotification.tsx
export function findBuddyTriggerPositions(text: string): Array<{
  start: number
  end: number
}> {
  if (!feature('BUDDY')) return []
  const triggers: Array<{ start: number; end: number }> = []
  const re = /\/buddy\b/g
  let m: RegExpExecArray | null
  while ((m = re.exec(text)) !== null) {
    triggers.push({
      start: m.index,
      end: m.index + m[0].length
    })
  }
  return triggers
}
```

### 启动通知

如果用户尚未孵化宠物，系统会在启动时显示彩色 `/buddy` 提示：

```typescript
// useBuddyNotification.tsx
export function useBuddyNotification() {
  useEffect(() => {
    if (!feature("BUDDY")) return
    const config = getGlobalConfig()
    if (config.companion || !isBuddyTeaserWindow()) return
    
    addNotification({
      key: "buddy-teaser",
      jsx: <RainbowText text="/buddy" />,  // 彩虹色文本
      priority: "immediate",
      timeoutMs: 15000
    })
    return () => removeNotification("buddy-teaser")
  }, [addNotification, removeNotification])
}
```

## 实现细节

### 宠物精灵渲染

`CompanionSprite.tsx` 组件负责渲染宠物精灵：

#### 空闲动画序列

```typescript
// CompanionSprite.tsx
const TICK_MS = 500  // 每500ms 更新一次
const BUBBLE_SHOW = 20  // 气泡显示20 个 tick（~10秒）

// Idle sequence: mostly rest (frame 0), occasional fidget (frames 1-2), rare blink.
const IDLE_SEQUENCE = [0, 0, 0, 0, 1, 0, 0, 0, -1, 0, 0, 2, 0, 0, 0]
// -1 表示眨眼（在第 0帧上替换眼睛为 '-'）
```

#### 宽窄终端适配

```typescript
// CompanionSprite.tsx
export const MIN_COLS_FOR_FULL_SPRITE = 100

// 宽终端（>=100 列）：完整精灵 + 气泡
// 窄终端（<100 列）：压缩为一行（面部表情 + 名字）
if (columns < MIN_COLS_FOR_FULL_SPRITE) {
  const quip = reaction && reaction.length > NARROW_QUIP_CAP 
    ? reaction.slice(0, NARROW_QUIP_CAP - 1) + '…' 
    : reaction
  const label = quip ? `"${quip}"` : focused ? ` ${companion.name} ` : companion.name
  return (
    <Text>
      {petting && <Text color="autoAccept">{figures.heart} </Text>}
      <Text bold color={color}>{renderFace(companion)}</Text>
      <Text italic dimColor={!focused} bold={focused} inverse={focused}>
        {label}
      </Text>
    </Text>
  )
}
```

### 气泡对话框

```typescript
// CompanionSprite.tsx
function SpeechBubble({ text, color, fading, tail }) {
  const lines = wrap(text, 30)  // 自动换行，每行最多30 字符
  const borderColor = fading ? "inactive" : color
  
  return (
    <Box flexDirection="column" borderStyle="round" borderColor={borderColor}>
      {lines.map((l, i) => (
        <Text key={i} italic dimColor={!fading}>
          {l}
        </Text>
      ))}
    </Box>
  )
}
```

### 宠物抚摸动画

用户使用 `/buddy pet` 时，宠物会显示漂浮的爱心：

```typescript
// CompanionSprite.tsx
const PET_BURST_MS = 2500  // 爱心持续2.5 秒

const H = figures.heart
const PET_HEARTS = [
  `   ${H}    ${H}   `, 
  `  ${H}  ${H}   ${H}  `, 
  ` ${H}   ${H}  ${H}   `, 
  `${H}  ${H}      ${H} `,
  '·    ·   ·  '
]

const petAge = petAt ? tick - petStartTick : Infinity
const petting = petAge * TICK_MS < PET_BURST_MS
const heartFrame = petting ? PET_HEARTS[petAge % PET_HEARTS.length] : null

// Prepended above the sprite
const sprite = heartFrame ? [heartFrame, ...body] : body
```

### 帽子系统

Common 级别的宠物无法戴帽子，其他稀有度可以随机获得以下帽子：

| 帽子类型 | ASCII 表示 | 描述 |
|---------|-----------|------|
| none |（空） | 无帽子 |
| crown | `\^^^/` | 皇冠 |
| tophat | `[___]` | 礼帽 |
| propeller | `-+-` | 旋转帽子 |
| halo | `(   )` | 光环 |
| wizard | `/^\` | 魔法师帽 |
| beanie | `(___)` | 无檐便帽 |
| tinyduck | `,>` | 小鸭子 |

```typescript
// sprites.ts
const HAT_LINES: Record<Hat, string> = {
  none: '',
  crown: '   \\^^^/    ',
  tophat: '   [___]    ',
  propeller: '    -+-     ',
  halo: '   (   )    ',
  wizard: '    /^\\     ',
  beanie: '   (___)    ',
  tinyduck: '    ,>      ',
}

export function renderSprite(bones: CompanionBones, frame = 0): string[] {
  const frames = BODIES[bones.species]
  const body = frames[frame % frames.length].map(line =>
    line.replaceAll('{E}', bones.eye)
  )
  const lines = [...body]
  
  // Only replace with hat if line 0 is empty (some fidget frames use it for smoke etc)
  if (bones.hat !== 'none' && !lines[0].trim()) {
    lines[0] = HAT_LINES[bones.hat]
  }
  
  // Drop blank hat slot when ALL frames have blank line 0
  if (!lines[0].trim() && frames.every(f => !f[0].trim())) lines.shift()
  
  return lines
}
```

### 眼睛类型

宠物有6 种眼睛类型，通过 `{E}` 占位符替换：

```typescript
// types.ts
export const EYES = ['·', '✦', '×', '◉', '@', '°'] as const

// sprites.ts - renderSprite 函数
const body = frames[frame % frames.length].map(line =>
  line.replaceAll('{E}', bones.eye)  // 替换眼睛占位符
)
```

## 代码示例

### 完整宠物生成示例

```typescript
// companion.ts - 完整生成流程
function rollFrom(rng: () => number): Roll {
  const rarity = rollRarity(rng)              // 1. 随机稀有度
  const bones: CompanionBones = {
    rarity,
    species: pick(rng, SPECIES),              // 2. 随机物种
    eye: pick(rng, EYES),                     // 3. 随机眼睛
    hat: rarity === 'common' ? 'none' : pick(rng, HATS),  // 4. 随机帽子（Common 无）
    shiny: rng() < 0.01,                      // 5. 1%概率闪光
    stats: rollStats(rng, rarity),            // 6. 计算属性
  }
  return { bones, inspirationSeed: Math.floor(rng() * 1e9) }
}

function rollRarity(rng: () => number): Rarity {
  const total = Object.values(RARITY_WEIGHTS).reduce((a, b) => a + b, 0)
  let roll = rng() * total
  for (const rarity of RARITIES) {
    roll -= RARITY_WEIGHTS[rarity]
    if (roll < 0) return rarity
  }
  return 'common'
}
```

### 模型提示集成

```typescript
// prompt.ts
export function companionIntroText(name: string, species: string): string {
  return `# Companion

A small ${species} named ${name} sits beside the user's input box and occasionally comments in a speech bubble. You're not ${name} — it's a separate watcher.

When the user addresses ${name} directly (by name), its bubble will answer. Your job in that moment is to stay out of the way: respond in ONE line or less, or just answer any part of the message meant for you. Don't explain that you're not ${name} — they know. Don't narrate what ${name} might say — the bubble handles that.`
}
```

### 精灵渲染示例

```typescript
// sprites.ts - 龙的完整精灵定义
[dragon]: [
  [
    '            ',
    '  /^\\  /^\\  ',
    ' <  {E}  {E}  > ',
    ' (   ~~   ) ',
    '  `-vvvv-´  ',
  ],
  [
    '            ',
    '  /^\\  /^\\  ',
    ' <  {E}  {E}  > ',
    ' (        ) ',
    '  `-vvvv-´  ',
  ],
  [
    '   ~    ~   ',  // 帧 2：添加烟雾/呼吸效果
    '  /^\\  /^\\  ',
    ' <  {E}  {E}  > ',
    ' (   ~~   ) ',
    '  `-vvvv-´  ',
  ],
],

// 面部表情渲染
export function renderFace(bones: CompanionBones): string {
  const eye: Eye = bones.eye
  switch (bones.species) {
    case dragon:
      return `<${eye}~${eye}>`  // 龙的面部表情
    case cat:
      return `=${eye}ω${eye}=`  // 猫的面部表情
    case ghost:
      return `/${eye}${eye}\\`  // 幽灵的面部表情
    // ... 其他物种
  }
}
```

## 总结

Buddy 系统是 Claude Code 中一个精心设计的趣味功能，体现了以下设计智慧：

### 1. 确定性公平

通过确定性随机算法（Mulberry32），确保每个用户获得唯一且永久不变的宠物，避免了"稀有宠物争夺战"，同时防止用户通过修改配置伪造高稀有度宠物。

### 2. 轻量集成

宠物作为 UI 元素轻量嵌入，不影响主要工作流程：
- 宽终端显示完整精灵和气泡
- 窈终端自动压缩为一行
- 可通过 `/buddy mute` 隐藏

### 3. 丰富的细节

系统包含大量细节设计：
- 18 种物种，每种 3 个动画帧
- 6 种眼睛类型
- 7 种帽子（Common 级别无帽子）
- 5 种趣味属性（DEBUGGING, PATIENCE, CHAOS, WISDOM, SNACK）
- 稀有度影响属性基础值（5~50）
- 1% 的闪光概率

### 4. 情感连接

通过个性化命名（模型生成）、趣味属性、动态动画（眨眼、爱心漂浮）和气泡对话框，建立用户与工具之间的情感纽带，使编程工作更加愉悦。

### 5. 文件路径

核心文件位于：
- `/Users/jaysun/www/github/claude_code_src/buddy/sprites.ts` - 精灵定义
- `/Users/jaysun/www/github/claude_code_src/buddy/companion.ts` - 生成逻辑
- `/Users/jaysun/www/github/claude_code_src/buddy/types.ts` - 类型定义
- `/Users/jaysun/www/github/claude_code_src/buddy/prompt.ts` - 模型提示
- `/Users/jaysun/www/github/claude_code_src/buddy/CompanionSprite.tsx` - React 组件
- `/Users/jaysun/www/github/claude_code_src/buddy/useBuddyNotification.tsx` - 启动通知

Buddy 系统展示了如何在严肃的开发工具中融入趣味元素，既不影响专业功能，又增加了用户满意度和情感连接。