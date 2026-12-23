# Project settings

Some rules in this handbook are tradeoffs that reasonable projects decide differently. A project records its choices in one file, and every contributor — human or agent — applies the rules with those values.

## SET-01 — Where the settings live

**Applies when:** setting up or changing a repository that follows the handbook · **Enforcement:** tool + review · **Check:** the repository root has a `handbook.settings.json` that validates against the schema.

Put a file named `handbook.settings.json` in the root of **each** repository, so every codebase carries its own settings and anyone who opens it, person or agent, finds them without looking elsewhere. When a project spans several repositories, the shared values (such as `repositories`) are the same in every file, and part-specific values may differ. Start from the [example](handbook.settings.example.json), or from the [annotated example](handbook.settings.annotated.jsonc), which lists every setting with its options and default in a comment above it (leave the comments out of your copy: the settings file is plain JSON). Validate it against the [JSON schema](handbook.settings.schema.json); the example's `$schema` line lets most editors validate it as you type.

- Every setting is optional. An omitted setting, or a missing file, means the default shown below.
- Read the file before starting a task. Rules that depend on a setting name it, for example "`api.maxUrlLength`".
- Change the file like any other contract: in its own commit, with a reason, and with the affected code and documentation updated or listed as migration gaps.
- JSON has no comments. Explain non-default choices in the project's documentation or in the commit message.

## SET-02 — Share common settings with `extends`

**Applies when:** several repositories or teams share most of their settings · **Enforcement:** tool + review · **Check:** shared values live in one file that the others extend; the resolved settings validate against the schema.

Put the shared values in one settings file, for example in the documentation repository or an organization-wide repository, and point to it from each repository's file with `extends`: a path relative to the file, or an `https` URL. The extending file then contains only what differs. Settings resolve in this order:

1. Start from the handbook defaults.
2. Apply the extended file, after resolving its own `extends`, if it has one.
3. Apply the file itself. **Objects merge** key by key; **lists and single values replace** the inherited value as a whole, so a list never grows by accident.

A chain of `extends` must not loop. Pin URLs to a version or commit, so a change to the shared file reaches each repository through a reviewed change, not silently.

## SET-03 — Use the nearest settings file in repositories with several codebases

**Applies when:** one repository holds several codebases, for example a backend and a frontend · **Enforcement:** review · **Check:** each codebase folder that needs different settings has its own `handbook.settings.json`; it extends the root file instead of copying it.

A `handbook.settings.json` in a subfolder applies to everything under that folder. For a file being changed, the **nearest** settings file, walking up from the file's folder to the repository root, is the one that applies. Give the subfolder file `"extends": "../handbook.settings.json"` (or the right relative path) so that it holds only its differences and the shared values stay in one place.

## SET-04 — Keep personal defaults in a user-level settings file

**Applies when:** a person uses the handbook in many projects, or in projects without their own settings file · **Enforcement:** review · **Check:** the user-level file holds personal defaults only; every project-level value overrides it.

A user-level `handbook.settings.json` holds the defaults one person wants everywhere, typically agent preferences such as `agents.challenge` or extra `agents.checkpoints`. Keep it at:

| System | Path |
| --- | --- |
| Linux and macOS | `$XDG_CONFIG_HOME/software-engineering-handbook/handbook.settings.json`, by default `~/.config/software-engineering-handbook/handbook.settings.json` |
| Windows | `%APPDATA%\software-engineering-handbook\handbook.settings.json` |

Settings resolve from the most general to the most specific, each layer merging over the one before it as in [SET-02](#set-02--share-common-settings-with-extends):

```mermaid
flowchart LR
    D[Handbook defaults] --> U[User-level file] --> E[Files the project extends] --> P[Repository file] --> F[Nearest folder file]
```

The project always wins: a user-level file never overrides what a repository decides, and it should not hold project facts such as `project`, `repositories` or `delivery`. In a project without a settings file, the user-level file and the handbook defaults apply. Point your agent tools to the user-level file through their user-level instructions ([user-level setup](adoption/user-level-setup.md)).

## Settings

| Setting | Values | Default | Used by |
| --- | --- | --- | --- |
| `extends` | Relative path or `https` URL of a settings file | None | [SET-02](#set-02--share-common-settings-with-extends) |
| `handbookVersion` | Handbook version, such as `0.33.0` | Latest version | All chapters |
| `project.stage` | `greenfield`, `brownfield` | `brownfield` | [Kinds of work](work/README.md), [GEN-03](shared/working-principles.md#gen-03--follow-the-local-dialect-first) |
| `repositories.backend` | Repository name | `main` | [Where content lives](#repositories) |
| `repositories.frontend` | Repository name | `main` | [Where content lives](#repositories) |
| `repositories.documentation` | Repository name | `main` | [DOC-01](shared/documentation.md#doc-01--keep-documentation-where-the-project-settings-say) |
| `requirements.path` | Folder inside `documentation.path` | `requirements` | [REQ-02](lifecycle/requirements.md#req-02--keep-one-file-per-requirement-in-the-documentation-repository) |
| `requirements.idPrefix` | Upper-case letters and digits, starting with a letter | `R` | [REQ-02](lifecycle/requirements.md#req-02--keep-one-file-per-requirement-in-the-documentation-repository) |
| `planning.estimationUnit` | `t-shirt`, `story-points`, `ideal-days`, `none` | `t-shirt` | [PLAN-02](lifecycle/planning-and-estimation.md#plan-02--estimate-with-ranges-in-the-projects-unit) |
| `workflow.planRequired` | `large-tasks`, `all-changes`, `on-request` | `large-tasks` | [FLOW-04](shared/change-workflow.md#flow-04--move-from-requirement-to-plan-to-change-to-review) |
| `workflow.planLocation` | `pull-request`, `documentation-repository` | `pull-request` | [FLOW-04](shared/change-workflow.md#flow-04--move-from-requirement-to-plan-to-change-to-review) |
| `agents.challenge` | `blocking-only`, `significant`, `all` | `significant` | [AGT-02](agents/challenge-and-autonomy.md#agt-02--raise-the-concerns-the-project-asks-for-and-always-the-critical-ones) |
| `agents.autonomy` | `advise`, `implement`, `deliver` | `implement` | [AGT-04](agents/challenge-and-autonomy.md#agt-04--act-only-within-the-configured-autonomy) |
| `agents.approvalRequiredFor` | List of `new-dependency`, `schema-change`, `public-api-change`, `security-sensitive`, `file-deletion`, `external-calls`, `configuration-change`, `scope-change` | `["new-dependency", "schema-change", "public-api-change", "security-sensitive", "scope-change"]` | [AGT-04](agents/challenge-and-autonomy.md#agt-04--act-only-within-the-configured-autonomy) |
| `agents.topology` | `single`, `author-reviewer`, `lead-workers` | `single` | [AGT-07](agents/collaboration.md#agt-07--choose-the-simplest-topology-that-pays-off) |
| `agents.maxParallel` | Integer, 1 or more | `3` | [AGT-07](agents/collaboration.md#agt-07--choose-the-simplest-topology-that-pays-off) |
| `agents.checkpoints` | List of `unclear-requirement`, `plan`, `before-commit`, `before-pull-request`, `before-merge` | `["unclear-requirement", "plan", "before-merge"]` | [AGT-09](agents/collaboration.md#agt-09--stop-at-the-configured-checkpoints) |
| `agents.models.<size>.model` | Model name as the agent tool names it; `<size>` is `S`, `M`, `L` or `XL` | Not set: the tool's model is used | [AGT-12](agents/models-and-usage.md#agt-12--size-agent-work-by-difficulty-and-risk-and-use-the-matching-model-and-effort) |
| `agents.models.<size>.effort` | Effort level as the agent tool names it, such as `low` or `high` | Not set: the tool's default | [AGT-12](agents/models-and-usage.md#agt-12--size-agent-work-by-difficulty-and-risk-and-use-the-matching-model-and-effort) |
| `agents.accounting.record` | `none`, `handoff`, `repository`, `tracker` | `none` | [AGT-15](agents/models-and-usage.md#agt-15--record-token-and-model-usage-honestly-when-the-project-asks-for-it) |
| `agents.accounting.path` | Folder inside `documentation.path` | `agent-usage` | [AGT-15](agents/models-and-usage.md#agt-15--record-token-and-model-usage-honestly-when-the-project-asks-for-it) |
| `agents.accounting.unit` | `task`, `pull-request` | `task` | [AGT-15](agents/models-and-usage.md#agt-15--record-token-and-model-usage-honestly-when-the-project-asks-for-it) |
| `agents.accounting.pullRequest` | `true`, `false` | `false` | [AGT-15](agents/models-and-usage.md#agt-15--record-token-and-model-usage-honestly-when-the-project-asks-for-it) |
| `delivery.<part>.branching.strategy` | `trunk-based`, `github-flow`, `gitflow`, `release-branches` | `trunk-based` | [BR](delivery/branching.md) |
| `delivery.<part>.branching.namePattern` | Pattern with `<type>`, `<requirement>`, `<short-title>` | `<type>/<requirement>-<short-title>` | [BR](delivery/branching.md) |
| `delivery.<part>.branching.mergeMethod` | `squash`, `rebase`, `merge` | `squash` | [BR](delivery/branching.md) |
| `delivery.<part>.branching.maxBranchAgeDays` | Whole number of days | `3` | [BR](delivery/branching.md) |
| `delivery.<part>.versioning.scheme` | `semver`, `calver`, `build-number` | `semver` | [VER](delivery/versioning.md) |
| `delivery.<part>.versioning.source` | `git-tag`, `file` | `git-tag` | [VER](delivery/versioning.md) |
| `delivery.<part>.versioning.commitConvention` | `conventional`, `free` | `conventional` | [VER](delivery/versioning.md) |
| `delivery.<part>.versioning.changelog` | `manual`, `generated` | `manual` | [VER](delivery/versioning.md) |
| `delivery.<part>.deployment.mode` | `continuous-delivery`, `continuous-deployment` | `continuous-delivery` | [CD](delivery/pipelines-and-deployment.md) |
| `delivery.<part>.deployment.strategy` | `rolling`, `blue-green`, `canary`, `recreate`, `atomic` | backend `rolling`, frontend `atomic` | [CD](delivery/pipelines-and-deployment.md) |
| `delivery.<part>.deployment.environments` | Ordered list of environment names | `["development", "staging", "production"]` | [CD](delivery/pipelines-and-deployment.md) |
| `delivery.<part>.deployment.featureFlags` | `true`, `false` | `false` | [CD](delivery/pipelines-and-deployment.md) |
| `project.parts` | List of `backend`, `frontend` | `["backend", "frontend"]` | Which part folders to read; `shared/` always applies |
| `architecture.style` | `monolith`, `modular-monolith`, `microservices` | `monolith` | [Architecture](architecture/README.md) |
| `architecture.patterns` | List of `event-driven`, `cqrs`, `event-sourcing`, `saga` | `[]` | [Architecture](architecture/README.md) |
| `frontend.style` | `single-app`, `micro-frontends` | `single-app` | [Frontend structure](frontend/structure.md) |
| `frontend.prototyping.tool` | `html`, `figma`, `penpot`, `excalidraw`, `quant-ux` | `html` | [UX-02](frontend/ui-prototyping.md#ux-02--keep-prototypes-where-the-settings-say) |
| `frontend.prototyping.location` | `frontend-repository`, `documentation-repository` | `frontend-repository` | [UX-02](frontend/ui-prototyping.md#ux-02--keep-prototypes-where-the-settings-say) |
| `frontend.prototyping.path` | Folder in that repository | `prototypes` | [UX-02](frontend/ui-prototyping.md#ux-02--keep-prototypes-where-the-settings-say) |
| `backend.jobs.hosting` | `in-process`, `separate-worker` | `in-process` | [JOB-01](backend/background-jobs.md#job-01--choose-the-kind-of-job-and-where-it-runs) |
| `backend.caching.layers` | List of `http`, `in-process`, `distributed` | `[]` | [CACHE-02](backend/caching.md#cache-02--choose-the-layer-deliberately) |
| `backend.logging.sinks` | List of `console`, `file`, `database`, `syslog`, `opentelemetry`, `elasticsearch`, `loki`, `seq`, `splunk`, `datadog`, `cloud` | `["console"]` | [LOG-05](backend/logging.md#log-05--choose-sinks-for-the-environment-and-keep-them-from-hurting-the-application) |
| `backend.jobs.statistics` | `logs`, `database` | `logs` | [JOB-09](backend/background-jobs.md#job-09--keep-job-run-statistics-where-the-settings-say) |
| `backend.jobs.statisticsRetentionDays` | Whole number of days | `30` | [JOB-09](backend/background-jobs.md#job-09--keep-job-run-statistics-where-the-settings-say) |
| `backend.persianText.normalization` | `none`, `stored-text`, `search-key` | `none` | [DATA-06](backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching), [CACHE-08](backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) |
| `backend.persianText.digits` | `western`, `keep` | `western` | [DATA-06](backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching), [CACHE-08](backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups) |
| `stackNotes` | List of stack note names, such as `dotnet` or `java` | `[]` | [Stack notes](stacks/README.md) |
| `testing.shape.backend` | `pyramid`, `trophy` | `pyramid` | [TEST-02](testing/core.md#test-02--choose-and-record-a-test-shape-for-each-part) |
| `testing.shape.frontend` | `pyramid`, `trophy` | `trophy` | [TEST-02](testing/core.md#test-02--choose-and-record-a-test-shape-for-each-part) |
| `operations.alerting.channels` | List of `email`, `sms`, `phone-call`, `slack`, `microsoft-teams`, `telegram`, `mattermost`, `discord`, `google-chat`, `webhook`, `incident-platform` | `["email"]` | [OBS-06](operations/monitoring-and-observability.md#obs-06--send-outage-alerts-to-the-configured-channels-including-messenger-bots) |
| `operations.alerting.messengerBot.platform` | `slack`, `microsoft-teams`, `telegram`, `mattermost`, `discord`, `google-chat`, `webhook` | None (no bot) | [OBS-06](operations/monitoring-and-observability.md#obs-06--send-outage-alerts-to-the-configured-channels-including-messenger-bots) |
| `operations.alerting.messengerBot.channel` | Team channel or group name | None | [OBS-06](operations/monitoring-and-observability.md#obs-06--send-outage-alerts-to-the-configured-channels-including-messenger-bots) |
| `operations.alerting.messengerBot.minimumSeverity` | `critical`, `warning`, `info` | `warning` | [OBS-06](operations/monitoring-and-observability.md#obs-06--send-outage-alerts-to-the-configured-channels-including-messenger-bots) |
| `operations.alerting.messengerBot.postRecoveries` | `true`, `false` | `true` | [OBS-06](operations/monitoring-and-observability.md#obs-06--send-outage-alerts-to-the-configured-channels-including-messenger-bots) |
| `security.asvsLevel` | `1`, `2`, `3` | `2` | [SEC-01](shared/security.md#sec-01--choose-an-asvs-level-and-verify-against-it) |
| `api.errorFormat` | `project`, `rfc9457` | `project` | [ERR-03](shared/error-handling.md#err-03--use-one-error-format-for-each-public-api) |
| `api.urlStyle` | `short`, `long` | `short` | [API-01](backend/api-design.md#api-01--keep-urls-within-the-configured-style) |
| `api.maxUrlLength` | Integer, inclusive, at least 20 | `79` | [API-01](backend/api-design.md#api-01--keep-urls-within-the-configured-style) |
| `api.allowedHttpMethods` | Non-empty list of `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` | `["GET", "POST"]` | [API-02](backend/api-design.md#api-02--use-the-allowed-http-methods-obtain-approval-for-others) |
| `documentation.path` | Folder in the documentation repository (`.` for the whole repository) | `docs` | [DOC-01](shared/documentation.md#doc-01--keep-documentation-where-the-project-settings-say) |
| `documentation.languages` | Non-empty list of BCP 47 tags, primary first | `["en"]` | [DOC-06](shared/documentation.md#doc-06--documentation-languages) |
| `documentation.diagrams.architecture` | `mermaid`, `plantuml`, `structurizr`, `d2` | `mermaid` | [DOC-07](shared/documentation.md#doc-07--draw-architecture-with-c4-and-design-with-uml-as-text) |
| `documentation.diagrams.design` | `mermaid`, `plantuml`, `d2` | `mermaid` | [DOC-07](shared/documentation.md#doc-07--draw-architecture-with-c4-and-design-with-uml-as-text) |
| `userDocumentation.formats` | List of `markdown`, `asciidoc`, `html`, `pdf`, `database` | `["markdown"]` | [UDOC-02](shared/user-documentation.md#udoc-02--keep-user-documentation-where-and-how-the-settings-say) |
| `userDocumentation.repository` | `backend`, `frontend`, `documentation` | `backend` | [UDOC-02](shared/user-documentation.md#udoc-02--keep-user-documentation-where-and-how-the-settings-say) |
| `userDocumentation.path` | Folder in that repository | `user-docs` | [UDOC-02](shared/user-documentation.md#udoc-02--keep-user-documentation-where-and-how-the-settings-say) |
| `userDocumentation.serveInApp` | `true`, `false` | `false` | [UDOC-05](shared/user-documentation.md#udoc-05--serve-documentation-in-the-application-when-selected) |
| `userDocumentation.languages` | List of language tags | `documentation.languages` | [UDOC-01](shared/user-documentation.md#udoc-01--update-user-documentation-with-every-user-visible-change) |
| `codeComments.language` | BCP 47 tag | `en` | [CODE-16](shared/code-style.md#code-16--write-comments-in-the-configured-language-and-policy) |
| `codeComments.policy` | `minimal`, `explain-why`, `document-public-api` | `explain-why` | [CODE-16](shared/code-style.md#code-16--write-comments-in-the-configured-language-and-policy) |

## Choosing between the options

### Project stage

| | `greenfield` | `brownfield` (default) |
| --- | --- | --- |
| Conventions | The handbook's defaults become the project's conventions | The existing code's conventions win; handbook defaults fill gaps only |
| First work | Settings file, agent instructions, architecture decision, formatters, linters, tests and CI gates before features | Understand the current code before changing it |
| Differences from the handbook | Not expected; fix them early | Recorded as migration items, never fixed in passing |

A project usually starts as `greenfield` and switches to `brownfield` once its conventions are established in code.

### Parts, architecture and stack notes

These settings only decide **what to read**. `project.parts` limits reading to the shared part plus the listed parts. `architecture.style` and `architecture.patterns` select the matching architecture sections, and `frontend.style` the matching parts of [frontend structure](frontend/structure.md). `stackNotes` lists the [stack notes](stacks/README.md) that map rules to the project's languages and frameworks. A project records why it chose its architecture in an architecture decision record, not in the settings file.

### URL style

| | `short` (default) | `long` |
| --- | --- | --- |
| URL length | At most `api.maxUrlLength` characters, and within infrastructure limits | Infrastructure limits only |
| Parameters | Prefer a request body; convert a GET to POST when its URL would exceed the limit | Reads may use query strings; use a body when parameters are large or sensitive |
| Good for | Strict gateways or proxies, deep route prefixes, consistent POST-based APIs | Cache-friendly and bookmarkable reads, public REST-style APIs |
| Cost | More POST operations that are actually reads | Must track every proxy's limit; sensitive values must still never go in URLs |

### Test shape

| | `pyramid` | `trophy` |
| --- | --- | --- |
| Most effort in | Small tests of logic without I/O | Medium tests of parts working together, on top of static checks |
| Good for | Business rules, calculations and services whose logic can be isolated | User interfaces and glue code whose value lies in how pieces interact |
| Cost | Can miss integration problems if medium tests are too few | Slower suites; needs disposable dependencies or good network fakes |

Both shapes keep large tests few and run static checks always.

### Prototyping tool

| Tool | License and cost | Fidelity | Good for | Watch out for |
| --- | --- | --- | --- | --- |
| `html` (default) | Free; no tool needed | Low to high | Reviewing prototypes as diffs, agents writing and reading them, using the product's real styles | Needs someone comfortable with HTML and CSS; tempting to ship as production code (UX-03) |
| `figma` | Proprietary; free plan with limits, paid plans for teams | Low to high | Teams already using it; large plugin and component ecosystem | Files live outside the repository and depend on an account and plan |
| `penpot` | Open source (MPL 2.0); free, self-hostable or hosted | Low to high | A Figma-like workflow without lock-in; design tokens; files kept on your own servers | Smaller plugin ecosystem; self-hosting means running and updating it |
| `excalidraw` | Open source (MIT); free | Low | Quick wireframes and flows; files can be committed | Not suited to high-fidelity screens |
| `quant-ux` | Open source (GPL 3.0); free, self-hostable | Low to high | Clickable prototypes with built-in usability testing and analytics | Small community |

For HTML prototypes, `location` decides the repository: the frontend repository keeps prototypes next to the code and styles they reuse; the documentation repository keeps them next to the requirements they illustrate. The two are the same when one repository holds everything.

### Background jobs

| | `in-process` (default) | `separate-worker` |
| --- | --- | --- |
| Runs in | The application's own processes | Dedicated worker processes |
| Good for | Few, light jobs; simple deployment | Heavy or many jobs; scaling jobs separately from requests |
| Watch out for | Jobs slowing down requests; every instance running schedulers ([JOB-03](backend/background-jobs.md#job-03--run-scheduled-jobs-once-per-schedule-in-an-explicit-time-zone)) | One more thing to deploy, monitor and keep compatible with the application |

`backend.jobs.statistics` set to `database` keeps a rolling table of job runs (one row per run, older rows removed after `backend.jobs.statisticsRetentionDays`), useful when operators have no log platform or the application shows job history itself. `logs` keeps run records in the logs only.

### Caching

`backend.caching.layers` lists the cache layers in use, so contributors know which exist before adding another. An empty list means the project does not cache. The trade-offs of each layer are in [CACHE-02](backend/caching.md#cache-02--choose-the-layer-deliberately).

### Log sinks

`backend.logging.sinks` lists every place logs are written in production; other environments may use fewer. Combine a local sink (`console` or `file`) with one central platform for systems with more than one instance. The trade-offs of each sink are in [LOG-05](backend/logging.md#log-05--choose-sinks-for-the-environment-and-keep-them-from-hurting-the-application).

### Persian text

`backend.persianText.normalization` fixes searches that miss rows because the same Persian word was typed with different characters, such as Arabic «ي» and «ك» ([DATA-06](backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching)).

| | `none` (default) | `stored-text` | `search-key` |
| --- | --- | --- | --- |
| Saved text | As entered | Normalized | As entered, plus a normalized key column |
| Search finds | Exact characters only | Letter and digit variants | Also variants in half-spaces, hamza and vowel marks |
| Good for | Projects without Persian text | Simple setup; clean data for every reader, report and export | Free-text search, or text that must stay as entered |
| Cost | Persian searches miss rows | The original characters are lost; a half-space and a space still differ | An extra column and index, or cache field, for each searched field |

`backend.persianText.digits` applies to `stored-text` only: `western` turns Persian and Arabic-Indic digits into `0–9` in saved text and phrases; `keep` leaves digits as entered, so `۱۲` and `12` do not match. A search key always uses `0–9`.

Both settings also apply to text written to and searched in a cache ([CACHE-08](backend/caching.md#cache-08--normalize-persian-text-in-the-cache-and-in-cache-lookups)). The [stack notes](stacks/README.md) have implementations in several languages.

### Estimation unit

`t-shirt` sizes are quick and do not pretend to be precise; `story-points` compare effort between items and suit teams that track velocity; `ideal-days` are easy to understand outside the team but are often read as promises; `none` suits teams that split work into similar small slices and only count them.

### Workflow

`workflow.planRequired` sets how much planning happens before code. `large-tasks` keeps small fixes lightweight while large changes get a reviewed plan; `all-changes` suits teams where agents do most of the work and every change should be reviewed as a plan first; `on-request` leaves it to the person assigning the task. `workflow.planLocation` keeps plans in the pull request description, where they are reviewed with the code, or as files in the documentation repository, where they outlive the pull request and can be resumed by anyone.

### Agents

`agents.challenge` sets how much agents push back: `blocking-only` for teams that want agents to do what they are told, `significant` (default) for most teams, `all` for exploratory work where every idea is welcome. Correctness, security, data, privacy and legal concerns are raised at every level. `agents.autonomy` and `agents.approvalRequiredFor` set how far agents go alone: start with `implement` and the default approval list, and move to `deliver` once agents' pull requests are routinely good; keep the limits enforced by the agent tool's permissions and branch protection ([AGT-05](agents/challenge-and-autonomy.md#agt-05--enforce-autonomy-with-permissions-branch-protection-and-gates)). `agents.topology` adds a second agent as reviewer (`author-reviewer`) or a lead with workers (`lead-workers`, at most `maxParallel` at once). `agents.checkpoints` adds stops for a person; adding `before-commit` or `before-pull-request` suits teams new to agents.

`agents.models` matters when people or agents can choose between several models or effort levels. Map each size of work to the cheapest model and effort that does that size well, for example a fast model at low effort for `S` and the strongest model at high effort for `XL`; a size left out uses the next mapped size up. Use the names the agent tool uses, and list only models approved for the project's data. `agents.accounting.record` keeps a record of token and model usage per task: `handoff` adds it to the handoff report only, which costs nothing to set up; `repository` also keeps one file per task in the documentation repository, so records can be compared later without another tool; `tracker` adds it to the task's issue instead. `agents.accounting.unit: "pull-request"` keeps one record per pull request instead of per task, which suits teams that review and merge in small pull requests; `agents.accounting.pullRequest: true` also puts the record in each pull request's description, where reviewers see it. Review the records from time to time and adjust `agents.models` when a size keeps needing a stronger model, or a cheaper one would do.

### Delivery

`<part>` is `backend` or `frontend`: each part has its own branching, versioning and deployment options, because they are released differently ([delivery](delivery/README.md)). A part that is not listed uses the defaults. For example, a backend with a public API may use `semver`, `trunk-based` and `rolling`, while its web frontend uses `build-number`, `github-flow`, `atomic` deployment and feature flags.

### Alerting

`operations.alerting.channels` lists every way alerts reach people. Include at least one channel that wakes someone up for critical alerts (`phone-call`, `sms` or `incident-platform`) when the service has on-call. `operations.alerting.messengerBot` adds a bot that posts outage alerts, and recoveries, to a team chat channel, so the whole team sees an outage as it happens. The settings name the platform and channel only; the bot's token lives in the secret store.

### Security level

| Level | For |
| --- | --- |
| `1` | Low-risk applications with no sensitive data; a first step for projects starting with security verification |
| `2` (default) | Most applications that handle personal or business data |
| `3` | Applications where a breach would be severe: payments, health, critical infrastructure |

### Error format

`project` (default) keeps the project's established error contract ([API-04](backend/api-design.md#api-04--preserve-the-public-error-contract)). `rfc9457` uses Problem Details for HTTP APIs, a standard format that clients and tools understand; choose it for new APIs that have no contract yet.

### Allowed HTTP methods

The default `["GET", "POST"]` keeps clients, gateways and firewalls simple. Add `PUT`, `PATCH` or `DELETE` when the project wants resource-oriented semantics and every layer in front of it forwards those methods. A method outside the list still needs precedent and explicit approval ([API-02](backend/api-design.md#api-02--use-the-allowed-http-methods-obtain-approval-for-others)).

### Repositories

`repositories` names the repository that holds each kind of content. Parts given the same name share one repository. Every repository of the project carries the same `repositories` values in its own settings file, so contributors and agents in any of them know where things belong.

| Layout | `backend` | `frontend` | `documentation` |
| --- | --- | --- | --- |
| One repository for everything (default) | `main` | `main` | `main` |
| Backend and documentation together, frontend separate | `shop-api` | `shop-web` | `shop-api` |
| Everything separate | `shop-api` | `shop-web` | `shopdocs` |

| | Documentation shares a code repository (preferred) | Separate documentation repository |
| --- | --- | --- |
| Review | Code and its documentation change in the same commit or pull request | Two coordinated changes, linked by revision and requirement ID |
| Good for | Keeping documentation and requirements in sync with code | Documentation with its own audience, access rules or release cadence, or shared by several code repositories |

Whatever the layout:

- Requirements, plans, decision records and project documentation live in the documentation repository, under `documentation.path`.
- Database schema, migrations, seed and reference data and schema test scripts always live in the **backend** repository, next to the code that depends on them.
- A separate documentation repository is conventionally named after the main repository with a `docs` suffix, for example `shopdocs`.

### Diagrams

The model is fixed (C4 for architecture, UML for design); only the text notation is a choice.

| | `mermaid` (default) | `plantuml` | `structurizr` | `d2` |
| --- | --- | --- | --- | --- |
| Renders natively in | GitHub, GitLab, many Markdown tools | Needs a renderer (server, plugin or pipeline step) | Structurizr tools; exports to PlantUML and Mermaid | Needs its own renderer |
| C4 | Experimental syntax; or flowcharts with C4 conventions | Mature, through the C4-PlantUML library | Built for C4: one model, many consistent views | No dedicated C4 support; drawn by convention |
| UML | Sequence, state, class, entity-relationship; activity as flowchart | The widest UML coverage | Not for UML (architecture only) | General diagrams, not UML-specific |
| Choose when | You want zero setup and diagrams that agents write reliably | You need full UML or mature C4 and can run a renderer | Several teams share one architecture model that must stay consistent | The team already uses it |

### User documentation

User documentation is for the people who use the system; project documentation (`documentation`) is for the people who build and run it. Keep user documentation in the `backend` repository (default) when it describes behavior the backend owns, so both change in one commit; in the `frontend` repository when it is mostly about screens; or in the `documentation` repository when writers who do not work in code maintain it. Add `pdf` or `html` to `formats` when users need manuals or a documentation site, generated from the Markdown or AsciiDoc source. Add `database` when the application shows help from its own tables. Set `serveInApp` when users should find help inside the application, for the exact version they use.

### Comment policy

| Policy | Comments expected |
| --- | --- |
| `minimal` | Only where code would otherwise be misleading or non-obvious. |
| `explain-why` (default) | `minimal`, plus the reasons behind constraints, workarounds, ordering and non-obvious decisions. |
| `document-public-api` | `explain-why`, plus documentation comments (XML doc, JSDoc, docstrings, …) on every public type and member. |

## Example

A project with separate backend, frontend and documentation repositories, long REST-style URLs, the full verb set, Persian primary documentation with an English translation, and English code comments:

```json
{
  "$schema": "https://mostafa-hosseinzadeh.github.io/software-engineering-handbook/v0/handbook.settings.schema.json",
  "handbookVersion": "0.33.0",
  "api": {
    "urlStyle": "long",
    "allowedHttpMethods": ["GET", "POST", "PUT", "PATCH", "DELETE"]
  },
  "repositories": {
    "backend": "shop-api",
    "frontend": "shop-web",
    "documentation": "shopdocs"
  },
  "documentation": {
    "path": ".",
    "languages": ["fa", "en"]
  },
  "codeComments": {
    "language": "en",
    "policy": "document-public-api"
  }
}
```
