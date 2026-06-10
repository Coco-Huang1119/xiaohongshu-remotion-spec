# 小红书竖版视频制作规范（Remotion）

适用于所有投放小红书的 1080×1920 竖版短视频。基于 FrontendDesignVideo、MCPSkillsVideo、MotionShowcaseVideo 三套视频实战提炼。

---

## 一、画布与安全区

```js
const WIDTH  = 1080;
const HEIGHT = 1920;
const FPS    = 30;

// 内容安全区
const L   = 140;   // 左（头像栏）
const R   = 140;   // 右（图标栏）
const TOP = 160;   // 上（状态栏）
const BOT = 240;   // 下（导航/点赞区）

const CONTENT_W = WIDTH - L - R;     // 800px
const CONTENT_H = HEIGHT - TOP - BOT; // 1520px（最大可用高度）
```

所有文字和图片必须在安全区内。背景装饰（渐变、幽灵字）可超出安全区。

---

## 一-A、配色方案

### 配色选择原则

**三套方案：深色两套 + 浅色一套**：

| 方案 | 底色 | 主色 | 副色 | 第三色 | 感受 |
|------|------|------|------|--------|------|
| **FD 方案**（深色，类比） | 深黑 `#030712` | 蓝 `#60a5fa` | 紫 `#a78bfa` | — | 稳定、统一 |
| **MCP 方案**（深色，对比） | 深黑 `#030712` | 靛 `#818cf8` | 翠 `#34d399` | 琥珀 `#f59e0b` | 丰富、动感 |
| **MS 方案**（浅色，Glass） | 浅紫白 `#E2E7F6` | 蓝紫 `#5B6EF5` | 紫 `#8B5CF6` | 青 `#06b6d4` | 清透、现代 |

选择依据：
- 步骤类视频（只区分奇偶） → FD 类比色够用
- 概念区分类（两个概念需要明显视觉分隔） → MCP 对比色更佳
- 三个以上角色需要颜色标识 → 必须用 MCP 三色方案
- **浅色系 / 白天感 / 产品截图类** → MS Glass 方案（深色背景会压制截图本身的色彩）

---

### FD 配色（类比色，蓝 + 紫）

```js
const BLUE    = "#60a5fa";   // rgba(96,165,250)   — 奇数步、主 accent
const PURPLE  = "#a78bfa";   // rgba(167,139,250)  — 偶数步、第二光晕
const BLUE_LT = "#93c5fd";   // 较浅版本，用于 eyebrow / 标签文字
const PUR_LT  = "#c4b5fd";   // 较浅版本，偶数步 eyebrow
const BG_TOP  = "#030712";
const BG_BOT  = "#080d1e";
```

**背景**：`radial-gradient(ellipse at 25% 20%, rgba(96,165,250,0.16) 0%, transparent 50%)` + `rgba(167,139,250,0.13)` 对角光晕

---

### MCP 配色（对比色，靛 + 翠 + 琥珀）

```js
const INDIGO  = "#818cf8";   // rgba(129,140,248)  — 主概念 A
const EMERALD = "#34d399";   // rgba(52,211,153)   — 主概念 B
const AMBER   = "#f59e0b";   // rgba(245,158,11)   — 洞见/隐喻/警示
const SLATE   = "#94a3b8";   // rgba(148,163,184)  — 中性/数据层
const BG_TOP  = "#030712";
const BG_BOT  = "#090e1c";
```

**背景**：`rgba(129,140,248,0.15)` 左上光晕 + `rgba(52,211,153,0.10)` 右下光晕（两种颜色双光晕使背景更丰富）

**三色功能分工**：
- `INDIGO` → 概念 A / 奇数场景 / 主要定义框
- `EMERALD` → 概念 B / 偶数场景 / 次要定义框
- `AMBER` → 「关键隐喻」「洞见」「警示」等情感高亮（克制使用，每场景最多出现一次）
- `SLATE` → 中性信息（数据层、背景说明）

**卡片左边框颜色交替规则**：同一场景内多卡片时，按顺序轮换 INDIGO → EMERALD → AMBER → SLATE。

---

### MS 配色（浅色 Glass Morphism，蓝紫 + 紫 + 青）

实战来源：MotionShowcaseVideo（IkigaiVideo 项目）

```js
const WF    = "#5B6EF5";   // rgba(91,110,245)   — 主 accent，标题渐变起点
const PURP  = "#8B5CF6";   // rgba(139,92,246)   — 副 accent，标题渐变终点
const TEAL  = "#06b6d4";   // rgba(6,182,212)    — 第三色，点缀
const AMBER = "#d97706";   // rgba(217,119,6)    — 洞见/警示（克制使用）
const INK   = "#1A1A2E";   // 正文色（深墨，替代白色）
const MUTED = "#64748B";   // 次要文字
const FAINT = "#94A3B8";   // 弱文字（作者署名等）
```

**与深色方案的关键差异：**

| 属性 | 深色方案（FD/MCP） | MS 浅色方案 |
|------|-------------------|------------|
| 正文色 | `#ffffff` | `INK = "#1A1A2E"` |
| 副文字 | `rgba(255,255,255,0.4–0.55)` | `MUTED = "#64748B"` |
| 标题关键词 | accent 色 `<span>` | `linear-gradient(WF→PURP)` + `WebkitBackgroundClip` |
| 卡片背景 | `rgba(主题色, 0.08–0.12)` | Glass：`rgba(255,255,255,0.40)` |
| 卡片边框 | `rgba(主题色, 0.25–0.30)` | `rgba(255,255,255,0.48)` |
| 幽灵字 glow | `[0.22, 0.50]` | 同样 `[0.22, 0.50]`（不能降低） |
| Badge 背景 | 主题色半透明 | `rgba(255,255,255,0.45)` + `backdropFilter` |

**Glass 卡片标准样式：**

```js
const GLASS = {
  background: "rgba(255,255,255,0.40)",
  backdropFilter: "blur(24px) saturate(190%)",
  WebkitBackdropFilter: "blur(24px) saturate(190%)",
  border: "1px solid rgba(255,255,255,0.48)",
  boxShadow: "0 8px 32px rgba(91,110,245,0.14), 0 1px 2px rgba(30,40,100,0.05), inset 0 1px 0 rgba(255,255,255,0.65)",
};
```

**标题渐变写法（封面大主标）：**

```jsx
// ✅ 正确 — 整个 span 用 linear-gradient + WebkitTextFillColor
<span style={{
  background: "linear-gradient(135deg, #5B6EF5, #8B5CF6)",
  WebkitBackgroundClip: "text",
  WebkitTextFillColor: "transparent",
  display: "inline-block",  // ← 必须，否则 clip 不生效
}}>关键词</span>

// ❌ 错误 — 用 color: WF（单色，没有渐变效果）
// ❌ 错误 — 逐字 <span> 配合 WebkitBackgroundClip（深色渐变 hack，浅色主题用不上）
```

**背景结构（MSBackground 实现模式）：**

```jsx
export const XxxBackground = () => {
  const frame = useCurrentFrame();
  const t = frame * 0.004;

  // 四角 blob 缓慢漂移（sin/cos 偏移 ±4–6%）
  const b1x = -5  + Math.sin(t * 1.1) * 6;
  const b1y = -10 + Math.cos(t * 0.7) * 5;
  const b2x = 108 + Math.cos(t * 0.9) * 5;
  const b2y = -8  + Math.sin(t * 1.3) * 4;
  // …b3, b4 同理

  const pulse = interpolate(Math.sin(frame * 0.025), [-1, 1], [0, 0.06]);

  return (
    <div style={{
      position: "absolute", inset: 0,
      background: `
        radial-gradient(ellipse 130% 80% at ${b1x}% ${b1y}%, rgba(167,139,250,${0.58 + pulse * 0.4}) 0%, transparent 52%),
        radial-gradient(ellipse 110% 70% at ${b2x}% ${b2y}%, rgba(91,110,245,${0.52 + pulse * 0.3}) 0%, transparent 50%),
        radial-gradient(ellipse 80%  60% at ${b3x}% ${b3y}%, rgba(96,165,250,${0.28 + pulse * 0.2}) 0%, transparent 50%),
        radial-gradient(ellipse 70%  50% at ${b4x}% ${b4y}%, rgba(192,132,252,${0.22 + pulse * 0.1}) 0%, transparent 50%),
        linear-gradient(160deg, #CDD5EF 0%, #E2E7F6 45%, #DDD9F4 100%)
      `,
    }}>
      {/* 22px dot grid（替代深色方案的 72px 线格）*/}
      <div style={{
        position: "absolute", inset: 0,
        backgroundImage: "radial-gradient(circle, rgba(91,110,245,0.08) 1px, transparent 1px)",
        backgroundSize: "22px 22px",
        pointerEvents: "none",
      }} />
    </div>
  );
};
```

**与深色背景规范的差异：**

| 参数 | 深色规范 | MS 浅色 |
|------|---------|---------|
| 底色 | `linear-gradient(158deg, #030712, #0d0800)` | `linear-gradient(160deg, #CDD5EF, #E2E7F6, #DDD9F4)` |
| 光晕强度 | 0.10–0.16 | 0.22–0.58（浅色底色需要更强光晕才能看出层次） |
| 网格类型 | 线格 `72px × 72px` | 点格 `22px × 22px`（线格在浅色背景上太重） |
| blob 数量 | 2 个静态光晕 | 4 个漂移 blob（增加动感） |
| AbsoluteFill 背景色 | 无需单独设置 | `<AbsoluteFill style={{ background: "#E2E7F6" }}>` 作 fallback |

---

### 第三色（Amber）使用规范

```jsx
// ✅ 正确用法 — 情感洞见框，克制
<div style={{ background: "rgba(245,158,11,0.08)", border: "1px solid rgba(245,158,11,0.3)", borderRadius: 16 }}>
  <div style={{ color: "#fcd34d", fontSize: 26 }}>关键隐喻</div>
  <div style={{ color: "#e2e8f0", fontSize: 36 }}>...</div>
</div>

// ❌ 错误 — 每张卡都用 amber，失去强调效果
```

---

## 一-B、背景规范（Background）

每套视频必须有对应的 `XxxBackground.jsx`，遵循以下固定结构：

```jsx
// ✅ 正确写法 — 单 div + CSS background 多渐变合并
export const XxxBackground = () => {
  const frame = useCurrentFrame();
  const pulse = interpolate(Math.sin(frame * 0.025), [-1, 1], [0, 0.04]);

  return (
    <div style={{
      position: "absolute", inset: 0,
      background: `
        radial-gradient(ellipse at 28% 22%, rgba(R,G,B,${0.15 + pulse}) 0%, transparent 50%),
        radial-gradient(ellipse at 74% 76%, rgba(R,G,B,${0.10 + pulse}) 0%, transparent 48%),
        linear-gradient(158deg, #030712 0%, #0d0800 100%)
      `,
    }}>
      <div style={{
        position: "absolute", inset: 0,
        backgroundImage: `
          linear-gradient(rgba(R,G,B,0.028) 1px, transparent 1px),
          linear-gradient(90deg, rgba(R,G,B,0.028) 1px, transparent 1px)
        `,
        backgroundSize: "72px 72px",
      }} />
    </div>
  );
};
```

**规则：**

| 元素 | 规格 |
|------|------|
| 渐变类型 | `radial-gradient(ellipse at X% Y%)` — **必须是 ellipse，不是 circle** |
| 光晕位置 | 两个，非对称：一个左上角区（20–30% / 18–25%），一个右下角区（70–78% / 72–80%） |
| 光晕半径 | `transparent 48–52%` — 覆盖面积大，柔和弥漫 |
| 底色 | `linear-gradient(155–160deg, #030712 0%, #0d0a0X 100%)` — 有轻微色调深度，不用纯色 |
| 网格线颜色 | 主题色，opacity 0.025–0.030，72×72px |
| 呼吸动画 | `pulse = interpolate(Math.sin(frame * 0.025), [-1, 1], [0, 0.04])` 加在第一个光晕 opacity 上 |

```
❌ 禁止：用独立 <div borderRadius: "50%"> 元素模拟光晕（效果平，不柔和）
❌ 禁止：用 AbsoluteFill 包裹 + background 纯色底（缺少深度）
```

---

## 二、字号规范

| 层级 | 字号 | 样式 | 用途 |
|------|------|------|------|
| 眉题 Eyebrow | 22–26px | monospace · letterSpacing 3–4 · 主题色淡色 | 场景标签，在主标题上方 |
| 主标题 Title | 48–72px | fontWeight 900 · 白色为主 | 场景主题 |
| 正文 Body | 36px | sans-serif | 主要内容，最小不低于此 |
| 副文字 Sub | 28–32px | rgba(255,255,255,0.4–0.55) | 补充说明 |
| 代码/标签 | 24–28px | monospace | 命令行、技术标签 |

**标题字号选取原则（重要）：**
1. 估算文字宽度：中文字符 ≈ `1em`，ASCII ≈ `0.6em`，空格 ≈ `0.28em`
2. 从 72px 开始往下试，找到能在 800px 单行显示的最大字号
3. 若最终选用字号 < 48px 才能单行，则允许自然换行（浏览器决定断行位置）
4. **禁止**用 `\n` + `whiteSpace: "pre-line"` 强制断行

```js
// 字宽估算参考
function estimateWidth(text, sizePx) {
  const zh = (text.match(/[\u4e00-\u9fa5]/g) || []).length;
  const en = text.length - zh;
  return zh * sizePx + en * sizePx * 0.6;
}
```

---

## 三、标题三层结构（内容场景）

```
眉题（Eyebrow）   →  22–26px · monospace · letterSpacing 4 · 主题色（透明度 0.6–0.8）or rgba(255,255,255,0.38)
                       marginBottom: 10–14px
主标题（Title）   →  48–72px · fontWeight 900 · #ffffff
                       关键词用 <span style={{ color: accentColor }}> 局部染色，整行不染色
副标题（Sub）     →  28–34px · rgba(255,255,255,0.4–0.55)
```

**颜色铁律：**
- 主标题整行**必须白色** `#ffffff`，accent 色只给关键词 `<span>`
- 眉题用当前场景主题色（适当降低透明度）
- 高亮行（叙事段落的结论）用左边框代替换色：
  ```js
  { borderLeft: "5px solid accentColor", paddingLeft: 24, color: "#ffffff" }
  ```

---

## 四、封面规范

封面不受"内容场景标题三层结构"约束，有自己的规范：

```
大幽灵字（装饰锚点）+ Badge pill(s) + 小副标 + 大主标 + 副说明 + 工具 pills + 作者
```

| 元素 | 规格 |
|------|------|
| 幽灵字 | 500–700px · color: transparent · WebkitTextStroke · 绝对居中 · sin() 呼吸 glow |
| Badge | 可多个横排，accent 色半透明背景 + 1px border + borderRadius 100 + monospace 26px · letterSpacing 3 |
| 小副标（上） | 32px · rgba(255,255,255,0.42) · letterSpacing 2 |
| 大主标 | 68–80px · fontWeight 900 · **关键词用渐变** `linear-gradient` + WebkitBackgroundClip |
| 副说明（下） | 32–36px · rgba(255,255,255,0.5) |
| 工具 pills | 列出视频涉及的工具，rgba(255,255,255,0.06) 背景 · monospace 24px |
| 作者 | 24–26px · rgba(255,255,255,0.28) · letterSpacing 2 |

幽灵字完整规范：
```jsx
// glow 动画 — 范围固定 [0.22, 0.50]，频率 0.05
const glow = interpolate(Math.sin(frame * 0.05), [-1, 1], [0.22, 0.50]);

// 幽灵字 div
<div style={{
  fontSize: 500–700,              // 根据字符选择：数字/字母 500–680，符号 600–700
  fontWeight: 900,
  color: "transparent",
  WebkitTextStroke: "2px rgba(R,G,B,0.06–0.07)",  // 主题色，极低透明度
  lineHeight: 1,
  fontFamily: "monospace",
  opacity: interpolate(p3, [0, 1], [0, 1]),
  transform: `scale(${interpolate(p3, [0, 1], [0.75, 1])})`,  // 从 0.75 弹出
  filter: `drop-shadow(0 0 80px rgba(R,G,B,${glow * 0.25–0.30}))`,
  userSelect: "none",
  marginTop: 80,  // 稍微下移，避免与顶部内容重叠
}} />
```

| 参数 | 值 |
|------|----|
| glow 范围 | `[0.22, 0.50]` — 不能低于 0.22（否则发光太弱） |
| scale 起点 | `0.75`（轻弹 spring `damping:14, stiffness:130`） |
| drop-shadow 半径 | `80px` |
| WebkitTextStroke | 主题色 `rgba(R,G,B,0.06–0.07)` |

---

## 四-B、Step 场景规范（步骤类内容场景）

凡是有 STEP 01 / STEP 02… 编号的内容场景，必须加**大背景幽灵数字**作为视觉锚点。

### 大背景数字（Ghost Step Number）

```jsx
{/* 大背景幽灵数字 — 绝对定位，内容层之下 */}
<div style={{
  position: "absolute",
  right: -20,          // 向右略微出血（允许超出安全区）
  bottom: BOT + 60,    // 距底部导航区上方
  fontSize: 380,
  fontWeight: 900,
  fontFamily: "monospace",
  color: "transparent",
  WebkitTextStroke: "2px rgba(96,165,250,0.07)",  // 主题色，极低透明
  lineHeight: 1,
  userSelect: "none",
  opacity: 0.9,
}} >
  {stepNum.toString().padStart(2, "0")}  {/* "01" "02" … */}
</div>
```

**规则：**

| 参数 | 值 |
|------|----|
| 字号 | 360–400px（2位数字不超出 1080px 宽） |
| 位置 | `right: -20`（略出血）+ `bottom: BOT + 40–80` |
| 颜色 | `transparent` + `WebkitTextStroke: "2px rgba(96,165,250,0.07)"` |
| 幽灵数字内容 | 零填充两位：`"01"` `"02"` … 不用圆圈数字 |
| 动画 | 不加动画（静态），内容层动画已足够 |

```
❌ 禁止：用 ①②③ 圆圈字符（字号受限，无法做大背景效果）
❌ 禁止：幽灵数字加 opacity 动画（会与前景内容动画冲突，变乱）
✅ 正确：纯静态，绝对定位在背景与内容层之间
```

### Step Header 模式（标题区标准写法）

```jsx
{/* Step badge + 数字 + 总数 */}
<div style={{ display: "flex", alignItems: "center", gap: 16, marginBottom: 14 }}>
  <span style={{
    background: "rgba(96,165,250,0.14)",
    border: "1px solid #60a5fa55",
    borderRadius: 100, padding: "6px 22px",
    color: "#60a5fa", fontSize: 22, letterSpacing: 3, fontFamily: "monospace",
  }}>STEP {stepNum.toString().padStart(2, "0")}</span>
  <span style={{
    color: "rgba(255,255,255,0.22)", fontSize: 22, fontFamily: "monospace",
  }}>/ {totalSteps}</span>
</div>
```

### 进度点（底部 Progress Dots）

```jsx
<div style={{
  position: "absolute", bottom: 100, left: 0, right: 0,
  display: "flex", justifyContent: "center", gap: 12,
}}>
  {Array.from({ length: totalSteps }).map((_, i) => (
    <div key={i} style={{
      width: i === currentIndex ? 36 : 9,
      height: 9, borderRadius: 5,
      background: i === currentIndex ? accentColor : "rgba(255,255,255,0.14)",
    }} />
  ))}
</div>
```

---

## 五、间距与 Margin 规范

### 5-A 场景容器

```js
// 内容场景（顶部对齐）
{ position: "absolute", top: TOP, left: L, right: L, display: "flex", flexDirection: "column", gap: 24 }

// CTA / 封面（垂直居中）
{ position: "absolute", top: TOP, bottom: BOT, left: L, right: L, display: "flex", flexDirection: "column", justifyContent: "center", gap: 24 }
```

### 5-B 标题块内部

| 元素 | margin |
|------|--------|
| 眉题 → 主标题 | `marginBottom: 10–14px` |
| 主标题 → 副说明 | `marginTop: 14–18px` |
| 标题块整体 → 第一个内容元素 | 由外层 `gap: 24` 控制，不额外加 margin |

### 5-C 流式元素间距

| 位置 | 值 | 说明 |
|------|----|------|
| 列表项之间 | `gap: 24`（外层 flex） | 步骤/卡片之间 |
| 叙事行之间 | `marginBottom: 18–20px` | Hook 场景段落行 |
| 叙事段 → 总结框 | 额外 `<div style={{ height: 44–52px }} />` 分隔 | 避免视觉粘连 |
| 卡片内 label → 内容 | `marginBottom: 10–14px` | 卡片内部小标 → 正文 |
| 卡片内 内容 → 补充 | `marginTop: 8–12px` | 正文 → 副文字 |

### 5-D 封面内部间距

```js
// 从上到下的 marginBottom
badge pills      → marginBottom: 28px
小副标（上）     → marginBottom: 18px  （在主标题内）
主标题           → marginBottom: 16px  （标题 div 自身）
副说明（下）     → (由外层 gap: 28 控制)
工具 pills       → marginTop: 36px, marginBottom: 44px
```

### 5-E 卡片 Padding

| 卡片类型 | padding |
|----------|---------|
| 标准信息卡（正文级） | `"22–26px 28–34px"` |
| 小提示卡（tip/warning） | `"18–20px 24–26px"` |
| 代码块 | `"22px 26px"` |
| 大强调卡（CTA 框） | `"26px 34px"` |

---

## 六、布局规则

**顶到底流式**（禁止中间留大空白）：
```jsx
<div style={{
  position: "absolute",
  top: TOP, left: L, right: L,   // 不设 bottom
  display: "flex", flexDirection: "column", gap: 24,
}}>
```

- 不用 `bottom: BOT` 固定元素到底部，会造成内容中间出现大空洞
- CTA 等需要垂直居中的场景例外，用 `top + bottom + justifyContent: "center"`
- 元素间 gap 统一 24–30px

---

## 七、图片与视频规范（布局前必验高度）

```jsx
import { Img, Video, staticFile } from "remotion";
// 图片/视频统一放 public/ 目录

// ① 全宽图（等比，不裁剪）— 首选，铺满内容区
<div style={{ borderRadius: 14, overflow: "hidden", boxShadow: "0 16px 48px rgba(0,0,0,0.55), 0 0 0 1px rgba(255,255,255,0.07)" }}>
  <Img src={staticFile("xxx.png")} style={{ width: CONTENT_W, display: "block" }} />
</div>

// ② 限宽居中图（仅当图片高度太大、需要压缩时）
<div style={{ display: "flex", justifyContent: "center" }}>
  <div style={{ borderRadius: 14, overflow: "hidden", border: "1px solid rgba(255,255,255,0.08)" }}>
    <Img src={staticFile("xxx.png")} style={{ width: 700, display: "block" }} />
  </div>
</div>

// ③ 视频（渲染必须用 OffthreadVideo，不能用 Video）
//
//    ⚠️ CRITICAL 1: 用 <OffthreadVideo> 不用 <Video>
//    <Video> 依赖浏览器实时解码，.mov/.mp4 格式可能触发 delayRender 28s 超时报错。
//    <OffthreadVideo> 逐帧独立解码，不会超时，是 Remotion 渲染的正确选择。
//    注意：OffthreadVideo 不支持 startFrom prop，用外层 Sequence from= 控制偏移。
//
//    ⚠️ CRITICAL 2: Sequence 必须加 layout="none"
//    Sequence 默认渲染 AbsoluteFill（position:absolute;inset:0），放在 flex 容器里
//    会脱离文档流，导致视频完全不可见。

<div style={{ borderRadius: 14, overflow: "hidden", border: "1px solid rgba(255,255,255,0.08)" }}>
  <Sequence from={startDelay} layout="none">
    <OffthreadVideo
      src={staticFile("xxx.mov")}
      volume={0}
      style={{ width: VIDEO_W, display: "block" }}
    />
  </Sequence>
</div>

// ❌ 两种错误写法
<Video src={...} />           // 会触发 delayRender 超时
<Sequence from={90}>          // 缺少 layout="none"，视频不可见
  <OffthreadVideo ... />
</Sequence>
```

### 视频宽度铁律

**视频宽度必须等于同一场景中图片的宽度。** 不允许图片 700px、视频 500px 这种不匹配。

```js
// ✅ 正确：图片和视频用同一个宽度常量
const MEDIA_W = 700;  // 统一定义在场景顶部
// ...
<Img src={staticFile("blog.png")} style={{ width: MEDIA_W, display: "block" }} />
// ...
<Video src={staticFile("pdf.mov")} style={{ width: MEDIA_W, display: "block" }} volume={0} />

// ❌ 错误：图片 700 视频 500，视频看起来特别小
<Img src={...} style={{ width: 700 }} />
<Video src={...} style={{ width: 500 }} />   // ← 禁止
```

若视频按目标宽度渲染后高度超出布局，应**缩小 MEDIA_W**，而不是让视频单独变小。

### 竖版视频（ratio < 1）专项规则

横向录屏（ratio > 1）几乎可以用全宽（700–800px）。
**竖版录屏（如手机录屏、1180×1366、ratio ≈ 0.86）高度远超宽度，必须先算高度预算再定宽度。**

```js
// 竖版视频宽度计算流程
const VIDEO_RATIO = vid_w / vid_h;   // 例如 1180/1366 = 0.864（< 1 = 竖版）

// 先算该场景已占用的高度（粗估）
const usedH = TOP + titleBlock + gaps + imageH + cardH + bottomPad;
// usedH = 160 + 102 + (4*24) + 430 + 120 + 240 = 1148

const budgetH = 1920 - usedH;  // 可用于视频的高度 = 1920 - 1148 = 772

// 视频宽度 = 高度预算 × ratio（向下取整到 10px 的倍数）
const VIDEO_W = Math.floor((budgetH * VIDEO_RATIO) / 10) * 10;
// 772 * 0.864 = 667 → 取 660px

// 验算：实际渲染高度
const rendered_h = Math.round(VIDEO_W / VIDEO_RATIO);  // 660 / 0.864 = 764px ≤ 772 ✓
```

**经验值**：竖版视频（ratio 0.8–1.0）在内容丰富的场景，通常 `width: 400–500px` 较安全；空旷场景可到 600px。

### 图片边距铁律

**禁止**在 `justifyContent: "center"` 容器内使用小于 CONTENT_W 的宽度，除非有明确的高度限制原因。优先使用全宽（`width: CONTENT_W`），避免图片两侧出现大量空白。

```js
// 决策流程：
// 1. 先按 CONTENT_W（800）渲染，算 rendered_h = Math.round(CONTENT_W / ratio)
// 2. 若 rendered_h 在布局中合理 → 全宽
// 3. 若 rendered_h 太高（> 600px）→ 缩小到 700px 或 650px，居中
// 4. 禁止低于 600px，除非场景中有 3 列等分排列
```

**布局前必做的高度验算：**
```js
// 在写代码前先用 python/node 算好
const rendered_h = Math.round(display_w / (img_w / img_h));

// 所有元素叠加总高度 <= 1520
// title(106) + gap(24) + content... + rendered_h <= 1520
```

- 全宽图不加 `height` 属性，让浏览器按比例渲染
- 对于截图类图片（界面截图），加 `borderRadius: 14 + overflow: "hidden"` 包裹
- **禁止** `objectFit: "cover"` 截图（除非是展示型背景）

### 横屏录屏在竖版画布中的完整显示规范

**场景**：把横向 demo 录屏（如 Playground 演示、网页截录）嵌入竖版视频，要求不裁剪、不变形。

#### Step 0：先用 ffprobe 查尺寸

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height \
  -of default=noprint_wrappers=1 public/xxx.mp4
```

在写任何代码前必须执行，不能凭感觉猜比例。

#### Step 1：用 `aspectRatio` 锁定容器，`objectFit: fill` 填满

```jsx
// ✅ 正确 — 容器宽高比 = 视频真实宽高比，fill 不变形也不裁剪
<div style={{
  width: "100%",                     // 在 padding L=140 的父容器内
  aspectRatio: "4538 / 2160",        // 替换成实际 width/height
  borderRadius: 18, overflow: "hidden",
  position: "relative",
}}>
  <OffthreadVideo
    src={staticFile("xxx.mp4")}
    style={{ width: "100%", height: "100%", objectFit: "fill" }}
  />
</div>

// ❌ 错误 — flex: 1 撑满容器 + objectFit: contain → 视频四周出现大量空白
<div style={{ flex: 1, display: "flex", alignItems: "center" }}>
  <Video style={{ maxWidth: "100%", maxHeight: "100%", objectFit: "contain" }} />
</div>

// ❌ 错误 — height: auto 在 Remotion Video 组件上不生效，高度塌陷
<Video style={{ width: "100%", height: "auto" }} />
```

**原理**：`aspectRatio` 让 div 自动按比例确定高度，`objectFit: fill` 在比例已对齐的容器里等价于无损填充。

#### Step 2：超宽视频（ratio > 2）在竖版画布中高度有限

超宽横屏（如 4538×2160，ratio ≈ 2.1）嵌入 800px 内容区后，视频高度仅约 **381px**，竖版画布剩余空间较多。

**填空策略**：视频下方追加实质性内容，不要留白：

```
[Eyebrow] [Case number + Title]
[描述 — 2 行]
[Video — aspectRatio 锁定，宽 800px，高约 381px]
[「我说的 Prompt」卡片]     ← 展示实际用的提示词
[「可调参数」pills 行]       ← 列出 Playground 中可调的参数名
```

```jsx
// Prompt 卡片示例
<div style={{
  marginLeft: L, marginRight: L,
  background: "rgba(255,255,255,0.50)",
  backdropFilter: "blur(20px)",
  border: "1.5px solid rgba(14,165,233,0.22)",
  borderRadius: 16, padding: "16px 20px",
}}>
  <div style={{ color: SKY, fontSize: 20, fontFamily: "monospace", letterSpacing: 2, marginBottom: 8 }}>
    我说的 Prompt →
  </div>
  <div style={{ color: INK, fontSize: 22, fontFamily: "monospace", lineHeight: 1.65 }}>
    <span style={{ color: SKY }}>❝</span> {PROMPT} <span style={{ color: SKY }}>❞</span>
  </div>
</div>

// 可调参数 pills
<div style={{ paddingLeft: L, display: "flex", gap: 10, flexWrap: "wrap", alignItems: "center" }}>
  <span style={{ color: MUTED, fontSize: 22, fontFamily: "sans-serif" }}>可调参数：</span>
  {PARAMS.map((p, i) => (
    <span key={i} style={{
      background: "rgba(14,165,233,0.12)",
      border: "1px solid rgba(14,165,233,0.30)",
      borderRadius: 100, padding: "5px 16px",
      color: SKY, fontSize: 22, fontFamily: "monospace",
    }}>{p}</span>
  ))}
</div>
```

#### Step 3：视频必须用 `OffthreadVideo`（已在 ⚠️ CRITICAL 1 中说明）

超大尺寸文件（如 4K 横屏）用 `<Video>` 必然触发 `delayRender` 28 秒超时。`<OffthreadVideo>` 逐帧解码，无此问题。`loop` / `muted` prop 在 `OffthreadVideo` 上无效，渲染时由 Remotion 控制。

---

## 八、动画规范

```js
// ① 标准弹簧（无回弹，最常用）
spring({ frame: frame - delay, fps, config: { damping: 200 }, durationInFrames: 20–22 })

// ② 轻弹（封面大元素，有回弹感）
spring({ frame: frame - delay, fps, config: { damping: 14, stiffness: 130 }, durationInFrames: 28 })
```

**入场动效模板：**
```js
// 向上出现（标题/卡片）
opacity: interpolate(p, [0, 1], [0, 1]),
transform: `translateY(${interpolate(p, [0, 1], [24, 0])}px)`,

// 从左划入（列表项/步骤）
opacity: interpolate(p, [0, 1], [0, 1]),
transform: `translateX(${interpolate(p, [0, 1], [-18, 0])}px)`,
```

**Stagger 间隔参考：**
| 场景 | 间隔 |
|------|------|
| 步骤列表 | 16–20f |
| 卡片/信息块 | 18–22f |
| 封面多元素 | 16f（badge→标题→pills→作者） |

**禁止** CSS `transition` / `animation` / `keyframes`，全部用 `useCurrentFrame + spring`。

---

## 九、卡片样式参考

```js
// 主题信息卡（蓝/紫/绿）
{
  background: "rgba(129,140,248, 0.08–0.12)",
  border: "1px solid rgba(129,140,248, 0.25–0.3)",
  borderRadius: 14–18,
  padding: "20–26px 28–34px",
}

// 高亮渐变卡（CTA / 重点）
{
  background: "linear-gradient(135deg, rgba(A,0.12), rgba(B,0.08))",
  border: "1px solid rgba(色, 0.28)",
}

// 警示卡（amber）
{
  background: "rgba(245,158,11, 0.07)",
  border: "1px solid rgba(245,158,11, 0.25)",
}

// 深色代码卡
{
  background: "rgba(6,8,22, 0.92)",
  border: "1px solid rgba(129,140,248, 0.25)",
}

// 左边框强调条
{
  borderLeft: "4–5px solid accentColor",
  borderRadius: 14,
  paddingLeft: 28,
}
```

---

## 十、转场规范

```js
import { TransitionSeries, linearTiming } from "@remotion/transitions";
import { fade } from "@remotion/transitions/fade";
import { slide } from "@remotion/transitions/slide";

const T = 20; // 转场帧数（固定）

// 封面 → Hook         : fade
// 内容场景之间         : slide({ direction: "from-right" })
// 最后内容 → CTA      : fade
```

总帧数计算：
```js
const TOTAL_RAW = Object.values(S).reduce((a, b) => a + b, 0);
const TOTAL     = TOTAL_RAW - NUM_TRANSITIONS * T;
```

---

## 十一、CTA 场景规范

结构（顶到底，`justifyContent: "center"`）：

```
① 眉题 + 主论点
   眉题：26px monospace · accentColor · letterSpacing 3
   主句：46px · fontWeight 700 · 白色 + 关键词染色

② Insight 框
   主题色 border · 34px 正文 · 说明核心洞见

③ 互动框（渐变 border）
   提问 or 下一期预告 · 34px
   CTA 行动号召：36px · fontWeight 700 · accentColor + emoji

④ Hashtag pills
   rgba(255,255,255,0.05) 背景 · monospace 22–26px

⑤ 作者署名
   rgba(255,255,255,0.24) · 24px · letterSpacing 2 · 居中
```

---

## 十二、场景时长参考

| 场景类型 | 时长 | 说明 |
|----------|------|------|
| 封面 | 5s = 150f | |
| Hook（纯文字叙事） | 8s = 240f | |
| 概念解释（文字为主） | 8–9s = 240–270f | |
| 类比/关系（卡片流） | 6–7s = 180–210f | |
| 发现/操作步骤 | 7–8s = 210–240f | |
| 带图场景（1–2张） | 8s = 240f | 留足看图时间 |
| 带图场景（3+张） | 9s = 270f | |
| CTA | 7s = 210f | |

---

## 十三、文件结构约定

```
src/
  {VideoName}Video.jsx      ← 主合成（TransitionSeries 组装）
  {prefix}scenes/
    {Prefix}Background.jsx  ← 背景（渐变+网格+动态效果）
    {Prefix}Cover.jsx
    {Prefix}Hook.jsx
    {Prefix}[SceneName].jsx
    {Prefix}CTA.jsx
public/
  *.png / *.jpg             ← 所有图片（用 staticFile() 引用）
```

主合成导出 `TOTAL_FRAMES` 常量供 Root.jsx 使用：
```js
export const MY_TOTAL_FRAMES = Object.values(S).reduce((a,b)=>a+b,0) - NUM_T * T;
```
