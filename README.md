# Markdown News Site

Static news/content website built with Astro. Write articles in Markdown, build to HTML, and publish with GitHub Pages.

## Content guide

See [READ.md](./READ.md) for step-by-step instructions on adding new Markdown content.

## Local preview

```bash
npm run dev
```

Open the local URL shown in terminal.

## Add a news post

Create a new Markdown file in `src/content/news/`, for example:

```md
---
title: "My News Title"
description: "Short summary shown on the home page."
publishedAt: "2026-05-07"
tags: ["company", "update"]
---

Write the full content here.
```

The filename becomes the browser URL: `src/content/news/my-post.md` becomes `/news/my-post/`.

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
