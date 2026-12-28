# REL-001 · Release v0.1 checks

Checked on 2026-12-28 on the maintainer's PC and the SHIELD Tablet K1 (API 24) over USB. Nothing was published.

| Check | Observed behavior |
| --- | --- |
| Package | The script made a ZIP file of 33 MB. The Host alone has 38 MB. |
| Download | With the download mark of Windows, `Unblock-File` before the extraction left no blocked file. The SHA-256 matched. |
| Pairing | `Pair-USB.ps1 -Dev` from the package confirmed the pairing that the PC and the tablet already had, without a build. |
| Host | The Host of the package loaded the settings, connected with the tablet and exited normally after eight minutes. |
| App | ShieldBreaker Dev 0.1.0, built from the same commit, updated 0.49.0 and kept its pairing. |
| Use | A blocked action, a new page with a button and a clock, Git changes, a task with its output, a failed build and the removal of the page worked. |
| Usability | The maintainer found the app OK and approved going on. No answers for the single tasks were recorded, so this says nothing about any one of them. |

## Open

- The APK of the package was refused on this tablet. ShieldBreaker 0.14.0 is installed there, signed with another key. Only the maintainer can decide to uninstall it, because that deletes its pairing and pages.
- `Start-UsbTest.ps1` and `Start-WifiTest.ps1` started and stopped the Host of the package. The tablet did not connect through them.
- No other PC has tried the guide. This PC has the build tools, so it can't show that the package works without them.
