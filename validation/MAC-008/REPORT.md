# MAC-008 · Sequential macro checks

The .NET 10 Release build passed all 126 Host tests, including 7 new macro tests. The macro and script test classes passed ten more runs in a row. Android Dev 0.23.0 built and passed all 107 tests. All fourteen action examples passed schema validation. Requests with script feedback, slot 5, a steps field or a script ID with macro feedback failed it. Android lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

## Physical SHIELD and Windows

ShieldBreaker Dev was updated in place on the SHIELD Tablet K1 (API 24) and authenticated with its existing USB pairing. Windows PowerShell 5.1 wrote a temporary macro configuration with a byte order mark. No target or script configuration was present.

| Check | Observed behavior |
| --- | --- |
| Startup | The Host loaded macros 1 and 2. It skipped macro 3 because `script.slot1` was not defined. `action.list` showed each macro's steps. |
| Editor | The editor listed **Run PC macro 1** to **4**. Saving three buttons sent no requests. In landscape, the D-pad scrolled to the last of 18 options and the dialog buttons stayed visible. |
| Macro grant | Slot 1 reported **Blocked** and the macro hint before its grant. |
| Step grants | With only `macro.slot1` granted, the tap reported **Could not run**. The console listed `app.calculator` and `app.notepad` as missing grants, and nothing opened. |
| Full run | After both grants, one tap reported **Macro started**. The console logged step 1 and step 3 and then finished. Windows started Calculator at 20:40:27.7 and Notepad at 20:40:29.1. |
| Empty slot | Slot 4 reported **Blocked**. |
| One at a time | During macro 2's 6-second pause, a tap on slot 1 reported **Could not run**, and the console said macro 2 was still running. |
| Revocation during a pause | After `action.revoke counter.increment`, macro 2 stopped at step 3 as blocked. |

The Host exited normally and the USB mapping was removed. The Notepad window opened by the test was closed. The Calculator window was left open by mistake and closed later, during the MAC-009 cleanup. Windows hosts Calculator's window in another process, so the first cleanup check missed it. The test configuration and deck page were deleted, and the device rotation settings were restored.
