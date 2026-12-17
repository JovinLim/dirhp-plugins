---
name: dirhp-grasshopper-canvas
description: >-
  Build and edit a Grasshopper definition. Use when: The designer asks to add, remove, wire or set
  components on the Grasshopper canvas, or to write a script component. Triggers: add a component,
  wire, slider, build a definition, script component, connect these, this component.
---

# Build and edit a Grasshopper definition

- Add, remove, wire or unwire components; set a slider, panel, toggle or value list; move or group nodes.
- Write a script component.

Not for: saving, versions or merges of a definition (guide `grasshopper`). Rhino geometry (guide `geometry`).

First steps:

1. Read the canvas: `dirhp_get {"id": "copy_8c1e4a7b"}` (the copy from `dirhp_orient`). Nodes and ports have `cmp_` ids; `selected: true` marks "this slider", "these three". For places ("the slider on the left"), add `"detail": "full"` for `bounds` `[x, y, w, h]`.
2. Find a type you do not know: `dirhp_find {"kind": "component", "text": "divide curve"}` gives `type`, inputs and outputs.
3. Send one `dirhp_edit_canvas` call per change the designer asked for: one Ctrl+Z, all or nothing, unsaved. `description` is one short line in their words; it names the undo step. Existing nodes by `cmp_` id from step 1, never by name alone; new ones by your `ref`.

Full steps and reference: `dirhp_get {"id": "dirhp://docs/grasshopper-canvas"}`.

Rules:

- Choose in a conflict as the designer's request implies, name each choice, and ask when unsure.
- Save after each finished change, unasked, unless told not to.
- Delete only when the designer asks.

If no dirhp tools are listed, dirhp is not connected here: tell the designer to check the dirhp connector (and the dirhp panel in Rhino, Login), then stop. Do not do the job by other means.
