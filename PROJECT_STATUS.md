# Project Status

## Current state
- Astro static site scaffolded at `~/code/astro/markdown-news-site`.
- Markdown-based news content lives in `src/content/news/`.
- Home page lists posts newest-first.
- Dynamic article pages generated at `/news/<filename>/`.
- GitHub Pages workflow added at `.github/workflows/deploy.yml`.
- `READ.md` content guide added for adding new Markdown posts.

## Validation
- `npm run build` passes and generates 2 static pages.

## Next steps
- Decide final GitHub repository name.
- If using GitHub project pages, set `site` and `base` in `astro.config.mjs`.
- Push to GitHub and enable Pages via GitHub Actions.
