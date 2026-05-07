# How to Add New Content

This site reads news/content from Markdown files inside:

```bash
src/content/news/
```

## 1. Create a new Markdown file

Use a clear filename. The filename becomes the browser URL.

Example:

```bash
src/content/news/2026-05-08-company-update.md
```

This will be available at:

```text
/news/2026-05-08-company-update/
```

## 2. Add frontmatter at the top

Every post should start with this block:

```md
---
title: "Your News Title"
description: "Short summary shown on the homepage."
publishedAt: "2026-05-08"
tags: ["news", "company"]
---
```

## 3. Write the content below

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

## 4. Preview locally

```bash
npm run dev
```

Open the browser URL shown in the terminal.

## 5. Build HTML

```bash
npm run build
```

The generated static HTML is inside:

```bash
dist/
```

## 6. Publish to GitHub Pages

After editing or adding Markdown files:

```bash
git add .
git commit -m "Add new content"
git push
```

GitHub Actions will automatically build and publish the site.
