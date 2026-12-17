# Core — System-wide foundation

Canonical core principles (Phase 00 approved). [Architecture](../docs/architecture.md) defines layer boundaries and operating model; detailed protocols will be added as needed.

| ID | Principle | Meaning |
|---|---|---|
| CORE-01 | Content Creator First | Minimize creator effort; natural-language requests |
| CORE-02 | Multi-project by Design | Extend without rebuilding the system |
| CORE-03 | Skill-first | Reusable methods, not monolithic prompts |
| CORE-04 | Harness-driven | Right context, tools, constraints and permissions |
| CORE-05 | Feedback-driven | Learn from verified creator feedback |
| CORE-06 | Knowledge Reusability | Reference shared knowledge; avoid duplication |
| CORE-07 | Progressive Disclosure | Load only relevant context, never omit mandatory rules |
| CORE-08 | Project Isolation | Scope data, voice, assets and preferences |
| CORE-09 | Creative Freedom | Evaluate quality, not one mandatory formula |
| CORE-10 | Quality over Quantity | Prioritize useful output and reduced rework |
| CORE-11 | Evidence & Authenticity | No fabricated claims, stories, credentials or results |
| CORE-12 | App-optional | Agent-readable system independent of UI |

## Hard boundaries
Privacy, authorization, intellectual property, authenticity and domain safety cannot be overridden by preferences. Use tools appropriate to preservation constraints; if exact identity/text preservation cannot be assured, disclose limitation. No external publish/schedule without explicit authority and applicable review. Medical high-risk claims require authorized human clinical sign-off before publication; no patient assets without verified rights. A public repo is not a secure asset store.

## Operating modules
[Engine entrypoint](workflows/README.md) links harness, workflows, evaluation and learning. [Content operations](operations/content-operations.md) and [channel growth](operations/channel-growth.md) govern managed work. Document-driven baseline only; no multi-agent or CI requirement for ordinary content work.

## Knowledge governance
[Knowledge Standard](rules/knowledge-standard.md) defines types, status, scope, evidence, references and feedback maintenance.

## Role and skill governance
[Role Standard](rules/role-standard.md), [Role registry](roles/README.md), [Skill Standard](rules/skill-standard.md). Roles are responsibilities; no required agent count.

## Harness governance
[Context loading](harness/context-loading.md) defines mandatory and conditional reads; [Harness maintenance](harness/maintenance.md) governs evidence-based simplification. [Execution traces](harness/execution-trace.md) are conditional, not routine paperwork. Use canonical guidance; never invent evidence or bypass applicable gates. Updates to standards require appropriate approval. Historical proposals do not establish current authority.
