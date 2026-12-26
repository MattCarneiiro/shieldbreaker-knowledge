# MAC-007 · Authorized script checks

The .NET 10 Release build passed all 119 Host tests, including 8 new script tests. Android Dev 0.22.0 built and passed all 105 tests. All twelve action examples passed schema validation. Requests with launch feedback, slot 5, extra arguments or a target ID with script feedback failed it. Android lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

The first Host test run found that a configuration file with a UTF-8 byte order mark loaded nothing. Windows PowerShell 5.1 writes that mark. Both loaders were fixed before the device check.

## Physical SHIELD and Windows

ShieldBreaker Dev was updated in place on the SHIELD Tablet K1 (API 24) and authenticated with its existing USB pairing. Windows PowerShell 5.1 wrote a temporary configuration with a byte order mark. It pinned a PowerShell script that writes a marker file, a batch script with a space in its name that waits about 14 seconds and exits with code 7, and a script changed after hashing. The PC execution policy was RemoteSigned for the current user and was not changed.

| Check | Observed behavior |
| --- | --- |
| Startup | The Host loaded two scripts and skipped slot 3 because its file no longer matched the pinned SHA-256. |
| Editor | The editor listed **Run PC script 1** to **4**. Saving three buttons sent no requests. In landscape, the D-pad scrolled to the last option and the dialog buttons stayed visible. |
| PowerShell | Slot 1 reported **Blocked** and the pin hint before its grant. After the grant, one tap reported **Script started**. The marker file appeared, and the console printed exit code 0. |
| Empty slot | Slot 4 reported **Blocked**. |
| One run per slot | A second tap on the running batch slot reported **Could not run**. The console logged that slot 2 was still running. |
| Lock during a run | While the batch script ran, writing, renaming and deleting the file all failed as busy, and its content stayed unchanged. The console printed exit code 7 when it ended, and the file was readable again. |
| Changed script | After a line was appended to the PowerShell script, a tap reported **Could not run**. The console said the file no longer matched its SHA-256, and no marker was written. After the original was restored, the next tap ran it. |
| Revocation | After `action.revoke script.slot1`, the next tap reported **Blocked**. |

The first lock attempt ran after the batch script had already finished, because reading the screen takes several seconds. That write and rename succeeded on the released file. The script was restored, its hash matched again, and the lock check was repeated right after the tap.

The Host exited normally and the USB mapping was removed. The test configuration, scripts and test deck page were deleted, and the device rotation settings were restored.
