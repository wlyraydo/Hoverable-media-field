# Hoverable Media Field

A lightweight, transparent interactive gallery embed for Notion. Thumbnails float with gentle drift, preserve aspect ratios, and open in an edge-to-edge lightbox.

## Quick Start

### 1. Add Your Images

1. Drop your images/videos into the `assets/` folder
2. Edit `media.json` to list them:

```json
[
  { "type": "image", "src": "assets/photo1.jpg" },
  { "type": "image", "src": "assets/photo2.png" },
  { "type": "video", "src": "assets/clip.mp4" }
]
```

That's it. The embed loads `media.json` by default.

### 2. Deploy

**GitHub Pages:**
1. Push the folder to a GitHub repo
2. Settings → Pages → Source: main branch, root folder
3. Your URL: `https://username.github.io/repo-name/`

**Netlify:**
1. Drag the folder to [netlify.com/drop](https://app.netlify.com/drop)
2. Get your URL instantly

**Vercel:**
1. `npx vercel` in the folder
2. Follow prompts

### 3. Embed in Notion

1. Type `/embed` in Notion
2. Paste your deployed URL
3. Resize the block (recommended: full width, 400-600px height)

---

## Configuration

Open `index.html` and find the configuration section near line 242:

```javascript
const MAX_ITEMS = 0;              // 0 = auto-calc, or set 12-28
const THUMB_SIZE_MIN = 160;       // Minimum thumbnail width (px)
const THUMB_SIZE_MAX = 280;       // Maximum thumbnail width (px)
const USE_EXTERNAL_JSON = true;   // Load from media.json
const ENABLE_TEXTURE = false;     // Subtle noise overlay (off by default)
```

### Settings Explained

| Variable | Default | Description |
|----------|---------|-------------|
| `MAX_ITEMS` | `0` | Max thumbnails to show. `0` = auto-calculate based on container size (typically 8-28 items). |
| `THUMB_SIZE_MIN` | `160` | Minimum thumbnail width in pixels. |
| `THUMB_SIZE_MAX` | `280` | Maximum thumbnail width in pixels. Height is calculated from aspect ratio. |
| `USE_EXTERNAL_JSON` | `true` | Load media from `media.json`. Set `false` to use inline `MEDIA_CONFIG` array. |
| `ENABLE_TEXTURE` | `false` | Adds a very subtle noise texture overlay. Keep `false` for clean transparency. |

---

## File Structure

```
hoverable-media-field/
├── index.html      # Main embed file
├── media.json      # Your media list (relative paths)
├── assets/         # Drop your images/videos here
│   ├── image-01.jpg
│   ├── image-02.png
│   └── clip-01.mp4
└── README.md
```

---

## Media Format

Each item in `media.json`:

```json
{
  "type": "image",           // "image" or "video"
  "src": "assets/photo.jpg"  // Relative path or full URL
}
```

**Supported formats:**
- Images: jpg, png, gif, webp
- Videos: mp4, webm (auto-play muted as thumbnails)

**Using URLs instead of local files:**
```json
{ "type": "image", "src": "https://example.com/photo.jpg" }
```

---

## Features

- **True transparency** — works on Notion light and dark mode
- **Aspect ratio preserved** — thumbnails match original image proportions
- **Large thumbnails** — Pinterest-style presence (160-280px width)
- **Auto-sampling** — if you have 200 images, it picks a balanced subset
- **Gentle drift** — items float and bounce off edges
- **Collision avoidance** — thumbnails push apart
- **Hover effects** — scale, glow, z-index boost
- **Edge-to-edge lightbox** — fills the embed region (95% width/height)
- **Shuffle button** — randomize positions (↻ in corner)
- **Keyboard support** — Esc closes lightbox

---

## Customization

### Thumbnail Size Range

Line 258-259 in `index.html`:
```javascript
const THUMB_SIZE_MIN = 160;  // Make larger for bigger thumbnails
const THUMB_SIZE_MAX = 280;  // Increase for more size variety
```

### Max Items Displayed

Line 257:
```javascript
const MAX_ITEMS = 0;   // 0 = auto, or set a fixed number like 15
```

Auto-calc targets ~20% area coverage, clamped between 8-28 items.

### Enable Subtle Texture

Line 261:
```javascript
const ENABLE_TEXTURE = true;  // Adds faint noise overlay
```

### Border Style

Line 29 in the CSS:
```css
border: 1px solid rgba(128, 128, 128, 0.25);
border-radius: 16px;
```

---

## Test Locally

```bash
cd hoverable-media-field
python3 -m http.server 8080
# Open http://localhost:8080
```

Note: You need a local server because `media.json` is fetched via HTTP.

---

## Browser Support

Modern browsers (Chrome, Firefox, Safari, Edge). Uses CSS transforms and requestAnimationFrame for smooth 60fps animation.
