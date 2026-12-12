# ai-toolset-hybrid

A standard for multi-harness AI coding setups (`docs/standard.md`) and the skills
that apply it (`skills/`).

## Rules for changes

- The standard is the source. `references/checklist.md` mirrors its feature list:
  when a feature or a requirement changes in one, change the other in the same
  commit.
- A skill carries rules and a method, not facts. Do not add a path, a version, a
  default, a model name, or the name or behavior of a specific harness or way of
  working to a skill or to the checklist. The model finds those at run time, from current documentation, so
  that a skill does not go stale when a harness or a model changes.
- The checklist stays generic: it asks what to find out, it does not answer it.
- Documents, skill text and commit messages are in English.
- A skill does what was asked of it and nothing more. Do not add a requirement, a
  check or a design decision that the request did not include.
- A skill's messages to the user are short and in plain words: an introduction for
  someone who has never seen it, then a result they can decide on in under a
  minute. Detail is offered, and given only on request.
