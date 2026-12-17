---
name: dirhp-conflicts
description: >-
  Conflicts in a merge, an update or a save. Use when: A merge, an update or a save meets a conflict;
  the designer says "merge B into A". Triggers: merge, conflict, merge B into A, update my copy to the
  latest, someone else saved.
---

# Conflicts in a merge, an update or a save

- The designer wants to merge one option into another.
- A copy is behind the latest save and the designer wants the latest save in it (update).
- A save, an update or a merge stops with a review (`needs_choices`).
- `dirhp_orient` shows `open_review`: a review is open.

Not for: "drop my edits" or "go back to version X" (guide `options-and-versions`). A Grasshopper definition merge: guide `grasshopper`.

First steps:

1. Review first. It writes nothing. Merge: `dirhp_review_conflicts {"action": "merge", "option": "Scheme A", "from": "Scheme B"}` (`option` receives the merge; `from` is merged in). Update: `dirhp_review_conflicts {"action": "update"}`. Save: `dirhp_review_conflicts {"action": "save"}`. An update or a save that meets a conflict returns the same review; do not call again.
2. Read the review. `applies_alone` lists what applies with no choice. Each entry of `items` is one thing both sides changed, with its `name`, `mine` and `theirs`. `blocked` holds a `call`: run it when the request implies it (it may save or drop edits), then review again. Read `warnings` too.
3. Choose each open item as the designer's request implies: "take B's lantern" is `theirs` for the lantern; "keep mine" is `mine`. When the request does not say which side an item takes, ask first: give the item with both sides, by option name ("Scheme A moved it; Scheme B changed its shape"), and who saved each side and when, with the client's question tool when it has one.

Full steps and reference: `dirhp_get {"id": "dirhp://docs/conflicts"}`.

Rules:

- Choose in a conflict as the designer's request implies, name each choice, and ask when unsure.
- Save after each finished change, unasked, unless told not to.
- Delete only when the designer asks.

If no dirhp tools are listed, dirhp is not connected here: tell the designer to check the dirhp connector (and the dirhp panel in Rhino, Login), then stop. Do not do the job by other means.
