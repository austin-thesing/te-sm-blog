# EDGE UNIT

Blog theme for **Astro** — Teenage Engineering modules × Swiss grid × Mirror's Edge trajectory red.

## Stack

- Astro 7
- Content Collections (Markdown)
- Zero UI framework — pure CSS design system

## Commands

```bash
npm install
npm run dev
npm run build
npm run preview
```

## Content

Add posts in `src/content/blog/*.md`:

```md
---
title: "Your title"
description: "One-line summary"
pubDate: 2026-07-08
heroLabel: "LABEL"
tags: ["design"]
featured: false
---

Body in Markdown.
```

## Design DNA

| Reference | Manifestation |
|-----------|---------------|
| Teenage Engineering | Color modules, unit IDs, silk-screen mono labels |
| Swiss Design | Hard rules, extreme type scale, 48px grid substrate |
| Mirror's Edge | White substrate, single red path, hazard stripes |

## Structure

```
src/
  components/   SiteHeader, SiteFooter, PostCard
  content/blog/ Markdown posts
  layouts/      BaseLayout
  pages/        index, blog, about, 404, rss
  styles/       global.css design tokens
```
