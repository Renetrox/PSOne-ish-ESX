# PSOne-ish for EmulationStation-X
<img width="1366" height="768" alt="psone-ish" src="https://github.com/user-attachments/assets/c9119a6d-55aa-4b60-8908-71589e571b4c" />

A 16:9 adaptation of **[PSOne-ish for ES-DE](https://github.com/ShaolinSnake96/psone-ish-es-de)**, the original theme created by **[ShaolinSnake96](https://github.com/ShaolinSnake96)**. This port preserves the original visual identity and adapts the theme to [EmulationStation-X (ES-X)](https://github.com/Renetrox/EmulationStation-X) on RetroPie.

## Installation

Clone the theme into your user themes directory:

```sh
mkdir -p "$HOME/.emulationstation/themes"
git clone https://github.com/Renetrox/PSOne-ish-ESX.git "$HOME/.emulationstation/themes/PSOne-ish-ESX"
```

Select **PSOne-ish-ESX** in ES-X's UI settings. The theme is designed for widescreen displays and provides a single game-list layout: **Grid**. On ES-X builds with automatic selection for single-view themes, Grid opens even if a different game-list style was saved. On older builds, select **Grid** manually.

## What's different in this port?

- The system browser uses ES-X's native carousel and the original WebP console artwork.
- The game browser uses an 8 × 5 grid with marquee artwork where available, alongside the selected game's image and metadata.
- System descriptions use ES-X's native description panel. The theme looks for an optional `metadata-global/${system.theme}.xml` file for each platform.
- The original navigation sound files are bundled and mapped to ES-X's theme sound events.

For the fix that prevents a neighboring system's description from appearing during navigation, use an ES-X build containing [PR #79](https://github.com/Renetrox/EmulationStation-X/pull/79).

## Credits and license

- **Original theme, design and assets:** [ShaolinSnake96 and the PSOne-ish project](https://github.com/ShaolinSnake96/psone-ish-es-de).
- **EmulationStation-X adaptation:** [Renetrox](https://github.com/Renetrox).

This is an adaptation, not the original ES-DE release. See [LICENSE](LICENSE) for the inherited Creative Commons Attribution–NonCommercial–ShareAlike terms and the original notices. Logos and trademarks belong to their respective owners.
