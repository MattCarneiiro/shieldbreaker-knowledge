# MAC-003 · Execution feedback checks

Product revision `8729dac`, Windows x64 Release Host and Android debug client 0.13.0, version code 16.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | 83 tests passed. Zero build warnings. Coverage includes capturing a value before another console action, legacy replies, invalid requests, denied and duplicate responses, reset and keeping console text local. |
| Contracts | PASS | Twelve examples matched their schemas. Ten negative variants were rejected. Runtime tests also checked numeric spelling, bounds and action-specific values. |
| Android | PASS | 68 tests passed. Simulated API 24 and 35 checks covered pending controls, blocked grants, reset, duplicate and capacity warnings, uncertain outcomes, no replay and independent uptime updates. |
| Layout | PASS | The first portrait render with system bars exceeded the viewport by 16 pixels. Reducing the feedback panel's vertical padding and minimum height resolved the overflow. Portrait and landscape passed with and without room for the bars. |
| APK | PASS | The signature, minimum API 24 and permissions matched the previous build. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning remains. |

## Local interoperability

The compiled Kotlin connection worker ran against the C# listener over IPv4 loopback with disposable certificates and mutual TLS. The PC incremented once before the session. The client then received 2 for increment, a denied reset without a value and 3 for the next increment. The same connection received uptime samples at 0 and 5 seconds and closed normally.

## Physical USB verification

**PASS** on the SHIELD Tablet K1, API 24. The in-place update from 0.12.0 preserved pairing. The installed APK matched the local build byte for byte. A Play Store dialog briefly covered ShieldBreaker. No new ShieldBreaker crash was recorded at launch. The test checked app focus before injecting each tap through ADB.

The tablet connected to the Windows executable over a temporary USB reverse tunnel using the existing mutual TLS pairing. Each of the six tablet requests produced one matching Host decision.

| Step | Input | Tablet result | Host result |
| --- | --- | --- | --- |
| 1 | Increment with both grants blocked | Blocked, with `action.allow counter.increment` | Denied |
| 2 | Allow increment and tap again | PC counter · 1 | 1 |
| 3 | Reset without a grant | Blocked, with `action.allow counter.reset` | Denied |
| 4 | Run `action.test counter.increment` in the PC console | No tablet request | 2 |
| 5 | Increment from the tablet | PC counter · 3 | 3 |
| 6 | Allow reset and tap it | PC counter · 0 | 0 |
| 7 | Revoke increment and tap it | Blocked, with `action.allow counter.increment` | Denied |

The interleaved console increment confirmed that the tablet displayed the Host result. No blocked response displayed a stale counter value. Uptime advanced from 1 to 21 seconds during the session.

The console confirmed both grants were blocked after revocation. Disconnect hid the remote controls and returned the Host to waiting. One session opened and closed. The Host exited with code 0. A separate check confirmed no reverse mapping or Windows listener remained on port 38471. Battery telemetry was 97% at 31.8 °C before the update and 97% at 32.4 °C after cleanup.

This physical run covered USB. Wi-Fi, forced reply loss and duplicate requests were outside this device test. The earlier automated checks cover uncertain outcomes and duplicate handling.

[Task](../../tasks/MAC-003.md) · [Design](../../specifications/MAC-003.md)
