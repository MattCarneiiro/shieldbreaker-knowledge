# FND-006 · Pairing checks

Product revision `0fb2ac7`, Windows x64 with .NET 10, Android debug APK 0.5.2, SHIELD Tablet K1 on API 24. The maintainer approved persistent test pairing and temporary USB forwarding.

| Check | Result | Evidence |
| --- | --- | --- |
| Windows | PASS | Release build with warnings as errors. All 24 xUnit cases passed. Temporary Windows keys and pairing data were removed after the integration test. |
| Mutual TLS on Windows | PASS | Two real loopback TLS exchanges with the enrolled test certificate succeeded. Missing and unrecognized client certificates and a wrong server pin failed. Tests also covered expiration, record reload, refusal to replace a peer and local removal. |
| Android | PASS | 21 tests passed. The pin verifier accepted the expected leaf and rejected the wrong leaf even with the expected certificate later in the chain. |
| Lint | WARNING | Zero errors. One CustomX509TrustManager warning remains visible. This diagnostic uses an exact certificate fingerprint and validity dates for the self-signed peer. Review this trust model before any release. |
| Device update | PASS | Verified the signing certificate, transferred checked blocks and matched installed bytes. No app data was cleared. |
| API 24 startup | PASS | The 0.5.1 and 0.5.2 builds created a window and kept a live process. No additional crash events appeared during these launch checks. |
| Physical enrollment | PASS | Verify showed Not verified before setup with no tunnel. Pair USB → Prepare completed on the tablet. The enrollment script exchanged and checked public fingerprints over the authorized ADB connection. |
| Physical mutual TLS | PASS | The SHIELD displayed Verified and the authenticated Host logged one successful exchange. A second Host process repeated the exchange using the saved pairing without another enrollment. |
| Cleanup | PASS | Both Host processes exited normally. The temporary reverse mapping was removed and checked after each run. The pairing was retained with the maintainer's approval. |

The tablet reported 99% charge and 31.0 °C during the two verification runs. The pre-enrollment check had no listener, so it does not isolate certificate rejection. The negative certificate cases ran on Windows. The physical test restarted the Host process only. The tablet was not rebooted and its pairing was not revoked.

## Startup regression

Five ShieldBreaker crashes on 0.5.0 showed the same index error while inflating the first USB button in the summary layout. The XML pool had 37 entries. Index 41 in the compiled global string pool was the literal theme font family. Removing the redundant font declaration in 0.5.1 resolved the observed launch failure. Simulated layouts had passed before the failure. Keep a real API 24 launch check. This was distinct from the earlier Play Store JNI error.

Version 0.5.2 also allows the Android TLS provider to sign a precomputed digest using the dedicated client key. No Wi-Fi transport, authorization or command execution was tested. Maintainer acceptance remains pending.

[Task](../../tasks/FND-006.md) · [Design](../../specifications/FND-006.md)
