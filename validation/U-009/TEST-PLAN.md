# U-009 · Ask for a permission from the tablet test plan

Start with the Windows program, the paired SHIELD on the cable, an unlocked PC and an empty Notepad window. All permissions are blocked.

# | Step | Expected
---:|---|---
1 | On the PC, type in Notepad. On the tablet, tap a blocked media key in **Control**, then **Ask the PC**. Keep typing. | The window shows near the clock, above Notepad. The typing goes on in Notepad. The tablet says **Answer on the PC**.
2 | While it waits, press Enter and Space in Notepad several times. | Nothing is allowed.
3 | Click **Allow**. | The tablet says it is allowed and the lock goes. Nothing plays by itself. The program shows the switch on, and after a restart it is still on.
4 | Tap the key again. | The PC does it.
5 | Block everything. Ask again and click **Don't allow**. Ask once more at once. | The tablet says the PC didn't allow it. The second time no window shows.
6 | After a minute, ask and close the window with its X. | The same as **Don't allow**.
7 | Ask and wait without answering. | After a minute the window goes and the tablet says so.
8 | Ask and tap **Cancel**. Then ask and pull the cable. | Each time the window goes within a few seconds and nothing is allowed.
9 | Allow only the mouse. Ask for the keyboard, then slide a finger and tap on the tablet while the window is open. | The pointer doesn't move and nothing is clicked. The tablet keeps saying **Answer on the PC**.
10 | Open **Containers** in **All tools** while `docker.read` is blocked, and tap **Ask the PC** in the dialog. | The window asks for the containers.
11 | Ask for a script slot. | The window names the script and its risk.
12 | Ask, then turn the switch of that permission on in the program. | The window goes and the tablet says it is allowed.
13 | Lock the PC and ask. | The tablet says it can't ask now.
14 | Refuse three questions in a row and ask again. Restart the Host. | No window shows until the restart.
15 | Run the console Host and ask. | It prints the command. After the command the tablet says it is allowed.
16 | Read the log of the PC. | It has each question and answer.
17 | Put the pointer where **Allow** shows, ask from the tablet and click without moving. | Nothing is allowed. After the pointer leaves the button and returns, it can be pressed.
18 | Turn the tablet to landscape. Use both themes, Portuguese and TalkBack. Use the window with a screen reader. | Everything is reachable, named and whole.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `PermissionAskTest.aRefusedTapOffersToAskAndAYesOnlyTakesTheLockAway`, `GrantAsksTests.TheTabletOnlyAsksAndThePcAllows` | 1
2 | `GrantAskFlowTests.TheTabletAsksAndOnlyThePcAllows` | 3, 4
3 | `GrantAsksTests.ANoHoldsTheSamePermissionForAMinute` | 5, 6
4 | `GrantAsksTests.ThreeNoInARowStopTheQuestionsUntilTheHostStartsAgain` | 14
5 | None. The window is checked by hand. | 2, 17
6 | `GrantAsksTests.WhileAQuestionIsOpenTheTabletTouchesNothingOnThePc`, `GrantAsksTests.AWindowOfThisProcessCountsAsItsOwn` | 9
7 | `GrantAsksTests.AQuestionEndsWhenTheTabletStopsAsking`, `GrantAsksTests.AQuestionEndsAfterAMinuteAndDoesNotOpenAgainByItself`, `GrantAskFlowTests.AQuestionEndsWithTheConnectionAndTheConsoleCanAllow`, `PermissionAskTest.cancelStopsAskingAndADoubleTapDoesNotCancel` | 7, 8
8 | `PermissionAskTest.aBlockedToolOffersToAskInItsDialog`, `PermissionAskTest.mouseAndKeysAsksAndUnlocksAtOnce` | 9, 10
9 | `GrantAsksTests.TheConsoleSaysWhichCommandAllows` | 15
