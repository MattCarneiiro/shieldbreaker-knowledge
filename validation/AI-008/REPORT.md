# AI-008 · Claude Code adapter checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 524 Host and 356 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Claude Code 2.1.332 whose sign-in had expired.

| Check | Observed behavior |
| --- | --- |
| List | The agent was available on the tablet and in `agent.list`. |
| Expired sign-in | The tablet showed the error of Claude Code and a failed turn. The session stayed open. |

## Real Claude Code on the PC

A temporary program outside the repository ran the adapter with Claude Code 2.1.332. The conversation opened, and the expired sign-in failed the turn with its own message after two seconds.

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

No prompt was answered, because the sign-in on the PC had expired. Answers, declined requests, `write` access, interruptions, leftover processes and the end of running commands need a signed-in Claude Code. Wi-Fi was not checked.
