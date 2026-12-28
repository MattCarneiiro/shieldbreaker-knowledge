# AI-003 · Codex sessions checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 440 Host and 294 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Codex 0.180.0 with `read` access.

| Check | Observed behavior |
| --- | --- |
| List | The conversation of `Demo` appeared with its first prompt, date and time. Conversations of other folders did not. |
| Grant | Without `agent.prompt`, **Continue** led to the blocked message. |
| Continue | The conversation continued and Codex still knew the file from its first prompt. |
| Console | One line per search, without titles or IDs. |

## Real Codex on the PC

A temporary program outside the repository listed the test conversation with Codex 0.180.0 in 0.7 seconds and continued it with the same ID. An unknown ID ended the session with a clear error.

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

The wait dialog was never visible, so closing it early was not checked. Conversations from the Codex command line or VS Code and a list of more than one entry were not checked. Wi-Fi was not checked.
