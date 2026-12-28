---
type: Guide
title: psd401.ai OpenWiki quickstart
description: Entry point and task-routing map for the psd401.ai repository (Peninsula School District's AI site). Covers the Next.js 16 site, the OKF content bundle, Field Notes, trust pages, the testing and audit surface, and which wiki page, entry point and check to use for each kind of change.
tags: [quickstart, navigation, psd401, nextjs, okf, testing, trust-pages, field-notes]
openwiki:
  roles: [repository]
  change_kinds: [navigation]
  source_paths: [README.md, AGENTS.md, CLAUDE.md, package.json, docs/ARCHITECTURE.md, openwiki/index.md]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:13.397Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-7eb3baf3e9deaac32df9d548
    resource: repo://amplify.yml
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-265e89d4576ce88967227792
    resource: repo://scripts/agent-audit.ts
  - id: openwiki-source-2bfb5420d038980fe162a368
    resource: repo://scripts/content-new.ts
  - id: openwiki-source-99968ca2db041c219bc34b7d
    resource: repo://scripts/content-validate.ts
  - id: openwiki-source-e2af09e97f4d33122a635149
    resource: repo://scripts/field-notes-selftest.ts
  - id: openwiki-source-0cb4486e618e3343746c13d5
    resource: repo://scripts/field-notes-send.ts
  - id: openwiki-source-3afed8861dcfde25369bd3e5
    resource: repo://scripts/links-audit.ts
  - id: openwiki-source-1e5d3eed97a6af672bdaec5b
    resource: repo://scripts/okf-build.ts
  - id: openwiki-source-fe454b23bd7f2018909ae3cd
    resource: repo://src/app/feed.xml/route.ts
  - id: openwiki-source-8d46e58add4326fa55236087
    resource: repo://src/app/layout.tsx
  - id: openwiki-source-b723e5f90c9ba28e47bcd24e
    resource: repo://src/app/llms.txt/route.ts
  - id: openwiki-source-7e5ed59b199e4f45df56568d
    resource: repo://src/app/markdown/%5Bpage%5D/route.ts
  - id: openwiki-source-d2cbd855c55eb93b5660937f
    resource: repo://src/app/okf/page.tsx
  - id: openwiki-source-d80d8d03b9143a8012a80fbd
    resource: repo://src/app/sitemap.xml/route.ts
  - id: openwiki-source-3a49c79940b701764a16f17a
    resource: repo://src/app/software/%5Bslug%5D/page.tsx
  - id: openwiki-source-b017d3405ac0463fc79ec577
    resource: repo://src/content/index.md
  - id: openwiki-source-3550d83f65ab2a31db913950
    resource: repo://src/content/log.md
  - id: openwiki-source-0b899f0e2c33ef00be4aa492
    resource: repo://src/lib/all-content.ts
  - id: openwiki-source-4c4ce3729a4d0e09e1daef16
    resource: repo://src/lib/content.ts
  - id: openwiki-source-bfd547ed68ec1a9c959f822f
    resource: repo://src/lib/okf.ts
  - id: openwiki-source-d06fe61b0ad532cf8722c738
    resource: repo://src/lib/site.ts
  - id: openwiki-source-e3fdcf900fa6f7a1bbaada46
    resource: repo://src/lib/subscribe.ts
  - id: openwiki-source-594bbe8266b7b5dc1dacb434
    resource: repo://src/lib/trust-pages.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:13.397Z" }
---

# psd401.ai wiki quickstart

psd401.ai is Peninsula School District's public record of its AI work: guidance, writing, presentations, software, the Open Adaptive District protocol, plus a reference library of use cases, reviewed tools and research. It is a **Next.js 16 App Router / React 19 / TypeScript strict / Tailwind v4** site with no component library, running on Node 24 (`engines` in `package.json`) and deployed on AWS Amplify. Its distinctive design choice is that `src/content/` is simultaneously the site's source and an [Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf) v0.2 bundle, so human pages and machine surfaces (`llms.txt`, `/okf`, `Accept: text/markdown`, `/api/content.json`) come from the same files. Content is licensed CC BY-NC-SA 4.0.

The repository has no unit-test runner. Its verification surface is the content gate (`bun run content:validate`), the Field Notes consent-flow self-test (`bun run field-notes:selftest`), type-check, lint and build, plus two HTTP audits against a running server (`bun run links:audit` and `bun run agent:audit`). The working contract for agents is [AGENTS.md](../AGENTS.md); `CLAUDE.md` adds the command list and architecture notes.

This `openwiki/` folder is generated. Do not hand-edit it: change the source or docs and let the OpenWiki update workflow regenerate the pages. That workflow (`.github/workflows/openwiki-update.yml`) runs on pushes to `main`, on a weekly schedule and on manual dispatch, by calling a reusable workflow from the PSD401 organisation's `.github` repository. The folder index files are generated navigation, not content pages, and this quickstart is the only page that routes readers through the hierarchy.

## Pages

| Section | Page | What it answers |
| --- | --- | --- |
| Architecture | [Overview](architecture/overview.md) | Route map, sections, rendering defaults, where each concern lives |
| Architecture | [Content bundle](architecture/content-bundle.md) | Schemas, loader, validation, adding a content type |
| Architecture | [Machine-readable surfaces](architecture/machine-readable-surfaces.md) | llms.txt, /okf, markdown negotiation, sitemap, redirects |
| Architecture | [Open Adaptive District](architecture/open-adaptive-district.md) | Dual rendering of protocol documents, two stylesheets |
| Architecture | [Site UI](architecture/site-ui.md) | Design system, section colours, JSON-LD, search, related content |
| Architecture | [Trust pages](architecture/trust-pages.md) | About, contact and privacy from one markdown source; privacy text tied to data collection |
| Workflow | [Publishing content](workflows/publishing-content.md) | Scaffold, validate, publish, house style |
| Workflow | [Changing public URLs](workflows/changing-public-urls.md) | Slugs, categories, redirects, rewrites, printable values and the link and agent audits |
| Integration | [Field Notes newsletter](integrations/field-notes-newsletter.md) | Double opt-in on DynamoDB and SES, issue sending |
| Testing | [Validation, tests and audits](testing/validation-and-audits.md) | What each check covers and does not cover, and which one to run |
| Operations | [CI and deploy](operations/ci-and-deploy.md) | GitHub Actions, Amplify, bun, audits, automation |

## Task routing

Run commands from the repo root. Every `bun run` command below is defined in `package.json`. The "minimal validation" column is the least that proves the change; the rule list at the end sets the rest.

| Change area / intent | Wiki page | Entry points | Key symbols | Focused check | Minimal validation |
| --- | --- | --- | --- | --- | --- |
| Add or edit a post, policy, talk, tool, use case | [Publishing](workflows/publishing-content.md) | `scripts/content-new.ts`, `src/content/<dir>/` | `SCHEMAS`, `DIR_TO_TYPE` | `scripts/content-validate.ts` | `bun run okf:build && bun run content:validate` |
| Add a frontmatter field or content type | [Content bundle](architecture/content-bundle.md) | `src/lib/schemas.ts`, `src/lib/okf.ts`, `src/lib/site.ts` | `okfBase`, `OKF_TYPES`, `DIR_TO_TYPE`, `DIR_TO_URL`, `SECTIONS` | `content:validate` | `bun run okf:build && bun run content:validate && bun run type-check` (add `bun run build` if routes were added) |
| Change how pages read content, counts, search or related links | [Content bundle](architecture/content-bundle.md), [Site UI](architecture/site-ui.md) | `src/lib/content.ts`, `src/lib/search.ts`, `src/lib/related.ts`, `src/lib/all-content.ts` | `getConcepts`, `getCounts`, `searchContent`, `getRelated`, `getAllConcepts` | `content:validate` (no unit tests) | `bun run type-check` |
| Change llms.txt, sitemap, feed, content.json, `.md` rewrites, Accept negotiation | [Machine surfaces](architecture/machine-readable-surfaces.md) | `next.config.js`, `src/lib/agent-markdown.ts`, `src/app/markdown/[page]/route.ts`, `src/app/llms.txt/route.ts`, `src/app/api/content.json/route.ts` | `markdownResponse`, `STATIC_ROUTES`, `indexable` | `scripts/agent-audit.ts` | `bun run type-check`; conditional `bun run build && bun run start`, then `bun run agent:audit` |
| Add or move a public URL / redirect | [Changing public URLs](workflows/changing-public-urls.md), [Machine surfaces](architecture/machine-readable-surfaces.md) | `next.config.js` `redirects`, `src/lib/all-content.ts` (`STATIC_ROUTES`) | `STATIC_ROUTES` | `scripts/links-audit.ts` | conditional: `bun run build && bun run start`, then `bun run links:audit` |
| Change a trust page (`/about`, `/contact`, `/privacy`) or the data it describes | [Trust pages](architecture/trust-pages.md) | `src/lib/trust-pages.ts`, `src/components/TrustPage.tsx`, `src/app/about/page.tsx`, `src/app/contact/page.tsx`, `src/app/privacy/page.tsx` | `TRUST_PAGES`, `isTrustPageKey`, `trustPageMarkdown` | `scripts/agent-audit.ts` (trust pages in both shapes and in the sitemap) | `bun run type-check`; conditional `bun run agent:audit`. If data collection changed, update the privacy text in the same change |
| Edit an Open Adaptive District document or its rendering | [OAD](architecture/open-adaptive-district.md) | `src/lib/oad.ts`, `src/content/open-adaptive-district/`, `public/openadaptivedistrict/oad.css`, `src/styles/ds.css`, `src/app/openadaptivedistrict/[file]/route.ts` | `getOadDocs`, `getOadPrintable`, `renderOadHtml`, `protocolSchema` | `content:validate`; `links:audit` when `printable` values or the five legacy OAD artefact URLs change | `bun run content:validate` |
| UI component, styling, section colour, JSON-LD | [Site UI](architecture/site-ui.md) | `src/components/ds/`, `src/styles/ds.css`, `src/styles/tokens/`, `src/components/JsonLd.tsx` | `data-section`, `var(--sec)`, `createBlogPostingSchema` | none dedicated | `bun run type-check && bun run lint` |
| Newsletter sign-up, confirm, unsubscribe, sending | [Field Notes](integrations/field-notes-newsletter.md) | `src/lib/field-notes/core.ts`, `src/lib/subscribe.ts`, `src/app/api/subscribe/route.ts`, `src/app/api/field-notes/confirm/route.ts`, `src/app/api/field-notes/unsubscribe/route.ts`, `scripts/field-notes-send.ts` | `subscribe`, `confirm`, `unsubscribe`, `sendIssue`, `DynamoStore` | `scripts/field-notes-selftest.ts` | `bun run field-notes:selftest` |
| AWS table, IAM policies, env vars for Field Notes | [Field Notes](integrations/field-notes-newsletter.md), [CI and deploy](operations/ci-and-deploy.md) | `infra/field-notes.yaml`, `docs/field-notes.md`, `amplify.yml`, `src/lib/field-notes/aws.ts` | `SID_INDEX`, `DynamoStore`, `SesMailer` | the self-test does not cover AWS | manual check in AWS, following `docs/field-notes.md` |
| Which check proves a change, or what a check misses | [Validation, tests and audits](testing/validation-and-audits.md) | `scripts/content-validate.ts`, `scripts/field-notes-selftest.ts`, `scripts/links-audit.ts`, `scripts/agent-audit.ts` | `assertBaseline`, `BASELINE` | n/a | n/a |
| CI, Node or Bun version, hooks, Dependabot, deploy | [CI and deploy](operations/ci-and-deploy.md) | `.github/workflows/ci.yml`, `.github/workflows/psd-ci.yml`, `.github/workflows/dependabot-auto-merge.yml`, `amplify.yml`, `.husky/pre-commit` | n/a | n/a | review the workflow diff; PR CI is the real check |

Some machine routes depend on a catch-all raw-bundle route, `src/app/okf/[...path]/route.ts`. It is the target of the `next.config.js` rewrites that send `/<dir>/<slug>.md` and `Accept: text/markdown` requests to `/okf/...`, and `agent:audit` exercises those paths. In the working tree this page was checked against, `src/app/okf/` holds only `page.tsx` (the browsable index), so the route handler is missing from disk even though the git index still lists the path. Run `git status` and confirm the file before you rely on raw-markdown responses; the [machine-readable surfaces](architecture/machine-readable-surfaces.md) page tracks the gap.

## Verification before you finish

Run from the repo root:

```bash
bun run content:validate && bun run type-check && bun run lint && bun run build
```

If you touched routes or redirects, also run `bun run start` in one terminal, then `bun run links:audit` (every pre-redesign URL still resolves) and `bun run agent:audit` (markdown negotiation, 404s, metadata, trust pages) in another. `.github/workflows/ci.yml` runs the same gates on every pull request to `main`, and `psd-ci.yml` also runs the PSD401 reusable CI on pull requests, with `bun run type-check` and `bun run content:validate && bun run field-notes:selftest` as its commands. `bun run agent:audit -- --base https://psd401.ai` checks production. The full list of checks, what each covers and what it leaves out is in [Validation, tests and audits](testing/validation-and-audits.md).

Other commands: `bun run dev` (http://localhost:3000), `bun run lint:fix`, `bun run format` / `bun run format:check`, `bun run validate` (lint, format check and content validation together). `bun run field-notes:send -- --issue <file.md> --preview out.html` renders an issue locally. `--dry-run`, `--test <addr>` and a real send need AWS (see [docs/field-notes.md](../docs/field-notes.md)).

## Rules every change should respect

- **One section colour per page.** Set one `data-section` on the page wrapper and read `var(--sec)`; never hard-code a section colour. The homepage is the only exception, because it indexes all five sections ([Site UI](architecture/site-ui.md), [AGENTS.md](../AGENTS.md)).
- **Never invent a number.** Every count is computed from `src/content/` through `getCounts()`. If a number cannot be computed, leave it out. "What flopped" is first-class content, not something to bury.
- **URLs never change.** Do not rename a slug or tidy use-case category URLs. Every pre-redesign URL still resolves through the redirects in `next.config.js`, which `links:audit` checks. Pages that move need redirects.
- **Read content only through `src/lib/content.ts`.** It validates against `src/lib/schemas.ts` and excludes the reserved OKF filenames `index.md` and `log.md`, which are generated and are never concepts. Reading `src/content/` with `fs` directly pulls them in as ghost entries.
- **Do not rewrite bylined bodies.** Existing markdown bodies written by named staff or summarising others' research stay as they are unless asked. House style applies to new writing and to site chrome.
- **Drafts are not published.** New content starts with `status: draft`, which the sitemap, `llms.txt`, `llms-full.txt` and the RSS feed leave out; draft software pages also carry `noindex`. Removing `status: draft` is the act of publishing ([Publishing](workflows/publishing-content.md)).
- **Field Notes sends never run unprompted.** Preview, dry-run and test sends are safe to run; a real send to subscribers is run only when a person asks for it, and needs AWS credentials ([Field Notes](integrations/field-notes-newsletter.md)).
- **Privacy text changes with data collection.** If analytics, the Field Notes store or other collection code changes, the privacy page changes in the same change ([Trust pages](architecture/trust-pages.md)).
- **Keep the OAD pairing intact.** `public/openadaptivedistrict/oad.css` and the `.oad-doc` / `.oad-plan` blocks in `src/styles/ds.css` change together. Never rename an OAD `printable` value, and keep the action plan body as one HTML block with no blank lines ([OAD](architecture/open-adaptive-district.md)).
- **`openwiki/` is generated.** Fix the source or docs and let the workflow regenerate the wiki; do not hand-edit generated pages or index files.

## Backlog

- `src/app/*/page.tsx` list and detail pages (per-type layouts, `ContentIndex` filters): only summarised in [Overview](architecture/overview.md) and [Site UI](architecture/site-ui.md); a per-route page-composition reference was not written.
- `docs/image-shoot-list.md` and `public/images/` (editorial photography plan): out of scope for engineering docs.
- `.claude/skills/peninsula-ai-design/SKILL.md` design brand detail: only referenced from [Site UI](architecture/site-ui.md), not summarised.
- The raw-bundle route `src/app/okf/[...path]/route.ts` is missing from the working tree; see the note under the routing table.
