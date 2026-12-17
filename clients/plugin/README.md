# dirhp plugin

Skills and a connector that let ChatGPT, Codex, and Claude read and edit Rhino 8 models through dirhp. dirhp turns a Rhino document into a graph (objects, properties, relations) that the assistant can query, measure, annotate and change, with saved versions and options you can load, compare and restore.

## Requirements

- A dirhp account.
- Rhino 8 with the dirhp Rhino plugin installed and signed in (Windows or Mac) for live work. Saved versions can be browsed without Rhino.

Setup: https://dirhp.io/get-started. Help: https://dirhp.io/help.

## Install

ChatGPT desktop app (ChatGPT and Codex): Plugins → **Add a marketplace** → `https://github.com/JovinLim/dirhp-plugins` → **Personal** tab → install **dirhp**.

Codex CLI:

```
codex plugin marketplace add JovinLim/dirhp-plugins
codex plugin add dirhp@dirhp-marketplace
```

Claude Code:

```
claude plugin marketplace add JovinLim/dirhp-plugins
claude plugin install dirhp@dirhp-marketplace
```

Claude Desktop: Customize → Plugins → Add marketplace → Add from a repository → `https://github.com/JovinLim/dirhp-plugins`, then install **dirhp**.

## Sign-in

The first time the assistant connects, a browser window opens for OAuth. Sign in with your dirhp email and password. There is no token to paste.

## What it runs, sends and fetches

- The plugin ships only Markdown skills and an MCP server config (`.mcp.json`). It runs no local code and installs no executables.
- The MCP config points at one remote server, `https://api.dirhp.io/mcp/`, over HTTPS. It is the only host the plugin contacts.
- Each tool call sends the arguments the assistant chooses (queries, object ids, names, parameters) to that server and returns data from your dirhp workspace.
- Changes to a Rhino document are made by the dirhp Rhino plugin running in your own Rhino, not by this plugin.

## Skills

- `dirhp-options-and-versions`: options; save, load, tag, restore and compare versions.
- `dirhp-geometry`: make or change Rhino geometry in an option.
- `dirhp-measurement`: sizes, distances, clearances and clashes.
- `dirhp-model-questions`: find, count and filter in the model.
- `dirhp-views`: show changes, show some copies, save a view, capture the viewport.
- `dirhp-conflicts`: merge, update and save conflicts.
- `dirhp-grasshopper`: save, read, compare and merge Grasshopper definitions.
- `dirhp-grasshopper-canvas`: add, wire and set Grasshopper components; script components.
- `dirhp-connection`: no Rhino file connected, or Rhino not reached.

## Privacy, terms, support

- Privacy: https://api.dirhp.io/privacy
- Terms: https://api.dirhp.io/terms/pilot
- Support: help@dirhp.io
- License: proprietary, free to use with a dirhp account. See `LICENSE`.
