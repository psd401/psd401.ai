---
type: Architecture
title: psd401.ai architecture overview
description: High-level architecture of the psd401.ai Next.js 16 site, covering the content-as-source data flow, the five numbered sections and reference library, the route map, the request path, rendering defaults and where each concern lives.
tags: [nextjs, architecture, routing, sections]
openwiki:
  roles: [architecture, repository]
  change_kinds: [routing, sections, rendering]
  source_paths: [src/app, src/lib/site.ts, src/lib/content.ts, next.config.js, src/app/layout.tsx]
  symbols: [SECTIONS, PRACTICE_SECTIONS, ALL_SECTIONS, getConcepts, SITE_URL]
  invariants:
    - Server components by default; client components only for real interaction.
    - One data-section colour per page, except the homepage.
    - Counts are computed from the bundle, never typed in.
  validation_commands: ['bun run type-check', 'bun run build']
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:18:52.442Z
sources:
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-265e89d4576ce88967227792
    resource: repo://scripts/agent-audit.ts
  - id: openwiki-source-3afed8861dcfde25369bd3e5
    resource: repo://scripts/links-audit.ts
  - id: openwiki-source-8d46e58add4326fa55236087
    resource: repo://src/app/layout.tsx
  - id: openwiki-source-7e5ed59b199e4f45df56568d
    resource: repo://src/app/markdown/%5Bpage%5D/route.ts
  - id: openwiki-source-df145297226bfa14fedb9fa3
    resource: repo://src/app/openadaptivedistrict/%5Bfile%5D/route.ts
  - id: openwiki-source-01afbbf49552967677fd17eb
    resource: repo://src/app/page.tsx
  - id: openwiki-source-8d0f263ceba491caec34db6c
    resource: repo://src/app/providers.tsx
  - id: openwiki-source-2c188291b0b118c3d2b66806
    resource: repo://src/app/writing/%5Bslug%5D/page.tsx
  - id: openwiki-source-4dfdd839bcd2009efd377512
    resource: repo://src/components/ds/forms.tsx
  - id: openwiki-source-8146ff9716d916c2b44a4ac4
    resource: repo://src/components/ds/Masthead.tsx
  - id: openwiki-source-a33a8b00ca68bc046ba97233
    resource: repo://src/components/MarkdownContent.tsx
  - id: openwiki-source-1cc94be56da0fe0126486f62
    resource: repo://src/components/TrustPage.tsx
  - id: openwiki-source-0b899f0e2c33ef00be4aa492
    resource: repo://src/lib/all-content.ts
  - id: openwiki-source-4c4ce3729a4d0e09e1daef16
    resource: repo://src/lib/content.ts
  - id: openwiki-source-4ee7cafd38f7932ab79d996b
    resource: repo://src/lib/format.ts
  - id: openwiki-source-92f0a84a67abd5008d54e870
    resource: repo://src/lib/oad.ts
  - id: openwiki-source-bfd547ed68ec1a9c959f822f
    resource: repo://src/lib/okf.ts
  - id: openwiki-source-d06fe61b0ad532cf8722c738
    resource: repo://src/lib/site.ts
  - id: openwiki-source-e3fdcf900fa6f7a1bbaada46
    resource: repo://src/lib/subscribe.ts
  - id: openwiki-source-594bbe8266b7b5dc1dacb434
    resource: repo://src/lib/trust-pages.ts
  - id: openwiki-source-a0756c2724284a3163929428
    resource: repo://src/styles/tokens/colors.css
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:18:52.442Z" }
---

# Architecture overview

psd401.ai is Peninsula School District's public record of its AI work: a Next.js 16 App Router site (React 19, strict TypeScript, Tailwind v4, no component library) with **no database for content**. Markdown files in `src/content/` are read through one loader and rendered by Next.js; the same files double as an agent-readable bundle ([content bundle](content-bundle.md)). The only runtime backend is the [Field Notes newsletter](../integrations/field-notes-newsletter.md) on AWS (DynamoDB + SES). Hosted on AWS Amplify (SSR) ([CI and deploy](../operations/ci-and-deploy.md)).

```mermaid
flowchart LR
  C["src/content markdown and frontmatter"] --> L["src/lib/content.ts loader and Zod schemas"]
  L --> Pg["src/app pages: index and slug routes"]
  L --> M["machine routes: llms, okf, sitemap, feed, content.json"]
  L --> S["search and related"]
  Site["src/lib/site.ts sections"] --> Pg
  Site --> M
  Pg --> DS["src/components/ds design system"]
  Sub["SubscribeForm"] --> API["api/subscribe route"] --> AWS[("DynamoDB and SES")]
```

*Content flows one way: files → loader → pages and machine surfaces.*

## Sections

`src/lib/site.ts` is the single source of truth for section navigation, breadcrumbs, the sitemap and llms.txt section structure, and each section's `href`. Five permanently numbered sections appear in the masthead (`SECTIONS`, which the masthead maps from): 01 Guidance, 02 Writing, 03 Presentations, 04 Software, 05 Open Adaptive District. **Never renumber.** The "reference library" (`PRACTICE_SECTIONS`, hub `/practice`: use cases, tools, research) is deliberately footer-linked and unnumbered, and its URLs are unchanged from before the 2026 redesign. `ALL_SECTIONS` is the union of both lists; search, related content and the flat concept view look content directories up against it.

A concept's own URL is not derived from `site.ts`: it is the `resource` field in its frontmatter. The sitemap, search, JSON-LD and related-content all read that field, so a wrong `resource` shows up everywhere at once.

## Route map (`src/app`)

| Area | Routes | Notes |
| --- | --- | --- |
| Section lists + details | `guidance`, `writing`, `presentations`, `software`, `tools`, `articles` each with `page.tsx` + `[slug]/page.tsx` | `generateStaticParams` from `getConcepts`; `generateMetadata` uses `resource` as canonical and falls back to `DEFAULT_OG_IMAGE`. |
| Use cases | `use-cases/page.tsx`, `use-cases/[category]/page.tsx`, `[category]/[slug]/page.tsx` | Category is the raw, URL-encoded frontmatter value (`src/lib/use-cases.ts`). |
| OAD | `open-adaptive-district/page.tsx`, `open-adaptive-district/[slug]`, `openadaptivedistrict/[file]` | See [OAD](open-adaptive-district.md). |
<!-- openwiki: broken internal link [trust-pages.md] file "trust-pages.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Utility pages | `search`, `practice`, `about`, `contact`, `privacy`, `okf/page.tsx`, `field-notes/{confirm,unsubscribe}` | Trust pages share the `TrustPage` component and `src/lib/trust-pages.ts`. See [trust pages](trust-pages.md). |
| Machine/API | `llms.txt`, `llms-full.txt`, `okf/[...path]`, `markdown/[page]`, `sitemap.xml`, `feed.xml`, `api/content.json`, `api/robots`, `api/subscribe`, `api/field-notes/*` | See [machine-readable surfaces](machine-readable-surfaces.md). |
| Chrome | `layout.tsx`, `providers.tsx`, `opengraph-image.tsx`, `not-found.tsx` | `layout.tsx` loads four `next/font` families and Google Analytics `lazyOnload`; the privacy text must track this. |

Pre-redesign URLs still resolve: `next.config.js` holds permanent redirects for the retired paths (for example `/blog`, `/policies`, `/aistudio` and the old `/openadaptivedistrict` index). `/tools`, `/articles` and `/use-cases` were deliberately not moved and have no redirects. Redirects are checked by `bun run links:audit`.

UI building blocks, JSON-LD, search and related-content are covered in [site UI and discovery](site-ui.md).

## Request path

A concept page such as `/writing/<slug>` is handled by its `[slug]/page.tsx`, which calls the shared loader. Build-time enumeration uses `generateStaticParams`; slugs not enumerated are still rendered on demand.

```mermaid
sequenceDiagram
  participant B as Browser
  participant N as Next router
  participant P as Concept page
  participant L as Content loader
  participant F as Content files
  B->>N: GET /writing/my-post
  N->>P: render with slug
  P->>L: getConcept writing slug
  L->>F: read writing/slug.md
  F-->>L: raw markdown with frontmatter
  L->>L: matter parse then schema safeParse
  alt missing or invalid
    L-->>P: null
    P-->>B: notFound
  else valid
    L-->>P: concept with body
    P-->>B: HTML page with markdown body
  end
```

*Concept request: the page asks the loader for one slug; an unreadable or invalid file returns null and becomes a 404.*

- `getConcept` refuses slugs containing `/`, `\` or `..`. `getConcepts` skips the reserved OKF filenames `index.md` and `log.md`, so they never become entries.
- Invalid frontmatter is logged and the file is dropped from that listing; it does not throw during a live render. `bun run content:validate` is the strict check that fails CI.
- Both loader functions are wrapped in React `cache`, so a page and a layout that read the same directory hit the filesystem once per request.
- Before routing, `next.config.js` rewrites requests whose `Accept` header asks for `text/markdown` and not `text/html`: `/` goes to the markdown home, trust pages to their markdown key, concept URLs to the raw bundle file under `/okf`. Unmatched markdown requests fall back to a markdown 404. Browsers always send `text/html`, so they are not affected. See [machine-readable surfaces](machine-readable-surfaces.md).

## Rendering rules

- Server components by default (HeroUI was removed because it forced client index pages). `'use client'` is limited to real interaction: `Masthead`, `ThemeToggle`, `SubscribeForm` (in `components/ds/forms.tsx`), `ContentIndex`, `MarkdownContent`, `FieldNotesAction`, `OadCopyButtons`, and the root `providers.tsx`, which wraps `next-themes` with the `data-theme` attribute that drives dark mode.
- Each page wrapper sets `data-section` once (`writing`, `software`, `guidance`, `presentations`, `oad`, `practice`); colour is read through `var(--sec)`. `practice` maps to the ink colour rather than a section colour. The homepage is the one page that sets several bands, one per section.
- Counts shown on the site come from `getCounts()` in `src/lib/content.ts`, computed from the bundle.
- Dates are calendar dates parsed as UTC (`formatDate` in `src/lib/format.ts`).
- `next.config.js` also pins `turbopack.root`, configures AVIF/WebP images with remote patterns, and owns redirects/rewrites.

## Change navigation

- Adding or changing a section: edit `src/lib/site.ts` first, then the pieces listed in the [recipe](content-bundle.md#change-recipes).
- New page: copy the sibling `[slug]/page.tsx` pattern (metadata, `JsonLd`, `Breadcrumb`, `Related`).
- Validate: `bun run type-check && bun run lint`; `bun run build` is the conditional full check when routes, metadata or static params change.
- Route-level checks are scripts rather than unit tests: `scripts/links-audit.ts` fetches every `STATIC_ROUTES` entry and redirect, and `scripts/agent-audit.ts` checks markdown negotiation, 404s and trust pages. No `*.test` or `*.spec` files were found in the repository.
