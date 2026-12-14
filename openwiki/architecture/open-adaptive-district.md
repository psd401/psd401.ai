---
type: "Reference"
title: "Open Adaptive District documents"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:20:01.091Z
sources:
  - id: openwiki-source-f235d856bed1fd44853c5195
    resource: repo://.prettierignore
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-35ac1d052371110a200fb18c
    resource: repo://public/openadaptivedistrict/first-draft/index.html
  - id: openwiki-source-d936378904b8d846181be369
    resource: repo://public/openadaptivedistrict/oad.css
  - id: openwiki-source-2bfb5420d038980fe162a368
    resource: repo://scripts/content-new.ts
  - id: openwiki-source-99968ca2db041c219bc34b7d
    resource: repo://scripts/content-validate.ts
  - id: openwiki-source-3afed8861dcfde25369bd3e5
    resource: repo://scripts/links-audit.ts
  - id: openwiki-source-c5e162f7413862d3d99153e0
    resource: repo://src/app/open-adaptive-district/%5Bslug%5D/page.tsx
  - id: openwiki-source-7cd56d389cf4c2a2438a9c06
    resource: repo://src/app/open-adaptive-district/page.tsx
  - id: openwiki-source-df145297226bfa14fedb9fa3
    resource: repo://src/app/openadaptivedistrict/%5Bfile%5D/route.ts
  - id: openwiki-source-d5eddaf2e80d9fe940558d21
    resource: repo://src/components/OadCopyButtons.tsx
  - id: openwiki-source-357726fcef5378f9e322fe6f
    resource: repo://src/content/open-adaptive-district/action-plan.md
  - id: openwiki-source-46ef3ed437e858e4d11f5ef9
    resource: repo://src/content/open-adaptive-district/deep-dive.md
  - id: openwiki-source-730fe39d9b3fbbd2e8bc6ea3
    resource: repo://src/content/open-adaptive-district/playbook.md
  - id: openwiki-source-8a199453c57b71e20e3e0c1c
    resource: repo://src/content/open-adaptive-district/start-here.md
  - id: openwiki-source-92f0a84a67abd5008d54e870
    resource: repo://src/lib/oad.ts
  - id: openwiki-source-aab4f9e8078b5047428942b8
    resource: repo://src/lib/schemas.ts
  - id: openwiki-source-4a166df3dd8897d91e75dd67
    resource: repo://src/styles/ds.css
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:20:01.091Z" }
---


# Open Adaptive District documents

Section 05 of the site is the Open Adaptive District (OAD), the district's six-week cycle protocol for AI work. Its documents are OKF concepts of type `protocol` in `src/content/open-adaptive-district/`, validated by `protocolSchema` in `src/lib/schemas.ts` (see [content bundle](content-bundle.md)). The same HTML is then served in two places: as canonical pages inside the site, and as self-contained printable pages at the documents' original static URLs. This page explains that model, the rules for raw-HTML bodies, and the stylesheet pairing. It does not reproduce the protocol text.

## Content model

Each document is a `protocol` concept with a small set of fields:

- `n`: a two-digit reading-order position (`'01'` to `'05'`). Absent means the document is not part of the series.
- `label`: a required short name for navigation and breadcrumbs.
- `printable`: the file name of the printable copy, matching `^[\w-]+\.html$`. Absent means no printable copy.
- `layout`: `document` (the default) or `plan`.

The five series documents are `start-here` (`n` 01, `printable` `01-Start-Here.html`), `playbook` (02, `02-The-Playbook.html`), `what-were-learning` (03, `03-What-Were-Learning.html`), `deep-dive` (04, `04-The-Deep-Dive.html`) and `get-started` (05, `05-Get-Started-Flyer.html`). The sixth document, `action-plan`, is the fellowship action plan. It has `layout: plan`, no `n` and no `printable`, so it has an in-site page only.

## Dual rendering

```mermaid
flowchart TD
  MD["open-adaptive-district/slug.md"] --> G["getOadDocs: remark, gfm, remark-html, sanitize false"]
  G --> H["renderOadHtml: lede and h1 for document layout, raw body for plan layout"]
  H --> S["In-site page /open-adaptive-district/slug inside site chrome, styled by oad-doc and oad-plan in ds.css"]
  H --> P["Printable route /openadaptivedistrict/printable, self-contained, oad.css with print rules"]
```

*One rendered HTML string per document feeds both the in-site page and the printable route, so the two cannot drift apart.*

**Shared rendering (`src/lib/oad.ts`).** `renderBody` runs the markdown through remark with GFM and `remark-html` (`sanitize: false`). It then adds `id` attributes to bare `<h2>`, `<h3>` and `<h4>` tags, using a slug of the heading text. Classed headings such as the action plan's `<h3 class="plan">` get no id. `renderOadHtml` then wraps the body: for the `document` layout it emits `.lede`, an `h1` with the document slug as its id and the escaped title, and the body. For the `plan` layout it returns the body unchanged, because the plan carries its own `h1`.

**Collection helpers.** `getOadDocs` returns every document sorted by `n`, with the plan last (missing `n` sorts as `'99'`). `getOadSeries` keeps the documents that have an `n`. `getOadDoc(slug)` and `getOadPrintable(file)` look up a document by slug or by `printable` value. All of them are wrapped in React `cache`.

**No sanitisation.** The HTML is not sanitised. The bodies are committed by district staff, not user input, and the in-site page carries a comment saying the HTML is build-time content and never fetched at runtime. Any change that lets external or user text reach these bodies would cross a trust boundary this design does not defend.

## In-site pages

`src/app/open-adaptive-district/[slug]/page.tsx` builds one static page per document (`generateStaticParams` over `getOadDocs`). It sets canonical metadata to the document's `resource`, emits Article and breadcrumb JSON-LD, and injects `doc.html` into `.oad-doc`, adding `oad-plan` for the plan layout. It shows a link to the printable copy when `printable` is set. The previous/next pager appears only for series documents, so the action plan has none. An unknown slug returns not found.

The section index in `src/app/open-adaptive-district/page.tsx` lists the series through `OadCycle` and links to the district's Google Form (`OAD_CONTACT_FORM` in `src/lib/oad.ts`), used in place of a published email address.

## Printable copies

`src/app/openadaptivedistrict/[file]/route.ts` serves the printable copies at `/openadaptivedistrict/<printable>`. It is `force-static` with `dynamicParams = false`, and its static params come only from documents that have a `printable` value; any other file name returns 404. The response is a small self-contained HTML page: a header, a nav built from the series labels (the current document as a span, the others as links), then `doc.html` unchanged. Its `<head>` links `/openadaptivedistrict/oad.css` and sets a canonical link to the in-site `resource`, so search engines see one copy.

The printable page has no script, so `OadCopyButtons` never runs there and the copy placeholders stay empty.

## The action plan body

The action plan body is designed markup: a masthead, monograph sections, metric ledgers, a chronology, and a scan table, all as raw HTML. It must stay **one HTML block with no blank lines** from its first `<header` through `</footer>`. The file's leading `<!-- ... -->` comment is a separate block and may end before it.

The reason is how CommonMark parses HTML blocks. An HTML block of this kind ends at the first blank line. Anything after that blank line is parsed as markdown, so a blank line in the middle of the markup would turn the remaining tags into text, and indented lines would become code blocks. The renderer does not guard against this; the rule is a convention enforced only by review.

## Copy buttons

A document marks a copy button with an empty placeholder placed directly before a blockquote template:

```html
<div class="oad-copy" data-copy-label="Copy the build plan"></div>
```

`OadCopyButtons` (a client component) finds `.oad-doc .oad-copy` placeholders whose next sibling is a `BLOCKQUOTE` after hydration. It portals a button into each one that copies the blockquote's `innerText`. `playbook.md` has three placeholders. Markdown cannot carry React components, so this is the only mechanism for interactive content in these bodies.

## Stylesheets: one class vocabulary, two files

The in-site styling lives in `src/styles/ds.css`, in a section that covers `.oad-doc` (document body), `.oad-plan` (action plan), `.oad-cycle` and `.oad-copy`. The printable styling lives in `public/openadaptivedistrict/oad.css`, which covers the document vocabulary (`.wrap`, header and nav, `h1`–`h2`, `.lede`, blockquotes, `.cardgrid` and `.card`, tables, `.archive`) and has a `@media print` block. The two files are not identical:

- `oad.css` does not define `.oad-plan` or `.oad-copy`. The action plan has no printable copy, so nothing in the printable path needs those rules.
- `ds.css` carries the in-site-only pieces (`.oad-plan`, `.oad-copy`) and the design-system tokens and section colour from `data-section="oad"`.

**Coupling rule.** When a rule changes for a class that both files style (for example the heading, lede, blockquote, card or table rules that the document bodies use), change both files in the same edit. The `ds.css` comment for this section says the rules "mirror" `oad.css` and must be changed together. Neither `content:validate` nor `links:audit` compares the two files, so this rule is enforced by review only.

## First-draft archive

`public/openadaptivedistrict/first-draft/` holds the superseded original: 18 files (sixteen numbered documents, `evidence-summary.html` and `index.html`). It keeps its own visual style on purpose, so **do not restyle it**. `.prettierignore` excludes `public/openadaptivedistrict/` for the same reason. The archive still matters for links: the action plan body links to several of its files, and `next.config.js` redirects the archived action-plan URL to `/open-adaptive-district/action-plan`.

## Invariants and enforcement

| Invariant | Enforced by |
| --- | --- |
| A `printable` value must match `^[\w-]+\.html$`. | `protocolSchema` through `bun run content:validate`, which runs every concept through its type's schema. |
| A printable value is an original public URL and must never be renamed. | `bun run links:audit`, which requests the five hard-coded printable URLs and must see a 200. |
| The two stylesheets that style the same document classes change together. | Review only. |
| The action plan body is one HTML block with no blank lines. | Review only. |
| Each document renders from the same HTML in both places. | Structure: both routes read `doc.html` from `renderOadHtml`. |

**Printable value rule.** Treat `printable` as a permanent public URL. The `links:audit` check is the only automated guard, and it is a hard-coded list: it covers the five current file names, so a new printable value is not checked until it is added to that list. Redirects for these paths deliberately avoid a `:path*` wildcard under `/openadaptivedistrict`, because the printable pages and the `first-draft/` archive must keep resolving (see [redirects](machine-readable-surfaces.md#redirect-contract) and [changing public URLs](../workflows/changing-public-urls.md)).

**Stylesheet coupling rule.** See the coupling rule above. Check both files for the class you change, and check the in-site page and a printable copy after the change.

## Change navigation

Start at `src/lib/oad.ts` for rendering and at `src/content/open-adaptive-district/` for content.

To add a document, copy an existing file in the content directory and set `n`, `label`, `printable` and `layout`, then run `bun run okf:build && bun run content:validate`. Do not use `content:new --type protocol`: `scripts/content-new.ts` has no `protocol` case, so the scaffold omits the required `label` and fails its own schema check (see [publishing workflow](../workflows/publishing-content.md)).

After changing a `printable` value or the printable route, run `bun run build && bun run start` and then `bun run links:audit`. That check is conditional: it is needed only when printable values, the printable route or the five legacy OAD URLs change, and it is also the check that the redirects still resolve (see [validation and audits](../testing/validation-and-audits.md)).

There is no unit test for this area. The verification surface is `content:validate` for schemas and file checks, `links:audit` for the printable URLs and the redirects, and `type-check` for the TypeScript that builds the pages.
