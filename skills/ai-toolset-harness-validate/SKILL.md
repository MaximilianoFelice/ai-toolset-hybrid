---
name: ai-toolset-harness-validate
description: Validate that a repository's AI coding harness setup follows the hybrid AI toolset standard, feature by feature (instructions, skills, MCP servers, subagents, permissions, hooks, plugins, checks, user-level configuration), and propose fixes that follow the standard. Use this whenever the user asks to validate, audit, check or set up a harness such as OpenCode, Claude Code, Codex, Cursor or Gemini CLI, to add a new harness to a project, to make a repository work with several harnesses, or to check that subagents do not inherit an expensive model, even if they do not mention the standard by name.
---

# Validate a harness against the hybrid AI toolset standard

A repository that follows the standard behaves the same whichever harness works in
it. This skill checks one harness at a time against that standard, reports what
holds and what does not, and offers fixes the user can accept or refuse.

The standard is in `docs/standard.md` of the `ai-toolset-hybrid` repository. This
skill carries what it needs in two files:

- `references/checklist.md`: the items to check, one section per feature. Read it
  before step 2.
- `references/harnesses.md`: where each known harness reads each feature. Read the
  section for the harness under review.

## Step 1: decide which harness to validate

If the user named a harness, validate that one.

If they did not, suggest one and ask them to confirm before going on:

1. The harness you are running in. You usually know it from your own instructions.
2. The harnesses configured in the repository. The marker table in
   `references/harnesses.md` shows how to recognize them.

Say what you found and what you suggest, in one or two lines. If several harnesses
are configured, ask whether to validate one or all of them, and validate them one
after another, never mixed in one pass.

A harness that is not in `references/harnesses.md` can still be validated. Look up
in its current documentation where it reads each feature, at project scope and at
user scope, and tell the user which paths you took from the documentation.

## Step 2: walk the checklist

This step only reads. Change nothing yet.

1. Read `.agents/harness-exceptions.md` if it exists. A difference listed there is
   accepted, not a gap.
2. Go through `references/checklist.md` feature by feature, in order. For each
   feature, find where this harness reads it, then check each item.
3. Give every item one status: pass, gap, accepted, unsupported or unknown. Name
   the file or setting that shows it.
4. Where an item compares harnesses and another one is configured in the
   repository, compare what each would do, not whether the files look alike. Two
   harnesses never share a format for these features, so equal behavior is the
   target.

Report "unknown" when you cannot tell. A wrong "pass" hides a gap, and the user
will not look there again.

Check the harness that actually runs. Some harnesses run another vendor's model
through their own runtime and then ignore that vendor's configuration files; the
notes in `references/harnesses.md` say when.

Read only what an item needs. Configuration files are small; do not load large
files or whole folders to answer a yes-or-no question.

## Step 3: report

Use this structure, and keep it short enough to read in one screen per harness:

```markdown
# Harness validation: <harness> in <repository>

Result: <n> pass, <n> gaps, <n> accepted, <n> unsupported, <n> unknown.

| Feature | Status | Evidence |
| --- | --- | --- |
| 1. Instructions | pass | `CLAUDE.md` links to `AGENTS.md` |
| 4. Subagents | gap | `general` has no model: it inherits the session's |

## Gaps
One line per gap: what is wrong and what it causes.

## Unknown
One line per item: what you would need to decide it.
```

List a feature once, with its worst item. Put the detail of each gap below the
table.

## Step 4: propose fixes

For each gap, propose a fix that follows the standard. The "Typical fix" line under
each feature in the checklist is the starting point. For each proposal, say:

- which files it creates, changes or moves;
- what will behave differently afterwards;
- which rule of the standard it satisfies.

Then ask which ones to apply. Apply only those the user approves.

Keep to these limits, because each protects something the user cannot easily get
back:

- Do not delete content. Move it, and say where it went.
- Do not create, edit or remove a user-level or machine-level file unless the user
  approves that specific file. Those files affect every other project.
- Make links relative, so that they survive a clone to another path.
- For an "unsupported" item, propose a row in `.agents/harness-exceptions.md` with
  the reason, not a workaround that only one harness could run.
- Follow the repository's own rules for branches, commits and pull requests. If it
  has none, leave the changes uncommitted and say so.

After applying fixes, check the affected features again and report the new status.
