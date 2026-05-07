# How to Add New Content

This site reads news/content from Markdown files inside:

```bash
src/content/news/
```

## 1. Use year/month folders

Always place news posts under this structure:

```bash
src/content/news/YYYY/MM/
```

Example:

```bash
src/content/news/2026/05/2026-05-08-company-update.md
```

This keeps daily news organized after 1–2 years of posts.

## 2. Use a date-based filename

Recommended filename format:

```text
YYYY-MM-DD-short-title.md
```

Example:

```bash
src/content/news/2026/05/2026-05-08-company-update.md
```

This will be available at:

```text
/news/2026/05/2026-05-08-company-update/
```

## 3. Add frontmatter at the top

Every post should start with this block:

```md
---
title: "Your News Title"
description: "Short summary shown on the homepage."
publishedAt: "2026-05-08"
tags: ["news", "company"]
---
```

## 4. Write the content below

Example full file:

```md
---
title: "New Product Launch"
description: "We launched a new product today."
publishedAt: "2026-05-08"
tags: ["product", "launch"]
---

We are happy to announce our new product.

## Key points

- Point one
- Point two
- Point three
```

## 5. Homepage and archive behavior

The homepage automatically:

- scans all Markdown files under `src/content/news/**/*.md`
- sorts posts by `publishedAt`, newest first
- shows the latest 12 posts as cards
- groups all posts by year and month in the archive section

Do not manually add links to the homepage for every day.

## 6. Preview locally

```bash
npm run dev
```

Open the browser URL shown in the terminal.

## 7. Build HTML

```bash
npm run build
```

The generated static HTML is inside:

```bash
dist/
```

## 8. Publish to GitHub Pages

After editing or adding Markdown files:

```bash
git add .
git commit -m "Add new content"
git push
```

GitHub Actions will automatically build and publish the site.
