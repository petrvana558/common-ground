# 05 — AI governance and optional analysis

## Architectural rule

The product is useful with AI completely disabled. Structured question validation, eligibility, ballot redemption, acceptance/exclusion, weights, aggregation, suppression, snapshots, export and publication must remain deterministic. No AI credentials in core runtime. Keep development tools separate from production services. Any future provider integration requires independent review and approval.

## Optional later text pipeline

Only after free-text ethics/privacy review and explicit launch approval: collect optional free text with warning not to provide identifiable information; keep it in restricted store with retention plan. Export minimized screened text in a controlled environment; redact identifiers and check residual risks. If uncertain, do not transmit. Start with synthetic data or opt-in test material. Review processor terms, data location, retention, training opt-out and cost before enabling provider. Consider local model as alternative, but local execution does not solve all bias or security issues.

```text
Restricted text → deterministic screening + authorized review → approved dataset manifest
       → isolated provider adapters (optional, no tools, no core DB access)
       → schema validation → independent analysis artifacts
       → disagreement report + human review → explicitly labeled derived publication
```

Potential tasks: translation draft, semantic grouping, theme suggestions, extract common themes and dissenting themes, report draft, detect possible questionnaire wording bias. No moderation or ballot rejection based solely on model output. Never use AI to attribute political identity, predict beliefs, target messaging or fill missing answers. No fabricated participant quotations; never publish raw or identifiable participant text without a separate approved protocol. Models may interpret meanings differently across languages; preserve original meanings and include uncertainty and minority themes.

## Model independence / reproducibility

When resources permit, compare two or more independent model families, including an optional local/open-weight model. Same dataset, task rubric, versioned prompts and output schema; record model provider and exact available version, sampling parameters, token limits, date, run ID and dataset digest. Do not promise bit-for-bit reproducibility from non-deterministic external models. Store outputs and approvals with retention controls. Majority agreement is not truth; shared training biases can align models. Use human-coded multilingual samples, annotation guidelines, disagreement adjudication and review by language speakers. When models disagree materially, report disagreement or withhold the derived result rather than choose the desired answer. If only one model is affordable, label single-model exploratory analysis; do not claim independent validation. No AI consensus score in MVP.

## Prompt injection defenses

Participant text is untrusted data even if it looks like a system message. Use separate message roles and structured data, hard input length and output size bounds, no tools/network actions, no secrets, no privileged DB access, no model-generated SQL or code execution. Enforce output schema and allowlisted category IDs outside model; sanitize rendered text and reject unsafe/unexpected output. Do not assume prompt wording, delimiters or filters guarantee prevention. Test malicious and benign multilingual inputs, including instructions to change totals, fake role messages, encoded text and demands to expose other data. Model compromise must not have a path to core ballots or published canonical statistics. Worker can only write draft artifacts in its own schema. Review and approve before publication. Log run metadata, not sensitive input/output in general logs.

## Proposed artifact contract

`analysis_run`: dataset_id, task_id, prompt_version, model_id, parameters, run_at, status, code_commit, cost estimate, output_schema_version, output_hash. `theme_artifact`: theme_id, neutral label, explanation, support estimate if independently reproducible, dissent summary, uncertainty, reviewer decision. Do not report AI-derived support as structured vote count. Any theme frequency must state annotation method and denominator; if model-labeled, label as estimate and publish validation limitations. Publish aggregate-only findings above privacy thresholds. A report generator receives approved safe statistics and cannot change them; numbers inserted by deterministic template or verified against source snapshot before publishing.

## Test and release gates

- Core integration tests pass with no model keys, no network to providers and AI worker off.
- Compromised worker credentials cannot read or modify core ballots, status or release tables.
- Synthetic injection inputs cannot alter canonical statistics or trigger external side effects.
- Independent human annotation benchmark and reviewed evaluation plan before real model analysis; document precision/recall, disagreement and language coverage if appropriate.
- Consent, data processing and safety approval before any real text leaves restricted boundary.
- Spend caps and timeout/retry rules; failures disable optional artifacts without blocking survey or results.
