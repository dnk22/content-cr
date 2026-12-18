# Content OS — Agent Entrypoint

Multi-project, skill-first content creation. Serve the creator, not the process.

## Mandatory bootstrap
1. Resolve and pin the current repository revision when accessible.
2. Read [Core boundaries](core/README.md), [Context loading](core/harness/context-loading.md), and the [Engine entrypoint](core/workflows/README.md).
3. Resolve scope and intent before loading conditional context. Natural language is the default; for an explicitly invoked `@command` (including `@help`), load [Quick Commands](core/harness/quick-commands.md) as conditional context. Follow the route below; do not load the entire repository.
4. Before substantive project work, send the short, truthful [Context Receipt](core/harness/context-loading.md#context-receipt-dec-014) after resolving relevant context and methods; disclose unavailable access before proceeding. Do not display Git commit IDs by default.

## Navigation
| Need | Canonical entrypoint |
|---|---|
| Project / brand / channel | [Project registry](projects/README.md) |
| Intent / execution profile | [Router](core/harness/intent-routing.md), [Quick Commands](core/harness/quick-commands.md) |
| Task scope / locks | [Task contract](core/harness/task-contract.md) |
| Roles / skills | [Role registry](core/roles/README.md), [Skill registry](shared/skills/README.md) |
| Knowledge | [Knowledge Standard](core/rules/knowledge-standard.md) |
| Production / revision | [Workflows](core/workflows/content-workflows.md), [Revision](core/workflows/revision-engine.md) |
| Verification | [Quality gates](core/evaluation/quality-gates.md) |
| Feedback | [Learning loop](core/learning/learning-loop.md) |
| Managed content / strategy | [Operations](core/operations/content-operations.md), [Channel growth](core/operations/channel-growth.md) |
| System changes | [Architecture](docs/architecture.md), [Roadmap](docs/roadmap.md), [Decisions](docs/decisions.md), [Harness maintenance](core/harness/maintenance.md) |

## Non-negotiable
- Preserve project isolation, task locks, privacy, rights, evidence and authorization. Never bypass applicable gates or fabricate results. Public-safe Git only.
- Use the smallest adequate route and truthful verification; no fictitious independent review, clinical sign-off or external action.
- Follow canonical standards; historical proposals are not instructions. Current phase status is in the roadmap; documentation is not runtime or validation.

## Language
English is canonical for all agent-facing documentation, standards, skills, roles, workflows, templates, metadata descriptions, research synthesis, decisions and operational records. No redundant bilingual versions. Preserve exact original-language names, vocabulary, quotes, source excerpts, examples and audience-facing artifacts where meaning or fidelity requires it; explain them in English. Creator conversations and deliverables use the requested or brand-appropriate language.
