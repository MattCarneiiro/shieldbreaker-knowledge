# FND-005 · Installation identity checks

Product revision `4da10fe`, Windows x64, .NET 10, Android debug client 0.4.0 and a physical SHIELD Tablet K1 running API 24. The maintainer authorized the in-place update and temporary USB mapping.

| Check | Result | Evidence |
| --- | --- | --- |
| Host | PASS | Release build with warnings as errors. 22 xUnit tests passed, including repeat claims, invalid IDs, the 64-entry limit and a fresh registry. |
| Android | PASS | 20 tests passed and lint reported no issues. Storage tests covered different directories, rereads and corrupt data on simulated APIs 24 and 35. Both tablet layouts fit. |
| Contracts | PASS | Both JSON schemas accepted their four examples in PowerShell. An identify request containing a device number failed validation. |
| Update | PASS | Matched signing certificates, checked the previous APK, verified each transfer block and compared installed bytes with the new build. |
| Baseline | PASS | Test USB showed No USB reply before mapping and Protocol v1 OK with the tunnel. |
| Identification | PASS | The tablet showed Device 1. A second, synthetic installation on Windows received number 2. The tablet showed Device 1 again. Host events confirmed two first sightings and one repeat. |
| Cleanup | PASS | Verified mapping removal and Host exit code 0. Identify displayed No USB reply after removal. |

The tablet reported 97% charge at 27.5 °C before upload and 97% at 28.1 °C after testing. A [Play Store interruption](PLAY-STORE.md) delayed the start. Testing resumed with the app in focus.

Only one physical tablet was used. Physical reboot, data clearing, reinstall, long sessions, peer authentication and spoofing resistance were outside the test. The identity file was created after the update, so retention across a future APK upgrade was not tested on hardware. Maintainer acceptance remains pending.

[Task](../../tasks/FND-005.md) · [Specification](../../specifications/FND-005.md)
