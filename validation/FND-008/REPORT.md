# FND-008 · Automatic reconnection checks

Product revision `9348477`, Windows x64, .NET 10 and debug client 0.7.1 on a physical SHIELD Tablet K1 running Android API 24.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | Release build with warnings treated as errors. All 41 tests passed. Tests include multiple heartbeats over one authenticated connection, message restrictions and rebinding the same port while the earlier client still holds a socket. |
| Android | PASS | All 34 tests passed. Coverage includes delay growth and reset, interrupted backoff, interrupted TLS transport, rejected credentials, mismatched replies, manual disconnect and Activity stop. UI tests ran on simulated API 24 and 35. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning in the certificate pinning code remains open for review. |
| Contracts | PASS | Six v1 request and response examples matched their schemas. A heartbeat with version 2 failed validation as expected. |
| Update | PASS | Verified APK signatures and installed bytes. Updated in place through 0.7.0 to 0.7.1 without clearing data. The original pairing worked. |
| USB | PASS | With the temporary reverse mapping in place, the app showed Connected, Reconnecting, Connected and Disconnected. The operator did not tap Connect again. Each Host process logged exactly one session opening and one closure and exited with code 0. The mapping was removed. |
| Wi-Fi | PASS | The tablet used its Wi-Fi route with no reverse mapping. After the Host stopped and restarted on the same address, the app returned from Reconnecting to Connected automatically. Manual disconnect left the app disconnected. Each Host process opened and closed one paired session and exited with code 0. |
| Cleanup | PASS | The elevated helper removed the temporary firewall rule, verified its absence and exited with code 0. No listener remained on TCP 38472. The tablet reported 98% charge and 31.5 °C at the end. |

## USB regression

On 0.7.0 the tablet showed **Reconnecting…** followed by **Check pairing** while the test Host restarted. The second Host saw zero sessions. The UI result alone did not establish a certificate mismatch. The original exception was not captured.

Version 0.7.1 distinguishes selected transport interruptions during a TLS handshake from certificate errors. Every attempt still authenticates both peers. With the Host offline through multiple observations of **Reconnecting…**, the same tablet recovered automatically on restart. The Host recorded no additional session after manual disconnect during the observation window.

## Scope

The Wi-Fi test used a temporary inbound rule limited to this Host executable, the selected interface and local address, the tablet address, the Public profile and TCP 38472. The helper had an 85-second timeout and received an early cleanup signal. The USB cable carried ADB controls only during this test. Routine Wi-Fi use still depends on Windows inbound policy. No permanent exception was installed.

These short tests interrupt only the test Host. They do not measure long-running stability or battery life, or simulate physical cable removal, a Wi-Fi network change or a new PC address. A separate [Play Store dialog](../FND-005/PLAY-STORE.md) interrupted setup. The test checked app focus before interacting with the tablet.

[Task](../../tasks/FND-008.md) · [Design](../../specifications/FND-008.md)
