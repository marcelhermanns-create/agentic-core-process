# Agentic core process

A thin, project- and platform-neutral process for software projects run by a team of AI agents with one human
decider. It holds only the core: how sessions work, two fixed roles, one way to add roles, how issues are kept, and
the retrospective. Everything else – phases, quality gates, product roles, tooling – the project adds through its
own retrospectives.

**Why so thin:** a process grows best from the project's own feedback; rules copied from another project carry that
project's assumptions.

## What is in it

| File | Content |
|---|---|
| `core/working-method.md` | Rules every session, role and helper agent follows |
| `core/roles.md` | The two fixed roles (Execution Model Owner, orchestrator) and how other roles come about |
| `core/issues.md` | Tool-neutral issue conventions: store, minimum criteria, lifecycle, owner, bugs |
| `core/retrospective.md` | The only fixed process element: collecting feedback, classifying, deciding, rolling out |
| `templates/role.md` | Template for a new role (agent definition) |
| `templates/retro-point.md` | Template for a retro point |
| `templates/log-entry.md` | Template for a decision and change log entry |
| `adapters/` | How the core maps onto a concrete agent platform |

## Start a new project

1. **Copy** `core/` and `templates/` into the project's instructions folder (`{{INSTRUCTIONS_ROOT}}`).
2. **Fill the placeholders** below in all files (search for `{{`; `{{ROLE_NAME}}` is filled per role later),
   including the human decider and the languages.
3. **Map it onto the platform** with an adapter from `adapters/` (or write one by its eight questions).
4. **Define the two fixed roles** from `core/roles.md` in the form of `templates/role.md`, so each session knows
   which role it plays (done by the human or the first session).
5. **Start the orchestrator** as the session the human talks to; it starts the Execution Model Owner.
6. **Set up the issue store** (`{{ISSUE_STORE}}`, its marks for owner, state and hierarchy) and the retro container
   (`{{RETRO_CONTAINER}}`); the Execution Model Owner defines the marks.
7. **Create the log** (`{{LOG_PATH}}`); the Execution Model Owner writes the first entry: project set up from this
   package, version.
8. **Decide the first project roles before the first issue:** at least one product responsibility (someone must
   build), review perspectives and follow-up processes as needed – proposed with `templates/role.md`, decided by
   the human, written by the Execution Model Owner.
9. **Work the first issue** without extra phases; collect retro points while working.
10. **Retrospective** at the end of the first issue (skipped only when no point came up and the active round brings
    nothing); from then on the process grows from there.

Steps 1–4 are a one-time exception to "only the Execution Model Owner writes instructions": the human or the first
session does them, and the Execution Model Owner reviews them in its first session. The adapter proposes the issue
marks; the Execution Model Owner confirms them in step 6.

## Placeholders

| Placeholder | Meaning | Example |
|---|---|---|
| `{{PROJECT_NAME}}` | Name of the project | `Customer X order app` |
| `{{HUMAN}}` | The human who decides (name or role) | `the project lead` |
| `{{HUMAN_LANGUAGE}}` | Language of the conversation with the human | `German` |
| `{{WRITTEN_LANGUAGE}}` | Language of everything written (code, docs, issues, log) | `English` |
| `{{INSTRUCTIONS_ROOT}}` | Folder holding the always-loaded instructions, roles and procedures | see adapter |
| `{{ROLE_NAME}}` | Name of one role, filled per role in `templates/role.md` | `security-review` |
| `{{ISSUE_STORE}}` | Where issues live | an issue tracker, a ticket system, a folder of Markdown files |
| `{{RETRO_CONTAINER}}` | Standing place collecting retro points, inside the issue store when it can hold one | a never-closed issue with child items; a file `retro/points.md` only without a store |
| `{{LOG_PATH}}` | Folder of the central log, one file per day | `log/`, files `log/YYYY-MM/YYYY-MM-DD.md` |
| `{{NOTES_FOLDER}}` | Shared scratch folder for large hand-overs between sessions | a folder outside the repository |
| `{{SIZE_LIMIT}}` | Line count of an always-loaded instruction file at which the Execution Model Owner proposes a consolidation | `300` |
| `{{STAGING}}` | Where the Execution Model Owner prepares changes when it cannot write the instructions directly (optional, adapters only) | `staging/` |

## Versioning

The package is copied, not linked: a project owns its copy and changes it through its retrospectives. Improvements
that prove general may flow back here by hand.
