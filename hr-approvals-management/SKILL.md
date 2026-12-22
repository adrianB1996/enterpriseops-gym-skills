---
name: hr-approvals-management
description: "HR procedure: Approvals Management. Trigger: When a case requires authorization, it transitions to status = awaiting_approval , triggering an hr_approval record. Status: The approval record request_status transitions: requested → approved / rejected . Actor: Only manager or admin roles may approve/r"
---

# HR: Approvals Management

* **Trigger:** When a case requires authorization, it transitions to `status = awaiting_approval`, triggering an `hr_approval` record.
* **Status:** The approval record `request_status` transitions: `requested` → `approved` / `rejected`.
* **Actor:** Only `manager` or `admin` roles may approve/reject.

Also follow the skill hr-general-rules.
