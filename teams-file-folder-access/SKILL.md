---
name: teams-file-folder-access
description: "Microsoft Teams procedure: File & Folder Access. File references stored in drive_items and channel_files_folders . Access must respect SharePoint permissions. Retrieval through: get_files_folder — for channel-level root folder. list_tabs_in_channel — to discover file integrations. Rules: No file may"
---

# Microsoft Teams: File & Folder Access

* File references stored in **`drive_items`** and **`channel_files_folders`**.
* Access must respect SharePoint permissions.
* Retrieval through:
* `get_files_folder` — for channel-level root folder.
* `list_tabs_in_channel` — to discover file integrations.
Rules:
* No file may be shared externally unless organization policy allows.
* Read/write limited to team membership scope.

Also follow the skill teams-general-rules.
