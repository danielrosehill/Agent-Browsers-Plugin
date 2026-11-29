---
name: complementary-plugins
description: List and install plugins that complement agent-browsers: kde-agent-workspace. Use on "what goes with this plugin", "related plugins".
---

# Complementary plugins

Plugins that split a job with `agent-browsers` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `kde-agent-workspace` | `danielrosehill` | Give Claude its own KDE Plasma virtual desktop, or a headless sandbox KWin on a private bus: list desktops, create a "Claude" or "AI Agents" desktop,… | https://github.com/danielrosehill/Claude-KDE-Agent-Workspace-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install kde-agent-workspace@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- kde-agent-workspace gives the agent its own virtual desktop, agent-browsers puts the agent's browsers on it.
