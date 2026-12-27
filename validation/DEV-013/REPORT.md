# DEV-013 · Local server monitoring checks

Checked on 2026-12-27. All 371 Host and 242 Android tests passed on the integrated branch, which builds client 0.37.0. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. The Host and the client came from the feature branch before integration. Projects, commands and servers were disposable test entries.

| Check | Observed behavior |
| --- | --- |
| Startup | The Host warned about the duplicate name and the invalid port and loaded six servers. |
| States | The tablet and `server.list` agreed: a server on 127.0.0.1 and one only on ::1 were up, a missing page and a silent server were unhealthy, and an unused port was down. The tablet showed no port or path. |
| Changes | After the web server stopped, its three rows changed to **Down** within about six seconds and recovered after it returned. |
| Polling ends | No health request arrived after **Close**, Back, Home, a rotation or a Host exit. |
| Other actions | The PC counter worked after the dialog had been used. |
| Configuration | Without the file, `server.list` explained how to add servers. A broken file printed one warning, and the Host still accepted commands. |

## Not tested

Wi-Fi, the exact five-second interval, flicker of the dialog and the empty dialog on the tablet were not checked. Behind the dialog, **Dev** changes to **Dev…** during each refresh.

## Combined check

The Host and client 0.37.0 were then built from this branch, which contains DEV-005 through DEV-013.

| Check | Observed behavior |
| --- | --- |
| Developer menu | It listed the seven tools in roadmap order and fit the portrait screen. |
| Grants | `dev.list` showed eight separate grants, all blocked at startup. |
| Tools | The server list, a task, a failing test, a build and the empty WSL and closed Docker messages worked in one session. |
| VS Code | It opened the selected project, and the real Host console showed no VS Code output. |
| Forced Host end | The child process of a running task ended with the Host. |

The menu was not checked in landscape in this run. The test configuration and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.
