# U-015 · A toolkit that lets Claude set up the screen test plan

Start with the joined Windows program of U-012 to U-015, the paired and connected SHIELD, and Claude Code on the PC. Note the pieces on the screen.

# | Step | Expected
---:|---|---
1 | Open **Settings → Claude**, choose **Copy**, paste the command in PowerShell and run it. Run `claude mcp list`. | `shieldbreaker` is listed and connected.
2 | Ask Claude to show only two programs that you have. | The tablet shows only those two within two seconds, both open, and Claude says that `app.screen` was allowed, if it was not before. A notification on the PC offers the undo.
3 | Click the notification. | The screen and the permissions from before.
4 | Ask Claude to add **Sleep** to the screen and to keep the rest. | The other pieces and names stay. Claude says that `pc.sleep` was allowed. The log says **by the toolkit**.
5 | Ask Claude to remove **Sleep**, then to undo that. | `pc.sleep` is blocked, then allowed again.
6 | Ask for a program that you don't have. | Claude says that it found none. Nothing changes.
7 | Ask Claude for a page with 25 pieces. | Claude says why it can't, with the sentence of the program or its limit. Nothing changes.
8 | Ask for a change, change the screen in the window, then click the notification. | The screen keeps your change, and a second notification says that nothing was undone.
9 | Choose **Exit** and ask Claude to read the screen. | Claude says to open ShieldBreaker.
10 | With the program open, run `claude mcp list` as another Windows user with the same command, or open the pipe there. | The screen can't be read or changed.
11 | Run `claude mcp remove --scope user shieldbreaker`. | The toolkit is gone from Claude Code.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `ScreenToolkitTests.WriteSaysWhatChangedAndWhichPermissions`, `ScreenPipeTests.AToolCallGoesThroughTheRealPipeToTheScreen` | 2
2 | `ScreenToolkitTests.ARefusedScreenGivesTheSentenceOfTheHostAndChangesNothing` | 6
3 | `ScreenToolkitTests.ARefusedScreenGivesTheSentenceOfTheHostAndChangesNothing` | 7
4 | `ScreenToolkitTests.TheNotificationUndoesOnlyWhileTheScreenIsStillTheOneOfTheToolkit` | 3, 8
5 | `ScreenPipeTests.TheRealProcessPassesACallOnAndSaysWhenTheProgramIsClosed` | 9
6 | `ScreenPipeTests.OnlyThisUserOnThisPcMayOpenIt` checks the access rules of the pipe. | 10
7 | `ScreenPipeTests.JunkAndAClientThatLeavesOrNeverReadsDoNoHarm`, `ScreenPipeTests.MuteClientsLeaveTheOthersServedAndAreDropped` | None
