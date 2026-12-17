---
name: dirhp-views
description: >-
  Show changes, show some copies, save a view, capture the viewport. Use when: The designer wants to
  see what changed, see only some copies, save or open a view, or get an image of the viewport; or you
  finished a task that changed the model. Triggers: show me, show what changed, isolate, save this
  view, screenshot, capture the viewport.
---

# Show changes, show some copies, save a view, capture the viewport

- "Show me what changed": draw the changes of a copy in Rhino.
- "Show only the wide option": hide the other copies for a time.
- "Save this view as Level 2 plan", or "go to Level 2 plan".
- You need an image of the viewport to check your work or to show the designer.
- You finished a task that changed the model: end on a view of your work (section "Finish on your work").

Not for: a written list of changes (`dirhp_compare`); numbers (guide `measurement`).

First steps:

1. Find the copy: `dirhp_orient {}`. Without `copy`, a call uses the file's one editable copy.
2. Draw what changed since the latest save: `dirhp_show {"what": "changes"}`. Since an older version: `dirhp_show {"what": "changes", "copy": "Courtyard wide", "version": "ver_3f2a"}`. Add `"capture": true` to get an image too.
3. Show one copy and hide the others: `dirhp_show {"what": "copies", "copy": "Courtyard wide"}`. Show everything again: `dirhp_show {"what": "clear"}`. Clear it when the review ends, unless the designer wants to keep it.

Full steps and reference: `dirhp_get {"id": "dirhp://docs/views"}`.

Rules:

- Choose in a conflict as the designer's request implies, name each choice, and ask when unsure.
- Save after each finished change, unasked, unless told not to.
- Delete only when the designer asks.

If no dirhp tools are listed, dirhp is not connected here: tell the designer to check the dirhp connector (and the dirhp panel in Rhino, Login), then stop. Do not do the job by other means.
