# Adapters

The core names concepts, not platform features. An adapter maps them onto one agent platform. It answers:

1. **Always loaded:** where `working-method.md` goes so every session and helper reads it.
2. **Area or product instructions:** where they go and how they are scoped.
3. **Roles:** where role definitions live and how a session calls one (helper agent or own session).
4. **Procedures:** where task procedures and reference knowledge live and how they are found.
5. **Sessions:** how a session starts another one, how sessions message each other, and how a started session
   knows whom to report to.
6. **Rollout:** which instruction changes running sessions pick up by themselves and which need a re-read.
7. **Write limits:** where the platform does not let a session write instruction files, and the way around it
   (e.g. a staging folder `{{STAGING}}` that an allowed session copies over).
8. **Issue store:** how `{{ISSUE_STORE}}` marks owner, state and hierarchy.

| Platform | Adapter |
|---|---|
| Claude Code | `claude-code/README.md` |
| Nova Intelligence | Not written yet: its conventions are not known here. Write one by the eight questions above before the first project on it. |
| Other | Same: answer the eight questions in `<platform>/README.md`. |
