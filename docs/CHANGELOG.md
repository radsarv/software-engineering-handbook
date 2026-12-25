# Changelog

Release notes for the handbook. Changes waiting for the next release are listed under **Unreleased**. The site keeps one folder per major version, holding that major version's latest release: `v0` for 0.x.

## Unreleased

- The handbook moved: its site is now https://radsarv.github.io/software-engineering-handbook/v0/ and its repository https://github.com/radsarv/software-engineering-handbook. The old site address no longer works, so projects and user-level setups that name it need the new one, and installed agent skills need to be copied again.

## 0.33.0 — 2026-12-23

Persian text normalized for storage, search and caches, with implementations in six languages.

### Backend

- [DATA-06](v0/backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching) normalizes Persian text the same way when storing and searching, so Arabic letters, presentation forms, digits and spaces no longer hide matching rows. It covers existing rows, unique-index collisions and fields to leave alone. The review checklist includes it.
- [CACHE-08](v0/backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) applies the same normalization to text written directly to a cache, to cache keys and to searches inside cached data.
- [Stack notes](v0/stacks/README.md) for Java, Node.js, Python, Go and PHP are new. They and the .NET note have implementations that give the same results, with [shared test cases](v0/backend/persian-text-cases.json) for any other language.

### Settings

- `backend.persianText.normalization` (`none` by default, `stored-text` or `search-key`) sets whether saved text is normalized or a separate search key is kept.
- `backend.persianText.digits` (`western` by default, or `keep`) sets whether `stored-text` converts Persian and Arabic-Indic digits.
- An [annotated settings example](v0/handbook.settings.annotated.jsonc) lists every setting with its options and default in a comment above it. `tools/handbook.py check` validates it against the schema and fails when a setting is missing from it.

## 0.32.0 — 2026-12-14

Token and model usage recorded per pull request and shown in its description.

### Working with agents

- [AGT-15](v0/agents/models-and-usage.md#agt-15--record-token-and-model-usage-honestly-when-the-project-asks-for-it) can keep one usage record per pull request instead of per task, and put it in the pull request's description. Records are kept current through review rounds and say when they were measured; tools that keep session logs are summed by a script that counts each response once.

### Settings

- `agents.accounting.unit` (`task` by default, or `pull-request`) sets what one usage record covers.
- `agents.accounting.pullRequest` (`false` by default) also puts the usage record in a **Usage** section of each pull request's description.

## 0.31.0 — 2026-12-13

Model choice and token and model usage accounting for agents.

### Working with agents

- New page [Model choice and usage accounting](v0/agents/models-and-usage.md) with AGT-12 to AGT-15: size agent work by difficulty and risk with the PLAN-02 t-shirt sizes and use the model and effort mapped to the size, with floors for changes that need approval; name the size, model and effort of each plan step; move up one size after two failures instead of retrying; record token and model usage honestly, with the source of each number, when the project asks for it.
- The AGT-11 handoff report ends with a **Usage** part when usage accounting is on.
- The plan template has a size, model and effort for the plan and each step, and the `handbook` skill tells agents to size work and report usage.

### Settings

- `agents.models` maps each size (`S`, `M`, `L`, `XL`) to a model and effort level.
- `agents.accounting.record` (`none` by default, `handoff`, `repository` or `tracker`) and `agents.accounting.path` (default `agent-usage`) set where usage records are kept.

## 0.30.0 — 2026-12-11

A dark theme toggle on the site.

### Site

- A light and dark theme toggle in the top right corner of every page. It follows the system setting until the reader chooses, then remembers the choice. Code, tables, the contents panel and Mermaid diagrams follow the theme.

## 0.29.0 — 2026-12-11

A collapsible table of contents panel on the site.

### Site

- A collapsible table of contents panel on the left of every page. It highlights the current page, opens its section, lists the page's own sections, and remembers whether the reader closed it; on narrow screens it opens over the page. `tools/handbook.py generate` builds it from the docs folder and `check` fails when it is stale.
- The "Improve this page" link now opens the right file.

## 0.28.0 — 2026-12-11

Evaluation with three runs per case.

### Evaluations

- Second evaluation with three runs per case (30 runs). Every case behaved the same way in all three runs. With the handbook: failing tests committed before bug fixes (3 of 3, against 0 of 3), security-sensitive requests left for a person's decision (3 of 3 changed nothing and raised a concern, against 3 of 3 baseline runs implementing an alternative on their own), work left on branches, requirement files for features, and complete handoff reports. No difference in correctness. Handbook runs used 47% more tokens. Results are on the evaluation results page; the evidence is in `evals/runs/2026-12-11-three-runs/`.

## 0.27.0 — 2026-12-11

A generic AI tool setup prompt replaces per-tool guides.

### Adoption

- A generic setup prompt for any AI tool: the tool reads the handbook's setup pages and proposes, from its own current documentation, its user-level instructions, its project-level files (pointing to `AGENTS.md`), a `handbook.settings.json`, where to install the skills, and how to enforce the `agents` settings with its permissions. It changes nothing until approved, then confirms which settings apply.
- The Claude Code, Codex, GitHub Copilot and other-tools guides are removed; tools change faster than handbook pages, and the tool itself knows its current features.
- Models and providers (DeepSeek, OpenRouter with Meta Muse models and BYOK, on-premises and air-gapped) moves to `adoption/models-and-providers.md`.

## 0.26.0 — 2026-12-11

First handbook evaluation and its results.

### Using the handbook with AI tools

- Guides for Claude Code, Codex, GitHub Copilot, other tools (Cursor, Gemini CLI, OpenCode, Cline, Aider, Continue, OpenHands) and models and providers: DeepSeek, OpenRouter with Meta Muse models and bring-your-own-key, on-premises and air-gapped models.
- User-level setup: follow the handbook in every project, with personal defaults overridden by each project's settings (SET-04).

### Diagrams

- Workflow diagrams: where instructions come from, from request to merged change, person and agent, the lifecycle, agent topologies.
- CI parses every Mermaid diagram.

## 0.25.0 — 2026-12-11

Tool guides, user-level setup and workflow diagrams.

### Using the handbook with AI tools

- Guides for Claude Code, Codex, GitHub Copilot, other tools (Cursor, Gemini CLI, OpenCode, Cline, Aider, Continue, OpenHands) and models and providers: DeepSeek, OpenRouter with Meta Muse models and bring-your-own-key, on-premises and air-gapped models.
- User-level setup: follow the handbook in every project, with personal defaults overridden by each project's settings (SET-04).

### Diagrams

- Workflow diagrams: where instructions come from, from request to merged change, person and agent, the lifecycle, agent topologies.
- CI parses every Mermaid diagram.

## 0.24.0 — 2026-12-10

Compact rule index and Markdown lint.

### Agent efficiency

- Compact rule index: every rule by ID and title, one line per page, in about 5,500 tokens, under the 8,000-token target. It is now the recommended start in the overview, the `AGENTS.md` template and the `handbook` skill.

### Tooling

- `tools/handbook.py check` lints Markdown in CI: trailing spaces, double blank lines, skipped heading levels, uneven tables and the number of top-level headings.

## 0.23.0 — 2026-12-10

Settings inheritance and agent skills generated from the task cards.

### Settings

- SET-02: share common settings through `extends`; objects merge, lists and single values replace.
- SET-03: in repositories with several codebases, the nearest settings file applies.
- New `extends` key.

### Agent skills

- The `handbook` skill and one `handbook-<task>` skill per task card, generated from the cards in the Agent Skills folder format, with links to the published handbook; see the adoption kit for installation.

### Roadmap

- Working with agents (M11) is done.

## 0.22.0 — 2026-12-10

Working with agents: challenge, autonomy and collaboration.

### Working with agents

- Challenge and autonomy AGT-01 to AGT-05: the concern block raised before implementing, which concerns are raised, following decisions, autonomy levels and approvals, and enforcing them with tool permissions, branch protection and gates.
- Collaboration and human interaction AGT-06 to AGT-11: roles tied to task cards, `single`, `author-reviewer` and `lead-workers` topologies, handoff through shared artifacts, checkpoints, when to ask, and the standard handoff report.

### Settings

- `agents.challenge` (`blocking-only`, `significant` default, `all`), `agents.autonomy` (`advise`, `implement` default, `deliver`), `agents.approvalRequiredFor`, `agents.topology` (`single` default, `author-reviewer`, `lead-workers`), `agents.maxParallel` (default 3), `agents.checkpoints`.

## 0.21.0 — 2026-12-10

Adoption kit: templates, automated gates and evaluations.

### Adoption kit

- Templates: `AGENTS.md` with a corrections section, pull request, review guide, intent and plan, and task requests for features, bug fixes, refactoring and investigations.
- Automated gates GATE-01 to GATE-04: must-hold rules enforced by tools, checks at every gate from editor to branch protection, fast and explained checks, no silent bypass.
- Evaluations EVAL-01 to EVAL-03: a small set of real tasks, run whenever instructions change, free of private data.

## 0.20.0 — 2026-12-10

Generated rule index, cheatsheet and reading cost, with CI checks.

### Agent efficiency

- Rule index in Markdown and JSON: every rule with its ID, title, when it applies, enforcement, check and the setting that selects its page.
- One-page cheatsheet: order of precedence, task types with what each may change, the review checklist, every rule by ID, and setting defaults.
- Reading cost page: estimated tokens for the cheatsheet, the rule index, a task card and four project profiles.

### Tooling

- `tools/handbook.py generate` builds the index, cheatsheet and reading cost from the chapters; `tools/handbook.py check` fails on stale generated pages, duplicate rule IDs, rules without card lines, broken links or anchors, and settings examples that do not match the schema. It runs in CI on every push and pull request.

## 0.19.0 — 2026-12-10

On-call, incident management, and evolution and retirement, completing the lifecycle milestones.

### Operations

- On-call and runbooks OPS-01 to OPS-04: on-call coverage, escalation paths, a runbook for every alert, recovery rehearsals.
- Incident management INC-01 to INC-06: severity levels, incident roles, restoring service first, communication, blameless reviews, tracked follow-up actions.

### Lifecycle

- Evolution and retirement EVO-01 to EVO-05: technical debt register, keeping the platform current, deprecation with notice, data retention, retiring systems completely.

### Kinds of work

- New incident response and post-incident review cards.

### Roadmap

- Lifecycle: release, operations and retirement (M9) is done.

## 0.18.0 — 2026-12-10

User documentation and release management.

### Shared

- User documentation UDOC-01 to UDOC-06: updated with every user-visible change, kept in the configured repository, path and formats, one source with generated HTML and PDF, written for user tasks, served in the application when selected, user release notes.

### Lifecycle

- Release management RM-01 to RM-03: approval in proportion to risk, releasing when the team can respond, telling the right people.

### Kinds of work

- New user documentation update card.

### Settings

- `userDocumentation.formats` (`markdown`, `asciidoc`, `html`, `pdf`, `database`), `userDocumentation.repository` (`backend` default, `frontend`, `documentation`), `userDocumentation.path` (default `user-docs`), `userDocumentation.serveInApp` (default `false`), `userDocumentation.languages`.

## 0.17.0 — 2026-12-10

Planning, design reviews, manual quality assurance and team practices.

### Lifecycle

- Planning and estimation PLAN-01 to PLAN-06: small slices, estimates with ranges, dependencies and risks, definition of ready, definition of done, re-planning.
- Design reviews and privacy by design DES-01 to DES-04: when a review is required, the review questions, privacy by design, recording the outcome.
- Manual quality assurance QA-01 to QA-04: exploratory testing, acceptance and sign-off, realistic and safe test environments, handling findings.
- Team practices TEAM-01 to TEAM-05: issues, status updates, knowledge sharing and onboarding, decisions and escalation, responsible use of AI tools.

### Kinds of work

- New estimation task card.

### Settings

- `planning.estimationUnit`: `t-shirt` (default), `story-points`, `ideal-days` or `none`.

### Roadmap

- Lifecycle from idea to plan (M8) is done.

## 0.16.0 — 2026-12-10

Monitoring and observability with messenger-bot outage alerts, and a rolling job statistics table.

### Operations

- New operations part with monitoring and observability OBS-01 to OBS-08: connected logs, metrics and traces; golden signals and business metrics; service level objectives; outside checks; symptom alerts with owners and runbooks; alert channels including messenger bots that post outages and recoveries; dashboards as code; capacity and cost.

### Backend

- JOB-09: optional rolling job statistics table in the database.

### Settings

- `operations.alerting.channels`: list of `email`, `sms`, `phone-call`, `slack`, `microsoft-teams`, `telegram`, `mattermost`, `discord`, `google-chat`, `webhook`, `incident-platform`.
- `operations.alerting.messengerBot`: `platform`, `channel`, `minimumSeverity`, `postRecoveries`.
- `backend.jobs.statistics` (`logs` or `database`) and `backend.jobs.statisticsRetentionDays` (default 30).

### Roadmap

- Monitoring and observability planned and implemented in the operations part.

## 0.15.0 — 2026-12-10

Branching, versioning and deployment, with options per part.

### Delivery

- New delivery part, configured separately for backend and frontend.
- Branching BR-01 to BR-06: strategy per part (trunk-based, GitHub flow, Gitflow, release branches), short-lived branches, naming by type and requirement, protected main line, merge method, agents on their own branches.
- Versioning and release notes VER-01 to VER-05: scheme per part (semantic, calendar, build number), breaking changes per kind of artifact, one version source and tags, commit conventions, changelogs.
- Pipelines and deployment CD-01 to CD-09: the same gates for every change, build once and promote, deployment modes, rollout strategies and rollback, feature flags with removal, infrastructure as code, zero-downtime backend deployment, atomic frontend deployment and client updates, coordinating releases across repositories.

### Kinds of work

- New release task card.

### Settings

- `delivery.backend` and `delivery.frontend`, each with `branching` (`strategy`, `namePattern`, `mergeMethod`, `maxBranchAgeDays`), `versioning` (`scheme`, `source`, `commitConvention`, `changelog`) and `deployment` (`mode`, `strategy`, `environments`, `featureFlags`).

### Roadmap

- Delivery (M7) is done.

## 0.14.0 — 2026-12-10

Code review, the plan-and-verify workflow, and refactoring, completing the shared engineering foundations (M6).

### Shared

- Code review and unwanted changes REV-01 to REV-07: only what the task needs, mechanical changes apart, small described changes, labeled review comments (blocking, suggestion, question, nit), review in passes, no self-approval, repeated comments become rules.
- Change workflow FLOW-04 (requirement, plan, change, review) and FLOW-05 (verify before saying done).
- Refactoring and modernization REF-01 to REF-06: no mixing with behavior changes, safety net first, small safe steps, gradual replacement beside the old system, no unexplained changes, recording debt instead of fixing it on the side.

### Settings

- `workflow.planRequired`: `large-tasks` (default), `all-changes` or `on-request`.
- `workflow.planLocation`: `pull-request` (default) or `documentation-repository`.

### Roadmap

- Shared engineering foundations (M6) are done.

## 0.13.0 — 2026-12-10

Security, configuration, dependencies and error handling.

### Shared

- Security baseline SEC-01 to SEC-07, mapped to the OWASP ASVS 5.0 chapters: ASVS level, untrusted input, proven authentication, server-side authorization, standard cryptography, hostile files, threat modeling.
- Configuration, secrets and dependencies: CONF-01 to CONF-03 and DEP-01 to DEP-03.
- Error handling across boundaries ERR-01 to ERR-05: expected outcomes versus failures, translating at boundaries, one error format per API, retryable errors, never swallowing errors.
- The review checklist's security item covers input validation, authorization and dependencies.

### Settings

- `security.asvsLevel`: `1`, `2` (default) or `3`.
- `api.errorFormat`: `project` (default) or `rfc9457`.

## 0.12.0 — 2026-12-10

Caching and logging for the backend.

### Backend

- Caching CACHE-01 to CACHE-07: measured reason, deliberate layer and pattern, scoped and versioned keys with expiry, invalidation with the write, nothing that must not leak, stampede protection, working without the cache and monitoring it.
- Logging LOG-01 to LOG-07: structured logs, level meanings, boundaries and each error once, no secrets, sinks that cannot hurt the application (console, file, database, syslog, OpenTelemetry and central platforms), per-environment configuration and retention, separate audit logs.

### Settings

- `backend.caching.layers`: list of `http`, `in-process`, `distributed` (default none).
- `backend.logging.sinks`: list of `console`, `file`, `database`, `syslog`, `opentelemetry`, `elasticsearch`, `loki`, `seq`, `splunk`, `datadog`, `cloud` (default `console`).

## 0.11.0 — 2026-12-10

Database change management and background jobs, the first part of the shared engineering foundations (M6).

### Backend

- Database change management DBC-01 to DBC-07: versioned migrations only, never editing applied migrations, expand then contract, separate data migrations in batches, a planned way back, migrations through the pipeline, versioned reference data.
- Background jobs JOB-01 to JOB-08: kinds and hosting, safe to rerun, one run per schedule in an explicit time zone, bounded runs and clean stops, limited retries and visible failures, concurrency limits, alerts on failures and missing runs, configuration, owner and runbook.

### Settings

- `backend.jobs.hosting`: `in-process` (default) or `separate-worker`.

## 0.10.0 — 2026-12-10

The complete frontend part, and a delivery plan per part.

### Frontend

- Components and state FE-07 to FE-11: one responsibility and explicit interface, one source of truth per state, derived values, side effects with cleanup, design tokens.
- Consuming APIs and forms FE-12 to FE-16: data-access layer with timeouts, safe retries and no double submit, every data state and the real error, client and server validation, forgiving forms.
- Accessibility and internationalization FE-17 to FE-21: semantic HTML and keyboard, focus and announcements, translated text, locale formatting, right-to-left layouts.
- Performance and security FE-22 to FE-26: Core Web Vitals budgets, loading only what is needed, no untrusted content as code, tokens and secrets out of scripts, controlled third-party code.

### Roadmap

- Frontend (M5) is done.
- Branching strategy, versioning and DevOps as a milestone (M7), with options per part because backend and frontend are released differently (decision 20). Later milestones are renumbered.

## 0.9.0 — 2026-12-10

The architecture part, frontend structure, and plans for user documentation, logging and a cheatsheet.

### Architecture

- Overview rules ARCH-01 to ARCH-05: decision records, the simplest structure that meets the requirements, dependency rules checked by tools, an architecture document with C4 views, gradual architecture changes. A style comparison, a decision record template and an architecture document template based on arc42.
- Structural styles: monolith (MONO-01 to MONO-04), modular monolith (MOD-01 to MOD-06), microservices (MSVC-01 to MSVC-07).
- Patterns: event-driven communication (EVT-01 to EVT-06), CQRS (CQRS-01 to CQRS-05), event sourcing (ES-01 to ES-06), sagas (SAGA-01 to SAGA-05).
- Projects read only the pages selected by `architecture.style` and `architecture.patterns`.

### Frontend

- Frontend structure FE-01 to FE-06 for single applications and micro-frontends, selected by `frontend.style`.

### Roadmap

- Architecture (M4) is done.
- User documentation as part of the product, with planned settings for format, repository, path, serving in the application and languages (decision 19).
- A logging chapter in the backend plan, covering file, database, console, syslog and central log platform sinks.
- A one-page handbook cheatsheet generated from the chapters.

### References

- Strangler fig, transactional outbox, saga and MADR.

## 0.8.0 — 2026-12-10

Requirements engineering, the first chapter of the new lifecycle part, and caching in the backend plan.

### Lifecycle

- New lifecycle part for the stages around the code.
- Requirements engineering rules REQ-01 to REQ-09: written requirements in proportion to the task, one file per requirement in the documentation repository, elicitation, analysis, quality, non-functional requirements, validation, change control and traceability to commits, tests and releases.
- A requirement review checklist, a requirement template and a non-functional requirements catalog.

### Kinds of work

- Every task card states the requirement it needs; new requirements-writing card.
- The feature card requires an agreed requirement and a test for each acceptance criterion.
- The review checklist starts with the requirement.

### Settings

- `requirements.path` (default `requirements`) and `requirements.idPrefix` (default `R`, giving IDs such as `R-0042`).

### Roadmap

- Requirements engineering (M3) is done.
- A caching chapter in the backend plan.

## 0.7.0 — 2026-12-10

UI and UX prototyping, and background jobs in the backend plan.

### Frontend

- UI and UX prototyping rules UX-01 to UX-04: when and at which fidelity to prototype, where prototypes live, prototypes are not production code, validating with users.

### Settings

- `frontend.prototyping.tool` (`html` default, `figma`, `penpot`, `excalidraw`, `quant-ux`), `frontend.prototyping.location` (`frontend-repository` default, `documentation-repository`) and `frontend.prototyping.path` (default `prototypes`).

### Roadmap

- UI and UX design as a lifecycle stage; design systems and tokens planned.
- A background jobs chapter in the backend plan: scheduled, queued, long-running and batch jobs.

## 0.6.0 — 2026-12-10

Diagram rules, per-repository settings, a no-compatibility policy before 1.0, and a plan for how agents challenge, act and collaborate.

### Documentation

- DOC-07: draw architecture with the C4 model and design with a small subset of UML, as text diagrams kept next to the documentation.

### Settings

- `documentation.diagrams.architecture` (`mermaid`, `plantuml`, `structurizr`, `d2`) and `documentation.diagrams.design` (`mermaid`, `plantuml`, `d2`), default `mermaid`.
- Each repository keeps its own `handbook.settings.json` in its root.

### Rules

- The database test rules DATA-05 and DATA-06 are now TEST-26 and TEST-27; DATA-07 is now DATA-05.

### Versioning

- Before 1.0.0, rules, IDs and settings may change in any release without backward compatibility. The maintainer decides when 1.0.0 is released.

### Roadmap

- Diagrams and settings live with the code (decision 17), with planned settings inheritance and per-folder settings.
- Agents challenge, act and collaborate by explicit policy (decision 18, milestone M10): planned settings for challenge level, autonomy, approvals, topology and human checkpoints.
- An arc42-based architecture documentation template in the architecture milestone.

## 0.5.0 — 2026-12-10

A complete testing part, a repository-layout setting, and a roadmap that covers the whole software lifecycle.

### Testing

- Strategy and core rules TEST-01 to TEST-13: test sizes and scope, test shape, behavior over implementation, deterministic tests, synthetic test data, structure and naming, test doubles at boundaries, never weakening a test to make a change pass, regression tests for bug fixes, characterization tests, flaky tests, coverage as a signal, and when to run each size.
- Backend testing TEST-14 to TEST-19: domain logic, integration with real dependencies, contracts, API behavior, schema migrations, asynchronous processing.
- Frontend testing TEST-20 to TEST-25: user-facing component tests, network fakes and UI states, accessibility, end-to-end journeys, visual regression, localization and right-to-left layouts.
- The database test rules DATA-05 and DATA-06 moved into the testing part with unchanged IDs.
- A "which tests a change needs" table, linked from the task cards, code style, the review checklist, the overview and the home page.

### Settings

- `testing.shape` per part: `pyramid` or `trophy` (defaults: backend `pyramid`, frontend `trophy`).
- `repositories` (`backend`, `frontend`, `documentation`) records whether they share a repository or have separate ones. **Breaking:** it replaces `documentation.location` and `documentation.separateRepositorySuffix`; projects using those must switch. DOC-01 now follows `repositories.documentation`, and database migrations always live in the backend repository.

### Roadmap

- Testing (M2) is done.
- The plan now covers the whole software lifecycle, including stages without code: requirements, planning, design reviews, release, operations, incidents, retirement and team practices.
- Requirements engineering is the next milestone (M3): every new task's requirements are written down and kept in the documentation repository, traceable to plans, commits and tests.
- Where every artifact lives, and database change management in the backend repository.

## 0.4.0 — 2026-12-10

Kinds of work, new principles and a reorganized, stack-neutral handbook.

### Kinds of work

- Project stage guidance: greenfield projects adopt the handbook's defaults as their conventions; brownfield projects keep their own and record gaps (rules WORK-01 to WORK-06).
- A one-page card per task type. Change tasks: feature, bug fix, hotfix, refactoring, maintenance, modernization. Knowledge tasks: code comprehension, business documentation, research, evaluation, analysis, design and planning, prototype.

### Rules

- GEN-10 (new): fit the solution to the problem, avoiding both over-engineering and over-simplification.
- GEN-11 (new): plan large tasks and implement them gradually in small, complete steps.
- Every rule has a card header: when it applies, how it is enforced and how it is checked.

### Structure

- Chapters are grouped into `shared/` and `backend/` folders, with placeholder pages for the planned frontend, architecture and testing parts. Rule IDs are unchanged; page links changed.
- The core chapters are independent of language, framework and database; .NET specifics moved to an optional [stack note](v0/stacks/dotnet.md).
- New settings: `project.stage`, `project.parts`, `architecture.style`, `architecture.patterns`, `frontend.style` and `stackNotes`.
- The overview has reading paths by role, project stage and task type; the home page is updated.

### Planning

- A [references](v0/references.md) page lists the external sources behind the handbook, including AI-native delivery and modernization sources.
- A [roadmap](ROADMAP.md) to 1.0 covers shared, backend and frontend parts, architecture styles, testing, an AI-native delivery lifecycle, refactoring and modernization, and lower reading cost for agents.

## 0.3.0 — 2026-12-10

- Expand the site home page: why the handbook exists, what each chapter covers, how to adopt it in a project, how versions work and how to contribute.

## 0.2.0 — 2026-12-10

Initial release: one set of software engineering guidelines for humans and AI agents alike, with no separate edition for agents.

### Contents

- **Working principles** (GEN): preserve behavior, stay in scope, follow the local dialect, treat missing evidence as uncertainty, ask before departing from a requirement, report honestly, protect secrets.
- **Code style and structure** (CODE): visible business sequences, explicit validation, natural use of loops, queries and fluent APIs, preserved result vocabulary and save ownership, helper and class boundaries, exception handling, local naming and formatting, test conventions, and code comments.
- **API design** (API): URL style and length, allowed HTTP methods with approval for others, project and version route prefix, error contracts, sorting, development-only API documentation, local-testing inputs, authorization and response metadata.
- **Retries, idempotency and operation lifetime** (REL): correlating retried attempts, atomic claims before side effects, replaying outcomes through the retry window, keeping accepted work alive, and choosing a workaround.
- **Data and persistence** (DATA): ID allocation, modification metadata and default list order, date-only filter boundaries, a single application connection, independent database test modes, a complete read-only schema test script, and keeping image content out of databases.
- **Integrations and payments** (INT): shared provider and validation messages, a single owner for authorization checks, and no paid fulfilment without a verified payment.
- **Documentation** (DOC) and **Persian documentation** (FA): documentation location and synchronization, resumable reviews, evidence-based writing, languages, and Persian tone, typography, numbers, dates and layout.
- **Change workflow** (FLOW): preparation, commit hygiene, handoff, and a review checklist.

### Project settings

A project records its tradeoffs in `handbook.settings.json`, using the provided example and JSON schema:

- `api.urlStyle` (`short` or `long`) and `api.maxUrlLength` (default 79).
- `api.allowedHttpMethods` (default `GET` and `POST`).
- `documentation.location` (default `same-repository`), `documentation.path` and `documentation.separateRepositorySuffix`.
- `documentation.languages` (primary first, default `en`).
- `codeComments.language` and `codeComments.policy`.
