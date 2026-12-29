# PebbleSans

A chunky, friendly rounded display font with 56,470+ glyphs—built so your text never falls back to generic system fonts or missing-character boxes (□).

<img width="1186" height="473" alt="Screenshot 2026-12-28 at 21 22 29" src="https://github.com/user-attachments/assets/11ea204e-f877-4ee9-8e68-4db549e794d6" />

Features

• Massive Unicode Coverage: Supports Latin, Cyrillic, Greek, Arabic, Devanagari, Hangul, CJK, math operators, ancient BMP scripts, and obscure technical symbols (including ⍼).
• Cohesive Chunky Style: Hand-drawn original Latin glyphs paired with thickened and rounded Noto fallbacks so every script shares the same soft, bubbly weight.
• OpenType Shaping Preserved: Complex scripts like Arabic, Devanagari, and Hangul connect and shape properly out of the box.
• Companion Tibetan Font: Includes PebbleSansTibetan.ttf for Tibetan script support.

Included Files
PebbleSans.ttf
	Main font file (56,470 characters)
PebbleSansTibetan.ttf
	Companion font for Tibetan script
OFL.txt
	Full SIL Open Font License 1.1 text

Installation

1. Download the latest PebbleSans.zip from the Releases page (or click Code → Download ZIP).
2. Extract the archive and double-click PebbleSans.ttf (and PebbleSansTibetan.ttf if needed) to install via your system's Font Book / Fonts settings.

## 🌐 Use on the Web

### Option 1: One-Line HTML Embed (Easiest)
Paste this into your `<head>` tag:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/toastedbread02/PebbleSans@main/pebblesans.css">
```

Then apply the font in your CSS:
```css
body {
  font-family: 'PebbleSans', 'PebbleSans Tibetan', sans-serif;
}
```

### Option 2: Direct CSS `@font-face`
```css
@font-face {
  font-family: 'PebbleSans';
  src: url('https://cdn.jsdelivr.net/gh/toastedbread02/PebbleSans@main/PebbleSans.woff2') format('woff2');
  font-display: swap;
}

@font-face {
  font-family: 'PebbleSans Tibetan';
  src: url('https://cdn.jsdelivr.net/gh/toastedbread02/PebbleSans@main/PebbleSansTibetan.woff2') format('woff2');
  font-display: swap;
}
```

License & Attribution

Copyright © 2026 toastedbread (domi), with Reserved Font Name "PebbleSans".
Portions Copyright © Google LLC (Noto Fonts).
Free for personal and commercial use (games, videos, apps, logos, print) under the SIL Open Font License, Version 1.1. See OFL.txt for full terms.
