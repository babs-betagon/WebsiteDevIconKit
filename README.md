# Website Development Icon Kit — Icons in Motion

2,176 animated line icons for website builds. Shapes are [Lucide](https://lucide.dev) v1.87.0 (unchanged, ISC license); each icon carries one plain-CSS animation that tells its own story (the bell swings, the search glass sweeps, the paper plane takes off). 142 are hand-tuned; the rest use a family animation picked from the icon's name.

Every SVG is self-contained: no JavaScript, no library. It works anywhere an SVG works, uses `currentColor`, and stops moving for visitors who ask for reduced motion.

## What's inside

| Path | What it is |
|---|---|
| `icons/loop/<name>.svg` | Animation plays on a loop |
| `icons/hover/<name>.svg` | Animation plays only on hover |
| `icons.json` | Index: name, animation story, hand-tuned flag, search tags |
| `browser/` | The searchable "Icons in motion" browser page (`index.html` + `data.json`) — recolour, change weight, copy or download icons |
| `LICENSE` | Lucide ISC + Feather MIT notices |

## Using an icon on a website

**Inline (recommended — animation, colour and hover all work):** paste the file's contents into your HTML/JSX. Colour follows the parent's CSS `color`:

```html
<span style="color:#1238ff">
  <!-- contents of icons/loop/bell.svg -->
</span>
```

**As an image** (`<img src="icons/loop/bell.svg">`) the loop animation plays, but colour is fixed to black and hover versions won't react — inline it if you need those.

**Size / weight:** change `width`/`height` (default 24) and `stroke-width` (default 2) on the `<svg>` tag.

**Pull straight from GitHub while building:**

```bash
# whole kit into a project
git clone https://github.com/babs-betagon/WebsiteDevIconKit.git icon-kit

# one icon
curl -O https://raw.githubusercontent.com/babs-betagon/WebsiteDevIconKit/main/icons/loop/bell.svg
```

Find icons by name or keyword in `icons.json`, or open `browser/index.html` through a local server (`npx serve browser`) to browse them visually.

## Credits

Icon shapes © Lucide Contributors (ISC) and Feather / Cole Bemis (MIT) — see `LICENSE`.
