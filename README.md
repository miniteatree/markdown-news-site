# Markdown News Site

Static news/content website built with Astro. Write articles in Markdown, build to HTML, and publish with GitHub Pages.

## Content guide

See [READ.md](./READ.md) for step-by-step instructions on adding new Markdown content.

## Folder rule for news

News posts must be stored by year and month:

```text
src/content/news/YYYY/MM/YYYY-MM-DD-post-slug.md
```

Example:

```text
src/content/news/2026/05/2026-05-07-company-update.md
```

This keeps the content folder manageable after months or years of daily posts.

## Homepage rule

The homepage is designed for long-term use:

- show only the latest 12 posts as cards
- show older posts in a compact archive grouped by year and month
- do not list every article as one long feed

This avoids a huge homepage after 1–2 years of daily news.

## Local preview

```bash
npm run dev
```

Open the local URL shown in terminal.

## Add a news post

Create a new Markdown file under the correct year/month folder:

```md
---
title: "My News Title"
description: "Short summary shown on the home page."
publishedAt: "2026-05-07"
tags: ["company", "update"]
---

Write the full content here.
```

The folder path becomes part of the browser URL:

```text
src/content/news/2026/05/2026-05-07-company-update.md
```

becomes:

```text
/news/2026/05/2026-05-07-company-update/
```

## Build HTML

```bash
npm run build
```

Generated HTML is in `dist/`.

## Publish on GitHub Pages

1. Create an empty GitHub repository.
2. Push this project to `main`.
3. In GitHub: Settings → Pages → Source → GitHub Actions.
4. The included workflow `.github/workflows/deploy.yml` builds and deploys `dist/` automatically.

If publishing under a project URL like `https://username.github.io/repo-name/`, update `astro.config.mjs` with:

```js
export default defineConfig({
  site: 'https://username.github.io',
  base: '/repo-name',
});
```
