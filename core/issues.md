# Issues

How work is recorded, independent of the tool. The store is `{{ISSUE_STORE}}`; its mechanics (marks, fields,
folders) are mapped in the adapter or a project instruction file.
*Why: work that is not recorded in one place is lost or done twice.*

## Store

- **One store for all work items** of the project: requirements, bugs, gaps, follow-ups – and
  the retro container (`{{RETRO_CONTAINER}}`) when the store can hold it.
  *Why: one place to search before creating.*
- **Self-contained:** an issue holds the information itself (or links documents of their own value), the human's
  words quoted where they matter. Never "see chat". *Why: chat is gone tomorrow.*
- **Search first:** before creating, search open and closed issues; extend or comment an existing one instead of
  creating a duplicate. *Why: duplicates split the discussion.*

## Minimum criteria

| Field | Content |
|---|---|
| Title | What, in one line |
| What it is about | Occasion with date, who has which problem, the human's words quoted |
| What exists already | Existing material with path or link |
| To do / done when | Checkable steps or a checkable result |
| Out of scope | What does not belong to it |
| For a new feature or product | For whom, which problem, how it differs from what exists |

## Hierarchy and who creates

- **Top-level issues only with {{HUMAN}}'s yes:** the agent asks once (candidates together), then creates.
  **Child items** (steps, bugs, retro points under a parent) are the agents' own responsibility. *Why: the human
  keeps the backlog; agents do not drown it in small items.*
- **One issue per deliverable;** its steps are a checklist inside, one topic per checkbox, ticked only when fully
  done. *Why: fine-grained issues create overhead without progress.*
- **Moving work** between issues leaves a comment on both (what moved, from where, to where) and moves its
  child items along. *Why: the trail stays complete.*

## Lifecycle

Minimal by default: **open → in progress → retro → closed.** The retro step runs the retrospective
(`retrospective.md`) and is skipped only when no point came up and the
active round brings nothing. A project adds phases
(planning, review, acceptance, quality gates) only through its retrospective.
*Why: phases are added when their absence hurt, not in advance.*

- **Closed means:** the result is verified (by its owner, and by a review role where one exists), everything has
  its home (code, docs, follow-up issues), and open points are new issues or child items with an owner.
- **Raising a hand:** anyone may say at any time "I have a big problem with this" in the issue and tell the
  orchestrator; it decides with the human whether to go back, stop or continue.

## Owner

- **Every issue has exactly one owner** (a role), marked in the store; the owner works its queue by that mark.
  An issue without a decided owner gets one as soon as it is decided. *Why: unowned issues are not worked.*
- **Only the Execution Model Owner adds new marks or fields** to the store's conventions. *Why: a sprawling set
  of marks stops being used.*

## Bugs

- **A bug found during an issue** is fixed in that issue (a checklist line) when it needs nothing from the human;
  otherwise the human decides. *Why: the work should not stumble over its own errors.*
- **Any other bug** becomes a child item of its product's **collective bug issue** (product = what one
  product-responsibility role owns; at most one open per product, created as a top-level issue with the human's
  yes); it is worked as a whole. *Why: bugs are seen together and get priority.*
- **Bugs before features:** work on a product pulls in its open bugs first. *Why: new features on a broken base
  multiply the damage.*
- A missing test is not a bug: the product's owner adds it (or the review role for tests, where one exists).
