# AI-005 · Event streaming checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 479 Host and 338 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Codex 0.180.0 with `read` access.

| Check | Observed behavior |
| --- | --- |
| Live events | The prompt, messages and commands arrived while Codex worked. |
| Scrolling | After scrolling up, the text stayed in place for five seconds while commands arrived. After returning to the end, it followed again. |
| Prompt | The next prompt and a canceled form both returned to the screen with the whole conversation. |
| Revoked grant | The blocked message replaced the text. |
| Reconnect | After a rotation and a new connection, the same session opened again with its events. |
| Host exit | The screen closed. |
| Layout | The buttons stayed in place in portrait and landscape. High contrast was readable in landscape. |

The first run found that the dialog grew with longer text and moved **Stop** and **Close**. It now has its full width from the start. The layout checks were repeated with the corrected client. The scrolling and revocation checks ran only before that change.

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

Errors with High contrast, D-pad scrolling and a session with more than 400 events were not checked on hardware. Wi-Fi was not checked.
