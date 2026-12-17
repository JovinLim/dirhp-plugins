---
name: dirhp-model-questions
description: >-
  Find, count and filter in the model. Use when: The designer asks what is in the model, how many,
  which versions or objects have a value, or who changed something. Triggers: how many, which
  versions, find, list the, count, which objects, who saved.
---

# Find, count and filter in the model

- "How many doors?", "Which versions have a fire rating of EI60?", "What did Dana save last week?", "Which option holds the stair?"
- You need an object, option, version, name, tag or guide before you act on it.

Not for: sizes and clearances (guide `measurement`); what changed between two states (`dirhp_compare`, guide `options-and-versions`).

First steps:

1. Try `dirhp_find` first. Its `kind` is one of `option`, `version`, `object`, `name`, `tag`, `activity`, `doc`. Examples: `dirhp_find {"kind": "object", "text": "Door"}`, `dirhp_find {"kind": "version", "option": "Courtyard", "text": "planning"}`, `dirhp_find {"kind": "activity"}`. Saved designs need no Rhino file. While the reply has a `cursor`, pass it to read the next page.
2. To find a value on objects or versions, get the exact name first: `dirhp_find {"kind": "name", "text": "fire"}` lists the names in use, with their spellings and common values. Names match exactly, with case. Then filter: `dirhp_find {"kind": "object", "properties": {"Fire rating": "EI60"}}` or `{"kind": "version", "properties": {"cost_band": "B"}}`.
3. Use `dirhp_query` only when `dirhp_find` cannot answer: counts, groups, joins, or the live file with unsaved edits. Read guide `graph-sql` before your first query. Count before you list: `dirhp_query {"sql": "SELECT g.option_name, count(*) FROM nodes n JOIN graphs g USING (graph_id) WHERE n.layer = 'Doors' GROUP BY 1"}`. One design: `g.option_name = 'Courtyard'`.

Full steps and reference: `dirhp_get {"id": "dirhp://docs/model-questions"}`.

Rules:

- Choose in a conflict as the designer's request implies, name each choice, and ask when unsure.
- Save after each finished change, unasked, unless told not to.
- Delete only when the designer asks.

If no dirhp tools are listed, dirhp is not connected here: tell the designer to check the dirhp connector (and the dirhp panel in Rhino, Login), then stop. Do not do the job by other means.
