# Triage Labels

Skills speak in terms of triage roles. Repos using this style carry those role names verbatim as their label strings, so the mapping is an identity mapping — there is no translation step.

## Category roles

Every triaged issue carries exactly one.

| Canonical role | Label | Meaning |
| -------------- | ----- | ------- |
| `bug` | `bug` | Something is broken |
| `enhancement` | `enhancement` | New feature or improvement |

## State roles

Every triaged issue carries exactly one.

| Canonical role | Label | Meaning |
| ----------------- | ------- | ---------------------------------------- |
| `needs-triage` | `needs-triage` | Maintainer needs to evaluate this issue |
| `needs-info` | `needs-info` | Waiting on reporter for more information |
| `ready-for-agent` | `ready-for-agent` | Fully specified, ready for an AFK agent |
| `ready-for-human` | `ready-for-human` | Requires human implementation |
| `wontfix` | `wontfix` | Will not be actioned |

## Labels outside the triage vocabulary

- `spec` is not a state. It marks a published spec that acts as the parent for implementation tickets and is not itself work; it sits alongside a state role rather than replacing one.
- `documentation` narrows a category rather than replacing it; an issue carrying it still needs `bug` or `enhancement`.
- `architecture` narrows a category rather than replacing it. It marks a deepening opportunity from an architecture review — a refactor toward deep modules at clean seams — so the review's candidates are findable as a set.

Everything else GitHub creates by default (`duplicate`, `invalid`, `question`, `help wanted`, `good first issue`, `accessibility`) is unused by triage.

Do not introduce a second name for a state the canonical vocabulary already covers — migrate the labels instead and record the retirement in this file's history.
