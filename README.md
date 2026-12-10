# screenplan-agents

Agents for [ScreenPlan](https://screenplan.io), the GUI-automation platform: Claude
Code subagents and skills, and prompts for other agent frameworks. They work through
the `screenplan` MCP server that the ScreenPlan app registers on your machine.

| What | File | Does |
|---|---|---|
| `/build-screenplan-script` | [skills/build-screenplan-script/SKILL.md](skills/build-screenplan-script/SKILL.md) | The entry point: writes a narrow brief and hands the script to the builder |
| `screenplan-script-builder` | [agents/screenplan-script-builder.md](agents/screenplan-script-builder.md) | Builds, extends or repairs one script; returns the commit, what it verified and what it could not |
| `screenplan-script-monitor` | [agents/screenplan-script-monitor.md](agents/screenplan-script-monitor.md) | Watches a run: classifies the screen when the poller flags it, gives the end-of-run verdict on a toolkit call |
| Other frameworks | [prompts/](prompts) | The same two agents as plain prompts, for Codex, Cursor, Gemini CLI or any MCP client |

## Install

**With the ScreenPlan app (Client or Controller):** nothing to do. At startup, once
it has registered its MCP server with Claude Code, the app copies these agents and
skills into `~/.claude/agents/` and `~/.claude/skills/` (or `$CLAUDE_CONFIG_DIR`).
It only writes names containing "screenplan", records each file's hash in
`~/.claude/.screenplan-agents.json`, and never replaces or removes a file you have
edited. Set `"installClaudeAgents": false` in the app's `server_config.json` to turn
it off.

**As a Claude Code plugin**, without the app's copy:

```
/plugin marketplace add takhogan/screenplan-agents
/plugin install screenplan@screenplan
```

**By hand:** copy `agents/*.md` into `~/.claude/agents/` and
`skills/build-screenplan-script/` into `~/.claude/skills/`.

## How they stay current

None of these files holds the rules. Each agent's first call is the MCP server's
`read_guide` (sections `script-builder` and `script-monitor`), which serves the
rules from the ScreenPlan app you run, so they always match its tools. This repo
changes only when an agent's tool list or its brief changes.

## Rules for changes

- Agent and skill names contain "screenplan", or the app refuses to install them.
- No logic here that belongs in the guide: an agent file says what to read and the
  few rules that matter most, nothing more.
- No names of real clients, companies, people or accounts in examples: use
  stand-ins (`ExampleCo`, `Workspace1`, `user@example.com`).
- Bump `version` in `package.json` and `.claude-plugin/plugin.json` together. The
  app never replaces files written by a newer version.
