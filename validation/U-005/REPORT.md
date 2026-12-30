# U-005 · Mouse and keyboard checks

Checked on 2026-12-30 with local builds. All 1016 Host and 536 Android tests passed, with lint. The tests replace the mouse and the keyboard of Windows, so they never moved or typed anything on the PC. The step numbers are those of the [test plan](TEST-PLAN.md).

| Step | Observed behavior |
| --- | --- |
| 1 | The tests open the screen from both places and go back. |
| 13, in part | The tests drew the screen at 1200 × 1920 and 1920 × 1200, in both themes. The pictures were checked by eye. |

## Corrected during the checks

- In landscape **Alt+Tab** broke in two lines and the names of the arrows touched the edge. The key is now **Switch**, and the arrows have no visible name.
- In portrait the title of the screen was cut. It is now **Mouse & keys**.
- With the mouse blocked, holding **Left button** showed the refusal again twice in each second.

## Open

- Steps 2 to 12 and 14, and the rest of 13, with the SHIELD and an unlocked PC. The delay of the pointer was not measured.
- With the console Host, the tablet can type in the terminal of the Host. The security page says so.
- While a developer tool waits for a slow answer, such as Docker, the mouse waits too. A held button is then released by the PC.
