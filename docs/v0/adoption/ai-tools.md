# Using the handbook with any AI tool

Every agent tool has its own instruction files, settings, skills folders and permission system, and they change with every release. Instead of keeping a guide per tool, ask the tool itself: it knows its current features better than any handbook page. Give it the prompt below once at user level and once in each project.

```mermaid
flowchart LR
    P["Setup prompt"] --> T["Your AI tool"]
    T --> U["User level:<br/>its user instruction file,<br/>your user-level settings"]
    T --> R["Project level:<br/>AGENTS.md and any file<br/>the tool needs to read it"]
    T --> L["Its permission rules<br/>for the agents settings"]
    U & R --> H["Handbook + handbook.settings.json"]
```

## The setup prompt

Paste this into the tool, in the repository you want to set up. Review what it proposes before you let it change anything.

```text
I want you to follow the Software Engineering Handbook in my work:
https://radsarv.github.io/software-engineering-handbook/v0/
Read these pages first:
- User-level setup: https://radsarv.github.io/software-engineering-handbook/v0/adoption/user-level-setup.html
- AGENTS.md template: https://radsarv.github.io/software-engineering-handbook/v0/adoption/templates/agents.html
- Project settings: https://radsarv.github.io/software-engineering-handbook/v0/settings.html
- Working with agents: https://radsarv.github.io/software-engineering-handbook/v0/agents/
- Agent skills: https://radsarv.github.io/software-engineering-handbook/v0/adoption/skills.html

Then, based on your own current documentation and features, tell me:

1. User level (every project): which file or setting you read for my personal instructions, where it is, and the exact text to put there so that you follow the handbook in every project and read my user-level handbook.settings.json before each project's settings.
2. Project level (this repository): whether you read AGENTS.md. If you do, the AGENTS.md content from the template, filled in for this repository (build, test and lint commands, where the architecture document and requirements are). If you do not, which file you read instead and how to make it point to AGENTS.md, so other tools share the same instructions.
3. Settings: a handbook.settings.json for this repository, with the values you can infer from the code marked as inferred and the rest left at their defaults. Ask me about the choices you cannot infer.
4. Skills: whether you support skills, and where to install the handbook skills at user level and at project level.
5. Limits: how to enforce the handbook's agents settings (autonomy, approvalRequiredFor, checkpoints) with your permission rules, hooks or sandbox, with the exact configuration.

Do not change any file yet. Show me each proposed file with its full path and content, and wait for my approval. After I approve, make the changes and then answer: "Which handbook settings apply here, and where did each come from?"
```

## Checking the answer

A good answer:

- names real files and settings from the tool's current documentation, not guesses; ask it for the documentation link when unsure;
- keeps the handbook instructions in one place (`AGENTS.md` at project level), with tool-specific files only pointing to it;
- puts personal preferences at user level and project facts in the repository ([SET-04](../settings.md#set-04--keep-personal-defaults-in-a-user-level-settings-file));
- maps `agents.autonomy` and `agents.approvalRequiredFor` to permissions the tool actually enforces ([AGT-05](../agents/challenge-and-autonomy.md#agt-05--enforce-autonomy-with-permissions-branch-protection-and-gates)).

After the changes, the final question should list the handbook defaults, your user-level file and the project's files, in that order, with the project's values winning. Then run the project's [evaluation](evaluations.md) when you change tools or models.

## Tools without instruction files

When a tool reads no instruction file, such as a plain chat window, start each task with a request from the [task request templates](templates/task-requests.md) and paste or attach the project's `handbook.settings.json`, the [compact rule index](../rule-index-compact.md), and the task's card from [kinds of work](../work/README.md) with the rules it lists.

## Models and providers

The instruction files belong to the tool, not to the model behind it. For choosing a model, and for DeepSeek, OpenRouter (including bring-your-own-key) and on-premises or air-gapped models, see [models and providers](models-and-providers.md).
