# AGENTS.md template

Copy the block below to `AGENTS.md` in the root of each repository and fill in the bracketed parts. Keep it short: it points to the handbook and records only what is specific to this repository. Everything here applies to people too; many teams link it from `CONTRIBUTING.md`.

````markdown
# Instructions for contributors and agents

This repository follows the Software Engineering Handbook 0.x:
https://radsarv.github.io/software-engineering-handbook/v0/

## Start here

1. Read `handbook.settings.json` in this repository (and the nearest one above the files you change). Its values override user-level settings; settings set nowhere use the handbook defaults.
2. Read the handbook's compact rule index:
   https://radsarv.github.io/software-engineering-handbook/v0/rule-index-compact.html
3. Name the task type and open its card; read the rules the card lists. Open other rules by ID only when they apply.
4. Before saying a change is done, run the checks below and walk through the review checklist.

## This repository

- Build: `[command]`
- Run tests: `[command]`
- Lint and format: `[command]`
- Architecture document: `[link]`
- Requirements: `[link or path]`

## Agent limits

- Autonomy, approvals, topology and checkpoints are in `handbook.settings.json` (`agents`); see the handbook's "Working with agents" part.
- [How they are enforced here, for example: agents have no push credentials; branch protection requires a human review.]

## Rules that are enforced automatically

- [For example: formatting and lint run in a pre-commit hook and in CI; do not skip them.]

## Corrections

Repeated review comments, recorded so they are not needed a third time (REV-07). Move a line into tooling when a tool can check it.

- [Date] [The correction, in one imperative sentence, with the rule ID it applies.]
````

When the corrections section grows long, turn its lines into checks ([GATE-01](../automated-gates.md#gate-01--enforce-must-hold-rules-with-tools-not-instructions)) or propose them as handbook rules.
