# Contributing to JFMSU

Thank you for your interest in JFMSU.

## Proposing a directive

1. Open an issue with the **Directive proposal** template.
2. Show a task where a baseline agent picks a simple solution that will not scale.
3. Show the uplifted solution.

## Pull request rules

- Each new directive needs a row in a decision table in `skills/jfmsu/SKILL.md`.
- Each new directive needs at least one phrase from the justification lexicon.
- Do not weaken the **Hard limits** section. PRs that add destructive or insecure behaviour are
  closed.
- Keep `SKILL.md` under 500 lines. Put long templates in `skills/jfmsu/references/`.
- Bump the version in `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, and
  `CHANGELOG.md`.
