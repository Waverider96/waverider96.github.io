# waverider96 — personal website

A simple, dependency-free personal site built with plain HTML, CSS and JavaScript, ready for GitHub Pages.

## Files
- `index.html` — page content (edit the About text and project cards here)
- `style.css` — styles, including light/dark themes
- `script.js` — theme toggle, footer year, scroll animations
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Publish on GitHub Pages
1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Pick the branch with these files and the `/ (root)` folder, then **Save**.
4. After a minute the site is live at `https://waverider96.github.io/website/`.

Tip: to serve it at `https://waverider96.github.io/` instead, rename the repository to `waverider96.github.io`.

## Preview locally
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.
