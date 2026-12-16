# Adapter: Claude Code

Maps the core onto Claude Code's project conventions. Paths are relative to the project root; check the current
Claude Code documentation for changes.

| Core concept | Claude Code |
|---|---|
| Always loaded (`working-method.md`) | Put it at e.g. `process/working-method.md` and import it from `CLAUDE.md` with a line `@process/working-method.md`. `CLAUDE.md` stays a thin loader: language, the import, a pointer to `.claude/`. |
| Area or product instructions | `.claude/rules/<area>.md`; with `paths:` frontmatter when the rule is bound to files, otherwise always loaded. |
| Orchestrator rules | `.claude/rules/orchestrator.md`, starting with "applies only to the top-level session" (rules load in every session). |
| Roles | `.claude/agents/<role>.md` with frontmatter `name`, `description` (when to use), `tools`. Body from `templates/role.md`. The Execution Model Owner is `.claude/agents/execution-model-owner.md`. |
| Procedures | `.claude/skills/<name>/SKILL.md` (frontmatter `name`, `description`; ≤ 500 lines, long knowledge in files next to it). `retrospective.md` and `issues.md` fit well as skills `retrospective` and `issues`. |
| Helper agent | The Agent (subagent) tool with the role's agent type. |
| Own session | A side session started by the orchestrator; it gets no agent type, so the brief says "act as role X: read `.claude/agents/X.md` and the skills it names". |
| Questions to the human | The question dialog in the orchestrator's chat. |
| Shared notes `{{NOTES_FOLDER}}` | The side-session notes folder the app provides, or any folder outside the repository. |
| Memory | Only machine-local facts; rules go into the files above. |

## Rollout of instruction changes

| Changed | Running session |
|---|---|
| Skill | Picked up live; a skill already in use keeps its old text until invoked again. |
| Agent definition | Picked up at the next delegation. |
| `CLAUDE.md`, its imports, rules without `paths:` | Not picked up: read at session start (and on `/compact` or `/clear`). Send the rollout message (re-read the files). |
| Rule with `paths:` | Loads when a matching file is touched; once loaded it keeps the old text. |

## Write limits

Side sessions may be blocked from writing `.claude/` or `CLAUDE.md`. Then the Execution Model Owner writes the
changed files into a mirror `{{STAGING}}/.claude/` (same paths), files to delete into `{{STAGING}}/DELETE.txt`, the
commit message into `{{STAGING}}/COMMIT_MSG.txt`, and asks the orchestrator to run a small apply script that copies
the mirror 1:1, deletes, commits and empties the mirror.

## Issue store on GitHub

If `{{ISSUE_STORE}}` is GitHub issues: owner as label `owner:<role>`, lifecycle as label `status:<step>` (closed =
issue state), hierarchy as sub-issues, `{{RETRO_CONTAINER}}` as a never-closed issue whose sub-issues are the retro
points; the CLI `gh` for scripts.
