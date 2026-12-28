---
type: Workflow
title: Changing public URLs and redirects
description: Checklist for changing a slug, category, section path or Open Adaptive District printable value on psd401.ai. Covers the resource field, STATIC_ROUTES, the next.config.js redirects and rewrites, the sitemap, and the links:audit and agent:audit checks, with the ordered verification commands.
tags: [urls, redirects, workflow, sitemap, seo, open-adaptive-district, audits]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:13.397Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-35ac1d052371110a200fb18c
    resource: repo://public/openadaptivedistrict/first-draft/index.html
  - id: openwiki-source-265e89d4576ce88967227792
    resource: repo://scripts/agent-audit.ts
  - id: openwiki-source-99968ca2db041c219bc34b7d
    resource: repo://scripts/content-validate.ts
  - id: openwiki-source-3afed8861dcfde25369bd3e5
    resource: repo://scripts/links-audit.ts
  - id: openwiki-source-7e5ed59b199e4f45df56568d
    resource: repo://src/app/markdown/%5Bpage%5D/route.ts
  - id: openwiki-source-d2cbd855c55eb93b5660937f
    resource: repo://src/app/okf/page.tsx
  - id: openwiki-source-df145297226bfa14fedb9fa3
    resource: repo://src/app/openadaptivedistrict/%5Bfile%5D/route.ts
  - id: openwiki-source-d80d8d03b9143a8012a80fbd
    resource: repo://src/app/sitemap.xml/route.ts
  - id: openwiki-source-3a49c79940b701764a16f17a
    resource: repo://src/app/software/%5Bslug%5D/page.tsx
  - id: openwiki-source-0fdaf62646f7929365936ed4
    resource: repo://src/app/use-cases/%5Bcategory%5D/%5Bslug%5D/page.tsx
  - id: openwiki-source-2c188291b0b118c3d2b66806
    resource: repo://src/app/writing/%5Bslug%5D/page.tsx
  - id: openwiki-source-8a199453c57b71e20e3e0c1c
    resource: repo://src/content/open-adaptive-district/start-here.md
  - id: openwiki-source-0b899f0e2c33ef00be4aa492
    resource: repo://src/lib/all-content.ts
  - id: openwiki-source-aab4f9e8078b5047428942b8
    resource: repo://src/lib/schemas.ts
  - id: openwiki-source-d06fe61b0ad532cf8722c738
    resource: repo://src/lib/site.ts
  - id: openwiki-source-0a7f1c57b09c1d0bf13d2505
    resource: repo://src/lib/use-cases.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:13.397Z" }
---

# Changing public URLs and redirects

Public URLs on psd401.ai are a contract. Slide decks, QR codes, press links and other districts' documentation point at them, and none of those can be edited by this team. [AGENTS.md](../../AGENTS.md) states the rule directly: every URL that existed before the 2026 redesign still resolves, and a slug is the permanent public URL of its file. This page is the workflow counterpart to [machine-readable surfaces](../architecture/machine-readable-surfaces.md). That page describes how the URLs are served. This one describes what must be checked when a URL is about to change.

The short answer is that you should not change a slug. If a change is unavoidable, it touches several places that do not share a single source, and the two audits only check what they were written to check.

## Where a public URL comes from

A public URL on this site is assembled from several inputs, and each input has a different owner.

| Input | Owner | What it controls |
| --- | --- | --- |
| File name (`<slug>.md`) | Content directory under `src/content/` | The concept's route through `generateStaticParams` and the `[slug]` page. |
| Directory (`DIR_TO_URL`) | `src/lib/schemas.ts` | The URL prefix, for example `/writing`. |
| `resource` frontmatter | Each concept file | The canonical URL. Used for `alternates.canonical`, JSON-LD, the sitemap, `/api/content.json` and the OKF bundle. |
| `printable` frontmatter | Open Adaptive District documents | The file name of the self-contained copy at `/openadaptivedistrict/<printable>`. |
| Section `href` | `SECTIONS` and `PRACTICE_SECTIONS` in `src/lib/site.ts` | The masthead and section landing URLs. |
| `STATIC_ROUTES` | `src/lib/all-content.ts` | Fixed entries in the sitemap, which must be real pages. |
| `redirects` and `rewrites` | `next.config.js` | Old-to-new mapping and the `.md` and content-negotiation rules. |

The route files decide what actually serves a page. `src/app/software/[slug]/page.tsx` builds its static params from the concept files, so the file name determines where the page is served. The same page then uses `item.resource` for its canonical URL and structured data. The two are separate values that have to agree, and nothing in the build forces them to. The `resource` schema only requires a leading `/` ([schemas.ts](../../src/lib/schemas.ts)). The validator accepts either `resource` or `DIR_TO_URL/<slug>` as a valid link target ([content-validate.ts](../../scripts/content-validate.ts)), so a `resource` that disagrees with the file location passes validation. When you create or move a file, keep `resource` equal to the path that the file will be served at. `bun run content:new` writes that value correctly.

## Decide which kind of change this is

```mermaid
flowchart TD
  A[Change a public URL] --> B{What changes?}
  B -->|Slug or file name| C[Do not rename. Keep the old URL live.]
  B -->|Use-case category| D[Category is in the URL. Old URLs still resolve by slug.]
  B -->|Section or directory path| E[Update every path table, then add a redirect.]
  B -->|OAD printable value| F[Do not change. The five printable URLs are audited.]
  B -->|New static route| G[Add to STATIC_ROUTES only if the page exists.]
  C --> H[If unavoidable: redirect, then run both audits]
  D --> H
  E --> H
  F --> H
  G --> H
```

*Every branch that actually moves a URL ends in the same verification steps.*

### The redirect contract

`redirects` in [next.config.js](../../next.config.js) holds eight sources, and nothing else is redirected:

- `/blog` and `/blog/:slug` go to `/writing` and `/writing/:slug`. The `:slug` parameter carries the slug through unchanged.
- `/aistudio` goes to `/software/ai-studio`.
- `/policies` and `/policies/:slug` go to `/guidance` and `/guidance/:slug`.
- `/openadaptivedistrict` and `/openadaptivedistrict/index.html` go to `/open-adaptive-district`.
- `/openadaptivedistrict/first-draft/03-Fellowship-Action-Plan-FILLED.html` goes to `/open-adaptive-district/action-plan`.

Every entry uses `permanent: true`, which emits a 308. The `rewrites()` function is separate from `redirects` and does not redirect anything. Its `beforeFiles` rules map `/<dir>/<slug>.md` and `/use-cases/<category>/<slug>.md` to `/okf/...` paths, and its content-negotiation rules send a request with `Accept: text/markdown` and no `text/html` to the same `/okf/...` paths. A `fallback` rule sends unmatched requests that ask for markdown to `/markdown/not-found`. The `/okf/...` routes are discussed in the caveats below.

### Slugs and file names

Renaming a file changes its URL, and the URL is supposed to be permanent. Keep the file name. If a rename is truly necessary, add a redirect in `redirects` in [next.config.js](../../next.config.js) and keep the slug in the target. The body links inside other concepts also point at the old path, and `content:validate` will report them as broken. Fix those links, or the validator will fail the build.

### Use-case categories

A use-case URL has the form `/use-cases/<encodeURIComponent(category)>/<slug>`. The category is the raw frontmatter value, so spaces and ampersands are percent-encoded in the live URL. [use-cases.ts](../../src/lib/use-cases.ts) notes that this encoding is part of the public contract, and [AGENTS.md](../../AGENTS.md) says not to tidy it. The concept lookup, `getUseCaseBySlug`, ignores the category and finds the file by slug. A page that arrives with a stale category therefore still resolves. Its canonical is `useCase.resource`, which consolidates the page onto the new URL ([use-cases/[category]/[slug]/page.tsx](../../src/app/use-cases/%5Bcategory%5D/%5Bslug%5D/page.tsx)). Changing a category does change the canonical and sitemap URL, so check the sitemap after the change.

### Section and directory paths

A section path is defined in several places, and all of them have to change together:

- `href` in `SECTIONS` or `PRACTICE_SECTIONS` in [site.ts](../../src/lib/site.ts). This is also the source of the masthead and the section colour lookup.
- `DIR_TO_URL` in [schemas.ts](../../src/lib/schemas.ts).
- `CONCEPT_DIRS` in [next.config.js](../../next.config.js). Each `.md` and negotiation rule is generated from this string, so a directory that is missing here silently loses its markdown rules.
- The hard-coded landing list in [content-validate.ts](../../scripts/content-validate.ts). A link to a section page is only valid if its path is in that list.
- `STATIC_ROUTES` in [all-content.ts](../../src/lib/all-content.ts), when the section landing page is listed there.
- A `redirects` entry in [next.config.js](../../next.config.js) that maps the old path to the new one, with `permanent: true`.

Then run the audits described below. `links:audit` will catch a missing redirect only if you add the old URL to its hard-coded list, which is covered in the caveats section.

### Open Adaptive District printable values

The `printable` value is the file name of the self-contained copy at `/openadaptivedistrict/<printable>`. These are the original static URLs of the protocol documents, so [AGENTS.md](../../AGENTS.md) says never to change them. The schema accepts only a name matching `^[\w-]+\.html$` ([schemas.ts](../../src/lib/schemas.ts)). The route [openadaptivedistrict/[file]/route.ts](../../src/app/openadaptivedistrict/%5Bfile%5D/route.ts) sets `dynamicParams = false` and builds its static params from the printable values. A value that changes stops matching, and the old URL returns 404. The printable page canonicalizes to `doc.resource`, so the canonical and the printable copy have to stay in step.

The redirect file has a deliberate constraint here. There is no `:path*` wildcard under `/openadaptivedistrict`, because the printable pages and the `first-draft/` archive must keep resolving ([next.config.js](../../next.config.js)). The archive is a set of static files under `public/openadaptivedistrict/first-draft/`. The one old static page that was removed, `03-Fellowship-Action-Plan-FILLED.html`, has an explicit redirect to `/open-adaptive-district/action-plan`.

### Static routes

`STATIC_ROUTES` is a literal array. Its entries feed the sitemap, and the file's own comment says each one must be a real page. Nothing checks that at build time. `links:audit` does not read the array; its URL list is written out by hand. Add an entry only after the page exists, then check the route by hand. A wrong entry puts a 404 into the sitemap.

### /tools, /articles and /use-cases are not redirected

This is a deliberate decision, recorded in [next.config.js](../../next.config.js). Those three directories hold 92 of roughly 200 pages. The redesign moved them out of the masthead and into the footer and the Practice hub. The config treats moving their URLs as a poor trade: it would put the largest content set on the site behind a redirect hop for no gain. Their URLs stay where they are. The same reasoning appears in [site.ts](../../src/lib/site.ts), where the reference library is described as unchanged from the pre-redesign site. Do not add redirects for these three paths unless that decision is explicitly reversed.

## Sitemap

[sitemap.xml/route.ts](../../src/app/sitemap.xml/route.ts) builds its entries from three sources: `STATIC_ROUTES`, the use-case category pages from `getCategories()`, and the non-draft concepts, whose `resource` is their `<loc>`. Drafts are excluded through `indexable()`. The printable `/openadaptivedistrict/*.html` copies are not listed, because they canonicalize to the in-site page. After any URL change, fetch `/sitemap.xml` and confirm that each new canonical appears and that no old path is listed.

## Verification, in order

Run the content gate first, because a bad `resource` or a broken body link is the most likely failure. Then build, start the built server, and run both audits. [AGENTS.md](../../AGENTS.md) asks for this sequence whenever routes or redirects are touched.

```bash
bun run content:validate
bun run build
bun run start                  # terminal 1, leave running
bun run links:audit            # terminal 2, default base http://localhost:3000
bun run agent:audit
```

To check the deployed site instead of a local build, point both audits at production:

```bash
bun run links:audit -- --base https://psd401.ai
bun run agent:audit -- --base https://psd401.ai
```

`links:audit` reads the pre-redesign content tree from git at the pinned baseline `e776864`. It refuses to run if that ref is missing the required directories, so the checkout needs full history, which CI provides with `fetch-depth: 0`. A 200 passes. A 3xx passes only if it resolves to a 200. Any other status fails, and the audit exits non-zero. The five printable OAD URLs are part of this list.

`agent:audit` checks markdown negotiation over real HTTP. It confirms that `Vary: Accept` is present, that the markdown body matches the `.md` source, that browsers still get HTML, that a redirected old URL negotiates after the redirect, that missing URLs return markdown 404s, and that the trust pages appear in the sitemap. It also requests `/okf/index.md`.

CI runs these checks in [ci.yml](../../.github/workflows/ci.yml). The workflow runs only on pull requests that target `main`, and it is read-only. Its steps run in this order: `content:validate`, the Field Notes self-test, `type-check`, `lint` and `build`. The last step, **Audit redirects**, starts `bun run start` in the background, polls `http://localhost:3000/` up to 60 times at one-second intervals, runs `links:audit && agent:audit`, then stops the server and exits with the audit status. The checkout uses `fetch-depth: 0` because `links:audit` reads the pinned baseline commit, and a shallow clone would make the audit fail. See [CI and deploy](../operations/ci-and-deploy.md) for the surrounding pipeline.

## Caveats

- **The redirect comment overstates coverage.** The comment in `next.config.js` says that adding a redirect means the audit covers it automatically. `links-audit.ts` does not read `next.config.js`. Its URL list is the pre-redesign baseline plus a hard-coded set of new surfaces, so a new redirect source is covered only when you add it to that list by hand.
- **`STATIC_ROUTES` is not audited.** Neither audit reads it. `agent:audit` checks only that the three trust pages are in the sitemap.
- **The raw-markdown route is absent from this checkout.** The `.md` rewrites and the negotiated `Accept: text/markdown` rules send requests to `/okf/...`. In the checkout reviewed here, `src/app/okf/` contains only [page.tsx](../../src/app/okf/page.tsx), and the catch-all `[...path]` route is not present. `agent:audit` requests `/okf/index.md`, and `links:audit` lists `/okf` and `/okf/index.md` among the new-surface URLs, so both audits depend on that route being restored. Confirm it exists before you rely on a markdown result.
- **`resource` and file location can drift.** No check compares them. Compare the two by hand when you move a file.

## Related pages

- [Machine-readable surfaces, redirects and content negotiation](../architecture/machine-readable-surfaces.md) describes the surfaces these checks protect.
- [Publishing content](publishing-content.md) covers the scaffolding and validation loop for new concepts.
- [Content bundle](../architecture/content-bundle.md) describes the directories and loader behind the URL inputs.
- [Open Adaptive District](../architecture/open-adaptive-district.md) covers the printable documents and the action plan.
- [CI and deploy](../operations/ci-and-deploy.md) describes the pipeline that runs the audits.
