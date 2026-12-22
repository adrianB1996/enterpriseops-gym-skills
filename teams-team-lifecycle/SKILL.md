---
name: teams-team-lifecycle
description: "Microsoft Teams procedure: Team Lifecycle. Function Tools Rules ------------ ------------- ------------------------------------------------------------------------------------------------------------------ Create Teams create_team Only Admins or Owners with proper template reference may create teams"
---

# Microsoft Teams: Team Lifecycle

| Function   | Tools     | Rules                                                       |
| ------------ | ------------- | ------------------------------------------------------------------------------------------------------------------ |
| Create Teams | `create_team` | Only **Admins** or **Owners** with proper template reference may create teams.                   |
| List Teams  | `list_teams` | Limited to user’s visible teams or global admins.                                 |
| Update Team | `update_team` | Modifiable fields: `displayName`, `description`, `visibility`, `settings`. Cannot overwrite ownership or template. |
| Delete Team | `delete_team` | Allowed only by **Admins** or **Owners**. Must cascade cleanup of associated channels, tabs, and installed apps.  |

Also follow the skill teams-general-rules.
