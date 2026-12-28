# AI-001 · Generic agent contract checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 402 Host and 278 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Codex 0.180.0 with `read` access.

| Check | Observed behavior |
| --- | --- |
| Grant | Without `agent.read`, **AI agents** showed the blocked message. |
| No project | The tablet asked for a project first. |
| List | The tablet showed the name and kind of both agents. The console alone showed their paths. |
| Missing program | The Host skipped an agent with a missing program and printed one warning without the path. |

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

The hint without `agents.json`, a relative path, an unknown kind and a tap on an unavailable agent were not checked on hardware. Automated tests cover them. Wi-Fi was not checked.
