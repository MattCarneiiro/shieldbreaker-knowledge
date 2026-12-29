# REL-001 · Release v0.1 checks

Checked on 2026-12-28 and 2026-12-29 on the maintainer's PC and the SHIELD Tablet K1 (API 24) over USB. Nothing was published.

| Check | Observed behavior |
| --- | --- |
| Package | The script made a ZIP file of 33 MB. The Host alone has 38 MB. |
| Download | With the download mark of Windows, `Unblock-File` before the extraction left no blocked file. The SHA-256 matched. |
| Pairing | `Pair-USB.ps1 -Dev` from the package confirmed the pairing that the PC and the tablet already had, without a build. |
| Host | The Host of the package loaded the settings, connected with the tablet and exited normally after eight minutes. |
| App | ShieldBreaker Dev 0.1.0, built from the same commit, updated 0.49.0 and kept its pairing. |
| Use | A blocked action, a new page with a button and a clock, Git changes, a task with its output, a failed build and the removal of the page worked. |
| Usability | The maintainer found the app OK and approved going on. No answers for the single tasks were recorded, so this says nothing about any one of them. |

## The app of the package

On 2026-12-29 the maintainer allowed removing ShieldBreaker 0.14.0, which was signed with another key. The APK of the package then installed as 0.1.0.

| Check | Observed behavior |
| --- | --- |
| First pairing | Refused from a PowerShell window that uses UTF-8. PowerShell sent a byte order mark before the pin. It worked from a window with the usual code page. |
| Fix | The Host now ignores that mark. With the package built again, both sides forgot the pairing and paired from the UTF-8 window. |
| Connection | `Start-UsbTest.ps1` of the package started the Host. **Verify** and **Connect** worked. |
| Use | A blocked action, the counter, a task with its output, Git status, the diff of a file and a failed build worked. |
| Restart | A page, the selected page and the theme were still there after the app was stopped and opened again. |

The first package served for the use and restart checks. The second has a byte-identical APK and differs only in the Host. With it, the pairing, the connection and the counter were checked.

## Open

- `Start-WifiTest.ps1` started and stopped the Host of the package. The tablet did not connect through it.
- ShieldBreaker Dev has to be paired again on this PC, because one Windows user trusts one tablet key.
- No other PC has tried the guide. This PC has the build tools, so it can't show that the package works without them.
