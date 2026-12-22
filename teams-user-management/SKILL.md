---
name: teams-user-management
description: "Microsoft Teams procedure: User Management. Function Tools Policy ------------------------------ ------------------------------------------- ---------------------------------------------------------------------------------------------------------- Create / Update / Delete Users create_user , update_"
---

# Microsoft Teams: User Management

| Function            | Tools                    | Policy                                                   |
| ------------------------------ | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Create / Update / Delete Users | `create_user`, `update_user`, `delete_user` | Only **Admins** can create or deactivate users. `userPrincipalName` must be unique and valid email format. |
| Retrieve Users         | `get_user`, `list_users`          | Accessible by admins and compliance auditors. No bulk data leaks permitted.                |
| Presence & Status       | `set_user_status_message`          | Users can set their own status. Admins can override only with explicit policy.               |

Also follow the skill teams-general-rules.
