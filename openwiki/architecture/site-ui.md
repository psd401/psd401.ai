---
type: "Reference"
title: "Site UI, design system, search and related content"
description: "How the psd401.ai pages are composed: server-component defaults and the eight client modules, the src/components/ds design system and .ds-* rules, tokens, section colour via data-section and var(--sec), dark mode, JSON-LD, search and related-content UI, and the UI verification commands."
tags: ["site-ui", "design-system", "next-app-router", "server-components", "section-colour", "json-ld", "search", "related-content"]
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:13.397Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-05e2b0767246ac84ffc965a9
    resource: repo://postcss.config.mjs
  - id: openwiki-source-265e89d4576ce88967227792
    resource: repo://scripts/agent-audit.ts
  - id: openwiki-source-ef2edf42a938a9a3e0a228cb
    resource: repo://src/app/api/robots/route.ts
  - id: openwiki-source-0bcc48eb44982dd51d08550d
    resource: repo://src/app/globals.css
  - id: openwiki-source-8d46e58add4326fa55236087
    resource: repo://src/app/layout.tsx
  - id: openwiki-source-01afbbf49552967677fd17eb
    resource: repo://src/app/page.tsx
  - id: openwiki-source-8d0f263ceba491caec34db6c
    resource: repo://src/app/providers.tsx
  - id: openwiki-source-1639fb2212130a1d7501d0c7
    resource: repo://src/app/search/page.tsx
  - id: openwiki-source-5a00fd9a150d2d9f8e0fa1f3
    resource: repo://src/components/ContentIndex.tsx
  - id: openwiki-source-b9859b2dcd74a7ff55645916
    resource: repo://src/components/ds/core.tsx
  - id: openwiki-source-4dfdd839bcd2009efd377512
    resource: repo://src/components/ds/forms.tsx
  - id: openwiki-source-2ae091715777478a297644f3
    resource: repo://src/components/ds/index.ts
  - id: openwiki-source-8146ff9716d916c2b44a4ac4
    resource: repo://src/components/ds/Masthead.tsx
  - id: openwiki-source-16cdb1533b648d5f43d97122
    resource: repo://src/components/ds/ThemeToggle.tsx
  - id: openwiki-source-5d848e05dc8287c5f0fda068
    resource: repo://src/components/FieldNotesAction.tsx
  - id: openwiki-source-7d576f3c6018ea261a463791
    resource: repo://src/components/JsonLd.tsx
  - id: openwiki-source-a33a8b00ca68bc046ba97233
    resource: repo://src/components/MarkdownContent.tsx
  - id: openwiki-source-d5eddaf2e80d9fe940558d21
    resource: repo://src/components/OadCopyButtons.tsx
  - id: openwiki-source-66742b67ed459e42659b80cc
    resource: repo://src/components/Related.tsx
  - id: openwiki-source-0b899f0e2c33ef00be4aa492
    resource: repo://src/lib/all-content.ts
  - id: openwiki-source-4ee7cafd38f7932ab79d996b
    resource: repo://src/lib/format.ts
  - id: openwiki-source-5454237bf5fe9532079c0cca
    resource: repo://src/lib/metadata-utils.ts
  - id: openwiki-source-7023417ce6b5e9147bcd10e4
    resource: repo://src/lib/related.ts
  - id: openwiki-source-296b51ca88459d593ccee0ca
    resource: repo://src/lib/search.ts
  - id: openwiki-source-4a166df3dd8897d91e75dd67
    resource: repo://src/styles/ds.css
  - id: openwiki-source-a0756c2724284a3163929428
    resource: repo://src/styles/tokens/colors.css
  - id: openwiki-source-12dc2f9faf774654663f1874
    resource: repo://src/styles/tokens/motion.css
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:13.397Z" }
---


# Site UI, design system, search and related content

The public site is a Next.js App Router tree. Most of its UI is server-rendered React; a small, explicit set of modules opts into the browser with `'use client'`. Below that, the `src/components/ds/` design system and the `.ds-*` rules in `src/styles/ds.css` carry the visual rules. Search and cross-type related links are pure server-side libraries over the same content reads.

## Stack

The UI stack is declared in `package.json`, which is the authority for dependency names:

- `next` provides the App Router. Pages and layouts live under `src/app/`.
- `react` and `react-dom` render the tree.
- `next-themes` supplies the theme provider and writes the theme attribute (see [Section colour](#section-colour)).
- `react-markdown` with `remark-gfm` and `rehype-raw` renders markdown bodies (see [Markdown bodies](#markdown-bodies)).
- `tailwindcss` v4 runs through `@tailwindcss/postcss`, which `postcss.config.mjs` loads. `src/app/globals.css` imports `tailwindcss`, and the component styling is hand-written in `.ds-*` classes.

`rehype-sanitize` is also declared in `package.json`, but no file under `src/` imports it.

## Server components by default

Components are server components unless their file starts with `'use client'`. A grep of `src/` finds eight client modules, and this list is the authoritative one:

| Module | Why it is a client component |
| --- | --- |
| `src/app/providers.tsx` | Wraps the tree in `next-themes`' `ThemeProvider`; the only client provider. |
| `src/components/ds/Masthead.tsx` | Holds the mobile disclosure state and closes it on route change. |
| `src/components/ds/ThemeToggle.tsx` | Reads and writes the resolved theme after mount. |
| `src/components/ds/forms.tsx` | Exports `TextInput` and `SubscribeForm`; the subscribe form holds input and submit state. |
| `src/components/ContentIndex.tsx` | Tag filter chips on section index pages. Items are passed in by a server component. |
| `src/components/MarkdownContent.tsx` | Copy button on code blocks, external-link handling and the YouTube embed. |
| `src/components/FieldNotesAction.tsx` | Reads the URL fragment after mount (see [Field Notes](../integrations/field-notes-newsletter.md)). |
| `src/components/OadCopyButtons.tsx` | Replaces server-rendered placeholders with copy buttons (see [OAD](open-adaptive-district.md)). |

`AGENTS.md` names only `Masthead`, `ThemeToggle`, `SubscribeForm`, `ContentIndex` and `MarkdownContent`. It omits the provider, the two feature components and the `TextInput` module, so check the grep rather than that list when deciding what is client-side. The `ds/core.tsx`, `ds/content.tsx` and `ds/navigation.tsx` modules have no `'use client'` and are server components. `ds/core.tsx` says so in its header, and it holds no state.

The layout is a server component. `src/app/layout.tsx` loads the four fonts, sets the site `metadata`, emits the Organization and WebSite JSON-LD into `<head>`, and wraps the body in `Providers` and `SiteChrome`.

## Design system (`src/components/ds/`)

The components are ported from the Claude Design project. `ds/index.ts` is the barrel, and consumers import from `@/components/ds`. The modules are:

- `core.tsx`: `Button`, `Chip`, `SectionRule`, `StatCell`, `ImageFrame`, `CodeBlock`, `PullQuote`, `BrowserFrame`, and the `SECTION_KEYS` list.
- `navigation.tsx`: `UtilityBar`, `Breadcrumb`, `SideNav`, `OnThisPage`. `Masthead.tsx` is the client-side masthead.
- `content.tsx`: `SectionHeader`, `PostCard`, `DocCard`, `SpecTable`, `StepRow`, `ProductCard`.
- `forms.tsx`: `TextInput`, `SubscribeForm` (client).
- `Masthead.tsx` and `ThemeToggle.tsx`: client components listed above.

Design-system components express their styling as `.ds-*` class names rather than inline styles. The file header of `src/styles/ds.css` gives the reason: inline styles cannot express `:hover`, `:focus-visible` or media queries. Its class names are flat and greppable on purpose, so every rule for a component can be found with one search. Some page and feature components still set inline `style` objects for layout, for example `ContentIndex`, `Related` and the search form. When changing a look, check for an inline style on the element before adding a rule, and find the `.ds-*` class before adding Tailwind utilities.

When you add a component, put it in the module that matches its role and re-export it from `ds/index.ts`.

### Design rules

These rules come from `AGENTS.md`, the `ds.css` header and the token files. They are stated here because review enforces them, not as a full brand specification; the fuller spec lives in the `peninsula-ai-design` skill under `.claude/skills/`.

- **Square corners.** `border-radius: 0` throughout `ds.css`. The one exception is `.ds-browser__dot`, the three chrome dots on a product screenshot, which uses `border-radius: 99px`.
- **One ink.** `--ink` (in `tokens/colors.css`) colours all text and rules. Emphasis is opacity (`--text-strong`, `--text-body`, `--text-muted`, `--text-label`), never a second grey.
- **Minimal motion.** Hover is a ground fill to the section tint, a fade to opacity 0.82, or the section colour. There are no transforms, lifts, scale or shadows. Durations are 120ms and 180ms (`tokens/motion.css`). `prefers-reduced-motion: reduce` sets those durations to 0ms and shortens animations and transitions to 0.01ms.
- **No icon library and no emoji.** Structure comes from rules, numerals and mono labels. Arrows are literal characters, for example the default subscribe label `Subscribe →` in `SubscribeForm`.

## Tokens and stylesheets

- `src/styles/ds.css` holds the component rules (about 1,800 lines), organised by section comments.
- `src/styles/tokens/` holds `colors.css`, `fonts.css`, `motion.css`, `responsive.css`, `spacing.css` and `typography.css`. Each file is the source for one token family.
- `src/app/globals.css` imports Tailwind v4 (`@import 'tailwindcss'`), and `postcss.config.mjs` loads `@tailwindcss/postcss`.
- Four font families are self-hosted through `next/font/google` in `src/app/layout.tsx`. They are Gabarito (display), Public Sans (text), IBM Plex Mono (labels and code) and Newsreader (italic pull quotes). `tokens/fonts.css` maps their CSS variables onto the role names that components read. Newsreader is not preloaded and only loads on pages that show a pull quote.

## Section colour

Each page shows one section colour. The mechanism is:

1. A page sets `data-section` once on its wrapper (for example `<div data-section="writing">` or `<article data-section="oad">`). The value is a `SectionKey`, and `SECTION_KEYS` in `ds/core.tsx` lists the six values: `writing`, `software`, `guidance`, `presentations`, `oad` and `practice`.
2. `tokens/colors.css` maps each value to a colour. The five section colours are `--sec-writing`, `--sec-software`, `--sec-guidance`, `--sec-presentations` and `--sec-oad`, and each attribute selector sets `--sec` to one of them.
3. Components read `var(--sec)` (for example the `.ds-rule` top border) and never a hard-coded colour.

`data-section="practice"` sets `--sec` to `var(--ink)`. The reference library is deliberately not a sixth colour, so it does not compete with the five standing sections. The homepage is the only page that mixes sections, because it is the index of all five.

Tinted grounds are derived in a separate `[data-section]` rule that re-declares `--sec-ground` and `--sec-ground-strong`. A custom property's `var()` is resolved on the element that declares it, so declaring the derived values only on `:root` would leave every tint in the default cobalt.

Dark mode is a real palette, not an inversion. `next-themes` writes the attribute `data-theme` on `<html>` (`attribute="data-theme"` in `src/app/providers.tsx`), and `tokens/colors.css` redefines the ink, surface and section colours under `[data-theme='dark']`. Changing that attribute name would disable dark mode everywhere.

## Markdown bodies

`MarkdownContent` renders a markdown body with `react-markdown`, `remark-gfm` and `rehype-raw`. `rehype-raw` passes raw HTML inside a body through to the page. `rehype-sanitize` is declared in `package.json` but is not wired into this component or any other `src/` file, so the safety of a body rests on the content being authored and reviewed in the repository, not on sanitisation at render time.

The component also handles three presentation concerns: a copy button on fenced code, external-link handling (only `http(s)://` and protocol-relative links open in a new tab), and a YouTube embed for iframes whose parsed hostname is YouTube.

## Accessibility conventions

The target is WCAG 2.2 AA (`AGENTS.md`). The conventions in the code are:

- One `<h1>` per page. `MarkdownContent` shifts the headings of a markdown body so that its shallowest heading becomes `h2`. It ignores headings inside fenced code, clamps the result to `h2` through `h6`, and leaves the relative structure of the body unchanged. Authored documents are not edited to fix their own heading levels.
- Focus styling is global in `src/app/globals.css` (`:focus-visible`) and uses the active section colour.
- Filter chips in `ContentIndex` are `<button>` elements with `aria-pressed`. A visually hidden `aria-live="polite"` region announces the count and the active filter.
- `Masthead` exposes its disclosure through `aria-expanded` and `aria-controls`, and Escape closes it.
- Decorative images use `alt=""` or `aria-hidden`. Breadcrumbs use `aria-label="Breadcrumb"` and `aria-current="page"` on the last item.
- `SubscribeForm` reports errors with `role="alert"` and other state messages with `role="status"`. Its honeypot field is off-screen, out of the tab order and hidden from assistive technology.

## Dates

Content dates are calendar dates (`YYYY-MM-DD`). Every date display should go through `formatDate` in `src/lib/format.ts`. It appends `T00:00:00Z` to the date and formats the result with `timeZone: 'UTC'`, so a date does not shift a day for visitors and servers west of UTC. `formatMonthYear` follows the same rule, and `readingTime` estimates reading time at 225 words per minute. Do not parse content dates with a bare `new Date(date)` in local time.

## Structured data (JSON-LD)

`src/components/JsonLd.tsx` exports the `JsonLd` component and a set of `create*Schema` factories. The factories are Organization, WebSite, BlogPosting, Article, Software, Tool, Presentation, HowTo, Research, Breadcrumb, Collection, WebPage and FAQ.

- The root layout emits the Organization and WebSite schemas on every page. The WebSite schema includes a `SearchAction` that points at `/search?q={search_term_string}`.
- Detail pages emit the schema for their concept type, plus breadcrumbs. Each content type gets the schema.org type that describes it. For example, a policy is an `Article`, a use case is a `HowTo`, and a third-party tool is a `SoftwareApplication` on a `WebPage` that describes it.
- `JsonLd` wraps multiple schemas in `@graph`. It `JSON.stringify`s the payload and replaces `<` with `\u003c`, so a literal `</script>` inside a value cannot end the tag early. Every value comes from server-side content, so `dangerouslySetInnerHTML` is acceptable only because of that escape.
- Software schemas state a price of 0 USD and omit `license` unless the concept has one. The shared `common()` helper stamps the site licence (CC BY-NC-SA 4.0) on other pages.
- `scripts/agent-audit.ts` asserts that the Organization schema has a `contactPoint` and a `PostalAddress`.

`src/app/layout.tsx` and the page `metadata` exports supply the HTML metadata. `src/lib/metadata-utils.ts` has a description truncation helper, but no import of it exists under `src/` at the time of this review.

## Search

Search is server-side and needs no client index. The flow is:

- `getSearchIndex` in `src/lib/search.ts` is wrapped in React's `cache`, so it is built once per request. It reads every concept in the eight content directories through `getConcepts` and lowercases the title, description, tags and body into a haystack for each entry.
- `searchContent(query, {types, tag})` trims and lowercases the query, returns nothing for an empty query, and filters by type and tag. It then ranks each match by its first hit: title, then description, then tag, then body. Within a rank, results sort newest first by date.
- Result URLs are each concept's `resource` field, the same value the sitemap and JSON-LD use. An earlier version built use-case URLs itself and sent all 50 to a 404, so do not build URLs in the search code.
- `src/app/search/page.tsx` calls `searchContent` with a type filter from the query string. Its metadata sets `robots: { index: false, follow: true }`. `/search` is also `Disallow`ed in the robots output, which is described in [machine surfaces](machine-readable-surfaces.md).

## Related content

`getRelated(url, limit)` in `src/lib/related.ts` scores every other concept against the one at `url`:

- +3 for each shared tag.
- +4 when either body names the other concept's title, for titles longer than 8 characters.
- +2 for crossing a type boundary. This only applies to a concept that already has a score above zero.
- +1 or +2 for shared title words, after dropping short words and stop-words.

A concept needs a score of at least 3 to qualify. Results sort by score and then title, and at most two results come from any one type. `getRelated` returns at most `limit` items (default 4).

`src/components/Related.tsx` is an async server component. It renders the "Related across the site" block on detail pages and returns `null` when nothing qualifies, because an empty block padded with the newest items would be worse than no block.

The data flow for search, related content and the machine surfaces is:

```mermaid
flowchart LR
  files["src/content markdown"] --> getConcepts["getConcepts (lib/content)"]
  getConcepts --> index["getSearchIndex (cached)"]
  getConcepts --> cands["buildCandidates (cached)"]
  index --> searchPage["/search page"]
  cands --> related["getRelated"]
  related --> relatedUI["Related block on detail pages"]
  index -. "resource as URL" .-> urls["concept resource URL"]
  cands -. "resource as URL" .-> urls
```

`search.ts` and `related.ts` each keep a `DIRS` list of content directories. Both lists must match `all-content.ts` ([machine surfaces](machine-readable-surfaces.md)). A new content directory must be added to all three, following the [recipe](content-bundle.md#change-recipes).

## Change navigation

- **Visual tweak.** Find the `.ds-*` class in `src/styles/ds.css` before adding Tailwind utilities. Check the design rules above, and use `var(--sec)` for any section colour.
- **Client state after mount.** Follow the `ThemeToggle` and `Masthead` pattern: `useSyncExternalStore` for a mounted flag, and state set during render for a value derived from the route. Do not add a new effect that calls `setState`. The lint rule `react-hooks/set-state-in-effect` from `eslint-config-next` enforces this. Only two sites suppress it, `FieldNotesAction` and `OadCopyButtons`, and each has a comment explaining that the state depends on the DOM after mount. A new suppression needs the same kind of comment.
- **New `ds` component.** Add it to the right module and re-export it from `ds/index.ts`.
- **New client module.** Add `'use client'` only for real interaction, as `AGENTS.md` asks. Keep data reads on the server and pass the data in as props, as `ContentIndex` does.
- **Search or related scoring.** Change the scoring in `search.ts` or `related.ts` and update the matching `DIRS` list if you add a content directory.

## Verification

There are no UI or component tests in the repository. No `*.test.*` or `*.spec.*` files exist under the repository, and `package.json` defines no test script. The scripts that cover UI changes are `type-check` (`tsc --noEmit`), `lint` (`eslint .`) and `build` (`next build`). The pre-finish checklist in `AGENTS.md` runs `content:validate`, `type-check`, `lint` and `build`. `bun run lint` is part of the [CI checks](../operations/ci-and-deploy.md#what-counts-as-a-test). Run `bun run build` for route-level or metadata changes, since those can break only at build time. Changes that touch routes or redirects also need the running-server audits described in [validation and audits](../testing/validation-and-audits.md).
