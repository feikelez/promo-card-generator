# HTML Card Templates

6 built-in style templates. Each defines CSS variables and structural patterns.

## Template: Editorial/Magazine (Default)

Warm whites, serif titles, clean grid. Best for: tools, utilities, professional apps.

```css
:root {
  --bg: #FAFAF8;
  --charcoal: #1A1A1A;
  --charcoal-light: #3D3D3D;
  --accent: #07C160;       /* Primary accent (green for WeChat) */
  --accent-light: #E8F8EE;
  --gray-100: #F5F5F3;
  --gray-200: #E8E8E6;
  --gray-300: #D1D1CD;
  --gray-500: #8C8C88;
  --gray-700: #5A5A58;
  --white: #FFFFFF;
}
```

**Cover card**: Dark background (`var(--charcoal)`), white text, accent-colored highlights.
**Content cards**: Light background (`var(--bg)`), accent top border stripe, numbered sections.
**Ending card**: Centered quote, disclaimer box with `var(--gray-100)` background.

## Template: Botanical/Nature

Greens, organic shapes. Best for: lifestyle, wellness, nature products.

```css
:root {
  --bg-cream: #FAF7F2;
  --green-dark: #4A6741;
  --green-mid: #6B8F5B;
  --green-light: #A8C997;
  --green-pale: #D4E8C8;
  --green-mist: #E8F3E0;
  --gold: #C9A84C;
  --gold-light: #E8D48B;
  --text-dark: #2D3A28;
  --text-mid: #4A5D42;
  --text-light: #7A8F70;
}
```

## Template: Neo-Brutalism

Bold black borders, bright accent colors. Best for: developer tools, code editors.

```css
:root {
  --bg: #FFFFFF;
  --border: #000000;
  --border-width: 3px;
  --accent: #FF6B6B;
  --accent-bg: #FFE8E8;
  --text-dark: #000000;
  --text-mid: #333333;
  --shadow: 4px 4px 0px #000000;   /* Hard shadow */
}
```

**Key pattern**: All cards use `border: var(--border-width) solid var(--border)` and `box-shadow: var(--shadow)`.

## Template: Dark/Terminal

Near-black background, monospace code feel. Best for: CLI tools, developer products.

```css
:root {
  --bg: #0D1117;
  --card-bg: #161B22;
  --border: #30363D;
  --accent: #58A6FF;
  --green: #3FB950;
  --text: #C9D1D9;
  --text-dim: #8B949E;
  --font-mono: 'JetBrains Mono', 'Fira Code', 'Consolas', monospace;
}
```

## Template: Warm/Pastel

Soft gradients, rounded corners. Best for: creative tools, personal brands.

```css
:root {
  --bg: #FFF5F5;
  --card-bg: #FFFFFF;
  --accent: #FF8A80;
  --accent-light: #FFE0DB;
  --purple: #B388FF;
  --purple-light: #E8D5FF;
  --text-dark: #2D2D2D;
  --text-mid: #666666;
  --round: 20px;          /* Extra rounded corners */
}
```

## Template: Minimal/White

Maximum whitespace, single accent color. Best for: premium, luxury, professional.

```css
:root {
  --bg: #FFFFFF;
  --text-dark: #111111;
  --text-mid: #888888;
  --text-light: #CCCCCC;
  --accent: #111111;       /* Usually matches text-dark */
  --accent-light: #F5F5F5;
  --border: #EEEEEE;
}
```

**Key pattern**: Generous padding (80-100px), thin hairlines, no decorative shapes.

## Screenshot Placeholder

For any template, use this pattern when screenshots aren't available yet:

```html
<div class="screenshot-placeholder" style="width:100%;aspect-ratio:16/9;background:var(--gray-100);border:2px dashed var(--gray-300);border-radius:12px;display:flex;flex-direction:column;align-items:center;justify-content:center;color:var(--gray-500);">
  <div style="font-size:48px;margin-bottom:12px;opacity:0.5;">SCREENSHOT</div>
  <div style="font-size:18px;">Replace here</div>
  <div style="font-size:14px;color:var(--gray-300);margin-top:4px;">1920 x 1080</div>
</div>
```

When screenshots are available, replace with base64-embedded image:

```html
<div style="width:100%;border-radius:12px;overflow:hidden;box-shadow:0 2px 16px rgba(0,0,0,0.08);">
  <img src="data:image/png;base64,{BASE64_DATA}" style="width:100%;display:block;object-fit:contain;" />
</div>
```