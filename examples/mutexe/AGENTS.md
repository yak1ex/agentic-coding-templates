# AGENTS.md

Operating instructions for coding agents working in `mutexe`. Read this file and `TASKS.md` before changing the repository.

## 1. Non-negotiable rules

1. Do not fabricate file paths, SoundVolumeView behavior, process state, commands, or verification results.
2. Make only task-related changes; do not perform unrelated cleanup or redesign.
3. Preserve unrelated user changes in the working tree.
4. Do not add, remove, replace, or upgrade dependencies without prior user approval.
5. Do not commit unless the user explicitly requests it for the current work.
6. Update `TASKS.md` with every meaningful implementation step in the same work cycle.
7. Do not bundle or copy `soundvolumeview.exe` into the repository.

## 2. Project context

- Project: `mutexe`
- Objective: Provide a Windows desktop utility that mutes and unmutes individual processes through NirSoft SoundVolumeView.
- Primary language: Python 3
- Framework: `tkinter`
- Runtime and deployment target: Windows desktop; single Python script or packaged executable
- External runtime requirements: `soundvolumeview.exe` must be installed separately and available through `PATH`

## 3. Repository orientation

Before editing:

1. Read `TASKS.md`; identify the active work, current plan, and affected stable task.
2. Read `app.py`, relevant configuration examples, and any packaging files that the change affects.
3. Inspect `pyproject.toml`, `uv.lock`, and `.python-version` if present before selecting commands.
4. Inspect the working tree and preserve unrelated user changes.
5. State a brief plan and verifiable success criteria for non-trivial work.

Repository layout must be inferred from the checkout. Do not invent missing files or configured quality tools.

## 4. Implementation constraints

- Invoke `soundvolumeview.exe` through the project's common launch helper; do not scatter direct process-launch calls.
- Keep the external executable resolved through `PATH`.
- Preserve Windows process-launch flags and error handling established by the helper.
- Keep code and comments ASCII unless a visible icon or other deliberate UI character requires Unicode.
- Avoid comments that restate obvious code. Document non-obvious reasons and platform constraints.
- Do not add inline lint suppressions such as `# noqa`. Configure a genuinely unwanted rule project-wide only after approval.
- Preserve configuration compatibility unless a task explicitly introduces a migration.

## 5. Dependency policy

Prefer the Python standard library and dependencies already declared by the repository. Prior user approval is required before adding, removing, replacing, or upgrading a dependency.

Before requesting approval, explain the need, alternatives, maintenance impact, and files that would change. After approval, use modern `uv` project commands and update `pyproject.toml` and `uv.lock` together.

Synchronizing already declared dependencies with `uv sync` is allowed.

## 6. Python and uv

- Use the repository's declared Python version.
- Use `uv sync` for environment synchronization.
- Run commands through `uv run`.
- Use `uv add <package>` only after dependency approval.
- Do not use `uv pip install` as the normal way to mutate this managed project.
- Run configured tests and quality checks if they exist.
- At minimum, after changing `app.py`, run:

```text
uv run python -m py_compile app.py
```

If more Python files are changed, syntax-check each changed Python file or use an equivalent repository-wide check.

## 7. Verification and completion

- Read all command output and report failures accurately.
- Objective non-UI changes may be completed after relevant executable checks pass.
- UI state, appearance, live process detection, SoundVolumeView integration, and packaged executable behavior remain `in progress` with `Awaiting user verification` when they cannot be adequately exercised in the agent environment.
- Do not treat a syntax check as proof of Windows runtime behavior.

## 8. Task management

Before implementing newly requested or discovered work, classify it as part of the current task, part of another existing task, a new accepted `T###` task, a `C###` candidate needing discussion, or no action. Do not implement a candidate merely because it was mentioned during verification.

Task IDs do not express priority. Continue actionable active work first; otherwise select the first actionable item in `Current plan`. If the plan does not identify the next task, request a decision instead of choosing by task number.

`Active work` is a pointer to the current execution focus; the referenced task is authoritative. Multiple tasks may be `in progress`, but only one may be active. The active task must exist and cannot be completed or cancelled. Keep its status, plan position, waiting party, and required action consistent.

For each meaningful step:

1. Update the affected task in `TASKS.md`.
2. Record implementation and verification facts.
3. Triage newly discovered work before updating a task or candidate item.
4. Preserve all existing IDs and do not reorganize mainline tasks without explicit approval.
5. Use exactly one of: `pending`, `in progress`, `blocked`, `completed`, `cancelled`.
6. Review task status, current plan, and active work for consistency before the final response.

`.agentic-template.yml` is the authoritative template provenance record. Review later template revisions as merges and preserve repository-specific instructions.

## 9. Git safety

- Do not commit unless the user explicitly requests it for the current work.
- Do not stage or discard unrelated changes.
- When the user explicitly requests a commit, include only task-related changes and the corresponding `TASKS.md` update. Follow explicit user instructions or documented repository message rules; otherwise, infer the established convention from recent representative commits, excluding automated merge messages. When styles differ, prefer the recent consistent style relevant to the changed component.
- If no convention is identifiable, including when there are no commits, use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), for example `fix(app): handle missing SoundVolumeView executable`.
- Pushing requires a separate explicit request.

## 10. Final response checklist

- List changed files.
- Report checks actually run and their results.
- State the `TASKS.md` status changes.
- Identify Windows, UI, external-tool, or packaging behavior still awaiting user verification.
- When requesting user action, end with a `User action required` section containing both `Your next action` (concrete steps and what result to report) and `Agent next action` (conditional follow-up, such as "After you report the results, I will address failures and update the task status"). If no follow-up is needed, write `Agent next action: None; this completes the task.`
- Outcome labels are optional; combine permission, decision, verification, or blocking requests when needed. Reserve the notice for actual requests; a brief `No user action required` statement is sufficient when useful otherwise.
