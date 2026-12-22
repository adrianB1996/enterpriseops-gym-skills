---
name: csm-case-lifecycle-management
description: "Customer service procedure: Case Lifecycle Management. Valid state transitions: new → in_progress / pending / resolved in_progress → pending / resolved pending → in_progress / resolved resolved → closed / new canceled At each step: Validate acting user’s relationship to the case. Capture timestamps "
---

# Customer service: Case Lifecycle Management

Valid state transitions: new → in_progress / pending / resolved in_progress → pending / resolved pending → in_progress / resolved resolved → closed / new canceled At each step: Validate acting user’s relationship to the case. Capture timestamps (sys_updated_on, closed_on where applicable). Prevent premature closure without resolution.

Also follow the skill csm-general-rules.
