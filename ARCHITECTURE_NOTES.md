# Architecture Notes

## Framework
Astro is used because it is optimized for Markdown-driven static sites and outputs plain HTML/CSS/JS suitable for GitHub Pages.

## Content model
- News posts are Markdown files under `src/content/news/`.
- Frontmatter fields currently used: `title`, `description`, `publishedAt`, `tags`.
- Filename controls the URL slug.

## Rendering
- `src/pages/index.astro` loads Markdown files with `import.meta.glob`, sorts by date, and renders the listing.
- `src/pages/news/[slug].astro` uses `getStaticPaths()` to generate one static page per Markdown file.

## Deployment
- GitHub Actions builds with `npm ci` and `npm run build`.
- The `dist/` directory is uploaded to GitHub Pages.
