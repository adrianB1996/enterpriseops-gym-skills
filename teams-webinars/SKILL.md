---
name: teams-webinars
description: "Microsoft Teams procedure: Webinars. Tools: create_virtual_event_webinar , get_virtual_event_webinar , publish_virtual_event_webinar , cancel_virtual_event_webinar Constraints: Only Organizers may publish or cancel. Status transitions: draft → published → canceled canceled webinars cannot be republi"
---

# Microsoft Teams: Webinars

* Tools: `create_virtual_event_webinar`, `get_virtual_event_webinar`, `publish_virtual_event_webinar`, `cancel_virtual_event_webinar`
* Constraints:
* Only **Organizers** may publish or cancel.
* Status transitions:
* `draft → published → canceled`
* `canceled` webinars cannot be republished.
* Validations: `endDateTime > startDateTime`.

Also follow the skill teams-general-rules.
