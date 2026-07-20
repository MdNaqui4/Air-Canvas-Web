# Air Canvas — Web Edition

A browser port of the AI Virtual Air Canvas desktop app. Everything —
camera capture, hand tracking (MediaPipe Tasks Vision, WASM), gesture
recognition, and the drawing engine — runs **client-side in the
visitor's browser**. No server, no video upload, no backend required.

It's a single file: `index.html`. That's the whole app.

## Try it locally first

Because camera access requires a "secure context," you can't just
double-click the file — open it through a local web server:

```bash
cd air-canvas-web
python3 -m http.server 8000
# then open http://localhost:8000 in Chrome, Edge, or Firefox
```

## Deploy for free

Any static host works since there's no build step and no backend.
Pick whichever you're most comfortable with:

### Option A — Vercel (drag and drop, no CLI)
1. Go to https://vercel.com and sign up / log in (GitHub login is easiest).
2. Click **Add New → Project → Deploy without Git** (or drag the
   `air-canvas-web` folder onto the "Import" screen).
3. Vercel detects it as a static site — click **Deploy**. Done in ~30s.
4. You get a free `your-project.vercel.app` URL with HTTPS.

### Option B — Netlify (drag and drop)
1. Go to https://app.netlify.com/drop
2. Drag the `air-canvas-web` folder straight onto the page.
3. It deploys instantly to a free `your-project.netlify.app` URL.

### Option C — Cloudflare Pages
1. Go to https://pages.cloudflare.com, sign up / log in.
2. **Create a project → Upload assets**, upload the folder.
3. Deploy — you get a free `your-project.pages.dev` URL.

### Option D — GitHub Pages (good if you want it versioned in Git)
1. Push this folder to a new GitHub repo (`index.html` at the repo root).
2. In the repo: **Settings → Pages → Source: Deploy from branch → main / root**.
3. GitHub gives you `https://<username>.github.io/<repo>/` (HTTPS by default).

All four are genuinely free for a project like this (static file,
no server-side compute, MediaPipe's model is fetched from Google's
public CDN by the visitor's browser, not by your host).

## Notes / limitations of this port

- **Camera & HTTPS**: browsers only allow webcam access on `https://`
  or `localhost`. All four hosts above serve HTTPS automatically.
- **Shape tools** (rectangle/circle/arrow/etc.) from the original
  `drawing.py` engine weren't wired into the desktop app's UI either
  (only freehand drawing was exposed), so this port keeps the same
  scope: freehand strokes across 6 tools + eraser.
- **Load from PNG** uses a simple file picker instead of a native
  file dialog, but restores onto the canvas the same way.
- Gesture logic (finger-extension geometry, pinch/hold/double-pinch
  timing, One-Euro smoothing, Catmull-Rom stroke interpolation) is a
  line-for-line port of the Python `gestures/` and `core/smoothing.py`
  modules — same thresholds, same debounce/hold timings.

## Customizing

Everything lives in `index.html`:
- `CONFIG` object near the top of the `<script>` — pinch threshold,
  brush sizes, palette colors, smoothing parameters.
- `TOOL_PROFILES` — per-tool opacity/blur/size multipliers.
- CSS custom properties at the top of `<style>` for the color theme.
