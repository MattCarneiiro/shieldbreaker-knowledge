# U-008 · Buttons named after what they do test plan

Start with the Windows program of this version and the paired SHIELD. In **Settings → Files and scripts**, fill **Open PC target** slot 1 with a folder and slot 2 with a file, and **Run PC script** slot 1 with a script. Leave the other slots empty. Keep no `macros.json`. Block every slot.

# | Step | Expected
---:|---|---
1 | Connect and open **Control**. | Two targets and one script, each with a lock and a name such as **Target 1**. **Macros** says to create one in **Settings → Macros and pages**.
2 | Allow the three slots on the PC. | Within a few seconds they show the folder name, the file name and the script name without its extension. No path is shown.
3 | Open **+**. | The same names. No empty slot.
4 | Put all three on a page. | The buttons have the names of the PC.
5 | Block one of them. | Its button shows **Target** or **Script** and its number again, with a lock.
6 | Edit a button, type a name and save. Look at **Control**. | That name is used in both places, with the slot under it.
7 | Choose **Layout** and save the layout to a file. Open the file. | It has no file, folder or script name of the PC.
8 | Remove the file of slot 2 in the Windows program. | The slot leaves **Control** and **+**. The button on the page is dimmed, and a tap says it is empty.
9 | Add a macro with `"name": "Start the day"` to `macros.json`, apply the files and allow it. | **Control** shows **Start the day**.
10 | Change the name in `macros.json` and apply the files. | The tablet shows the new name, and the macro stays allowed.
11 | Disconnect. | The buttons of the page and **Control** show the names of the app again.
12 | Use portrait and landscape, both themes and TalkBack with a long file name. | Nothing is cut off or on top of something else, and each button is named.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `SlotNamesTest.controlAndTheCatalogueCallTheSlotsAsThePcDoesAndHideTheEmptyOnes`, `SlotNamesTests.ListsTheFilledSlotsAndNamesOnlyTheAllowedOnes` | 2, 3
2 | `SlotNamesTests.ListsTheFilledSlotsAndNamesOnlyTheAllowedOnes`, `SlotNamesTest.asksAgainWhenTheGrantsChange` | 5
3 | `SlotNamesTest.controlAndTheCatalogueCallTheSlotsAsThePcDoesAndHideTheEmptyOnes` | 1, 8
4 | `SlotNamesTest.controlAndTheCatalogueCallTheSlotsAsThePcDoesAndHideTheEmptyOnes` | 1
5 | `SlotNamesTest.aButtonOfAnEmptySlotStaysDimmedAndSaysWhy` | 8
6 | `SlotNamesTest.theNameOfTheUserComesFirst` | 6
7 | `SlotNamesTest.aButtonShowsTheNameOfThePcAndTheLayoutNeverHoldsIt`, `SlotNamesTest.anOfferedNameIsNoNameOfTheUserAfterTheConnectionIsLost` | 7
8 | `SlotNamesTests.AMacroMayHaveAName`, `SlotNamesTests.ANameKeepsTheGrantOfTheMacro` | 9, 10
9 | `SlotNamesTest.controlAndTheCatalogueCallTheSlotsAsThePcDoesAndHideTheEmptyOnes` | 11
