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
| Physical USB | PENDING | Awaiting authorization for the in-place update and confirmation of the tablet's physical condition. |

## Physical procedure

Using the matching builds, verify once, then connect via the authenticated USB launcher. Compare two successive tablet samples with `host.uptime`. Stop only the test Host. Confirm the previous sample disappears on reconnection, restart the Host and verify the new sample against its fresh runtime. Disconnect, stop the Host and confirm removal of the temporary mapping.

The loopback check used the USB protocol path without a physical cable, Android Keystore or ADB. Neither real Wi-Fi nor long-running sessions were tested in this revision.

[Task](../../tasks/FND-010.md) · [Design](../../specifications/FND-010.md)
