# Rocket Plants

Plant hire for trade-show stands and events in Spain (ES / CA / EN).
Mockup — static site: `index.html` (home) and `logos.html` (logo options).

Run locally: `python3 -m http.server 4195`

## Catalogue & admin
- Products, packages, venues, gallery and contact live in `data/catalog.json`; the site reads it on load.
- `/admin/` edits that file and uploads photos to `img/` through the GitHub API, using a fine-grained
  token (this repo only, Contents: read & write). GitHub Pages redeploys about a minute after publishing.
