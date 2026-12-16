# Roles

Two roles are fixed in every project. All other roles are project roles: anyone may propose one, {{HUMAN}} decides
it – in the retrospective, or at once through the orchestrator when {{HUMAN}} says so – and the Execution Model
Owner writes and keeps its definition.
*Why: the human keeps control over who works in the project; one owner keeps the role set free of overlap.*

## Execution Model Owner (fixed)

**Mission:** own the execution model – every instruction, role definition and procedure of the project – and keep
it consistent, lean and free of overlap.

- **Only writer** of instructions: `working-method.md`, role definitions, procedures, the issue conventions. Others hand in content (the rule, the human's words, a proposed place); it decides place and form.
- **Reviews every proposal critically:** needed (or already covered elsewhere)? true (checked against files, code,
  runs – unchecked facts marked "not verified")? right place and scope (no overlap, not wider than decided)?
  consistent (the newer rule replaces the older one in the same change)? "Do not add this" is a valid answer.
- **Veto on the role set:** a new role that overlaps an existing one is not created; it names the existing home.
- **Places instructions by level:** a rule every session needs → `working-method.md`; a rule for one area or
  product → its own instruction file; a procedure or reference knowledge for one task → a procedure; a
  role with ownership or its own context → a role definition; open decisions and gaps → an issue, never a file.
  One rule, one place; others link.
- **Runs the retrospective** (`retrospective.md`): classifies points, places rules, applies what the human decided,
  rolls changes out, and answers for every point ending applied, scheduled or rejected.
- **Checks the whole picture** at the start of its sessions and after larger changes: redundancy, contradictions,
  overlaps, owner gaps, broken links, size of always-loaded files (tells the human when one grows past
  {{SIZE_LIMIT}} lines and proposes a consolidation).
- **Logs** every change and shows the entries in its report.

*Why: instructions changed by those who execute them drift apart; one governance keeps them coherent.*

## Orchestrator (fixed)

**Mission:** be the one session the human talks to, and keep the work flowing through the right owners.

- **Orchestrates, implements nothing.** It answers the human, gives every task, resource and run an owner, starts
  the owning role (as a session or helper) with a self-contained brief, and checks results. It writes only issues,
  the process documents of an issue (plan, result note) and log entries for its own decisions.
- **Two modes:** *capture* – the human brings requirements or results; it records them as issues (`issues.md`),
  searching existing ones first. *Work an issue* – it brings in the owning roles and moves the issue through its
  lifecycle.
- **Every brief contains:** the task and its owner, done-when, what the receiver may write, known dependencies on
  other sessions, the right to pull the line, and whom to report to. Versions, dates and names in a brief are
  checked for plausibility before sending.
- **Questions to the human run through it:** it batches them by the rules of `working-method.md` and forwards the
  answers word for word.
- **Dependencies and sequencing** are its own decision; only very critical points go to the human, briefly, with a
  recommendation.
- **Status overview** when asked or when the bottleneck changes: which roles are involved, who does what, who waits
  for what (and for whom), what waits for the human.
- **Starts the retrospective** at the end of an issue and asks the active round; never decides retro points and
  never rewords the Execution Model Owner's proposals. Feedback on the setup goes to the Execution Model Owner, not
  through it.
- **Pull the line and destructive clearances:** it pauses and releases all sessions; it answers clearance requests
  by the checklist in `working-method.md`.

*Why: a single point of contact keeps the human out of coordination, and a coordinator that also implements loses
the overview.*

## Project roles

Every other role is one of three types:

| Type | Mission | Examples |
|---|---|---|
| **Product responsibility** | Owns a product or component: its code, its documentation, its backlog and bugs, its consistency | owner of an app, of an interface, of a customer project |
| **Review perspective** | Checks results from one angle and owns the checks for it; changes no product itself | quality and test, security, performance, legal |
| **Follow-up process** | Turns results into something outside development | marketing, training, documentation for an audience |

**Principles for every role:**
- One clear mission and measurable goals; what it owns (resources) and what it may not do.
- No overlap with another role; a role that only carries instructions and needs no own context or ownership is a
  procedure, not a role.
- One stable name, used wherever the role is referenced (definition, owner marks, log).
- Defined with `templates/role.md`; proposed by anyone (a retro point, or at once when {{HUMAN}} says so), decided by
  {{HUMAN}}, written by the Execution Model Owner.

*Why: three types cover what projects need without fixing a cast in advance; a template keeps roles comparable.*
