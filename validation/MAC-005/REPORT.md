# MAC-005 · Application launch checks

The .NET 10 Release build passed all 96 Host tests with simulated application starts. Android Dev 0.20.0 built and passed all 101 tests. All eight action fixtures passed schema validation. Android lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

## Physical SHIELD and Windows

ShieldBreaker Dev was updated in place on the SHIELD Tablet K1 (API 24) and authenticated with its existing USB pairing. Two test buttons for Notepad and Calculator were saved. After force-stopping and reopening Dev, both returned on the selected page and were disabled while disconnected.

| Check | Observed behavior |
| --- | --- |
| Default and independent grants | Notepad was blocked before a grant. Calculator stayed blocked after only Notepad was granted. |
| Notepad | One tap reported **Launch requested**. Windows showed a distinct, blank Notepad window alongside the existing window. |
| Calculator | After its own grant, one tap reported **Launch requested** and Windows showed a new Calculator window. |
| Revocation | Both buttons reported **Blocked** after their grants were revoked. |
| Session and cleanup | The Host logged exactly one accepted launch per app in one USB session and exited normally. The USB mapping and test page were removed, and the prior page selection was restored. The two test windows were closed and the previously open Notepad window remained. |

The test driver's redirected temporary log stayed open until the launched windows closed. The cleanup step initially returned an error after the launch and USB checks had passed. The log was removed after closing the two test windows.
