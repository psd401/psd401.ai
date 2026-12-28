---
type: Workflow
title: Publishing content to psd401.ai
description: The scaffold, write, build-indexes, validate, draft-to-publish loop for adding or editing concepts, including content:new options, the draft status gate, the stale-index failure, house style and no-rewrite rules, and the media and named-person constraints.
tags: [publishing, content, workflow, okf, authoring]
openwiki:
  roles: [workflow]
  change_kinds: [content, authoring, scaffold]
  source_paths: [scripts/content-new.ts, scripts/okf-build.ts, scripts/content-validate.ts, .claude/skills/psd401-publish/SKILL.md, .claude/skills/psd401-publish/ship.md, docs/CONTENT.md, AGENTS.md]
  symbols: [DIR_FOR_TYPE, SCHEMAS, OKF_TYPES]
  test_paths: [scripts/content-validate.ts]
  invariants:
    - New content is created with status draft; removing it is the act of publishing.
    - Frontmatter is scaffolded, never hand-written.
    - Run okf:build after adding or removing a concept or content:validate fails on stale indexes.
    - Do not rewrite the body of existing bylined content unless asked.
  validation_commands: ['bun run okf:build', 'bun run content:validate']
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:13.397Z
sources:
  - id: openwiki-source-9b8c8bfd6aa79e52a2b13bd4
    resource: repo://.claude/skills/psd401-publish/SKILL.md
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-f235d856bed1fd44853c5195
    resource: repo://.prettierignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-33b9ed94303cf2cb71a1857b
    resource: repo://docs/image-shoot-list.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-2bfb5420d038980fe162a368
    resource: repo://scripts/content-new.ts
  - id: openwiki-source-99968ca2db041c219bc34b7d
    resource: repo://scripts/content-validate.ts
  - id: openwiki-source-1e5d3eed97a6af672bdaec5b
    resource: repo://scripts/okf-build.ts
  - id: openwiki-source-fe454b23bd7f2018909ae3cd
    resource: repo://src/app/feed.xml/route.ts
  - id: openwiki-source-b723e5f90c9ba28e47bcd24e
    resource: repo://src/app/llms.txt/route.ts
  - id: openwiki-source-d80d8d03b9143a8012a80fbd
    resource: repo://src/app/sitemap.xml/route.ts
  - id: openwiki-source-3a49c79940b701764a16f17a
    resource: repo://src/app/software/%5Bslug%5D/page.tsx
  - id: openwiki-source-2c188291b0b118c3d2b66806
    resource: repo://src/app/writing/%5Bslug%5D/page.tsx
  - id: openwiki-source-0b899f0e2c33ef00be4aa492
    resource: repo://src/lib/all-content.ts
  - id: openwiki-source-4c4ce3729a4d0e09e1daef16
    resource: repo://src/lib/content.ts
  - id: openwiki-source-bfd547ed68ec1a9c959f822f
    resource: repo://src/lib/okf.ts
  - id: openwiki-source-aab4f9e8078b5047428942b8
    resource: repo://src/lib/schemas.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:13.397Z" }
---

# Publishing content

Use this page when adding or editing anything under `src/content/`. The data model and validator are in [the content bundle](../architecture/content-bundle.md); the contract for agents is [AGENTS.md](../../AGENTS.md); the field reference for authors is [docs/CONTENT.md](../../docs/CONTENT.md). Repository-local agent skills in `.claude/skills/psd401-publish/` hold step-by-step playbooks (`post.md`, `presentation.md`, `ship.md`); `SKILL.md` there is the general publish loop.

```mermaid
flowchart LR
  A["content:new scaffold, status draft"] --> B["write body, fill TODOs"]
  B --> C["remove status draft to publish"]
  C --> D["okf:build refreshes index.md and log.md"]
  D --> E["content:validate"]
  E --> F["type-check, lint, build"]
  F --> G["PR, CI, merge"]
```

*Drafts are scaffolded, then published by deleting `status: draft`. Validation fails if the indexes were not rebuilt after the file set changed.*

## The ordered commands

Run these in this order. Nothing in the repository runs them for you on save.

```bash
bun run content:new -- --type post --title "..."   # 1. scaffold (status: draft)
# 2. write the body, replace the TODO description, fill every TODO
# 3. publish: delete the `status: draft` line
bun run okf:build                                   # 4. rewrite the reserved index files
bun run content:validate                            # 5. must pass; CI runs it too
```

Before a PR, also run `bun run type-check && bun run lint && bun run build`, and check for leftover placeholders with `grep -n 'TODO\|status: draft' src/content/<dir>/<slug>.md`. `ship.md` in the skill folder covers branch, PR, CI wait and the live check.

## Step 1: scaffold with `content:new`

`scripts/content-new.ts` is the only supported way to create a concept file.

- Options: `--type` and `--title` are required. `--slug` defaults to a slugified title (lowercase, apostrophes dropped, at most 72 characters). `--author`, `--category`, `--maturity`, `--date` (defaults to today in UTC), `--tags`, `--description`, `--force`, and the type-specific flags `--presenters`, `--audience`, `--format`, `--tools`, `--provider`, `--source` and `--stack`.
- `--category` is required for `use-case` and `--maturity` is required for `software`; the script exits without writing if either is missing.
- For `use-case`, `resource` is the category URL-encoded followed by the slug, so the category must be chosen before the file is named. Pick the slug before publishing; a file name is the page's permanent URL.
- The frontmatter is built as an object, checked against `SCHEMAS[type]` before anything is written, and serialised with js-yaml. A schema failure is printed as a field-level error and no file is created. If the file already exists the script refuses unless `--force` is passed.
- Every new file carries `status: draft`. The `description` default is `TODO: one sentence describing …`, and the body is a TODO checklist. The schema accepts both placeholders, so `content:validate` does not reject them; the grep in the command list above is the only check.

`content:new` does not write provenance fields. If an agent drafted the text, add `generated` yourself; add `verified` only for a person who has read it (see [Provenance](#provenance-and-trust)).

## Step 2: write, and fill the description

Write the body and replace the `TODO` description. The description becomes the page's meta description, its search snippet, its RSS entry and its `llms.txt` line, so it should be one real sentence. `content:validate` only warns when a description runs past 300 characters; search engines truncate it near 160.

Cross-link with bundle-absolute markdown paths such as `/guidance/data-security-ai-guidance.md`. Link targets are checked at validation time (see [What the validator checks](#what-the-validator-checks)).

## Step 3: publish by removing `status: draft`

Deleting the `status: draft` line is the publish decision. `status` is an OKF lifecycle field with three values, `draft`, `stable` and `deprecated`; the schema defaults a missing value to `stable`, so removing the line is enough. No command flips it for you.

### What draft means in the running site

Draft concepts are still loaded and routable. The shared loader does not filter on status, so `/writing/<slug>` and the other detail routes resolve for a draft. What draft changes:

- **Machine surfaces.** `indexable()` in `src/lib/all-content.ts` drops drafts, and the sitemap, `llms.txt`, `llms-full.txt` and the feed all read through it. Drafts are not listed. See [machine-readable surfaces](../architecture/machine-readable-surfaces.md).
- **Robots meta.** Only the software detail page sets `robots: { index: false, follow: true }` for a draft. Its comment says drafts carry copy written from the product name alone. Other detail pages do not set `noindex` for drafts, so do not rely on draft status alone to keep a writing, guidance or use-case page out of search if its URL is already known.
- **Index listing.** `okf:build` marks a draft in the directory index with `*(draft)*`, and the root index tells agents that a draft is a placeholder, not a claim.

## Step 4: build the indexes, then validate

`bun run okf:build` (`scripts/okf-build.ts`) regenerates three kinds of reserved file from the concept files: `src/content/<dir>/index.md` for each non-empty directory, the bundle root `src/content/index.md`, and `src/content/log.md`, which is built from the git history of `src/content`. These files are reserved by OKF and are never concepts. Do not edit them by hand.

`bun run content:validate` (`scripts/content-validate.ts`) is the gate. Pass 3 of the validator compares each directory's `index.md` with the concept files in that directory and reports a stale index when a slug is missing from it or a listed slug no longer has a file. It also reports a missing directory index or root index. **Validation fails on stale indexes**, and the error tells you to run `bun run okf:build`.

Two edges to know:

- The freshness check compares slugs only. Changing a title, description or `draft` status does not fail validation, but the directory index still shows the old text. Run `okf:build` after every edit that touches frontmatter, not only after adding or removing a file.
- `okf:build` skips a directory with no concepts, so a directory that has been emptied has no index to compare and the validator reports it as missing.

## What the validator checks

Errors fail the run and CI:

- OKF conformance: frontmatter must exist and parse, `type` must be non-empty and known, and `type` must match the directory.
- Schema violations against `SCHEMAS` in `src/lib/schemas.ts`, reported by field path.
- Duplicate slugs within one directory.
- A bundle-absolute `.md` link that does not resolve to a file, and a site path that is neither a known concept route, a section route nor a file under `public/`.
- A frontmatter `image` or `thumbnail`, or a body image, that does not exist under `public/`.
- A stale or missing directory index, or a missing root index.
- A non-reserved `.md` file sitting at the bundle root.

Warnings do not fail the run: `status: draft`, a concept past its `stale_after` date, and an overlong description. A clean run with drafts still exits zero, so a green validator is not evidence that a piece is ready to publish.

CI runs `bun run content:validate` as the first validation step on pull requests to `main` (`.github/workflows/ci.yml`). It runs after checkout, Node and Bun setup and dependency install, and before the Field Notes self-test, type-check, lint, build and redirect audits, so a validator failure fails the build. The organisation's reusable PSD CI, called from `.github/workflows/psd-ci.yml` on pull requests, reruns the validator inside its `test-command` (`bun run content:validate && bun run field-notes:selftest`).

## Rules that cause failures

- **Slugs and categories are permanent.** A file name is its public URL. Use-case category strings are URL-encoded into the path; reuse an existing value from the [docs/CONTENT.md](../../docs/CONTENT.md) list rather than tidying it.
- **`resource` is the URL.** The sitemap, search, JSON-LD and related content read it, so keep it in step with the file name and, for use cases, the `category`. The validator does not check that these agree.
- **Use `format` and `maturity`, not `type` and `status`,** for genre and tool maturity. `type` and `status` are reserved by OKF.
- **Do not hand-edit** the generated `index.md` or `log.md`, and do not put non-reserved `.md` files in the bundle root.
- **Prettier never touches the bundle.** `.prettierignore` excludes `src/content/`, so the pre-commit `lint-staged` hook does not reflow authored text. Formatting that is run over `docs/` does not apply here.

## Provenance and trust

Mark agent-drafted work with `generated: { by, at }`, using an actor such as `claude-code/opus-5`. Add a `verified` entry only for a person who actually reviewed the text, using `by: human:<id>`. The `human:` prefix is what marks a concept as human-reviewed; the trust tier is derived by consumers and is never stored. The actor pattern and trust derivation are defined in `src/lib/okf.ts`, and the schema enforces the actor shape.

## Gotcha: the `protocol` type

`content:new` accepts every value in `OKF_TYPES`, but `scripts/content-new.ts` has no `protocol` case. Its generated frontmatter therefore lacks the required `label`, and the script's own schema check rejects it before writing. Author Open Adaptive District files by copying an existing one ([OAD page](../architecture/open-adaptive-district.md)). The publish skill's type table still lists `protocol`; treat that as stale for scaffolding.

## House style for new writing

The house style in [AGENTS.md](../../AGENTS.md) applies to new writing and to site chrome. It does not apply retroactively to existing bylined bodies (see the next section). The rules for text you write now:

- **Voice.** First person plural, past tense, specific. "We" is the district; "you" is another district reading the piece. Never "users".
- **Headings.** Sentence case. Mono labels are the only uppercase.
- **No emoji** in copy, headings or icons.
- **Avoid-list.** Do not use empower, unlock, leverage, journey, revolutionise, game-changing, seamless, robust, cutting-edge, insights or solutions.
- **Calls to action name the thing.** "Get the code", "Read the playbook"; never "Learn more" or "Click here".
- **Numbers.** Real numbers or none. Counts come from `getCounts()`, and a figure that is only illustrative must say so.
- **Failures.** Publish what did not work; "what flopped" is a first-class category.

Nothing in `content:validate` checks these rules. They are review criteria, not gates.

## Media and named people

These constraints apply to any new image, or any new text about a named person, in a concept.

- **Generated placeholders are the current default.** [The image shoot list](../../docs/image-shoot-list.md) records that every image on the site is generated and is a placeholder for real Peninsula photography. Generated classroom scenes with students are accepted for that placeholder role. Do not caption a generated image as a specific named person, and do not name any student in the text, alt text or caption of a concept.
- **No generated portrait for a named byline.** Staff bylines are real people; attaching a synthetic face to a real person's name is not allowed. The site does not render author avatars, so no portrait is needed.
- **Real student photography needs signed releases.** The shoot list's own rule for students is to commission real photography with signed releases or to frame students so they are not identifiable. Any real-photo request that shows a student needs that release before it is used.
- **Art direction bans** still apply to new media: no robots, glowing brains, circuit boards, blue particle networks, humanoid AI figures, or rendered text in images. Generated images must be checked for stray text before they are accepted.
- **Frontmatter images must exist.** An `image` or `thumbnail` path must be present under `public/`, or validation fails. A post without an image is valid and falls back to a holding frame.

## Editing existing content

**Do not rewrite the body of an existing markdown file** unless you are asked to. Much of `src/content/` is bylined by named staff or summarises someone else's research. Fixing a typo is fine; restyling another person's prose to the house voice is not. When you edit an existing concept, change only the frontmatter or the sentence you were asked about, then run `okf:build` and `content:validate`.

Frontmatter changes still count. Removing `status: draft` or editing a `description` changes what the site and the indexes show, so the index rebuild is required even when the body is untouched.

## Change navigation

- Changing scaffold output: `scripts/content-new.ts`. Keep it in step with `src/lib/schemas.ts`, or the script's own schema check fails before writing.
- Changing what counts as valid: `scripts/content-validate.ts` and [the content bundle](../architecture/content-bundle.md).
- Changing the reserved index output: `scripts/okf-build.ts`.
- Changing what drafts exclude: `indexable()` in `src/lib/all-content.ts` and the per-page `robots` metadata. See [machine-readable surfaces](../architecture/machine-readable-surfaces.md) and [site UI](../architecture/site-ui.md).
- Shipping: branch, checks, PR, wait for CI, merge, confirm the page is live (`.claude/skills/psd401-publish/ship.md`). CI details are in [CI and deploy](../operations/ci-and-deploy.md).
- Expensive and conditional: `bun run build` is only needed for final pre-PR confirmation or route changes. The repository has no unit-test runner, so `content:validate` is the focused check; see [validation and audits](../testing/validation-and-audits.md) and the [quickstart](../quickstart.md).
