---
name: teams-membership-access-control
description: "Microsoft Teams procedure: Membership & Access Control. Function Tools Rules ------------------- --------------------------------------------- ------------------------------------------------------------------------ Add Team Members add_team_member , add_team_members_in_bulk At least one owner requi"
---

# Microsoft Teams: Membership & Access Control

| Function      | Tools                     | Rules                                  |
| ------------------- | --------------------------------------------- | ------------------------------------------------------------------------ |
| Add Team Members  | `add_team_member`, `add_team_members_in_bulk` | At least one owner required. Validate email and user existence.     |
| Update Member Roles | `update_team_member`             | Only owners/admins can modify roles.                   |
| Remove Members   | `remove_team_member`             | Removes access to team resources. Cascade revokes across chats/channels. |
| List Members    | `list_team_members`              | Members and owners only.                         |

Also follow the skill teams-general-rules.
