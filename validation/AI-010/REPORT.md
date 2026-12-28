# AI-010 · Multiple session management checks

Checked on 2026-12-28 with the Host and ShieldBreaker Dev 0.48.0 from the combined branch of AI-010 through AI-013. On the branch of this feature, all 558 Host and 376 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and two disposable projects. The agents were a real Codex 0.180.0 with `read` access and one with `write` access.

| Check | Observed behavior |
| --- | --- |
| Two agents, two projects | Four sessions ran at a time, three in `Demo` and one in `Other`. Each kept its own events. A fifth was refused, and its text stayed in the form. |
| List | Each entry showed the agent, the project, the start of the first prompt and the state. The session used latest was first. |
| Other project | After refusing the switch nothing opened. After accepting it, the session opened. |
| End | Without `agent.cancel`, the blocked message appeared and the session stayed. With it, the session left the list and its process ended. A working session could not be ended. |
| Ended program | After its process was ended on the PC, the events of the session stayed readable, and the session could be removed. |
| Saved conversation | Continuing the same conversation twice opened the same session. |

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

Dropping the oldest ended session after the eighth was not checked on hardware. Automated tests cover it. Wi-Fi was not checked.
