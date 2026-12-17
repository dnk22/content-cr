---
name: precision-image-editing
description: "Enhance, recolor, crop, remove or redesign imagery while preserving requested identity, content and untouched regions."
metadata:
  version: "0.1"
---

# precision-image-editing

## Context
Read [image editing contract](../../../tools/image-editing-contract.md). Original asset, edit intent, permitted areas, locked text/identity/geometry, requested output format, rights.
## Method
Classify edit (enhance/color/local/resize/redesign/generate). Choose least destructive available tool. For sharpen use conventional denoise/sharpen where feasible; color use tone/white balance, not identity recreation; resize use appropriate crop/padding, protect content; local removal use mask/region and inspect surroundings; exact text use layers or deterministic text placement. Preserve original, work on copy.
Compare before/after at full and display size; inspect face and unaffected regions, exact visible text, aspect ratio and dimensions. Avoid promising exact pixel preservation where generative editing is used. If tool cannot meet a hard constraint, report blocker rather than label success. 
## Output / check
Requested edited asset if available, otherwise transparent limitation. No unauthorized change, synthetic clinical evidence, or unrelated retouch. Professional tool-specific research and actual image validation pending.
