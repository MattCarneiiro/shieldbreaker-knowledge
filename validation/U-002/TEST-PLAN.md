# U-002 · Remembered grants test plan

The [report](../EP-U/REPORT.md) says what was seen and what is open.

These checks need the Windows program of U-001 and the paired SHIELD.

# | Step | Expected | Result
---:|---|---|---
1 | Allow `counter.increment` and one script slot, exit the program and start it again. | Both switches are on, and the tablet can use both without a new grant. | Passed in part
2 | Remove one grant and restart. | That action is blocked on the tablet. | Pending
3 | Choose **Block everything**, then restart the PC. | Every grant is off. | Pending
4 | Exit the program, cut the end off `grants.json` and start it. | Every grant is off, the window says why, and the file is unchanged. | Passed
5 | Change an allowed script and its hash, then restart. | Only that slot is off, and the window names it. | Passed
6 | Remove the pairing on the PC and the tablet, pair again and start the program. | Every grant is off. | Pending
7 | End the process in Task Manager right after a change, then start it. | The old or the new state, and no damaged file. | Passed
8 | Start the console Host with saved grants. | Every action starts blocked, and `grants.json` is unchanged. | Passed
