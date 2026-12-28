---
type: "Reference"
title: "Architecture overview"
description: "System-level map of the psd401.ai Next.js 16 App Router site: route map, the five numbered sections, rendering defaults, the single content loader, the one runtime AWS backend (Field Notes on DynamoDB and SES), and the stack and version table read from package.json."
tags: ["architecture", "nextjs", "app-router", "content-loader", "routing", "field-notes", "aws", "stack"]
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:13.397Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-7eb3baf3e9deaac32df9d548
    resource: repo://amplify.yml
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-265e89d4576ce88967227792
    resource: repo://scripts/agent-audit.ts
  - id: openwiki-source-3afed8861dcfde25369bd3e5
    resource: repo://scripts/links-audit.ts
  - id: openwiki-source-97f8c9fd681651ca42c40e53
    resource: repo://src/app/api/subscribe/route.ts
  - id: openwiki-source-8d46e58add4326fa55236087
    resource: repo://src/app/layout.tsx
  - id: openwiki-source-7e5ed59b199e4f45df56568d
    resource: repo://src/app/markdown/%5Bpage%5D/route.ts
  - id: openwiki-source-d2cbd855c55eb93b5660937f
    resource: repo://src/app/okf/page.tsx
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
  - id: openwiki-source-8db127982e2e8ca60e822ee5
    resource: repo://src/components/SiteChrome.tsx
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
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:13.397Z" }
---


# Architecture overview

psd401.ai is Peninsula School District's public record of its AI work: a Next.js 16 App Router site (React 19, strict TypeScript, Tailwind v4, no component library). The content itself has **no database**. Markdown files in `src/content/` are read through one loader and rendered by Next.js; the same files double as an agent-readable bundle ([content bundle](content-bundle.md)). The only runtime backend is the [Field Notes newsletter](../integrations/field-notes-newsletter.md) on AWS (DynamoDB + SES), used only by the subscription flow. The site is built and hosted on AWS Amplify (SSR) ([CI and deploy](../operations/ci-and-deploy.md)).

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

*Content flows one way: files, then the loader, then pages and machine surfaces. The subscription flow is the only path that leaves the content pipeline, and it writes to DynamoDB and SES, not to content files.*

## Stack and versions

Versions below are read from `package.json`; the ranges are the declared dependency ranges, and `bun.lock` pins the resolved versions. `next` is the one exact pin (no caret), so it is the only framework version that changes only by an explicit edit.

| Concern | Declared in `package.json` | Notes |
| --- | --- | --- |
| Framework | `next` `16.5.1` (exact pin) | App Router, `next.config.js` owns redirects and rewrites. |
| UI | `react` and `react-dom` `^19.3.1` | Server components by default. |
| Language | `typescript` `~6.0.3` | `tsconfig.json` runs `strict` with `@/*` mapped to `./src/*`. |
| Styling | `tailwindcss` and `@tailwindcss/postcss` `^4.3.5` | Tailwind v4 through PostCSS. |
| Validation | `zod` `^4.6.7` | Frontmatter schemas in `src/lib/schemas.ts`. |
| AWS | `@aws-sdk/client-dynamodb`, `@aws-sdk/lib-dynamodb`, `@aws-sdk/client-sesv2` `^3.1189.0` | AWS SDK v3, used only by the Field Notes driver. |
| Content parsing | `gray-matter` `^4.0.3`, `react-markdown` `^10.1.0` | Frontmatter and markdown body rendering. |
| Runtime | `engines.node` `>=24` | `ci.yml`, `psd-ci.yml` and `amplify.yml` all set Node 24; Bun `1.2.23` installs and runs scripts in all three. |

## Sections

`src/lib/site.ts` is the single source of truth for section navigation, breadcrumbs, the sitemap and llms.txt section structure, and each section's `href`. Five permanently numbered sections (`SECTIONS`) appear in the masthead, which maps them through `MASTHEAD_SECTIONS`. **Never renumber.**

| No. | Name | Route | `data-section` key | Content directory | OKF `type` |
| --- | --- | --- | --- | --- | --- |
| 01 | Guidance | `/guidance` | `guidance` | `guidance` | `policy` |
| 02 | Writing | `/writing` | `writing` | `writing` | `post` |
| 03 | Presentations | `/presentations` | `presentations` | `presentations` | `presentation` |
| 04 | Software | `/software` | `software` | `software` | `software` |
| 05 | Open Adaptive District | `/open-adaptive-district` | `oad` | `open-adaptive-district` | `protocol` |

The "reference library" (`PRACTICE_SECTIONS`, hub `/practice`) is deliberately not a sixth numbered section and is not in the masthead. It is linked from the footer and from the sections it supports. Its three entries are Use cases (`/use-cases`, `use-cases`, `use-case`), Tools (`/tools`, `tools`, `tool`) and Research (`/articles`, `articles`, `research`). These URLs are unchanged from before the 2026 redesign on purpose. `ALL_SECTIONS` is the union of both lists; search, related content and the flat concept view look content directories up against it.

A concept's own URL is not derived from `site.ts`: it is the `resource` field in its frontmatter. The sitemap, search, JSON-LD and related-content all read that field, so a wrong `resource` shows up everywhere at once.

The App Router has no route groups: `src/app` contains no parenthesised folders. Each section is a plain top-level folder, so the URL and the folder name are the same.

## Route map (`src/app`)

| Area | Routes | Notes |
| --- | --- | --- |
| Section lists + details | `guidance`, `writing`, `presentations`, `software`, `tools`, `articles` each with `page.tsx` + `[slug]/page.tsx` | `generateStaticParams` from `getConcepts`; `generateMetadata` uses `resource` as canonical and falls back to `DEFAULT_OG_IMAGE`. |
| Use cases | `use-cases/page.tsx`, `use-cases/[category]/page.tsx`, `use-cases/[category]/[slug]/page.tsx` | Category is the raw, URL-encoded frontmatter value (`src/lib/use-cases.ts`). |
| OAD | `open-adaptive-district/page.tsx`, `open-adaptive-district/[slug]`, `openadaptivedistrict/[file]` | See [OAD](open-adaptive-district.md). The `openadaptivedistrict/[file]` route serves the archived printable pages. |
| Practice hub and search | `practice`, `search` | The hub for the reference library, and the search page. |
| Trust pages | `about`, `contact`, `privacy` | Each page renders from `src/lib/trust-pages.ts` through the shared `TrustPage` component. See [trust pages](trust-pages.md). |
| Field Notes pages | `field-notes/confirm`, `field-notes/unsubscribe` | Pages for the double opt-in and unsubscribe links. Their API counterparts are under `api/field-notes/*`. |
| Machine/API | `llms.txt`, `llms-full.txt`, `okf/page.tsx`, `markdown/[page]`, `sitemap.xml`, `feed.xml`, `api/content.json`, `api/robots`, `api/subscribe`, `api/field-notes/*` | See [machine-readable surfaces](machine-readable-surfaces.md). `okf/page.tsx` is the human-facing description of the bundle; the `/okf/...` markdown paths that the rewrites target are covered in the request path below. |
| Chrome | `layout.tsx`, `providers.tsx`, `opengraph-image.tsx`, `not-found.tsx` | `layout.tsx` self-hosts four `next/font/google` families and loads Google Analytics with `lazyOnload`; the privacy text must track this. |

Pre-redesign URLs still resolve: `next.config.js` holds permanent redirects for the retired paths (for example `/blog`, `/policies`, `/aistudio` and the old `/openadaptivedistrict` index). `/tools`, `/articles` and `/use-cases` were deliberately not moved and have no redirects. Redirects are checked by `bun run links:audit`.

UI building blocks, JSON-LD, search and related-content are covered in [site UI and discovery](site-ui.md).

## Request path

`next.config.js` acts before any page renders. Its `redirects()` are matched first and emit permanent (308) responses for retired URLs. Its `rewrites()` then run in three groups. The `beforeFiles` group sends two kinds of request to the markdown surfaces: a URL ending in `.md` under a concept directory, and a request whose `Accept` header asks for `text/markdown` without `text/html`. Browsers always send `text/html`, so they are never rewritten. The `afterFiles` group maps `/robots.txt` to `/api/robots`. The `fallback` group runs only when nothing else matched, and sends markdown-requesting clients to a markdown 404.

```mermaid
flowchart TD
  R["Browser or agent GET"] --> RD{"Retired URL in redirects?"}
  RD -- "yes, permanent 308" --> NU["New section URL"]
  RD -- "no" --> BF{"beforeFiles rewrite matches?"}
  BF -- "dir/slug.md" --> OK["/okf bundle path"]
  BF -- "Accept text/markdown without text/html" --> MK["/markdown route or /okf bundle path"]
  BF -- "no" --> APP["src/app route matched"]
  NU --> APP
  APP --> LD["src/lib/content.ts getConcept or getConcepts"]
  LD --> CB["src/content bundle files"]
  MK --> LD
  OK --> CB
  FB["Nothing matched"] --> NF["Fallback to /markdown/not-found for markdown clients"]
```

*Request routing: redirects first, then the `beforeFiles` rewrites to the markdown surfaces, then the app route, the loader and the bundle. The `/okf` targets have no route handler in the current tree; see the note below.*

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
- **Gap to know about:** the `beforeFiles` rewrites target `/okf/<dir>/<slug>.md` and `/okf/index.md`, and `scripts/agent-audit.ts` and `scripts/links-audit.ts` expect `/okf/index.md` to answer. In the current tree, `src/app/okf/` contains only `page.tsx`; no `[...path]` route handler exists to serve those paths. Treat the `/okf` markdown tree as unverified until that handler is confirmed or restored. See [machine-readable surfaces](machine-readable-surfaces.md).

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
- Route-level checks are scripts rather than unit tests: `scripts/links-audit.ts` rebuilds every pre-redesign URL from a pinned baseline commit and checks that each one resolves (including the redirects in `next.config.js`), and `scripts/agent-audit.ts` checks markdown negotiation, 404s and trust pages. CI runs both after `bun run start`. No `*.test` or `*.spec` files exist in the repository; the Field Notes consent flow is exercised by `bun run field-notes:selftest`, which the CI workflow and `psd-ci.yml` run alongside `bun run content:validate`.
