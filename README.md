# WrathSMP Wiki (static)

Static export of the wiki section from `wrathsmp-web`, ready for GitHub Pages.

## Pages

- `index.html` — Player guide (Wiki)
- `changelog.html` — Updates
- `suporte.html` — Support

## Deploy (GitHub Pages)

1. Push this repository to GitHub.
2. In **Settings → Pages**, set **Source** to *Deploy from a branch*.
3. Select the branch (e.g. `main`) and folder `/ (root)`.
4. Save — GitHub Pages will serve `index.html`.

Notes:
- `.nojekyll` is included to disable Jekyll processing.
- This is a static copy (no PHP). Links to the main site are kept where the content lives outside the wiki (e.g. server versions on the homepage).
