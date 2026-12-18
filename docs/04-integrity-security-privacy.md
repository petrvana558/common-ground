# 04 — Integrity, security and privacy

## Security objectives and limits

Prevent replay and concurrent duplicate submissions; make unauthorized change detectable; separate identity from answers; protect participants from disclosure and retaliation; maintain availability; honestly document residual risk. No system can guarantee unique human participation globally without a trust/identity assumption. Even perfect uniqueness does not fix coercion, organized recruitment or sampling bias. No deployment can guarantee anonymity against every network operator, state, compromised device or colluding administrator.

## Threat model and controls

| Threat | Proposed controls | Residual risk |
|---|---|---|
| Repeated ballot with same credential | DB unique constraint on study/version + credential digest; validate and consume inside ballot transaction; concurrency tests | stolen credentials, different accounts |
| Many emails / bots | email confirmation, conservative rate limits, CAPTCHA or accessible equivalent, anomaly review, quotas on issuance | accounts can be bought or automated, false positives; not person verification |
| Organized campaign of real people | separate track, documented recruitment, anomaly reporting, delayed results, no claims of national inference | coordinated authentic participation cannot simply be excluded |
| Coerced participation / receipt disclosure | no public ballot proof of choices, private inclusion receipt only, safe exit, no political identity collection | coercion cannot be eliminated; participant device may be monitored |
| Insider modifies/deletes data | restricted DB roles, status events, external digest publication, dual approval, restore drills, independent reproduction | privileged operator can tamper before commitment or collude |
| Operator inserts fake ballots | issuer separation and independent controls, reconcile issuance/redemption counts, independent observer | MVP operator has substantial power; cryptographic commitment alone does not prove eligibility |
| Linking identity and responses | separate stores/roles/origins, no cross-reference, no tracking, minimize timestamp detail/logs | issuer, host, timing, browser and network can still correlate |
| Small-cell reidentification | fixed releases, suppression and complementary suppression, differencing tests, no arbitrary filters | auxiliary information; thresholds not proof of anonymity |
| Free text exposes people | exclude free text from MVP; later consent, screening, controlled access and no raw publication | automated redaction imperfect |
| AI prompt injection / fabricated conclusions | no AI core, isolation and schema validation, human review | models may still produce biased output |
| XSS/SQLi/CSRF, API abuse | secure defaults, validation, parameterized SQL, escaping, role boundaries, test and dependency scan | evolving attacks; independent penetration test before launch |
| Denial of service / cost attack | rate limits, quotas, resource limits, caching aggregates, kill switches, spend alerts | outages, risk of blocking legitimate participants |
| State demands or high-risk jurisdictions | legal and threat assessment, data minimization, do not recruit without clearance, clear safety notices | legal compulsion, device/network surveillance |

## MVP anti-duplicate protocol (account level)

1. Identity service verifies control of an email inbox (local fake email provider in dev). Clearly tell people what verification does and does not mean.
2. Enforce unique issuance record per verified account and instrument version. Issue cryptographically random high-entropy single-study credential with scope, expiry and integrity protection. Select standard libraries; never log tokens. Recovery must revoke any outstanding credential where possible, or reject unsafe reissue if status cannot be established. Document loss/recovery tradeoffs.
3. Survey service validates credential and question payload. Inside one DB transaction, attempt unique redemption insert, write ballot, answers, accepted status and receipt capability. If any step fails roll back all writes. Never perform check-then-insert outside transaction. Two concurrent requests for the same credential must produce exactly one committed ballot.
4. Return a private receipt; repeated attempts do not create new ballots. Support bounded idempotent retry without leaking receipts to other users. A failed network response after commit requires a defined recovery mechanism or clear status path, not extra issuance.
5. Report confirmed account sample and anti-abuse limits; do not describe it as verified unique people. Apply predefined abuse rules; review ambiguous anomalies and avoid excluding solely because participants share network, opinions or country.

Email normalization must not merge distinct legitimate inboxes (provider-specific alias rules differ). Do not use device fingerprinting or persistent IP identifiers by default. IP-based throttling may affect NAT/shared networks and must not be a sole exclusion criterion. If used, transient data retention and accessibility alternatives require approval. Turnstile is a candidate, not required: assess third-party exposure, accessibility and availability; use local stub for dev. Email provider must never receive answers.

## Future privacy-preserving uniqueness

Separate attestation/identity provider, token issuer and survey origin. Candidate standards: Privacy Pass RFC 9576 architecture and compatible issuance protocols (e.g. RFC 9578). An identity provider establishes uniqueness in its jurisdiction/coverage and enforces issuance policy; issuer produces unlinkable scoped token using an audited protocol; survey origin validates and rejects repeated redemption. No custom blind-signature implementation. Do not equate cryptographic token uniqueness with person uniqueness. Bank identity and state eID can exclude populations and expose participation, and identities can overlap across providers/countries. Define assurance levels, issuer trust, collusion and timing threats, duplicate coverage, accessibility, revocation/recovery, coercion, provider independence and legal basis. Never require government IDs in high-risk contexts without specialist review. No biometrics by default. Commission independent cryptography review and privacy impact assessment before real use.

## Tamper evidence and reproducibility

M0/M1: restrict ballot updates; accept/exclude/withdraw via separate append-only status events; canonical serialization with explicit encoding/version; use standard SHA-256; commit to approved aggregate payload + manifest and code revision. A digest alone proves only that bytes match, not that data were collected fairly. Avoid hashing low-entropy answer vectors alone; such hashes can be brute-forced.

M2 candidate: create per-ballot commitment with high-entropy independent secret salt (domain-separated hash of canonical ballot, instrument ID, random secret). Build a deterministic Merkle tree over commitments with specified order, leaf/internal domain separation and odd-node rule using reviewed implementation. Freeze root per snapshot; sign and publish root/manifest to external independently controlled timestamped location. Keep mapping, salts, paths and raw records private. Private capability can verify inclusion without revealing answers; assess receipt coercion and linkage risk. Do not publish raw leaf lists, identity, raw ballots, salts, or fine-grained timing. Independent auditor reconciles accepted set, status policy, count and root. External publication detects changes after commitment; does not detect fabricated or omitted inputs before commitment. Corrections/withdrawals create new documented snapshots, not silent rewrites. A privacy deletion may remove underlying personal data; do not promise permanent recoverability. Before implementing commitments, assess whether they can be retained safely after deletion; never put personal data on public blockchain.

## Privacy and deletion

Data inventory: identity contact/verification metadata; short-lived issuance records; structured opinions and optional coarse residence; receipt/withdrawal digests; admin audit events; approved aggregate outputs. Each requires purpose, access, retention, lawful processing assessment, processor/hosting review and deletion plan. No production collection until privacy/legal review (including potentially sensitive opinions and applicable jurisdiction rules). Adults only at pilot. No assumption that pseudonymous data is anonymous or automatically outside privacy law. Notices must explain operator/linkability risks, processors, withdrawal policy, potential inability to retract already anonymous aggregate publications, contact and incident handling. Do not give a blanket confidentiality guarantee.

Proposed defaults for review: verification/abuse telemetry only as long as needed for stated purpose (candidate 7–30 days), identity issuance records through study close + reconciliation period (candidate 30 days), restricted raw ballots for a defined research window (candidate 90 days after final release), encrypted backups with bounded expiry (candidate 30 days). These are not approved retention requirements; verify operational feasibility, data subject rights, audit needs and local law before launch. Avoid storing exact IP addresses where feasible; minimize app/proxy/vendor logs and disable analytics. Withdrawal before release excludes future snapshots and initiates required deletion; later withdrawal handled under disclosed policy. Maintain non-identifying audit evidence without retaining prohibited personal data. Plan deletion propagation to caches, backups, logs, embeddings and AI processors; prevent restore from resurrecting withdrawn data. Do not store identifying data in Git.

## Incident handling

Design a kill switch for new submissions, a way to suspend publication without altering ballots, role/secret rotation, contact channels, evidence preservation with least access, notification decision process with legal counsel, independent review and transparent public correction where safe. Never announce impacted individuals or leak opinions. Document response ownership and tabletop exercise before live collection.
