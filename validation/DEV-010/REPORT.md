# DEV-010 · Build execution checks

Checked on 2026-12-27. All 301 Host and 208 Android tests passed on the integrated branch, which builds client 0.35.0. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. The Host and the client came from the feature branch before integration. Projects, commands and servers were disposable test entries.

| Check | Observed behavior |
| --- | --- |
| Separate grant | With only `task.run` allowed, a build stayed blocked. |
| Passed | The tablet showed **Passed** with exit code 0. |
| Failed | The tablet showed **Failed** with exit code 3. |

## Not tested

A build started during another run and the missing **Last result** button after a run of another kind were not checked. The entries were small batch files, not a real build.
