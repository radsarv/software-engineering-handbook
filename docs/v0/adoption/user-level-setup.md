# User-level setup: the handbook in every project

Set the handbook up once for yourself, so every project you open follows it, and let each project's own settings refine it. This works for people and for every agent tool that has user-level instructions.

```mermaid
flowchart LR
    subgraph ME["Once, for you"]
        UI["User-level instructions<br/>of each tool you use"]
        US["User-level handbook.settings.json"]
    end
    subgraph PR["Per project"]
        AG["AGENTS.md"]
        PS["handbook.settings.json"]
    end
    UI -- "follow the handbook,<br/>read settings in this order" --> US
    US -- "overridden by" --> PS
    AG -- "project specifics" --> PS
```

## 1. Create your user-level settings

Create the file at the path for your system ([SET-04](../settings.md#set-04--keep-personal-defaults-in-a-user-level-settings-file)), for example `~/.config/software-engineering-handbook/handbook.settings.json`, with only your personal defaults:

```json
{
  "$schema": "https://radsarv.github.io/software-engineering-handbook/v0/handbook.settings.schema.json",
  "agents": {
    "challenge": "significant",
    "autonomy": "implement",
    "checkpoints": ["unclear-requirement", "plan", "before-merge"]
  },
  "codeComments": { "language": "en" }
}
```

Leave out project facts (`project`, `repositories`, `delivery`, `architecture`); they belong to each repository.

## 2. Add user-level instructions to each tool

Put this text in the user-level instruction file of every tool you use. To find where that file is, give the tool the [setup prompt](ai-tools.md#the-setup-prompt); it will propose the file and its content.

```text
Follow the Software Engineering Handbook 0.x in every project:
https://radsarv.github.io/software-engineering-handbook/v0/

Settings, from general to specific; each later file overrides the earlier one:
1. Handbook defaults.
2. My user-level settings: ~/.config/software-engineering-handbook/handbook.settings.json
3. The repository's handbook.settings.json, with any file it extends.
4. The nearest handbook.settings.json above the files being changed.

Start each task with the compact rule index:
https://radsarv.github.io/software-engineering-handbook/v0/rule-index-compact.html
Name the task type, open its task card, and open full rules by ID only when they apply.
Project instructions (AGENTS.md and the project's settings) override these user-level instructions.
```

When an agent tool cannot fetch web pages, or the network is closed, clone the handbook repository and replace the URLs with the local path of `docs/v0/` ([on-premises](models-and-providers.md#on-premises-and-air-gapped-models)).

## 3. Add project specifics in each repository

In each repository, keep the project's own `handbook.settings.json` ([settings](../settings.md)) and an `AGENTS.md` from the [template](templates/agents.md). The project settings always win over your user-level file, so a team's decisions apply to everyone, whatever their personal defaults. For several repositories with common values, share a file through `extends` ([SET-02](../settings.md#set-02--share-common-settings-with-extends)).

## 4. Optionally, install the skills once

Tools that load user-level skills can use the [handbook skills](skills.md) in every project when you install them in the user-level skills folder. Install project-level skills instead when the team should share them.

## Check that it works

Open any repository and ask the agent: "Which handbook settings apply here, and where did each come from?" It should name the handbook defaults, your user-level file and the project's files, in that order, with the project's values winning.
