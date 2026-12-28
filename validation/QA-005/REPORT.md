# QA-005 · Regression fixes checks

Checked on 2026-12-28 on the PC. The corrections change no behavior of the Host or the app, so nothing was repeated on the tablet.

| Check | Observed behavior |
| --- | --- |
| Time limit test | With a limit of 5 ms, the old test failed before its child had started. That is what a busy PC does. The corrected test passed in every run. |
| Git test | While the Android build ran, it failed once on this branch before its correction. In a later run, the tests of QA-006 and of this branch ran at the same time. The old Git test failed, and the corrected one passed. |
| Full suites | All 789 Host and 459 Android tests, lint and the Dev APK passed. |

## Not tested

The `adb` steps after a restart of the tablet were written from what the validation showed. Only a new `adb` server was tried.
