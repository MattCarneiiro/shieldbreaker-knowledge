# U-006 · Open any program of the PC test plan

Nothing was checked on the PC or on the SHIELD yet. The automated tests use a false Start menu and open nothing.

Start with the Windows program, the paired SHIELD on the cable and an unlocked PC. `app.open` is off.

# | Step | Expected
---:|---|---
1 | Open **Programs** from **Home**, then from **Control**. | The same screen. Back returns to the place it came from.
2 | Look at the screen with `app.open` off. | A lock on the pieces that lead here and the words to allow it. No names.
3 | Allow `app.open` and tap **Try again**. | Reading, then the programs. The locks go away.
4 | Compare the list with the Start menu of the PC. | Classic and Store programs are there. No web links, documents, help, uninstallers or ShieldBreaker. Note what is missing or should not be there.
5 | Search with two letters, with accents and without, and clear the search. | The right programs, names that start with the text first.
6 | Open a classic program, a Store program and a game. | Each opens, the keyboard closes, the tablet says so and the log has the name.
7 | Open a program that asks for an administrator. Decline on the PC. | The tablet says that it opened. Nothing starts.
8 | Look where the windows open while another window is in front. | Note which programs stay behind it.
9 | Long press to pin, then unpin. Do the same with TalkBack and its actions menu. | **Pinned** changes at once.
10 | Pin, close the app and open it again. | The pinned programs are still there.
11 | Pin a program and uninstall it. Wait five minutes, open the screen, go back and open it again. | It stays, dimmed, and a tap tells why.
12 | Install a program. Wait five minutes, open the screen, go back and open it again. | It is in the list.
13 | Lock the PC and tap a program. | Nothing starts, and the tablet tells why.
14 | Turn `app.open` off while the screen is open and tap a program. | Nothing starts, and a lock shows.
15 | Disconnect and open **Programs**. | Only the pinned programs, and **Connect**.
16 | Scroll the whole list quickly on the SHIELD. | It stays smooth, and the first letters are readable.
17 | Turn the tablet to landscape and use both themes. | Everything is reachable, named and whole.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `ProgramsScreenTest.aMissingPermissionShowsALockUntilThePcAccepts`, `ProgramsTests` | 2
2 | `ProgramsScreenTest.waitsForThePcAndReadsTheListInPages`, `ProgramsTests` | 3
3 | `ProgramsTests` | 4
4 | `ProgramsRequestTest.searchIgnoresAccentsAndCapitalsAndPutsTheStartFirst`, `ProgramsScreenTest.searchesWithoutAccentsAndCapitals` | 5
5 | `ProgramsScreenTest.opensOneProgramAtATimeAndPutsTheKeyboardAway`, `ProgramsTests` | 6
6 | `ProgramsScreenTest.pinsStayOnTheTabletAndAGoneOneIsDimmed` | 10
7 | `ProgramsScreenTest.pinsStayOnTheTabletAndAGoneOneIsDimmed` | 11
8 | `ProgramsTests`, `ProgramsScreenTest.opensOneProgramAtATimeAndPutsTheKeyboardAway` | 13
9 | `ProgramsScreenTest.hundredsOfProgramsMakeOnlyTheRowsOnTheScreen` | 16
10 | `ProgramsScreenTest.withoutAConnectionOnlyThePinnedShow` | 15
