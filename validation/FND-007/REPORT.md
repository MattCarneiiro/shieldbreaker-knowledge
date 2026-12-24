# FND-007 · Wi-Fi checks

Product revision `3707c5f`, Windows x64, .NET 10 and Android debug client 0.6.0 on a physical SHIELD Tablet K1 running API 24.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | Release build with warnings as errors. All 38 tests passed. Coverage includes address validation, refusal to bind without pairing, hello-only protocol handling and the shared mutual TLS tests. |
| Android | PASS | All 25 tests passed. Coverage includes private address parsing, dialog rejection of loopback, pinned certificate validation and both tablet orientations. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning remains open for review. |
| Update | PASS | Signing certificate matched 0.5.2. Verified the previous build, transfer blocks and installed APK. No app data was cleared. The process created a window without a new crash event. |
| Windows listener | PASS | The standalone Host bound the selected address. A local plaintext request received no acknowledgement. The launcher exited normally and no listener remained on port 38472. |
| Negative control | PASS | The original routed network timed out. On the shared subnet with the explicit block active, the app showed Wi-Fi not verified and the Host logged zero authenticated replies. A narrow allow rule alone did not resolve the timeout. |
| Physical authenticated exchange | PASS | During the approved 60-second test, the tablet displayed Wi-Fi verified and the Host recorded exactly one paired Wi-Fi reply. The app used the existing enrollment. No reverse tunnel was present. |
| Cleanup | PASS | The Host exited with code 0. The original Windows rule matched its saved configuration exactly. No temporary rule or listener remained. |

## Network findings

The initial route used a gateway. After the maintainer switched PC networks, the SHIELD selected a direct wlan0 route with a reachable neighbor entry for the PC. The Windows interface used the Public profile. A targeted inspection found an explicit inbound TCP block for this executable on that profile. [Windows rule precedence](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules) explains why an allow rule alone was insufficient.

The successful test temporarily excluded only the SHIELD address from that executable's TCP block. The temporary allow rule was limited to the executable, interface, local and remote addresses, profile and TCP port 38472. The tablet reported 99% charge and 31.8 °C at completion. ADB controlled the interface over the cable. Application traffic went over Wi-Fi. Wireless debugging was never enabled.

The restored Public profile blocks this executable again. Routine Wi-Fi use on this network needs a separate decision about durable firewall access. The application and launcher do not edit firewall policy. No ongoing access was authorized or configured.

[Task](../../tasks/FND-007.md) · [Design](../../specifications/FND-007.md)
