---
name: hr-case-assignment-and-task-fulfillment
description: "HR procedure: Case Assignment and Task Fulfillment. Assignment: Cases/Tasks must be assigned to an active user in the specified assignment_group . Task Generation: When an HR case moves to status = work_in_progress , fulfillment tasks ( hr_case_task ) are generated based on the service template. Tas"
---

# HR: Case Assignment and Task Fulfillment

* **Assignment:** Cases/Tasks must be assigned to an active user in the specified `assignment_group`.
* **Task Generation:** When an HR case moves to `status = work_in_progress`, fulfillment tasks (`hr_case_task`) are generated based on the service template.
* **Task Types:** `checklist`, `survey`, `hr service`, `mark when complete`, `url`.
* **Closure Constraint:** A case cannot move to a closed status (`closed_complete` or `closed_incomplete`) until all mandatory tasks are inactive or closed.

Also follow the skill hr-general-rules.
