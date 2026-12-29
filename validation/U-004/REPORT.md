# U-004 · Settings window checks

Checked on 2026-12-29 on the maintainer's PC and the SHIELD Tablet K1 (API 24) over USB, with a local build of the program and app 0.2.0. All 956 Host and 501 Android tests passed, with lint. The step numbers are those of the [test plan](TEST-PLAN.md).

| Step | Observed behavior |
| --- | --- |
| 1 | With `counter.increment` allowed, **Forget** asked first. It then removed the pairing, `grants.json` and the cable mapping, and the tablet lost its session. **Pair** was refused while the tablet kept its old trust, and again before **Prepare**. After **Forget** and **Prepare** on the tablet, **Pair** worked. The tablet connected with every grant off, and an action worked after a new grant. |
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

- Step 3: a second tablet, or a new tablet key while the PC keeps the old pairing. The automated tests cover it.
- The rest of step 13, and step 14.
- A PC that never had ShieldBreaker.
- `SessionTests.EveryRegisteredRequestNeedsItsGrantAndRefusesAnythingElse` failed once, while a build ran at the same time. Its message was not kept. It then passed in 6 full runs and 20 runs of the integration tests under load. The cause is unknown.
