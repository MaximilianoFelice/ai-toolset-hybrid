# The hybrid AI toolset standard

Status: draft 0.1, 2026-12-12.

This standard describes how to set up a repository so that more than one AI coding
harness can work in it and behave the same way. It is the operational form of four
rules. The rules say what to aim for; the [feature list](#features) says what to
check, one feature at a time.

## Terms

| Term | Meaning | Examples |
| --- | --- | --- |
| Environment | The application you drive agents from. It starts harnesses and shows their work. Also called a client or a meta-harness. | Paseo, Zed |
| Harness | The runtime around a model: the agent loop, the tools, the permissions, and the conventions for where instructions, skills and agent files live. | OpenCode, Claude Code, Codex, Cursor, Gemini CLI |
| Model | The model the harness runs. | |

Some products cover two layers. Claude Code, for example, is a harness that also
ships its own environment.

## The four rules

1. **Instructions are shared.** `AGENTS.md` is the one instruction file. A harness
   that reads another file name gets a link to `AGENTS.md`, never a second file with
   its own content.
2. **Skills are shared.** Skills use the `SKILL.md` format and live in
   `.agents/skills/`. A harness that reads another folder gets a link to it.
3. **Everything else is matched feature by feature.** MCP servers, subagents,
   permissions and sandboxing, hooks and plugins have no shared file format. Each
   harness is configured in its own format so that it behaves like the others.
4. **Differences are known and accepted, or they are fixed.** A difference in
   behavior between harnesses is either corrected or written down with its reason.

## What is stable and what is not

The rules are meant to last. What each harness supports is not: a feature with no
shared format today may gain one, and a harness may start reading a shared location
it used to ignore.

So this document names the shared formats known when it was written, and the
categories below describe that moment. A feature moves to "shared" as soon as a
shared format exists for it and the harnesses in use read it. The validation skill
does not rely on this snapshot: each time it runs, it finds out what the harness
supports from its current documentation, and reports a workaround that is no longer
needed as drift.

## How features differ

Not every feature can be shared in the same way. Each one falls into one of these
categories, and the category decides what "the same behavior" means for it.

| Category | What it means | Features |
| --- | --- | --- |
| Shared | One source in the repository. Harness-specific paths are links to it. | Instructions, skills |
| Translated | One list, registered in each harness's own configuration file. | MCP servers |
| Replicated | One copy per harness, in that harness's folder and format, written to behave alike. | Subagents, permissions and sandboxing, hooks |
| Harness-only | Exists in one harness and has no equivalent elsewhere. Recorded as an accepted difference. | Plugins, and any feature a harness lacks |
| Repository-owned | Not harness configuration. Runs the same whichever harness made the change. | Tests, linting, CI |
| Outside the repository | Compared like the rest: what one harness gets from there, the others get too. | User-level and machine-level configuration, environment configuration |

## Features

Each feature has a requirement. A harness passes a feature when the requirement
holds for it in this repository.

### 1. Instructions (shared)

- `AGENTS.md` exists at the repository root and is the only file with instruction
  content.
- Any harness-specific instruction file is a link to `AGENTS.md`.
- The text names no harness-specific tool, command or invocation syntax. A shared
  file that only one harness can follow is shared in name only.

### 2. Skills (shared)

- Skills live in `.agents/skills/<name>/SKILL.md`.
- Any harness-specific skills folder is a link to `.agents/skills/`.
- Installed skills are recorded in a lockfile, so that another machine installs the
  same set.
- A skill does not depend on one harness's hooks or plugins to work.

### 3. MCP servers (translated)

- The servers the project uses are registered in the harness's project
  configuration, not at user level.
- Every supported harness registers the same set of servers.
- No secret is written in the configuration file.

### 4. Subagents (replicated)

- While agent definitions have no shared format, each harness keeps its own copy,
  in its own project folder and format. A shared folder would hold files that only
  one harness can read correctly.
- Every harness configured in the repository offers the same set of agents, with
  the same names and roles. The model an agent runs on may differ between
  harnesses: each one chooses from the models it can run.

### 5. Permissions and sandboxing (replicated)

- The intent is written once in `AGENTS.md`, in plain words: what an agent may not
  do in this repository.
- Each harness encodes that intent in its own permission or sandbox configuration,
  in the repository.

### 6. Hooks (replicated)

- The script a hook runs lives in the repository and is the same for every harness.
- Its registration is written per harness.
- A hook does not carry a rule that exists nowhere else. If the rule must hold, it
  is also a check (feature 8).

### 7. Plugins (harness-only)

- A plugin is used only when a skill or an MCP server cannot do the job.
- Every plugin in use is recorded as an accepted difference, with its reason.

### 8. Checks (repository-owned)

- Tests, linting and CI belong to the repository and run the same whichever
  harness made the change.
- A rule that one harness enforces through a hook is also a check, so that it holds
  when another harness runs.

### 9. User-level and machine-level configuration (outside the repository)

- What a harness reads from user level or machine level is part of how it behaves,
  so it is compared like the rest.
- What one harness gets from there, the others get too, or the difference is
  recorded.

### 10. Environment configuration (outside the repository)

- An environment above the harnesses configures each of them alike, or the
  difference is recorded.

## Accepted differences

Harnesses do not offer the same features, so some differences cannot be removed.
They are recorded in `.agents/harness-exceptions.md`, one row each:

```markdown
| Feature | Harness | Difference | Reason | Date |
| --- | --- | --- | --- | --- |
| Hooks | `<harness>` | The pre-commit rule runs only as a CI check | The harness has no way to register a hook | `<date>` |
```

A difference listed there is accepted. A difference not listed is a gap. A row
stops being valid when the harness gains the missing feature, which is why each row
carries a date.

## What this standard does not cover

- How work is split between agents, and which model each one runs on.
- Spending limits and usage monitoring.
- Delegation between harnesses.

## Sources

- AGENTS.md: https://agents.md
- Agent Skills: https://agentskills.io
- Model Context Protocol: https://modelcontextprotocol.io
- Agent Client Protocol: https://agentclientprotocol.com
- Build Loop, "One AI Agent Harness Across Multiple Coding Tools": https://build-loop.com/posts/multi-tool-parity/
- Claude Code Handbook, "Portability": https://joeyyu23.github.io/claude-code-handbook/en/book3-architect/11-portability
