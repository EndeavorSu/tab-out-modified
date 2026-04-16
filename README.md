# Tab Out

**Keep tabs on your tabs.**

Tab Out is a Chrome extension that replaces your new tab page with a dark pixel-style dashboard of everything you have open. Tabs are grouped by domain, with homepages (Gmail, X, LinkedIn, etc.) pulled into their own group. Close tabs with a satisfying 8-bit swoosh + pixel confetti.

No server. No account. No external API calls. Just a Chrome extension.

---

## Features

- **Dark pixel aesthetic** retro terminal vibes with neon accents, CRT scanlines, and 8-bit sound effects
- **Personalized greeting** time-based greeting (Good Morning / Afternoon / Evening) with your Chrome username
- **See all your tabs at a glance** on a masonry grid, grouped by domain with color-coded breathing-light borders
- **Homepages group** pulls Gmail inbox, X home, YouTube, LinkedIn, GitHub homepages into one card
- **Close tabs with style** 8-bit square-wave swoosh + pixel confetti burst
- **Duplicate detection** flags when you have the same page open twice, with one-click cleanup
- **Click any tab to jump to it** across windows, no new tab opened
- **Save for later** bookmark tabs to a checklist before closing them, with archive + search
- **Localhost grouping** shows port numbers next to each tab so you can tell your projects apart
- **Expandable groups** show the first 8 tabs with a clickable "+N more"
- **100% local** your data never leaves your machine
- **Pure Chrome extension** no server, no Node.js, no npm, no setup beyond loading the extension

---

## Install with a coding agent

Send your coding agent (Claude Code, Codex, etc.) this repo and say **"install this"**:

```
https://github.com/EndeavorSu/tab-out-modified
```

The agent will walk you through it. Takes about 1 minute.

---

## Manual Setup

**1. Clone the repo**

```bash
git clone https://github.com/EndeavorSu/tab-out-modified.git
```

**2. Load the Chrome extension**

1. Open Chrome and go to `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked**
4. Navigate to the `extension/` folder inside the cloned repo and select it

**3. Open a new tab**

You'll see Tab Out.

---

## Project Structure

```
tab-out/
├── extension/                # Chrome extension (load this folder in chrome://extensions)
│   ├── index.html            # New tab page skeleton
│   ├── app.js                # Main dashboard logic (tabs, groups, actions, sound, confetti)
│   ├── background.js         # Service worker (badge count + color)
│   ├── style.css             # Dark pixel theme, breathing-light animations, CRT effects
│   ├── manifest.json         # MV3 manifest (permissions, newtab override)
│   ├── config.local.js       # Personal config (gitignored, optional)
│   └── icons/                # Extension icons (16/48/128px + SVG source)
├── prototype.html            # Standalone HTML preview of the dark pixel style
├── style modify ver1.md      # Visual redesign spec (warm → dark pixel)
├── function modify ver1.md   # Feature roadmap doc (hover preview, add tab button)
├── AGENTS.md                 # Onboarding guide for coding agents
├── .gitignore
├── LICENSE
└── README.md
```

---

## How it works

```
You open a new tab
  -> Tab Out greets you by name and shows your tabs grouped by domain
  -> Each domain card has a unique neon breathing-light border
  -> Homepages (Gmail, X, etc.) get their own group at the top
  -> Click any tab title to jump to it
  -> Close groups you're done with (8-bit swoosh + pixel confetti)
  -> Save tabs for later before closing them
```

Everything runs inside the Chrome extension. No external server, no API calls, no data sent anywhere. Saved tabs are stored in `chrome.storage.local`.

---

## Design

Tab Out uses a **dark pixel / retro terminal** visual style:

| Element | Detail |
|---------|--------|
| Fonts | Press Start 2P (titles), VT323 (body), Silkscreen (buttons) |
| Palette | Deep dark backgrounds (`#0a0a0f` ~ `#22222e`) + 8 neon accent colors |
| Borders | 2px solid, 0 border-radius (hard-edge pixel look) |
| Shadows | Hard-offset pixel shadows (`2px 2px 0px rgba(0,0,0,0.4)`) |
| Animations | Breathing-light borders, pixel scan-in entrance, CRT scanlines |
| Sound | 8-bit square-wave synthesized via Web Audio API |
| Particles | Pixel confetti (4-8px squares) on tab close |
| Accessibility | `prefers-reduced-motion` respected |

---

## Tech Stack

| What | How |
|------|-----|
| Extension | Chrome Manifest V3 |
| Storage | chrome.storage.local (saved tabs) |
| Identity | chrome.identity (greeting name) |
| Sound | Web Audio API (8-bit square-wave synthesis, no audio files) |
| Animations | CSS keyframes (breathing light, scan-in) + JS confetti particles |
| Fonts | Google Fonts (Press Start 2P, VT323, Silkscreen) |

---

## Personal Config

Create `extension/config.local.js` (gitignored) to customize Tab Out:

```js
// Custom landing page patterns for homepage grouping
var LOCAL_LANDING_PAGE_PATTERNS = [
  { hostname: 'notion.so', pathExact: ['/'] },
];

// Custom domain grouping rules
var LOCAL_CUSTOM_GROUPS = [
  { hostnameEndsWith: '.github.io', groupKey: 'github-pages', groupLabel: 'GitHub Pages' },
];
```

---

## License

MIT

---

Built by [EndeavorSu](https://github.com/EndeavorSu)
