# U-012 · The PC keeps the screen of the tablet test plan

Do this with the joined version of U-012 to U-014: the Windows program and the paired SHIELD on the cable. Note which permissions are on before you start, because the first screen blocks the ones that no piece needs.

# | Step | Expected
---:|---|---
1 | Start the program and open **Permissions** in **Settings**. | The permissions are as before. Nothing changed by the update.
2 | Put a program and **Sleep** on the screen. | `app.screen` and `pc.sleep` are on. Every permission without a piece is off.
3 | Tap the program on the tablet. | It opens on the PC, and the log names it.
4 | Add a second program and remove the first one. | `app.screen` stays on. Remove the second one, and it goes off.
5 | Switch **Sleep** off by hand, then add another piece. | **Sleep** stays off and has a lock on the tablet.
6 | Click the lock in the editor. | **Sleep** is allowed again.
7 | Exit the program and start it again. | The same screen and the same permissions.
8 | Change the screen, then choose **Undo**. | The screen and the permissions from before.
9 | Choose **Block everything**. | Every piece stays and has a lock.
10 | Lock the PC and tap a program on the tablet. | Nothing opens, and the tablet says that the PC is locked.
11 | Exit the program. Write `x` into `screen.json` in the ShieldBreaker folder and start it. | The screen is empty, the log warns and the file is kept as `screen.json.invalid`.
12 | Forget the pairing, change the screen and pair the tablet again. | The screen is kept. Pieces have a lock until you click it.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `ScreenTests.AllowsWhatAProgramAndSleepNeed` | 2
2 | `ScreenTests.BlocksAPermissionWithTheLastPieceThatNeedsIt` | 4
3 | `ScreenTests.KeepsWhatTheOwnerBlockedByHandAndWhatTheOwnerAllowedByHand` | 5, 6
4 | `ScreenTests.OpensOnlyAProgramOfTheScreen` | 3, 10
5 | `ScreenTests.ARestartKeepsTheScreenAndThePermissions` | 1, 7
6 | `ScreenTests.UndoBringsBackTheScreenAndThePermissions` | 8
7 | `ScreenTests.SaysInOneSentenceWhyAScreenIsNotSaved` | None
8 | `ScreenTests.BlockEverythingKeepsThePiecesOnTheScreen` | 9
