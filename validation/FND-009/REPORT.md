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
| Physical USB verification | PASS | Once the app regained focus, Verify once showed Verified below the controls. The header stayed Disconnected and host.connection reported waiting on USB before and after the check. |
| Physical USB session | PASS | The tablet showed USB · Connected and the Host reported connected via USB. When the Host exited, the tablet briefly retained its previous observation, then showed USB · Reconnecting… and recovered without another tap. Both endpoints reported a USB session again. |
| Disconnect and cleanup | PASS | After Disconnect, the tablet showed Disconnected and the Host reported waiting on USB. Each Host process opened and closed one session and exited normally. The temporary reverse mapping was removed. The tablet reported 94% charge and 33.2 °C at completion. |

## Limits

Wi-Fi labels and command output were tested locally. This revision did not repeat the physical Wi-Fi restart test or change Windows firewall policy. See [FND-008](../FND-008/REPORT.md) for the earlier physical transport tests. No long-duration or roaming claim is made.

[Task](../../tasks/FND-009.md) · [Design](../../specifications/FND-009.md)
