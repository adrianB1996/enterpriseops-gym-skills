---
name: itsm-incident-lifecycle-and-closure
description: "IT support procedure: Incident Lifecycle and Closure. Valid Status Transitions: new → in_progress / on_hold / resolved in_progress → on_hold / resolved on_hold → in_progress (Must log on_hold_reason before transition) resolved → closed / 'in_progress' Resolution Requirement: An Incident cannot trans"
---

# IT support: Incident Lifecycle and Closure

* **Valid Status Transitions:**
* `new` → `in_progress` / `on_hold` / `resolved`
* `in_progress` → `on_hold` / `resolved`
* `on_hold` → `in_progress` (Must log `on_hold_reason` before transition)
* `resolved` → `closed` / 'in_progress'
* **Resolution Requirement:** An Incident cannot transition to `resolved` without mandatory fields: `resolution_code`, and `resolution_notes` (free-form text, max 2000 chars).
* **Closure Policy:** The incidents that are in `resolved` status will transition to `closed` after 72 hours.

Also follow the skill itsm-general-rules.
