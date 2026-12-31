# EP-U · Control of the PC checks

Checked on 2026-12-31 with local builds, on the maintainer's PC and the SHIELD Tablet K1 (API 24, Portuguese) over USB. The program and the app of U-005 were replaced by the joined version of U-006 to U-011. The step numbers are those of the test plan of each task.

The PC was unlocked at the start and locked later. The steps that need an unlocked PC are open.

| Task and step | Observed behavior |
| --- | --- |
| Update | The pairing and the 12 permissions that were allowed stayed. The tablet connected by itself. |
| [U-011](../U-011/TEST-PLAN.md), ask | A tap on **Pedir ao PC** opened the window near the clock with the permission and its risk. The maintainer allowed `media.level` after 6 seconds and `app.open` after 38 seconds. Both functions worked at once. |
| U-011, no answer | A question for `pc.status` ended after 60 seconds. The tablet said that nobody answered. |
| [U-006](../U-006/TEST-PLAN.md), list and search | The programs of the Start menu showed in Portuguese order. `paint` found Paint, and `calc` found the calculators. |
| U-006, open | Paint, a classic program, and Calculator, from the Store, opened on the PC. |
| U-006, pin | Holding Calculator pinned it at the top. Holding it again removed it. |
| U-006, scrolling | 7.9 % of 379 frames were late while the list moved. |
| [U-007](../U-007/TEST-PLAN.md) 3, 4 | The bar showed 98, as Windows did. While a finger moved it, Windows went from 98 to 49. |
| U-007, mute | Mute and sound changed on the PC at each tap. Muting kept the level. |
| U-007 6, 7 | A change on the PC showed on the tablet after about 3 seconds. **Volume up** moved the bar at once. |
| U-007 15, in part | With the PC locked, **Desktop**, **Task view** and **Screenshot** were refused, and the tablet said to unlock the PC. **Lock** was accepted. It was already locked. |
| U-007 16, in part | **Sleep** asked first. **Cancel** sent nothing. The PC was locked. |
| [U-010](../U-010/TEST-PLAN.md) 1 to 3, 6 | The gauges had a lock before the grant and values after it. Memory 65 % and disk 88 % matched Windows. The battery of the laptop showed. |
| [U-008](../U-008/TEST-PLAN.md) 1, 2, 5, 8 | Blocked slots showed their number and no name. After the grant they showed the name of the folder, the file, the script and the macro. A blocked slot lost its name again within a few seconds. Empty slots did not show. |
| U-008, run | The folder opened, the script ran and the macro opened Calculator. |
| U-008 11 | After **Disconnect**, the names of the app came back. |
| [U-009](../U-009/TEST-PLAN.md) | Home, Control, Programs and the messages showed in Portuguese, in portrait. Control and Programs were whole in landscape. |

The programs, the volume and the slots that the checks changed were put back.

## Corrected during the checks

- After the tablet turned, Back in **Programs** or **Mouse & keys** led to **Home**, also when the screen was opened from **Control**. The app now remembers the place. On the SHIELD, Back in **Programs** then led to **Control** after a turn.

## Open

- **Desktop**, **Task view** and **Screenshot** on an unlocked PC, **Screen off**, **Lock** from an unlocked PC, and **Sleep** with the wake after it.
- This laptop has only Modern Standby (S0). Windows can put such a PC to sleep when its screen goes off, so **Screen off** may end the connection. Nobody has tried it yet.
- The cable came off once. After it was back, Windows saw the tablet, but the running `adb` server did not. Its log had `read failed`. One restart of the server did not help, and a second one with `ADB_LIBUSB=0` did. It is not known which of the two made the difference. The program waited and then connected by itself. The user guide describes the restart, and the program does not do it.
- A press on **Don't allow** and **Cancel** of a question, TalkBack, the high contrast theme and Wi-Fi on the SHIELD.
