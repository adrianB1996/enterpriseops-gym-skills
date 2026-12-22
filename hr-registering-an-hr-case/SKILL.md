---
name: hr-registering-an-hr-case
description: "HR procedure: Registering an HR Case. Initiation: Identify opened_for (the subject employee) and opened_by (the requester). Mandatory Inputs: hr_service_id : Must reference an active service. short_description : Free-form text (30-120 chars). priority : If not provided, default is moderate . Default"
---

# HR: Registering an HR Case

* **Initiation:** Identify `opened_for` (the subject employee) and `opened_by` (the requester).
* **Mandatory Inputs:**
* `hr_service_id`: Must reference an active service.
* `short_description`: Free-form text (30-120 chars).
* `priority`: If not provided, default is **moderate**.
* **Default Status:** All new cases default to **`status = draft`** or **`ready`**.
* **Automated Action:** The system runs the entitlement check and assignment rule upon creation.

Also follow the skill hr-general-rules.
