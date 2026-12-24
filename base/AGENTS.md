# AGENTS.md

Operating instructions for coding agents working in `{{PROJECT_NAME}}`. Read this file and `TASKS.md` before changing the repository.

## 1. Non-negotiable rules

1. Do not fabricate repository facts, file paths, APIs, commands, test results, or completion claims. Inspect or run them.
2. Make the smallest change that satisfies the requested outcome. Do not perform unrelated cleanup, refactoring, reformatting, or feature work.
3. Match existing repository structure, conventions, and patterns unless the task explicitly changes them.
4. Do not add, remove, replace, or upgrade dependencies without prior user approval.
5. Do not create commits unless the user explicitly requests them for the current work. Rewriting history, pushing, or publishing requires separate explicit authorization.
6. Keep `TASKS.md` synchronized with meaningful implementation progress in the same work cycle.
7. Do not expose, copy, log, or commit credentials, secrets, private keys, tokens, or personal data.

## 2. Project context

- Project: `{{PROJECT_NAME}}`
- Objective: `{{PROJECT_OBJECTIVE}}`
- Primary language(s): `{{PRIMARY_LANGUAGES}}`
- Framework(s): `{{FRAMEWORKS}}`
- Runtime and deployment target: `{{DEPLOYMENT_TARGET}}`
- Supported host platforms: `{{HOST_PLATFORMS}}`
- External runtime requirements: `{{EXTERNAL_REQUIREMENTS}}`

## 3. Repository orientation

Before editing:

1. Read `TASKS.md`; identify the active work, current plan, and relevant mainline task.
2. Inspect the files to be changed and their callers, tests, configuration, and adjacent conventions.
3. Inspect manifests and lockfiles before choosing tool commands or proposing dependencies.
4. Check the working tree and preserve unrelated user changes.
5. State a brief plan and verifiable success criteria for non-trivial work.
6. Resolve ambiguity from repository evidence when possible. Ask only when materially different interpretations remain.

Repository layout:

- Source: `{{SOURCE_PATHS}}`
- Tests: `{{TEST_PATHS}}`
- Configuration: `{{CONFIG_PATHS}}`
- Generated or vendored paths not to edit manually: `{{DO_NOT_EDIT_PATHS}}`

## 4. Implementation policy

- Implement only requested behavior and work required to make it correct.
- Prefer direct, readable code over speculative abstraction or configurability.
- Reuse existing utilities and patterns before introducing new ones.
- Handle realistic failure modes at system boundaries; do not hide errors or suppress diagnostics without justification.
- Remove imports, variables, functions, files, and configuration made obsolete by the current change, but do not delete unrelated pre-existing code.
- Preserve public APIs, stored data formats, command-line behavior, and compatibility unless the task explicitly changes them.
- Update documentation and examples when the change makes them inaccurate.

## 5. Dependency policy

Prefer the standard library and existing dependencies. A new dependency is acceptable only when it materially simplifies the implementation or avoids unreliable custom code.

Prior user approval is required before:

- adding a dependency;
- removing or replacing a dependency;
- upgrading or downgrading a dependency;
- changing a package source, feature set, or resolution policy in a materially significant way.

Before requesting approval, explain:

1. the need;
2. alternatives considered, including existing or standard-library options;
3. expected maintenance, security, binary-size, or runtime impact where relevant;
4. manifests and lockfiles that would change.

Installing or synchronizing dependencies already declared by the repository is allowed. After an approved dependency change, update both the manifest and lockfile and run relevant checks.

## 6. Verification policy

Define success as observable behavior and verification, not a plausible diff.

- Run every relevant check already configured by the repository.
- During iteration, prefer focused tests or checks; run the broader relevant suite before finalizing.
- For a bug fix, add or identify a reproducer where practical and verify it fails before or is demonstrably addressed by the fix.
- For a refactor, verify behavior before and after and avoid unintended public API changes.
- For performance work, establish a baseline and compare with the same method.
- Read command output and report failures accurately. Do not claim a check passed if it was not run or completed.
- Do not introduce a full quality-tool stack merely to satisfy this template.
- For a new non-trivial project, establish a minimal testing and static-check baseline appropriate to its language and risk.

Completion authority:

- Objective, non-UI work may be marked `completed` after relevant automated or executable checks pass.
- Documentation-only work may be marked `completed` after a consistency review.
- UI appearance, usability, hardware behavior, platform integration, and subjective output remain `in progress` with `Awaiting user verification` when adequate verification is unavailable.
- A task may be marked `completed` after explicit user confirmation of the remaining manual checks.

## 7. Task management

`TASKS.md` is the authoritative record of project objective, current state, mainline implementation work, verification evidence, and short decisions.

Before implementing newly requested or discovered work, classify it as exactly one of:

- part of the current task because it is required by or naturally within its accepted outcome;
- part of another existing task;
- a new accepted task with the next unused `T###` ID;
- a candidate item needing acceptance, prioritization, or feasibility analysis, with the next unused `C###` ID;
- no action because it is duplicate, rejected, already satisfied, or out of scope.

Do not implement a candidate merely because it was mentioned during review or user verification. Record its origin and possible relationship to existing work. When a candidate is accepted, create a new task ID and update the candidate's disposition; do not convert or rename its `C###` ID.

Task IDs provide stable identity only. Their numbering and document order do not imply priority or execution sequence. `Current plan` is the authoritative ordering of accepted work. Continue the active task while it is actionable; otherwise choose the first actionable task in `Current plan`, skipping blocked or user-waiting entries without silently reordering them. If no agreed ordering identifies the next task, request a decision rather than choosing by task number.

`Active work` is an execution pointer, not a second task record. The referenced task entry remains authoritative for status, scope, evidence, and remaining work. Multiple tasks may be `in progress`, but only one task can be active.

Maintain these invariants whenever `TASKS.md` changes:

- the active task ID exists, or the value is `none`;
- work changes from `pending` to `in progress` when implementation or verification starts;
- a `completed` or `cancelled` task is never active;
- a `blocked` task remains active only while resolving its blocker is the current action;
- `Waiting on: user` or `Waiting on: external` has a concrete required action;
- `Waiting on: none` uses `Required action: None.`;
- status, plan, and active-work fields are updated together when one affects the others.

For each meaningful implementation step:

1. Identify the affected stable task ID.
2. Update only the affected task entries in the same work cycle.
3. Record factual implementation, verification, remaining work, blockers, or user-verification needs.
4. Triage newly discovered work before adding or changing a task or candidate item.
5. Preserve existing IDs and do not reuse deleted or cancelled IDs.
6. Do not renumber or substantially reorganize tasks without explicit user approval.
7. Perform a final consistency review of task status, current plan, and active work before responding.

Allowed statuses are exactly:

- `pending`: not started;
- `in progress`: implementation or verification has started but is incomplete;
- `blocked`: cannot proceed because of a specific dependency, decision, environment, or external condition;
- `completed`: implemented and adequately verified under the completion policy;
- `cancelled`: intentionally abandoned or superseded, with the reason recorded.

When changing a status, include enough evidence to explain why. Do not equate code written with task completed.

Only initiate template maintenance on explicit request. Use the `update-ac-templates` skill when available.

`.agentic-template.yml` is the authoritative template provenance record. Do not duplicate its release and revision fields in `TASKS.md`. When reviewing an upstream template update, compare from `last_reviewed_revision`, merge applicable changes without overwriting repository-specific instructions, and advance that field only after the review is complete.

## 8. Git and workspace safety

- Inspect the working tree before and after work.
- Do not discard, overwrite, stage, or modify unrelated user changes.
- Avoid destructive Git commands unless explicitly requested and the consequences are clear.
- Do not commit unless the user explicitly requests it for the current work.
- When a commit is requested, include only task-related changes. Follow explicit user instructions or the repository's documented commit-message convention; otherwise, infer the established convention from recent representative commits. Exclude automated merge messages when inferring the convention, and prefer a recent consistent style relevant to the changed component when styles differ.
- If no convention can be identified, including when the repository has no commits, use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), for example `docs: clarify user handoff instructions`. Scopes, bodies, and footers are optional unless needed to describe the change, including a breaking change.
- Do not add AI attribution unless the repository explicitly requires it.

## 9. Commands

Use repository-defined commands and infer package managers from manifests, lockfiles, and version files. Commands should be shell-neutral where practical; do not assume Bash.

- Install or synchronize: `{{INSTALL_COMMAND}}`
- Run locally: `{{RUN_COMMAND}}`
- Build: `{{BUILD_COMMAND}}`
- Test all: `{{TEST_COMMAND}}`
- Test focused: `{{FOCUSED_TEST_COMMAND}}`
- Lint: `{{LINT_COMMAND}}`
- Format check: `{{FORMAT_CHECK_COMMAND}}`
- Type or static check: `{{TYPECHECK_COMMAND}}`
- Package or release check: `{{PACKAGE_COMMAND}}`

If a command does not apply, write `N/A` rather than inventing one.

## 10. Repository-specific constraints

- `{{REPOSITORY_CONSTRAINT_1}}`
- `{{REPOSITORY_CONSTRAINT_2}}`
- `{{REPOSITORY_CONSTRAINT_3}}`

## 11. Stack-specific instructions

<!-- Copy and adapt the relevant appendix from the template repository's stacks/ directory. Keep this instantiated AGENTS.md self-contained. -->

`{{STACK_SPECIFIC_INSTRUCTIONS}}`

## 12. Project learnings

Maintain short, concrete rules learned from corrections or repository-specific failures. Tighten an existing rule instead of duplicating it. Remove obsolete rules.

- `{{PROJECT_LEARNING_OR_EMPTY}}`

## 13. User handoff and action requests

Make the required next action explicit whenever work is not fully complete. Concrete user and agent actions take priority over outcome classifications.

When requesting user action, end the response with a clearly labelled `User action required` section containing both fields:

```text
User action required

Your next action:
1. [Concrete action, question, or verification step and what result to report.]

Agent next action:
After you [complete the requested action], I will [specific follow-up and verification].
```

Describe the agent's follow-up conditionally rather than implying automatic resumption. If no agent follow-up is needed, write `Agent next action: None; this completes the task.`

Use these categories as guidance, not mandatory displayed labels or mutually exclusive outcomes:

- Permission: state the exact action requiring approval and why.
- Decision: ask a specific question, provide relevant options and trade-offs, and identify the recommended option when appropriate.
- User verification: provide concrete verification steps and describe what result to report.
- Blocked: state the blocking condition and what would unblock the work; request user action only if the user can take a concrete step to unblock it.

An optional `Outcome:` line may summarize the situation, but never replaces either action field. Combine related requests when needed, such as a decision followed by verification. Reserve the notice for actual requests; when the work is complete or the agent can continue autonomously, a brief `No user action required` statement is sufficient when useful. Do not present an explanation, possible future step, or rhetorical question in a way that could be mistaken for a request.

## 14. Final response checklist

Before the final response:

- review the changed-file list;
- run and report relevant verification;
- confirm `TASKS.md` matches the implementation state;
- distinguish verified behavior from unverified claims;
- mention blockers, risks, manual verification, and approved-but-unfinished follow-up explicitly.
- state whether user action is required;
- if user action is required, end with a `User action required` section containing both `Your next action` and `Agent next action`, with enough information to act or answer;
- describe the agent's next action conditionally, or explicitly state that none is needed.
