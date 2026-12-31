# U-014 · Put the screen together on the PC test plan

Start with the Windows program, the paired SHIELD on the cable and an empty screen.

# | Step | Expected
---:|---|---
1 | Open the program. | The pieces at the left, an empty tablet at the right with **Drag something here** and the starts **Code**, **Music** and **This PC**.
2 | Drag Notepad onto the tablet. | It fills the drawn tablet and the SHIELD within two seconds, and a tap opens it.
3 | Drag a second program before and then after it. | The other piece makes room while you drag. The order of the drop stays, on both.
4 | Drag a piece inside the tablet, then out of it. | The order changes. Outside, the held piece says **Remove**, and it goes from both.
5 | Start a drag and press Esc. Start another and drop a new piece outside the tablet. | Nothing changes, and the window stays open.
6 | With only the keyboard, search for part of a program name, press Enter, move the piece with Ctrl and an arrow key, name it with F2 and press Delete. | The same results as with the mouse.
7 | Choose **Undo** and press Ctrl+Z after other changes. | The screen before the last change.
8 | Add a page, name it, move it and delete it. | The tabs and the tablet follow.
9 | Right click a piece and give it a name. | The tablet shows the name. An empty name brings back the usual one.
10 | Block a permission of a piece in **Settings → Permissions**, then click its lock. | A lock shows on the drawn tablet and the SHIELD. The click allows it.
11 | On an empty screen, choose each start. | Only pieces that exist on this PC.
12 | Drag quickly over a page with many pieces at 200 %. | No flicker and no delay.
13 | Make the window as small as it goes, then full screen, at 100, 150 and 200 %. | Nothing is cut off.
14 | Use Narrator and a contrast theme. | Each piece has a name, a state and a position, and every text is readable.
15 | Open **Settings**. Change Wi-Fi and the start with Windows and read the log. | They work as before.
16 | Remove the pairing, then open the program with the console Host running. | Without a pairing you can still put the screen together. With another Host, the window says why and takes no change.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `ScreenEditsTests`, `ScreenTilesTests` | 2
2 | `ScreenEditsTests.PiecesAreAddedMovedAndRemovedInOrder` | 3
3 | `ScreenEditsTests.PiecesAreAddedMovedAndRemovedInOrder` | 4
4 | None | 6
5 | `ScreenEditsTests.TheSearchIgnoresCaseAndAccentsAndPutsProgramsLast` | 6
6 | `ScreenSessionTests.AChangeElsewhereShowsAndUndoBringsBack` | 7
7 | None | 13
8 | None | 14
