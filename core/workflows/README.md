# Content Engine — document-driven entrypoint
DEC-005 baseline approved. This is an agent-readable operating protocol, not software runtime.
1. Complete mandatory bootstrap from [AGENTS.md](../../AGENTS.md); then [resolve context](../harness/context-loading.md), [intent/profile](../harness/intent-routing.md) and [task contract](../harness/task-contract.md).
2. Select [workflow](content-workflows.md), [tools](../harness/tool-selection.md), relevant skills and mandatory safeguards; send the [Context Receipt](../harness/context-loading.md#context-receipt-dec-014) before substantive work (or as the first line of a scheduled report where no progress output is available).
3. Produce, inspect, refine as needed and verify via [execution loop](execution-loop.md), [quality gates](../evaluation/quality-gates.md) and [evaluation](../evaluation/evaluation-framework.md).
4. For revisions apply [preserve by default](revision-engine.md).
5. Deliver requested artifact first; state material limitations or missing permissions. Save managed records only if requested/appropriate and authorized; [operations](../operations/content-operations.md).
6. Record a [lightweight trace](../harness/execution-trace.md) only when its triggers apply. On feedback use [learning loop](../learning/learning-loop.md) and [promotion](../learning/feedback-promotion.md).
No fixed agent count, mandatory long form, or need to log every caption. See [Phase 03 acceptance](../../docs/phase-03.md).
