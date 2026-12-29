# U-004 · Settings window test plan

The [report](REPORT.md) says what was seen and what is open.

Start with the Windows program, the SHIELD on the cable and a small demo project.

# | Step | Expected | Result
---:|---|---|---
1 | Forget the pairing on both sides. Pair again with **Settings → Tablet → Pair**. | The tablet connects without a script. Every grant is off. | Pending
2 | Choose **Pair** while the same tablet is paired. | It says that the tablet is paired, and the session stays. | Passed
3 | Choose **Pair** with another tablet, or after **Forget** and **Prepare** only on this one. | Refused until the user forgets the old one. | Pending
4 | Add a project with an empty name, then with a whole drive as its folder, then correctly. | The wrong field is named twice. Then the project is in the list. | Passed
5 | Add a task with a character that a `.cmd` refuses, then correctly. Save. | The field is named. After **Save** the tablet connects again. | Passed
6 | Choose the project on the tablet and run the task. | It runs. | Passed
7 | Save another change while the task runs. Answer **No**, then **Yes**. | **No** keeps the files and the task. **Yes** ends the task and saves. | Passed
8 | Change an allowed script, choose **Use changed script** and save. | Only that slot needs a new grant. | Passed
9 | Open the settings with an error in `local-servers.json`. | The window shows the error and does not change the file. | Passed
10 | Open the macros file from the window. | Notepad shows a valid file without entries. | Passed
11 | Close the settings, and exit from the icon, with a change that is not saved. | Both ask first. | Passed
12 | Rename and remove a project that has tasks. | The tasks follow the name, and go with the project after a question. | Passed
13 | Fill a target slot, a server and an agent, and use them on the tablet. | They work as with files made by hand. | Passed in part
14 | Use the window only with the keyboard, with Narrator, and at 150 and 200 percent. | Every control is reachable, named and whole. | Pending

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `DesktopHostTests.PairsTheTabletOnTheCableAndThenStartsTheHost`, `TabletPairingTests` | 1, 5, 6
2 | `SettingsCheckTests` | 4, 5
3 | `SettingsSessionTests.AFileWithAnErrorIsNamedAndNeverOverwritten` | 9
4 | None. The question is in the window. | 7
5 | `DesktopHostTests.ReloadReadsTheSavedSettingsAndKeepsGrantsMappingAndPairing` | 8
6 | `DesktopHostTests.RefusesToPairAnotherTabletUntilTheOwnerForgetsTheOldOne` | 3
