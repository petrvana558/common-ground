# Common Ground

**Different countries. Different cultures. Shared humanity.**

Status: product discovery / specification, 18 December 2026. No application, deployment, live respondents, or production security assurance exists yet. Common Ground is a working name; name and trademark clearance is pending.

## Why

The project began with a simple question: do people across borders broadly want to live a dignified, safe, free and reasonably secure life, and can their shared priorities be made visible without political or technological manipulation? This is a hypothesis, not a conclusion. The project must publish disagreement, uncertainty and evidence against the hypothesis just as faithfully as evidence for it.

Common Ground is a multilingual, privacy-first public research and deliberation platform. It is not a political party, campaign, election, social network, news feed, petition service or global government. It must not tell citizens what to believe. Its ambition is to make participants' shared priorities and real disagreements measurable, understandable and independently auditable. Eventually, institutions could voluntarily respond to public findings; no institutional uptake is assumed or guaranteed.

## Roadmap at a glance

1. A: Research — voluntary structured survey, transparent descriptive statistics, methodology and safe aggregate publication.
2. B: Dialogue — structured proposal and agreement/disagreement exercises, with minority viewpoints preserved; separate consent, methodology and moderation.
3. C: Institutional dialogue — publish common statements and responses from institutions, with no claims that responses are mandatory or that participants represent the electorate.

## Non-negotiables

- AI never writes or edits ballots, decides whether votes count, computes authoritative vote totals, chooses winners, or suppresses viewpoints.
- The complete core MVP runs without any LLM or paid AI API, including translations prepared as reviewed static resources. Development tools are optional.
- In MVP, a confirmed email account can submit once per study version. This is NOT one human = one vote. A future independently reviewed credential system may improve uniqueness, but even verified participants are not representative by default.
- Separate identity, responses, analytics and publication; minimize linkable metadata. Never claim perfect anonymity. Do not recruit in high-risk settings until privacy, legal and safety review approves.
- No advertising, sale of respondent data, political targeting, public individual answers, rankings of political actors or personalized persuasion.
- Published numbers are deterministic, versioned and reproducible from controlled data; public aggregate release must not expose people.
- No invented numbers, false claims of representativeness, or consensus engineered by the questionnaire or AI.

## Documentation / reading order

| File | Purpose |
|---|---|
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute and test safely |
| [docs/01-product.md](docs/01-product.md) | Scope, journeys, feature requirements and core principles |
| [docs/02-research-methodology.md](docs/02-research-methodology.md) | Survey design, sampling, counting and release rules |
| [docs/03-architecture.md](docs/03-architecture.md) | Proposed stack, data model, boundaries, API and operational design |
| [docs/04-integrity-security-privacy.md](docs/04-integrity-security-privacy.md) | Duplicate resistance, threat model, cryptographic audit, privacy controls |
| [docs/05-ai-governance.md](docs/05-ai-governance.md) | Optional AI pipeline, independent evaluation and publication rules |
| [docs/06-delivery-roadmap.md](docs/06-delivery-roadmap.md) | Milestones, tickets, acceptance tests and launch gates |
| [docs/07-governance-decisions.md](docs/07-governance-decisions.md) | Governance, open decisions, limitations and references |
| [Progress](docs/progress.md) | Current status and next milestone |

## Proposed technology

TypeScript / Next.js, PostgreSQL (Supabase-managed for development or self-hosted), Railway (candidate hosting), server-rendered charts via ECharts or equivalent, reviewed i18n JSON, SQL migrations and deterministic aggregation. Prefer a simple modular monolith with strict database roles and separate logical identity and response stores for MVP. No production service should be provisioned without explicit owner approval. Specific dependencies and versions should be selected, checked and pinned at implementation time.

## Current repository contents

This is an initial specification commit, not a working app. Start with `CONTRIBUTING.md` and the milestone plan. All example questionnaire wording, thresholds, models and architectures are proposed defaults requiring review before collection of real responses.

## Licensing

Original documentation is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribute Common Ground contributors, link to the license and indicate changes. The [MIT license](LICENSE) applies to software. Third-party sources retain their respective terms. No rights to participant data are granted.
