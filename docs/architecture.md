# Content OS — Foundation Architecture

Status: APPROVED — Phase 00, 2026-12-17. This is a foundation specification, not evidence that a runtime or detailed skills have been implemented or validated.

## 1. Objective
Help creators receive outputs that match their intent on the first attempt: appropriate voice, vocabulary, visual taste, communication goals, and channel strategy. Reduce revision cycles and repeated errors while preserving creativity and authenticity. Support multiple projects through agents reading the documentation, even without an application.

## 2. Boundaries
| Layer | Ownership | Examples |
|---|---|---|
| Core | System-wide mechanisms, boundaries, and contracts | Harness, roles, context/routing, loops, evaluation, governance |
| Shared | Reusable capabilities and knowledge | Skills, domain knowledge, templates, tool guidance |
| Projects | Project-specific characteristics, assets, research, strategy, and feedback | Project, brand, channel, golden examples, content bank, custom skills |
| Apps (optional) | Interfaces that consume the other layers | Workspace, studio, calendar, analytics |

Dependency direction: projects consume Core and Shared; Shared does not depend on project data; Core does not depend on a specific project. Reference common skills and supply context rather than copying them into projects. Do not embed brand names, voice, or assets in shared skills. Cross-project reuse requires clear authorization and scope.

## 3. Scope and context
System → Project → Brand → Channel → Current Task. Shared is an on-demand library, not an overriding preference layer. A project may contain several brands, and each brand may have several channels. Resolve project, brand, and channel where relevant. For brand-independent tasks, load only general context; do not guess scope when doing so creates material risk.

Progressive disclosure: small bootstrap → project/brand/channel profile → relevant skills, knowledge, rules, examples → task evidence and asset references. Do not load the entire repository. Canonical authority: maintain one authoritative document per standard and link from others. Explicit task instructions may override scoped preferences, but not hard constraints. Resolve material conflicts or missing context with a focused question or disclosed assumption; never mix projects.

## 4. Operating architecture
- Harness: working environment, context loading, task contract, tool selection, rights, resources, and persistent knowledge.
- Skills: reusable professional methods; a Role Profile describes responsibility, not agent count.
- Execution Loop: understand request → produce artifact → review against criteria → refine → deliver. Bound iterations by task and stop on success, budget, or stall. Do not claim a gate passed when it did not.
- Graph: route by intent; use chains for dependencies, fan-out/join for independent work, and cycles for review/refinement. Prefer a single agent; use multiple agents only when beneficial and supported. No graph runtime is required yet.
- Learning Loop: feedback → root-cause analysis → candidate lesson → scope resolution → knowledge update when supported and authorized → recheck. Distinguish fixing the current artifact from long-term improvement.

The task contract is minimal internal working context: scope, intent/objective, output, angle/format, constraints, inputs, and acceptance. Do not require the creator to complete a form when details can be inferred. Select deterministic, constraint-based, reference-based, independent, or expert review according to risk; subjective rubrics require real feedback calibration. Safety, accuracy, and rights are gates that cannot be offset by creative quality. Do not force all tasks through the same graph or iteration count.

## 5. Learning scope
Task-local feedback fixes only that task. Record channel, brand, and project preferences at their appropriate scope. Reusable lessons may be proposed for promotion to Shared; operational improvements may be proposed for Core. Do not promote automatically based on a single response. Record source, before/after difference, rationale, scope, status, and necessary confirmation. Remove private details when generalizing; do not share sensitive information or assets across projects.

## 6. Repository layout
- [Core](../core/README.md): harness/, roles/, workflows/, evaluation/, learning/, rules/ when needed.
- [Shared](../shared/README.md): skills/ (research, ideation, copywriting, visual, video, strategy, review, analytics), knowledge/ (domain/platform), templates/, tools/.
- [Projects](../projects/README.md): each project has project.md, brands/<brand>/, strategy/, knowledge/, research/, content/, assets/, feedback/, and skills/ if needed.
- Brand: brand.md, audience.md, editorial.md (voice/tone/vocabulary/style), visual.md, channels/, references/ when useful; split only when useful. Knowledge records follow the [Knowledge Standard](../core/rules/knowledge-standard.md).
- docs/: architecture, roadmap, decisions; project audits belong within their projects.
- apps/: create only when an app has been approved.

Create directories when real documents exist; avoid empty scaffolding. Folders are not access control: public-safe Git only, restricted data in access-controlled storage.

## 7. Extension and validation
Initialize project → onboard brands → select shared capabilities → add domain/project knowledge → calibrate → operate. Do not rebuild Core/Shared. After Phase 03, test a second project in another domain (public-safe synthetic data is acceptable) to verify isolation and reuse; do not modify Core merely to hard-code a new brand. Evaluation metrics: first-draft acceptance, revision count, creator editing time, repeated errors, brand consistency, research reliability, visual fidelity, time to deliver, and objective-specific post-publication outcomes. No measurement baseline exists yet; do not invent numeric targets.

## 8. Design principles
Canonical principles: [Core](../core/README.md). Current roadmap: [Six phases](roadmap.md). Detailed schemas, tool adapters, skills, role contracts, rubrics, escalation, and app design belong to their respective phases; do not assume they have passed acceptance.

## 9. Pointer-first harness refinement
DEC-009 approves HE-01–04: [AGENTS.md](../AGENTS.md) as a navigation map, [context loading](../core/harness/context-loading.md) with explicit mandatory and conditional reads, [evidence-based verification](../core/evaluation/quality-gates.md), [conditional execution traces](../core/harness/execution-trace.md), and [Harness maintenance](../core/harness/maintenance.md). These refine the existing document-driven architecture, not a new runtime or phase. Operational benefit remains to be calibrated; no changes to role/skill maturity, publication authority or domain gates.
