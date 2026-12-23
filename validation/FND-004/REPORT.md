# FND-004 · Protocol validation

Product revision `1c24002` on Windows x64 with .NET 10, Android debug client 0.3.0 and a physical SHIELD Tablet K1 running API 24. The test used the published Host executable and a temporary ADB reverse mapping.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | Release build with warnings as errors. All 18 xUnit cases passed. |
| Android | PASS | Debug APK built. All 15 tests passed. Lint reported no issues. |
| Shared contract | PASS | Both suites checked the v1 examples. Negative cases included duplicate names, extra fields, unexpected types, invalid versions, malformed encoding and invalid lengths. Android also rejected a mismatched ID. |
| Host recovery | PASS | On Windows loopback the executable discarded six invalid requests and timed out an incomplete header. It then acknowledged the example and a valid 1024-byte body. |
| Device update | PASS | Signing certificate matched 0.2.0. Verified the installed baseline, transferred in checked blocks and updated in place. Installed bytes matched the new APK. |
| Before mapping | PASS | Test USB showed No USB reply. |
| With mapping | PASS | The tablet showed Protocol v1 OK. The Host logged one acknowledgement. |
| Cleanup | PASS | Verified mapping removal and Host exit code 0. Another tap showed No USB reply. |

The first launch attempts did not establish app focus reliably. No taps were sent to other windows. A retry with the app in focus completed all three checks. The cause of the interruption remains unknown.

The tablet reported 99% charge and 26.5 °C before upload and 98% and 26.8 °C after testing. This short check does not establish sustained power balance. The cable stayed connected. Unplug recovery, long sessions, identity and pairing were outside scope. Maintainer acceptance is pending.

[Task](../../tasks/FND-004.md) · [Specification](../../specifications/FND-004.md)
