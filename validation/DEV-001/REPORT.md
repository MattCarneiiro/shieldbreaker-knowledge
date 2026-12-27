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
