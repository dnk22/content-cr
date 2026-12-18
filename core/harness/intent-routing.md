# Intent routing and execution profiles
Approved baseline DEC-005. Select by requested deliverable, not a keyword alone. Use [role registry](../roles/README.md) and [skill registry](../../shared/skills/README.md). Routes are composable, not mandatory chains. Natural language remains the default; optional [Quick Commands](quick-commands.md) (DEC-010) map to the same intents and routes, not separate workflows or execution profiles.
| Intent | Default route |
|---|---|
| DISCOVER | WF-01 idea discovery |
| DEVELOP | WF-02 idea development |
| CREATE | WF-03 writing / WF-04 visual / WF-05 video by output |
| REFINE | WF-06 revision |
| REVIEW | WF-08 evaluation |
| RESEARCH | content-research or medical-research; return evidence if requested, WF-01/07 only if needed |
| STRATEGIZE | WF-07 channel development |
| ANALYZE | WF-08 evaluation + analytics |
| LEARN | learning loop; distinguish task fix and persistent preference |
Vietnamese drafting, refinement and review use the applicable language methods in content-writing, editorial-refinement and content-review respectively, not an additional language skill. For explicit voice learning/calibration (including proposed Golden Examples), LEARN follows the conditional voice-calibration section in the [learning loop](../learning/learning-loop.md); REVIEW uses it only for a requested detailed voice-match assessment. Routine writing uses approved scoped guidance. The same routes apply to natural-language and command requests.
Multiple intents may compose. For requests needing precise image editing, WF-06, not image generation by default. If writing includes clinical claims, add medical-research/evidence checks regardless of route. If reference/asset missing, use feasible partial result or ask for essential item; don't invent.
Profiles: Quick (simple, one review and correction if necessary); Standard (ordinary content, up to two refine rounds); Deep (research/strategy/high complexity, up to three or task budget). Risk may increase evidence/review depth even for short copy. Profiles do not authorize tools, change hard gates or imply specific model setting. 
Single role/agent by default; chain dependencies, fan-out/join only for independent work if actual capability, cycle only for bounded revision. No fictitious agents/reviews.
[Workflow routes](../workflows/content-workflows.md) · [Execution loop](../workflows/execution-loop.md).
