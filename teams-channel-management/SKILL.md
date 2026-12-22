---
name: teams-channel-management
description: "Microsoft Teams procedure: Channel Management. Function Tools Rules --------------- ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------------- Create Channel create_channel Requires valid t"
---

# Microsoft Teams: Channel Management

| Function    | Tools                            | Rules                                                     |
| --------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Create Channel | `create_channel`                      | Requires valid `teamId`. Cannot duplicate `displayName`. For private/shared channels, must specify `members`. |
| Update Channel | `update_channel`                      | Only team owners or admins can change display name, description, or favorite status.             |
| List Channels  | `list_channels`, `list_all_channels`, `get_primary_channel` | Visible only to members of that team.                                     |
| Archive Channel | `archive_channel`                      | Prevents posting; content remains viewable.                                  |
| Manage Members | `add_channel_member`                    | Allowed for private/shared channels only. Validates that users exist and aren’t disabled.           |

Also follow the skill teams-general-rules.
