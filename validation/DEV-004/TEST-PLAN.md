# DEV-004 · Git changes test plan

# | Step on the SHIELD | Expected | Result
---:|---|---|---
1 | Open **View changes** without the grant. | **Blocked on the PC**, and the console names `git.diff`. | Passed
2 | Allow `git.diff` and open it again. | Staged and unstaged files with the same counts as Git on the PC. | Passed
3 | Open a file. | Its lines, with `+` and `-`, and nothing of the unchanged rest. | Passed
4 | Add 4,000 lines on the PC and go back to the list. | The file is in the list, and its diff says that it was cut. | Passed
5 | Open a binary file. | **binary file** and no lines. | Passed
6 | Use **Back** and **Refresh**. | One screen back each time, and a new list. | Passed
7 | Rotate the tablet with a diff open. | The session ends, as in every tool, and nothing stays on the screen. | Passed
8 | Read the console. | No file name or content. | Passed
