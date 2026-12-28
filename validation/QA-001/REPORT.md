# QA-001 · Integration tests checks

Checked on 2026-12-28 with the Host and ShieldBreaker Dev 0.48.0 from the combined branch of QA-001, QA-003 and QA-006. On the branch of this feature, all 749 Host and 451 Android tests passed.

`scripts/Test-All.ps1` ran whole on the combined branch: 789 Host and 459 Android tests, lint and the Dev APK passed, and the exit code was 0.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Codex with `read` access.

| Check | Observed behavior |
| --- | --- |
| Start messages | The Host from `main` and this one ran without arguments and with `--auth`, on the same configuration. The messages and their order were the same, except for two entries that QA-003 now skips. |
| Connection | The tablet connected, and `host.connection` said `connected via USB`. |
| Action and task | An allowed action ran once. The tablet showed the output and the result of a task. |
| Agent | An approval was allowed, the file appeared after it, and **Changes** listed an edit with `+1 −1`. |
| Exit | `host.exit` ran while a task worked and Codex waited for an approval. The Host exited, and none of the four processes that it had started remained. |

The test configuration, the test conversations and the USB mapping were removed.

## Not tested

`Test-All.ps1` was not run on a PC without the build tools. Claude Code needs a sign-in.
