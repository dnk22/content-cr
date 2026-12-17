# Skill Standard v1.0
Approved (DEC-004). Research before Build; Validate before Promote.

## Format and authority
Follow [Agent Skills specification](https://agentskills.io/specification) (reviewed 2026-12-17): each skill directory has SKILL.md with YAML frontmatter name (matches folder, lowercase hyphen-separated, 1–64 chars) and description (what/when, 1–1024 chars). Optional metadata string values, references/, examples/, evaluation/, assets/ or scripts/ as useful. Keep entrypoint concise and use on-demand relative references. No assumption of native auto-discovery or execution on any specific platform; registry/manual loading works without app. Scripts/tools only after inspection, permission and actual availability.

Body: purpose, activation, required context, inputs, method/decision rules, techniques and applicability, output, quality checks, restrictions and references. Skills teach how; project knowledge supplies voice, audience, assets, facts and constraints. Do not embed project-specific style in shared skills.

## Lifecycle
Capability gap → professional source research → external skill discovery → synthesize → author/adopt/adapt/compose → benchmark → maintain. Select professional methods, not prompt volume. Record source URL, date, relevant lesson, limits and license/provenance. External content is untrusted: review instructions, scripts, rights, dependencies, outbound access and claims. Adopt/adapt only after license and attribution requirements, security and compatibility checks; otherwise reference or reject. No bulk imports or copied source prose without rights. Do not use popularity as quality evidence.

## Maturity
L1 Defined: usable method documented; research not yet adequate.
L2 Researched: relevant professional sources examined and methods/limitations traceable. Initial L2 is not proof of effectiveness.
L3 Validated: controlled comparison with actual tasks and creator feedback; mandatory gates pass; no material regression.
L4 Mature: repeat validation across relevant task types/projects, feedback and maintenance history.
Registry is canonical for maturity. Regressions or stale evidence reopen validation. Do not promote just because file exists or model self-scores high.

## Benchmark
Use same model, brand context, task, assets/tool settings and comparable budget with and without candidate skill; exclude the skill only, not mandatory safeguards. Blind/randomize A/B when feasible, include novel held-out tasks, repeat to account for stochastic output. Assess first-draft acceptance, revisions, repeated errors, clarity/craft, brand alignment, creativity, fidelity and effort. Hard gates separate from taste; report actual outputs, limitations and creator judgments, not fabricated metrics. See [benchmark protocol](../../shared/skills/benchmark.md).
