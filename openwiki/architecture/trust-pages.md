---
type: architecture
title: Trust pages (about, contact, privacy)
description: How the three trust pages (/about, /contact, /privacy) are built from one markdown source per page and served as HTML and as Accept text/markdown, plus the rule that the privacy text must change whenever data collection changes (root-layout Google Analytics and the Field Notes driver).
tags: [trust-pages, privacy, about, contact, markdown-negotiation, field-notes, analytics, nextjs]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:20:01.091Z
sources:
  - id: openwiki-source-e2e44936ee949dd4510dd758
    resource: repo://infra/field-notes.yaml
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-265e89d4576ce88967227792
    resource: repo://scripts/agent-audit.ts
  - id: openwiki-source-8d46e58add4326fa55236087
    resource: repo://src/app/layout.tsx
  - id: openwiki-source-7e5ed59b199e4f45df56568d
    resource: repo://src/app/markdown/%5Bpage%5D/route.ts
  - id: openwiki-source-d80d8d03b9143a8012a80fbd
    resource: repo://src/app/sitemap.xml/route.ts
  - id: openwiki-source-1cc94be56da0fe0126486f62
    resource: repo://src/components/TrustPage.tsx
  - id: openwiki-source-82ecdc3321631901a14eb062
    resource: repo://src/lib/agent-markdown.ts
  - id: openwiki-source-0b899f0e2c33ef00be4aa492
    resource: repo://src/lib/all-content.ts
  - id: openwiki-source-e93665888b1fddeb21cfc3e0
    resource: repo://src/lib/field-notes/aws.ts
  - id: openwiki-source-ef87832c5420552bc5c79f09
    resource: repo://src/lib/field-notes/core.ts
  - id: openwiki-source-bbfb168408d767aec3cf7dd8
    resource: repo://src/lib/field-notes/memory.ts
  - id: openwiki-source-d06fe61b0ad532cf8722c738
    resource: repo://src/lib/site.ts
  - id: openwiki-source-e3fdcf900fa6f7a1bbaada46
    resource: repo://src/lib/subscribe.ts
  - id: openwiki-source-594bbe8266b7b5dc1dacb434
    resource: repo://src/lib/trust-pages.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:20:01.091Z" }
---

# Trust pages (about, contact, privacy)

The site has three trust pages: `/about`, `/contact` and `/privacy`. They sit outside the content collections. They have no OKF concept files and no section, and their text lives in code. The single definition is `src/lib/trust-pages.ts`. Each page is a `TrustPage` record with a key, a path, a title, a description and a `body` string of markdown.

## One markdown body, two shapes

The `body` string is the only copy of each page's prose. Two routes read it:

- **HTML.** `src/app/about/page.tsx`, `src/app/contact/page.tsx` and `src/app/privacy/page.tsx` each call `trustPageMetadata(key)` and render `TrustPage` (`src/components/TrustPage.tsx`). `TrustPage` sets the `h1` from the title, shows the description as the lead, renders `body` through `MarkdownContent`, and emits WebPage and breadcrumb JSON-LD. Its `data-section="practice"` attribute keeps these pages in the neutral ink colour, because they belong to no numbered section.
- **Markdown.** A request with `Accept: text/markdown` is rewritten by `next.config.js` to `src/app/markdown/[page]/route.ts`. That route calls `trustPageMarkdown(key)` in `src/lib/agent-markdown.ts`, which returns `# <title>` followed by the same `body`. The response is built by `markdownResponse`, so it carries `Content-Type: text/markdown; charset=utf-8` and `Vary: Accept`.

Because both shapes come from one string, the HTML page and the markdown response cannot drift apart. The route's `generateStaticParams` lists the three keys, so each markdown variant is prerendered. The sitemap also lists the three paths from `STATIC_ROUTES` in `src/lib/all-content.ts`.

```mermaid
sequenceDiagram
  participant B as Browser (Accept text/html)
  participant A as Agent (Accept text/markdown)
  participant N as next.config.js rewrites
  participant P as Trust page route
  participant M as markdown/[page] route
  participant T as trust-pages.ts (body string)
  B->>N: GET /privacy
  N-->>P: no rewrite (browser never sends text/markdown without text/html)
  P->>T: TRUST_PAGES.privacy
  P-->>B: HTML with MarkdownContent of body
  A->>N: GET /privacy with Accept text/markdown
  N->>M: rewrite to page key
  M->>T: TRUST_PAGES.privacy
  M-->>A: "# Privacy" + body, text/markdown, Vary Accept
```

The negotiation rule itself is covered in [Machine-readable surfaces](machine-readable-surfaces.md). This page only depends on it: a request matches only when its `Accept` mentions `text/markdown` and not `text/html`.

## Shared constants

The bodies import `SITE_NAME`, `SITE_URL` and `CONTACT_EMAIL` from `src/lib/site.ts`. The contact address is defined once there as `CONTACT_EMAIL`, and it is used in the `/contact` and `/privacy` bodies and in the published contact points elsewhere in the site. Change the address in `site.ts`, not in the trust-page text. Page descriptions are also set in `trust-pages.ts`, and they feed the metadata, the Open Graph block and the `description` shown under each title.

## The privacy invariant

The header comment of `src/lib/trust-pages.ts` states the rule:

> Everything on the privacy page is a description of what the code does. Change the code that collects data (Google Analytics in app/layout.tsx, the Field Notes driver in lib/field-notes/) and this page must change with it.

Treat the privacy body as part of the data-collection code. A change to any of the following needs a matching change to the privacy body in the same commit:

- **Analytics in the root layout.** `src/app/layout.tsx` loads `gtag.js` for the Google Analytics property through two `next/script` tags, both with `strategy="lazyOnload"`. The privacy body says that analytics loads after the page and sets cookies.
- **The Field Notes driver.** `src/lib/field-notes/aws.ts` writes subscribers to DynamoDB (`DynamoStore`) and sends confirmation and issue email through SES (`SesMailer`). `src/lib/field-notes/core.ts` defines what a subscriber record holds: the email address, a random `sid`, the `status`, a SHA-256 `confirmHash` that is removed on confirm, an `unsubKey`, timestamps, and an `expiresAt` TTL. `src/lib/subscribe.ts` chooses the driver. Field Notes is covered in [Field Notes newsletter](../integrations/field-notes-newsletter.md).
- **Infrastructure.** `infra/field-notes.yaml` sets the table's TTL on `expiresAt`, its point-in-time recovery, and the two IAM policies. The privacy body's retention statements depend on these settings.

Any new collection point (a new script, pixel, form field, or log field) falls under the same rule. The privacy page must describe it before it ships.

The privacy body also records behaviour that the code enforces. Confirmation and unsubscribe links carry a random `sid` and token in the URL fragment, never the email address, so the address does not reach server logs, referrers or analytics (`src/lib/field-notes/core.ts`). A subscriber record is deleted outright on unsubscribe, and unconfirmed records expire. If a change breaks one of these behaviours, the page is wrong even if the wording is unchanged.

## Editing a trust page

1. Edit the `body` or `description` in `src/lib/trust-pages.ts`. Do not add prose to the page components, because they render only the body and the metadata.
2. If the change alters what data is collected or kept, update the privacy body in the same change (see the invariant above).
3. Keep the body free of hard-coded addresses. Use `CONTACT_EMAIL` and `SITE_URL`.
4. Check both shapes: load `/about`, `/contact` and `/privacy` in a browser, and request them with `Accept: text/markdown`. The `agent:audit` script (`scripts/agent-audit.ts`) requests each path in both shapes and fails if either is under 500 characters of text or is missing from the sitemap. It does not compare the privacy text with the code, so that check depends on review.

## Related

- [Machine-readable surfaces](machine-readable-surfaces.md) covers the `Accept: text/markdown` negotiation and the markdown response helpers.
- [Site UI](site-ui.md) covers `SectionRule`, `MarkdownContent` and the section colour system used by `TrustPage`.
- [Overview](overview.md) places the trust pages within the rewrite and rendering layers.
- [Field Notes newsletter](../integrations/field-notes-newsletter.md) describes the subscription flow whose data the privacy page must describe.
- [Quickstart](../quickstart.md) is the starting point for working in this repository.
