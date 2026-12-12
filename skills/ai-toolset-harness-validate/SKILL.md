---
name: ai-toolset-harness-validate
description: Validate that a repository's AI coding harness setup follows the hybrid AI toolset standard, feature by feature (instructions, skills, MCP servers, subagents, permissions, hooks, plugins, checks, user-level configuration), by researching what the harness supports today, and propose fixes that follow the standard. Use this whenever the user asks to validate, audit, check or set up a harness such as OpenCode, Claude Code, Codex, Cursor or Gemini CLI, to add a new harness to a project, or to make a repository work with several harnesses and behave the same in each, even if they do not mention the standard by name.
---

# Validate a harness against the hybrid AI toolset standard

A repository that follows the standard behaves the same whichever harness works in
it. This skill checks one harness at a time, reports the drift, and offers fixes
the user can accept or refuse.

## This skill carries rules and a method, not facts

Harnesses change every few weeks. A path, a default or a missing feature that was
true last month may be false today. So this skill tells you nothing about any
particular harness. You find that out each time you run, from the harness's current
documentation and from what is installed.

Treat what you remember about a harness as a guess, including what you learned in
training. Check it before you judge. If a harness gained native support for
something, the right answer today is to use it, and yesterday's workaround is now
drift.

## The rules

These are stable. Everything else is found at run time.

1. **Shared where a shared format exists.** One source in the repository. A harness
   that reads the shared format natively needs nothing more. A harness that does
   not reaches it through a link from the location it does read, never a copy.
2. **Replicated where none exists.** Each harness is configured in its own format so
   that it behaves like the others.
3. **A difference is fixed, or recorded with its reason.** Accepted differences are
   listed in `.agents/harness-exceptions.md` in the repository.

The shared formats the standard knows of are `AGENTS.md` for instructions and
`SKILL.md` under `.agents/skills/` for skills. That list is a snapshot: confirm it,
and look for features that have gained a shared format since.

## Step 1: decide which harness to validate

If the user named a harness, validate that one.

If they did not, suggest one and ask them to confirm:

1. The harness you are running in. You usually know it from your own instructions.
2. The harnesses configured in the repository. Look at the configuration files and
   folders at its root and work out which harness each belongs to.

If several are configured, ask whether to validate one or all, and validate them
one after another.

## Step 2: introduce the work, and wait

The user may be seeing this skill for the first time. Before you read anything
else, tell them where they are and what is about to happen. Write it for someone
who does not know the skill, the harness's internals or your vocabulary:

1. **What this is for**, in one or two plain sentences: what the validation checks
   and what they will have at the end.
2. **How it will go**, as a short list of stages in the order they happen, each in
   everyday words. Say that the first stages only read, and that any change comes
   later, one by one, for their approval.
3. **What you need from them now**: the few things only they can answer, such as
   which harness to validate.

Keep three things out of this message, because the user has no context for them
yet:

- Findings, problems or conflicts. You have not done the work; they belong in the
  report, where you can explain them.
- References the user would have to look up, such as rule numbers, file internals
  or terms from this skill.
- Decisions. This message explains and asks; it does not conclude.

Then wait. Go on once the user confirms, and take in any correction they make.

## Step 3: find out what is true today

Do this before looking at the repository, so that you judge it against the present
and not against memory.

1. **Version.** Find the installed version of the harness, if it is installed.
2. **Documentation.** Read the vendor's current documentation for that version. For
   each feature in `references/checklist.md`, answer the questions under "Find out".
3. **Shared formats.** For each feature, find out whether a cross-harness format
   exists today and whether this harness reads it natively.
4. **New features.** List what else this harness lets a project configure that the
   checklist does not mention. Each one is a feature to evaluate with the same
   rules.

Keep the source of every fact: the URL, and the version or date. They go in the
report, so that the user can check them.

If you cannot reach the documentation, say so and mark the affected items unknown.
Do not fill the gap from memory.

## Step 4: evaluate the drift

This step only reads. Change nothing yet.

Read `.agents/harness-exceptions.md` if it exists, then go through
`references/checklist.md` feature by feature. For each one, compare three things:
what the rules ask, what the harness supports today, and what the repository does.

Give each feature one status:

| Status | Use it when |
| --- | --- |
| pass | The rules hold. |
| gap | The rules do not hold. |
| outdated | A workaround is in place that the harness no longer needs. |
| accepted | The rules do not hold, and the exceptions file lists it. |
| unsupported | The harness has no way to do this today. |
| unknown | You could not determine it. |

Where another harness is configured in the repository, find out what is true today
for that one too, and compare what each would do. The formats differ, so compare
behavior, not files.

Check the harness that actually runs. A harness may run another vendor's model
through its own runtime and ignore that vendor's configuration files.

Report "unknown" when you cannot tell. A wrong "pass" hides a gap, and the user
will not look there again.

## Step 5: report

```markdown
# Harness validation: <harness> <version> in <repository>

Result: <n> pass, <n> gaps, <n> outdated, <n> accepted, <n> unsupported, <n> unknown.

| Feature | Status | Evidence |
| --- | --- | --- |
| <feature> | <status> | <file or setting in the repository> |

## Gaps and outdated workarounds
One line each: what is wrong and what it causes.

## Not in the standard yet
Features this harness offers that the checklist does not cover, and how the rules
apply to each.

## Sources
The documentation pages read, with version or date.
```

## Step 6: propose fixes

For each gap and each outdated workaround, propose a fix that follows the rules.
Prefer, in this order:

1. what the harness supports natively today;
2. a shared format, with a link where the harness does not read it;
3. a copy in the harness's own format;
4. a row in `.agents/harness-exceptions.md`, when the harness cannot do it.

For each proposal, say which files it creates, changes or moves, what will behave
differently, and which rule it satisfies. Then ask which ones to apply, and apply
only those.

Keep to these limits, because each protects something the user cannot easily get
back:

- Do not delete content. Move it, and say where it went.
- Do not create, edit or remove a user-level or machine-level file unless the user
  approves that specific file. Those files affect every other project.
- Make links relative, so that they survive a clone to another path.
- Follow the repository's own rules for branches, commits and pull requests. If it
  has none, leave the changes uncommitted and say so.

After applying fixes, evaluate the affected features again and report the new
status.

If you found a feature or a shared format that the standard does not know of, tell
the user, so that the standard can be updated.
