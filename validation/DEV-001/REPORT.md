# DEV-001 · Workspace registration checks

Checked on 2026-12-26 with the Host built from the feature branch. The tablet ran a ShieldBreaker Dev 0.23.0 build with MAC-014, because this feature doesn't change the client.

| Check | Observed behavior |
| --- | --- |
| Startup | The Host printed four warnings, for the duplicate name, the file, the drive root and the missing folder. It then loaded two workspaces. |
| `workspace.list` | It showed both names and paths in file order. |
| Renamed folder | The entry showed `[missing]` and returned to normal after the folder was restored, without a restart. |
| Actions | No workspace appeared in `action.list`. `action.allow Alpha` and `workspace.list Alpha` were unknown commands. |
| Tablet | The paired connection and counter worked. No workspace name or path appeared on the deck page. The button editor was not inspected in this run. |
| Broken file | The Host printed one warning and still accepted commands. |
| No file | Startup printed nothing about workspaces, and the command said that none were registered. |

One captured list showed the entries in reverse order. Sixteen direct runs without the capture script all used the file order, so the script caused the difference.

The test folder, configuration and USB mapping were removed.

## Combined check

Checked on 2026-12-26 with the Host and ShieldBreaker Dev 0.26.0 built from this branch, which contains MAC-009 through MAC-014. It covers only behavior that depends on more than one of these features.

| Check | Observed behavior |
| --- | --- |
| Startup | The Host loaded one macro and one workspace. `workspace.list` and `host.window` were both available. |
| Imported buttons | Importing a file restored a macro, a mute and a counter button. The tablet then connected without pairing again. |
| Marks | All three buttons were locked. After two grants, only mute stayed locked. |
| Macro grants | Without the mute grant, the macro did not start and the console listed `media.mute`. |
| Notepad in front | The macro muted Windows and unmuted it about two seconds later. |
| Another window in front | The macro increased the counter and sent no media key. |
| Header | **Pages**, **Theme** and **Layout** fit in both orientations. |

The original layout was imported again. The test files, configuration and USB mapping were removed.
