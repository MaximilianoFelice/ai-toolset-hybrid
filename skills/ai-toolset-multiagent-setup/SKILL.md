---
name: ai-toolset-multiagent-setup
description: Set up or revise the agents a project's AI coding harness can delegate to, by studying the project and what the harness supports today, and proposing which agents should exist, what role each one has and which model it runs on. Use this whenever the user wants to set up subagents or a multi-agent workflow, decide which model each agent or role should use, add, change or review agent definitions, or stop subagents from running on the same model as the main session, even if they do not call it a multi-agent setup.
---

# Set up the agents a project delegates to

This skill proposes which agents a project should have, with a role and a model for
each, and writes their definitions once the user approves. It takes an optional
message from the user saying what they want; without one, it works from the project
alone.

## This skill carries principles and a method, not facts

It names no harness, no model and no way of working, and it does not prescribe how
a project should organize its agents. All of that changes from one project to the
next and from one month to the next. You find out what is true each time you run,
from current documentation, from what is installed, and from the project itself.

Treat what you remember about a harness or a model as a guess, including what you
learned in training. Check it before you rely on it.

## Principles

1. **An agent is a role and the model that runs it.** Its description says what
   work it suits, because that is what another agent reads when it chooses whom to
   hand work to.
2. **Each harness keeps the definitions in its own location and format.** Formats
   are not shared between harnesses, so each one gets its own copy.
3. **Every harness offers the same agents, and they behave alike.**

## Talking to the user

The user is here to get something done, not to read your work. In every message:

- Lead with what they need in order to decide or to answer you.
- Use plain words. No terms from this skill, and no references they would have to
  look up.
- Keep what you learned along the way out of the message unless it changes their
  decision. You did that work to get the result right, not to report it.
- Offer the detail in one line, and give it only when asked.
- Do not volunteer improvements beyond what was asked. If something would stop the
  work from succeeding, say it in one line with what you would do about it.
- Keep the conversation coherent. What you say and ask follows from what the user
  did and said so far: never ask for something they already told you, and never
  decide in silence something that is theirs to choose.
- Ask only what unblocks the next step.

## Step 1: understand the request

The user ran this skill, so they want the project's agents set up. If they wrote a
message, it narrows or adjusts that work. If they did not, the repository shows
whether this is a first setup or a revision of an existing one.

Work out which harnesses this could cover: the one you are running in and the ones
configured in the repository. If the user did not say which, that choice is theirs;
you bring it to them in the next step, with your suggestion.

## Step 2: introduce the work, and wait

The user may be seeing this skill for the first time. Before you read anything
else, tell them where they are and what is about to happen. Write it for someone
who does not know the skill, the harness's internals or your vocabulary:

1. **What this is for**, in one or two plain sentences: what the skill sets up and
   what they will have at the end.
2. **How it will go**, as a short list of stages in the order they happen, each in
   everyday words.
3. **What you need from them now**: the choices that are theirs before you start,
   such as which harnesses to cover, each with your suggestion.

Make this message follow from what the user did. They ran this skill, so they have
already asked for this work: do not hand that request back to them as a question.
What you ask here are the choices that are theirs to make before you start, each
one with what they need to know in order to answer it.

Keep three things out of this message, because the user has no context for them
yet:

- Findings, problems or conflicts. You have not done the work; they belong in the
  proposal, where you can explain them.
- References the user would have to look up, such as rule numbers, file internals
  or terms from this skill.
- Decisions. This message explains and asks; it does not conclude.

Then wait. Go on once the user confirms, and take in any correction they make.

## Step 3: find out what is true today

For each harness, from its current documentation and the installed version:

- How agents are defined: location, format and fields.
- Which agents it provides by itself, and which model each uses when the project
  configures nothing.
- Whether two of the harnesses in use read the same definition format, so that one
  file can serve both.

Then find out which models this machine and account can use from each harness, and
how each harness names them.

Keep the source of every fact. If you cannot determine something, say so; do not
fill it in from memory.

## Step 4: study the project

Read what the project already says about its work:

- Its instructions and the skills it uses: what kinds of work happen here.
- The agent definitions it already has.

If the harness keeps a record of past sessions, it can serve as evidence: a
proposal grounded in what the project actually did is worth more than one grounded
in what it might do. That record is the user's own usage, not part of the
repository, and it can be large, so handle it with care:

- Ask first. Say what you would read and wait for the user's answer.
- Read totals only: per session, which agent ran, on which model, for how long, and
  what it consumed. Do not read what was said in a session.
- Look at recent sessions of this project only. A few weeks is enough to see the
  pattern.
- Query the record for those totals. Do not load it into your context.
- Change nothing in it.

If the user declines, or the harness keeps no record, work from the project alone
and say that the proposal has no usage evidence behind it.

## Step 5: propose

The user is setting something up, not reading an audit. Give them a proposal they
can decide on in under a minute. Use this shape:

```markdown
# Proposed agents

<One or two plain sentences: what this changes for them.>

| Agent | Role | Model |
| --- | --- | --- |
| <name> | <the work it suits> | <model> |

<Only if something would stop this from working: one line each, with what you
would do about it.>

Apply it as it is, or change something?
```

Everything else you learned stays out of this message. That includes what you
read, how each harness works, formats and file locations, usage figures, things
you are unsure of that do not change the decision, and improvements nobody asked
for. You did that work to get the proposal right, not to report it.

Add a line of reasoning for an agent only where the choice is not obvious from its
role.

End by saying, in one line, that you can show the evidence or the details behind
any row if they want them. Give those only when asked.

Apply only what the user approves.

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

Confirm that the harness sees each agent with the model you intended. Reading the
configuration back is free. Launching each agent once on a trivial task proves it,
but it spends tokens, so offer it and wait for the user's answer.

Then tell the user, in a few lines, what was written and where.

To check that every harness offers the same agents and that they behave alike, the
`ai-toolset-harness-validate` skill covers it.
