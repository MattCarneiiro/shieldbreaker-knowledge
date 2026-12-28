# AI-009 · Claude Code sessions checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 542 Host and 356 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Claude Code 2.1.332 whose sign-in had expired.

| Check | Observed behavior |
| --- | --- |
| Empty list | Without a completed turn, the tablet said that the project has no saved sessions. |
| Failed turn | A turn that failed to sign in left no entry and no list file. |

## Real Claude Code on the PC

A temporary program outside the repository tried to continue an unknown ID with Claude Code 2.1.332. The session ended with a clear error after one second, and the entry left the list.

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

Saving, listing and continuing a real conversation need a signed-in Claude Code. So does a check that its ID stays the same. Wi-Fi was not checked.
