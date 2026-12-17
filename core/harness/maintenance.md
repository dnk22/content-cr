# Harness maintenance — HE-04

Approved DEC-009. Maintain the smallest effective harness. Adding more rules is not the default response to every defect.

## Decay check triggers
Review affected guidance when a model/tool materially changes, repeated errors or context overhead appear, a skill is revised, canonical documents conflict, or the creator requests a review. This is event-driven or manual; no schedule is authorized.

## Method
1. Identify the observed issue, affected tasks, canonical sources and original rationale. Separate evidence from inference.
2. Classify guidance: essential boundary, scoped preference, proven method, duplicated rule, stale assumption or candidate for removal.
3. Prefer linking to the canonical source, narrowing scope, updating outdated method or removing redundant text rather than adding another global rule. Preserve original-language examples and project isolation.
4. Compare representative tasks with and without the proposed nonessential guidance using comparable model, context, tools and budget. Include novel cases and mandatory gates; record actual results and tradeoffs using the [benchmark protocol](../../shared/skills/benchmark.md) and [execution trace](execution-trace.md). If comparison cannot be performed, label the change candidate and state the gap.
5. Obtain appropriate approval before changing canonical behavior; keep provenance and rollback via Git history. Update affected links, context routes and standards consistently. Recheck after change.

Safety, evidence, medical review, rights, privacy, authorization and locked-content requirements are not decay candidates merely because a model is more capable. Do not remove their protection or mandatory review via optimization. No rule removal based solely on model confidence, popularity or one successful sample. Do not claim reduced tokens, better output or maturity without measurements. Use [feedback promotion](../learning/feedback-promotion.md); do not impose a new phase, ticket system or automated runtime.

## Acceptance
A change must preserve applicable boundaries and task semantics; retain required routing and resolvable canonical references. Actual quality/effort improvement remains unverified until comparative evidence exists.
