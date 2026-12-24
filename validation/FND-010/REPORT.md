# FND-010 · State synchronization checks

Product revision `0a7542c`, Windows x64, .NET 10 and Android debug client 0.9.0.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | All 45 tests passed. Release build treated warnings as errors. A paired TLS test read 42 and 47 seconds, then zero after a simulated Host restart with a fresh runtime. |
| Request boundaries | PASS | Host tests rejected unauthenticated and pre-session requests, incoming acknowledgements and attempts to set fields. Both transport values were checked. |
| Android | PASS | All 43 tests passed. Coverage includes mismatched request IDs and transport, malformed values, decreasing uptime, a fresh session, lifecycle cleanup and both reference layouts. |
| Contracts | PASS | Eight v1 examples passed schema checks. Five negative cases failed as expected. Runtime tests additionally check integer spelling and duplicate fields. |
| Local interoperability | PASS | A local JVM ran the compiled Kotlin ProbeConnection against the C# ProbeServer over IPv4 loopback with disposable certificates and mutual TLS. The client received USB samples of 0, 5 and 10 seconds. The server recorded one session opening and closure. |
| APK | PASS | Debug build and signature verification passed. The signer matched 0.8.0. The minimum API remains 24 and the permission list is unchanged. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning remains open for review. |
| Physical update | PASS | Updated the SHIELD Tablet K1 on API 24 from 0.8.0 to 0.9.0 in place. The installed APK matched the local build byte for byte. The existing pairing worked without enrollment. The app opened without a new crash event. A separate Play Store dialog briefly blocked test setup. |
| USB verification | PASS | Verify once succeeded while the header remained Disconnected and the Host stayed in the waiting state. Both endpoints then reported a connected USB session. |
| USB state synchronization | PASS | The displayed uptime advanced before and after a test Host restart. The tablet cleared the previous value during reconnection, recovered automatically and accepted the smaller uptime from the new Host. |
| Cleanup | PASS | Manual disconnect cleared the sample and returned the Host to waiting. Both Host processes logged one session opening and closure each and exited with code 0. The temporary USB mapping was removed. The tablet reported 94% charge and 32.4 °C at completion. |

## Physical USB observations

The tablet used the authenticated USB listener over a temporary ADB reverse mapping. For each observation, the test read the displayed sample first and then queried `host.uptime` in the Windows console.

| Host run | Tablet uptime sample | Subsequent console reading |
| --- | ---: | ---: |
| Original, first check | 12 s | 15 s |
| Original, second check | 22 s | 23 s |
| Restarted, first check | 2 s | 4 s |
| Restarted, second check | 7 s | 12 s |

The tablet displays the last received snapshot. The console reads the live runtime. The 1–5 second differences include the refresh interval and the time between observations. They do not measure network latency.

Only the Windows test Host restarted. The cable stayed connected. The tablet briefly retained the connected state until it detected the interruption, then showed **Reconnecting…** with no uptime. No additional Connect tap was needed.

The loopback check used the USB protocol path without a physical cable, Android Keystore or ADB. Neither real Wi-Fi nor long-running sessions were tested in this revision.

[Task](../../tasks/FND-010.md) · [Design](../../specifications/FND-010.md)
