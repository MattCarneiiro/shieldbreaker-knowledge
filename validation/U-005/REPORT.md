# U-005 · Mouse and keyboard checks

Checked on 2026-12-30 with local builds, on the maintainer's PC and the SHIELD Tablet K1 (API 24) over USB. All 1018 Host and 538 Android tests passed, with lint. The tests replace the mouse and the keyboard of Windows, so they never moved or typed anything on the PC. The step numbers are those of the [test plan](TEST-PLAN.md).

| Step | Observed behavior |
| --- | --- |
| 1, in part | The screen opened from **Home** on the SHIELD and Back returned there. The tests open it from both places. |
| 2 | With the mouse blocked, the surface showed a lock and the bar said what to allow. The pointer of the PC stayed where it was. |
| 3 | The pointer followed the finger. It moved every 17 ms, which is the pace of the screen of the tablet. |
| 4 | A tap clicked, two quick taps selected a word, two fingers clicked right, and two fingers scrolled both ways. |
| 5 | **Left button** and a second finger selected 16 characters. The button was let go when the finger left. |
| 6 | Accents and an emoji from the keyboard of the tablet arrived as written. A text of 299 characters arrived whole, in two parts. |
| 7 | All 16 keys did what they say. |
| 8 | A click, a scroll and **Enter** for the window of ShieldBreaker were refused with the reason. **Switch** left the window, and the bar went away. |
| 9 | The mouse was turned off while the screen was open. The next movement was refused, and it worked again after the grant came back. |
| 10, in part | The app was closed while **Left button** was held. The PC let the button go 1.6 seconds later. The cable was not pulled. |
| 11 | With Ctrl held on the PC, a text was refused and stayed in the field. |
| 12 | A text was refused and stayed in the field. The first build still accepted the mouse on the picture of the lock screen. The corrected build asked to unlock the PC as soon as the screen opened. |
| 13, in part | The screen was whole in portrait and landscape on the SHIELD, with the keyboard of the tablet open and closed. The tests drew both themes. |
| 14 | The log had the number of characters and no text. |

A test window took the clicks and the text of steps 4 to 7, not Notepad. `adb` made the touches, so nobody judged the feel of the pointer yet.

## Corrected during the checks

- In landscape **Alt+Tab** broke in two lines and the names of the arrows touched the edge. The key is now **Switch**, and the arrows have no visible name.
- In portrait the title of the screen was cut. It is now **Mouse & keys**.
- With the mouse blocked, holding **Left button** showed the refusal again twice in each second.
- After the grant, the bar kept saying that the mouse was blocked. It now goes away when the PC accepts.
- Windows accepts the mouse for the picture of the lock screen, so the tablet showed no refusal there. The Host now asks Windows whether the PC is locked.
- The pointer moved only every 43 ms. The Host wrote each answer in two pieces, and the second one waited for the tablet to confirm the first. All other requests waited too. It now writes one piece, and neither side holds small messages back.
- **Switch** could bring the window of ShieldBreaker to the front, and then no key left it. **Switch** and **Start** now work there.
- Turning the tablet opened its keyboard, and in landscape the places of the app then overlapped. The keyboard stays closed, and the places give their room to it.

## Open

- The pulled cable of step 10, and TalkBack and the high contrast theme of step 13 on the SHIELD.
- How the pointer feels in the hand. Windows adds its own acceleration.
- With the console Host, the tablet can type in the terminal of the Host. The security page says so.
- While a developer tool waits for a slow answer, such as Docker, the mouse waits too. A held button is then released by the PC.
