# U-005 · Mouse and keyboard test plan

The [report](REPORT.md) says what was seen and what is open.

Start with the Windows program, the paired SHIELD on the cable, an unlocked PC and an empty Notepad window. `input.mouse` and `input.keyboard` are off.

# | Step | Expected
---:|---|---
1 | Open **Mouse and keyboard** from **Home**, then from **Control**. | The same screen. Back returns to the place it came from.
2 | Look at the surface, then tap **Enter**. | Both show a lock and the tablet tells what to allow. Nothing happens on the PC.
3 | Allow both. Slide one finger slowly and quickly. | The pointer follows without a visible delay.
4 | Tap, tap with two fingers, slide two fingers over a long page. | A click, a right click and scrolling.
5 | Hold **Left button** and slide another finger over some text. | The text is selected, and the button is let go at the end.
6 | Send `Olá, ação! ☕` and a text of over 200 characters to Notepad. | The same text arrives whole.
7 | Use every piece of the keyboard. | The PC does what each one says.
8 | Point at the window of ShieldBreaker and tap. Then send a text while it is in front. | Nothing changes there, and the tablet tells why.
9 | Turn a permission off while the screen is open. | The next touch does nothing and tells why.
10 | Pull the cable while **Left button** is held. | The PC lets the button go within three seconds.
11 | Hold Ctrl on the PC and send a text. | It is refused, and the field keeps the text.
12 | Lock the PC and use the surface. | Nothing happens, or the tablet tells that the PC did not take it.
13 | Turn the tablet to landscape. Use both themes and TalkBack. | Everything is reachable, named and whole.
14 | Read the log of the PC. | It has the number of characters and never the text.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `InputScreenTest.oneFingerMovesAndATapClicks`, `RemoteActionsTest.aMovementEndsTheWaitOfTheWorkerAtOnce` | 3
2 | `RemoteInputTests.MovesScrollsAndClicks`, `InputScreenTest.twoFingersScrollOrClickRight` | 4
3 | `InputScreenTest.theLeftButtonStaysDownWithTheFinger`, `RemoteInputTests.HoldsTheButtonUntilItIsLetGoAndNeverTwice` | 5
4 | `RemoteInputTests.TypesEveryCharacterAsText` | 6
5 | `RemoteInputTests.PressesKeysAndChordsInOrder`, `InputScreenTest.everyKeyIsThere` | 7
6 | `InputScreenTest.aMissingPermissionShowsALockUntilThePcAccepts` | 2, 9
7 | `RemoteInputTests.NeverActsOnTheWindowsOfTheProgramItself` | 8
8 | `RemoteInputTests.LetsTheButtonGoWhenTheTabletIsSilentOrTheHostEnds` | 10
9 | `InputScreenTest.sendsATextInPartsAndEmptiesTheField`, `InputScreenTest.keepsTheTextThatThePcDidNotType` | 6, 11
