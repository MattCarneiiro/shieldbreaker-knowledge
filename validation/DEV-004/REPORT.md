# DEV-004 · Git changes SHIELD checks

Checked on 2026-12-28 on the SHIELD Tablet K1 with client 0.49.0 over USB. The project was a small repository made for the checks.

| Check | Observed behavior |
| --- | --- |
| Without the grant | The tablet said **Blocked on the PC**. The console printed `Needs dev.allow git.diff`. |
| List | One staged and two unstaged files, with the same line counts as Git on the PC. |
| Line endings | The PC has `core.autocrlf` set to `true`. A file with two edited lines and one new one showed exactly those. |
| Long file | A file with 4,000 new lines opened within about four seconds and said that its diff was cut. Accents were correct. |
| Binary file | **binary file** in the list and **No lines to show.** in the diff. |
| Navigation | **Back** went from the diff to a new list and then to the Git status. **Refresh** loaded the list again. |
| Rotation | The session ended and the diff closed. |
| Console | Only the project name appeared. |

## Not tested

Wi-Fi, a very large repository and a project that lies on a slow disk.
