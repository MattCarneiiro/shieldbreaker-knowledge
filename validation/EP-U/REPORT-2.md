# EP-U · Control of the PC checks

Checked on 2026-12-31 with local builds, on the maintainer's PC and the SHIELD Tablet K1 (API 24, Portuguese) over USB. The program and the app of U-005 were replaced by the joined version of U-006 to U-011. The step numbers are those of the test plan of each task.

The PC was locked for a part of the checks and unlocked for the shortcuts. The PC is a laptop that has only Modern Standby (S0).

| Task and step | Observed behavior |
| --- | --- |
| Update | The pairing and the 12 permissions that were allowed stayed. The tablet connected by itself. |
| [U-009](../U-009/TEST-PLAN.md), ask | A tap on **Pedir ao PC** opened the window near the clock with the permission and its risk. The maintainer allowed `media.level` after 6 seconds and `app.open` after 38 seconds. Both functions worked at once. |
| U-009, no answer | A question for `pc.status` ended after 60 seconds. The tablet said that nobody answered. |
| [U-006](../U-006/TEST-PLAN.md), list and search | The programs of the Start menu showed in Portuguese order. `paint` found Paint, and `calc` found the calculators. |
| U-006, open | Paint, a classic program, and Calculator, from the Store, opened on the PC. |
| U-006, pin | Holding Calculator pinned it at the top. Holding it again removed it. |
| U-006, scrolling | 7.9 % of 379 frames were late while the list moved. |
| [U-007](../U-007/TEST-PLAN.md) 3, 4 | The bar showed 98, as Windows did. While a finger moved it, Windows went from 98 to 49. |
| U-007, mute | Mute and sound changed on the PC at each tap. Muting kept the level. |
| U-007 6, 7 | A change on the PC showed on the tablet after about 3 seconds. **Volume up** moved the bar at once. |
| U-007 15, in part | With the PC locked, **Desktop**, **Task view** and **Screenshot** were refused, and the tablet said to unlock the PC. **Lock** was accepted. It was already locked. |
| U-007 16, in part | **Sleep** asked first. **Cancel** sent nothing. The PC was locked. |
| U-007 11, 12 | On the unlocked PC, **Desktop** showed the desktop and a second tap brought the windows back. **Task view** opened and closed. **Screenshot** saved a new picture. |
| U-007 14 | **Screen off** failed. The screen went off and Windows put the PC to sleep in the same second, two times. It slept until somebody woke it. Holding the PC awake with a power request did not change that. |
| U-007 15 | **Lock** locked the unlocked PC. |
| U-007 17 | The first build did not sleep, and Windows refused the request. The corrected build slept within two seconds and stayed asleep for 91 seconds, until it was woken. The tablet did not come back by itself. See the corrections. |
| [U-010](../U-010/TEST-PLAN.md) 1 to 3, 6 | The gauges had a lock before the grant and values after it. Memory 65 % and disk 88 % matched Windows. The battery of the laptop showed. |
| [U-008](../U-008/TEST-PLAN.md) 1, 2, 5, 8 | Blocked slots showed their number and no name. After the grant they showed the name of the folder, the file, the script and the macro. A blocked slot lost its name again within a few seconds. Empty slots did not show. |
| U-008, run | The folder opened, the script ran and the macro opened Calculator. |
| U-008 11 | After **Disconnect**, the names of the app came back. |
| [U-011](../U-011/TEST-PLAN.md) | Home, Control, Programs and the messages showed in Portuguese, in portrait. Control and Programs were whole in landscape. |

The programs, the volume and the slots that the checks changed were put back.

## Corrected during the checks

- After the tablet turned, Back in **Programs** or **Mouse & keys** led to **Home**, also when the screen was opened from **Control**. The app now remembers the place. On the SHIELD, Back in **Programs** then led to **Control** after a turn.
- **Sleep** did nothing on a PC with Modern Standby, although the tablet said that the PC was going to sleep. The Host now turns the screen off there, which makes Windows sleep.
- After the cable was out or the PC slept, the running `adb` server often missed the tablet that Windows saw. The program now restarts `adb` up to three times in that case, and only when `adb` lists no other device. After the sleep it did so twice and `adb` found the tablet, but as not allowed. One more restart by hand brought the connection back without an answer on the tablet. The program now also does that one. This last step has only automated tests.

- **Screen off** is gone from the app, the Host and the permissions, by decision of the maintainer. **Sleep** does the same on this PC and asks first.

## Open

- **Desktop** with a key held on the PC, and **Sleep** and the other pieces on a page and in a macro.
- One Host test, `EveryRegisteredRequestNeedsItsGrantAndRefusesAnythingElse`, failed once in a full run while the PC was busy. It passed in all later runs, and the cause is unknown.
- A press on **Don't allow** and **Cancel** of a question, TalkBack, the high contrast theme and Wi-Fi on the SHIELD.
