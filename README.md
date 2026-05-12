# blog-comments

A dedicated repository for hosting blog/portfolio comments powered by **[giscus](https://giscus.app/)** — a comments system built on [GitHub Discussions](https://docs.github.com/en/discussions).

## What is this repository?

This repository acts as the backend for comments on my portfolio site. Each page on the portfolio maps to a GitHub Discussion in this repository. Visitors can leave comments by signing in with their GitHub account.

## Requirements

For giscus to work with this repository, the following must be true:

- The repository is **public**
- **GitHub Discussions** is enabled (Settings → Features → Discussions)
- The **[giscus GitHub App](https://github.com/apps/giscus)** is installed on this repository

## Embedding giscus in the Portfolio

Use the [giscus configuration page](https://giscus.app/) to generate the embed script. Fill in:

| Field | Value |
|---|---|
| Repository | `NiteshBabu/blog-comments` |
| Discussion Category | e.g. `General` or a dedicated `Comments` category |
| Page ↔ Discussion Mapping | `pathname` (recommended) |

The generated `<script>` tag can be dropped into any HTML page or framework component. Example:

```html
<script
  src="https://giscus.app/client.js"
  data-repo="NiteshBabu/blog-comments"
  data-repo-id="YOUR_REPO_ID"
  data-category="General"
  data-category-id="YOUR_CATEGORY_ID"
  data-mapping="pathname"
  data-reactions-enabled="1"
  data-emit-metadata="0"
  data-theme="preferred_color_scheme"
  data-lang="en"
  crossorigin="anonymous"
  async>
</script>
```

> **Note:** Replace `YOUR_REPO_ID` and `YOUR_CATEGORY_ID` with the actual IDs shown on the [giscus configuration page](https://giscus.app/) after selecting this repository.

## How it works

1. A visitor navigates to a portfolio page.
2. giscus loads and maps that page's URL path to a GitHub Discussion in this repository.
3. If no Discussion exists for that page yet, giscus creates one automatically (when the first comment is posted).
4. Visitors sign in with GitHub to post comments; all comments are stored as Discussion replies here.

## Resources

- [giscus documentation](https://giscus.app/)
- [GitHub Discussions documentation](https://docs.github.com/en/discussions)
- [giscus GitHub App](https://github.com/apps/giscus)
