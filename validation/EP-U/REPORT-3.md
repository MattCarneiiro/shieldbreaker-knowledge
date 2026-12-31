# EP-U · A screen of your own checks

Checked on 2026-12-31 with local builds, on the maintainer's PC and the SHIELD Tablet K1 (API 24, Portuguese) over USB. The joined version of U-012 to U-015 replaced the program and the app of U-006 to U-011. The step numbers are those of the test plan of each task. The mouse was moved by a script that uses the real pointer of Windows. The toolkit was called by a test client and not by Claude.

| Task and step | Observed behavior |
| --- | --- |
| Update | The pairing stayed and the tablet connected by itself. Without a screen it said to put one together on the PC. |
| [U-014](../U-014/TEST-PLAN.md) 1, 2, [U-013](../U-013/TEST-PLAN.md) 3 | Visual Studio Code, dragged onto the drawn tablet, filled the SHIELD at most 1.2 seconds after the drop. |
| [U-012](../U-012/TEST-PLAN.md) 2, 4 | The first screen allowed `app.screen` and blocked every permission without a piece. Placing the volume allowed `media.level`, and removing it blocked it again. |
| U-014 3, 4 | A second piece took the place where it was dropped, and the first one made room during the drag. A drag changed the order. Outside the tablet, the piece said **Remove** and went from both. |
| U-014 5, in part | Esc in the middle of a drag changed nothing. |
| U-014 6, in part, 8, 9, in part | F2 named a piece, and Ctrl with an arrow key moved it. The menu of a page renamed it. A new page showed on both. |
| U-012 5 to 8, U-014 7, 10 | A permission blocked in **Settings** put a lock on both. A click on the lock allowed it. **Undo** brought back the piece and its permission. The same screen and permissions came back after two restarts. |
| U-013 4 | 5, 12 and 24 pieces had the same rows on the PC and the SHIELD in portrait. 24 fit without scrolling. |
| U-013 6, 9, 10, in part | While a finger held the page, the screen changed only after it lifted. An open **Programs** stayed open during a change, and Back led to the new screen. In landscape the pieces stood side by side. |
| U-013 11 | A tap on the blocked volume offered **Ask the PC**. After **Don't allow** on the PC, the tablet said so and the lock stayed. |
| U-013 12 | **Sleep** asked first. **Cancel** sent nothing. |
| U-013 14, in part | With the program closed, the last screen stayed and its pieces were off. |
| [U-015](../U-015/TEST-PLAN.md) 2, in part | One call showed only Calculator and Notepad. The PC answered in 42 ms, and the tablet showed them within a second. A tap on Calculator opened it. |
| U-015 4 to 7, 9, in part | The answers listed the permissions that changed, and the log said **by the toolkit**. The undo worked. 25 pieces and an unknown piece were refused with one sentence and no change. With the program closed, the toolkit said to open it. |

The permissions from before were put back and the test screen was removed.

## Corrected while joining and checking

- The drawn tablet and the app had different rows for the same pieces. Both now use one rule, with the same table in the tests of both.
- A macro piece allowed only the macro and not its steps, so it stayed blocked. It now allows both.
- The pipe of the toolkit now refuses a logon over the network and has the user as its owner.
- Long names of small pieces were cut at a word without an ellipsis on the drawn tablet.

## Open

- The clock of the SHIELD was one hour ahead, because its Android still has the daylight saving time that Brazil ended in 2019. The piece **Clock** shows the time of the tablet.
- Claude Code itself with the toolkit, the notification and its undo, and another Windows user on the pipe.
- A page that follows the program in front, forgetting the pairing, and **Block everything** with the new screen.
- A program tapped while the PC is locked.
- The editor at 150 and 200 %, with Narrator and with a contrast theme. TalkBack, the high contrast theme and Wi-Fi on the SHIELD.
