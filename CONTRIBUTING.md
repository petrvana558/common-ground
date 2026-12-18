# Contributing to Common Ground

The project is at the specification stage. Start with the [roadmap](docs/06-delivery-roadmap.md) and [threat model](docs/04-integrity-security-privacy.md). Reviews of the survey wording, Czech and English translations, accessibility and privacy assumptions are welcome.

## First implementation milestone

Propose a local design for the identity and survey boundaries, transaction recovery and database roles. Explain trade-offs and provide reproducible tests. Use only synthetic fixtures. Label the interface DEMO and keep all external services disabled by default.

## Review checklist

- Explain the change and reference a roadmap item. Keep changes small.
- For counting changes, show a fixture with explicit denominators, skipped answers and expected output.
- For submission changes, test concurrent retries, rollback and separation of identity from answers.
- Check that the demo works without model access. Never delegate eligibility, counting or exclusions to a model.
- Document the checks performed, open questions and limitations. Update the threat model if a trust boundary changes.
- Keep secrets, participant records, production logs and identifying screenshots out of issues and commits.

A working demo does not authorize real data collection. See the roadmap for the independent review and launch requirements.
