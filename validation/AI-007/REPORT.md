# AI-007 · Operation cancellation checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 499 Host and 356 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Codex 0.180.0 with `read` access.

| Check | Observed behavior |
| --- | --- |
| Grant | Without `agent.cancel`, the blocked message replaced the screen. |
| Stop | The turn was interrupted within three seconds. The next prompt worked in the same session. |
| Two taps | Two quick taps on **Stop** sent one request. |
| Console | `agent.stop` counted one session, and the tablet showed the interrupted turn. |

A temporary program on the PC also stopped a turn of a real Codex while it ran `ping`. At first the command kept running. After a correction in AI-002, no `ping` was left when the turn had ended. The tablet checks ran before that correction, and all tests passed after it.

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

A second `agent.stop` without a working agent and an agent that ignores the stop for 10 seconds were not checked on hardware. Automated tests cover them. Ending a running command was not checked with Claude Code. Wi-Fi was not checked.
