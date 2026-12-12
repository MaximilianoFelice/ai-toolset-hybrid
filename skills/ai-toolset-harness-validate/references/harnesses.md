# Where each harness reads each feature

Harnesses change quickly. Treat this file as a starting point and confirm against
the vendor's current documentation when a path is missing, when the installed
version is newer than the one noted here, or when the repository contradicts it.

For a harness that is not listed, answer the same questions from its documentation:
where does it read each feature at project scope, and at user scope?

## How to recognize a harness in a repository

| Marker | Harness |
| --- | --- |
| `opencode.jsonc`, `opencode.json`, `.opencode/` | OpenCode |
| `.claude/`, `CLAUDE.md`, `.mcp.json` | Claude Code |
| `.codex/` | Codex |
| `.cursor/` | Cursor |
| `.gemini/`, `GEMINI.md` | Gemini CLI |

A marker shows that the harness was configured here at some point. It does not show
that it is the one in use now.

## OpenCode

Checked against the OpenCode 2 documentation and by test on version 2.4.2,
2026-12-12.

| Feature | Project scope | User scope |
| --- | --- | --- |
| Instructions | `AGENTS.md`, read from the workspace directory upward. A directory without `AGENTS.md` falls back to `CLAUDE.md`. | `~/.config/opencode/AGENTS.md` |
| Skills | `.opencode/skills/`; also reads `.agents/skills/` and `.claude/skills/` | `~/.config/opencode/skills/`; also reads `~/.agents/skills/` and `~/.claude/skills/` |
| MCP servers | `mcp.servers` in `opencode.jsonc` | The same key in `~/.config/opencode/opencode.json` |
| Subagents | `.opencode/agents/<name>.md`, or `agents.<id>` in `opencode.jsonc` | `~/.config/opencode/agents/` |
| Permissions | `permissions` in `opencode.jsonc`, or per agent | The same key in the user file |
| Hooks | No declarative hooks. Plugins written in code, in `.opencode/plugins/`. | `~/.config/opencode/plugins/` |

Subagents:

- Fields: `description`, `mode`, `model` as `provider/model#variant`, `steps`,
  `permissions`.
- The built-in generic agents are `general` and `explore`. A definition with the
  same name overrides the built-in. Tested.
- An agent with no `model` runs on the model of the session that launched it.
- A model passed in the launch call overrides the model in the definition. Tested.
  There is no documented setting that prevents it.
- The `subagent` permission allows or denies launching by agent name. Denying `*`
  and allowing a list restricts a session to that list. Tested.
- `experimental.subagent_depth` sets how deep agents may launch agents. The default
  is 1: a subagent cannot launch another.
- `.agents/agents/` is not read. `.opencode/agents` may be a link to another folder.
  Tested.

When OpenCode runs a Claude model through its Claude Agent provider, Claude Code's
own settings, hooks, `CLAUDE.md` and skills are not loaded. Validate OpenCode's
configuration in that case, not Claude Code's.

## Claude Code

Checked against the Claude Code documentation, 2026-12-12.

| Feature | Project scope | User scope |
| --- | --- | --- |
| Instructions | `CLAUDE.md`. Link it to `AGENTS.md`. | `~/.claude/CLAUDE.md` |
| Skills | `.claude/skills/`. Link it to `.agents/skills/`. | `~/.claude/skills/` |
| MCP servers | `.mcp.json` | User settings |
| Subagents | `.claude/agents/<name>.md` | `~/.claude/agents/` |
| Permissions | `permissions` in `.claude/settings.json` | `~/.claude/settings.json` |
| Hooks | `hooks` in `.claude/settings.json` | `~/.claude/settings.json` |

Subagents:

- Fields include `name`, `description`, `tools`, `model` and `effort`. `model` takes
  an alias, a full model ID, or `inherit`.
- An agent with no `model` runs on the model of the conversation that launched it.
- The model is chosen in this order: the model passed in the launch call, the
  definition's `model`, the `CLAUDE_CODE_SUBAGENT_MODEL` environment variable, the
  launching conversation's model.
- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` applies `CLAUDE_CODE_SUBAGENT_MODEL` to every
  subagent and ignores the first two sources.
- A project definition named after a built-in agent, such as `Explore`, overrides
  it.
- Agents may launch agents three layers deep by default.
  `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` changes it.
- Denying the `Agent` tool stops a session from launching any subagent.

## Other harnesses

Only the subagent locations below were checked against vendor documentation. Look
up everything else.

| Harness | Subagent definitions | Default model of a subagent |
| --- | --- | --- |
| Codex | `.codex/agents/<name>.toml`; defaults under `[agents]` in `config.toml` | The launching agent's model and reasoning effort |
| Cursor | `.cursor/agents/`; also reads `.claude/agents/` | The launching agent's model |
| Gemini CLI | `.gemini/agents/<name>.md` | The main session's model |
