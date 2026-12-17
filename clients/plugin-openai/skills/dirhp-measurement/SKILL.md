---
name: dirhp-measurement
description: >-
  Sizes, distances, clearances and clashes. Use when: The designer asks for a size, a distance, a
  clearance, a clash or the spacing of an array. Triggers: measure, how far, how big, clearance,
  clash, spacing, how tall.
---

# Sizes, distances, clearances and clashes

- The designer asks how big an object is, how far apart two objects are, whether two objects clash, or how even an array is.
- You need a number to check a change you made.

Not for: counting or listing objects (guide `model-questions`); showing what changed (guide `views`). Do not measure with Rhino Python: it cannot read saved versions and it skips the checks of `dirhp_measure`.

First steps:

1. Name the objects. Saved objects have `obj_` ids: `dirhp_find {"kind": "object", "text": "Canopy beam"}`. If a name matches several objects, the reply lists all of them: ask the designer which one. Name geometry that no saved version holds by its Rhino id.
2. Pick the question. Size: `dirhp_measure {"kind": "size", "objects": ["obj_9c1e.12"]}`. Distance or clearance between two: `dirhp_measure {"kind": "distance", "objects": ["obj_9c1e.12"], "to": "obj_9c1e.40"}` (`distance` is the default). Spacing of three or more in a row: `dirhp_measure {"kind": "spacing", "objects": ["obj_9c1e.20", "obj_9c1e.21", "obj_9c1e.22"]}`.
3. Pick the state. An `obj_` id is read in the saved version that the id names. To read another version, pass `version`. Do not save a copy only to measure it.

Full steps and reference: `dirhp_get {"id": "dirhp://docs/measurement"}`.

Rules:

- Choose in a conflict as the designer's request implies, name each choice, and ask when unsure.
- Save after each finished change, unasked, unless told not to.
- Delete only when the designer asks.

If no dirhp tools are listed, dirhp is not connected here: tell the designer to check the dirhp connector (and the dirhp panel in Rhino, Login), then stop. Do not do the job by other means.
