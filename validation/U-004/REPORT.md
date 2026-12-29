# U-004 · Settings window checks

Checked on 2026-12-29 on the maintainer's PC and the SHIELD Tablet K1 (API 24) over USB, with a local build of the program and app 0.2.0. All 956 Host and 501 Android tests passed, with lint. The step numbers are those of the [test plan](TEST-PLAN.md).

| Step | Observed behavior |
| --- | --- |
| 2 | **Pair** read both pins from the tablet and said that it is paired. |
| 4 and 5 | An empty name, a whole drive and a `&` in an argument were refused with the name of the field. The program then wrote the three changed files and no other. The tablet connected again within five seconds. |
| 6 | The new project and task were on the tablet, and the task ran. |
| 7 | **No** left the file unchanged. **Yes** ended the task after 13 seconds and saved. |
| 8 | The script grant ended. `task.run` and `counter.increment` stayed allowed. |
| 9 | The page showed the wrong port of the entry, and the file stayed the same. |
| 10 | Notepad opened `macros.json` with an empty list. |
| 11 | Both asked. After the exit the files were as before. |
| 12 | The task followed the new name of its project. Removing the project asked first and removed both. |
| 13, in part | The tablet showed the new server as **Up**. The target slot was offered as a permission. No button used it, and no agent was added. |

## Corrected during the checks

- The error text lost its `&`, because Windows Forms read it as the mark of a key.

## Open

- **Forget** and a new pairing from the window. It removes the pairing that the maintainer uses.
- A second tablet.
- The rest of step 13, and step 14.
- A PC that never had ShieldBreaker.
- `SessionTests.EveryRegisteredRequestNeedsItsGrantAndRefusesAnythingElse` failed once, while a build ran at the same time. Its message was not kept. It then passed in 6 full runs and 20 runs of the integration tests under load. The cause is unknown.
