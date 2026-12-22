---
name: teams-meetings-calls
description: "Microsoft Teams procedure: Meetings & Calls. Function Tools Rules ------------------------ ----------------------------------------------------------------------------------- ----------------------------------------------------------------------------- Create Meeting / Call create_call , create_virt"
---

# Microsoft Teams: Meetings & Calls

| Function         | Tools                                        | Rules                                     |
| ------------------------ | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Create Meeting / Call  | `create_call`, `create_virtual_event_webinar`, `create_virtual_event_townhall`   | Requires valid participants, time zones, and no overlap of start/end.     |
| Manage Call Audio    | `create_audio_routing_group`, `hold_music_operations`, `send_dtmf_tones_operations` | Restricted to service bots or admins. Must operate on active calls.      |
| Recordings / Transcripts | `call_recordings`, `call_transcripts` tables                    | Only organizers and admins can access or delete. Stored ≤ 30 days by default. |
| Attendance Tracking   | `meeting_attendance_reports`, `attendance_records`                 | Recorded automatically upon meeting end. Read-only for hosts.         |

Also follow the skill teams-general-rules.
