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

- Run tests: `python3 -m unittest discover -s tests -t .`
- Python 3, standard library only.
- User documentation: `docs/user-guide.md`. Changelog: `CHANGELOG.md`.

## Agent limits

- Autonomy, approvals, topology and checkpoints are in `handbook.settings.json` (`agents`).

## Corrections

- None yet.
