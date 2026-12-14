---
type: Architecture
title: Machine-readable surfaces, redirects and content negotiation
description: The agent-facing endpoints of psd401.ai (llms.txt, llms-full.txt, /okf, .md rewrites, Accept text/markdown negotiation, content.json, sitemap, feed, robots) and the permanent-URL redirect contract in next.config.js.
tags: [agents, llms-txt, okf, content-negotiation, redirects, seo]
openwiki:
  roles: [architecture, integration]
  change_kinds: [public-api, routing, redirects]
  source_paths: [next.config.js, src/lib/agent-markdown.ts, src/lib/all-content.ts, src/app/llms.txt/route.ts, src/app/llms-full.txt/route.ts, 'src/app/okf/[...path]/route.ts', 'src/app/markdown/[page]/route.ts', src/app/api/content.json/route.ts, src/app/sitemap.xml/route.ts, src/app/feed.xml/route.ts, src/app/api/robots/route.ts]
  symbols: [markdownResponse, notFoundMarkdown, homeMarkdown, getAllConcepts, indexable, STATIC_ROUTES, WANTS_MARKDOWN, redirects]
  test_paths: [scripts/agent-audit.ts, scripts/links-audit.ts]
  invariants:
    - Every URL that existed before the 2026 redesign must still resolve.
    - Negotiated markdown responses from markdownResponse carry Vary Accept; browsers (which send text/html) never match the negotiation rules. The fixed llms.txt and llms-full.txt responses set no Vary header.
    - llms.txt stays an index and never inlines bodies.
    - Draft concepts are excluded from sitemap, llms.txt, llms-full.txt and feed; api/content.json lists them with their status field, and only draft software product pages carry noindex.
  validation_commands: ['bun run links:audit', 'bun run agent:audit']
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:20:01.091Z
sources:
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-265e89d4576ce88967227792
    resource: repo://scripts/agent-audit.ts
  - id: openwiki-source-3afed8861dcfde25369bd3e5
    resource: repo://scripts/links-audit.ts
  - id: openwiki-source-46462f219e4135130178c92d
    resource: repo://src/app/api/content.json/route.ts
  - id: openwiki-source-ef2edf42a938a9a3e0a228cb
    resource: repo://src/app/api/robots/route.ts
  - id: openwiki-source-fe454b23bd7f2018909ae3cd
    resource: repo://src/app/feed.xml/route.ts
  - id: openwiki-source-a08360190100b245e83c2a96
    resource: repo://src/app/llms-full.txt/route.ts
  - id: openwiki-source-b723e5f90c9ba28e47bcd24e
    resource: repo://src/app/llms.txt/route.ts
  - id: openwiki-source-7e5ed59b199e4f45df56568d
    resource: repo://src/app/markdown/%5Bpage%5D/route.ts
  - id: openwiki-source-5ae86fd6949078bf3ad8edb1
    resource: repo://src/app/not-found.tsx
  - id: openwiki-source-d2cbd855c55eb93b5660937f
    resource: repo://src/app/okf/page.tsx
  - id: openwiki-source-d80d8d03b9143a8012a80fbd
    resource: repo://src/app/sitemap.xml/route.ts
  - id: openwiki-source-3a49c79940b701764a16f17a
    resource: repo://src/app/software/%5Bslug%5D/page.tsx
  - id: openwiki-source-82ecdc3321631901a14eb062
    resource: repo://src/lib/agent-markdown.ts
  - id: openwiki-source-0b899f0e2c33ef00be4aa492
    resource: repo://src/lib/all-content.ts
  - id: openwiki-source-4c4ce3729a4d0e09e1daef16
    resource: repo://src/lib/content.ts
  - id: openwiki-source-bfd547ed68ec1a9c959f822f
    resource: repo://src/lib/okf.ts
  - id: openwiki-source-594bbe8266b7b5dc1dacb434
    resource: repo://src/lib/trust-pages.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:20:01.091Z" }
---

# Machine-readable surfaces

The site's stated purpose is to be read by other districts and their agents, so these surfaces are product features, not add-ons ([AGENTS.md](../../AGENTS.md) says to keep them working). They all derive from the single concept loader described in [the content bundle](content-bundle.md). `src/lib/all-content.ts` (`getAllConcepts`) gives the machine routes one shared flat view so they cannot drift, which is how the old sitemap came to advertise non-existent `/about` and `/contact`. Those two routes now exist as trust pages (see [trust pages](trust-pages.md)).

| Surface | Implementation | Notes |
| --- | --- | --- |
| `/llms.txt` | `src/app/llms.txt/route.ts` | An index: one link and one-line description per indexable document, grouped by `ORDER`, with counts from `getCounts()`. `force-static`, `revalidate = 3600`. Must not inline bodies. |
| `/llms-full.txt` | `src/app/llms-full.txt/route.ts` | Every indexable (non-draft) document in full, each with a small metadata header (title, type, url, date, tags). Opt-in heavy fetch. |
| `/okf` | `src/app/okf/page.tsx` | Human-readable page describing the bundle, with HTTP examples and a link per directory `index.md`. |
| `/okf/<dir>/<slug>.md`, `/okf/index.md` | `src/app/okf/[...path]/route.ts` (not present in the working tree reviewed, see the gap below) | Intended to serve raw bundle markdown, including `index.md` and `log.md`. Targeted by the rewrites below and checked by `agent:audit`. |
| `/<section>/<slug>.md` | `next.config.js` `rewrites().beforeFiles` | Rewrites to `/okf/...`; the use-cases rule comes first because of the extra category segment. |
| `Accept: text/markdown` | `next.config.js` (`WANTS_MARKDOWN`) + `src/app/markdown/[page]/route.ts` + `src/lib/agent-markdown.ts` | `/` → `homeMarkdown()`, `/about`, `/contact`, `/privacy` → the trust page body (from `src/lib/trust-pages.ts`), concept URLs → their `.md`, any would-be 404 → `notFoundMarkdown()` with status 404 via the `fallback` rewrite. |
| `/api/content.json` | `src/app/api/content.json/route.ts` | Typed manifest with no bodies, CORS open, a `markdown` pointer per entry. It does not filter drafts; each entry carries its `status`. |
| `/sitemap.xml`, `/feed.xml` | `src/app/sitemap.xml/route.ts`, `src/app/feed.xml/route.ts` | Sitemap is generated from indexable concepts, use-case categories and `STATIC_ROUTES`. RSS carries the newest 50 indexable concepts across every content type. |
| `/robots.txt` | `src/app/api/robots/route.ts` via `afterFiles` rewrite | Explicitly allows AI crawlers (repeating `Disallow: /search` in each named group) and points at the machine surfaces. |

## Gap: the raw bundle route is missing from the checked-out tree

`src/app/okf/` contains only `page.tsx` in the working tree reviewed for this page; a directory listing of `src/app/okf` returns `page.tsx` alone. The catch-all route `src/app/okf/[...path]/route.ts` is listed in the git index (`.git/index`), but no file exists at that path here, and no other source file refers to it. Re-checked against the current `next.config.js`, which still has the `/okf/...` destinations in the rewrite table above. The `/<section>/<slug>.md` and `Accept: text/markdown` rewrites in `next.config.js` send requests to `/okf/...`, and `scripts/agent-audit.ts` requests `/okf/index.md`, so those paths depend on that route. Its guards and caching cannot be verified from this checkout. Confirm the file exists before relying on raw-markdown responses, and re-check this section when it is restored.

## llms.txt is an index; llms-full.txt is the corpus

`src/app/llms.txt/route.ts` builds a short document: a header, links to `llms-full.txt`, `api/content.json` and search, and then, per `ORDER` heading, one `- [title](url): description` line per indexable concept. Its own comment records why full bodies were removed. The earlier version inlined about 200 documents, which cost a model its context before it asked for anything. **llms.txt must stay an index**: it may add titles, URLs, descriptions and counts, but never document bodies. Full text goes to `llms-full.txt`, which joins every indexable document with a header block per document.

Counts are computed with `getCounts()`, not typed in. Drafts are removed by `indexable()` before both files are built.

## Sitemap: generated from content plus STATIC_ROUTES

`src/app/sitemap.xml/route.ts` builds its `<url>` entries from three sources:

1. **`STATIC_ROUTES`** (`src/lib/all-content.ts`): a literal array. It starts with `/`, then one entry per `SECTIONS` `href` and the `PRACTICE_HUB` href (built from `src/lib/site.ts`), then fixed entries for `/use-cases`, `/tools`, `/articles`, `/about`, `/contact` and `/privacy`. Each entry carries a hand-written `priority` and `changefreq`. Nothing in the code checks that these paths exist at build time.
2. **Use-case categories**: `getCategories()` supplies `/use-cases/<category>` entries.
3. **Concepts**: `indexable(getAllConcepts())` supplies each concept's canonical `resource` URL, with its `date` as `lastmod`. Open Adaptive District documents are listed only under their `/open-adaptive-district/<slug>` routes. The printable `/openadaptivedistrict/*.html` copies are excluded, because they canonicalize to the in-site page.

Static entries receive the newest indexable concept date as their `lastmod`. The sitemap therefore changes whenever content changes, with no hand-maintained dates. Sitemap entries are therefore never hand-added in the route file: the only hand-maintained list is `STATIC_ROUTES`, and a URL the sitemap lists must come from content or from that array. A `STATIC_ROUTES` entry is only as good as the person who added it. `scripts/links-audit.ts` does not read `STATIC_ROUTES`; its URL list is hard-coded (see the redirect contract below). `scripts/agent-audit.ts` checks only that the three trust pages appear in the sitemap.

## Rewrite table: derived from CONCEPT_DIRS

All `.md` and negotiation rules live in `rewrites()` in `next.config.js`. The concept rules are generated from one string, `CONCEPT_DIRS = 'writing|software|guidance|presentations|open-adaptive-district|tools|articles'`, which is interpolated into each `/:dir(...)` pattern. Adding or removing a directory there changes all four concept rules at once. `use-cases` is not in `CONCEPT_DIRS`: its URLs carry an extra category segment, so it has literal rules of its own. The `robots.txt` and fallback rules are not derived from that list.

| Phase | Source | Condition | Destination |
| --- | --- | --- | --- |
| `beforeFiles` | `/use-cases/:category/:slug.md` | none | `/okf/use-cases/:slug.md` |
| `beforeFiles` | `/:dir(CONCEPT_DIRS)/:slug.md` | none | `/okf/:dir/:slug.md` |
| `beforeFiles` | `/` | `WANTS_MARKDOWN` | `/markdown/home` |
| `beforeFiles` | `/:page(about, contact or privacy)` | `WANTS_MARKDOWN` | `/markdown/:page` |
| `beforeFiles` | `/use-cases/:category/:slug` | `WANTS_MARKDOWN` | `/okf/use-cases/:slug.md` |
| `beforeFiles` | `/:dir(CONCEPT_DIRS)/:slug` | `WANTS_MARKDOWN` | `/okf/:dir/:slug.md` |
| `afterFiles` | `/robots.txt` | none | `/api/robots` |
| `fallback` | `/:path*` | `WANTS_MARKDOWN` | `/markdown/not-found` |

The `.md` rules apply to every request regardless of `Accept`. The `.md` rules come first so that `my-post.md` is never read as a slug by the negotiation rules.

## Content negotiation flow

```mermaid
sequenceDiagram
  participant A as Agent
  participant B as Browser
  participant N as next.config.js rewrites
  participant R as markdown page route or okf route
  A->>N: GET /writing/my-post with Accept text/markdown
  N->>N: WANTS_MARKDOWN matches and no text/html
  N->>R: rewrite to /okf/writing/my-post.md
  R-->>A: 200 text/markdown with Vary Accept
  B->>N: GET /writing/my-post with Accept text/html
  N->>N: negative lookahead fails so no rewrite
  N-->>B: 200 HTML from the writing slug page
  A->>N: GET /nope with Accept text/markdown
  N->>R: fallback rewrite to /markdown/not-found
  R-->>A: 404 text/markdown with links to llms.txt and sitemap
```

*Markdown-accepting requests are rewritten to the handlers that serve `.md` paths, while browser HTML requests pass through unchanged.*

The negotiation rule is `WANTS_MARKDOWN` in `next.config.js`: a header rule on `accept` with the value `(?!.*text/html).*text/markdown.*`. A request matches only if its `Accept` mentions `text/markdown` and does not mention `text/html`. A browser always lists `text/html`, so it never matches, and the same URL keeps serving HTML.

`llms.txt` and `llms-full.txt` also answer with `text/markdown`, but they are fixed URLs rather than negotiated responses, and their route handlers set `Cache-Control` without `Vary`. Only responses built by `markdownResponse` (in `src/lib/agent-markdown.ts`) set it. That helper sets `Content-Type: text/markdown; charset=utf-8`, `Vary: Accept`, `Cache-Control: s-maxage=3600, stale-while-revalidate=86400` and `Access-Control-Allow-Origin: *`. Rewrites that read `.md` slugs must precede the negotiation rules, or `my-post.md` would be read as a slug. Both `.md` rules sit at the top of `beforeFiles`, and the negotiation rules follow them.

### Markdown routes and 404s

`src/app/markdown/[page]/route.ts` is a static route whose `generateStaticParams` returns `home`, `not-found` and the trust page keys. Agents do not call it directly. The rewrites send them here:

- `home` → `homeMarkdown()`: the site description, sections, reference library, the five newest non-draft writing posts, a "For machines" list, and links to the trust pages.
- `about`, `contact`, `privacy` → `trustPageMarkdown()`, which is the same body the HTML page renders.
- `not-found`, or any other key → `notFoundMarkdown()` with status 404. Its body explains that the 2026 reorganization moved most old links, and links to `llms.txt`, `sitemap.xml`, search and the homepage.

The `fallback` rewrite runs only when no page, file or dynamic route matched, so only requests that would otherwise 404 reach `not-found`. Requests without a markdown `Accept` still get the normal HTML 404 from `src/app/not-found.tsx`, which is marked `noindex, follow`.

### Trust pages

`/about`, `/contact` and `/privacy` have one markdown body in `src/lib/trust-pages.ts`, which serves both the HTML page (rendered through `MarkdownContent`) and the markdown response. The privacy text describes real data collection (Google Analytics in `src/app/layout.tsx`, the [Field Notes](../integrations/field-notes-newsletter.md) driver), so code and text change together.

## Other machine surfaces

- **`/api/content.json`** lists every concept from `getAllConcepts()` with `type`, `title`, `description`, `url`, `markdown` (`/okf` plus the bundle path), `date`, `tags`, `status` and `section`, along with the OKF version, the list of types and links to the other surfaces. It has no bodies. It does not filter drafts, so a consumer must read `status`. CORS is open.
- **`/feed.xml`** is RSS 2.0 over `indexable(getAllConcepts())`, limited to the first 50 entries. Each item's `category` is its section, followed by its tags. Every content type is included, not just writing.
- **`/robots.txt`** is served from `src/app/api/robots/route.ts` through the `afterFiles` rewrite. It allows `*` and a named list of AI crawlers (GPTBot, ClaudeBot, PerplexityBot, Google-Extended and others). Each named group repeats `Disallow: /search`, because a crawler follows only the most specific group that names it. The file ends with pointers to the machine surfaces.

## Redirect contract

`next.config.js` `redirects` (308 permanent) preserve pre-redesign URLs: `/blog` → `/writing`, `/policies` → `/guidance`, `/aistudio` → `/software/ai-studio`, `/openadaptivedistrict` and its `index.html` → `/open-adaptive-district`, and the archived action-plan URL → `/open-adaptive-district/action-plan`. Deliberately **not** redirected: `/tools`, `/articles`, `/use-cases` (92 of ~200 pages). Do not add a `:path*` wildcard under `/openadaptivedistrict`: the printable pages ([OAD](open-adaptive-district.md)) and the `first-draft/` archive must keep resolving.

`scripts/links-audit.ts` reads the pre-redesign content tree from a pinned git baseline (`BASELINE = 'e776864'`, with `assertBaseline` refusing to run if required directories are missing from that ref), rebuilds each old URL and fetches it against a running server. A 3xx passes only if it lands on a 200. It needs full git history, which is why CI checks out with `fetch-depth: 0`. Beyond the baseline URLs, its hard-coded list covers the pre-redesign static routes, the machine surfaces, the five printable OAD files, and the redesign's new surfaces such as `/okf`, `/okf/index.md`, `/llms-full.txt` and `/api/content.json`. It does not read `STATIC_ROUTES`.

`scripts/agent-audit.ts` runs over real HTTP and tests negotiation (`Vary`, browser HTML, `.md` parity with the negotiated body), a redirected old URL negotiating after the redirect, markdown 404s (and HTML 404s for browsers), homepage metadata and JSON-LD, the trust pages in both shapes and in the sitemap, and the existing machine surfaces including `/okf/index.md`.

## Change navigation

- **Adding a route**: if it should be in the sitemap, add it to `STATIC_ROUTES` in `all-content.ts`. Nothing verifies the entry, so check the path by hand; a wrong entry puts a 404 into the sitemap, which is the bug the sitemap was rewritten to avoid. If it needs a markdown twin, extend `generateStaticParams` in `src/app/markdown/[page]/route.ts`, `TRUST_PAGES` in `src/lib/trust-pages.ts`, and `src/lib/agent-markdown.ts`.
- **Adding a concept directory**: add it to `CONCEPT_DIRS` in `next.config.js`, or `.md` and negotiation silently stop working for it ([recipe](content-bundle.md#change-recipes)). Also add it to `ORDER` in `src/app/llms.txt/route.ts` and to the `DIRS` lists described in the content bundle.
- **Renaming or moving a public URL**: add a redirect in `redirects`, then run `links:audit` against a running build. The audit's URL list is hard-coded, so a new redirect is only covered if it is also added to that list.
- **Draft content**: drafts are excluded from the sitemap, llms.txt, llms-full.txt and feed. `/api/content.json` still lists them, and only the draft software product pages set `robots: noindex`. Treat a draft as a placeholder when you read it.
- Validation: `bun run type-check` for edits. Routes, rewrites and redirects changes also need `bun run build && bun run start`, then `bun run links:audit` and `bun run agent:audit` (see [CI and deploy](../operations/ci-and-deploy.md) and [validation and audits](../testing/validation-and-audits.md)).
