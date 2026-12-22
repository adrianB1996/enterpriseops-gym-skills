---
name: hr-case-lifecycle-management
description: "HR procedure: Case Lifecycle Management. Valid status transitions must be strictly followed: draft / ready → work_in_progress , awaiting_approval , suspended , or cancelled . work_in_progress → awaiting_acceptance , awaiting_approval , suspended , closed_complete , closed_incomplete . awaiting_appro"
---

# HR: Case Lifecycle Management

Valid `status` transitions must be strictly followed:
* `draft` / `ready` → `work_in_progress`, `awaiting_approval`, `suspended`, or `cancelled`.
* `work_in_progress` → `awaiting_acceptance`, `awaiting_approval`, `suspended`, `closed_complete`, `closed_incomplete`.
* `awaiting_approval` → `work_in_progress` (if rejected) / `closed_complete` (if approved).
* `closed_complete` / `closed_incomplete` → `awaiting_acceptance`.
* `awaiting_acceptance` → `closed` (final internal state).
* `cancelled` is a final state.

Also follow the skill hr-general-rules.
