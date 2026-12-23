# Orbital Dogfight — Antigravity Theme Plugin

An outer space theme plugin for **Antigravity App (v2.42.0+)** featuring CSS-animated Gundam dogfight SVG wallpapers across three WCAG AA-validated presets:

- **Orbital Dogfight (Dark & Light paired)**: Moonlit orbital dark (`#0B1115`) and sunlit stratosphere light (`#F3EFE7`).
- **Orbital Dusk (Dark)**: Golden-hour orbital sunset (`#141216`) with warm amber accents.

## Features
- **1600×900 photorealistic space backdrops** embedded in self-contained SVGs (all under 185 KiB).
- **Animated Gundam Dogfight**: Hero Gundam (golden V-fin, shield, beam rifle) vs Rival Ace Mobile Suit (crimson-charcoal) banking, pursuing, and exchanging beam fire along curved orbital paths (`offset-path` + `offset-rotate: auto`).
- **Calm Reading Column**: Chat wallpapers confine asteroids and dogfights to the outer margins with a soft horizontal veil (`column-*.svg`) for high readability.
- **Accessibility**: All UI & syntax color pairs pass WCAG AA (≥ 4.5:1) and honor `prefers-reduced-motion: reduce`.

## Installation (Antigravity Desktop App)

Clone directly into your global Antigravity plugins directory:

```bash
git clone https://github.com/gintoki05/orbital-dogfight-theme.git ~/.gemini/config/plugins/orbital-dogfight
```

Then in Antigravity App:
1. Open **Plugins > Installed** and select **Orbital Dogfight**.
2. Click **Apply** on **Orbital Dogfight** (paired Dark/Light) or **Orbital Dusk**.
3. Switch presets anytime under **Settings > Appearance > Preset**.
