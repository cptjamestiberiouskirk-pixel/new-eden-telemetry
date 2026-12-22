# New Eden Telemetry

A dark space-sim UI theme plugin for **Google Antigravity** (App `v2.42.0+`, local desktop app; not yet supported in Antigravity Web) inspired by EVE Online — deep obsidian-void surfaces, warm amber-gold UI accents, cold cyan sensor highlights, muted titanium panel borders, custom WCAG AA+ Prism syntax highlighting, and photorealistic hybrid CSS-animated SVG wallpapers for Home and Chat.

> **Unofficial Fan-Theme Disclaimer:** *New Eden Telemetry* is an unofficial, fan-made theme plugin inspired by classic space-sim aesthetics. It is **not** affiliated with, endorsed by, or sponsored by CCP Games or Pearl Abyss. All bundled wallpaper imagery was generated specifically for this theme with no third-party copyrighted game assets.

## Verified Palette & Contrast

- **Mode:** Dark (`themes/new-eden-telemetry.json`)
- **Core Surfaces:**
  - `background`: `#090B0F`
  - `sidebar`: `#06080C`
  - `card`: `#11151C`
  - `cardStrong`: `#161B24`
- **Core Typography, Accents & Borders:**
  - `foreground`: `#E4E8EE` (**16.01:1** on `background`, **14.88:1** on `card`, **14.04:1** on `cardStrong`, **16.30:1** on `sidebar`)
  - `primary`: `#E5A93B` with `primaryForeground`: `#090B0F` (**9.44:1** contrast)
  - `codeForeground`: `#F2BE5C` (`11.53:1` on `background`)
  - `link`: `#5FD8F0` (`11.78:1` on `background`)
  - `border`: `#8C9BA82B`, `cardBorder`: `#8C9BA83D`, `borderStrong`: `#A3B3C259`, `cardBorderStrong`: `#E5A93B6B`
  - `success`: `#5CD6A4`, `warning`: `#F2B449`, `error`: `#F26D6D`
- **Syntax Highlighting (18 Prism Tokens):** `comment: #7B8C9E`, `punctuation: #9BA9B8`, `property: #8BE0F2`, `deleted: #F26D6D`, `inserted: #5CD6A4`, `tag: #F08378`, `constant: #B4C6F8`, `number: #F29B56`, `string: #7AD8AC`, `attrName: #EAB760`, `builtin: #8AC2F8`, `operator: #D9B16C`, `variable: #E4E8EE`, `attrValue: #7AD8AC`, `keyword: #E5A93B`, `function: #5FD8F0`, `className: #F6D38B`, `regex: #63DFD2`.
- **WCAG 2.1 AA Verification:** Every foreground, status, and Prism syntax token meets or exceeds **5.0:1** across `background`, `card`, and `cardStrong` (lowest ratio: `syn.comment` `#7B8C9E` on `cardStrong` `#161B24` at **5.0:1**).

## Hybrid Photorealistic + CSS-Animated SVG Wallpapers

All wallpaper assets are self-contained `<svg>` files (`<= 512 KiB` each) using pure inline CSS `@keyframes` with zero JavaScript, zero external URLs, zero `feGaussianBlur` filters, and complete `@media (prefers-reduced-motion: reduce)` fallbacks (every animated class halted; mid-flight shuttle trails hidden):

- **`assets/home.svg` (`wallpapers.home`, 404.6 KiB)**: Tone-lifted, `4:3`–`16:9` safe-framed `1600×900` (`quality=94` WebP) Keepstar / Caldari Trade Citadel (right flank, amber docking bay lifted clear of the bottom fade mask) and distant orbital stargate with escort fleet in burnt-amber nebula haze (left flank, shifted clear of the sidebar crop), keeping the center and bottom-center obsidian-void clear. Overlaid with breathing volumetric amber docking-bay and cyan tether blooms, hairline counter-rotating tactical overview reticles, sequential runway guide beacons, pixel-aligned red/amber/cyan spire strobes, shuttle drive-trail needles, and edge-masked drifting dust motes.
- **`assets/chat-backdrop.svg` (`wallpapers.chat`, 268.9 KiB)**: Tone-lifted, `4:3`–`16:9` safe-framed `1600×900` (`quality=94` WebP) peripheral two-flank composition with cosine-feathered `#090B0F` obsidian-void across the central reading corridor (`x = 480..1120`), framed by a dual-ring stargate and truss gantry (left flank) and Keepstar spire with vertical cyan conduit and glowing amber docking trench (right flank), plus matching breathing blooms, restrained hairline rotating reticles, sequential vertical docking beacons, mast strobes, flank-confined shuttle trails, and edge-masked drifting dust motes.
- **`assets/chat-column.svg` (`wallpapers.chatColumn`, 1.8 KiB)**: Stretch-safe (`preserveAspectRatio="none"`) silky wide-feathered `#090B0F` atmospheric veil (`0% → 36% @ 5% → 72% @ 12% → 80% @ 50%`, zero hard vertical seams) with subtle outer-edge amber/cyan breathing washes.
- **`assets/logo.svg` (5.2 KiB)**: `128×128` square obsidian medallion emblem with orbital target-lock reticle and ~10% transparent margin.

## Installation

### From GitHub via Antigravity CLI

```pwsh
agy plugin install https://github.com/cptjamestiberiouskirk-pixel/new-eden-telemetry
```

### From a Local Clone

```pwsh
agy plugin install .
```

### Manual Local Install

Copy this repository folder into either:
- **Global:** `~/.gemini/config/plugins/new-eden-telemetry/` (`%USERPROFILE%\.gemini\config\plugins\new-eden-telemetry\` on Windows)
- **Workspace:** `.agents/plugins/new-eden-telemetry/`

## Applying & Switching in Antigravity App

1. Open **Plugins > Installed > New Eden Telemetry** and click **Apply** under **Themes**.
2. Open **New chat** (Home) and any conversation (Chat) to preview the animated wallpapers.
3. To switch themes or revert to `Default` at any time, go to **Settings > Appearance > Preset**.

## Local Validation

Validate the plugin manifest, theme schema, and assets strictly from the repository root:

```pwsh
agy plugin validate --strict .
```

## Previews

*Rendered previews using the bundled `themes/new-eden-telemetry.json` palette and `assets/*.svg` wallpapers with Antigravity's Home fade mask and Chat reading-column layout:*

### Home View

![New Eden Telemetry Home preview](docs/home-preview.png)

### Chat View

![New Eden Telemetry Chat preview](docs/chat-preview.png)

## License

Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Jim Burke.
