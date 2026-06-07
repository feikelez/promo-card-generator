---
name: promo-card-generator
description: >
  Generate promotional HTML cards and export as HD PNG images for social media (Xiaohongshu,
  WeChat Moments, Douyin). Creates multi-page 1080x1440 cards with inline CSS, base64-embedded
  screenshots, and one-click html2canvas export at 2x resolution. Use when users need product
  promo graphics, app store screenshots, or social media visual assets.
---

# Promo Card Generator

Generate multi-page promotional cards as a single HTML file, exportable as HD PNGs.

## When to Use

- User wants promotional graphics for a product/app/project
- User mentions "宣传图", "海报", "卡片", "小红书图文", "朋友圈配图"
- User needs visual assets for social media posts
- User wants to showcase features with styled cards + screenshots

## Workflow

### Step 1: Understand the Product

Browse the project's code (README, package.json, main components). Identify:
- Core features and differentiators
- Target audience and use cases
- Visual identity (colors, fonts, mood)

### Step 2: Write Copy

Based on platform, write appropriate copy. See [references/platform-copywork.md](references/platform-copywork.md) for platform-specific style guides.

### Step 3: Plan Card Layout

Typical 5-6 card structure:

| Card | Content |
|------|---------|
| 1. Cover | Title + subtitle + brand badge |
| 2. Pain points | 2-3 scenarios that resonate |
| 3. Core solution | How it works / key features |
| 4. Showcase | Theme/options/screenshot showcase |
| 5. Feature highlights | Grid of features + screenshots |
| 6. Ending | Call to action + disclaimer |

All cards: **1080px wide x 1440px tall** (3:4 ratio for Xiaohongshu).

### Step 4: Generate HTML

**CRITICAL**: Always use the scaffold from [assets/card-scaffold.html](assets/card-scaffold.html). It includes:
- html2canvas CDN + export button (2x scale = 2160x2880 PNG)
- Base CSS variables system
- Consistent card sizing (1080x1440)

**Key rules for HTML generation**:
- All CSS must be **inline** (no external stylesheets)
- Font: `Noto Serif SC` for titles, `Noto Sans SC` for body (Google Fonts import)
- Cards use `<div class="card">` with `id="card-N"` for export naming
- Screenshots must be **base64-embedded** (`<img src="data:image/png;base64,...">`), never local file paths (CORS blocks html2canvas on `file://` protocol)
- To convert screenshots: `python -c "import base64; data=base64.b64encode(open('screenshot.png','rb').read()).decode(); open('b64.txt','w').write('data:image/png;base64,'+data)"`
- Verify `<div>` / `</div>` count matches before delivering (common HTML nesting bug)

### Step 5: Convert Screenshots to Base64

If user has local screenshot files (e.g. `screenshot1.png`, `screenshot2.png`):

```
python -c "
import base64
files = {'card3': 'path/to/screenshot1.png', 'card5': 'path/to/screenshot2.png'}
for key, path in files.items():
    data = base64.b64encode(open(path, 'rb').read()).decode()
    # Then replace placeholder in HTML with data:image/png;base64,{data}
"
```

Use `PLACEHOLDER_IMG_1`, `PLACEHOLDER_IMG_2`, etc. in the HTML for easy find-and-replace.

### Step 6: Verify & Deliver

1. Open HTML in browser, check all cards render correctly
2. Check `<div>` balance: count of `<div` must equal count of `</div>`
3. Click export button, verify all cards download as PNG
4. If screenshots missing: leave dashed-border placeholder boxes with text "Replace here - 1920x1080"
5. Deliver: HTML file + copy-paste text for each platform

### Step 7: Provide Platform Copy

Deliver ready-to-post text for each platform alongside the HTML. See [references/platform-copywork.md](references/platform-copywork.md).

## Style Themes

See [references/html-templates.md](references/html-templates.md) for 6 built-in style templates:
- **Editorial/Magazine** - Clean, warm whites, serif titles (default for tools/utilities)
- **Botanical/Nature** - Greens, organic shapes (lifestyle/wellness)
- **Neo-Brutalism** - Bold colors, thick borders (developer tools)
- **Dark/Terminal** - Dark bg, monospace (tech/code products)
- **Warm/Pastel** - Soft gradients (lifestyle/creative)
- **Minimal/White** - Maximum whitespace (premium/professional)

## Troubleshooting

See [references/troubleshooting.md](references/troubleshooting.md) for common issues:
- html2canvas blank images (CORS / base64 fix)
- Blurry exports (2x scale)
- Missing div tags (card nesting)
- File too large (base64 image optimization)