# Decision Log

## DEC-001 — AUD-01 baseline
- Date: 2026-12-17
- Status: APPROVED
- Owner instruction: approve the initial audit direction and record it in Git before detailed discussion.
- Scope: audit baseline, findings and roadmap for subsequent discussion.
- Not approved: detailed channel strategy, pillar weights, role contracts, workflow gates, tools, scheduling, publishing permissions or clinical standards.
- Original next discussion: GOV-01 — Brand & Channel Profile (historical; superseded by DEC-002).

## Implementation notes
- Initial repository was empty; initialize main with Markdown documentation. No branching model has been agreed for this project.
- Repository is public. Audit version is sanitized and avoids private clinical, personal and business-sensitive records. Public-safe documentation only; access-controlled storage is undecided.
- Package status is separate from proposed content lifecycle status. No automated execution is authorized by this commit.

## DEC-002 — Multi-project Skill-first Foundation and six-phase roadmap
- Date: 2026-12-17
- Status: APPROVED
- Owner instruction: keep shared/core capabilities common; isolate project-specific material in project folders; allow future projects without rebuilding; adopt the proposed architecture and concise roadmap.
- Approved: Core/Shared/Projects; System/Project/Brand/Channel/Task scopes; Harness–Loop–Graph with separate Learning Loop; progressive context, scoped feedback/promotion, Skill-first, creator-first, app-optional, 12 core principles and six-phase roadmap.
- Hoàng Cầu is the first project; AUD-01 and all 14 open findings move into its project folder. Earlier GOV/WF/RP package IDs are historical only.
- Canonical: [architecture](architecture.md), [roadmap](roadmap.md), [core principles](../core/README.md).
- Previous roadmap and original audit remain in Git history at [e14d591](https://github.com/dnk22/content-cr/tree/e14d591cc05716f359594667dd544fcd28400b1f).
- Implementation choice: update main in one fast-forward commit; use lightweight directory indexes and project profile rather than empty scaffolding. No new branch policy, visibility change, automated schedule, detailed skills, live channel changes or app implementation.
- Next: Phase 01 — Project & Brand Knowledge.

## DEC-003 — Phase 01 Knowledge Baseline
- Status: APPROVED
- Owner instruction: agree with all Phase 01 proposals, update Git and continue to Phase 02.
- Approved: reusable knowledge types/statuses and scoped inheritance; lightweight templates; two brand positioning/voice/tone/vocabulary/visual/audience/channel baselines; reference library structure; shared image-editing contract; medical evidence and ethics baseline; feedback-driven calibration.
- Canonical: [Knowledge Standard](../core/rules/knowledge-standard.md), [project](../projects/hoang-cau/project.md), [Phase 01 acceptance](phase-01.md).
- Implementation choice: group project-common editorial/visual guidance once and link from both brands; keep brand-specific refinements local. Audience entries remain hypotheses; illustrative calibration text is not a golden example or verified clinical event. No official palette/font, credentials or analytics invented.
- Phase 01 baseline documented; real examples and creator validation OPEN. No live posting or private asset ingestion. No unresolved findings closed by documentation alone.
- Next: Phase 02 — Roles & Skill Library discussion.

## DEC-004 — Phase 02 Role and Skill baseline
- Status: APPROVED
- Owner approved Phase 02 proposals including professional research, acquisition, benchmarking, maturity and Skill Engineer; requested Git update and Phase 03 discussion.
- Approved architecture: eight content roles + RP-09 Skill Engineer, eight skill families, domain specialization, portable SKILL.md, research before build and validate before promote.
- Canonical: [Role Standard](../core/rules/role-standard.md), [Skill Standard](../core/rules/skill-standard.md), [registry](../shared/skills/README.md), [Phase 02 acceptance](phase-02.md).
- Implementation choice: 11 focused initial skills, sourced original methods rather than vendoring third-party files; maturity separates defined/researched from validated. Initial sources not exhaustive. No L3/L4 or actual creator benchmarks claimed. All open research/calibration carried forward.
- Next: Phase 03 — Content Engine & Calibration discussion. No runtime, new branch policy, scheduling or publication authorization.

## DEC-005 — Phase 03 document-driven engine
- APPROVED by owner: all remaining phase proposals; improve gradually in use.
- Context levels, intent routing, task contracts, eight reference workflows, Quick/Standard/Deep profiles, bounded execution loop, mandatory gates, preserve-by-default revision, scoped learning, light content states, A/B/C/D calibration.
- [Acceptance](phase-03.md). Documented protocols only; real creator validation and cross-project transfer open.
## DEC-006 — Phase 04 channel growth and operations
- APPROVED direction and reusable baseline: research, taxonomy, strategy, pillars/series, idea/content records, asset rights, calendar, measurement and feedback.
- [Acceptance](phase-04.md). Actual research, channel data, strategies, calendar and results remain open. No private data or actual channel action.
## DEC-007 — Phase 05 optional app
- APPROVED direction; implementation deferred. [Scope and decision criteria](phase-05.md).
- Implementation choice: one fast-forward documentation commit on main; no runtime, platform/stack decision, new branch policy, app code, external publication or automated schedule. Preserve all 14 open findings and earlier calibration gaps.
- Next: creator questions and real content use, improve iteratively.

## DEC-008 — English-first documentation
- Date: 2026-12-17
- Status: APPROVED
- Owner directive: use English for the repository because agents are its primary readers.
- Canonical policy: [AGENTS.md](../AGENTS.md). All agent-facing instructions, system documentation, and explanatory knowledge use English. Preserve exact original-language brand names, vocabulary, quotations, source excerpts, examples, and content outputs where necessary.
- Implementation: translate remaining Vietnamese instructional prose and brand descriptors without changing existing rules, status, permissions, or scope. Keep Vietnamese audience-facing copy and lexical evidence intact. No bilingual duplication, runtime change, or maturity promotion.

## DEC-009 — Pointer-first harness refinement
- Date: 2026-12-17
- Status: APPROVED
- Owner approved HE-01–04 following the review of AGENTS.md against the Harness–Loop–Graph pattern discussed from [Mori's article](https://x.com/0xjmori/status/2131733742292963674).
- HE-01: [AGENTS.md](../AGENTS.md) is a navigation map; [context loading](../core/harness/context-loading.md) defines mandatory bootstrap, conditional and reference reads. Governance documents are not unconditional production reads.
- HE-02: [quality gates](../core/evaluation/quality-gates.md) require observable verification and truthful status; no relaxation of domain/rights/approval requirements.
- HE-03: [execution trace](../core/harness/execution-trace.md) for complex, benchmark or materially blocked/diagnostic work; routine requests remain lightweight.
- HE-04: [Harness maintenance](../core/harness/maintenance.md) supports event-driven or manual decay checks; no automated schedule, deletion of safety boundaries or unapproved canonical change.
- Implementation choice: extend existing Phase 03 documentation in one fast-forward commit, add only two focused documents, retain English-first policy and original-language examples. No runtime, app, new phase, role, skill or permission change. No claim of measured token savings, quality gains or completed calibration.

## DEC-010 — Optional Quick Commands
- Date: 2026-12-18
- Status: APPROVED
- Owner directive: retain natural-language requests by default, add optional @-prefixed shortcuts, and update Git.
- Approved: [Quick Commands](../core/harness/quick-commands.md) as the single canonical command registry within Phase 03; twelve shortcuts including help, mapped onto existing intents, workflows or learning/reference guidance. Support compound requests and normal context inference without requiring structured inputs.
- Implementation choice: recognize explicit instruction-position tokens case-insensitively; treat quoted text, mentions and reference material as data; use natural-language deliverable and existing scope/gate rules. Add conditional pointers with no extra mandatory production read for ordinary natural-language requests. No new workflow, parser, app, skill, role, branch policy, authority, automatic persistence, posting or schedule.
- Documentation baseline only. Real-task parity and creator effort/quality comparison remain OPEN for Phase 03 calibration. Repository visibility is not changed by this documentation commit.

## DEC-011 — Hoàng Cầu Historical Knowledge Backfill (v1.1)
- Date: 2026-12-18
- Status: APPROVED / DOCUMENTED; practical calibration OPEN.
- Owner directive: review prior Hoàng Cầu conversations and complete the project/brand knowledge baseline.
- Scope: consolidate public-safe historical creator preferences and explicit rules into existing project editorial/visual knowledge, distinct clinic and physician brand/channel profiles, reference guidance and feedback provenance. Record individually verified public professional credentials and clearly distinguish dated/current and candidate operating claims.
- Canonical: [project v1.1](../projects/hoang-cau/project.md), [historical evidence summary](../projects/hoang-cau/feedback/README.md), [Phase 01](phase-01.md).
- Implementation: grouped scoped knowledge in existing documents (English explanatory prose, Vietnamese exact brand/lexical examples), no new runtime, workflow/skill, duplicated global style guide, raw transcript, patient detail, unauthorized asset, private strategy or personal contact data. Retain natural flexibility for one-off size/length/offer requests; infer no final approval from silence. Unverified facts must not appear as approved facts.
- Evidence limitation: retrieved historical excerpts/summaries, not a comprehensive conversation archive; public source checks support specific dated professional facts only. Visibility is still public; keep public-safe Git constraints. No authorization to publish, no verified current schedule/experience counts/official asset kit, no actual benchmark or accepted golden output. Existing calibration and all audit findings remain open.

## DEC-012 — Secure Vietnamese editorial and voice calibration
- Date: 2026-12-18
- Status: APPROVED / DOCUMENTED; practical calibration and adversarial runtime validation OPEN.
- Owner approved proposed integration and requested prompt-injection/backdoor screening before adding skills; Golden Examples will be provided by the creator.
- Scope: add shared vietnamese-editorial and voice-calibration, improve content-writing, editorial-refinement and content-review; keep Vietnamese writing automatic when relevant, calibration conditional, natural language and existing commands unchanged.
- Canonical: [Skill Standard](../core/rules/skill-standard.md), [source and security review](../shared/skills/sources.md), [registry](../shared/skills/README.md), [benchmark](../shared/skills/benchmark.md).
- Implementation: original, document-only methods from targeted pinned research; no imported third-party instructions, scripts, plugins, external publisher, account/profile collection or automatic persistence. Future external-source intake requires provenance, security and least-privilege review before activation or update. Static screening does not establish absence of vulnerabilities.
- Golden Example learning follows existing project-specific promotion rules; no new examples, scores, measured uplift, creator-validated voice or runtime security test claimed. No repo visibility change or external publication authorization.

## DEC-013 — Enhance before Extend / functional skill consolidation
- Date: 2026-12-18
- Status: APPROVED / DOCUMENTED; practical comparison OPEN.
- Owner directive: build on existing functional skills; selectively extract useful methods from screened sources, no wholesale skill copies; reduce redundant activation/context before Golden Examples.
- Scope: merge Vietnamese language methods into content-writing, editorial-refinement and content-review, and move explicit voice-calibration method into the existing learning loop. Remove the two standalone DEC-012 skill entries/files; preserve all useful methods, original source provenance, security intake, scope, authorization and mandatory gates. Current library returns to 11 skills across eight families; no L3/L4 promotion.
- Canonical: [Skill Standard](../core/rules/skill-standard.md), [registry](../shared/skills/README.md), [learning loop](../core/learning/learning-loop.md), [benchmark](../shared/skills/benchmark.md). DEC-012 records the prior implementation and remains valid for provenance and security; its separate skill structure is superseded.
- Implementation: prefer existing functional owner; focused optional references only where justified. No new external source acquisition, scripts, manifests, workflows, commands, brand knowledge or permissions. No Golden Examples received or learned, no actual timing or quality improvement claimed, no behavioral validation executed. Static document and reference checks are distinct from runtime evidence.

## DEC-014 — Context Receipt without default commit announcement
- Date: 2026-12-18
- Status: APPROVED / DOCUMENTED; live cross-chat verification OPEN.
- Owner directive: implement the proposed short context-loading confirmation before substantive project work; do not announce Git commit IDs by default.
- Scope: one concise, truthful creator-facing status after required context resolution and before research/production/editing; actual scope and selected workflow/skill, access limitation when relevant. For scheduled/no-progress surfaces use the first line of the actual report; do not claim prior notice. Reuse verified unchanged context for continuations, update only when material, never bypass gates. Pin the current revision internally; retain a full trace only when triggered/requested. No new skill, file per task, Git write, automation or mandatory large report.
- Canonical: [Context Receipt](../core/harness/context-loading.md#context-receipt-dec-014), [entrypoint](../AGENTS.md), [execution trace](../core/harness/execution-trace.md).
- Rationale: creator requested audit of a recent image-generation chat; retrieved excerpts established task requirements but lacked historical Git/tool evidence, so prior compliance remains unverified, not automatically failed. External brand identity must not inherit an unrelated project brand. Static checks do not prove cross-chat adherence; test on a fresh content task with and without repository access.
