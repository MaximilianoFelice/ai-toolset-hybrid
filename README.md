# ai-toolset-hybrid

A standard for repositories that several AI coding harnesses work in, and two
skills: one checks a repository against the standard, the other sets up the agents
a project delegates to.

> Status: draft 0.1.

## Why

Harnesses such as OpenCode, Claude Code, Codex, Cursor and Gemini CLI share two file
formats: `AGENTS.md` for instructions and `SKILL.md` for skills. Everything else
(MCP servers, subagents, permissions, hooks, plugins) is configured differently in
each one. A project set up for one harness behaves differently in the next, and
nobody notices until it costs something.

The [standard](docs/standard.md) says what must be shared, what must be replicated
per harness, and how to record the differences that cannot be removed. The skill
checks one harness at a time against it.

## Skills

| Skill | What it does |
| --- | --- |
| `ai-toolset-harness-validate` | Checks one harness against the standard, feature by feature, and proposes fixes |
| `ai-toolset-multiagent-setup` | Studies the project and proposes which agents it should delegate to, and on which model each runs |

Both carry rules and a method, and no facts about any harness or model. They find
those out each time they run. Both tell you what they are about to do and wait for
your go before they start, and neither changes a file without your approval.

## Run a skill

The examples use `ai-toolset-harness-validate`. The other skill runs the same way,
with its own name.

### Without installing (recommended)

```bash
npx skills use MaximilianoFelice/ai-toolset-hybrid@ai-toolset-harness-validate
```

This downloads the skill to a temporary folder and prints a prompt. Give that prompt
to your agent, with the harness you want to validate:

```bash
npx skills use MaximilianoFelice/ai-toolset-hybrid@ai-toolset-harness-validate | claude
```

To start an agent with it directly, add `--agent <name>`.

From inside a session that is already running, ask the agent to do it:

```text
Run `npx skills use MaximilianoFelice/ai-toolset-hybrid@ai-toolset-harness-validate`
and follow the prompt it prints. Validate OpenCode.
```

Nothing is added to your repository. A validation runs now and then, and a skill
installed in a project adds its description to every session, so running it on
demand is the better fit.

### Installed in a project

```bash
npx skills add MaximilianoFelice/ai-toolset-hybrid
```

The skill is installed in `.agents/skills/` and recorded in `skills-lock.json`. Then
call it by name:

```text
/ai-toolset-harness-validate opencode
```

The `skills` CLI collects anonymous usage data. Set `DISABLE_TELEMETRY=1` to turn it
off.

## What the validation does

1. **Chooses the harness.** It uses the one you name. Without a name, it suggests
   one from the environment and asks you to confirm.
2. **Tells you its plan and waits.** What it will validate and what it will read.
   It goes on once you confirm or correct it.
3. **Finds out what is true today.** It reads the harness's current documentation
   for the installed version: what it supports, where it reads each thing, and
   which shared formats it now reads natively.
4. **Evaluates the drift.** Feature by feature, it reports pass, gap, outdated,
   accepted, unsupported or unknown, with the file that shows it and the sources it
   read. This step only reads.
5. **Proposes fixes.** One per gap, each following the standard, preferring what
   the harness supports natively. It applies only the ones you approve.

The skill carries the rules and the method, and no facts about any harness. When a
harness gains a feature, the next run finds it; a workaround that is no longer
needed is reported as outdated.

## What it checks

The table describes the shared formats known today. The skill checks it again on
every run.

| # | Feature | How it is kept equal between harnesses |
| --- | --- | --- |
| 1 | Instructions | Shared: `AGENTS.md`, other file names link to it |
| 2 | Skills | Shared: `.agents/skills/`, other folders link to it |
| 3 | MCP servers | Translated: the same list, registered in each harness's file |
| 4 | Subagents | Replicated: one copy per harness, behaving alike |
| 5 | Permissions and sandboxing | Replicated: one intent in `AGENTS.md`, encoded per harness |
| 6 | Hooks | Replicated: one script, registered per harness |
| 7 | Plugins | Harness-only: recorded as an accepted difference |
| 8 | Checks | Owned by the repository: tests, linting, CI |
| 9 | User-level configuration | Compared like the rest |
| 10 | Environment configuration | Configures each harness alike |

Differences a harness cannot avoid are recorded in `.agents/harness-exceptions.md`
in the validated repository. The skill reports those as accepted.

## Repository layout

```text
docs/standard.md                              The standard
skills/ai-toolset-harness-validate/
  SKILL.md                                    The validation skill
  references/checklist.md                     What to find out and evaluate, per feature
skills/ai-toolset-multiagent-setup/
  SKILL.md                                    The agent setup skill
```

## License

[MIT](LICENSE).
