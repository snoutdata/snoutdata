---
id: skill
title: The SnoutData skill for your agent
sidebar_label: Agent skill
---

# The SnoutData skill for your agent

The skill gives a coding agent you run yourself, in your own terminal or editor, the same way
into SnoutData Studio as the agent console. The agent does not load a list of tools up front.
When it needs the app, it asks the app what it can do, one area at a time, and calls only what it
needs.

Your connection passwords and keys stay in the app. Anything that changes the app asks you
first, in the app, the same as for an agent in the console.

## Install it

Open **Settings, Agent access, Skill**, with **Allow agent access** on.

1. Pick the agent: **Claude Code**, **Codex**, **opencode**, or **Other agents**.
2. Choose where it goes:
   - **Install for all projects** puts it in the agent's own skills folder, for example
     `~/.claude/skills/snout-plugin` for Claude Code or `~/.codex/skills/snout-plugin` for Codex.
   - **Install in a project** puts it in one project's folder, for example
     `.claude/skills/snout-plugin` inside the project, so it is there only when the agent works
     in that project.

**Other agents** uses the shared `.agents/skills` folder, which several agents read, Codex and
opencode among them.

The skill is a `SKILL.md` and a small script beside it. The script needs `bash` and `curl`. It
reaches the app on this computer while the app is open with agent access on. A new token or a
new port reaches every installed copy on its own, with nothing to reinstall.

Every place it is installed is listed under **Installed**, and **Remove** takes it out again.
Remove only deletes a copy the app installed.

## Copy it by hand

For an agent that is not in the list, the **Copy it by hand** card gives you three things:

- **Copy prompt**: one paragraph to paste into the agent's chat, for an agent that reads no
  skills.
- **Copy instructions**: the whole `SKILL.md`, for an agent that keeps skills somewhere else.
- **Copy script**: the script itself, if you want it in another place.

The prompt and the instructions call the script the app keeps in its own folder, so they work as
they are.

## How an agent uses it

The agent runs `snout-plugin manual` to see the areas it can work with, then
`snout-plugin manual <area>` to see that area's tools, and `snout-plugin <tool> '<json>'` to call
one. Each call goes through the app, with the same access rules and the same
[approvals](../agents/approvals) as everything else an agent does there, and is recorded the
same way.

The first time the agent runs the script, the agent itself may ask you whether it may. That
question is the agent's own, before the app's.

Codex runs commands in a sandbox that has no network access by default, and the script reaches
the app over the network on this computer (`127.0.0.1`). To let it through, allow network access
in Codex's sandbox, in `~/.codex/config.toml`:

```toml
[sandbox_workspace_write]
network_access = true
```

## In the agent console

You do not need to install anything for the agent console. When the console starts Claude Code,
it hands it the skill for that session. Claude Code and Codex started there also get the app as
one tool over MCP, and call it without asking their own permission first: the app's approval is
the one that counts.
