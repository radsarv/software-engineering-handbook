# Change workflow and review checklist

```mermaid
flowchart LR
    A[Understand behavior] --> B[Match rules and local code]
    B --> C[Make a scoped change]
    C --> D[Verify and document]
    D --> E[Review and commit]
```

## FLOW-01 — Before editing

**Applies when:** starting any change · **Enforcement:** review · **Check:** the change description names the component, its conventions and the applicable rules.

Read the project's `handbook.settings.json` ([settings](../settings.md)); without it, the defaults apply. Name the component you are changing, a comparable method or file nearby, its validation order, its result and error vocabulary, and who saves or commits. Identify the chapters of this handbook that apply. Note any caller, contract or configuration change the task requires.

## FLOW-02 — Commit hygiene

**Applies when:** every commit · **Enforcement:** tool · **Check:** `git diff --check` and `git diff --cached --check` pass; each commit is one logical change.

- Commit in small, meaningful steps: one logical change per commit, with a message that explains what changed and why, in the configured convention ([VER-04](../delivery/versioning.md#ver-04--write-commit-messages-in-the-configured-convention)), on a branch named as [BR-03](../delivery/branching.md#br-03--name-branches-by-type-and-requirement) describes.
- Commit messages, branch names and pull request descriptions must not contain secrets or private information ([GEN-08](working-principles.md#gen-08--protect-secrets-and-sensitive-data)).
- Before every commit, `git diff --check` must pass. After staging the final changes, `git diff --cached --check` must also pass. Fix every reported problem and rerun both checks.
- Preserve unrelated local edits; do not stage them.

## FLOW-03 — Handoff

**Applies when:** finishing any task · **Enforcement:** review · **Check:** the handoff lists behavior changes, checks run, documentation and gaps.

Explain the changed behavior, the checks actually run and their results, the documentation reviewed or updated ([DOC-02](documentation.md#doc-02--synchronize-documentation-with-significant-changes)), and any departure from this handbook with its concrete reason or any unresolved gap.

## FLOW-04 — Move from requirement to plan to change to review

**Applies when:** any change beyond a trivial fix · **Enforcement:** review · **Check:** the change links its requirement and, where `workflow.planRequired` asks for one, an accepted plan; the diff matches the plan.

Non-trivial changes follow a short chain of artifacts, each reviewed before the next starts:

```mermaid
flowchart LR
    R[Requirement] --> P[Plan] --> C[Change with tests] --> V[Review against requirement and plan]
```

1. **Requirement:** what is needed and how it is accepted ([REQ-01](../lifecycle/requirements.md#req-01--start-every-task-from-a-written-requirement-in-proportion-to-its-size)).
2. **Plan:** the files and components to change, the order of the steps, and the tests that will prove each step ([GEN-11](working-principles.md#gen-11--plan-large-tasks-and-implement-them-gradually)). `workflow.planRequired` ([settings](../settings.md#workflow)) says when a written plan is required: for `large-tasks` (default, as GEN-11 defines them), for `all-changes`, or only `on-request`. `workflow.planLocation` says where plans live: in the `pull-request` description (default) or as files in the `documentation-repository`, under `plans/` in `documentation.path`.
3. **Change:** the diff, with its tests, in the plan's steps.
4. **Review:** against the requirement and the plan; anything the plan does not cover is out of scope ([REV-05](code-review.md#rev-05--review-in-passes-from-scope-to-detail)).

## FLOW-05 — Verify before saying done

**Applies when:** reporting any change as finished · **Enforcement:** review · **Check:** the handoff includes the actual output of the build, tests and linters that were run.

Before reporting a change as done, run the build, the relevant tests and the linters, and include their actual results in the handoff ([GEN-07](working-principles.md#gen-07--report-honestly)). "Should work" and "tests probably pass" are not verification. If something could not be run, say so and why. A bug fix starts with a failing test committed before the fix ([TEST-09](../testing/core.md#test-09--start-every-bug-fix-with-a-failing-regression-test)).

## Review checklist

Use this list when finishing your own change and when reviewing someone else's.

1. **Requirement** — The change implements an agreed requirement and nothing more; the pull request and commits cite its ID, and each acceptance criterion it covers has a test ([REQ-01](../lifecycle/requirements.md#req-01--start-every-task-from-a-written-requirement-in-proportion-to-its-size), [REQ-09](../lifecycle/requirements.md#req-09--trace-requirements-to-plans-code-tests-and-releases)).
2. **Scope** — The change stays within the task; no unrelated refactoring or reformatting ([GEN-02](working-principles.md#gen-02--stay-within-the-authorized-scope)).
3. **Behavior** — Validation order, error codes, state transitions, persistence ownership and public contracts are preserved except for intended changes ([GEN-01](working-principles.md#gen-01--preserve-behavior-unless-the-task-changes-it)).
4. **Readability** — The changed method reads top to bottom with visible stages, meaningful locals and familiar branches and loops ([CODE-01](code-style.md#code-01--keep-the-business-sequence-visible) to [CODE-05](code-style.md#code-05--match-decision-complexity-to-the-neighbors)).
5. **Local dialect** — Result types, helpers, class responsibilities, naming, formatting and tests match the neighbors; comments follow `codeComments.language` and `codeComments.policy` ([CODE-06](code-style.md#code-06--preserve-each-projects-result-and-error-vocabulary) to [CODE-16](code-style.md#code-16--write-comments-in-the-configured-language-and-policy)).
6. **APIs** — URLs follow `api.urlStyle` and `api.maxUrlLength` and stay within infrastructure limits; only `api.allowedHttpMethods` unless approved; route prefix; error contract verified on a real failing request; sorting contract; API docs only in Development; authorization and response metadata kept ([API-01](../backend/api-design.md#api-01--keep-urls-within-the-configured-style) to [API-08](../backend/api-design.md#api-08--keep-authorization-and-response-metadata-on-actions)).
7. **Retries** — Attempts correlated by a stable key; atomic claim before side effects; outcome persisted and replayed through the retry window; accepted work has its own lifetime where required ([REL-01](retries-and-idempotency.md#rel-01--correlate-attempts-to-one-logical-operation) to [REL-05](retries-and-idempotency.md#rel-05--choose-a-workaround-and-verify-it)).
8. **Data** — Safe ID allocation; modification metadata on create; default list order; date-only filter boundaries; one connection entry; database test modes isolated and non-destructive; schema test script updated; no image content in the database; Persian text normalized as configured, in the cache too ([DATA-01](../backend/data-and-persistence.md#data-01--allocate-ids-through-the-data-access-layer) to [DATA-06](../backend/data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching)).
9. **Integrations** — Messages resolved through the shared store; role checks in their owning layer; no paid fulfilment without a verified positive payment on every path ([INT-01](../backend/integrations-and-payments.md#int-01--resolve-provider-and-validation-messages-through-one-shared-store) to [INT-03](../backend/integrations-and-payments.md#int-03--never-fulfil-a-paid-service-without-a-verified-payment)).
10. **Security** — No secrets, sensitive logs or trusted caller-supplied identity; input validated, every request authorized on the server, new dependencies justified and scanned ([GEN-08](working-principles.md#gen-08--protect-secrets-and-sensitive-data), [SEC-02](security.md#sec-02--treat-all-input-as-untrusted-at-every-trust-boundary), [SEC-04](security.md#sec-04--authorize-every-request-on-the-server), [DEP-01](configuration-and-dependencies.md#dep-01--add-dependencies-deliberately)).
11. **Tests** — The change has the tests the [testing part](../testing/README.md#which-tests-a-change-needs) requires; no test was weakened to pass ([TEST-08](../testing/core.md#test-08--never-weaken-a-test-to-make-a-change-pass)).
12. **Verification** — Checks appropriate to the change were run and reported honestly ([GEN-07](working-principles.md#gen-07--report-honestly)).
13. **Documentation** — Affected project documentation updated in the documentation repository (`repositories.documentation`, `documentation.path`) in every language in `documentation.languages`, or the reason none was needed recorded ([DOC-02](documentation.md#doc-02--synchronize-documentation-with-significant-changes)).
14. **Commit** — Small, meaningful commits; `git diff --check` and `git diff --cached --check` pass ([FLOW-02](#flow-02--commit-hygiene)).
