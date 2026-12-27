# DEV-006 · Docker container list checks

Checked on 2026-12-27. All 231 Host and 164 Android tests passed on the integrated branch, which builds client 0.31.0. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. The Host and the client came from the feature branch before integration. Projects, commands and servers were disposable test entries.

| Check | Observed behavior |
| --- | --- |
| Blocked | Without `docker.read`, the tablet said that it was blocked on the PC. |
| Docker Desktop closed | The tablet reported that Docker is not running. The session stayed connected. |

## Not tested

Docker Desktop was closed during the checks, so no container has been listed. States, the partial list, rotation and the answer of a stopped engine behind an open pipe are not checked.
