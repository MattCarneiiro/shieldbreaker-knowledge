# UI-009 · Visual identity checks

Checked on 2026-12-30 on the maintainer's PC with local builds. All 979 Host and 508 Android tests passed, with lint. Nothing ran on the SHIELD yet. The step numbers are those of the [test plan](TEST-PLAN.md).

| Step | Observed behavior |
| --- | --- |
| 1 | The tests drew 96 pictures of the app at 1200 × 1920 and 1920 × 1200, in both themes. They also check that each control on a screen has at least 48 dp. The texts were checked by eye. A name that the user typed ends with … when it needs more than two lines. |
| 2 | The dialogs that the tests open were drawn at the width of a phone, which is harder than a tablet. |
| 3 | Every window was drawn from the code of the program with invented data, on a desktop that nobody sees. |
| 4 | The contrast colors came from a switch in the test, not from Windows. |
| 5 | A test on each side compares the files or reads them directly. |

## Corrected during the checks

- With long labels, Android piled up the buttons of a dialog and they lost their width. They now have a row of their own, and a test measures them.
- Windows drew the buttons of the program itself in the dark mode. The flat style stops that.
- The windows ignored the scale of the screen, because the layout ran before it was known.
- A long permission was cut. It now takes a second line.
- Two messages on the tablet named a JSON file. They now name the page of the settings.

## Open

- Steps 7 to 14. The feel of a touch, the speed on the Tegra K1 and the use of the battery can only be seen on the tablet.
- The first installation over the version in use needs the permission of the maintainer.
