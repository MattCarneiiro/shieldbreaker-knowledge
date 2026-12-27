# DEV-007 · Docker container control checks

Checked on 2026-12-27. All 250 Host and 176 Android tests passed on the integrated branch, which builds client 0.32.0. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. The Host and the client came from the integrated branch. Projects, commands and servers were disposable test entries.

| Check | Observed behavior |
| --- | --- |
| Grant | `dev.list` showed `docker.control` as blocked and separate from `docker.read`. |

## Not tested

Docker Desktop was closed, so no check of the test plan has run. No start, stop or restart has reached a real engine.
