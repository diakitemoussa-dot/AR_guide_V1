# guide_AR_V1

AR guide project — built with ECS / WebXR.

## Live demo (GitHub Pages)
After the first push, GitHub Pages will be enabled on the `main` branch (`/` root):
`https://diakitemoussa-dot.github.io/guide_AR_V1/`

## Structure
- `index.html` — entry point
- `bundle.js` — app bundle
- `assets/NEW_V01.glb` — 3D model
- `external/runtime/` — runtime + draco / fonts / splat resources
- `external/xr/` — WebXR (face / slam) + models

## Run locally
Just open `index.html` via a local server (required for `fetch` / `wasm`):

```bash
# python
python -m http.server 8000
# or node
npx serve .
```

Then open `http://localhost:8000`

## Deploy
Repo is hosted at `https://github.com/diakitemoussa-dot/guide_AR_V1`
