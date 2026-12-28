# DEV-005 · Open in VS Code checks

Checked on 2026-12-27. All 215 Host and 156 Android tests passed on the integrated branch, which builds client 0.30.0. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. The Host and the client came from the feature branch before integration. Projects, commands and servers were disposable test entries.

| Check | Observed behavior |
| --- | --- |
| Blocked | Without `vscode.open`, the tablet said that it was blocked on the PC, and nothing opened. Revoking the grant had the same result. |
| No project | After **Clear selection**, the tablet asked for a project under **Projects**. |
| Open | VS Code opened `Alpha project`, whose path has a space, and then `beta`. |
| Renamed folder | The tablet asked for a project, and nothing opened. |
| Host console | In the first run, VS Code wrote its own log lines, with local paths, into the console. The Host now sets `ELECTRON_NO_ATTACH_CONSOLE`. A second run of the integrated build in a real console window showed only the `opened Alpha` line. |
| Host exit | The open dialog closed and **Dev** was disabled. |

## Not tested

The Workspace Trust prompt, a second tap on an open folder, the position of the new window, the short notice on the tablet and a Host started from a VS Code terminal were not checked.
