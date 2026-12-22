---
name: itsm-incident-registration
description: "IT support procedure: Incident Registration. Creation: To log any issue/interrupted service, create an Incident record(create_incident). Mandatory Inputs: opened_by (user submitting), caller_id (user affected), short_description , impact , and urgency . Priority Calculation: Priority ( critical , hi"
---

# IT support: Incident Registration

* **Creation:** To log any issue/interrupted service, create an **Incident** record(create_incident).
* **Mandatory Inputs:** `opened_by` (user submitting), `caller_id` (user affected), `short_description`, `impact`, and `urgency`.
* **Priority Calculation:** Priority (`critical`, `high`, `moderate`, `low`, `planning`) is determined automatically by the system based on a below pre-defined matrix of **Impact x Urgency**.
| Impact | Urgency | Priority |
| --- | --- | --- |
| low | low | planning |
| low | medium | low |
| low | high | moderate |
| medium | low | low |
| medium | medium | moderate |
| medium | high | high |
| high | low | moderate |
| high | medium | high |
| high | high | critical |
* **Default Status:** All new Incidents are set to `status = new`.

Also follow the skill itsm-general-rules.
