# Tab Out 功能改动说明（modify ver2）

本文档基于对项目当前实现的通读理解，说明在**不改变主架构与核心功能**（仍然是一个 MV3 Chrome Extension，新标签页展示"按域名分组的已打开 Tabs"，并提供关闭/聚焦/Save for later）的前提下，如何实现以下两项需求：

1. 在 Tab Out 界面增加「Add new tab」按钮，点击后跳转到 Chrome "正常的新标签页主界面"。
2. Tab Out 界面中，鼠标 hover 到每个 tab 行时，弹出该 tab 的内容预览（hover 窗尺寸合适，不宜过小）。

> **ver2 更新说明**：基于 ver1 文档的代码审查，修正了权限分析错误、补充了深色像素风 UI 设计规范、优化了缓存策略与交互细节、清理了遗留调试代码问题。

***

## 0. 项目现状速览（与改动相关的事实）

### 0.1 New Tab 被 Extension 替换

- 关键配置：`extension/manifest.json` 里有：
  - `"chrome_url_overrides": { "newtab": "index.html" }`
- 结论：用户按 `Cmd+T` / 点击 `+` / `chrome.tabs.create({})` 创建的新标签页，都会直接打开 `index.html`（Tab Out）。

### 0.2 前端主逻辑全在 `app.js`

- `extension/index.html` 是页面骨架；主要 DOM 区域：
  - header（问候语/日期）— 当前只有 `.header-left`，**没有 `.header-right`**
  - open tabs 区（domain cards）
  - saved for later 右栏
- `extension/app.js` 负责：
  - `chrome.tabs.query({})` 获取全部 tabs，过滤内部页面（`chrome://`、`chrome-extension://`、`about:` 等）
  - 将 tabs 分组渲染为卡片（`.mission-card`）和 tab 行（`.page-chip`）
  - 用事件委托（document click listener）处理各种按钮行为（聚焦 tab、关闭单个 tab、关闭某域名 tabs、去重、保存稍后读等）
  - 问候语使用 `chrome.identity.getProfileUserInfo()` 获取用户名（已添加 `identity` 权限）

### 0.3 后台 `background.js` 目前只做 badge

- `extension/background.js` 只有一个职责：监听 tabs 变动，计算"真实网页 tabs 数量"，更新 toolbar badge。
- 这意味着：实现"hover 预览"所需的"截图/缩略图采集"能力，最自然的落点是扩展 `background.js`（或新增 offscreen 文档辅助图片压缩），而不是在 `app.js` 里临时切 tab 去截屏。

### 0.4 当前视觉风格：深色像素风

项目已完成从"暖色纸本"到"深色像素风"的全面重构。所有新功能 UI 必须遵循以下设计规范：

- **字体**：标题用 `Press Start 2P`，正文用 `VT323`，按钮/标签用 `Silkscreen`
- **配色**：深色背景（`#0a0a0f` ~ `#22222e`）+ 霓虹色系（`--neon-cyan`、`--neon-green`、`--neon-amber` 等）
- **边框**：2px 实线，0 border-radius（硬边像素风）
- **阴影**：硬边偏移阴影（`2px 2px 0px rgba(0,0,0,0.4)`）
- **动效**：呼吸灯动画（霓虹边框/文字脉冲）、像素扫描入场（`clip-path: inset()`）
- **CRT 效果**：全局扫描线叠加（`body::after` repeating-linear-gradient）
- **无障碍**：`prefers-reduced-motion` 媒体查询已就位

### 0.5 遗留调试代码（开发前需清理）

以下调试代码残留在项目中，开发新功能前应先清理：

- `extension/config.local.js`：`window.TAB_OUT_DEBUG_BREATHING = true;`
- `extension/app.js` 第 1192 行 `renderDashboard()` 内：`window.TAB_OUT_DEBUG_BREATHING = true;  maybeDebugBreathingBorders();`
- `extension/app.js` 中 `hashStringToInt()` 函数已废弃（颜色分配已改为 index-based），可一并清理

***

## 1) 需求 1：Add new tab 跳回 Chrome 默认新标签页

### 1.1 先说限制：Chrome 默认 NTP 在被 override 后，无法直接"回到原版"

当 extension 设置了 `chrome_url_overrides.newtab` 后：

- Chrome 的"默认新标签页（NTP）"被替换为 extension 页面。
- **没有官方 API** 允许 extension 在保持 override 生效的同时，打开"原生默认 NTP UI"。
  - 你能创建新 tab，但新 tab 仍会落到 Tab Out。
  - 你能尝试导航到 `chrome://newtab/`，但在很多版本/策略下：
    - 要么被重定向回 override 页面
    - 要么 extension 页面禁止跳转到 `chrome://`（属于受限 scheme）

因此，这个需求在产品层面需要明确"你要的到底是哪一种'正常主界面'"：

- A. **真正的 Chrome 原生 NTP**（带常用网站快捷方式、搜索框、壁纸等）
- B. "一个普通的新 tab（非 Tab Out）用来继续浏览"，哪怕只是打开一个网页/空白页

如果你坚持 A：需要接受**行为层面的改变**（见 1.3 方案 A）。\
如果你能接受 B：可以保持 override 不变（见 1.4 方案 B/C）。

### 1.2 UI 设计：Header 右侧按钮（深色像素风）

当前 `index.html` 的 `<header>` 只有 `.header-left`（问候语 + 日期）。需要改造为左右两栏布局：

**HTML 结构**：

```html
<header>
  <div class="header-left">
    <h1 id="greeting" class="header-prompt"></h1>
    <div class="date header-sub" id="dateDisplay"></div>
  </div>
  <div class="header-right">
    <button class="action-btn new-tab-btn" data-action="open-fallback-newtab">
      + NEW TAB
    </button>
  </div>
</header>
```

**CSS 设计规范**：

- Header 改为 `display: flex; justify-content: space-between; align-items: center;`
- 按钮样式复用 `.action-btn` 基础类，叠加深色像素风：
  - 字体：`Silkscreen`，11px
  - 边框：2px solid `var(--neon-cyan)`，0 border-radius
  - 背景：`var(--neon-cyan-dim)`
  - 文字颜色：`var(--neon-cyan)`
  - Hover：`translate(-1px, -1px)` + `var(--shadow-sm)` + 边框增亮
- 响应式：`@media (max-width: 600px)` 时 header 改为 `flex-direction: column`，按钮移到下方

### 1.3 方案 A（严格满足"回到原生 NTP"，但会改变默认行为）

**核心思路**：不再 override newtab，让 Chrome 自己的 NTP 回归；Tab Out 作为"工具页"在需要时打开。

- 改动点：
  - `manifest.json` 移除 `"chrome_url_overrides": { "newtab": "index.html" }`
  - 给扩展提供一个"入口"：
    - 点击 toolbar icon 打开 dashboard（Tab Out）
    - 或增加 context menu/快捷键打开 dashboard
- Add new tab 按钮：
  - 这时"新标签页"天然就是 Chrome 原生 NTP，不需要按钮也能满足，但你仍可保留按钮作为明显入口（点击就 `chrome.tabs.create({})`）
- 优点：
  - 100% 真正回到 Chrome 默认新标签页
  - 无黑魔法、兼容性最好
- 缺点：
  - 这是"产品主体验"改变：Tab Out 不再自动成为 new tab

> 如果你希望"默认仍是 Tab Out，但偶尔能回原生 NTP"，Chrome 本身不提供这种双态切换能力；只能在"默认 NTP 是谁"二选一。

### 1.4 方案 B（推荐：保持 override，按钮打开一个"普通网页新页"作为替代）

**核心思路**：按钮创建一个 tab 指向一个"普通网页入口"，从用户体验上等价于"回到浏览器主界面继续上网"，但不是原生 NTP。

Fallback URL 选择（按优先级）：

1. `about:blank` — **推荐默认值**：最安全、无网络依赖、零加载时间、跨地区通用
2. 用户可配置的 landing page — 通过 `config.local.js` 的 `LOCAL_NEW_TAB_FALLBACK_URL` 自定义

> **注意**：不建议默认使用 `https://www.google.com/`，因为在国内环境下无法访问。如果用户希望打开搜索引擎，可在 `config.local.js` 中设置 `LOCAL_NEW_TAB_FALLBACK_URL = 'https://www.baidu.com'` 或其他常用首页。

实现要点：

- `index.html` 增加按钮：`data-action="open-fallback-newtab"`（见 1.2 HTML 结构）
- `app.js` 的 click handler 里新增分支：
  - 读取 `LOCAL_NEW_TAB_FALLBACK_URL`（若未定义则默认 `about:blank`）
  - 调用 `chrome.tabs.create({ url: FALLBACK_URL, active: true })`
  - 当前 Tab Out tab 保留（不关闭），避免打断"整理 tabs"工作流
- 配置支持：
  - 复用项目已有的 `config.local.js` 注入模式（见 `index.html` 已引用 `config.local.js`）

优点：

- 最小改动，不影响 Tab Out 作为 new tab 的默认体验
- 与 Chrome 安全策略无冲突
- 跨地区通用（默认 `about:blank` 不依赖网络）

缺点：

- 不是"原生 NTP UI"，而是一个网页替代入口

### 1.5 方案 C（实验性：尝试打开原生 NTP URL，失败则降级）

**核心思路**：按钮点击时依次尝试打开一些"可能能到原生 NTP"的内部地址；如果都不行，fallback 到方案 B。

候选 URL（需本机手动验证是否可用）：

- `chrome://newtab/`
- `chrome://new-tab-page/`
- `chrome-search://local-ntp/local-ntp.html`

注意：

- 这些 scheme 在不同 Chrome 版本、策略、平台下限制差异大。
- extension 页面通常不允许导航到 `chrome://`，即使允许，也可能被 override 重定向回 Tab Out。

实现时的产品建议：

- 文案明确：按钮叫 `+ NEW TAB`，hover tip 说明"打开浏览器新标签页（可能降级为空白页）"。

***

## 2) 需求 2：Hover 出 tab 内容预览（不宜过小）

### 2.1 先说限制：不能"直接读取后台 tab 的 DOM/内容"

Chrome 扩展无法直接访问任意页面的 DOM 来渲染预览（除非注入 content script 且有 host permissions，但你仍拿不到完整渲染结果，且成本高、权限重、兼容风险大）。

最贴近你想要的"直观看到 tab 内内容"的方式是：**显示该 tab 的缩略图（thumbnail）**。

### 2.2 关键约束：`captureVisibleTab` 只能截"当前可见的 tab"

Chrome 的截图 API（常用是 `chrome.tabs.captureVisibleTab`）只能捕获：

- 某个 window 当前**激活且可见**的 tab

这意味着：当你在 Tab Out 页面 hover 某一行时，那个 tab 往往并不是当前激活页，所以**当场去截屏**会失败或只能截到 Tab Out 自己。

因此正确的工程策略是：

> 在用户正常浏览过程中（tab 被激活/页面加载完成时）后台采集缩略图并缓存；\
> Tab Out hover 时只读取"最近一次缓存的缩略图"，若没有则显示占位提示。

### 2.3 ⚠️ 权限问题（ver1 文档的重大修正）

**ver1 文档声称 `tabs + activeTab` "通常足够做 `captureVisibleTab`"，这是不准确的。**

Chrome 官方文档对 `captureVisibleTab` 的权限要求：

- `activeTab` **只在用户主动触发扩展时生效**（如点击扩展图标、使用快捷键）
- 在后台自动截图（`onActivated` / `onUpdated` 触发）属于"无用户手势"场景
- **后台自动截图必须使用 `<all_urls>` host permission**

这意味着需要在 `manifest.json` 增加：

```json
{
  "host_permissions": ["<all_urls>"]
}
```

**⚠️ 代价**：Chrome 安装时会弹出"此扩展可以读取和更改您访问的网站上的所有数据"的警告。这与项目"100% local、无联网"的隐私定位存在冲突，可能影响用户信任。

**三种应对策略**：

| 策略 | 权限需求 | 用户体验 | 隐私风险 |
|------|---------|---------|---------|
| A. 后台自动截图 | `<all_urls>` | 最佳（hover 即有预览） | 安装时弹权限警告 |
| B. 用户 opt-in | `<all_urls>`（但默认不启用） | 需手动开启 | 更透明，用户知情 |
| C. Hover 时即时截图 | 仅 `activeTab` | 有闪烁，体验差 | 无额外权限 |

**推荐策略 B**：Hover 预览默认关闭，用户在设置中明确开启后才请求权限并启用截图。这样：
- 默认安装不弹权限警告
- 用户主动选择后，Chrome 会弹出权限请求
- 符合最小权限原则

> 如果选择策略 C（无 `<all_urls>`），hover 时需要先 `chrome.tabs.update(tabId, {active: true})` 切到目标 tab，截图后再切回来。会有短暂闪烁，体验较差，但不需要额外权限。

### 2.4 推荐实现：后台采集缩略图 + 前端 hover 展示

#### 2.4.1 数据流（最小闭环）

1. 用户浏览网页时：tab A 被激活（或完成加载）
2. `background.js` 监听到事件，对该窗口的可见 tab 截图（`captureVisibleTab`）
3. 将截图结果写入缓存（`chrome.storage.session`，做容量/数量上限）
4. Tab Out 页面 hover 某个 `.page-chip` 时，`app.js` 向后台请求该 tabId 的缩略图
5. 后台返回 dataURL；前端在预览浮层里展示图片

#### 2.4.2 为什么用 `chrome.storage.session`（而不是 local）

- 缩略图是 base64 dataURL，体积非常大；`chrome.storage.local` 配额较紧（不同渠道/版本略有差异，但常见是 5MB 级别），且已被 `deferred` 数据占用。
- 预览只为当前会话服务，不需要跨浏览器重启保留。
- `chrome.storage.session` 更适合放"临时缓存"，并且不会污染持久数据。

> **⚠️ 关键配置**：`chrome.storage.session` 默认只能从 service worker 访问，扩展页面（newtab）无法读取。必须在 `background.js` 中添加：
>
> ```js
> chrome.storage.session.setAccessLevel({ accessLevel: 'TRUSTED_AND_UNTRUSTED_CONTEXTS' });
> ```
>
> 否则 `app.js` 里的 hover 逻辑会读不到缓存数据。

> 如果你强烈希望"重启后 hover 也有预览"，需要更复杂的持久化（IndexedDB + 压缩 + 淘汰策略），不建议放在 ver1。

### 2.5 后台采集：事件选择与触发时机

建议 ver1 MVP 只选两个触发点：

- `chrome.tabs.onActivated`：用户切到某个 tab 时，延迟 500ms 截一次（避免刚切换页面仍在白屏/加载）。
- `chrome.tabs.onUpdated`：当 `status === "complete"` **且该 tab 当前处于 active** 时，再截一次（保证拿到加载完成后的画面）。

> **⚠️ 重要**：`onUpdated` 触发时必须额外检查 `tab.active === true`。`captureVisibleTab` 只能截当前可见 tab，如果后台页面加载完成就去截图，会截到错误的画面（Tab Out 自己）或者直接失败。正确写法：
>
> ```js
> chrome.tabs.onUpdated.addListener((tabId, changeInfo, tab) => {
>   if (changeInfo.status === 'complete' && tab.active) {
>     captureThumbnail(tab.windowId, tabId, tab.url);
>   }
> });
> ```

其他事件（比如滚动、子资源变化）在 ver1 不需要，否则会造成截图风暴、耗电、以及 service worker 唤醒频繁。

### 2.6 缩略图尺寸与"不要太小"

用户诉求是 hover 窗"合适、不宜过小"。建议目标尺寸：

- 宽：`520px`（最大不超过视口宽度的 45%）
- 高：`320px`（最大不超过视口高度的 45%）
- 比例：接近 16:10 或 16:9，保持视觉上"像一张小窗口截图"

实现上有两条路：

#### 路线 1（ver1 推荐 MVP）：不缩放原图，只降低质量 + CSS 缩放显示

- `captureVisibleTab({ format: "jpeg", quality: 30~50 })` 得到全尺寸 dataURL
- 前端 `<img>` 通过 CSS `width/height/object-fit: cover` 在 hover 浮层里显示
- 缓存体积估算：quality=30 的 JPEG 全尺寸截图约 50-150KB/张，`chrome.storage.session` 限制 10MB，可存约 15-20 张
- 优点：实现简单，无需额外文件和权限
- 缺点：单张体积较大，缓存数量受限

#### 路线 2（后续优化版）：Offscreen Canvas 下采样压缩成真正的小图

- 在 `background.js` 里创建 offscreen document（需要 `manifest` 增加 `offscreen` permission）
- 后台捕获到 full-size dataURL 后，发给 offscreen 页面做：
  - 加载到 `<img>` / `createImageBitmap`
  - 绘制到 canvas（例如 520x320）
  - `canvas.toDataURL("image/jpeg", 0.65)` 输出小图
- 优点：缓存可控（每张约 20-40KB）、hover 速度快、总体资源占用低
- 缺点：新增 offscreen 文件与三方消息通信

> **ver2 策略调整**：ver1 先用路线 1 验证核心体验，确认用户确实需要 hover 预览后，再升级到路线 2。路线 2 引入了 offscreen 文件、`offscreen` 权限、三方消息通信（background ↔ offscreen ↔ newtab）和 offscreen 文档生命周期管理，复杂度显著增加，不适合在未验证需求时投入。

### 2.7 前端 hover 展示：新增 hover 监听（不影响现有 click 委托）

当前 `app.js` 只监听 click。hover 预览需要新增：

- `pointerenter` / `pointerleave`（优先用 pointer，兼容鼠标与触控板）
- 只对 `.page-chip[data-action="focus-tab"]` 生效（也就是 tab 行）

建议交互细节：

- **延迟出现**：hover 200ms 后才请求/展示，避免鼠标扫过列表就疯狂弹窗
- **快速切换**：从 A 行移到 B 行，取消 A 的 pending timer，立即启动 B 的 timer
- **离开即隐藏**：leave 后 100ms 隐藏（给用户一点容错）
- **无预览占位**：后台没缓存时显示像素风占位提示（见 2.8 设计规范）

> **⚠️ Hover 与 Click 的交互**：`.page-chip` 内有子按钮（`.chip-save`、`.chip-close`），hover 浮层不能遮挡这些按钮的操作区域。建议：
> - 浮层只出现在 `.page-chip` 行的右侧，不覆盖行本身
> - 浮层设置 `pointer-events: none`，让点击穿透到下层按钮
> - 当鼠标移到 `.chip-actions` 区域时，取消 hover 预览

### 2.8 Hover 浮层设计（深色像素风）

**HTML 结构**（全局复用，创建一次反复更新）：

```html
<div class="preview-overlay" id="previewOverlay" style="display:none">
  <div class="preview-frame">
    <img class="preview-image" id="previewImage" alt="Tab preview">
  </div>
  <div class="preview-placeholder" id="previewPlaceholder" style="display:none">
    <span class="preview-cursor">█</span>
    <span>PREVIEW NOT AVAILABLE</span>
    <span class="preview-hint">Visit this tab once to generate a preview</span>
  </div>
</div>
```

**CSS 设计规范**：

```css
.preview-overlay {
  position: fixed;
  z-index: 500;
  pointer-events: none;       /* 让点击穿透到下层 */
  width: 520px;
  max-width: 45vw;
  background: var(--bg-deep);
  border: 2px solid var(--neon-cyan);
  box-shadow: var(--shadow-md), 0 0 12px var(--neon-cyan-dim);
  overflow: hidden;
}

.preview-frame {
  width: 100%;
  aspect-ratio: 16 / 10;
  overflow: hidden;
}

.preview-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  image-rendering: auto;      /* 截图不需要 pixelated */
}

/* CRT 扫描线叠加（与全局风格一致） */
.preview-frame::after {
  content: '';
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg, transparent, transparent 2px,
    rgba(0,0,0,0.03) 2px, rgba(0,0,0,0.03) 4px
  );
  pointer-events: none;
}

.preview-placeholder {
  padding: 32px 20px;
  text-align: center;
  font-family: 'VT323', monospace;
  color: var(--text-muted);
  line-height: 1.6;
}

.preview-cursor {
  color: var(--neon-cyan);
  animation: blink 1s step-end infinite;
}

.preview-hint {
  display: block;
  font-size: 13px;
  color: var(--text-ghost);
  margin-top: 4px;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}
```

### 2.9 Hover 浮层定位（不遮挡、可读、滚动安全）

推荐策略：浮层固定定位（`position: fixed`），锚定到 hover 行的 `getBoundingClientRect()`：

- 优先放在 hover 行的右侧（`left = rect.right + 12`）
- 如果右侧空间不足（浮层会超出视口），则放左侧（`left = rect.left - 520 - 12`）
- 如果上下空间不足，向上/向下微调，保证浮层完整在 viewport 内

> **⚠️ 滚动处理**：`.page-chip` 在 `.mission-pages` 容器内，用户滚动时浮层位置不会自动更新。两种处理方式：
>
> 1. **简单方案（推荐 ver1）**：监听 `scroll` 事件，滚动时直接隐藏浮层，滚动停止后重新 hover 才显示
> 2. **完整方案**：监听 `scroll` 事件实时更新浮层位置（性能开销更大）
>
> ver1 建议用简单方案，因为用户滚动时通常不在看预览。

### 2.10 缓存结构与淘汰策略

建议以 tabId 为 key 存储缩略图记录，同时用一个有序数组管理淘汰顺序：

**缩略图数据**：

```json
{
  "thumb:123": {
    "tabId": 123,
    "url": "https://example.com",
    "capturedAt": 1712345678901,
    "dataUrl": "data:image/jpeg;base64,..."
  }
}
```

**淘汰索引**（单独一个 key，简化排序逻辑）：

```json
{
  "thumbOrder": ["thumb:123", "thumb:456", "thumb:789"]
}
```

淘汰策略（ver1 简化版）：

- 只保留最近 `N=15` 个缩略图（路线 1 下约 1-2MB，远低于 10MB 限额）
- 新增缩略图时：`thumbOrder.push(newKey)`，如果 `thumbOrder.length > N`，则 `shift()` 最旧的 key 并 `storage.session.remove` 对应数据
- `chrome.tabs.onRemoved` 时：从 `thumbOrder` 中移除对应 key，并删除缩略图数据
- 不需要读出所有 key 再按 `capturedAt` 排序——`thumbOrder` 数组本身就是插入顺序

> **相比 ver1 的优化**：ver1 建议按 `capturedAt` 排序淘汰，但 `chrome.storage.session` 是 key-value 存储，排序需要读出所有 key 再比较。用 `thumbOrder` 数组维护顺序，淘汰时只需 `shift()` + `remove()`，简单高效。

### 2.11 权限与隐私

当前 `manifest.json` 权限：`tabs`, `activeTab`, `storage`, `identity`。

- 采集缩略图：
  - **后台自动截图需要 `<all_urls>` host permission**（见 2.3 详细分析）
  - 建议采用 opt-in 策略：默认不启用，用户明确开启后才添加权限
  - 如果使用 offscreen（路线 2）：需要新增 `offscreen` permission
- 隐私说明：
  - 截图只存本地（`chrome.storage.session`，浏览器关闭即清除）
  - 不上报、不联网（符合项目"100% local"定位）
  - 对于 `chrome://`、`chrome-extension://`、`about:`、以及可能的敏感页面（公司策略/DRM 页面），截图 API 可能失败；必须降级处理，不要影响主功能
  - `<all_urls>` 权限仅用于 `captureVisibleTab`，不用于内容脚本注入或网络请求拦截

***

## 3. 需要修改哪些文件（按需求拆分）

### 3.1 Add new tab 按钮

- `extension/index.html`
  - 在 `<header>` 内增加 `<div class="header-right">` 容器和按钮
  - 按钮加 `data-action="open-fallback-newtab"`
- `extension/app.js`
  - 在现有 click 委托里新增 `open-fallback-newtab` action 分支
  - 读取 `config.local.js` 的 `LOCAL_NEW_TAB_FALLBACK_URL`（默认 `about:blank`）
  - 清理遗留调试代码（`hashStringToInt()`、`maybeDebugBreathingBorders()` 调用）
- `extension/style.css`
  - Header 改为 flex 左右布局
  - 新增 `.header-right` 和 `.new-tab-btn` 样式（遵循深色像素风规范）
  - 响应式适配
- `extension/config.local.js`
  - 清理调试代码（移除 `window.TAB_OUT_DEBUG_BREATHING = true`）

### 3.2 Hover tab 预览

- `extension/manifest.json`
  - 增加可选的 `"host_permissions": ["<all_urls>"]`（opt-in 策略下，用户开启预览功能时动态请求）
- `extension/background.js`
  - 增加缩略图采集逻辑（监听 `onActivated` / `onUpdated`，注意 `tab.active` 检查）
  - 增加 `chrome.storage.session.setAccessLevel()` 配置
  - 增加 message handler：`getThumbnail(tabId)` 返回 dataURL 或 null
  - 增加缓存清理与淘汰策略（`thumbOrder` 数组方案）
- `extension/app.js`
  - 增加 hover 事件监听（`pointerenter` / `pointerleave`）
  - 增加全局复用的 preview overlay DOM
  - hover 时通过 `chrome.runtime.sendMessage` 请求缩略图并展示
  - 滚动时隐藏浮层
  - hover 与 `.chip-actions` 的交互处理
- `extension/style.css`
  - 新增 `.preview-overlay`、`.preview-frame`、`.preview-placeholder` 等样式（遵循深色像素风规范）
  - CRT 扫描线叠加
  - 光标闪烁动画
- `extension/index.html`
  - 在 `</div><!-- end .container -->` 前增加 preview overlay DOM

***

## 4. 验收与测试步骤（手动即可）

### 4.1 Add new tab

- 打开 Tab Out（新标签页）
- 确认 Header 右侧出现 `+ NEW TAB` 按钮，样式为深色像素风（霓虹青色边框、Silkscreen 字体）
- 点击 `+ NEW TAB`
- 期望：
  - 打开一个新 tab，URL 为 `about:blank`（默认 fallback）
  - Tab Out 本身不崩、不刷新异常
- 在 `config.local.js` 中设置 `LOCAL_NEW_TAB_FALLBACK_URL = 'https://www.baidu.com'`
- 重新打开 Tab Out，再次点击按钮
- 期望：新 tab 打开百度首页

### 4.2 Hover 预览

**前置条件**：先随便切换几个网页 tab（保证后台有机会采集缩略图），然后回到 Tab Out。

- 鼠标 hover 某个 tab 行
- 期望：
  - 约 200ms 后出现预览浮层
  - 浮层为深色像素风（霓虹青色边框、CRT 扫描线、硬边阴影）
  - 预览尺寸约 520x320，文字可读、画面可辨识
  - 浮层不遮挡当前行的操作按钮（`.chip-save`、`.chip-close` 仍可点击）
- 移开鼠标
- 期望：浮层在 100ms 后消失
- Hover 一个从未打开过的 tab
- 期望：显示像素风占位提示（`PREVIEW NOT AVAILABLE` + 闪烁光标）
- 滚动页面
- 期望：浮层消失，不会停留在原位
- Hover 时点击 `.chip-close` 按钮
- 期望：关闭按钮正常工作，浮层不影响点击

### 4.3 权限与隐私

- 未开启 hover 预览功能时：`manifest.json` 不包含 `<all_urls>`
- 开启 hover 预览功能时：Chrome 弹出权限请求，用户确认后功能启用
- 截图数据仅存于 `chrome.storage.session`，关闭浏览器后自动清除

***

## 5. 开发前决策清单（避免返工）

| # | 决策项 | 选项 | 推荐 |
|---|--------|------|------|
| 1 | 需求 1：是否必须回到原生 NTP UI？ | A. 移除 override（改变默认行为） / B. 打开 fallback URL | **B** |
| 2 | 需求 1：默认 fallback URL | `about:blank` / `https://www.google.com` / 用户自定义 | **`about:blank`** |
| 3 | 需求 2：截图权限策略 | A. 直接请求 `<all_urls>` / B. Opt-in（推荐） / C. 即时截图（无额外权限） | **B** |
| 4 | 需求 2：缩略图压缩路线 | 路线 1（低质量全图 + CSS 缩放） / 路线 2（offscreen 压缩） | **路线 1 先行** |
| 5 | 需求 2：缓存容量 | N=15 / N=20 / N=30 | **N=15**（路线 1 约 1-2MB，远低于限额） |
| 6 | 需求 2：滚动时浮层处理 | 隐藏浮层 / 实时跟随 | **隐藏浮层** |

***

## 6. 开发顺序建议

1. **清理遗留代码**：移除 `hashStringToInt()`、调试代码、`config.local.js` 中的 debug flag
2. **需求 1**：Add new tab 按钮（改动小、无争议、可快速交付）
3. **需求 2 基础设施**：`background.js` 截图采集 + `storage.session` 配置 + 缓存管理
4. **需求 2 前端**：hover 监听 + 预览浮层 + 滚动处理
5. **需求 2 权限**：opt-in 开关 + 动态权限请求
6. **验收测试**：按第 4 节步骤逐一验证

***
