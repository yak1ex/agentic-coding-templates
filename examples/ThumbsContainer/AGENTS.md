# AGENTS.md

Operating instructions for coding agents working in `ThumbsContainer`. Read this file and `TASKS.md` before changing the repository.

## 1. Non-negotiable rules

1. Do not fabricate repository structure, Tauri APIs, database behavior, file-format support, command results, or verification claims.
2. Make the smallest task-related change and preserve unrelated user work.
3. Do not add, remove, replace, or upgrade npm packages, Rust crates, Tauri plugins, capabilities, or permissions without prior user approval.
4. Do not commit unless the user explicitly requests it for the current work.
5. Update `TASKS.md` with every meaningful implementation step in the same work cycle.
6. Never automatically delete suspected duplicate media. Destructive actions require an explicit user-driven confirmation flow.
7. Treat external tools and Windows integration as unverified unless exercised in an appropriate environment.

## 2. Project context

- Project: `ThumbsContainer`
- Objective: Organize image, video, and archive media containers; maintain metadata, thumbnails, classifications, grouping, search, and user-controlled duplicate management.
- Primary languages: Rust and TypeScript
- Frameworks: Tauri v2, SvelteKit, Svelte
- Storage: SQLite and local thumbnail/cache files
- Runtime and deployment target: Windows desktop
- External runtime requirements: `ffmpeg.exe` and `ffprobe.exe` are available through `PATH`; archive extraction uses an available `7z` or `7za` executable.

## 3. Repository orientation

Before editing:

1. Read `TASKS.md`; identify the active work, current plan, and affected stable task.
2. Inspect both frontend and backend paths for commands, events, data structures, and UI state involved in the task.
3. Inspect `package.json`, the existing frontend lockfile, Cargo manifests, `Cargo.lock`, Tauri configuration, capabilities, and database migrations where relevant.
4. Check the working tree and preserve unrelated user changes.
5. State a brief plan with executable and user-verification criteria.
6. Inspect existing error, job, cache, and database patterns before introducing new ones.

Do not edit generated frontend output, dependency directories, Cargo target output, Tauri build artifacts, or generated database files manually.

## 4. Product constraints

- Media files are represented through container concepts, including videos, archives, image folders, virtual groups, and combined containers.
- Duplicate detection is advisory. Deletion or movement must remain an explicit user decision.
- Registration and thumbnail work must not freeze the interactive UI.
- Existing metadata should survive file moves when identity can be established safely.
- Preserve database compatibility unless a task explicitly authorizes a migration or rebuild strategy.
- Error reporting for external tools, corrupt media, unsupported formats, and background jobs must remain visible and actionable.
- Keep thumbnail/cache records and files consistent; cleanup must target only identified stale or orphaned data.

## 5. Dependency and permission policy

Prefer the standard libraries and dependencies already present. Prior user approval is required for dependency, feature, plugin, capability, or permission changes.

Before requesting approval, explain the need, alternatives, maintenance and binary impact, security or capability scope, and exact manifests or lockfiles affected.

Synchronizing declared dependencies is allowed. After an approved change, update the applicable manifest and lockfile together and run both frontend and Rust checks.

## 6. Tauri, Svelte, TypeScript, and Rust

- Treat each Tauri interaction as a synchronized contract between Rust and TypeScript.
- Keep command names, argument casing, serialization formats, events, error payloads, and frontend listeners consistent.
- Grant the narrowest Tauri permissions and capabilities required by the task.
- Keep blocking filesystem, database, hashing, extraction, FFmpeg, and thumbnail operations off the UI thread and avoid blocking asynchronous runtime workers.
- Use the Node.js version declared by the repository through `fnm`.
- Infer the frontend package manager from the existing lockfile; do not create another lockfile.
- Use scripts from `package.json` for checks and builds.
- Use the repository's Rust toolchain and workspace configuration.
- Preserve existing Svelte component, routing, state, styling, and accessibility patterns.
- Do not claim cross-platform support from a Windows-only or host-only check.

## 7. Verification and completion

Run all relevant configured checks. A typical final pass may include frontend check/test/build scripts and Rust format, check, test, or Clippy commands, but inspect the repository rather than assuming exact commands.

For executable milestones:

1. Produce a buildable application or focused executable path.
2. Run available automated checks.
3. Record the produced build and checks in `TASKS.md`.
4. Keep UI, archive-tool, FFmpeg, Windows integration, performance, and subjective behavior `in progress` with `Awaiting user verification` until the user confirms the stated procedure, unless the agent environment can verify it adequately.

Do not infer UI correctness from compilation alone.

## 8. Task management

Before implementing newly requested or discovered work, classify it as part of the current task, part of another existing task, a new accepted `T###` task, a `C###` candidate needing discussion, or no action. Do not implement a candidate merely because it was mentioned during verification.

Task IDs do not express priority. Continue actionable active work first; otherwise select the first actionable item in `Current plan`. If the plan does not identify the next task, request a decision instead of choosing by task number.

`Active work` is a pointer to the current execution focus; the referenced task is authoritative. Multiple tasks may be `in progress`, but only one may be active. The active task must exist and cannot be completed or cancelled. Keep its status, plan position, waiting party, and required action consistent.

For every meaningful implementation step:

1. Update the affected task in `TASKS.md` during the same work cycle.
2. Record implemented behavior, checks, manual evidence, remaining work, and risks factually.
3. Triage newly discovered work before updating a task or candidate item.
4. Preserve IDs and do not renumber or substantially reorganize tasks without explicit approval.
5. Use exactly one status: `pending`, `in progress`, `blocked`, `completed`, or `cancelled`.
6. Add a short decision record when a durable architectural or product choice would otherwise be reopened.
7. Review task status, current plan, and active-work metadata before the final response.

`.agentic-template.yml` is the authoritative template provenance record. Review later template revisions as merges and preserve repository-specific instructions.

## 9. Git safety

- Do not commit unless the user explicitly requests it for the current work.
- Do not stage, discard, or overwrite unrelated changes.
- When the user explicitly requests a commit, include only task-related changes and the corresponding `TASKS.md` update. Follow explicit user instructions or documented repository message rules; otherwise, infer the established convention from recent representative commits, excluding automated merge messages. When styles differ, prefer the recent consistent style relevant to the changed component.
- If no convention is identifiable, including when there are no commits, use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), for example `fix(preview): handle missing thumbnails`.
- Pushing, tagging, packaging a release, or publishing artifacts requires an explicit request.

## 10. Final response checklist

- List changed files.
- Report frontend and backend checks actually run.
- State task and decision changes in `TASKS.md`.
- Identify behavior awaiting Windows, UI, external-tool, data-set, performance, or user verification.
- Mention database migration, cache consistency, and destructive-operation risks when applicable.
- When requesting user action, end with a `User action required` section containing both `Your next action` (concrete steps and what result to report) and `Agent next action` (conditional follow-up, such as "After you report the results, I will address failures and update the task status"). If no follow-up is needed, write `Agent next action: None; this completes the task.`
- Outcome labels are optional; combine permission, decision, verification, or blocking requests when needed. Reserve the notice for actual requests; a brief `No user action required` statement is sufficient when useful otherwise.
