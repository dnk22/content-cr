# Lightweight execution trace — HE-03

Approved DEC-009. Trace observable execution evidence, not hidden reasoning. The aim is diagnosis and reproducibility, not paperwork.

## When required
Record a minimal trace for benchmark/calibration runs, complex or managed work where reproducibility matters, material blocked/failed checks, and recurring defects that require root-cause analysis. High-risk medical work must retain claim evidence and required review status in an authorized record; use a trace when needed to connect these checks. Routine ad-hoc captions and small edits do not need a persistent trace unless a material issue or creator request warrants it.

The creator-facing [Context Receipt](context-loading.md#context-receipt-dec-014) is a separate one-line preflight status, not a persistent trace or proof by itself. Keep the actual revision and checks in this trace only when its triggers apply or the creator requests an audit; no default SHA in routine creator responses. When inspecting a past task, distinguish missing historical evidence from a confirmed omitted read; a later read cannot establish prior compliance.

## Minimum fields (example schema, not actual results)
```yaml
revision: <actual repository SHA or unavailable>
scope: <project / brand / channel or system>
intent: <actual intent and route>
profile: <quick / standard / deep>
context_loaded: <actual paths or authorized references>
skills_used: <actual skill IDs>
artifact_ref: <authorized reference or current conversation>
checks:
  - criterion: <applicable criterion>
    method: <actual verification method>
    status: <PASS / REFINE / BLOCKED / N/A>
    evidence: <observable result or missing evidence>
review_type: <self / independent / human as actually performed>
stop_reason: <SUCCESS / BUDGET / STALL / BLOCKED>
approval: <actual state or pending>
residual_issues: <actual limitations>
```

Record only fields needed to explain the work, plus benchmark model/settings when known. PASS needs actual evidence; N/A needs a reason. Never record claimed tool calls, sources, review independence or approvals that did not occur. Do not store chain-of-thought, private patient data, confidential analytics or restricted asset references in public Git. Keep private traces in authorized storage; if unavailable, provide a concise safe trace in the current conversation. Do not create task IDs or separate files for every request. No automatic collection, scheduling or background logging is implied.

Use [quality gates](../evaluation/quality-gates.md), [execution loop](../workflows/execution-loop.md) and [learning loop](../learning/learning-loop.md). Trace evidence supports diagnosis and calibration; it does not itself authorize publication, promote skill maturity or close findings.
