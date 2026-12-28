---
type: Integration
title: Field Notes newsletter (double opt-in on DynamoDB and SES)
description: How the Field Notes subscriber flow works (sign-up, confirm, unsubscribe, issue sending), its driver split between pure core logic and AWS or in-memory drivers, the token and sid link design, bot checks, privacy properties, env vars, IAM and the self-test that proves it.
tags: [newsletter, aws, dynamodb, ses, privacy, double-opt-in]
openwiki:
  roles: [integration, domain]
  change_kinds: [consent-flow, aws, email, api]
  source_paths: [src/lib/field-notes/core.ts, src/lib/field-notes/aws.ts, src/lib/field-notes/memory.ts, src/lib/field-notes/send.ts, src/lib/field-notes/issue.ts, src/lib/field-notes/email.ts, src/lib/subscribe.ts, src/lib/newsletter.ts, src/app/api/subscribe/route.ts, src/app/api/field-notes/confirm/route.ts, src/app/api/field-notes/unsubscribe/route.ts, src/components/FieldNotesAction.tsx, src/components/ds/forms.tsx, src/app/writing/page.tsx, scripts/field-notes-send.ts, scripts/field-notes-selftest.ts, infra/field-notes.yaml, docs/field-notes.md, amplify.yml]
  symbols: [subscribe, confirm, unsubscribe, sendIssue, buildMessage, unsubscribeTargets, SubscriberStore, ConfirmationMailer, IssueStore, IssueMailer, DynamoStore, SesMailer, MemoryStore, LogMailer, isSubscribeConfigured, loadIssue, SID_INDEX]
  test_paths: [scripts/field-notes-selftest.ts]
  invariants:
    - An email address never appears in a URL; links carry a random sid and tokens in the URL fragment.
    - Confirmation tokens are stored only as SHA-256 hashes.
    - Sign-up responses are identical for new, pending and confirmed addresses.
    - Confirmation requires a POST from a button, never a GET on the emailed link.
    - Unsubscribing deletes the record; no former-subscriber list is kept.
    - Re-running an issue send never double-sends; a failed send is retried on the next run.
  validation_commands: ['bun run field-notes:selftest']
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:13.397Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-7eb3baf3e9deaac32df9d548
    resource: repo://amplify.yml
  - id: openwiki-source-366c232eea347a5e87be9160
    resource: repo://docs/field-notes.md
  - id: openwiki-source-e2e44936ee949dd4510dd758
    resource: repo://infra/field-notes.yaml
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-e2af09e97f4d33122a635149
    resource: repo://scripts/field-notes-selftest.ts
  - id: openwiki-source-0cb4486e618e3343746c13d5
    resource: repo://scripts/field-notes-send.ts
  - id: openwiki-source-6156ffe7814893f6e091676c
    resource: repo://src/app/api/field-notes/confirm/route.ts
  - id: openwiki-source-0d157e1cd210b700879aed85
    resource: repo://src/app/api/field-notes/unsubscribe/route.ts
  - id: openwiki-source-97f8c9fd681651ca42c40e53
    resource: repo://src/app/api/subscribe/route.ts
  - id: openwiki-source-b98abe08b68c6d7a12121e99
    resource: repo://src/app/writing/page.tsx
  - id: openwiki-source-4dfdd839bcd2009efd377512
    resource: repo://src/components/ds/forms.tsx
  - id: openwiki-source-5d848e05dc8287c5f0fda068
    resource: repo://src/components/FieldNotesAction.tsx
  - id: openwiki-source-e93665888b1fddeb21cfc3e0
    resource: repo://src/lib/field-notes/aws.ts
  - id: openwiki-source-ef87832c5420552bc5c79f09
    resource: repo://src/lib/field-notes/core.ts
  - id: openwiki-source-2d683ee68642ba37d1e8285f
    resource: repo://src/lib/field-notes/issue.ts
  - id: openwiki-source-bbfb168408d767aec3cf7dd8
    resource: repo://src/lib/field-notes/memory.ts
  - id: openwiki-source-ae728e391228e054db1dd870
    resource: repo://src/lib/field-notes/send.ts
  - id: openwiki-source-37b0997d2c1c96176a21cfc7
    resource: repo://src/lib/newsletter.ts
  - id: openwiki-source-e3fdcf900fa6f7a1bbaada46
    resource: repo://src/lib/subscribe.ts
  - id: openwiki-source-594bbe8266b7b5dc1dacb434
    resource: repo://src/lib/trust-pages.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:13.397Z" }
---

# Field Notes newsletter

Field Notes is the sign-up form on `/writing`. Subscribers live in DynamoDB and mail goes through SES in the district's own AWS account; no mailing-list vendor is involved. The operator runbook (AWS setup, env vars, sending commands, SES suppression) is [docs/field-notes.md](../../docs/field-notes.md); this page explains the code, its state model and its invariants. The public name and tagline are in `src/lib/newsletter.ts`, where the name is flagged as unconfirmed. Internal identifiers such as `FIELD_NOTES_*` and the `/field-notes/*` routes are separate from the public name, so renaming the newsletter is a one-line edit while the internal names stay put.

## Layering

| Layer | File | Role |
| --- | --- | --- |
| Pure flow | `src/lib/field-notes/core.ts` | `subscribe`, `confirm`, `unsubscribe`; depends only on injected `SubscriberStore` and `ConfirmationMailer` (no AWS, no Next.js) |
| Wiring | `src/lib/subscribe.ts` | Server-only. Picks the driver from `FIELD_NOTES_DRIVER` and exposes `addSubscriber`, `confirmSubscription`, `removeSubscription`, `isSubscribeConfigured` |
| Drivers | `field-notes/aws.ts` (`DynamoStore` also implements `IssueStore`; `SesMailer`), `field-notes/memory.ts` (`MemoryStore`, `LogMailer`) | Production and local-dev implementations |
| Issue sending | `field-notes/send.ts`, `issue.ts`, `email.ts`, `scripts/field-notes-send.ts` | Render and send an issue to confirmed subscribers |
| HTTP | `src/app/api/subscribe`, `api/field-notes/confirm`, `api/field-notes/unsubscribe` | Validation (zod), bot signals, 503 when unconfigured |
| UI | `SubscribeForm` (`src/components/ds/forms.tsx`) rendered in `src/app/writing/page.tsx`; `FieldNotesAction` (`src/components/FieldNotesAction.tsx`) on `/field-notes/confirm` and `/field-notes/unsubscribe` | The browser reads the link fragment and posts to the API |
| Infra | `infra/field-notes.yaml` | CloudFormation: the subscriber table, with a `bySid` index and TTL, plus site and sender managed policies |

Driver selection (`driver()` in `subscribe.ts`): `aws` is the default and needs `FIELD_NOTES_TABLE` and `FIELD_NOTES_FROM`; the region comes from `FIELD_NOTES_REGION` and defaults to `us-west-2`. `memory` is for `bun run dev` only and is refused when `NODE_ENV=production`. An unknown driver name is also refused. When sign-up is not connected, `isSubscribeConfigured()` returns false, the `/writing` form is not rendered, and the three API routes answer 503.

Deployment gap: on Amplify, the `FIELD_NOTES_*` variables must be written into `.env.production` during the build, because console variables are not visible to server code at runtime (see [CI and deploy](../operations/ci-and-deploy.md)). The checked-in `amplify.yml` has no such step, so the sign-up routes can answer 503 in production even when the console variables are set. Check docs/field-notes.md step 5 if that happens.

## Subscriber state

A subscriber is one DynamoDB item (or one `MemoryStore` entry) keyed by the lowercased, trimmed address. Its `status` is either `pending` or `confirmed`. "Removed" is not a stored status: the record is deleted, so a removed subscriber has no item at all.

```mermaid
stateDiagram-v2
  [*] --> pending: new address, confirmation sent
  pending --> pending: sign-up again after 10 min, new token
  pending --> confirmed: valid token before expiresAt
  pending --> removed: expiresAt passes (TTL) or unsubscribe
  confirmed --> removed: unsubscribe with unsubKey
  confirmed --> confirmed: sign-up again, nothing sent
  removed --> [*]
```

Transitions, as implemented in `core.ts` and the drivers:

- **New address → pending.** `subscribe` stores a `pending` record with the SHA-256 of a fresh confirmation token, an `expiresAt` 7 days ahead (`CONFIRM_WINDOW_DAYS`), and a `lastSentAt`, then emails the link.
- **Pending → pending (resend).** A repeat sign-up is throttled for 10 minutes (`RESEND_THROTTLE_MINUTES`) and sends nothing inside that window. After it, a new token replaces the old hash, so the previous link stops working. The `sid` and `unsubKey` are kept, so the subscriber's identity does not change between resends.
- **Pending → confirmed.** `confirm` accepts a valid, unexpired token. `markConfirmed` succeeds only while the status is still `pending`, and it removes `confirmHash`, `expiresAt` and `lastSentAt`, so a confirmed record does not expire.
- **Pending → removed.** A pending record is deleted by DynamoDB TTL after `expiresAt`. `confirm` also rejects an expired link on its own, so a late click cannot confirm before the deletion happens. `unsubscribe` does not check the status, so it can also delete a pending record when given its key.
- **Confirmed → confirmed (sign-up again).** Returns `already_confirmed` and sends nothing. The caller must not reveal this.
- **Confirmed → removed.** `unsubscribe` with the correct `unsubKey` deletes the record. Confirmed records never expire.

Only confirmed records are ever sent an issue (see [Sending an issue](#sending-an-issue)), so a pending address never receives anything except its one confirmation email and its own resends.

## Sign-up through confirmation

```mermaid
sequenceDiagram
  participant P as Person
  participant W as Writing form
  participant A as api subscribe route
  participant C as core subscribe
  participant S as Store (DynamoDB or memory)
  participant M as Mailer (SES or log)
  participant L as Field Notes confirm page
  participant V as api field-notes confirm route
  P->>W: enters address
  W->>A: POST email, company (honeypot), elapsed ms
  alt honeypot filled or under 1500 ms
    A-->>W: 200 ok, nothing stored or sent
  else
    A->>C: addSubscriber
    C->>S: getByEmail
    C->>S: put pending record with token hash and expiresAt
    C->>M: confirmation link in fragment
    A-->>W: 200 ok, same for every outcome
  end
  P->>L: opens emailed link
  L->>L: read fragment, then replace URL with bare path
  P->>L: presses confirm button
  L->>V: POST id and token
  V->>S: getBySid
  V->>S: markConfirmed while still pending
  V-->>L: outcome confirmed
```

Confirm and unsubscribe are explicit POSTs from a button. The emailed link alone changes nothing: mail security scanners fetch every link in an email, and a link that confirmed on open would subscribe people who never clicked.

## Link and token design

- **Identifier (`sid`).** A random 32-byte value, base64url encoded (43 characters), created at first sign-up and kept across resends. Links identify a subscriber by `sid`, and the `sid` is the GSI key (see [Storage](#storage-dynamodb-and-ses)). An email address never appears in a link.
- **Confirmation token.** A new random 43-character token for each confirmation email. Only its SHA-256 hex digest is stored, in `confirmHash`. Confirmation hashes the presented token and compares it with `timingSafeEqual`.
- **Unsubscribe key (`unsubKey`).** A random 43-character value created at first sign-up and kept for life. It is stored as given, not hashed, and checked with a constant-time comparison. It is the only credential that removes a record.
- **Link shape.** The confirmation link is `<site>/field-notes/confirm#id=<sid>&t=<token>`. The unsubscribe page link is `<site>/field-notes/unsubscribe#id=<sid>&k=<unsubKey>`. Fragments are never sent to a server, so they stay out of access logs, Referer headers and analytics.
- **Fragment handling.** `FieldNotesAction` reads the fragment, replaces the URL with the bare path before anything else can read it, and holds the values in memory until the person presses the button.
- **One-click exception.** The RFC 8058 `List-Unsubscribe` URL is `<site>/api/field-notes/unsubscribe?id=<sid>&k=<unsubKey>`. Mail clients POST to it, so the unsubscribe key does reach server logs for that endpoint. The address is still absent.
- **Format gate.** `TOKEN_PATTERN` (`^[A-Za-z0-9_-]{43}$`) is checked on every `sid`, token and key before any lookup. Anything else returns `invalid`.

## Bot checks

The sign-up form (`SubscribeForm`) sends a `company` field that real people never fill, which acts as a honeypot, and an `elapsed` value in milliseconds since the form mounted. `/api/subscribe` treats a filled `company` or `elapsed` under `MIN_HUMAN_MS` (1500) as a bot. It answers `200 {ok: true}` and does nothing else, so a bot learns nothing. Malformed requests get a plain error: 415 for a non-JSON body, and 400 for an invalid address. The double opt-in is the real control. A bot that passes these checks can cause at most one confirmation email to an address that did not click it.

## Behaviour in `core.ts`

- **`subscribe`** lowercases and trims the address. A confirmed address returns `already_confirmed`. A pending record emailed within the throttle window returns `throttled`. Otherwise it stores the new pending record first, then calls the mailer. If the mailer throws, it restores the previous state: it removes a new record, or puts the old record back. This keeps the throttle from locking someone out of a retry for an email that never went out.
- **`confirm`** checks the format, looks up the record by `sid`, and returns `confirmed` for an already-confirmed record (idempotent). It returns `expired` when `expiresAt` has passed and `invalid` for a missing record or a hash mismatch. If `markConfirmed` loses a race with another click on the same link, it re-reads the record and reports `confirmed` if the other click won.
- **`unsubscribe`** looks up the record by `sid`. An unknown `sid` reports `removed`, so a second click is not an error. A wrong key reports `invalid`. A correct key deletes the record.
- **Responses.** `addSubscriber` returns `{ ok: true }` for `sent`, `already_confirmed` and `throttled` alike, so the form cannot be used to find out who is on the list. The only different response is 502 on a provider failure in the send path. That response does not depend on membership in the code, but whether a provider can reveal membership through it depends on how the provider treats particular addresses.

## Storage: DynamoDB and SES

`infra/field-notes.yaml` defines the table and the policies. Names below are as they appear in that file; this page does not describe what is deployed in any AWS account.

- **Table.** The logical resource is `SubscribersTable`. Its name defaults to the `TableName` parameter, `psd401-ai-field-notes`, and `FIELD_NOTES_TABLE` should match it. The partition key is `email`. The table has `DeletionPolicy: Retain` and `UpdateReplacePolicy: Retain`, because subscribers cannot be recreated. TTL uses `expiresAt`, and point-in-time recovery and SSE are enabled.
- **Index.** The global secondary index is `bySid`, keyed on `sid` with `ALL` projection. The YAML comment says it must match `SID_INDEX` in `aws.ts`, which is the constant `'bySid'`.
- **`DynamoStore` operations.** `getByEmail` is a consistent `GetItem`. `getBySid` is a `Query` on `bySid`, which is eventually consistent; the code relies on confirm clicks arriving seconds after the write. `put` writes the whole record. `markConfirmed` is an `UpdateItem` conditioned on `status = pending`, which sets `confirmed`, sets `confirmedAt`, and removes `confirmHash`, `expiresAt` and `lastSentAt`. `remove` is a `DeleteItem`.
- **Issue operations.** `listConfirmed` is a paged, strongly consistent `Scan` filtered to `status = confirmed`. Only the sender policy grants `Scan`. `markIssueSent` adds the issue id to the `issuesSent` set and sets `lastIssueAt`, conditioned on `attribute_exists(email) AND status = confirmed`.
- **Policies.** The site policy grants `GetItem`, `PutItem`, `UpdateItem`, `DeleteItem` and `Query` on the table and index, plus `ses:SendEmail` on the sending identity. It does not grant `Scan`. The sender policy grants `Scan` and `UpdateItem` on the table, `ses:SendEmail`, and `ses:GetAccount`. Credentials come from the default AWS provider chain. No keys are stored in the app.
- **`SesMailer`.** `sendConfirmation` sends the rendered confirmation email from `email.ts`. `sendIssue` sends a message with its custom headers, retrying up to four times with exponential backoff when SES reports `TooManyRequestsException` or `ThrottlingException`. `maxSendRate` reads `SendQuota.MaxSendRate` from `GetAccount`, defaulting to 1 per second.

## Memory driver and local development

`MemoryStore` implements both `SubscriberStore` and `IssueStore` with a `Map` keyed by email. It clones records on read and write so callers cannot mutate stored state. Its semantics match `DynamoStore`: `markConfirmed` only moves `pending` records, and `markIssueSent` only touches `confirmed` ones. The store is kept on `globalThis` so a Next.js dev reload does not orphan a link that was already printed. `LogMailer` prints each confirmation link to the server log instead of sending it. `FIELD_NOTES_DRIVER=memory` is refused in a production build, where the routes answer 503.

## Sending an issue

An issue is a markdown file with a `subject` in its frontmatter and an optional `id`. `loadIssue` (`issue.ts`) requires a non-empty subject, takes `id` from the frontmatter or the file name, and requires it to match `^[a-z0-9][a-z0-9-]{0,63}$`. The id is what the sender uses to remember who already has the issue, so it must not change between runs of the same issue. The body is rendered with `remark`, `remark-gfm` and `remark-html` using default options; the source comment says sanitising stays on, because an issue is HTML going into many inboxes.

`sendIssue` (`send.ts`) runs the loop:

1. Iterate `store.listConfirmed()`. Skip any record whose status is not `confirmed`, even if the store returned it.
2. Skip any subscriber whose `issuesSent` already contains the issue id. These are counted as `alreadySent`.
3. Build that recipient's own message with `buildMessage`. It includes their unsubscribe page link in the body and two headers: `List-Unsubscribe` with the one-click URL, and `List-Unsubscribe-Post: List-Unsubscribe=One-Click`. Mail clients use these headers to show their own unsubscribe button.
4. Send. A failure is recorded in `failed` with its error name and message, is not marked, and does not stop the run. The next run retries it.
5. After a successful send, call `markIssueSent`. If the record has been deleted in the meantime, the bookkeeping does not recreate it, and the run counts the case as `unsubscribedDuringRun`.

Two options shape the run. `minIntervalMs` spaces sends to the SES account rate. `dryRun` counts eligible recipients and sends and records nothing.

The CLI `scripts/field-notes-send.ts` exposes four modes, in this order:

1. `--preview <file>` renders one copy to HTML with no AWS access. It uses a sid and key that are deliberately not token-shaped, so the link cannot unsubscribe anyone.
2. `--dry-run` counts eligible recipients. It sends nothing and records nothing.
3. `--test <address>` sends one copy with a `[TEST]` subject prefix and no `List-Unsubscribe` headers, since there is no real unsubscribe target. It records nothing.
4. No flag sends to every eligible confirmed subscriber. The script prints the subject and the recipient count and refuses to continue unless stdin is an interactive terminal and the operator types that exact count. It then reads `GetAccount` for the rate and runs the loop.

Only the last mode emails subscribers. `AGENTS.md` says "Never run a real send unprompted" and points to `docs/field-notes.md` for the AWS setup. That runbook says that the dry-run, test and real modes need `FIELD_NOTES_TABLE`, `FIELD_NOTES_FROM` and AWS credentials for an identity with the sender policy; only preview works without AWS. Preview, dry-run and test sends record nothing, although a test send still emails one address.

Guarantees, all covered by the self-test: only confirmed subscribers are sent an issue; each copy carries its recipient's own links; a re-run skips recipients already recorded; a failed send is retried by the next run; and an unsubscribe that happens mid-run is not undone by the bookkeeping. Bounces and complaints are not handled in code. The operator enables SES account-level suppression for `BOUNCE` and `COMPLAINT` (docs/field-notes.md), and suppressed addresses remain in the table but are not delivered to.

## Unsubscribing

Unsubscribing deletes the record outright. Nothing is kept about former subscribers, so there is no suppression list in this code. Two paths reach the same `unsubscribe` function: the `/field-notes/unsubscribe` page posts a JSON body with `id` and `key`, and the one-click endpoint takes `id` and `k` from the query string. The one-click endpoint accepts a request only when its form body contains `List-Unsubscribe=One-Click`. Any other body gets 400. Both paths are idempotent: a second click reports `removed`.

## Validation and tests

`bun run field-notes:selftest` runs `scripts/field-notes-selftest.ts`. It uses the in-memory store and a controllable clock, so it needs no AWS account. The three parts are:

- **Core flow** against `core.ts`, with a mailer that can be made to fail. It covers the throttle, token replacement, rollback on mailer failure, expiry, idempotent confirmation, unsubscribe, and the rule that the confirmation link contains no address.
- **Route handlers** imported from the real `/api/subscribe`, `/api/field-notes/confirm` and `/api/field-notes/unsubscribe` modules, with `FIELD_NOTES_DRIVER=memory`. It covers the honeypot, the time trap, 415 and 400 responses, identical sign-up responses, and the RFC 8058 body check.
- **Issue sending** with the in-memory store. It covers subject and id validation, HTML sanitising, confirmed-only delivery, per-recipient headers, safe re-runs, failures and retries, mid-send unsubscribes, dry runs, and rate spacing. It ends by posting an issue's own `List-Unsubscribe` URL to the real route.

The script exits non-zero on the first failed assertion. `.github/workflows/ci.yml` runs it as a named step after `bun run content:validate` and before type-check, lint and build. `.github/workflows/psd-ci.yml` is a separate pull-request workflow. It calls the org reusable PSD CI pinned to commit `a594985` (v1.29.2), with `node-version: '24'`, `typecheck-command: bun run type-check`, and a `test-command` of `bun run content:validate && bun run field-notes:selftest`. The repository has no `test` script, so those two scripts are the tests that the reusable runs.

In `package.json`, `field-notes:selftest` and `field-notes:send` are the only Field Notes scripts. The `validate` script (lint, format check and content validation) does not include the self-test, so running `bun run validate` locally does not prove the consent flow; run `bun run field-notes:selftest` as well.

The self-test does not cover `aws.ts`, the IAM policies, or the Amplify environment. Those need a manual check in a real account, following docs/field-notes.md step 6: sign up, confirm from the email, look for the item with `status = confirmed`, unsubscribe, and confirm the item is gone.

## Change navigation

- **Flow or privacy change.** Edit `core.ts`, then update the self-test. If the data collected changes, update the privacy text in `src/lib/trust-pages.ts`, which describes the driver and the data stored (see [machine-readable surfaces](../architecture/machine-readable-surfaces.md#change-navigation) and [trust pages](../architecture/trust-pages.md)).
- **New storage or mail provider.** Implement `SubscriberStore` and `ConfirmationMailer`, and `IssueStore` and `IssueMailer` for sending. Wire them into `deps()` in `subscribe.ts`, and keep the `sid` lookup and the conditional writes behaviourally identical to `DynamoStore`.
- **Index or table rename.** Change `infra/field-notes.yaml` and `SID_INDEX` in `aws.ts` together, and set `FIELD_NOTES_TABLE` to match.
- **Newsletter rename.** Change `NEWSLETTER` in `src/lib/newsletter.ts`. Internal identifiers stay as they are, and the unsubscribe links in already-sent issues depend on the `/field-notes/*` routes.
- **Validation.** Run `bun run field-notes:selftest`. It is fast, uses no AWS, and runs in CI. For AWS changes, run the manual check above. For the wider verification surface, see [validation and audits](../testing/validation-and-audits.md). For the CI and Amplify setup, see [CI and deploy](../operations/ci-and-deploy.md).

For the site-wide data-collection story, see [architecture overview](../architecture/overview.md).
