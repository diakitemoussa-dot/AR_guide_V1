# AR_guide_V1

AR Guide V1 — World Effects AR project (tap-to-place). Built with ECS / WebXR (8th Wall).

## Live demo (GitHub Pages)
`https://diakitemoussa-dot.github.io/AR_guide_V1/`

## Structure
- `index.html` — entry point
- `bundle.js` — app bundle (tap-to-place + reset button)
- `assets/NEW_V01.glb` — 3D model
- `assets/preview.jpg` — landing page preview
- `external/runtime/` — runtime + draco / fonts / splat resources

## Run locally
Open via a local server (required for `fetch` / `wasm`):

```bash
# python
python -m http.server 8000
# or node
npx serve .
```

Then open `http://localhost:8000`

## Deploy
Repo: `https://github.com/diakitemoussa-dot/AR_guide_V1`
GitHub Pages is enabled on `main` branch (`/` root).

## Hosting on GitHub Pages
This project is hosted on GitHub Pages from `main` (`/`). If you fork it:
1. Push to `main`
2. In GitHub → Settings → Pages → Build and deployment → Source: `Deploy from a branch` → Branch: `main` / `/(root)` → Save

XR scripts are loaded from CDN (`cdn.jsdelivr.net`), no local `external/xr` needed.
