---
name: ai-toolset-multiagent-setup
description: Set up or revise the agents a project's AI coding harness can delegate to, by studying the project and what the harness supports today, and proposing which agents should exist and which model each one runs on. Use this whenever the user wants to set up subagents or a multi-agent workflow, decide which model each agent or role should use, add, change or review agent definitions, reduce what delegated work costs, or stop subagents from running on the same model as the main session, even if they do not call it a multi-agent setup.
---

# Set up the agents a project delegates to

This skill proposes the set of agents a project's harness can delegate work to, and
writes their definitions once the user approves. It takes an optional message from
the user saying what they want; without one, it works from the project alone.

## This skill carries principles and a method, not facts

It names no harness, no model and no way of working. All of that changes: harnesses
gain features, models are replaced, and each project delegates differently. You
find out what is true each time you run, from current documentation, from what is
installed, and from the project itself.

Treat what you remember about a harness or a model as a guess, including what you
learned in training. Check it before you rely on it.

## Principles

1. **The agent that delegates decides.** It knows the task, so it judges how hard
   the work is and picks who does it. What a project defines is the set to pick
   from, not the assignment.
2. **An agent is a kind of work and the engine that runs it.** The engine is a
   model, an effort level and limits. Its description is what the delegating agent
   reads to choose, so it says what work the agent suits.
3. **Nothing gets an engine by accident.** That includes the agents a harness
   provides by itself: each one that can be launched has an engine someone chose.
4. **The set is small.** Every agent is one more thing the delegating agent has to
   weigh. Add one only when the project has work that the existing ones fit badly.
5. **Every harness offers the same set.** Each harness keeps the definitions in its
   own location and format, and they behave alike.

## Step 1: understand the request

Read the user's message, if there is one. Work out what they want: a first setup, a
change to an existing one, or a review.

Decide which harnesses this covers. If the user did not say, suggest the one you
are running in and the ones configured in the repository, and ask them to confirm.

## Step 2: say what you will do, and wait

Before reading documentation or studying the project, tell the user your plan in a
few lines:

- what you understood they want;
- which harnesses you will cover;
- what you will read: the vendor's documentation, the project's instructions,
  skills and agent definitions, and whether you would like to look at the record
  of past sessions;
- that you will come back with a proposal, and write nothing until they approve
  it.

Then wait. Go on once the user confirms, and take in any correction they make to
the plan. The plan is cheap to change now and expensive to change after the work
is done.

## Step 3: find out what is true today

For each harness, from its current documentation and the installed version:

- How agents are defined: location, format and fields.
- Which agents it provides by itself, and which engine each gets when the project
  configures nothing.
- What it can enforce and what it can only suggest: which agents may be launched
  and by whom, how deep delegation may go, limits per agent, and whether the
  launching agent can override an agent's engine.
- Whether two of the harnesses in use read the same definition format, so that one
  file can serve both.

Then find out which models this machine and account can use from each harness, and
how each harness names them.

Keep the source of every fact. If you cannot determine something, say so; do not
fill it in from memory.

## Step 4: study the project

Read what the project already says about its work:

- Its instructions and the skills it uses: what kinds of work happen here, and how
  work is handed from one agent to another.
- The agent definitions it already has.
- Anything that tells agents which engine to use or how to delegate. If it
  contradicts what you are about to propose, the user needs to know.

If the harness keeps a record of past sessions, it can serve as evidence: a
proposal grounded in what the project actually did is worth more than one grounded
in what it might do. That record is the user's own usage, not part of the
repository, and it can be large, so handle it with care:

- Ask first. Say what you would read and wait for the user's answer.
- Read totals only: per session, which agent ran, on which engine, for how many
  steps, and what it consumed. Do not read what was said in a session.
- Look at recent sessions of this project only. A few weeks is enough to see the
  pattern.
- Query the record for those totals. Do not load it into your context.
- Change nothing in it.

If the user declines, or the harness keeps no record, work from the project alone
and say that the proposal has no usage evidence behind it.

## Step 5: propose

Propose the agents the project should have. For each one:

| Field | What to say |
| --- | --- |
| Name and description | The kind of work it suits, written for the agent that will choose |
| Engine | Model and effort, and why this one for this work |
| Limits | What stops it from running without end, where the harness supports it |
| Delegation | Which agents may launch it, and which it may launch |

Cover the agents the harness provides by itself. Either give each an engine or
propose that it cannot be launched.

For each harness, say plainly which parts of the proposal the harness enforces and
which parts are only advice to the model. A limit the user believes in and the
harness does not enforce is worse than no limit.

Say what you do not know. Whether a cheaper engine does a given kind of work well
enough is usually something to try, not something to assert; suggest how to try it.

If something in the project works against the proposal, describe it and suggest how
the user could resolve it. Leave the choice to them.

Then ask what to apply. Apply only what the user approves.

## Step 6: apply

Write each definition in each harness's own location and format. Where two
harnesses read the same format, use one file and a relative link; otherwise write a
copy for each.

Keep to these limits:

- Do not delete content. Move it, and say where it went.
- Do not create, edit or remove a user-level or machine-level file unless the user
  approves that specific file.
- Follow the repository's own rules for branches, commits and pull requests. If it
  has none, leave the changes uncommitted and say so.

## Step 7: check

Confirm that the harness sees each agent with the engine you intended. Reading the
configuration back is free. Launching each agent once on a trivial task proves it,
but it spends tokens, so offer it and wait for the user's answer.

Then tell the user what was written, what the harness enforces, and what remains
advice.

To check that every harness now offers the same set and behaves alike, the
`ai-toolset-harness-validate` skill covers it.
