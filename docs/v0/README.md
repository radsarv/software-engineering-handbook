# Software Engineering Handbook — version 0.33.0

This handbook is one set of guidelines for everyone who changes software: engineers, reviewers and AI agents. There is no separate edition for people or for agents. Everyone reads the same rules, applies them the same way and is reviewed against them.

## Who this is for

- **Engineers** making or reviewing a change.
- **AI coding and review agents** acting on a task. An agent follows this handbook exactly as a human contributor does. Where a rule says "ask" or "get approval", an agent asks the person who assigned the task.
- **Maintainers** of a project that adopts the handbook.

## How to use it

1. Read the project's `handbook.settings.json` ([Project settings](settings.md)). It says the project's stage, which parts apply, its architecture and its tradeoffs. Without the file, the defaults apply.
2. Read [Working principles](shared/working-principles.md) once. They apply to all work.
3. For each task, name the task type and open its card in [Kinds of work](work/README.md). The card lists the rules to read for that task, what may change and when the task is done.
4. Before you finish a change, walk through the [change workflow and review checklist](shared/change-workflow.md).

[How work flows through the handbook](workflow.md) shows these steps, and where instructions come from, as diagrams. To set the handbook up in any AI tool, give the tool the [setup prompt](adoption/ai-tools.md); to apply it to every project you open, see [user-level setup](adoption/user-level-setup.md).

Each rule has a stable ID (for example `API-03`) that can be cited in plans, reviews, commits and agent instructions.

For a quick start, the one-page [cheatsheet](cheatsheet.md) lists every rule, task type, review item and setting default, the [compact rule index](rule-index-compact.md) lists every rule by ID and title in about 5,000 tokens, and the [rule index](rule-index.md) (also as [JSON](rule-index.json)) adds when each rule applies. Both are generated from the chapters; [reading cost](reading-cost.md) shows how much each costs an agent to read.

## Reading paths

| You are… | Read |
| --- | --- |
| Starting a task | The project settings, the task's [card](work/README.md) and the rules it lists |
| Reviewing a change | The task's card (its scope and review focus), then the [review checklist](shared/change-workflow.md#review-checklist) |
| An AI agent | The same as a human in the same role. Start with the settings, the [compact rule index](rule-index-compact.md) and the task's card; open full rules by ID only when they apply. [Working with agents](agents/README.md) adds the limits the project sets on challenge, autonomy and collaboration |
| Setting up a new project | [Adoption kit](adoption/README.md), [Project settings](settings.md), [WORK-03](work/README.md#work-03--greenfield-establish-conventions-first), then the parts the project uses |
| Adopting the handbook in an existing project | [Adoption kit](adoption/README.md), [Project settings](settings.md), [WORK-04](work/README.md#work-04--brownfield-understand-before-changing-record-gaps) |

## Contents

**Shared** — applies to every project:

| Chapter | Covers |
| --- | --- |
| [Working principles](shared/working-principles.md) | Scope, behavior preservation, honesty, secrets, right-sized solutions, planning large tasks |
| [Code style and structure](shared/code-style.md) | Readable sequences, validation, loops and queries, error vocabulary, helpers, classes, comments |
| [Retries, idempotency and operation lifetime](shared/retries-and-idempotency.md) | Making retried operations safe on both sides of an API |
| [Security baseline](shared/security.md) | OWASP ASVS level, untrusted input, authentication, authorization, cryptography, files, threat modeling |
| [Configuration, secrets and dependencies](shared/configuration-and-dependencies.md) | Configuration outside code, secret stores, adding, updating and scanning dependencies |
| [Error handling across boundaries](shared/error-handling.md) | Expected outcomes versus failures, translating errors, one error format per API, retries, never swallowing errors |
| [User documentation](shared/user-documentation.md) | Help for the people who use the system: updated with every user-visible change, in the configured formats and place, served in the application when selected, user release notes |
| [Documentation](shared/documentation.md) and [Persian documentation](shared/persian-documentation.md) | Where documentation lives, keeping it current, writing it from evidence, languages |
| [Change workflow and review checklist](shared/change-workflow.md) | Before editing, commit hygiene, handoff, requirement to plan to review, verification, review checklist |
| [Code review and unwanted changes](shared/code-review.md) | Changing only what the task needs, mechanical changes apart, small described changes, labeled comments, review passes, approvals |
| [Refactoring and modernization](shared/refactoring-and-modernization.md) | Refactoring apart from behavior changes, safety nets, small steps, gradual replacement, explainable changes, technical debt |

**Parts** — read the ones listed in `project.parts`:

| Part | Chapters |
| --- | --- |
| Backend | [API design](backend/api-design.md), [Data and persistence](backend/data-and-persistence.md), [Database change management](backend/database-changes.md), [Background jobs](backend/background-jobs.md), [Caching](backend/caching.md), [Logging](backend/logging.md), [Integrations and payments](backend/integrations-and-payments.md) |
| [Frontend](frontend/README.md) | [Structure](frontend/structure.md), [components and state](frontend/components-and-state.md), [consuming APIs and forms](frontend/data-and-forms.md), [accessibility and internationalization](frontend/accessibility-and-i18n.md), [performance and security](frontend/performance-and-security.md), [UI and UX prototyping](frontend/ui-prototyping.md) |
| [Architecture](architecture/README.md) | The overview, then only the pages selected by `architecture.style` ([monolith](architecture/monolith.md), [modular monolith](architecture/modular-monolith.md), [microservices](architecture/microservices.md)) and `architecture.patterns` ([event-driven](architecture/event-driven.md), [CQRS](architecture/cqrs.md), [event sourcing](architecture/event-sourcing.md), [sagas](architecture/sagas.md)) |
| [Lifecycle](lifecycle/README.md) | [Requirements engineering](lifecycle/requirements.md), [planning and estimation](lifecycle/planning-and-estimation.md), [design reviews](lifecycle/design-reviews.md), [manual quality assurance](lifecycle/quality-assurance.md), [team practices](lifecycle/team-practices.md), [release management](lifecycle/release-management.md), [evolution and retirement](lifecycle/evolution-and-retirement.md), [non-functional requirements catalog](lifecycle/non-functional-requirements.md), [requirement template](lifecycle/templates/requirement.md) — applies to every project |
| [Delivery](delivery/README.md) | [Branching](delivery/branching.md), [versioning and release notes](delivery/versioning.md), [pipelines and deployment](delivery/pipelines-and-deployment.md), with options per part — applies to every project |
| [Operations](operations/README.md) | [Monitoring and observability](operations/monitoring-and-observability.md), [on-call and runbooks](operations/on-call-and-runbooks.md), [incident management](operations/incident-management.md) — applies to every project that runs in production |
| [Testing](testing/README.md) | [Strategy and core rules](testing/core.md), [backend](testing/backend.md), [frontend](testing/frontend.md), [databases](testing/database.md) — read the backend and frontend pages for the listed parts |
| [Working with agents](agents/README.md) | [Challenge and autonomy](agents/challenge-and-autonomy.md), [collaboration and human interaction](agents/collaboration.md), [model choice and usage accounting](agents/models-and-usage.md) |
| [Adoption kit](adoption/README.md) | [Automated gates](adoption/automated-gates.md), [evaluations](adoption/evaluations.md), and templates for `AGENTS.md`, pull requests, review guides, plans and task requests |

**Supporting pages:** [Workflow diagrams](workflow.md), [Kinds of work](work/README.md), [Project settings](settings.md), [Cheatsheet](cheatsheet.md), [Rule index](rule-index.md), [Reading cost](reading-cost.md), [Stack notes](stacks/README.md), [References](references.md), [Roadmap](../ROADMAP.md).

## Order of precedence

When guidance conflicts, apply it in this order:

1. **Correctness, security and data safety.** No rule here justifies a defect, a vulnerability or data loss.
2. **The task's explicit scope and the requester's explicit instructions.**
3. **Project-specific instructions** that a project documents for itself: its `handbook.settings.json`, then its own `AGENTS.md`, `CONTRIBUTING.md` or architecture notes.
4. **This handbook.**
5. **The surrounding code's established conventions**, for anything this handbook does not decide.

Report a material conflict instead of silently choosing one side.

## Wording

- **Must / must not**: a requirement. A departure needs an explicit reason in the change description.
- **Should / should not**: the default. Depart from it when the local context gives a concrete reason.
- **May**: allowed, not required.

## How a rule reads

Every rule has the same shape, so it can be scanned quickly:

- **Heading** — the rule ID and the rule itself as one imperative sentence.
- **Applies when** — the trigger. If it does not match your task, skip the rule.
- **Enforcement** — `tool` (a formatter, linter, test or CI job checks it), `test` (an automated test must prove it), `review` (a reviewer checks it) or `judgment` (it needs experience; reviewers discuss rather than block). Combinations are possible.
- **Check** — what a reviewer, test or tool verifies.
- **Body** — what to do and not do, examples, and a short reason.

## Versioning

The handbook uses semantic version numbers, but the site keeps **one folder per major version**:

- This folder, `v0`, holds the 0.x line. Every 0.x release updates it in place; the current release is `0.33.0`.
- When `1.0.0` is released, a new `v1` folder starts the 1.x line and `v0` stays available, unchanged, as the last 0.x release. Later major versions follow the same pattern.
- A project follows a major version through its folder and records the exact release in `handbookVersion` ([settings](settings.md)).
- Before 1.0.0, rules, IDs and settings may change in any release without backward compatibility. From 1.0.0, rule IDs and settings are stable within a major version.

The [changelog](../CHANGELOG.md) holds the release notes and the changes waiting for the next release.
