# DEV-008 · Authorized tasks checks

Checked on 2026-12-27. All 297 Host and 200 Android tests passed on the integrated branch, which builds client 0.33.0. Android lint reported only the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing. The Host and the client came from the feature branch before integration. Projects, commands and servers were disposable test entries.

| Check | Observed behavior |
| --- | --- |
| Startup | The Host warned about the duplicate name, the batch argument with `&` and the missing file, and loaded the other eight entries. |
| Selection | Without a project the tablet asked for one. A project without tasks said so. Names appeared in file order. |
| Blocked and canceled | Nothing ran after **Cancel** or without `task.run`. |
| Result | A batch file with spaces in its path received `two words` as one argument and ran in the project folder. Another reported exit code 3. |
| Busy | A second run was refused while one was active. |
| `task.stop` | The tablet showed the run as stopped, and its `ping.exe` child was gone. |
| Host exit | `host.exit` removed the running child process. So did a forced end of the Host process, checked with the integrated DEV-013 build. |

## Not tested

A direct `.exe` entry, a folder renamed behind an open confirmation, closing the console window by hand and the 30-minute limit were not checked on hardware. The Host process was ended by force instead of closing its window. The file that the finished long task writes was not inspected.
