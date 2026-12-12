# ai-toolset-hybrid

A standard for multi-harness AI coding setups (`docs/standard.md`) and the skill
that validates a repository against it
(`skills/ai-toolset-harness-validate/`).

## Rules for changes

- The standard is the source. `references/checklist.md` mirrors its feature list:
  when a feature or a requirement changes in one, change the other in the same
  commit.
- The skill carries rules and a method, not facts about a harness. Do not add a
  path, a version, a default or a behavior of a specific harness to the skill or to
  the checklist. The model finds those at run time, from current documentation, so
  that the skill does not go stale when a harness changes.
- The checklist stays generic: it asks what to find out, it does not answer it.
- Documents, skill text and commit messages are in English.
