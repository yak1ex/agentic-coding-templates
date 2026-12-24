# Update AC Templates

Install this skill once per user to maintain multiple projects. Copy this directory into your agent's skills directory as `update-ac-templates`. For example, from the template repository in PowerShell, for a first install run

```powershell
New-Item -ItemType Directory -Force ~/.agents/skills | Out-Null
Copy-Item -Recurse skills/update-ac-templates ~/.agents/skills/
```

Refresh the installed copy when the skill changes. Check discovery in a fresh session. No skill files need to be copied into downstream projects.

## Usage

Open an existing downstream repository with a populated `.agentic-template.yml` and access to the template Git history. Use the agent's explicit skill syntax (for example, `$update-ac-templates` in Codex). These are agent requests, not shell commands.

| Request | Result |
| --- | --- |
| `update-ac-templates check` | List upstream changes without editing the project. |
| `update-ac-templates dry-run` | Preview the merge and flag decisions. |
| `update-ac-templates` | Apply compatible changes from the default branch tip and verify them. |
| `update-ac-templates dry-run to <commit>` | Preview a specific revision. Omit `dry-run` to apply that same revision. |

Review the resulting Git diff before committing. A completed review advances only the review revision and any necessary component mappings. The original adoption date, release and commit stay intact.

## Example

Suppose the project uses `uv run pytest` and has completed tasks. The upstream Python appendix adds a reporting rule and a new, unrelated stack is available. Expect the update to merge the reporting rule into the project's `AGENTS.md`, preserve the test command and task history, and mention the optional stack without adding it. Repeating the update at the same revision should leave the working tree unchanged.
