# FND-009 · Connection state checks

Product revision `93d3ce1`, Windows x64, .NET 10 and Android debug client 0.8.0.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | Release build with warnings treated as errors. All 43 tests passed. Coverage includes local command output, diagnostic mode, failed authentication, successful one-shot checks, active mTLS heartbeats, disconnect, disposal and restart. |
| Standalone console | PASS | With no listener, host.connection returned Connection: off. The existing host.status command returned Host is running. The console exited normally. |
| Android | PASS | All 38 tests passed. API 24 and 35 simulations covered both transport labels, loss, recovery, rejection, one-shot results and lifecycle cleanup. |
| Reference layouts | PASS | The first portrait render exceeded the available height by 44 px. Adjusted spacing and repeated both renders. The header fits on one line in the tested states, controls meet the 48 dp minimum and both layouts fit. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning remains open for review. |
| Physical install | PASS | The debug signature matched 0.7.1. Verified the baseline, transferred blocks and installed APK bytes. The app opened on the SHIELD Tablet K1 running API 24 without a new app crash event. The separate Play Store dialog interrupted setup. |
| Physical USB state comparison | PENDING | The Android Play Store error window remained in front of ShieldBreaker. No test taps were sent and no reverse mapping was opened. Repeat the comparison when the app is visible. |

## Limits

Wi-Fi labels and command output were tested locally. This revision did not repeat the physical Wi-Fi restart test or change Windows firewall policy. See [FND-008](../FND-008/REPORT.md) for the earlier physical transport tests. No long-duration or roaming claim is made.

[Task](../../tasks/FND-009.md) · [Design](../../specifications/FND-009.md)
