# Changelog

All notable changes to **New Eden Telemetry** are documented in this file.

## [Unreleased]

### Changed
- Reframed `assets/home.svg` (`404.6 KiB`, `quality=94` WebP) and `assets/chat-backdrop.svg` (`268.9 KiB`, `quality=94` WebP) for `4:3`–`16:9` safe cropping with pixel-locked overlays so the left stargate, right Keepstar citadel, and glowing amber docking bay stay unclipped beside a `240px` sidebar.
- Replaced steep veil stops and vertical gutter hairlines in `assets/chat-column.svg` (`1.8 KiB`) with a silky wide-feathered `#090B0F` atmospheric veil (`0% → 36% @ 5% → 72% @ 12% → 80% @ 50%`) and subtle outer-edge amber/cyan washes.
- Re-rendered `docs/home-preview.png` and `docs/chat-preview.png` (`1440×900`) with clean placeholder/engineering copy (removing the internal QA prompt), crisper `13.5px` monospace code typography, and roomier sidebar preset pill spacing.

## [1.0.0] - 2026-12-22

### Added
- Initial release of the **New Eden Telemetry** dark theme plugin (`themes/new-eden-telemetry.json`) for Antigravity App `v2.42.0+`.
- Deep obsidian-void palette (`#090B0F` background, `#06080C` sidebar, `#11151C` card, `#161B24` cardStrong, `#E4E8EE` foreground, `#E5A93B` warm amber-gold primary, `#090B0F` primaryForeground at `9.44:1`, `#F2BE5C` codeForeground, `#5FD8F0` cold cyan link, muted titanium borders) and all 18 Prism syntax tokens at `>= 5.0:1` WCAG 2.1 AA contrast across `background`, `card`, and `cardStrong`.
- Square obsidian medallion emblem icon (`assets/logo.svg`, `128×128`) with orbital target-lock reticle and ~10% transparent margin.
- Hybrid photorealistic WebP-in-SVG CSS-animated wallpapers (`<= 512 KiB`, zero JavaScript, zero external URLs, zero `feGaussianBlur` filters) with complete `@media (prefers-reduced-motion: reduce)` fallbacks:
  - `assets/home.svg` (`wallpapers.home`, `375.5 KiB`): tone-lifted `1600×900` Keepstar / Caldari Trade Citadel and distant orbital stargate (`quality=92` WebP) with breathing amber/cyan blooms, rotating tactical overview reticles, sequential runway guide beacons, pixel-aligned spire strobes, shuttle drive-trail needles, and edge-masked drifting dust motes.
  - `assets/chat-backdrop.svg` (`wallpapers.chat`, `298.2 KiB`): tone-lifted `1600×900` peripheral two-flank dual-ring stargate and Keepstar spire (`quality=94` WebP) with cosine-feathered `#090B0F` reading corridor (`x = 450..1150`), breathing blooms, restrained hairline rotating reticles, vertical docking beacons, mast strobes, flank-confined shuttle trails, and edge-masked dust motes.
  - `assets/chat-column.svg` (`wallpapers.chatColumn`, `4.1 KiB`): stretch-safe (`preserveAspectRatio="none"`) feathered `#090B0F` column shield with outer-gutter amber/cyan washes, `non-scaling-stroke` `1px` vertical rails, and calibration ticks.
- Full-bleed `1440×900` Kyoto-style Home and Chat UI previews (`docs/home-preview.png`, `docs/chat-preview.png`) embedded in `README.md`.
- Marketplace-complete plugin manifest (`plugin.json`), documentation (`README.md`), MIT license (`LICENSE`), and `.gitignore`.
