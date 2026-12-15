# Smart Digital Safety Advisor – Test Cases

## Purpose
Test the application's rule-based message risk assessment.

| Test | Input scenario | Expected result |
|---|---|---|
| 1 | Message with a suspicious link | Link risk should increase |
| 2 | Message requesting OTP | Credential risk should increase |
| 3 | Message with urgent language | Urgency risk should increase |
| 4 | Message from an unknown sender | Sender risk should increase |
| 5 | Normal informational message | Lower risk than suspicious messages |

## Limitations
- The scoring system uses predefined rules.
- It cannot guarantee that a message is safe.
- Users should verify suspicious messages independently.
