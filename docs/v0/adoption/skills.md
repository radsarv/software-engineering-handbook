# Agent skills

Many agent tools load **skills**: folders with a `SKILL.md` file whose front matter (`name`, `description`) tells the agent when to use it. The handbook publishes its task cards as skills in this format, generated from the cards so they never drift from the handbook.

| Skill | Use it for |
| --- | --- |
| `handbook` | Every task: reading settings, finding rules, respecting agent limits, the handoff report |
| `handbook-<task>` | One per [task card](../work/README.md), for example `handbook-bug-fix` or `handbook-release` |

## Installing

1. Copy the folders under [`docs/v0/skills/`](https://github.com/radsarv/software-engineering-handbook/tree/main/docs/v0/skills) of the handbook repository into the folder your agent tool loads skills from, at the project or user level. Check the tool's documentation for the folder name.
2. Copy only the skills for the kinds of work the project does, to keep what the agent loads small.
3. Record the handbook version you copied, and replace the skills when you update `handbookVersion`.

Links inside the skills point to the published handbook, so they work wherever the skills are installed. Roles ([AGT-06](../agents/collaboration.md#agt-06--give-each-agent-one-role-with-a-defined-scope)) map to these skills through their task cards. Project-specific instructions belong in the project's `AGENTS.md` ([template](templates/agents.md)), not in edited copies of the skills.
