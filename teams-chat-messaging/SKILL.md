---
name: teams-chat-messaging
description: "Microsoft Teams procedure: Chat & Messaging. Function Tools Rules ---------------- ----------------------------------------------------------- ------------------------------------------------------------------------------------------- Create Chat create_chat Must include authenticated user in member"
---

# Microsoft Teams: Chat & Messaging

| Function     | Tools                            | Rules                                            |
| ---------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Create Chat   | `create_chat`                        | Must include authenticated user in members. Only one-on-one chat per user pair.       |
| Send Message   | `send_chat_message`, `send_channel_message`         | Requires existing chat or channel ID. No long-term logs; messages must be human-contextual. |
| React to Message | `set_chat_message_reaction`, `set_channel_message_reaction` | Reaction emojis must be supported Unicode types.                      |
| Pin Message   | `pin_chat_message`                     | Pins only allowed by chat owners or participants.                      |
| List Messages  | `list_channel_messages`                   | Members-only access; must respect channel visibility.                    |

Also follow the skill teams-general-rules.
