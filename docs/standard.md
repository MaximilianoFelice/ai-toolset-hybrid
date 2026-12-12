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

Two more rules come from the same philosophy and apply to every feature:

- **Configuration lives in the repository.** User-level and machine-level
  configuration changes behavior from one machine to the next, and a teammate does
  not have it. The exceptions are things that are per machine by nature: caches,
  shared binaries and credentials.
- **Several agents and several models are resolved inside the harness.** Splitting
  work between agents, and choosing a model for each, is configured in the harness
  and not in the environment above it.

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
| Outside the repository | Must hold no project behavior. | User-level and machine-level configuration, environment configuration |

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
- Every agent that can be launched has an explicit model. Where a harness gives an
  agent with no model the model of the session that launched it, an expensive lead
  silently produces expensive workers.
- The agents a session may launch are a declared list. Anything outside the list is
  denied where the harness supports it.
- How deep agents may launch other agents is set explicitly.
- A definition describes a kind of work and the engine that runs it: model, effort
  and limits. Roles and tasks belong in skills and in the prompt the launching agent
  writes.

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

- Anything that must always hold is a test, a lint rule or a CI job. Instructions
  are advice to the model; a failing check is a fact.
- Checks do not depend on a harness to run.

### 9. User-level and machine-level configuration (outside the repository)

- No user-level instruction file, skill, agent definition, MCP server or plugin
  changes how the project behaves.
- What is there is a cache, a shared binary or a credential.

### 10. Environment configuration (outside the repository)

- The environment holds no project behavior: no model choice for the project's
  agents, no delegation rules, no project instructions.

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

- Spending limits and usage monitoring.
- Delegation between harnesses. There is no shared standard for it yet.

## Sources

- AGENTS.md: https://agents.md
- Agent Skills: https://agentskills.io
- Model Context Protocol: https://modelcontextprotocol.io
- Agent Client Protocol: https://agentclientprotocol.com
- Build Loop, "One AI Agent Harness Across Multiple Coding Tools": https://build-loop.com/posts/multi-tool-parity/
- Claude Code Handbook, "Portability": https://joeyyu23.github.io/claude-code-handbook/en/book3-architect/11-portability
