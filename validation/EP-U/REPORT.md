# EP-U · Daily use checks

Checked on 2026-12-29 on the maintainer's PC and the SHIELD Tablet K1 (API 24) over USB, with the package and app 0.2.0 built from the joined branches of U-001, U-002 and U-003. All 925 Host and 501 Android tests passed, with lint. Nothing was published.

The step numbers are those of the test plans of [U-001](../U-001/TEST-PLAN.md), [U-002](../U-002/TEST-PLAN.md) and [U-003](../U-003/TEST-PLAN.md).

## Windows program

| Step | Observed behavior |
| --- | --- |
| 2 | The tablet connected over USB without a script. The window and the icon showed it. |
| 3, in part | The tablet restarted, which removes the mapping. The app then connected without a tap. A mapping removed by hand came back within three seconds. Nobody unplugged the cable. |
| 4, in part | The PC's Wi-Fi network is public. The window said so, and nothing listened on port 38472. |
| 7 | Closing the window kept the Host. With a task running, **Exit** asked first. **No** kept the task, and **Yes** left no process. |
| 8 | **Block everything** from the icon menu cleared every box, and the next tap was blocked. |
| 10 | A second start showed the hidden window of the first one. |
| 11 | The program named the console Host and started by itself after `host.exit`. |
| 13, in part | Without `adb` on `PATH`, the program asked for it. The chosen path worked and was kept. |
| 14 | The mapping was gone after **Exit**. |
| 18 | The window and the log showed no serial, file content or agent text. |
| 1 and 20, in part | **Start with Windows** wrote and removed the `Run` value. A start with `--background` showed only the icon. Nobody signed out and in. |

## Remembered grants

| Step | Observed behavior |
| --- | --- |
| 1 | `counter.increment` and a script slot were still allowed after a restart, and the tablet used the counter. It did not run the script. |
| 4 | A cut file blocked everything. The log said why, and the file stayed unchanged. |
| 5 | After a change of the script and its hash, only that slot was blocked, and the log named it. |
| 7 | The process was ended right after a change. The file held the new state. |
| 8 | The console Host started with everything blocked and left the file unchanged. |

## Automatic connection

| Step | Observed behavior |
| --- | --- |
| 1, over USB | **Connect** asked only for an optional address. After a rotation the app connected again within about two seconds. |
| 2 | It connected again after the screen was off. |
| 4 | It connected without a tap after a forced stop and after a restart of the tablet. A task of the selected project ran after the forced stop. |
| 5 and 6 | It stayed disconnected after **Disconnect** and a forced stop. One tap then connected it. |
| 10, in part | It connected about three seconds after the program started again. The wait was shorter than two minutes. |

## Corrected during the checks

- Messages on the tablet told the user to type console commands, which the program does not have. They now name the permission to allow.
- The log pointed to console commands.
- `git.diff` and `log.read` had no warning in the window.
- The window had the default icon of Windows Forms.
- With more tests, old tests failed at random because they waited for a free thread. The test project now starts with more threads. No product code changed for this.

## Open

- Wi-Fi with the program, including the change from USB to Wi-Fi. It needs a network that Windows marks as private.
- A real unplugged cable, a real sign-in with **Start with Windows**, and an hour away from the app.
- Keyboard only, Narrator, and a display at 150 and 200 percent.
- A new pairing with saved grants was open here. It [passed with U-004](../U-004/REPORT.md).
- A wrong pairing, and a connection cut right after a tap.
- After the tablet restarted, an `adb` server that had run on this PC for two days no longer listed it, while a new server did. The program then said **No tablet on the cable.** The troubleshooting page tells what to do.
