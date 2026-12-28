# AI-004 · Prompt submission checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 461 Host and 316 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Codex 0.180.0 with `read` access.

| Check | Observed behavior |
| --- | --- |
| Grant | Without `agent.prompt`, the prompt was blocked. Its two lines were still in the form after the grant. |
| Send | The PC accepted the prompt and the console printed one line without its text. |
| Limits | Only spaces and 504 characters were refused on the tablet, and the text stayed. |
| Busy agent | A new session was refused while the agent worked, and the text stayed. |
| Layout | The form and its buttons stayed above the keyboard in portrait and landscape. |

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

A long text of emoji and a draft after a lost connection were not checked on hardware. Automated tests cover them. Wi-Fi was not checked.
