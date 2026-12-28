# DEV-011 · Log streaming checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.38.0 from the feature branch, which contains DEV-005 through DEV-013. All 388 Host and 268 Android tests passed. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. Two disposable batch files produced the output: one line per second for 45 seconds, and 3,000 lines with accents, a Chinese character and an emoji.

| Check | Observed behavior |
| --- | --- |
| Grant | With `task.run` and `build.run` allowed, the output was still blocked until `dev.allow log.read`. |
| Empty states | Without a project the tablet asked for one. In a project without a run it said so. |
| Live output | New lines and the running time arrived about once a second. The console printed one line when the tablet started to read. |
| End of the run | The result line changed to **Failed** with exit code 3, and the last printed line was visible. |
| Long output | The tablet marked the missing part, kept every character intact and ended at line 3000. |
| Scrolling | After scrolling up, the text stayed in place for four seconds while lines arrived. After returning to the end, it followed again. |
| Revoked grant | The blocked message replaced the text. |
| Rotation | The dialog closed and the session ended, as with every rotation. After a new connection, the same output opened again. |
| Host exit | The dialog closed, and the running task ended with the Host. |
| Layout | **Close** stayed visible and in place in portrait and landscape. The Developer menu showed its eight tools in both orientations. High contrast was readable in portrait. |

The first run used an earlier build of the same client. Its dialog grew with every line and moved **Close**. The dialog now has its full height from the start. The live output, scrolling, revocation, rotation, Host exit and layout checks ran with the corrected build. The empty states and the long output ran only before that change.

The test configuration and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

Wi-Fi, D-pad scrolling, High contrast in landscape, a program that prints color codes and output that outruns the 64 KiB buffer between two requests were not checked on hardware. Automated tests cover control characters and the marker for missing output. The tablet showed output of batch files only, not of a real build.
