---
name: teams-tabs-app-integration
description: "Microsoft Teams procedure: Tabs & App Integration. Function Tools Rules ---------- ----------------------------------------- -------------------------------------------------------------------------------------------------- Add Tab add_tab_to_chat , add_tabs_to_channels The app must already be insta"
---

# Microsoft Teams: Tabs & App Integration

| Function  | Tools                   | Rules                                               |
| ---------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Add Tab  | `add_tab_to_chat`, `add_tabs_to_channels` | The app must already be installed. Only configurable tabs can accept `contentUrl` or `websiteUrl`. |
| Update Tab | `update_channel_tab`           | Only `displayName` and `configuration` fields may be updated.                   |
| Delete Tab | `delete_channel_tab`           | Permanently removes tab; cannot restore.                              |
| List Tabs | `list_tabs_in_channel`          | Admins and team members may view; excludes native Files tab.                    |

Also follow the skill teams-general-rules.
