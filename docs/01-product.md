# 01 — Product requirements

## Purpose and hypothesis

Many people may share fundamental life priorities across language, culture, nationality and political differences. Common Ground tests this proposition rather than assuming it. The product should help people understand overlap and difference, including when a result contradicts the founder's intuition. Primary success is credible, safe and useful evidence, not traffic or agreement with a preferred view.

## Principles / draft charter

1. Equal human dignity. Within an unweighted participant result, each eligible accepted response has equal weight; a separate research estimate may use disclosed sampling weights.
2. Protect people before maximizing participation. Collect the minimum needed; identify limits on confidentiality before consent.
3. Never associate publicly identifiable people with opinions. Internally minimize the ability to link them; do not misrepresent technical limits.
4. Original accepted response content cannot be silently edited by an AI or administrator. Corrections, withdrawals and exclusions follow logged rules.
5. Every calculation, instrument version, exclusion rule and release methodology is reviewable.
6. Minority views and genuine disagreement must be preserved, subject to privacy thresholds; lack of publishable data is not evidence of absence.
7. Declare sample type, recruitment, denominators, missingness, uncertainty and limitations.
8. No sale of personal data, advertising, profiling, manipulation or paid amplification of a viewpoint.
9. No funder, political party, government or founder may dictate results.
10. Open research methods and code where safe; never open respondent-level data by default. Governance changes must be traceable.

## Personas and journeys

**Participant (MVP, adults only):** lands on localized site, reads purpose and limitations, chooses language, sees exact eligibility and privacy notice; confirms email through separate identity service, receives a single-study eligibility credential; answers structured questions with optional skips; reviews before submitting; receives a private high-entropy receipt and withdrawal capability according to published policy. No public profile. Sees published results only after submission or through a separate results page, to reduce priming. No obligation to answer.

**Reader:** visits methodology/results without login; chooses study and predefined safe segment; sees counts, denominators, missing answers, sample type and time window. Downloads approved aggregates and release manifest. Sees uncertainty and differences, not a simplistic global consensus score.

**Research administrator:** drafts questionnaire, translations, methodology, predefined exclusion/release rules and recruitment plan; requests independent review; publishes immutable instrument version; runs preview using synthetic data; closes collection; initiates snapshot and review; publishes only approved release. No arbitrary edits to answers or totals.

**Auditor:** sees code, instrument version, release manifest and non-sensitive audit events. Authorized independent auditors can reproduce counts in a controlled environment with strict access and confidentiality agreements, not by downloading private records.

## MVP features

| ID | Requirement | Acceptance summary |
|---|---|---|
| P01 | Public landing / About / Methods / Privacy | CZ+EN, accessible, clear sample and privacy caveats |
| P02 | Versioned survey | Immutable published version, close date, response choices and optional skip |
| P03 | Low-friction participation | confirmed email account, rate limits, anti-bot controls, clear limitation |
| P04 | Atomic submission | at most one accepted ballot per credential; retry-safe; no partial answers |
| P05 | Receipt + withdrawal | secret receipt; inclusion check after release; withdrawal handling documented |
| P06 | Deterministic results | no AI; audited numerator/denominator and snapshot metadata |
| P07 | Results dashboard | charts plus accessible table; only predefined safe aggregates |
| P08 | Research admin | RBAC, MFA, draft/review/publish/close, append-only audit events |
| P09 | Export & integrity | aggregate JSON/CSV + versioned manifest + digest and external timestamp plan |
| P10 | Privacy and accessibility | no tracking, low data collection, WCAG 2.2 AA target, mobile support |

## Non-goals / later

No social feed, followers, direct messages, open comments, real-time live vote counts, custom demographic drilldowns, global country rankings, composite indices, political recommendations, targeted campaigns, biometric identity or blockchain in MVP. Free text and AI are optional later stages. No government IDs in MVP. No real-time polling that can guide coordinated manipulation. No minors. No promise of legally binding votes.

## Later dialogue

Separate study type: present proposals in randomized order, allow Agree/Disagree/Unsure/Skip; measure cross-group support only when safe and methodologically justified. No author popularity, likes, follower counts or public profiles. Independent moderators apply viewpoint-neutral safety rules, with reason codes and appeal path. AI may suggest clusters only; people review the output. Avoid national stereotypes and never publish small group membership. Institutional responses, if introduced, are attributable public documents with links, dates and status; institutions choose whether to respond.

## UX and design defaults

Neutral modern visual language, readable typography, restrained color palette (no partisan palettes or flags as primary identifiers), dark and light accessible modes later. Mobile-first questionnaire, progress indicator, keyboard navigation, screen-reader labels, no preselected answers. Language selector independent of country. Plain wording, no country auto-detection via IP. Public dashboard shows methodology next to chart, accessible tables, 'not enough data' rather than zero. Clearly mark all example values DEMO / synthetic.
