---
name: dirhp-grasshopper
description: >-
  Grasshopper definitions. Use when: The designer works with a Grasshopper definition: save it, read
  it, open an old version, make an option, compare versions, merge two options. Triggers: Grasshopper,
  my definition, gh definition, save the definition, open an old version of the definition, merge the
  definition options.
---

# Grasshopper definitions

- Save a Grasshopper document to dirhp, or save it as a new option.
- Read what is on the canvas and what changed since the last save.
- Open or switch to an older version. Make an option of a definition. Compare two versions.
- Merge two options of a definition (section "Merge two options").

Not for: adding, wiring or setting components, or script components: `dirhp_edit_canvas`, guide `grasshopper-canvas`.

First steps:

1. Read the state: `dirhp_orient {}`. Each open document shows as a copy. Check whether it is linked to a definition and whether it is behind the latest save.
2. Read the canvas: `dirhp_get {"id": "copy_8c1e4a7b"}` returns the components by `cmp_` id and name, the `changes` since the last save, and `missing_plugin_nodes` (components whose plugin is not installed). Add `"detail": "full"` for the values of each component.
3. Find saved definitions: `dirhp_find {"kind": "option", "text": "Louver"}`. `dirhp_get` with an option id lists its versions with their notes.

Full steps and reference: `dirhp_get {"id": "dirhp://docs/grasshopper"}`.

Rules:

- Choose in a conflict as the designer's request implies, name each choice, and ask when unsure.
- Save after each finished change, unasked, unless told not to.
- Delete only when the designer asks.

If no dirhp tools are listed, dirhp is not connected here: tell the designer to check the dirhp connector (and the dirhp panel in Rhino, Login), then stop. Do not do the job by other means.
