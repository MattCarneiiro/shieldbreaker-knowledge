# MAC-002 · Remote counter checks

Product revision `8082c8a`. Windows x64 Release Host and Android debug client 0.12.0, version code 15.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | All 77 tests passed. Zero build warnings. An initial regression logged extra session openings for repeated heartbeats. The corrected build passed the original test. |
| Replay | PASS | A second mutually authenticated TLS connection submitted the same request ID. The Host replied duplicate and the counter advanced only once. Tests also covered denied IDs, changed actions and full history. |
| Contracts | PASS | Ten v1 examples matched their schemas. Five invalid variants failed as expected. Runtime tests covered unknown fields, duplicate keys, invalid IDs and reply mismatches. |
| Android | PASS | All 65 tests passed. The suite covers outstanding requests, lost replies, pending work on close, API 24 and 35 controls, and local and connected layouts in both orientations with and without system bars. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning remains. |
| APK | PASS | Signature and permissions matched 0.11.0. The in-place update matched the local APK byte for byte. No new app crash was recorded on launch. A separate Play Store dialog briefly covered the app. |

## Physical USB session

The SHIELD Tablet K1 on API 24 connected to the published Windows executable using the existing pairing and a temporary ADB reverse tunnel. The test checked app focus before each injected tap and compared the tablet message with the Host log.

| Tap | Console permission before tap | Tablet | Host result |
| --- | --- | --- | --- |
| PC counter +1 | Both blocked | Blocked | Denied |
| PC counter +1 | Allow increment | Done | 1 |
| Reset PC counter | Reset still blocked | Blocked | Denied |
| PC counter +1 | Increment still allowed | Done | 2 |
| Reset PC counter | Allow reset | Done | 0 |
| PC counter +1 | Revoke increment | Blocked | Denied |

Each tap produced one Host decision. The displayed uptime advanced from 1 to 21 seconds. Both permissions were revoked. Disconnect returned the Host to waiting and removed the PC controls. The Host logged one session opening and closure, exited with code 0 and the USB mapping was removed. Final battery telemetry was 99% and 29.9 °C.

The physical check used USB. Wi-Fi policy was tested at protocol level. Lost replies and duplicate requests were covered in automated tests. No physical Wi-Fi run or forced cable loss was performed.

[Task](../../tasks/MAC-002.md) · [Design](../../specifications/MAC-002.md)
