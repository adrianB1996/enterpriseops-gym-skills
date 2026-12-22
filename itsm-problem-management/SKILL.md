---
name: itsm-problem-management
description: "IT support procedure: Problem Management. Trigger: A Problem must be created ( create_problem ) when a recurring incident pattern or a major incident is identified. Linking: The Problem record must link all affected Incidents via the incident_to_problem related list. Default Status: All new Problems"
---

# IT support: Problem Management

* **Trigger:** A Problem must be created (`create_problem`) when a recurring incident pattern or a major incident is identified.
* **Linking:** The Problem record **must** link all affected Incidents via the `incident_to_problem` related list.
* **Default Status:** All new Problems are set to `status = new`.
* **Workaround:** If workaround/temporary solution found, update workaround field and set status=`fix_in_progress`. The `workaround_notes` **must** be published to the linked Incidents and relevant Knowledge Articles.
* **Final Status:** A Problem transitions to `closed` only after the permanent fix has been successfully implemented via a linked `normal` or `emergency` Change Request.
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

Also follow the skill itsm-general-rules.
