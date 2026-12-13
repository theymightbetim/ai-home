# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps each role to how this repo's issue tracker expresses it: a **label**, or a **workflow state** where the tracker models triage as status (Linear's Triage stage, Jira statuses).

| Canonical triage role | In our tracker      | Kind  | Meaning                                  |
| --------------------- | ------------------- | ----- | ---------------------------------------- |
| `needs-triage`        | `needs-triage`      | label | Maintainer needs to evaluate this issue  |
| `needs-info`          | `needs-info`        | label | Waiting on reporter for more information |
| `ready-for-agent`     | `ready-for-agent`   | label | Fully specified, ready for an AFK agent  |
| `ready-for-human`     | `ready-for-human`   | label | Requires human implementation            |
| `wontfix`             | `wontfix`           | label | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the `ready-for-agent` triage label"), apply the mapped value: add the label for kind `label`, move the issue to that state for kind `state` (the tracker doc says how).

Edit the "In our tracker" and "Kind" columns to match the vocabulary you actually use. Example for Linear: `needs-triage` → `Triage` (state), `wontfix` → `Canceled` (state), the rest labels.
