# 02 — Research methodology and result semantics

## Participation tracks

- OPEN / opt-in: optional future open participation, separately reported. MVP is an opt-in email-confirmed account sample. Confirmation means access to an email inbox, not unique human identity, nationality or representative sampling.
- VERIFIED: future independently reviewed uniqueness credentials with explicitly scoped coverage and assurance levels. Still opt-in unless recruited through a justified sampling frame. Do not pool these tracks by default or infer cross-provider uniqueness.
- RESEARCH: separately recruited sample with documented frame and method, independent research partner and analysis plan. Claim representativeness only if justified; model-based nonprobability estimates require explicit assumptions and validation.

Country is optional self-reported residence, not citizenship, origin or verified location. Never imply national representativeness. No inferred demographics, precise addresses or cross-tabulation by sensitive personal traits. Candidate age bands (18–29, 30–44, 45–59, 60+, prefer not to say) are optional and should be disabled in an initial pilot unless necessary; no exact birth dates.

## Candidate questionnaire v0 (draft only)

Target completion: 2–3 minutes. Use cognitive interviews, translation review and pilot before approving. Avoid priming participants with the hypothesis or results.

| Code | Wording (EN draft) | Type / choices |
|---|---|---|
| Q01 | How satisfied are you with your life overall at present? | 0–10 (not at all / completely), prefer not to answer |
| Q02 | How important are each of the following to the life you want to lead? | separate 5-point ordinal ratings from not at all important to extremely important: personal safety, safety of people close to you, stable income, personal freedom, health care, peace, education, time for relationships, meaningful activity; unsure / skip |
| Q03 | Which, if any, of these issues are most important to you over the next five years? | select up to three from randomized list: cost of living, housing, employment, safety, health, education, environment, time for family, political freedoms, conflict, other, none, unsure |
| Q04 | How safe do you feel in your day-to-day life at present? | 5-point scale, unsure, skip |
| Q05 | How optimistic or pessimistic are you about the next five years? | balanced 5-point scale, unsure, skip |
| Q06 | In which country or territory do you currently live? | optional predefined list plus other / prefer not to say; definitions documented |

Q02/Q03 are deliberately complementary: almost everyone may rate many desirable values highly, while a limited-choice exercise may reveal tradeoffs. Check response-order effects, ceilings, question equivalence and whether these concepts mean similar things across languages. Never combine unrelated constructs into a single score without validation. Treat national sacrifice, political beliefs, conflict preferences and free text as later topics requiring extra ethics and methodology review. Do not use questions like 'Don't you agree that ordinary people just want peace?'.

## Instrument lifecycle

DRAFT → REVIEWED → PUBLISHED → CLOSED → ARCHIVED. Version includes stable question/option IDs, exact source wording, locale versions, scale direction, randomization rules, branching, eligibility, track, release plan, timestamps and hash. Published instruments immutable; substantive correction requires a new version, not retroactive edits. In-flight sessions can submit only to their valid open version. Store option IDs, not translated labels; record the locale and reviewed version. Freeze scoring and planned exclusions before launch; publish amendments and analyze sensitivity rather than rewriting the past.

## Counting specification

Use integer counts and deterministic SQL (or equivalent tested code). Accepted set = all valid submissions within the predeclared study window and track minus withdrawals and rule-based exclusions as of snapshot cutoff. Each response belongs to exactly one track and instrument version. Exclusion is a logged status event, not deletion or mutation of ballot values; privacy deletion is a separate workflow. Report submitted, included, excluded and withdrawn counts where disclosure-safe. Do not exclude based on opinion or model output.

For question q and safe segment s, let N be the number of included eligible respondents shown q, V the number with a valid substantive answer (excluding skip/prefer-not-to-answer/unsure if specified as non-substantive), C(option) the number selecting that option. Primary % = 100*C/V when V>0, with N, V and missing/unsure counts also shown. Preserve unsure as its own response category; disclose exact denominator convention; optionally show distribution of all responses over N separately. For multiple choice, count distinct respondents per option; totals can exceed 100%. For scale questions show distributions, and median if appropriate; do not imply interval properties of ordinal scales. Round only on display (e.g. one decimal). Never calculate country averages by simply averaging percentages. Global opt-in aggregate reflects respondent composition, not the world population; show composition and avoid a world-level inference.

Example synthetic fixture: 100 included respondents eligible for Q; 80 substantive, 10 unsure, 10 skipped; 60 select option A → 75.0% of substantive responses, 60.0% of eligible respondents. UI must disclose denominators. If no substantive answers or cells fail privacy rules display unavailable, not zero. Publish sample size, period, locale, recruitment, questionnaire version, exclusion and weighting methods. No conventional margin of sampling error for self-selected opt-in data. For future probability samples, consult a survey statistician regarding weighting, design effects, confidence intervals and nonresponse.

## Safe publication

Predeclare release dimensions, fixed reporting periods and cell suppression policy. Initial proposal: publish overall results only if at least 100 valid participants, country breakdowns only if at least 100 included participants and at least 30 substantive responses per displayed question, and suppress rare option counts (candidate minimum 10) and complementary cells if inference is possible. These are conservative starting defaults, not anonymity guarantees; approve via privacy review and test differencing across releases and tables. Do not expose suppressed counts through API, downloads, totals, tooltips or cached data. No arbitrary filters or row-level exports. Don't publish live counts or expose low-count pilot results. Use immutable, approved snapshots with coordinated replacement/withdrawal policy and disclose revisions. Consider privacy-preserving statistical releases with experts before broad segmentation.

## Evaluation and quality

Report response and completion patterns, translation issues, recruitment channels, coverage gaps, suspicious participation separately and sensitivity to documented exclusion decisions. If participation comes overwhelmingly from a single recruitment source, disclose rather than hide it. Collect only safe channel-level metadata where consented. Independent review before public claims. Avoid cherry-picking metrics and treating a difference as evidence of superiority. Use AAPOR disclosure standards as methodological guidance, not a claim of certification.
