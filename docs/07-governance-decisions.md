# 07 — Governance, open decisions and references

## Governance design (proposal)

Publish operator identity, mission, funding and conflicts of interest; separate research design, operational administration and release approval. Require two-person approval for material instrument changes and public releases when real data exists; no single founder or funder should have unilateral authority to alter published results. Recruit independent survey methodology, privacy/security and ethics reviewers. Publish change log, methodology, correction policy, aggregate release schedule and disclosed limitations. Provide channel for reporting security issues, methodological errors and participant concerns. Maintain a transparent dispute and appeal process for exclusions (without publishing personal details). Funding must not buy influence on questions, results or visibility. No respondent data sales or ads. Decide legal entity, ownership and long-term stewardship before public launch; do not claim nonprofit status until established.

## Open decisions for owner and reviewers

| Decision | Proposed default / question |
|---|---|
| Name and domain | Check availability and trademark status before launch. |
| Operating entity | undecided; do not assume company or nonprofit; identify accountable controller before real data |
| Pilot geography | small low-risk Czech/English adult pilot after review; no global recruitment initially |
| Sampling | opt-in confirmed accounts first, research partner later; publish methods before collection |
| Questionnaire | draft in methodology doc; requires actual pilot and specialist review |
| Identity | account-level assurance only in MVP; evaluate external uniqueness credentials later |
| Privacy | exact retention, data processor agreements, lawful basis, withdrawal and incident obligations need review |
| Publication | candidate thresholds only; test small-cell and differencing risks; approve before real release |
| AI | disabled MVP; choose providers/budget only after text data review |
| External audit | find independent method/security/crypto reviewers; no claim of completed audit |
| Governance | choose independent review/approval structure and how charter amendments occur |

## Important distinctions

- A cryptographic receipt is not a proof of one human or a guarantee of anonymity.
- One account = at most one accepted ballot per instrument version is implementable; one human globally = one vote remains unsolved without coverage/trust assumptions.
- Independent review and external commitments increase accountability, not absolute trustlessness. Open code is not proof that the deployed code or data match.
- A large or verified opt-in sample is not a representative survey. Agreement may reflect recruitment, question wording or social desirability. Publish opposing evidence.
- No production model API is needed to implement this project.
- This repository is a technical and product proposal, not legal advice, certified research protocol, cryptographic proof, or security audit.

## References / starting points

Verified starting points (not endorsements or claims of compliance):

- AAPOR Disclosure Standards — https://aapor.org/standards-and-ethics/disclosure-standards/ — sampling and methodological disclosure, distinguishing probability and opt-in methods.
- IETF RFC 9576, Privacy Pass Architecture — https://www.rfc-editor.org/rfc/rfc9576.html — architecture and deployment-dependent unlinkability; does not establish unique humans.
- OWASP LLM Prompt Injection Prevention Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html — isolation and defense in depth against untrusted model input.

Additional background for later research and verification: Pol.is (https://pol.is/), World Values Survey (https://www.worldvaluessurvey.org/), deliberative AI/Habermas Machine (Science 2024, PubMed record https://pubmed.ncbi.nlm.nih.gov/39418380/), IETF RFC 9578 token issuance protocols. These are comparison/research leads, not proof this product will work. Review applicable privacy laws and accessibility standards with qualified specialists before launch.
