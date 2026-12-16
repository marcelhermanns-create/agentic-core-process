# Retrospective

The only fixed process element and the engine by which the project improves itself. It looks at the collected
feedback on the setup (roles, instructions, procedures, the process), not at the content of the work item.
*Why: a process that is not reviewed and changed by its users stops fitting the project.*

## When

At the end of every issue (lifecycle step "retro", `issues.md`). Skipped when no point came up and the active round
brings nothing. Several small issues may share one retrospective.

## Collecting feedback

- **Passive, all the time:** anyone – {{HUMAN}} and every role, also roles added later – writes a retro point
  (`templates/retro-point.md`) into `{{RETRO_CONTAINER}}` as soon as something about the setup was unclear, wrong,
  too heavy, or worked so well it should become a rule. The human may also say it in chat to any session, which
  records it for them. *Why: points written at the moment keep their evidence.*
- **Only points with something to do:** a point needs a change or a decision. What is already decided or handled
  elsewhere is not posted; a success only when it should become a rule. *Why: no noise in the review.*
- **Active round at the end:** the orchestrator asks every role that took part: "anything else on the setup?" –
  each answers with points or "nothing". *Why: some feedback only surfaces when asked.*
- **Follow-up check:** every issue an earlier retrospective created is closed or has an owner and a planned slot;
  one that has neither goes back to its owner and is listed. *Why: decided improvements must not silently die.*
- **A blocking problem is not a retro point:** raise a hand at once (`issues.md`).

## Classifying

The Execution Model Owner checks each point (needed? true? right place? consistent? – `roles.md`) and gives it one
class:

| Class | Meaning | Next |
|---|---|---|
| `clean-up` | Obvious fix, or a rule the human gave during the work, already placed in short form | Done without asking; wording and place checked |
| `human` | Direction decision | Asked as one question with a recommendation |
| `issue` | Real work for an owner | Existing issue, or a new top-level issue with the human's yes |
| `candidate` | Plausible, not yet decided or not yet proven | Kept visible as a candidate, revisited next time |
| `rejected` | Nothing to change (with reason), incl. a success that needs no rule | Closed |

New roles are proposed as points too (unless decided at once during the work) and are always class `human`.

## Deciding and applying

1. **Review:** the Execution Model Owner posts one review: per point the class, the change, the place (file and
   section), and how many questions the human had to answer during the issue.
   *Why: the question count shows whether the human is becoming the bottleneck.*
2. **Decide:** {{HUMAN}} answers the `human` points. A general answer becomes a rule, so the same question is not
   asked twice.
3. **Apply:** the Execution Model Owner applies everything in one batch and writes one log entry.
4. **Roll out:** sessions still running get one message: "setup changed (<commit or version>): re-read <files>; what
   changes for you: <one line>". Restarting sessions is only proposed when contexts are full or roles forget
   things. *Why: running sessions do not see changed files by themselves on every platform.*
5. **Nothing lost:** before the issue closes, the Execution Model Owner checks that every point ended in exactly
   one of: an applied change (checked in the file), an issue with owner and planned slot, a rejection with reason,
   or a visible candidate. It closes each point with that outcome. *Why: the retrospective is only as good as its
   follow-through.*

## Starting candidates

Learnings from earlier projects that are not decided rules. A project's first retrospectives decide them (adopt,
adapt, reject); until then they are hints, not rules.

- **No waiting without a waker:** every step that waits names who or what wakes it (a check-in time, the message of
  whoever acts next); nothing waits on a run whose result it does not need.
- **Concept step before user-facing features:** a short concept (screens, flow, wording) agreed with the human
  before building a user interface.
- **Acceptance steps rehearsed first:** every step the human performs in an acceptance test is run once by an agent
  exactly as written before it is handed over.
- **Usability pass before acceptance:** an agent goes through the result as a first-time user before the human's
  acceptance, so the human does not find usability defects.
