# Troubleshooting

## html2canvas Exports Blank/Missing Images

**Cause**: Local file references (`src="screenshot.png"`) are blocked by CORS on `file://` protocol.

**Fix**: Convert all images to base64 data URIs before export:
```python
import base64
with open('screenshot.png', 'rb') as f:
    data = base64.b64encode(f.read()).decode()
b64_uri = f'data:image/png;base64,{data}'
# Replace <img src="screenshot.png"> with <img src="{b64_uri}">
```

**Never use**: `<img src="file:///...">` or `<img src="local.png">` — both fail in html2canvas.

## Export Images Are Blurry

**Cause**: Default html2canvas `scale` is 1, producing 1080×1440 images. Social platforms compress these.

**Fix**: Use `scale: 2` in html2canvas config, producing 2160×2880 PNG:
```javascript
html2canvas(card, { scale: 2, useCORS: true, allowTaint: true, backgroundColor: null })
```

## Card Not Showing / HTML Structure Broken

**Cause**: Mismatched `<div>` / `</div>` tags. One missing closing tag can nest cards inside each other.

**Fix**: Always verify div balance before delivering:
```python
with open('cards.html', 'r', encoding='utf-8') as f:
    content = f.read()
opens = content.count('<div')
closes = content.count('</div>')
assert opens == closes, f'Unbalanced: {opens} opens, {closes} closes'
```

## xl2canvas Cannot Read Local Images on file:// Protocol

**Same as the CORS issue above**. The browser's `XMLHttpRequest` cannot access `file://` resources. Use base64 embedding instead.

**Alternative approach** (avoid — fragile): Run a local HTTP server (`python -m http.server`) and open `http://localhost:8000/cards.html` instead of `file://`. This makes local images accessible to html2canvas. But base64 embedding is more reliable.

## File Size Too Large (Base64 Images)

**Cause**: Each base64-encoded PNG adds ~33% overhead. Four 1920×1080 screenshots can add 2-4MB.

**Mitigation**:
- Compress screenshots before encoding (use PNG optimization or convert to JPEG for photos)
- JPEG base64 is smaller: `data:image/jpeg;base64,...`
- Consider reducing screenshot resolution if detail isn't needed (e.g., 1280×720 instead of 1920×1080)

## Google Fonts Not Loading

**Cause**: Requires internet connection. If user is offline, fonts fall back to system fonts.

**Fix**: The `@import` URL is fine for most cases. If offline support is critical, download font files and embed as base64 in `@font-face` rules. This significantly increases file size and is usually unnecessary.

## Screenshot Placeholder Sizing

When embedding screenshots, use `object-fit: contain` to maintain aspect ratio:
```html
<img src="data:image/png;base64,..." style="width:100%;display:block;object-fit:contain;" />
```

For side-by-side layout (2 screenshots per row):
```html
<div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;">
  <img ... />
  <img ... />
</div>
```

For full-width single screenshot (recommended for readability):
```html
<div style="width:100%;border-radius:12px;overflow:hidden;box-shadow:0 2px 16px rgba(0,0,0,0.08);">
  <img ... style="width:100%;display:block;object-fit:contain;" />
</div>
```