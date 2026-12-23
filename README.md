# Software Engineering Handbook

A single set of software engineering guidelines for **humans and AI agents alike**. There is no separate edition for agents: everyone who changes code reads, applies and is reviewed against the same rules.

## Read the handbook

- Current version: 0.33.0, in [`docs/v0/`](docs/v0/README.md)
- All versions: [`docs/index.md`](docs/index.md)
- Release notes: [`docs/CHANGELOG.md`](docs/CHANGELOG.md)

The site keeps one folder per major version (`docs/v0/` for 0.x, `docs/v1/` once 1.0.0 is released), each holding the latest release of that major version. Older major versions stay available, so a project can upgrade deliberately.

## Using it in a project

1. Copy [`handbook.settings.example.json`](docs/v0/handbook.settings.example.json) to `handbook.settings.json` in the root of each of your repositories and adjust the tradeoffs (URL style and length, allowed HTTP methods, documentation location and languages, code comments). See [Project settings](docs/v0/settings.md) for every option.
2. To set it up in any AI tool, at user level and in each project, give the tool the [setup prompt](docs/v0/adoption/ai-tools.md); see also [user-level setup](docs/v0/adoption/user-level-setup.md) and [models and providers](docs/v0/adoption/models-and-providers.md).
3. Point both your contributors and your agents at the same version, for example in the project's `CONTRIBUTING.md` and `AGENTS.md` ([template](docs/v0/adoption/templates/agents.md)); the [adoption kit](docs/v0/adoption/README.md) has the other templates:

```text
Follow the Software Engineering Handbook 0.x with the settings in handbook.settings.json:
https://mostafa-hosseinzadeh.github.io/software-engineering-handbook/v0/
```

## Maintaining the handbook

The rule index, cheatsheet, reading cost pages, agent skills and the site's table of contents (`docs/_includes/nav.html`) are generated from the chapters. After changing rules, settings, task cards or the review checklist, or adding, renaming or removing a page, run:

```sh
python3 tools/handbook.py generate
python3 tools/handbook.py check
```

`check` fails when a generated page is stale, a rule ID is duplicated or has no card line, a link or anchor is broken, the settings examples do not match the schema, or Markdown has trailing spaces, double blank lines, skipped heading levels, uneven tables or a wrong number of top-level headings. The same check runs in CI on every push and pull request, together with a check that parses every Mermaid diagram (`node tools/check-diagrams.mjs docs`, after `npm install --no-save mermaid jsdom`).

## GitHub Pages

A GitHub Actions workflow publishes `docs/` to GitHub Pages on every push to `main`.

## License

[MIT](LICENSE)
