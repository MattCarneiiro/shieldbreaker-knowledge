# UI-009 · Visual identity checks

Checked on 2026-12-30 on the maintainer's PC with local builds. All 979 Host and 510 Android tests passed, with lint. The dev app also ran on the maintainer's SHIELD (Android 7.0), without a PC connected. The step numbers are those of the [test plan](TEST-PLAN.md).

| Step | Observed behavior |
| --- | --- |
| 1 | The tests drew 96 pictures of the app at 1200 × 1920 and 1920 × 1200, in both themes. They also check that each control on a screen has at least 48 dp. The texts were checked by eye. A name that the user typed ends with … when it needs more than two lines. |
| 2 | The dialogs that the tests open were drawn at the width of a phone, which is harder than a tablet. |
| 3 | Every window was drawn from the code of the program with invented data, on a desktop that nobody sees. |
| 4 | The contrast colors came from a switch in the test, not from Windows. |
| 5 | A test on each side compares the files or reads them directly. |
| 7 | The dev app 0.1.0 was updated, and its saved pages and theme stayed. With the permission of the maintainer, the app in use was then updated too. It kept its pairing and connected by itself. |
| 8 | Partly. Twelve quick taps on the touch test were all counted, at 5 ms for a typical frame and with 2 % of late frames. A piece that can't work says why. With the PC connected, Calculator, Notepad, volume and mute worked from the tablet. One finger only. |
| 9 | Partly, and the goal of no missed frame is not met. See the table below. The tablet was not turned. |
| 10 | Partly. No frame was drawn in 20 seconds without a touch. |

## Speed on the SHIELD

Measured with the frame statistics of Android and the same scripted touches. Late means more than 16.7 ms.

| Movement | First build | Final build |
| --- | --- | --- |
| Change places | 40 % late, 11 ms typical | 22 % late, 8 ms typical |
| Scroll Control | 54 % late, 18 ms typical | 40 % late, 14 ms typical |

The settings of Android itself had 37 % late frames in the same scroll. The pictures of the app fill the 50 MB that Android gives them on the GPU, so some are sent again when a place opens.

## Corrected during the checks

- The keyboard of the tablet covered the buttons of the dialog that renames a piece.
- With long labels, Android piled up the buttons of a dialog and they lost their width. They now have a row of their own, and a test measures them.
- Windows drew the buttons of the program itself in the dark mode. The flat style stops that.
- The windows ignored the scale of the screen, because the layout ran before it was known.
- A long permission was cut. It now takes a second line.
- The background, the seams and a second window color were painted again in each frame of a scroll. The first two are now kept as pictures and the third is gone. Tests check that these pictures follow the theme, the size and the light.
- Two messages on the tablet named a JSON file. They now name the page of the settings.

## Open

- The rest of steps 8 to 10, and steps 11 to 14. **Select all**, **Find**, the playback keys and a folder button were not seen to take effect. Only the maintainer can judge the feel of a touch.
- The late frames of step 9.
