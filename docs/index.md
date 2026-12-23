# Software Engineering Handbook

One set of software engineering guidelines for everyone who changes software. Engineers, reviewers and AI coding agents read the same rules, apply them the same way and are reviewed against them. There is no separate edition for agents: when a rule says "ask for approval", an agent asks the person who assigned the task, exactly as a human contributor would.

## Why this handbook

Most teams already have unwritten rules: how an API should look, what makes a retry safe, where documentation lives, what a reviewer checks before approving. When those rules live only in people's heads, every new contributor (human or agent) has to rediscover them, and reviews turn into debates about style instead of correctness.

This handbook writes those rules down so that they are:

- **Shared** — one text for people and agents, so both produce changes the team recognizes.
- **Citable** — every rule has a stable ID, such as `API-02` or `REL-03`, that can be referenced in reviews, commit messages and agent instructions.
- **Practical** — each rule says what to do, when it applies, what to check and where its limits are. It favors preserving working behavior and the local style of the code over rewrites.
- **Configurable** — where reasonable projects choose differently, the choice is a setting rather than a fixed rule.

## What it covers

| Chapter | What you will find |
| --- | --- |
| [Working principles](v0/shared/working-principles.md) | Preserve behavior, stay within scope, follow the local code, ask before departing from a requirement, report honestly, protect secrets, right-size solutions, plan large tasks. |
| [Code style and structure](v0/shared/code-style.md) | Readable business sequences, explicit validation, loops and queries in their natural place, error vocabulary, helper and class boundaries, comments. |
| [API design](v0/backend/api-design.md) | URL style and length, allowed HTTP methods, route prefixes, error contracts, sorting, development-only API documentation. |
| [Retries and idempotency](v0/shared/retries-and-idempotency.md) | Making retried requests safe: stable keys, atomic claims, replaying results and keeping accepted work alive. |
| [Security](v0/shared/security.md), [configuration and dependencies](v0/shared/configuration-and-dependencies.md), [error handling](v0/shared/error-handling.md) | A security baseline mapped to OWASP ASVS 5.0 with a configurable level; configuration and secrets kept out of code; deliberate, scanned dependencies; errors translated at every boundary, with RFC 9457 Problem Details as an optional format. |
| [Data and persistence](v0/backend/data-and-persistence.md) | ID allocation, audit fields, date filters, connection configuration, safe database tests and schema checks, no images in databases. |
| [Database change management](v0/backend/database-changes.md) | Versioned migrations in the backend repository, expand-then-contract changes that keep the running version working, safe data migrations, a way back, and migrations applied only through the pipeline. |
| [Background jobs](v0/backend/background-jobs.md) | Scheduled, queued, long-running and batch jobs that are safe to rerun, run once per schedule, stop cleanly, retry with limits, and alert when they fail or stop running. |
| [Caching](v0/backend/caching.md) and [logging](v0/backend/logging.md) | Caches with a measured reason, scoped keys, invalidation and stampede protection; structured logs without secrets, written to files, databases or central platforms without slowing the application, and audit logs kept apart. |
| [Integrations and payments](v0/backend/integrations-and-payments.md) | Provider messages, ownership of authorization checks, never delivering a paid service without payment. |
| [Documentation](v0/shared/documentation.md) and [Persian documentation](v0/shared/persian-documentation.md) | Where documentation lives, keeping it in sync with code, writing it from evidence, languages and Persian typography. |
| [Requirements engineering](v0/lifecycle/requirements.md) | Every task starts from a written requirement in proportion to its size, kept as one file per requirement, written to be testable, agreed before building, changed only through revisions, and traced to commits, tests and releases. Includes a template and a non-functional requirements catalog. |
| [Planning, design reviews, QA and team practices](v0/lifecycle/README.md) | Small slices and honest estimates, definitions of ready and done, design reviews with privacy by design, exploratory testing and sign-off, clear issues and status updates, decisions and escalation, and responsible use of AI tools. |
| [User documentation](v0/shared/user-documentation.md) | Help for users kept in step with every user-visible change, as Markdown, AsciiDoc, HTML, PDF or database content, in the backend repository by default and optionally served by the application. |
| [Working with agents](v0/agents/README.md) | How loudly agents disagree, what they may do alone, how several agents share work, and where they stop for a person, all set per project and enforced by permissions and gates. |
| [Change workflow](v0/shared/change-workflow.md) | What to do before editing, commit hygiene, the handoff and a review checklist. |
| [Code review](v0/shared/code-review.md) and [refactoring](v0/shared/refactoring-and-modernization.md) | No drive-by changes, labeled review comments (blocking, suggestion, question, nit), no self-approval, repeated comments turned into rules; refactoring kept apart from behavior changes, and legacy systems replaced step by step. |
| [Kinds of work](v0/work/README.md) | Greenfield versus brownfield projects, and a one-page card per task type: features, bug fixes, hotfixes, refactoring, maintenance, modernization, code comprehension, business documentation, research, evaluation, analysis, requirements writing, design and planning, prototypes, releases. |
| [Delivery](v0/delivery/README.md) | Branching strategies, versioning and breaking changes, commit conventions and release notes, pipeline gates, build once and promote, rollout and rollback, feature flags and infrastructure as code, each configurable separately for backend and frontend. |
| [Operations](v0/operations/README.md) | Monitoring and observability: connected logs, metrics and traces, golden signals, service level objectives, outside checks, alerts with runbooks, and outage alerts through email, SMS, incident platforms or messenger bots such as Slack, Teams or Telegram; on-call, runbooks, incident management and blameless reviews. |
| [Testing](v0/testing/README.md) | Test sizes and shapes, deterministic tests, never weakening tests, regression and characterization tests, flaky tests, coverage, and backend, frontend and database testing. |
| [Frontend](v0/frontend/README.md) | Framework-independent rules: structure for single applications and micro-frontends, components and state, consuming APIs and forms, accessibility (WCAG 2.2 AA), internationalization and right-to-left layouts, performance budgets, browser security, and UI and UX prototyping with HTML, Figma, Penpot, Excalidraw or Quant-UX. |
| [Architecture](v0/architecture/README.md) | Decision records, choosing the simplest structure, dependency rules checked by tools, and rules for monoliths, modular monoliths and microservices, with event-driven, CQRS, event sourcing and saga patterns. Projects read only the pages for their chosen style and patterns. |

## Adopt it in a project

1. Read the [overview](v0/README.md) for how to use the handbook and which guidance wins when rules conflict.
2. Copy the [example settings file](v0/handbook.settings.example.json) to `handbook.settings.json` in the root of each of your repositories. Use it to describe the project (greenfield or brownfield, backend and frontend parts, architecture style, stack notes) and to choose your tradeoffs: URL style and length, allowed HTTP methods, where documentation lives and in which languages, and how code is commented. The [settings reference](v0/settings.md) explains every option, and a [JSON schema](v0/handbook.settings.schema.json) lets editors check the file as you type.
3. [Set it up once for yourself](v0/adoption/user-level-setup.md) so every project follows it, by giving your AI tool the [setup prompt](v0/adoption/ai-tools.md). The [workflow diagrams](v0/workflow.md) show how a task moves through the handbook.
4. For each task, start from its [card](v0/work/README.md): it lists the rules to read, what may change and when the task is done. Keep the one-page [cheatsheet](v0/cheatsheet.md) or the [rule index](v0/rule-index.md) at hand to find any rule by ID.
5. Point both your contributors and your agents at the same handbook, for example in the project's `CONTRIBUTING.md` and `AGENTS.md` ([AGENTS.md template](v0/adoption/templates/agents.md)). The [adoption kit](v0/adoption/README.md) adds pull request, review, plan and task request templates, automated gates and evaluations:

```text
Follow the Software Engineering Handbook 0.x with the settings in handbook.settings.json:
https://mostafa-hosseinzadeh.github.io/software-engineering-handbook/v0/
```

## Versions

The handbook uses semantic version numbers. The site keeps one folder per major version, and each folder always contains the latest release of that major version. When 1.0.0 is released, the 0.x line stays available unchanged.

| Major version | Latest release | Status |
| --- | --- | --- |
| [0.x](v0/README.md) | 0.33.0 | Current |

The [changelog](CHANGELOG.md) lists the release notes for every version, and the [roadmap](ROADMAP.md) shows what is planned on the way to 1.0.

## Contributing

The handbook's source is on [GitHub](https://github.com/mostafa-hosseinzadeh/software-engineering-handbook) under the MIT license. Suggestions and corrections are welcome as issues or pull requests.
