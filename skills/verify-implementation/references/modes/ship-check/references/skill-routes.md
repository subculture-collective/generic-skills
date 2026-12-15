# Companion skills

These routes extend this procedure within the current task. Required steps apply
only under the stated condition; optional helpers do not widen authorization.
Prefer available client-native owners and read invocation limits before use.

| Skill | Relationship | When to load it |
|---|---|---|
| `verify-implementation` (base workflow) | required | When the readiness assessment makes tested or runtime capability claims. |
| `map-codebase` | optional | When repository structure is unknown. |
| `manage-git-and-prs` | optional | Only when the user asks to ship changes after the read-only readiness assessment. |

Load a listed skill only if the current client has it installed. Open the
selected `SKILL.md` and its needed references, resolving resources from that
directory. If a skill is not installed, say so; do not guess a tool or load
the whole group. Reuse already
loaded skills to avoid cycles. Report unavailable required checks explicitly.
