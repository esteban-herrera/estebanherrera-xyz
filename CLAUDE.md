# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

Pre-implementation. Only `SPEC.md` exists. The full build spec lives there — read it before starting any implementation work.

## Commands

Once the Astro project is scaffolded:

```bash
npm run dev        # dev server (localhost:4321)
npm run build      # static output to dist/
npm run preview    # preview dist/ locally
```

Cloudflare Pages runs `npm run build` with output dir `dist` on push to `main`.

## Architecture

Astro 4.x static site. All content managed via **Content Collections** (`src/content/config.ts`), not filesystem-based routing directly. Three collections: `writing`, `projects`, `photography`.

Layout hierarchy: `BaseLayout.astro` (html shell + analytics) → `PageLayout.astro` (+ nav/footer/container) → `PostLayout.astro` (+ prose styles). Most pages use `PageLayout`; blog/project post pages use `PostLayout`.

Images for photography live in `public/photography/[album-name]/`. Album metadata (titles, image list, captions) lives in `src/content/photography/*.md` frontmatter — the markdown body is the album description. Use Astro's `<Image />` component everywhere for auto-WebP and lazy loading.

JavaScript is intentionally absent except for the photo lightbox (PhotoSwipe, ~15kb) on `/photography/[album]` pages. Everything else is zero-JS server-rendered Astro.

## Design System ("Graphic Mono")

**Hard constraints — do not deviate:**
- Monospace only (`--font-mono: 'Courier New', Courier, monospace`). No sans-serif, no serif anywhere.
- Zero `border-radius` anywhere in the codebase. All corners sharp.
- No shadows. Design is defined by outlines, not fills or elevation.
- Cream background (`#F5F0EB`), near-black ink (`#0D0D0D`), cobalt accent (`#0047AB`) only.
- No dark mode (v1 decision, intentional).

CSS lives in three files: `global.css` (tokens + reset + typography), `components.css` (nav, cards, buttons, tags), `prose.css` (markdown body styles). All CSS tokens are defined in `global.css` `:root` — never hardcode hex values in component files.

Border variables: `--border-heavy` (2px), `--border-medium` (1.5px), `--border-light` (1px), `--border-accent` (cobalt). Use these, never raw values.

Card variants: default (transparent bg, ink border), featured/highlighted (inverted: ink bg + cream text), accent (transparent + cobalt border). The featured card variant is used for the single highlighted project on the home page.

Section labels (e.g. "WRITING —") are 9–10px, cobalt, uppercase, `letter-spacing: 0.12em`. Never use ASCII `────` in HTML — that was only in the spec mockup.

## Content Schemas

All frontmatter is Zod-validated in `src/content/config.ts`. Key non-obvious fields:
- Writing: `draft: boolean` (default false) — filter these out in all queries
- Projects: `featured: boolean` (default false) — only one should be featured at a time; home page takes `featured: true`
- Projects: `status` enum — `shipped | building | archived`
- Photography: `cover` field is a filename relative to `public/photography/[album]/`, not a full path

## Deployment

Cloudflare Pages connects to GitHub. Every branch push gets a `*.pages.dev` preview URL automatically. Production deploys on push to `main`. No CI config needed.

Cloudflare Web Analytics token goes in `BaseLayout.astro` `<head>` — placeholder `YOUR_TOKEN_HERE` until owner provides it from Cloudflare dashboard.
