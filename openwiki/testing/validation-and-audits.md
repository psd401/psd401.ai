---
type: Guide
title: Validation, tests and audits
description: What verification psd401.ai actually has. The repository has no unit-test runner or UI tests; its checks are content:validate, the Field Notes self-test, type-check, lint, build, and two HTTP audits (links:audit, agent:audit) that need a running server. Covers what each check proves, what it misses, and the narrowest check to run per change kind.
tags: [testing, validation, audits, content-validation, field-notes, links-audit, agent-audit, ci, quickstart]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:13.397Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-43c41f18d49c25a86be5e9ae
    resource: repo://.husky/pre-commit
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-265e89d4576ce88967227792
    resource: repo://scripts/agent-audit.ts
  - id: openwiki-source-99968ca2db041c219bc34b7d
    resource: repo://scripts/content-validate.ts
  - id: openwiki-source-e2af09e97f4d33122a635149
    resource: repo://scripts/field-notes-selftest.ts
  - id: openwiki-source-3afed8861dcfde25369bd3e5
    resource: repo://scripts/links-audit.ts
  - id: openwiki-source-d2cbd855c55eb93b5660937f
    resource: repo://src/app/okf/page.tsx
  - id: openwiki-source-e93665888b1fddeb21cfc3e0
    resource: repo://src/lib/field-notes/aws.ts
  - id: openwiki-source-e3fdcf900fa6f7a1bbaada46
    resource: repo://src/lib/subscribe.ts
  - id: openwiki-source-98d5ddb014a0fd4d678f6f2a
    resource: repo://tsconfig.json
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:13.397Z" }
---

# Validation, tests and audits

psd401.ai has **no unit-test runner and no UI or end-to-end test suite**. `package.json` defines no `test` script, no test framework is in its dependencies, and no `*.test.*` or `*.spec.*` file exists in the repository. Its verification is a set of scripts that each check one part of the system: a content gate, a consent-flow self-test, a type checker, a linter, a production build, and two audits that fetch URLs from a running server. Each check is narrow. Most behaviour, including rendering, styling, search ranking, counts and the AWS-backed Field Notes path, is verified by nothing except review and manual inspection.

This page lists those checks, what each one reads and proves, what it leaves uncovered, and which one to run for a given change. Coverage claims here come from reading each script, not from the summary table in the [quickstart](../quickstart.md).

## The check surface at a glance

| Command (from `package.json`) | Script or tool | Needs a server | Runs in CI | Proves |
| --- | --- | --- | --- | --- |
| `bun run content:validate` | `scripts/content-validate.ts` | No | Yes (`ci.yml`, `psd-ci.yml`) | Every concept in `src/content/` parses, has a valid `type` matching its directory, passes its Zod schema, has resolvable internal links and images, and the directory `index.md` files are fresh. |
| `bun run field-notes:selftest` | `scripts/field-notes-selftest.ts` | No (in-memory driver) | Yes (`ci.yml`, `psd-ci.yml`) | The Field Notes consent flow, the two subscribe-route bot checks, the unsubscribe routes, and the issue sender behave as asserted, against an in-memory store. |
| `bun run type-check` | `tsc --noEmit` | No | Yes | TypeScript compiles under `strict` across the project. |
| `bun run lint` | `eslint .` with `eslint.config.mjs` | No | Yes | React, React Hooks, Next and TypeScript-ESLint recommended rules hold. |
| `bun run build` | `next build` | No | Yes | The site compiles and prerenders. |
| `bun run links:audit` | `scripts/links-audit.ts` | **Yes** (default `http://localhost:3000`) | Yes, after `start` | Every URL that existed before the 2026 redesign, and a fixed list of new surfaces, still answers 200, directly or through redirects. |
| `bun run agent:audit` | `scripts/agent-audit.ts` | **Yes** (default `http://localhost:3000`) | Yes, after `start` | Markdown content negotiation, markdown and HTML 404s, homepage metadata and JSON-LD, the trust pages, and the machine surfaces respond as specified. |
| `bun run validate` | `lint`, then `format:check`, then `content:validate` | No | No | A local convenience bundle. It does not include type-check or the self-test. |
| `bun run format:check` | Prettier `--check` | No | No (run by hand or by `validate`) | Formatting. Staged files are rewritten by Prettier at commit time through lint-staged. |

`ci.yml` runs its jobs in this order: `content:validate`, `field-notes:selftest`, `type-check`, `lint`, `build`, and then the audits, which start the built server with `bun run start` in the background and poll `/` once a second for up to 60 seconds before running `links:audit && agent:audit`. Each step fails the job on a non-zero exit. If the server never answers, the audits still run and fail against it, so a dead server is a failed check rather than a skipped one. `psd-ci.yml` runs on pull requests and calls the org's reusable PSD CI workflow, pinned to commit `a594985` (tag `v1.29.2`). It sets `node-version: '24'`, passes `bun run type-check` as its typecheck command, and passes `bun run content:validate && bun run field-notes:selftest` as its test command. Because the repository has no `test` script, its test command reruns the content validator and the Field Notes self-test, the same two scripts that `ci.yml` runs. Its pin and commands are set in the workflow file, so check that file, not this page, for the current values.

## What each check covers and what it misses

### `content:validate`: the content gate

`scripts/content-validate.ts` is the only check that reads every concept in the bundle. Its own header states that it is the gate that makes the bundle safe for agents to write to, and it runs in three passes.

1. **Parse and conform.** Each `.md` file in each content directory must start with a `---` frontmatter block that parses as YAML. It must have a non-empty `type` that is one of `OKF_TYPES` and matches the type that its directory maps to in `DIR_TO_TYPE`. Duplicate slugs in one directory are errors. Reserved OKF filenames (`index.md`, `log.md`) are skipped in this pass. A non-reserved `.md` at the bundle root is an error, because it would make the bundle non-conformant.
2. **Schema, links and images.** The frontmatter is parsed with the Zod schema for its type in `SCHEMAS` (`src/lib/schemas.ts`). Frontmatter `image` and `thumbnail` values that start with `/` must exist under `public/`. Markdown links in the body are checked: external (`http`, `mailto`, `tel`) and in-page `#` links are skipped; a bundle link ending in `.md` must resolve to a file; an image link must exist in `public/`; any other site-relative link must match a registered path or a file under `public/`. The registered paths are each concept's `resource` plus `DIR_TO_URL` plus slug, and a fixed list of section and standalone routes.
3. **Index freshness.** Each directory's `index.md` must list exactly the slugs present on disk. A missing or stale index is an error that tells you to run `bun run okf:build`.

Warnings do not fail the run. They flag `status: draft`, a concept past `stale_after`, and descriptions over 300 characters.

What it does **not** cover:

- It checks schema shape, not prose. Factual accuracy, house style and the rule that bylined bodies are not rewritten are review items.
- It does not check external URLs at all.
- It validates link targets by string match against the registered paths. It does not render a page, so a route that exists in the `src/app` tree but is broken at render time passes.
- It does not check that a concept's `resource` matches the file location beyond what the registration step records. The [publishing workflow](../workflows/publishing-content.md) relies on `content:new` to get this right.
- It checks only the bundle, not the Next.js code that reads it. The read path (`src/lib/content.ts`, search, related content, counts) has no test.

### `field-notes:selftest`: the consent flow, without AWS

`scripts/field-notes-selftest.ts` runs three parts, and `process.exit(1)` on the first failed assertion. It sets `FIELD_NOTES_DRIVER=memory` in Part 2, so the in-memory store (`src/lib/field-notes/memory.ts`) stands in for DynamoDB and the logging mailer stands in for SES.

- **Part 1, the core.** It drives `src/lib/field-notes/core.ts` directly with a controllable clock and a mailer that can be made to fail. It covers pending records and their TTL, normalised addresses, a confirmation link that carries no address in the query string, the resend throttle, token rotation on resend, confirmation idempotency, rejection of wrong, malformed and unknown tokens, the link expiry window, rollback when the email fails on a new record and on a resend, and unsubscribe needing the right key.
- **Part 2, the route handlers.** It imports the real handlers in `src/app/api/subscribe/route.ts` and the two `api/field-notes` routes, and checks request validation (400 and 415), the honeypot and time trap returning 200 while storing nothing, responses that do not reveal existing subscribers, and RFC 8058 one-click unsubscribe. It also replays an issue's own `List-Unsubscribe` header against the real unsubscribe route.
- **Part 3, sending.** It checks issue loading (subject required, id from frontmatter or filename, HTML sanitised), confirmed-only sending, per-recipient unsubscribe links and headers, safe re-runs, failed sends being retried, an unsubscribe during a run, dry runs, and the SES rate spacing (`minIntervalMs`).

What it does **not** cover:

- **AWS.** Nothing here touches DynamoDB, SES, IAM, or the `infra/` stack. `src/lib/field-notes/aws.ts` (`DynamoStore`, `SesMailer`) is never exercised, and the sort index that the AWS store relies on is not tested. Changes to that path need a manual check in AWS, as [Field Notes](../integrations/field-notes-newsletter.md) describes.
- **Real email delivery.** The mailer is a capturing fake. Whether a message renders, is accepted by SES, or lands in an inbox is not observed.
- **The browser.** The subscribe form and the confirmation page are not run. Only the route handlers are.
- **Production configuration.** The script sets its own environment. It does not check that a production deployment has the driver set to `aws`. `src/lib/subscribe.ts` ignores `memory` in production at runtime (it logs an error and returns no driver, so the flow is unavailable), but that guard is not asserted here.

### `type-check`, `lint` and `build`: the compile gates

`type-check` runs `tsc --noEmit` against `tsconfig.json`, which is `strict` and includes every `.ts` and `.tsx` file. It catches type errors across the scripts, the library and the components, but it checks no runtime behaviour.

`lint` runs ESLint with the flat config in `eslint.config.mjs`. It enables React, React Hooks, Next and TypeScript-ESLint recommended rules. `no-explicit-any` is a warning, not an error. Lint does not check accessibility, design-system rules, or the house style in [AGENTS.md](../../AGENTS.md).

`build` runs `next build`. It proves that the App Router compiles and that static pages prerender. It does not prove that any route returns the right content, which is why the audits exist.

### `links:audit`: pre-redesign URLs (needs a server)

`scripts/links-audit.ts` is the guarantee that URLs from before the 2026 redesign still work, because slide decks, QR codes, press articles and other districts' documentation point at them. It has three properties that matter when you run it:

- **It needs a running server.** It fetches over HTTP from `--base` (default `http://localhost:3000`). It does not inspect `next.config.js`, so it proves redirects only by following them.
- **It reconstructs the old URL set from git.** The script reads the pre-redesign content tree at a pinned commit (`BASELINE`), not `HEAD`, and rebuilds the URL each file used to have. It excludes `index.md` and `log.md`. Before it runs, `assertBaseline()` checks that the required directories exist at the ref and exits 1 if they do not. This stops a silent partial run after the directories were renamed. Running it locally needs full history, so use a full clone or `git fetch --unshallow`, or pass `--ref <sha>`.
- **Its pass rule is status-based.** A 200 passes, a 3xx passes only if the final response is a 200, and anything else fails. It checks that a URL responds. It does not check that the response body is right.

It also has a hard-coded list of checks beyond the old URLs: the pre-redesign static routes, the machine surfaces, the five printable Open Adaptive District files, and new surfaces such as `/okf/index.md`, `/llms-full.txt` and `/api/content.json`. It does not read `STATIC_ROUTES` in `src/lib/all-content.ts`, so a new public route is not covered unless someone adds it to this list.

### `agent:audit`: agent-facing behaviour (needs a server)

`scripts/agent-audit.ts` checks the site over real HTTP, so that the `next.config.js` rewrites and headers are part of the test. It runs a fixed set of named checks:

- **Markdown negotiation.** `Accept: text/markdown` on `/` returns markdown with `Vary: Accept`. HTML, browser, `*/*` and mixed Accept headers return HTML. For one sample concept of each content type (taken from `/api/content.json`), the negotiated body must equal the `.md` source, and a browser request must still get HTML. A redirected old URL must negotiate too.
- **404s.** An unknown URL returns a 404 with a markdown body that links `/llms.txt` and `/sitemap.xml` when the client asks for markdown, and an HTML 404 for a browser.
- **Metadata.** The homepage has a canonical link, `lang`, `og:image` and `og:type`. Its Organization JSON-LD has a ContactPoint and a PostalAddress.
- **Trust pages.** `/about`, `/contact` and `/privacy` return at least 500 characters of text in both HTML and markdown, and each appears in the sitemap.
- **Machine surfaces.** `llms.txt`, `llms-full.txt`, `sitemap.xml`, `feed.xml`, `robots.txt`, `api/content.json` and `okf/index.md` return 200 with the expected content type.

What it does **not** cover:

- **Whether the content is correct.** It compares negotiated markdown with the `.md` source, but it does not check that the privacy text matches the code that collects data. [Trust pages](../architecture/trust-pages.md) names that as a review item.
- **Visual or interactive behaviour.** Nothing renders the page in a browser.
- **The `/okf` raw-bundle route, as currently checked in.** Several checks request `/okf/index.md` directly, and the `.md` and negotiation rewrites in `next.config.js` send requests to `/okf/...`. In the working tree, `src/app/okf/` contains only `page.tsx`; the catch-all `src/app/okf/[...path]/route.ts` that would serve those paths is listed in `.git/index` but is not present on disk. So the markdown-source comparisons and the `/okf/index.md` check cannot pass in this checkout until that route is restored. The [machine-readable surfaces](../architecture/machine-readable-surfaces.md) page tracks the gap.
- **Production state, unless you point it there.** `--base https://psd401.ai` audits production. Without it, the audit runs against whatever server is running locally, whose content may differ from the committed tree.

## Narrowest quiet validation by change kind

Use the narrowest row that proves your change. Run commands from the repository root. These rows follow the routing in the [quickstart](../quickstart.md) and were checked against the scripts above. Where a row says "conditional", the audit needs a running server, so start it first with `bun run build && bun run start` in another terminal.

| Change kind | Run | Why this is enough, and what it does not prove |
| --- | --- | --- |
| Add or edit a markdown concept (post, policy, talk, tool, use case) | `bun run okf:build && bun run content:validate` | Proves the frontmatter, type, schema, links, images and index. Does not prove the page renders. |
| Add a frontmatter field or a content type | `bun run okf:build && bun run content:validate && bun run type-check`; add `bun run build` if routes were added | Schema changes are checked by `content:validate`, and TypeScript types by `type-check`. A new route is only proved by `build`. See [content bundle](../architecture/content-bundle.md) for the full list of touchpoints. |
| Change how pages read content, counts, search or related links | `bun run type-check`, plus `bun run content:validate` if the data changed | No test covers read logic, counts or ranking. Verify the rendered result in a browser. |
| Change `next.config.js`, `llms.txt`, sitemap, feed, `content.json`, markdown rewrites or Accept negotiation | `bun run type-check`; conditional `bun run build && bun run start`, then `bun run agent:audit` | Only the audit exercises the rewrites over HTTP. Missing the raw `/okf` route makes some audit checks fail for reasons unrelated to your change. |
| Add or move a public URL, or a redirect | Conditional `bun run build && bun run start`, then `bun run links:audit` | Proves that the URLs listed in the audit still resolve. It does not cover new routes unless they are added to the audit's list. Follow [changing public URLs](../workflows/changing-public-urls.md). |
| Change a trust page or the data it describes | `bun run type-check`; conditional `bun run agent:audit` | The audit checks length, the sitemap entry and both shapes. It does not check that the text is accurate. If data collection changed, update the privacy text in the same change. |
| Edit an Open Adaptive District document or its rendering | `bun run content:validate`; conditional `bun run links:audit` when `printable` values or the five legacy artefact URLs change | The validator checks the protocol documents' frontmatter. Rendering and the paired stylesheet are not tested. |
| UI component, styling, section colour, JSON-LD | `bun run type-check && bun run lint` | No dedicated check exists. Look at the change in a browser. The homepage JSON-LD is only checked by `agent:audit` when it runs. |
| Newsletter sign-up, confirmation, unsubscribe or sending logic | `bun run field-notes:selftest` | Covers the in-memory consent flow and sender. Does not cover AWS or real delivery. |
| AWS table, IAM policies or Field Notes environment variables | `bun run field-notes:selftest` is necessary but not sufficient | The self-test does not touch AWS. Check the deployed resources by hand, as [Field Notes](../integrations/field-notes-newsletter.md) describes. |
| CI, Node or Bun version, hooks, deploy | Review the workflow diff | PR CI is the real check. See [CI and deploy](../operations/ci-and-deploy.md). |

Before you finish a change that touches more than one row, run the set that `AGENTS.md` names:

```bash
bun run content:validate && bun run type-check && bun run lint && bun run build
```

If you touched routes or redirects as well, start the server and run both audits:

```bash
bun run start            # in one terminal
bun run links:audit      # in another
bun run agent:audit      # in another
```

`bun run validate` is a shortcut for `lint`, `format:check` and `content:validate`. It is useful before a commit, but it is not the full set above, because it omits type-check and build.

## Gaps to keep in mind

- **No unit tests.** Pure helpers such as `getCounts()`, `searchContent`, `getRelated`, date parsing and the trust-page builders have no tests. A change to them is verified only by `type-check` and by looking at the result.
- **No UI or end-to-end tests.** No browser runs. The subscribe form, the design system, responsive layout and accessibility rules in [AGENTS.md](../../AGENTS.md) (WCAG 2.2 AA, focus styles, one `h1` per page) are checked only by review.
- **The self-test does not cover AWS.** The DynamoDB store, SES mailer, IAM and the deployed environment are outside the in-memory tests.
- **Audits require a running server.** `links:audit` and `agent:audit` do nothing useful without `bun run start` or a deployed `--base`, and neither runs during a plain `bun run validate`.
- **The audits do not check bodies.** `links:audit` checks status codes, and `agent:audit` checks length, metadata and negotiated parity. Neither checks the factual correctness of a page.
- **The `/okf` raw-bundle route is missing from the working tree.** Until `src/app/okf/[...path]/route.ts` is restored, the markdown-source checks in `agent:audit` and the `/okf/index.md` check in `links:audit` depend on a route that is not present.
- **`validate` and `psd-ci` do not run everything.** `validate` omits type-check and build. The external `psd-ci.yml` runs type-check and the two scripts, but not lint or the audits; `ci.yml` is the one that runs the whole list.
- **The audits check only what they list.** `links:audit` uses a hard-coded list and the pinned baseline, not `STATIC_ROUTES`, so a new public route is unprotected until someone adds it.
