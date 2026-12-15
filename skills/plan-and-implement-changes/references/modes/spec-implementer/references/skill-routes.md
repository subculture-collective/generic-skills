# Companion skills

These routes extend this procedure within the current task. Required steps apply
only under the stated condition; optional helpers do not widen authorization.
Prefer available client-native owners and read invocation limits before use.

| Skill | Relationship | When to load it |
|---|---|---|
| `test-driven-development` | required | For the explicitly requested test-first implementation flow. |
| `review-code-changes` | required | For the final code review specified by this implementation flow. |
| `verify-implementation` | required | Before reporting the implementation as working. |
| `plan-and-implement-changes` (build-plan-writer mode) | optional | When the spec needs an ordered acceptance plan. |

Load a listed skill only if the current client has it installed. Open the
selected `SKILL.md` and its needed references, resolving resources from that
directory. If a skill is not installed, say so; do not guess a tool or load
the whole group. Reuse already
loaded skills to avoid cycles. Report unavailable required checks explicitly.
