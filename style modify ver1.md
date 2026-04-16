# Tab Out — 深色像素风设计修改文档

## Style Modify ver1

---

## 一、修改概述

将 Tab Out 从**暖色纸质笔记本风格**重塑为**深色像素风（Dark Pixel / Retro Terminal）**风格。

### 设计关键词

Retro Terminal × Cyberpunk × 8-bit Console

### 核心理念

用户每次打开新标签页，就像启动了一台老式游戏机或接入了一个赛博朋克世界的终端。所有视觉元素服务于"像素精准 + 霓虹呼吸"的美学。

---

## 二、色彩系统变更

### 2.1 背景层级（原 → 新）

| 语义 | 原值 | 新值 | 用途 |
|------|------|------|------|
| 最深背景 | `--paper` #f8f5f0 | `--bg-void` #0a0a0f | 页面底色 |
| 卡片区域 | — | `--bg-deep` #12121a | 卡片区域背景 |
| 卡片/面板 | `--card-bg` #fffdf9 | `--bg-surface` #1a1a26 | 卡片/面板背景 |
| 悬浮态 | — | `--bg-raised` #22222e | 悬浮/激活态背景 |
| 高亮行 | — | `--bg-highlight` #2a2a3a | 高亮行/选中态 |

### 2.2 文字层级（原 → 新）

| 语义 | 原值 | 新值 |
|------|------|------|
| 主文字 | `--ink` #1a1613 | `--text-primary` #e0e0e8 |
| 次要文字 | `--muted` #9a918a | `--text-secondary` #8888a0 |
| 辅助文字 | — | `--text-muted` #555570 |
| 极淡文字 | — | `--text-ghost` #3a3a52 |

### 2.3 边框（原 → 新）

| 语义 | 原值 | 新值 |
|------|------|------|
| 默认边框 | `--warm-gray` #e8e2da | `--border-default` #2a2a3a |
| 激活边框 | — | `--border-active` #4a4a6a |

### 2.4 强调色（原 → 新）

| 语义 | 原色 | 新色 | 变更说明 |
|------|------|------|----------|
| 主强调 | `--accent-amber` #c8713a | `--neon-cyan` #00f0ff | 琥珀→霓虹青，用于聚焦态、主要操作 |
| 正面/成功 | `--accent-sage` #5a7a62 | `--neon-green` #39ff14 | 鼠尾草绿→霓虹绿，用于在线、完成、保存 |
| 警告/数量 | `--accent-amber` #c8713a | `--neon-amber` #ffaa00 | 琥珀→霓虹琥珀，用于标签数、重复提示 |
| 危险/关闭 | `--accent-rose` #b35a5a | `--neon-magenta` #ff00aa | 玫瑰红→霓虹品红，用于删除、关闭操作 |
| 归档 | — | `--neon-violet` #aa66ff | 新增，用于已完成/归档项 |

### 2.5 霓虹暗色（新增）

用于背景填充，保持视觉一致但不刺眼：

| 变量 | 值 |
|------|-----|
| `--neon-cyan-dim` | rgba(0,240,255,0.08) |
| `--neon-green-dim` | rgba(57,255,20,0.08) |
| `--neon-amber-dim` | rgba(255,170,0,0.08) |
| `--neon-magenta-dim` | rgba(255,0,170,0.08) |
| `--neon-violet-dim` | rgba(170,102,255,0.08) |

### 2.6 工具栏角标健康度色标（原 → 新）

| 状态 | 原色 | 新色 | 标签数 |
|------|------|------|--------|
| 可控 | #3d7a4a | #39ff14 | 1–10 |
| 繁忙 | #b8892e | #ffaa00 | 11–20 |
| 过载 | #b35a5a | #ff00aa | 21+ |

---

## 三、字体系统变更

### 3.1 字体替换（原 → 新）

| 用途 | 原字体 | 新字体 | 说明 |
|------|--------|--------|------|
| 标题/数字 | Newsreader (衬线体) | Press Start 2P | 经典 8-bit 像素字体 |
| 正文/标签页标题 | DM Sans (无衬线体) | VT323 | 终端风格像素字体，可读性好 |
| UI 控件/按钮 | DM Sans | Silkscreen | 像素风 UI 字体，清晰紧凑 |

### 3.2 字号规范

所有字号为 4px 整数倍，保持像素对齐：

| 层级 | 字体 | 大小 |
|------|------|------|
| 页面标题 | Press Start 2P | 20px |
| 区块标题 | Press Start 2P | 12px |
| 卡片域名 | Silkscreen | 14px |
| 标签页标题 | VT323 | 16px |
| 徽章/计数 | Press Start 2P | 8px |
| 辅助文字 | VT323 | 14px |
| 时间戳 | VT323 | 12px |

### 3.3 渲染优化（新增）

```css
* {
  image-rendering: pixelated;
  -webkit-font-smoothing: none;
  -moz-osx-font-smoothing: grayscale;
}
```

关闭字体抗锯齿，保持像素锐利边缘。

---

## 四、布局与间距变更

### 4.1 基础网格

以 4px 为基本单位，所有间距为其整数倍：

| 变量 | 值 | 用途 |
|------|-----|------|
| `--space-xs` | 4px | 图标与文字间距 |
| `--space-sm` | 8px | 紧凑元素间距 |
| `--space-md` | 16px | 卡片内边距 |
| `--space-lg` | 24px | 区块间距 |
| `--space-xl` | 32px | 大区块间距 |
| `--space-2xl` | 48px | 页面边距 |

### 4.2 卡片样式（原 → 新）

| 属性 | 原值 | 新值 |
|------|------|------|
| 圆角 | 8px | 0px |
| 边框 | 1px solid warm-gray | 2px solid border-default |
| 阴影 | 0 4px 20px rgba(26,22,19,0.06) | 4px 4px 0px rgba(0,0,0,0.5) |
| 顶部色条高度 | 3px | 4px |
| 悬浮效果 | translateY(-1px) + 柔阴影 | translate(-2px,-2px) + 阴影偏移至(6px,6px) |

### 4.3 像素阴影系统（新增）

```css
--shadow-sm: 2px 2px 0px rgba(0,0,0,0.4);
--shadow-md: 4px 4px 0px rgba(0,0,0,0.5);
--shadow-lg: 6px 6px 0px rgba(0,0,0,0.6);
```

硬边偏移阴影，模拟 8-bit 立体感。悬浮时元素微移 + 阴影扩大。

---

## 五、呼吸灯动画系统（新增）

这是本次设计的核心动态语言——所有霓虹元素都遵循"呼吸"节奏，营造终端/霓虹灯的活体感。

### 5.1 动画总则

| 规则 | 说明 |
|------|------|
| 周期 | 3–4 秒，各元素略有差异避免机械感 |
| 缓动 | ease-in-out，模拟自然呼吸节奏 |
| 辉光层级 | 低谷 1 层辉光 → 高峰 2–3 层辉光 |
| 透明度 | 低谷 0.6–0.7 → 高峰 1.0 |
| 尊重偏好 | 所有呼吸动画通过 `prefers-reduced-motion` 媒体查询可关闭 |

### 5.2 标题呼吸灯

**目标元素**：`header .header-prompt`（"> TAB MONITOR"）

```css
@keyframes breatheCyan {
  0%, 100% {
    text-shadow: 0 0 4px var(--neon-cyan), 0 0 8px var(--neon-cyan);
    opacity: 0.7;
  }
  50% {
    text-shadow: 0 0 8px var(--neon-cyan), 0 0 20px var(--neon-cyan), 0 0 40px var(--neon-cyan);
    opacity: 1;
  }
}
```

| 参数 | 值 |
|------|-----|
| 周期 | 3s |
| 低谷辉光 | 4px + 8px（2 层） |
| 高峰辉光 | 8px + 20px + 40px（3 层） |
| 低谷透明度 | 0.7 |
| 高峰透明度 | 1.0 |

### 5.3 卡片边框呼吸灯

**目标元素**：`.mission-card`

```css
@keyframes breatheBorder {
  0%, 100% {
    border-color: var(--border-default);
    box-shadow: var(--shadow-md);
  }
  50% {
    border-color: var(--border-active);
    box-shadow: var(--shadow-md), 0 0 8px rgba(0,240,255,0.06);
  }
}
```

| 参数 | 值 |
|------|-----|
| 周期 | 4s |
| 低谷边框 | --border-default (#2a2a3a) |
| 高峰边框 | --border-active (#4a4a6a) |
| 高峰附加 | 微弱霓虹青外发光 (0.06 透明度) |

### 5.4 卡片顶部色条呼吸灯

**目标元素**：`.mission-card::before`（各颜色变体）

```css
@keyframes breatheBarCyan {
  0%, 100% { box-shadow: 0 0 4px var(--neon-cyan); }
  50%      { box-shadow: 0 0 8px var(--neon-cyan), 0 0 16px var(--neon-cyan); }
}
```

每种霓虹色（cyan/green/amber/magenta/violet）各有独立动画，周期统一 4s。

| 参数 | 值 |
|------|-----|
| 周期 | 4s |
| 低谷辉光 | 4px（1 层） |
| 高峰辉光 | 8px + 16px（2 层） |

### 5.5 空状态呼吸灯

**目标元素**：`.empty-star`（★ 图标）+ `.empty-title`（"ALL CLEAR" 文字）

**★ 图标**：

```css
@keyframes breathe {
  0%, 100% {
    text-shadow: 0 0 4px var(--neon-green), 0 0 8px var(--neon-green);
    opacity: 0.6;
    transform: scale(1);
  }
  50% {
    text-shadow: 0 0 8px var(--neon-green), 0 0 20px var(--neon-green), 0 0 40px var(--neon-green);
    opacity: 1;
    transform: scale(1.08);
  }
}
```

| 参数 | 值 |
|------|-----|
| 周期 | 3s |
| 低谷辉光 | 4px + 8px（2 层） |
| 高峰辉光 | 8px + 20px + 40px（3 层） |
| 低谷透明度 | 0.6 |
| 高峰透明度 | 1.0 |
| 缩放 | 低谷 scale(1) → 高峰 scale(1.08) |

**"ALL CLEAR" 文字**：

```css
@keyframes breatheText {
  0%, 100% {
    text-shadow: 0 0 2px var(--neon-green);
    opacity: 0.6;
  }
  50% {
    text-shadow: 0 0 6px var(--neon-green), 0 0 12px var(--neon-green);
    opacity: 1;
  }
}
```

| 参数 | 值 |
|------|-----|
| 周期 | 3s（与 ★ 同频） |
| 低谷辉光 | 2px（1 层） |
| 高峰辉光 | 6px + 12px（2 层） |

---

## 六、组件样式变更

### 6.1 Header 区域

| 元素 | 原设计 | 新设计 |
|------|--------|--------|
| 问候语 | "Good afternoon" (Newsreader 衬线体) | "> TAB MONITOR" (Press Start 2P, 霓虹青呼吸灯) |
| 日期 | "Friday, April 4, 2026" (DM Sans) | "2026.04.16 \| 14:32:07 \| 23 TABS ACTIVE" (VT323) |
| 分割线 | 1px solid warm-gray | 2px solid border-default |

### 6.2 警告横幅

| 元素 | 原设计 | 新设计 |
|------|--------|--------|
| 背景 | 琥珀色渐变 | --neon-amber-dim |
| 边框 | 1px 圆角 | 2px 方角 |
| 文字 | "You have N Tab Out tabs open." | "⚠ WARNING: N TAB OUT INSTANCES DETECTED" |
| 按钮 | 圆角胶囊 | 方角像素按钮 "PURGE EXTRAS" |

### 6.3 标签页行（Page Chip）

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 字体 | DM Sans 13px | VT323 16px |
| 分隔线 | border-bottom 1px | gap:1px + 背景色透出 |
| 操作按钮 | 始终显示，圆形 | 悬浮时显示，方角像素按钮 |
| 重复标记 | "(2x)" 圆角胶囊 | "(2x)" Press Start 2P 8px |

### 6.4 操作按钮

| 类型 | 原设计 | 新设计 |
|------|--------|--------|
| 默认 | 圆角 4px, DM Sans 11px | 方角, Silkscreen 11px, 2px 边框 |
| 关闭 | 琥珀色系 | 霓虹品红 (--neon-magenta) |
| 去重 | 琥珀色系 | 霓虹琥珀 (--neon-amber) |
| 保存 | 鼠尾草绿系 | 霓虹绿 (--neon-green) |
| 危险 | 玫瑰红文字 | 霓虹品红填充 + 白字 |

悬浮效果：translate(-1px,-1px) + 像素阴影

### 6.5 徽章（Badge）

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 字体 | DM Sans 10px | Press Start 2P 8px |
| 圆角 | 3px | 0px |
| 边框 | 无 | 1px solid (对应霓虹色 30% 透明度) |

### 6.6 复选框

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 圆角 | 4px | 0px |
| 勾选色 | --accent-sage | --neon-green |
| 勾号 | CSS border 旋转 | CSS border 旋转（更粗 3px） |

### 6.7 搜索框

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 字体 | DM Sans 12px | VT323 16px |
| 圆角 | 6px | 0px |
| 边框 | 1px | 2px |
| 占位符 | "Search archived tabs..." | "> SEARCH..." |
| 聚焦效果 | border-color 琥珀 | border-color 霓虹青 + 微弱辉光 |

### 6.8 Toast 通知

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 背景 | --ink (#1a1613) | --bg-deep (#12121a) |
| 边框 | 无 | 2px solid --neon-green |
| 文字 | --paper 白色 | --neon-green + ">" 前缀 |
| 字体 | DM Sans 13px | VT323 16px |
| 圆角 | 8px | 0px |

### 6.9 Footer

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 布局 | flex 两端对齐 | 终端状态栏：单行 + "│" 分隔 |
| 字体 | DM Sans | VT323 |
| 内容 | 统计数字 + 署名 | "TABS: 23 │ MEM: OK │ Tab Out v1.0 │ by Zara" |
| 边框 | 1px top | 2px 全边框 |

### 6.10 空状态

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 图标 | SVG 勾号 + 圆形背景 | ★ 像素星 + 呼吸灯 |
| 标题 | "Inbox zero, but for tabs." | "ALL CLEAR" (Press Start 2P, 呼吸灯) |
| 副标题 | "You're free." | "NO TABS DETECTED" (VT323) |

---

## 七、特效与动画变更

### 7.1 CRT 扫描线（新增）

```css
body::after {
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0, 0, 0, 0.03) 2px,
    rgba(0, 0, 0, 0.03) 4px
  );
}
```

替代原设计的纸张纹理 SVG 噪声。极低透明度（3%），不影响阅读。

### 7.2 卡片入场动画（原 → 新）

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 动画 | fadeUp（上移淡入） | pixelScanIn（从底部向上扫描显示） |
| 实现 | opacity + translateY | clip-path: inset() |
| 间隔 | 50ms | 80ms |

```css
@keyframes pixelScanIn {
  from { clip-path: inset(100% 0 0 0); }
  to   { clip-path: inset(0 0 0 0); }
}
```

### 7.3 卡片关闭动画（原 → 新）

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 动画 | scale(0.9) + opacity 淡出 | 同原设计（保留简洁） |
| 五彩纸屑 | 圆形/方形混合，淡出消失 | 像素方块，8 方向弹射，突然消失 |

### 7.4 五彩纸屑 → 像素爆炸

| 属性 | 原设计 | 新设计 |
|------|--------|--------|
| 颜色 | 琥珀/鼠尾草/石板/玫瑰/纸色 | 霓虹色板（cyan/green/amber/magenta/violet） |
| 形状 | 圆形 + 方形混合 | 仅正方形，4–8px |
| 运动 | 随机角度 + 重力 | 8 方向弹射 + 重力 |
| 旋转 | 有 | 无（像素不旋转） |
| 消失 | 淡出 | 突然消失 |

### 7.5 音效（原 → 新）

| 场景 | 原设计 | 新设计 |
|------|--------|--------|
| 关闭单个 | 白噪声扫频 "嗖" | 方波 880Hz 50ms 短促 "哔" |
| 关闭整组 | 同上 | 方波 880→220Hz 150ms 下降 "哔-噗" |
| 保存标签页 | 无 | 方波 440→880Hz 100ms 上扬 "叮" |

所有音效使用 Web Audio API 的方波（square wave）振荡器合成，无需音频文件。

---

## 八、图标变更

### 8.1 Favicon

保留 Google Favicon API，添加 `image-rendering: pixelated` 保持锐利。

### 8.2 UI 图标

原设计使用 Heroicons（线条风格 SVG）。新设计保持 SVG 图标不变，但调整渲染方式：

- `image-rendering: pixelated`
- 操作按钮改为方角像素风格容器

---

## 九、文件改动范围

| 文件 | 改动内容 | 改动量 |
|------|----------|--------|
| `style.css` | 全面重写：色彩变量、字体、卡片、按钮、动画、呼吸灯、CRT 扫描线 | ⬛⬛⬛⬛⬛ 大 |
| `app.js` | 音效重写（8-bit 方波）、五彩纸屑改像素爆炸、标题改终端风格、入场动画改扫描式 | ⬛⬛⬛⬜⬜ 中 |
| `index.html` | 字体引入（Press Start 2P, VT323, Silkscreen）、Header 结构微调 | ⬛⬛⬜⬜⬜ 小 |
| `background.js` | 角标颜色更新为新色板 | ⬛⬜⬜⬜⬜ 极小 |
| `manifest.json` | 无需改动 | — |

---

## 十、可访问性

| 问题 | 对策 |
|------|------|
| 霓虹色对比度不足 | 正文使用 #e0e0e8（对比度 ≥ 7:1），霓虹色仅用于强调/装饰 |
| 像素字体可读性 | 正文用 VT323（可读性最佳像素字体），标题才用 Press Start 2P |
| 扫描线影响阅读 | 透明度仅 3%，可通过 prefers-reduced-motion 关闭 |
| 呼吸灯引发不适 | 所有呼吸动画尊重 `prefers-reduced-motion` 媒体查询 |
| 辉光导致模糊 | 辉光仅用于装饰性文字，不用于关键信息 |

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
```

---

## 十一、响应式策略

| 断点 | 布局 | 说明 |
|------|------|------|
| ≥ 900px | 双栏（标签卡片 + 稍后阅读） | 卡片区域 2–3 列瀑布流 |
| 600–899px | 单栏，稍后阅读折叠到底部 | 卡片区域 2 列 |
| < 600px | 单栏，紧凑模式 | 卡片单列，字号微缩 |

---

*文档版本：ver1 | 日期：2026-04-16*
