# 06 — Delivery roadmap and acceptance gates

No deadlines or estimates have been approved. Prioritize testable milestones over ambitious launch dates. Do not start real collection because a demo works.

| Milestone | Outcome | Dependencies / gate |
|---|---|---|
| M0 Discovery | charter, threat model, ADRs, reviewed local scaffolding and synthetic instrument | owner review of plan; no paid services |
| M1 Synthetic vertical slice | instrument, mock verified accounts, one credential, atomic ballots, receipt, aggregate, DEMO UI | automated tests and role checks |
| M2 Controlled pre-pilot | admin workflow, reviewed locales, abuse controls, withdrawal, safe release + integrity manifests, ops/incident docs | methodology, privacy, security and legal review; no real collection until sign-off |
| M3 Low-risk adult pilot | consented small opt-in pilot; feedback and independent verification | approved region and recruitment plan, real email and protection vendor review; no public small-cell release |
| M4 Public research release | independently reviewed methods and safe aggregate results | approved release thresholds, privacy tests, external audit and manifest |
| M5 Optional text AI | isolated, evaluated multilingual analysis | separate consent/processor/privacy approval, budget, benchmark |
| M6 Stronger uniqueness | reviewed credential pilot, assurance tiers | independent crypto/identity review; never advertise global uniqueness |
| M7 Dialogue and institutions | structured deliberation and voluntary institutional responses | separate moderation, ethical and research design review |

## Initial backlog

| ID | Task | Acceptance criteria |
|---|---|---|
| CG-001 | Scaffold project and local DB | documented local start, strict types, lint, test, CI, no external keys |
| CG-002 | Instrument contract | stable IDs, schema validation, immutable published version, fixture locales |
| CG-003 | Auth boundary and mock issuance | scoped credential, unique account/version, role isolation, expiry/recovery plan |
| CG-004 | Submission transaction | atomic redeem+ballot+answers+receipt; duplicate and rollback tests |
| CG-005 | Deterministic counting | fixture tests for missing, skips, multi-select, rounding, closed version and tracks |
| CG-006 | Public UI | mobile-first localized demo; accessible tables/charts; no live counts or priming |
| CG-007 | Snapshot/release pipeline | reviewed manifest, safe cells, no raw export, consistent API/downloads |
| CG-008 | Receipt and withdrawal | capability checks, no ballot details, withdrawal and deletion policy tests |
| CG-009 | Admin/RBAC | draft/review/publish/close, MFA plan, denied access tests, logged actions |
| CG-010 | Anti-abuse | configurable throttles, no automatic opinion exclusions, anomaly review and logs |
| CG-011 | Privacy and security | threat model, log inspection, backup restore, deletion propagation, dependency scans |
| CG-012 | Research method review | nonleading bilingual questionnaire, pilot protocol, disclosure template |
| CG-013 | Integrity proof | canonical aggregate digest, external anchor design, independent verification plan |
| CG-014 | Deployment runbook | staging isolation, no secrets in repo, rollback, incident drill, spend estimates |
| CG-015 | Optional AI design | provider adapters, synthetic eval and isolation; no activation in initial MVP |

## Required acceptance tests

1. 50 concurrent requests with same credential → exactly one accepted ballot; no orphan redemption or answers. Distinct valid credentials → distinct ballots. Replay after expiry or close is rejected safely.
2. Simulate DB fault mid-transaction → neither redemption nor partial ballot persisted. Retry after committed response loss follows documented idempotency/recovery policy.
3. Invalid option ID, instrument version, duplicate option, unauthorized track, oversized payload, missing required consent or malformed credential rejected server-side.
4. Identity role cannot query ballots; public role cannot query identity, raw answers, receipts or drafts; AI role cannot access or mutate core; direct client bypass tests. Admin cannot silently edit ballot values.
5. Fixed dataset expected counts match SQL and export; verify denominators, no answer, multi-choice, exclusions, withdrawals, zero cases and duplicate resistance. Turn off AI entirely and compare exact results.
6. Suppression cannot be bypassed via API query manipulation, downloads, totals, tooltips, historical revisions, caching or differencing. Low counts display unavailable, not zero.
7. Release hash verifies; altered aggregate file fails verification. External anchoring later detects after-commit alteration, not pre-commit fraud. Fixture reconciliation and reviewer approval tested.
8. Receipt secret not logged or exposed in URL; invalid receipt yields generic response; receipt never reveals individual choices. Withdrawal capability separate and tested; restore does not resurrect deleted records per approved policy.
9. Inspect app, auth, proxy, email, error and telemetry logs for ballot, token, email in wrong boundary, and accidental tracking. Check CSP, CSRF, XSS, SQL injection, rate limits and secrets scanning.
10. Translation review and keyboard/screen-reader usability; neutral questionnaire, no preselected answers, no results during survey; accessibility testing beyond automated scan.
11. Synthetic staging explicitly labeled; no test responses in production aggregates. Unauthorized deployment or API spending not needed for test completion.

## Go/no-go checklist for first real participant

Approved purpose, jurisdiction, adult eligibility, safety analysis, consent and withdrawal; reviewed questionnaire and translations; research/statistics adviser; privacy/data processing review including retention and hosting; penetration test and fixes, role tests, abuse and accessibility checks; operational owner and incident plan; independent publication reviewer; approved budget; documented limitations visible to participant. If unresolved, remain in synthetic demo. Do not recruit in repressive or high-risk contexts simply because web access is technically possible.

## Success measures

Track research credibility (disclosures complete, independent reproduction), security (duplicate/replay tests, unresolved incidents), privacy (retention/deletion verified, no disclosure incidents), accessibility (completion and language coverage), sample quality (coverage, recruitment imbalance, item nonresponse) and public usefulness (researcher feedback, documented citations). Do not optimize outrage, session time, number of votes for a preferred view, or agreement itself. Establish numerical targets after baseline pilot. No guarantee that findings change policy.
