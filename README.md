# Involve Asia — Homepage (Concept 2: Editorial Premium)

A self-contained static homepage. No build step, no server code — just open `index.html`.

## Publish on GitHub Pages
1. Create a new GitHub repository (public).
2. Upload **the contents of this folder** (`index.html`, `js/`, `media/`, `.nojekyll`) to the repo root.
   - Keep the folder structure exactly as-is. Filenames with spaces are fine — GitHub Pages serves them correctly.
3. In the repo: **Settings → Pages → Build and deployment → Source: “Deploy from a branch”**, select branch `main` and folder `/ (root)`, then **Save**.
4. Wait ~1 minute. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Preview locally
Open `index.html` directly in a browser, or run a simple server from this folder:
```
python3 -m http.server 8000
```
then visit `http://localhost:8000`.

## Notes
- `.nojekyll` tells GitHub Pages to serve the files as-is (no Jekyll processing).
- Fonts load from Google Fonts (CDN); everything else (GSAP, images) is bundled locally.
- Motion respects `prefers-reduced-motion` and degrades gracefully if scripts fail to load.
