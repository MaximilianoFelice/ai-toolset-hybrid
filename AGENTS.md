# ai-toolset-hybrid

A standard for multi-harness AI coding setups (`docs/standard.md`) and the skill
that validates a repository against it
(`skills/ai-toolset-harness-validate/`).

## Rules for changes

- The standard is the source. `references/checklist.md` mirrors its feature list:
  when a feature or a requirement changes in one, change the other in the same
  commit.
- `references/harnesses.md` states facts about products that change quickly. Every
  harness section says what it was checked against and when. Add a path or a
  behavior only after reading the vendor's documentation or testing it, and say
  which.
- The checklist stays generic. Harness names belong in `references/harnesses.md`
  only.
- Documents, skill text and commit messages are in English.
