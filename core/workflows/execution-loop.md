# Bounded execution loop
Approved baseline DEC-005. Produce → inspect against contract → identify specific defects → refine scope → verify → deliver. Stop immediately when satisfactory; don't rewrite to meet iteration count.
Quick: one inspection, correction if needed. Standard: max two refinement rounds by default. Deep: max three or explicit task budget. Mandatory gates stay applicable. 
Stop conditions: SUCCESS (applicable checks satisfied); BUDGET (limit reached); STALL (no material improvement or repeated same defect); BLOCKED (missing evidence, permission, tool or required verification). For BUDGET/STALL deliver best usable partial and residual issues, never label failed gates passed. BLOCKED can still deliver a clearly labeled draft or research plan if safe; do not claim publication-ready.
Use [quality gates](../evaluation/quality-gates.md) and [review framework](../evaluation/evaluation-framework.md). Do not infer creator approval from self-review. Keep output proportional; ordinary user need not see internal loop.

Verification uses observable evidence from [quality gates](../evaluation/quality-gates.md), not model confidence. If a check cannot be performed, disclose the missing evidence and use the appropriate stop condition. Record a [trace](../harness/execution-trace.md) when triggered; do not force logs for routine work.
