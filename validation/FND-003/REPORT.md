# FND-003 · USB validation

Windows x64, .NET 10, Android debug client 0.2.0, physical SHIELD Tablet K1 on API 24. Product commit `896f4e8`. The [diagnostic](../../specifications/FND-003.md) used one temporary ADB reverse mapping.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | Release build with warnings treated as errors. All 12 xUnit cases passed, including incomplete frames, refusal of console text and listener shutdown. |
| Android | PASS | All 12 tests passed, including incorrect ID, echo and truncated reply rejection. Lint found no issues. |
| Update | PASS | Previous APK and new signing certificate verified. Uploaded in checked blocks and updated in place. Installed bytes matched the new APK. |
| Negative control | PASS | The app displayed No USB reply before mapping. |
| USB exchange | PASS | An ADB tap on Test USB produced USB test passed on the tablet. The host logged exactly one reply. |
| Cleanup | PASS | The reverse mapping was removed. The host exited with code 0. Another tap showed No USB reply. |
| Local launcher | PASS | Verified automatic mapping cleanup on host.exit with the standalone executable and PowerShell 7. |

The tablet reported 99% charge and 23.9 °C before the update, then 99% and 24.9 °C during launcher checks. These short observations do not establish sustained power balance. The control tests removed the mapping with the cable still connected. Physical unplug recovery, continuous sessions, latency, pairing and remote command execution were not tested.

[Task](../../tasks/FND-003.md)
