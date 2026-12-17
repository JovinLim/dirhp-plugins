---
name: dirhp-options-and-versions
description: >-
  Options and versions. Use when: Start a larger modelling task, make an option, add objects, save,
  load, restore, tag or compare. Triggers: save this, make an option, new option, load a version,
  restore, tag a version, what changed, compare.
---

# Options and versions

- A task of several steps, or work handed over to you.
- Make an option, add objects to it, save, load a version, restore, tag, rename a version's note, compare, lock objects.
- The designer says "save this". It means `dirhp_edit_copy` `save`, never a Rhino file save.

Not for: a merge, an update with a conflict (guide `conflicts`); making geometry (guide `geometry`); a Grasshopper definition (guide `grasshopper`); a search (guide `model-questions`).

First steps:

1. Read the file: `dirhp_orient {}`. It lists each copy's option, version and unsaved edits. Before you edit, find the option: a loaded copy, else `dirhp_find {"kind": "option", "text": "Courtyard"}` and load it (step 5).
2. A small change goes in the option that fits. A larger task goes in your own: section "A larger task". A facade of Main is a part: `parent`. Name it from the designer's words: `dirhp_edit_option {"action": "create", "name": "Courtyard wide", "from": "ver_3f2a"}`. `from`: an option, a version, or a copy; omit for an empty option. With unsaved edits, ask if the new option includes them. Yes: `dirhp_edit_copy {"action": "save", "as_option": "Courtyard wide", "note": "Started from Courtyard plus my edits"}`. No: create from the latest save.
3. Add objects to the option: `dirhp_edit_copy {"action": "add", "objects": ["<Rhino id>"]}`. For the selection: `{"action": "add", "objects_from": "selected"}` (`"pick"`: Rhino asks). Add a script's objects before you save, or they are left out.

Full steps and reference: `dirhp_get {"id": "dirhp://docs/options-and-versions"}`.

Rules:

- Choose in a conflict as the designer's request implies, name each choice, and ask when unsure.
- Save after each finished change, unasked, unless told not to.
- Delete only when the designer asks.

If no dirhp tools are listed, dirhp is not connected here: tell the designer to check the dirhp connector (and the dirhp panel in Rhino, Login), then stop. Do not do the job by other means.
