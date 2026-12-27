# DEV-009 · Test execution checks

Checked on 2026-12-27. All 299 Host and 204 Android tests passed on the integrated branch, which builds client 0.34.0. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. The Host and the client came from the feature branch before integration. Projects, commands and servers were disposable test entries.

| Check | Observed behavior |
| --- | --- |
| Separate grant | With only `task.run` allowed, a test stayed blocked. |
| Passed | The tablet showed **Passed** with exit code 0. |
| Failed | The tablet showed **Failed** with exit code 3. |
| Busy | A test was refused while a task was running. |

## Not tested

The missing **Last result** button after a run of another kind was not checked. The entries were small batch files, not a real test suite.
