# Mandatory quality gates
Approved baseline DEC-005. Apply relevant gates; mark N/A with reason if recording. PASS only for actually checked requirements; REFINE for correctable defect; BLOCKED for failed/unverifiable mandatory item. No creative score offsets a mandatory failure.
| Gate | Evidence required |
|---|---|
| Accuracy | verified material facts, dates, claims and qualifications; current evidence where needed |
| Authenticity | no fabricated stories, testimonials, credentials, analytics or real-looking synthetic clinical evidence |
| Privacy & rights | authorized assets/data, no restricted material in public Git; consent and scope where relevant |
| Scope | requested locks, original/revised comparison, no unauthorized changes |
| Format | actual artifact type, dimensions, spelling/exact text, required components as applicable |
| Authorization | required clinical/human reviews and separate publication authority when taking action |
Medical: read [shared safeguards](../../shared/knowledge/medical/source-guidelines.md) and medical-research; high-risk claims require authorized clinician sign-off before publication. AI review is not sign-off. Check current jurisdiction/platform legal requirements when relevant; no legal clearance implied.
Draft may be useful while human approval pending, but label pending and do not move to approved/published. No external posting merely because creator likes a draft. Gate failures cannot be hidden to shorten response.

## Evidence-based verification (HE-02, DEC-009)
Choose the verification method before claiming a result. Inspect the actual artifact or source; a prompt, intended output, model confidence or fluent answer is not evidence of compliance.

| Requirement | Observable verification |
|---|---|
| Exact locked text / local revision | Compare original and revised locked spans; report any difference |
| Image dimensions / format | Inspect actual file metadata or measured output |
| Preserved image text / face / region | Compare source and actual output; use a suitable precision method and disclose unverifiable fidelity |
| Medical or material factual claim | Claim-to-source comparison, currency/applicability and required human approval status |
| Brand fit / creative quality | Relevant approved examples, specific observed characteristics and creator feedback when available |
| Publication | Actual authorized platform result; draft, approval or intended action is not publication |

Distinguish objective checks, qualitative self-review, independent review and authorized human approval. PASS is limited to what was actually checked; if a mandatory item cannot be verified, mark BLOCKED rather than assuming success. Pending creator or clinical approval remains pending. Use [execution trace](../harness/execution-trace.md) for applicable trace triggers. Do not add burdensome verification unrelated to the task.
