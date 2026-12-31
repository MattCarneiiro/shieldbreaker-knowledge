# U-005 · Mouse and keyboard checks

Checked on 2026-12-30 with local builds, on the maintainer's PC and the SHIELD Tablet K1 (API 24) over USB. All 1017 Host and 536 Android tests passed, with lint. The tests replace the mouse and the keyboard of Windows, so they never moved or typed anything on the PC. The step numbers are those of the [test plan](TEST-PLAN.md).

| Step | Observed behavior |
| --- | --- |
| 1, in part | The screen opened from **Home** on the SHIELD. The tests open it from both places and go back. |
| 2 | With the mouse blocked, the surface showed a lock and the bar said what to allow. The pointer of the PC stayed where it was. |
| 3, in part | After the grant, the pointer moved with the finger. The PC turned out to be locked, so nothing more was tried. |
| 12 | A text was refused and stayed in the field. The first build still accepted the mouse on the picture of the lock screen. With the final build, the tablet asked to unlock the PC as soon as the screen opened. |
| 13, in part | The tests drew the screen at 1200 × 1920 and 1920 × 1200, in both themes. The pictures were checked by eye. |

## Corrected during the checks

- In landscape **Alt+Tab** broke in two lines and the names of the arrows touched the edge. The key is now **Switch**, and the arrows have no visible name.
- In portrait the title of the screen was cut. It is now **Mouse & keys**.
- With the mouse blocked, holding **Left button** showed the refusal again twice in each second.

- After the grant, the bar kept saying that the mouse was blocked. It now goes away when the PC accepts.
- Windows accepts the mouse for the picture of the lock screen, so the tablet showed no refusal there. The Host now asks Windows whether the PC is locked.

## Open

- Steps 4 to 11 and 14, and the rest of 1, 3 and 13, with an unlocked PC. The warning that goes away after a grant was only seen in the tests. The delay of the pointer was not measured.
- With the console Host, the tablet can type in the terminal of the Host. The security page says so.
- While a developer tool waits for a slow answer, such as Docker, the mouse waits too. A held button is then released by the PC.
