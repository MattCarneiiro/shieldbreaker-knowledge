# MAC-006 · File and folder launch checks

The .NET 10 Release build passed all 111 Host tests, including 15 new target tests. Android Dev 0.21.0 built and passed all 103 tests. All ten action examples passed schema validation, and requests with slot 5, counter feedback or a path field failed it. Android lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

## Physical SHIELD and Windows

ShieldBreaker Dev was updated in place on the SHIELD Tablet K1 (API 24) and authenticated with its existing USB pairing. A temporary Host configuration listed a folder whose name contains a space, a text file and a batch file, all in a temporary directory.

| Check | Observed behavior |
| --- | --- |
| Startup | The Host loaded two targets and skipped slot 3 with a warning that programs and scripts are not allowed. `action.list` showed slots 1 and 2 as blocked, with their paths. |
| Editor | The editor listed **Open PC target 1** to **4**. Saving buttons for slots 1, 2 and 4 sent no requests. In landscape, the D-pad reached slot 4 and the dialog buttons stayed visible. |
| Folder | Slot 1 reported **Blocked** and the slot hint before its grant. After the grant, one tap reported **Launch requested** and File Explorer opened the folder. |
| File | After its grant, slot 2 reported **Launch requested** and Notepad opened the text file. |
| Empty slot | Slot 4 reported **Blocked**. `action.allow open.slot4` was rejected as an unknown command. |
| Revocation | After `action.revoke open.slot2`, the next tap reported **Blocked**. |
| Changed target | With the file moved away, a granted tap reported **Could not open**. After the file was restored, the next tap opened it. |
| Logging | The Host log named only the slot and kind for each request. Paths appeared only in `action.list`. |

The Host exited normally and the USB mapping was removed. The Explorer and Notepad windows opened by the test were closed. The test configuration, test files and test deck page were deleted, and the device rotation settings were restored.
