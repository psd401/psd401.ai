---
type: Architecture
title: The OKF content bundle, schemas and loader
description: How src/content/ doubles as an Open Knowledge Format v0.2 bundle and the site's source, how Zod schemas validate frontmatter, how the shared loader reads concepts, why resource is the URL source of truth, and what content:validate enforces.
tags: [okf, content, schemas, zod, validation]
openwiki:
  roles: [architecture, domain]
  change_kinds: [schema, content-type, lifecycle]
  source_paths: [src/lib/okf.ts, src/lib/schemas.ts, src/lib/content.ts, src/lib/all-content.ts, src/lib/search.ts, src/lib/related.ts, src/lib/use-cases.ts, scripts/content-validate.ts, scripts/okf-build.ts]
  symbols: [OKF_TYPES, okfBase, SCHEMAS, DIR_TO_TYPE, DIR_TO_URL, getConcepts, getConcept, getCounts, isReservedFilename]
  test_paths: [scripts/content-validate.ts]
  invariants:
    - Reserved OKF filenames index.md and log.md are never concepts.
    - Runtime validation is lenient (bad file drops out); CI validation is strict.
    - A concept's resource field is the single source of truth for its URL.
  validation_commands: [bun run content:validate]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:13.397Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-4bc425e7f1981c364cf98e11
    resource: repo://next.config.js
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-2bfb5420d038980fe162a368
    resource: repo://scripts/content-new.ts
  - id: openwiki-source-99968ca2db041c219bc34b7d
    resource: repo://scripts/content-validate.ts
  - id: openwiki-source-1e5d3eed97a6af672bdaec5b
    resource: repo://scripts/okf-build.ts
  - id: openwiki-source-b723e5f90c9ba28e47bcd24e
    resource: repo://src/app/llms.txt/route.ts
  - id: openwiki-source-d2cbd855c55eb93b5660937f
    resource: repo://src/app/okf/page.tsx
  - id: openwiki-source-a588975e9f9578da33b02ded
    resource: repo://src/app/practice/page.tsx
  - id: openwiki-source-0fdaf62646f7929365936ed4
    resource: repo://src/app/use-cases/%5Bcategory%5D/%5Bslug%5D/page.tsx
  - id: openwiki-source-f333ae3d0c8985d256399605
    resource: repo://src/content/use-cases/event-bingo-card.md
  - id: openwiki-source-0b899f0e2c33ef00be4aa492
    resource: repo://src/lib/all-content.ts
  - id: openwiki-source-4c4ce3729a4d0e09e1daef16
    resource: repo://src/lib/content.ts
  - id: openwiki-source-bfd547ed68ec1a9c959f822f
    resource: repo://src/lib/okf.ts
  - id: openwiki-source-7023417ce6b5e9147bcd10e4
    resource: repo://src/lib/related.ts
  - id: openwiki-source-aab4f9e8078b5047428942b8
    resource: repo://src/lib/schemas.ts
  - id: openwiki-source-296b51ca88459d593ccee0ca
    resource: repo://src/lib/search.ts
  - id: openwiki-source-0a7f1c57b09c1d0bf13d2505
    resource: repo://src/lib/use-cases.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:13.397Z" }
---

# The OKF content bundle

`src/content/` is **both** the site's content source and an [Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf) v0.2 bundle (`OKF_VERSION` in `src/lib/okf.ts`). It is not an export, so what agents read and what visitors see come from the same files. Every non-reserved `.md` file under a content directory is a *concept*: YAML frontmatter plus a Markdown body, with a non-empty `type` that matches its directory.

Consult this page when adding a content type or field, changing validation, changing how a URL is derived, or touching how pages read content. For the agent-facing endpoints built on the bundle, see [machine-readable surfaces](machine-readable-surfaces.md); for the authoring workflow, see [publishing content](../workflows/publishing-content.md).

## Directory ↔ type ↔ URL

The registry lives in `src/lib/schemas.ts`: `DIR_TO_TYPE` maps a directory to its OKF `type`, `DIR_TO_URL` maps it to a public URL prefix, and `SCHEMAS` maps each `type` to its Zod schema. Section metadata (names, numbering, `okfType`) lives in `src/lib/site.ts`, see [overview](overview.md).

| Directory | `type` | URL | Schema |
| --- | --- | --- | --- |
| `guidance/` | `policy` | `/guidance/<slug>` | `policySchema` |
| `writing/` | `post` | `/writing/<slug>` | `postSchema` |
| `presentations/` | `presentation` | `/presentations/<slug>` | `presentationSchema` |
| `software/` | `software` | `/software/<slug>` | `softwareSchema` |
| `open-adaptive-district/` | `protocol` | `/open-adaptive-district/<slug>` | `protocolSchema` (see [OAD](open-adaptive-district.md)) |
| `use-cases/` | `use-case` | `/use-cases/<category>/<slug>` | `useCaseSchema` |
| `tools/` | `tool` | `/tools/<slug>` | `toolSchema` |
| `articles/` | `research` | `/articles/<slug>` | `researchSchema` |

The `DIR_TO_URL` values are prefixes only. The URL a concept actually answers at is its `resource` field, described below.

## Schema layer

`OKF_TYPES` in `src/lib/okf.ts` is a closed vocabulary of eight `type` values. OKF itself leaves the vocabulary to the producer, so adding a type is a deliberate change in several places (see the recipe below).

Every concept extends `okfBase` in `src/lib/schemas.ts`:

- **Required:** `type` (must be one of `OKF_TYPES`), `title`, `description` (non-empty; it drives the page meta description and search snippets), and `resource`, which must start with `/`.
- **Optional:** `tags` (defaults to `[]`), `sources`, `generated`, `verified` (a list or a bare mapping), `stale_after` (`YYYY-MM-DD`).
- **Lifecycle:** `status` is `draft`, `stable` or `deprecated`, and defaults to `stable` when absent.

Each type then adds its own fields, for example `date` and `author` on posts, `maturity` on software, `category` on use cases, and `label` and `printable` on protocol documents.

Two OKF names are reserved for lifecycle and concept kind, so the site renamed the fields that used them. Presentations, research and tools carry their genre in `format` (formerly `type`). Tools carry Production or Experimentation in `maturity` (formerly `status`). Software `maturity` is one of `Production`, `Pilot`, `Beta` or `Retired`.

## Resource is the URL

A concept's `resource` field is its canonical site path. Search (`src/lib/search.ts`), related links (`src/lib/related.ts`), the flat list used by machine routes (`src/lib/all-content.ts`), and the use-case page's canonical metadata all read `resource` rather than rebuilding a path from the directory and slug. The search module says so directly: one source of truth, so a URL can only be wrong in one place.

Two consequences matter when you change a concept:

- **The slug is a permanent URL.** The file name (without `.md`) becomes the last path segment of the URL and the key that `getConcept` looks up. Renaming a file changes its URL, so use a redirect or accept the break; see [changing public URLs](../workflows/changing-public-urls.md).
- **`resource` is not checked against the file.** The schema only requires a leading `/`. `scripts/content-validate.ts` registers each `resource` as a known link target, but does not check that it matches the file's directory, slug or (for use cases) category. A `resource` that disagrees with its file produces two URLs for one concept.

Use cases are the one place where a second URL builder exists. `getUseCaseUrl` in `src/lib/use-cases.ts` builds `/use-cases/<encoded category>/<slug>` from the frontmatter category and slug, and the use-case listings and breadcrumbs link with it. Search, related links, the flat list and the canonical tag use `resource`. Keep the two aligned by hand when you change a use case's `category` or file name.

### Use-case URLs

The use-case route is `/use-cases/[category]/[slug]`. `category` is the raw frontmatter value, URL-encoded, so a live URL looks like `/use-cases/Data%20Analysis%20%26%20Insights%20for%20Decision%20Making/analyze-employee-leave`. The encoding is part of the public contract. Do not "tidy" category segments into slugs.

`getUseCaseBySlug` ignores the category when it looks a concept up; slugs are unique in the directory. A link with a stale category therefore still resolves, and the page's canonical tag points at the concept's `resource`. Changing a category moves the concept's URL, while the old category URL keeps resolving in the page but is not redirected.

## Loading

```mermaid
flowchart LR
  F["src/content/dir/*.md"] --> R{"reserved filename?"}
  R -- yes --> X[skipped]
  R -- no --> M["gray-matter parse"]
  M --> Z["Zod schema safeParse"]
  Z -- fail --> L["console.error, concept dropped"]
  Z -- ok --> C["Concept: frontmatter, slug, content"]
  C --> P["pages, search, related, sitemap, llms, feed, api"]
```

*Lenient at runtime: a malformed file disappears from the site rather than crashing a render.*

`src/lib/content.ts` is the shared loader, and its two supported readers are:

- `getConcepts(dir)` lists every concept in a content directory. It filters to `.md` files, drops `index.md` and `log.md`, parses each file, and returns only the concepts that pass the schema.
- `getConcept(dir, slug)` returns one concept or `null`. It rejects any slug that contains `/`, `\` or `..` before touching the filesystem.

Both are wrapped in `react/cache`, so a page and a layout that read the same directory in one request hit the filesystem once. The module also exports `byDateDesc`, `collectTags` and `getCounts()`.

Reading `src/content` with `fs` directly is not supported. A direct directory listing picks up `index.md` and `log.md` as if they were concepts, and it skips the schema check. Within `src/`, only `src/lib/content.ts` reads the content tree; pages and route handlers import from `@/lib/content` or from the libraries built on it.

Failure behaviour is deliberate:

- Unparseable frontmatter, or a schema failure, is logged with the field path and the concept is dropped. Nothing throws during a render.
- An unreadable directory is logged and treated as empty.
- The loader and the validator both parse with the same schema registry (`SCHEMAS`), so a file that fails the schema in CI fails it at runtime too.

Derived views built on the loader:

- `src/lib/all-content.ts` (`getAllConcepts`) flattens every concept with its `url` (from `resource`), `bundlePath` and section name. It feeds the machine-facing routes. `indexable` drops drafts, and `STATIC_ROUTES` lists the non-concept pages.
- `src/lib/search.ts` builds the title, description, tag and body index.
- `src/lib/related.ts` scores cross-type links.
- `src/lib/use-cases.ts` provides use-case lists, categories and `getUseCaseUrl`.

The `DIRS` list is duplicated in `all-content.ts`, `search.ts` and `related.ts`. A new content directory must be added to all three, as well as to `DIR_TO_TYPE`.

### Counts

Every number the site shows about its content is supposed to come from `getCounts()` in `src/lib/content.ts`, which counts concepts from the loader. The site's rule is that a count is real or absent; nothing is rounded up or typed in. The home page, practice hub, search page and `llms.txt` route import it. `softwareInProduction` counts only software whose `maturity` is `Production`, and `total` sums all eight concept families, so a draft counts toward it. Read the function before quoting a figure.

## Strict validation (CI gate)

`scripts/content-validate.ts` (`bun run content:validate`, which runs `tsx scripts/content-validate.ts`) is the strict counterpart to the loader. It collects errors and warnings, prints each file with its message, and exits non-zero if there is any error. It runs three passes:

1. **Parse and conformance.** Frontmatter must exist and parse, `type` must be a non-empty string, it must be one of `OKF_TYPES`, and it must match the directory's type. Duplicate slugs within a directory are errors. Each `resource` and each `<dir-url>/<slug>` is registered as a known link target.
2. **Schema, lifecycle, images and links.** Each concept is checked against its schema. `status: draft`, a date past `stale_after`, and a description over 300 characters are warnings. A frontmatter `image` or `thumbnail` that starts with `/` must exist under `public/`, or the run fails. Body links are checked: a `*.md` bundle link must resolve to a file under `src/content/`, and a site-absolute link must match a known target or a file under `public/`. Section landing pages and standalone routes such as `/search` are also valid targets.
3. **Index freshness.** Each `<dir>/index.md` must link to exactly the current slugs. A missing index, or an index that is missing or still lists removed slugs, is an error. Any non-reserved `.md` directly under `src/content/` is an error, because the bundle root must contain only reserved files.

`.github/workflows/ci.yml` runs the validator on pull requests to `main` as a named step (`Validate content`, running `bun run content:validate`). It comes after checkout, Node and Bun setup and dependency installation, and before the Field Notes self-test, type-check, lint, build and redirect audits. The organisation's reusable PSD CI, called from `.github/workflows/psd-ci.yml` on pull requests, is pinned to commit `a594985` (`v1.29.2`). That workflow receives `bun run content:validate && bun run field-notes:selftest` as its `test-command`, so the validator reruns there inside that combined command, alongside the Field Notes self-test (see [CI and deploy](../operations/ci-and-deploy.md)). The repository has no unit-test runner, so the content validator and the Field Notes self-test are its test suite. Treat the validator's errors as build breakers and its warnings as review items.

The validator is stricter than OKF requires. OKF says consumers must not reject a bundle for unknown keys or broken cross-links; that rule governs readers of someone else's bundle. This script is the producer's own gate, so a broken link or missing image is a bug in this repository.

## Reserved files

`index.md` and `log.md` are reserved by OKF and are never concepts. The loader and the validator both skip them, including `use-cases/index.md`.

`scripts/okf-build.ts` (`bun run okf:build`) writes them, so do not hand-edit them:

- `src/content/index.md` is the bundle root. Its frontmatter carries `okf_version`, and its body lists each directory with its concept count.
- `src/content/<dir>/index.md` lists the concepts in one directory, one line per concept.
- `src/content/log.md` groups the git history of `src/content` by date, newest first.

Re-run `okf:build` after adding or removing a concept, or the validator's index-freshness pass fails.

## Change recipes

To create a concept, run `bun run content:new -- --type <type> --title "<title>"` (`scripts/content-new.ts`). It writes every required field for the type, sets a `resource` that matches the file's location, and validates the result before writing, so it cannot produce a file that `content:validate` rejects. Use `--force` to overwrite an existing file.

**Add a content type**: add the string to `OKF_TYPES` (`src/lib/okf.ts`); add a schema, `SCHEMAS` entry, `DIR_TO_TYPE` and `DIR_TO_URL` entries (`src/lib/schemas.ts`); add the section to `src/lib/site.ts` (`SECTIONS`, or `PRACTICE_SECTIONS`, which `ALL_SECTIONS` concatenates); extend `DIRS` in `all-content.ts`, `search.ts` and `related.ts`; add `DIR_TITLES` and `DIR_BLURBS` in `scripts/okf-build.ts` and the ordering in `src/app/llms.txt/route.ts`; add the directory to `CONCEPT_DIRS` in `next.config.js` so `.md` and `Accept: text/markdown` rewrites apply (use cases have their own rewrite rule); add list and `[slug]` pages under `src/app/`; document it in `docs/CONTENT.md`. Validate with `bun run okf:build && bun run content:validate && bun run type-check`, then `bun run build` and the audits in [CI and deploy](../operations/ci-and-deploy.md) if routes changed.

**Add an optional field**: extend the type's schema in `schemas.ts` only; existing files do not need migration. Adding a required field breaks every existing file, so run `content:validate` to see them all before deciding.

**Change a URL or slug**: edit the file name and `resource` together, then run `bun run okf:build && bun run content:validate`. For use cases, the `category` in the frontmatter, the `resource` and the file name must all agree. The validator does not check this for you. Plan redirects first; see [changing public URLs](../workflows/changing-public-urls.md).

**Never**: rename a slug or change a use-case category casually (both are public URLs), or tidy the URL-encoded use-case category segments (spaces and `&` are load-bearing).

## Known gap: the raw-file route

`next.config.js` rewrites `/<dir>/<slug>.md`, `/use-cases/<category>/<slug>.md`, and `Accept: text/markdown` requests to `/okf/...` paths. In the working tree checked for this page, `src/app/okf/` contains only `page.tsx`. The catch-all `src/app/okf/[...path]/route.ts` that would serve those paths is absent, although it is still referenced in the git index. Raw-markdown responses from `/okf` therefore depend on that route, and the [machine-readable surfaces](machine-readable-surfaces.md) page tracks the gap. Confirm the route exists before relying on raw bundle output.

## History note

`scripts/content-migrate.ts` was a one-time frontmatter migration to OKF v0.2 (body bytes preserved; `type`→`format`, `status`→`maturity`; descriptions, dates and tags derived from content or git). [docs/derived-frontmatter.md](../../docs/derived-frontmatter.md) lists values that were derived rather than authored and still wait for human review. The migration is not part of the build.
