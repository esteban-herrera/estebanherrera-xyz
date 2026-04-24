# estebanherrera.xyz — Site Spec

Handoff document for Claude Code. Build a personal portfolio/blog site for a product manager, photographer, and builder. All decisions are final unless noted otherwise.

-----

## 1. Project Overview

A personal site serving four content types: written thoughts, project showcases, photography galleries, and an about/portfolio page. The domain `estebanherrera.xyz` is already owned. The site must be fast, low-maintenance, and deployable via `git push`.

-----

## 2. Tech Stack

|Layer            |Decision                                  |Notes                                                              |
|-----------------|------------------------------------------|-------------------------------------------------------------------|
|Framework        |**Astro 4.x**                             |Static output, Content Collections API for all content types       |
|Styling          |**Vanilla CSS with CSS custom properties**|No Tailwind, no CSS-in-JS — keep it lean and readable              |
|JavaScript       |**Minimal / zero by default**             |Islands only where needed (e.g. photo lightbox)                    |
|Package manager  |**npm**                                   |Standard, no opinions                                              |
|Hosting          |**Cloudflare Pages**                      |Free tier, unlimited bandwidth, preview deployments on push        |
|Domain           |**estebanherrera.xyz**                    |Point DNS to Cloudflare Pages after deploy                         |
|Analytics        |**Cloudflare Web Analytics**              |Free, cookieless, no GDPR overhead — add the one-line script tag   |
|Content authoring|**Markdown (.md) files**                  |Written in Obsidian, committed to repo                             |
|Images           |**Astro’s built-in `<Image />` component**|Auto-optimizes, generates WebP, lazy loads                         |
|Version control  |**GitHub**                                |Cloudflare Pages connects to GitHub repo, deploys on push to `main`|

### Astro config flags

```js
// astro.config.mjs
export default defineConfig({
  output: 'static',
  site: 'https://estebanherrera.xyz',
  integrations: [], // add @astrojs/sitemap once content exists
});
```

-----

## 3. Site Structure & Routes

```
/                     → Home (intro, recent writing, featured project, latest photo)
/writing              → Blog index (all posts, sorted by date desc)
/writing/[slug]       → Individual post page
/projects             → Project index (card grid)
/projects/[slug]      → Individual project page
/photography          → Gallery index (masonry grid of albums)
/photography/[album]  → Individual album (lightbox-enabled grid)
/about                → About page + resume link + contact
/404                  → Custom 404
```

### Astro Content Collections structure

```
src/
  content/
    config.ts               ← Zod schemas for all collections
    writing/
      post-slug.md
    projects/
      project-slug.md
    photography/
      album-slug.md          ← Markdown file describes album; images live in public/
```

### Writing post frontmatter schema

```ts
// z = zod
{
  title: z.string(),
  date: z.date(),
  description: z.string(),
  tags: z.array(z.string()).optional(),
  draft: z.boolean().default(false),
}
```

### Project frontmatter schema

```ts
{
  title: z.string(),
  date: z.date(),
  description: z.string(),
  tags: z.array(z.string()).optional(),
  url: z.string().url().optional(),       // live URL if deployed
  github: z.string().url().optional(),
  status: z.enum(['shipped', 'building', 'archived']),
  featured: z.boolean().default(false),
}
```

### Photography album frontmatter schema

```ts
{
  title: z.string(),
  date: z.date(),
  description: z.string(),
  cover: z.string(),          // filename relative to public/photography/[album]/
  images: z.array(z.object({
    file: z.string(),
    caption: z.string().optional(),
  })),
}
```

-----

## 4. Design System — “Graphic Mono”

### Core aesthetic

Outlined, editorial, high-contrast. Inspired by bold print design — thick strokes, no fills on cards, monospaced type throughout. One cobalt blue accent on a cream/off-white background. Haring-influenced in its commitment to stroke weight and raw contrast, not in imagery.

### Color tokens

```css
:root {
  --color-bg:        #F5F0EB;   /* cream — page background */
  --color-surface:   #EDEAE4;   /* slightly darker cream — subtle card bg */
  --color-ink:       #0D0D0D;   /* near-black — all primary text and borders */
  --color-ink-muted: #555555;   /* secondary text, dates, metadata */
  --color-ink-faint: #AAAAAA;   /* tertiary — placeholder, disabled */
  --color-accent:    #0047AB;   /* cobalt blue — links, labels, hover states */
  --color-accent-bg: #E8EEF8;   /* light cobalt tint — accent bg without full saturation */
  --color-invert-bg: #0D0D0D;   /* inverted surface — used on featured/highlighted cards */
  --color-invert-fg: #F5F0EB;   /* text on inverted surface */
}
```

> No dark mode in v1. The cream/black contrast is intentional and strong enough on its own. Revisit in v2 if needed.

### Typography

```css
:root {
  --font-mono: 'Courier New', Courier, monospace;
  /* All body, UI, labels, and headings use --font-mono */
  /* No sans-serif. No serif. Monospace only — this is the design. */
}

body {
  font-family: var(--font-mono);
  font-size: 16px;
  line-height: 1.75;
  color: var(--color-ink);
  background: var(--color-bg);
}

h1 { font-size: clamp(2rem, 5vw, 3.5rem); font-weight: 700; letter-spacing: -0.02em; line-height: 1.0; }
h2 { font-size: 1.5rem; font-weight: 700; letter-spacing: -0.01em; }
h3 { font-size: 1rem; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; }
```

### Spacing & layout

```css
:root {
  --space-xs:  4px;
  --space-sm:  8px;
  --space-md:  16px;
  --space-lg:  32px;
  --space-xl:  64px;
  --space-2xl: 128px;

  --max-width: 900px;
  --gutter:    clamp(1rem, 4vw, 3rem);
}

.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 var(--gutter);
}
```

### Border system

The design is defined by thick outlines, not shadows or fills. Use these consistently:

```css
--border-heavy:  2px solid var(--color-ink);      /* section dividers, nav bottom, card outlines */
--border-medium: 1.5px solid var(--color-ink);    /* buttons, tags, UI chrome */
--border-light:  1px solid var(--color-ink-faint); /* subtle separators */
--border-accent: 2px solid var(--color-accent);   /* accent/featured elements */
```

No `border-radius` anywhere. Zero. All corners are sharp. This is intentional.

### Component patterns

**Navigation**

```
ESTEBAN HERRERA                [writing] [projects] [photography] [about]
────────────────────────────────────────────────────────────────────────── (3px border-bottom)
```

- Logo/name: uppercase, font-weight 700, links to `/`
- Nav links: bordered pills (`border: var(--border-medium)`), active state inverts (ink bg, cream text)
- Sticky on scroll with `position: sticky; top: 0; background: var(--color-bg); z-index: 100;`

**Post/Project cards**

```
┌─────────────────────────────┐    ← 2px ink border
│ WRITING —                   │    ← 9px, uppercase, cobalt, letter-spacing
│ Title of the post here      │    ← 14px, ink
│ 2025-04-01 · 4 min read     │    ← 11px, muted
└─────────────────────────────┘
```

Three card variants:

1. **Default** — transparent bg, ink border
1. **Featured / highlighted** — inverted (ink bg, cream text, cobalt label)
1. **Accent** — transparent bg, cobalt border

**Buttons / CTAs**

```css
.btn {
  display: inline-block;
  padding: 4px 14px;
  border: var(--border-medium);
  color: var(--color-ink);
  background: transparent;
  font-family: var(--font-mono);
  font-size: 12px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
  text-decoration: none;
}
.btn:hover { background: var(--color-ink); color: var(--color-invert-fg); }
.btn-accent { border-color: var(--color-accent); color: var(--color-accent); }
.btn-accent:hover { background: var(--color-accent); color: #fff; }
.btn-solid { background: var(--color-ink); color: var(--color-invert-fg); }
.btn-solid:hover { background: var(--color-accent); border-color: var(--color-accent); }
```

**Section labels**
All section labels (category markers, metadata labels) follow this pattern:

```
WRITING —
```

`9–10px, var(--color-accent), font-weight: 700, letter-spacing: 0.12em, text-transform: uppercase`

**Horizontal rules / dividers**
Use `<hr>` styled as `border: none; border-top: var(--border-heavy); margin: var(--space-lg) 0;`
Never use decorative `────` ASCII strings in actual HTML — that was the mockup.

-----

## 5. Page-by-Page Layout Notes

### `/` Home

- Full-width nav
- Hero: large H1 with name/descriptor, short bio paragraph with left cobalt border, two CTA buttons
- “Recent writing” section: 3 most recent posts as cards in a grid
- “Featured project”: single featured card (inverted style)
- “Latest photography”: 4-image grid, links to `/photography`
- Footer: simple, one line, links + copyright

### `/writing` index

- Page header: `WRITING —` label + H1 + description
- Full list of posts, sorted by date, as cards
- Simple tag filter (JS island, optional for v1)

### `/writing/[slug]`

- Title, date, estimated read time
- Prose body with these custom prose styles:
  - `blockquote`: left border `var(--border-accent)`, padding-left, italic
  - `code`: monospace already, add ink bg tint, 1px border
  - `a`: cobalt, underlined only on hover
  - Images: full-width, ink border

### `/projects` index

- Card grid (2-col on desktop, 1-col mobile)
- Status badge: `SHIPPED`, `BUILDING`, `ARCHIVED` — each a small outlined pill
- Tech tags as small bordered labels

### `/projects/[slug]`

- Project title, status, description
- Optional link buttons (live URL, GitHub)
- Full markdown body

### `/photography` index

- Album grid: large image tiles (album covers), album title overlaid or below
- Masonry or equal-height grid — pick based on what Astro’s Image component makes easiest

### `/photography/[album]`

- Album title + description
- Grid of photos
- Lightbox on click (use a lightweight JS library — `PhotoSwipe` is the rec, ~15kb)

### `/about`

- Short bio
- Downloadable resume link (PDF in `public/`)
- Skills/experience section (keep it brief — this isn’t LinkedIn)
- Contact section: email link, GitHub, LinkedIn

-----

## 6. File & Folder Structure

```
estebanherrera-xyz/
├── astro.config.mjs
├── package.json
├── tsconfig.json
├── .gitignore
├── public/
│   ├── favicon.svg
│   ├── resume.pdf
│   └── photography/
│       └── [album-name]/
│           ├── cover.jpg
│           └── *.jpg
├── src/
│   ├── content/
│   │   ├── config.ts
│   │   ├── writing/
│   │   ├── projects/
│   │   └── photography/
│   ├── layouts/
│   │   ├── BaseLayout.astro      ← html shell, meta, analytics script
│   │   ├── PageLayout.astro      ← BaseLayout + nav + footer + container
│   │   └── PostLayout.astro      ← PageLayout + prose styles
│   ├── components/
│   │   ├── Nav.astro
│   │   ├── Footer.astro
│   │   ├── PostCard.astro
│   │   ├── ProjectCard.astro
│   │   ├── PhotoGrid.astro
│   │   └── Tag.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── writing/
│   │   │   ├── index.astro
│   │   │   └── [slug].astro
│   │   ├── projects/
│   │   │   ├── index.astro
│   │   │   └── [slug].astro
│   │   ├── photography/
│   │   │   ├── index.astro
│   │   │   └── [album].astro
│   │   ├── about.astro
│   │   └── 404.astro
│   └── styles/
│       ├── global.css            ← tokens, reset, base typography
│       ├── components.css        ← btn, card, tag, nav, footer
│       └── prose.css             ← markdown body styles
```

-----

## 7. Cloudflare Pages Deployment

### Initial setup

1. Push repo to GitHub (e.g. `github.com/esteban/estebanherrera-xyz`)
1. Log in to Cloudflare Pages → Connect to Git → select repo
1. Build settings:
- **Framework preset**: Astro
- **Build command**: `npm run build`
- **Build output directory**: `dist`
1. Add custom domain `estebanherrera.xyz` in Pages settings
1. Update nameservers at registrar to Cloudflare (if not already)

### Cloudflare Web Analytics

Add to `BaseLayout.astro` `<head>`:

```html
<script defer src='https://static.cloudflareinsights.com/beacon.min.js'
  data-cf-beacon='{"token": "YOUR_TOKEN_HERE"}'></script>
```

Token is generated in the Cloudflare dashboard under Web Analytics.

### Preview deployments

Every branch push automatically gets a `*.pages.dev` preview URL. No config needed.

-----

## 8. Seed Content

Bootstrap the site with the following placeholder content so all routes render on first build:

**Writing**: One post — `on-building-in-the-dark.md`
**Projects**: Two entries — `threadline.md` (status: building), `mnml-fm.md` (status: shipped)
**Photography**: One album — `pacific-northwest.md` with 4 placeholder images
**About**: Basic bio, placeholder resume PDF link

Use realistic but minimal lorem content — enough to validate all layouts render correctly.

-----

## 9. Out of Scope for v1

- Dark mode
- Search
- RSS feed (add in v2 — Astro has a built-in integration)
- Comments
- CMS integration
- Newsletter
- i18n

-----

## 10. Open Questions / Decisions Deferred

|Question                                                |Decision needed by                    |
|--------------------------------------------------------|--------------------------------------|
|Lightbox library: PhotoSwipe vs simpler custom solution?|Before building `/photography/[album]`|
|Tag filtering on `/writing`: v1 or v2?                  |Low priority, default to v2           |
|Resume PDF: host in `public/` or link to external?      |Owner decision                        |
