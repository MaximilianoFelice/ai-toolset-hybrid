# Checklist

One section per feature of the standard. The checklist is generic: it does not name
a harness. For each feature, first find where the harness under review reads it
(see `harnesses.md`, or the vendor's documentation), then check the items.

Every item ends in one status:

| Status | Use it when |
| --- | --- |
| pass | The requirement holds. Name the file that shows it. |
| gap | The requirement does not hold. |
| accepted | It does not hold, and `.agents/harness-exceptions.md` lists it. |
| unsupported | The harness has no way to do this. Propose recording it as an accepted difference. |
| unknown | You could not determine it. Say what you would need. |

## 1. Instructions

1. `AGENTS.md` exists at the repository root.
2. The harness loads it: either it reads `AGENTS.md` itself, or its own instruction
   file is a link to `AGENTS.md`.
3. No second instruction file has content of its own. Check that a harness-specific
   file is a link, not a copy.
4. The text names no harness-specific tool, command or invocation syntax.

Typical fix: move the content into `AGENTS.md` and replace the other file with a
relative link.

## 2. Skills

1. Skills live in `.agents/skills/<name>/SKILL.md`.
2. The harness finds them: either it reads `.agents/skills/` itself, or its own
   skills folder is a link to it.
3. No skill exists only in a harness-specific folder.
4. A lockfile records the installed skills.
5. No skill depends on one harness's hooks or plugins.

Typical fix: move the skill folders to `.agents/skills/` and link the harness folder
to it.

## 3. MCP servers

1. List the servers registered in the harness's project configuration.
2. None of the project's servers is registered only at user level.
3. If another supported harness is configured in this repository, both register the
   same set of servers.
4. No secret is written in the file.

Typical fix: copy the missing registrations into the harness's project file, in its
format, and move user-level registrations into the repository.

## 4. Subagents

1. Agent definitions are in the harness's own project folder, in its own format.
2. Every agent that can be launched has an explicit model. Include the built-in
   generic agents: they inherit the launching session's model unless configured.
3. The agents a session may launch are a declared list, and the rest are denied, if
   the harness supports it.
4. The depth at which agents may launch other agents is set explicitly.
5. Definitions describe a kind of work and an engine, not a role or a task.
6. If another supported harness is configured, both offer the same set of agents
   with equivalent models.

Typical fix: add a definition for each built-in generic agent that sets its model,
and add the allow list.

## 5. Permissions and sandboxing

1. `AGENTS.md` states, in plain words, what an agent may not do here.
2. The harness's project configuration encodes each of those statements.
3. Nothing is allowed in the harness configuration that the statement forbids.

Typical fix: write the missing statement in `AGENTS.md`, then encode it in the
harness's permission or sandbox configuration.

## 6. Hooks

1. Each hook runs a script kept in the repository.
2. The same script is registered in every supported harness that has hooks.
3. Each rule a hook enforces also exists as a check (feature 8).

Typical fix: extract the logic into a script in the repository and register that
script in each harness.

## 7. Plugins

1. List the plugins the harness loads for this project.
2. Each one does something a skill or an MCP server cannot.
3. Each one is listed in `.agents/harness-exceptions.md`.

Typical fix: replace the plugin with a skill or an MCP server, or record it.

## 8. Checks

1. Each rule in `AGENTS.md` worded as "always" or "never" has a test, a lint rule or
   a CI job behind it, or the report names it as advice only.
2. The checks run without a harness.

Typical fix: add the check, or reword the rule so that it does not claim to be
enforced.

## 9. User-level and machine-level configuration

1. Look in the harness's user-level locations for instructions, skills, agent
   definitions, MCP servers and plugins.
2. Nothing found there changes how this project behaves.

Typical fix: move it into the repository. Never delete or edit a user-level file
without the user's explicit approval for that file.

## 10. Environment configuration

1. If an environment above the harness is in use, look at its configuration.
2. It holds no model choice, delegation rule or instruction for this project.

Typical fix: move the behavior into the harness's project configuration.
