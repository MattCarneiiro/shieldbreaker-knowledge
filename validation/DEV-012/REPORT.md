# DEV-012 · WSL distributions checks

Checked on 2026-12-27. All 319 Host and 222 Android tests passed on the integrated branch, which builds client 0.36.0. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. The Host and the client came from the feature branch before integration. Projects, commands and servers were disposable test entries.

| Check | Observed behavior |
| --- | --- |
| Blocked | Without `wsl.read`, the tablet said that it was blocked on the PC. `dev.list` showed `wsl.read` and `wsl.open` separately. |
| Empty list | The PC has only the internal distribution of Docker Desktop. The tablet said that no distributions are installed. |

## Not tested

The PC has no distribution of its own, so names, states, versions, opening a terminal and the project folder are not checked.
