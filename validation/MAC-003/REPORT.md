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

## Physical verification

Pending. Compare the numeric result on the SHIELD with the Windows console after an interleaved local increment, a blocked reset, an allowed reset and a revocation. The loopback test and simulated layouts do not establish physical USB or Wi-Fi behavior.

[Task](../../tasks/MAC-003.md) · [Design](../../specifications/MAC-003.md)
