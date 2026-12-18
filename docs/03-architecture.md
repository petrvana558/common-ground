# 03 — Proposed architecture and contracts

## Goals

Simple, auditable, low-cost and provider-portable. No runtime paid AI required. Stack suggestion: Next.js/TypeScript, PostgreSQL/Supabase, Railway, reviewed i18n resources, deterministic SQL and ECharts (or an accessible charting equivalent). Use pinned versions after checking compatibility. Local development with PostgreSQL/Supabase CLI or equivalent; no public services until explicitly approved.

```text
Browser → HTTPS web/API → identity boundary (email verification + eligibility)
                         → survey boundary (credential redemption + ballots)
                         → public read-only release boundary (approved aggregates)
Research admin → restricted admin service → study config / release workflow
Offline/restricted aggregator → eligible ballots → safe release staging → review → public snapshot
Optional future AI worker ← minimized, screened text export → separate AI artifacts (no ballot access)
```

Identity and ballot services should use separate DB roles, schemas or databases and separate secrets. MVP may use separate schemas in one PostgreSQL instance; acknowledge common infrastructure administrators can access both and time/metadata can correlate them. No email, user ID, source IP or auth session ID in ballot schema. Do not use authentication cookies on public results routes when unnecessary. Use a distinct survey origin or carefully scoped cookies before real launch. A future externally issued unlinkable token replaces MVP issuance; do not advertise the MVP as cryptographically anonymous. Document exact trust boundaries, proxies, TLS, backups and log flows in an ADR.

## Logical data model (proposed, not migration-ready)

| Boundary / table | Fields and invariants |
|---|---|
| identity.accounts | internal UUID, verified email (or managed auth reference), state, minimal timestamps. Unique verified account within provider. No answers. |
| identity.issuance | account ID + study version (unique pair), issuance state, expiry/recovery metadata. No answer or receipt ID. Avoid retaining token mapping where feasible; document linkage and recovery tradeoffs. |
| survey.studies | ID, slug, track, lifecycle, owner, dates |
| survey.instruments | version ID, study ID, content digest, immutable question schema, locale manifest, review status, published date |
| survey.questions/options | stable IDs, order/branch rule, type, option constraints, reviewed locale text (or equivalent versioned immutable JSON) |
| survey.redemptions | study version, digest of high-entropy scoped credential serial, used status; unique study version + digest; never store raw token |
| survey.ballots | random response ID, instrument version, track, optional coarse country/age if approved, locale, canonical payload commitment; minimal necessary time info; no identity key |
| survey.answers | response ID + question ID unique, typed scalar or multi-choice option IDs, explicit missing/skip; canonical validation against instrument |
| survey.status_events | response ID, event type (accepted/excluded/withdrawn etc.), rule/version, actor role, restricted timestamp/reason; append-only |
| survey.receipts | high-entropy secret digests for receipt/withdrawal, response association under restricted role; no identity keys; distinct receipt and withdrawal capability |
| release.snapshots | ID, instrument digest, track, cutoff, code revision, rule version, counts, status, manifest digest, review state |
| release.cells | snapshot + fixed dimension + question + option, safe counts and denominator; only allowed published cells accessible publicly |
| audit.events | event ID, action, actor role/ID (admin only), target, policy version, outcome, restricted timestamp; no raw answers/credentials |
| ai.* (later) | dataset manifest, sanitized text ref, run/model/prompt/config version, schema-validated output, review state; no write privileges to core |

Do not treat this as permission to collect optional fields. Define data types, key constraints, indexes, deletion policies, row level security and grants in reviewed migrations. Identity recovery and credential issuance should not silently permit a second accepted submission; prefer short-lived session with safe retry and reissue policy. For MVP a credential may be bound to the identity system; disclose operator linkability and avoid recording the mapping in answer storage. If separate DBs, issuance and redemption cannot be assumed atomic across them; define failure state machine and reconciliation. The survey redemption and ballot write MUST be one database transaction.

## Proposed API (versioned)

- GET /api/v1/studies → published study metadata; no live counts.
- GET /api/v1/studies/{id}/instrument?locale=... → immutable reviewed instrument, version, choices.
- POST identity endpoint /eligibility → auth verification, rate limiting, one credential per instrument; credential scoped, expiring, cryptographically random or signed using established library; no raw token logging.
- POST /api/v1/ballots → credential + instrument version + structured answers + idempotency key. Verify signature/expiry/audience/track if applicable, validate schema and window; transact redemption uniqueness, ballot/answers and receipt. Return receipt only to submitting client; duplicate returns safe conflict or same result for a properly authenticated idempotent retry, never another respondent's receipt.
- POST /api/v1/receipt/check → private capability; inclusion/status against specified release, rate limited, no secret in query string; never return answers.
- POST /api/v1/withdraw → private withdrawal capability; policy-aware status and deletion workflow; no arbitrary identity lookup in response store.
- GET /api/v1/releases/{id} and /cells → approved release only; fixed safe filters, public cache of aggregates only; JSON/CSV generated from same snapshot.
- Restricted admin routes for draft, review, publish instrument, close, snapshot, approve, publish/revoke release; explicit RBAC and MFA.

Use strict request schemas, size limits, same-origin/CSRF protection where applicable, prepared SQL, security headers, sanitized output, generic errors, no payload telemetry, and safe cache control. No dynamic SQL built from user filters. Avoid logging URL query parameters on sensitive routes. Define OpenAPI or equivalent contract at M1. Never accept identity keys or client-provided eligibility flags as authority.

## Deterministic aggregation / releases

Read from consistent transaction snapshot at a cutoff, compute using version-controlled SQL and tests, stage safe cells, cross-check totals and suppression invariants, record manifest, require reviewer approval, publish immutable version with aggregate payload digest. No public route computes queries from private ballots. Public JSON/CSV and chart values match exact approved snapshot. Release revisions carry predecessor ID, reason and timestamp; prevent leakage from old vs new snapshots where feasible. Offline rebuild uses controlled records, not public disclosure of ballots.

## Operations

Least-privilege roles (identity service, survey submitter via vetted RPC/transaction, aggregation read-only + staging write, release publisher, auditor, restricted migration owner). Separate dev/staging/prod; never copy live ballots to dev. Backups encrypted, restore tests, deletion lifecycle and rotation policy. Admin MFA, access reviews, monitored audit events, incident runbook, dependency scanning, CI and secret scanning. Monitor service health, request counts and latencies without opinion data. No session replay, advertising or third-party analytics on survey paths. Use local fonts/static assets. Document hosting regions, subprocessors, logs, backups and costs. Synthetic staging must clearly say DEMO.
