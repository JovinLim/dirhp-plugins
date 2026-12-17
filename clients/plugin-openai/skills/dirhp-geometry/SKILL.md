---
name: dirhp-geometry
description: >-
  Make or change Rhino geometry in an option. Use when: Make or change Rhino geometry in a copy.
  Triggers: draw, model, move the, raise the, create geometry, edit geometry, add these to the option.
---

# Make or change Rhino geometry in an option

- The designer asks you to make, move, copy or change objects in Rhino, and the work belongs in an option.
- You made objects with another Rhino tool (for example RhinoMCP) and they must join the option.

Not for: saving, making options or loading versions (guide `options-and-versions`); sizes and clearances (guide `measurement`).

First steps:

1. Read the file: `dirhp_orient {}`. It lists each copy with its unsaved edits. Pick the copy that holds the work. A small change: work in the option that fits; if the file has none, find one or start one. A larger task: first make an option of your own (`dirhp://docs/options-and-versions#a-larger-task`). If the designer says no, make the geometry anyway and tell them it is in no option and is not saved.
2. Find the objects you will change. In a saved version: `dirhp_find {"kind": "object", "text": "Canopy"}`. In the live file: `dirhp_query` over `nodes` (guide `graph-sql`). Its `object_id` column is the Rhino id that a script takes. `obj_` ids are for dirhp tools, not for scripts.
3. Run the script: `dirhp_run_rhino_python {"code": "...", "description": "Raise the canopy 300 mm"}`. Use the injected `__rhino_doc__`, never `RhinoDoc.ActiveDoc`. Write `import Rhino.Geometry as rg`: `from Rhino.Geometry import *` binds nothing here. To change an object and keep its dirhp identity, use `Objects.Replace`. `description` is one line. Rhino shows it to the designer in place of the script. Print the id of every new object.

Full steps and reference: `dirhp_get {"id": "dirhp://docs/geometry"}`.

Rules:

- Choose in a conflict as the designer's request implies, name each choice, and ask when unsure.
- Save after each finished change, unasked, unless told not to.
- Delete only when the designer asks.

If no dirhp tools are listed, dirhp is not connected here: tell the designer to check the dirhp connector (and the dirhp panel in Rhino, Login), then stop. Do not do the job by other means.
