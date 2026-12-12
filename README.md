# ai-toolset-hybrid

A standard for setting up a repository so that several AI coding harnesses can work
in it and behave the same way, and a skill that checks a repository against it.

Status: draft.

## What is here

- [`docs/standard.md`](docs/standard.md): the standard. Four rules and the features
  they apply to.
- [`skills/ai-toolset-harness-validate/`](skills/ai-toolset-harness-validate/): a
  skill that validates one harness against the standard, feature by feature, and
  proposes fixes.

## Install the skill

```bash
npx skills add MaximilianoFelice/ai-toolset-hybrid
```

The skill is installed in `.agents/skills/`. A harness that reads another folder
needs a link to it; the standard explains why.

## Use it

Ask your agent to validate a harness:

```text
/ai-toolset-harness-validate opencode
```

Without a harness name, the skill suggests one from the environment and asks you to
confirm. It then:

1. walks the checklist for that harness and reports each feature as pass, gap,
   accepted, unsupported or unknown;
2. proposes a fix for each gap;
3. applies only the fixes you approve.

It does not change anything before you approve it.
