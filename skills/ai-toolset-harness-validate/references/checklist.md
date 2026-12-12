# Features to evaluate

One section per feature. Nothing here names a harness or states what one supports:
you find that out at run time (step 2 of the skill).

Each section has three parts:

- **Find out**: questions to answer from the harness's current documentation.
- **The rules ask**: what a repository that follows the standard looks like.
- **Drift to look for**: the usual ways a repository departs from it.

## 1. Instructions

Find out:
- Which instruction files does the harness read today, at project scope and at user
  scope?
- Does it read the shared instruction file natively?

The rules ask:
- One instruction source in the repository, in the shared format.
- A harness that does not read it natively reaches it through a link.

Drift to look for:
- A second instruction file with content of its own.
- A link the harness no longer needs.
- Text that only one harness can follow: names of its tools, its commands, its
  invocation syntax.

## 2. Skills

Find out:
- Which folders does the harness load skills from today, at project scope and at
  user scope?
- Does it read the shared skills folder natively?

The rules ask:
- Skills in the shared format, in the shared folder.
- A harness that does not read that folder reaches it through a link.
- The installed set is recorded, so that another machine installs the same one.

Drift to look for:
- A skill that exists only in a harness-specific folder.
- A link the harness no longer needs.
- A skill that depends on one harness's hooks or plugins.
- Skills loaded from user level that change how the project behaves.

## 3. Tool servers

Find out:
- Where does the harness register tool servers at project scope?
- Is there a shared registration format today, and does the harness read it?

The rules ask:
- The project's servers are registered in the repository.
- Every harness configured in the repository reaches the same set.
- No secret is written in a configuration file.

Drift to look for:
- A server registered only at user level.
- A server one harness has and another lacks.

## 4. Subagents

Find out:
- Where do agent definitions live, and in what format?
- Which model does an agent get when none is set?
- Can the launching agent override the model, and can that be prevented?
- How does the harness restrict which agents may be launched, and how deep?
- Which limits can it set per agent?
- Is there a shared definition format today?

The rules ask:
- Every agent that can be launched has an explicit model, the built-in ones
  included.
- The agents a session may launch are a declared list.
- The depth of delegation is set explicitly.
- A definition describes a kind of work and the engine that runs it. Roles and
  tasks belong in skills and in the prompt the launching agent writes.
- Without a shared format, each harness has its own copy, in its own folder.

Drift to look for:
- An agent that silently takes the model of the session that launched it.
- Definitions kept in a folder that another harness reads with another format.
- Two harnesses offering different sets of agents, or the same agent on engines
  that are not equivalent.

## 5. Permissions and sandboxing

Find out:
- How does the harness limit what an agent may do: rules per tool, a sandbox, an
  approval policy?
- Where is that configured at project scope?

The rules ask:
- The intent is written once, in the shared instructions, in plain words.
- Each harness encodes that intent in its own configuration, in the repository.

Drift to look for:
- Something one harness allows that the stated intent forbids.
- A limit that exists in one harness's configuration and nowhere in words.

## 6. Hooks

Find out:
- Does the harness run hooks, on which events, and where are they registered?

The rules ask:
- The script a hook runs lives in the repository and is the same for every harness.
- A rule a hook enforces also exists as a check (feature 8).

Drift to look for:
- Logic written inside one harness's hook registration.
- A rule that holds only when one harness runs.

## 7. Plugins and extensions

Find out:
- What does the harness load for this project beyond skills and tool servers?
- Can a skill or a tool server do the same job today?

The rules ask:
- A harness-only extension is used when nothing shared can do the job.
- Each one in use is recorded as an accepted difference.

Drift to look for:
- A plugin doing what a skill or a tool server now can.
- A plugin nobody recorded.

## 8. Checks

Find out:
- Which tests, lint rules and CI jobs does the repository have?

The rules ask:
- Anything that must always hold is a check. Instructions are advice to the model;
  a failing check is a fact.
- Checks run without a harness.

Drift to look for:
- A rule worded as "always" or "never" in the instructions with no check behind it.

## 9. User-level and machine-level configuration

Find out:
- Which user-level and machine-level locations does the harness read today?

The rules ask:
- Nothing there changes how this project behaves.

Drift to look for:
- Instructions, skills, agent definitions, tool servers or plugins at user level
  that a teammate would not have.

Never create, edit or remove a file outside the repository without the user's
approval for that file.

## 10. Environment configuration

Find out:
- Is an application above the harness in use, and what does it configure?

The rules ask:
- It holds no model choice, delegation rule or instruction for this project.

Drift to look for:
- Project behavior that exists only in the environment's settings.

## 11. Anything else the harness offers

For each configurable feature you found that is not listed above:

- Is there a shared format for it today? Then rule 1 applies.
- If not, rule 2 applies: one copy per harness, behaving alike.
- If only this harness has it, record it as an accepted difference.

Report it under "Not in the standard yet".
