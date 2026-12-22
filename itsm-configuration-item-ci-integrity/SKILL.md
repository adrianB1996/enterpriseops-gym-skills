---
name: itsm-configuration-item-ci-integrity
description: "IT support procedure: Configuration Item (CI) Integrity. Table: All IT assets must be recorded in the configuration_item table. CI Status: Only CIs with status = in_use or status = maintenance can be linked to active Incidents. Do not link CIs in status = retired or status = disposed . CI Owner: All"
---

# IT support: Configuration Item (CI) Integrity

* **Table:** All IT assets must be recorded in the `configuration_item` table.
* **CI Status:** Only CIs with `status = in_use` or `status = maintenance` can be linked to active Incidents. Do not link CIs in `status = retired` or `status = disposed`.
* **CI Owner:** All CIs must have a recorded `owner_id`.

Also follow the skill itsm-general-rules.
