# MAC-009 · Conditional macro checks

The .NET 10 Release build passed all 133 Host tests, including 7 new tests. The macro test classes passed ten more runs in a row. The Android client and contracts are unchanged, so their checks were not repeated.

The first test run found that a nested condition discarded the whole macro file. The loader now skips only that macro. One new test also depended on timing and was rewritten with a controlled pause.

## Physical SHIELD and Windows

ShieldBreaker Dev 0.23.0 was already installed on the SHIELD Tablet K1 (API 24) and used its existing USB pairing.

| Check | Observed behavior |
| --- | --- |
| Startup | The Host loaded macros 1 to 3 and skipped macro 4, which had a nested condition. |
| Grants in both branches | With only `app.calculator` granted, the tap reported **Could not run**. The console listed `app.notepad` as the missing grant. |
| Path condition | While the file was missing, the `else` branch opened Notepad. After it was created, the `then` branch opened Calculator. |
| Process condition | Without a `ping` process, the `else` branch reset the counter. While one ran, the `then` branch incremented it. After it stopped, the `else` branch ran again. |
| Time condition | A window that included the current time ran the `then` branch. Other windows were covered by Host tests only. |

The Host exited normally and the USB mapping was removed. The test process, configuration, files and deck page were removed. All Calculator and Notepad windows opened by the test were closed, including a Calculator window left from the MAC-008 check.
