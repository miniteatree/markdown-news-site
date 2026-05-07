# Architecture Notes

## Framework
Astro is used because it is optimized for Markdown-driven static sites and outputs plain HTML/CSS/JS suitable for GitHub Pages.

## Content model
- News posts are Markdown files under `src/content/news/YYYY/MM/`.
- Recommended filename format: `YYYY-MM-DD-short-title.md`.
- Frontmatter fields currently used: `title`, `description`, `publishedAt`, `tags`.
- The nested file path controls the URL slug, so `src/content/news/2026/05/2026-05-07-welcome.md` becomes `/news/2026/05/2026-05-07-welcome/`.

## Homepage and archive
- `src/pages/index.astro` loads Markdown files recursively with `import.meta.glob('../content/news/**/*.md')`.
- Posts are sorted by `publishedAt`, newest first.
- The homepage shows only the latest 12 posts as cards.
- All posts are also grouped into a year/month archive to avoid a very long homepage after years of daily news.

## Rendering
- `src/pages/news/[...slug].astro` uses `getStaticPaths()` to generate one static page per Markdown file, including nested year/month paths.
- Article pages use `import.meta.env.BASE_URL` for safe GitHub Pages links.

## Deployment
- GitHub Actions builds with `npm ci` and `npm run build`.
- The `dist/` directory is uploaded to GitHub Pages.
