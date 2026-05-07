# Project Status

## Current state
- Astro static site scaffolded at `~/code/astro/markdown-news-site`.
- Markdown-based news content now lives under year/month folders: `src/content/news/YYYY/MM/`.
- Home page scans `src/content/news/**/*.md`, sorts posts newest-first, shows the latest 12 posts as cards, and includes a compact archive grouped by year/month.
- Dynamic article pages generated from nested content paths at `/news/YYYY/MM/YYYY-MM-DD-slug/`.
- GitHub Pages workflow added at `.github/workflows/deploy.yml`.
- `README.md` and `READ.md` updated with the new long-term news organization rules.
- Astro `site` and `base` configured for GitHub Pages project URL.

## Validation
- `npm run build` passes and generates 2 static pages.

## Next steps
- Decide final GitHub repository name.
- GitHub Pages project URL configured in `astro.config.mjs`.
- Push to GitHub and enable Pages via GitHub Actions.
