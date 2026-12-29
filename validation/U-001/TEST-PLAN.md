# U-001 · Windows program test plan

The [report](../EP-U/REPORT.md) says what was seen and what is open.

Run the package or `dotnet run --project host/ShieldBreaker.Desktop` on a paired PC. Exit the console Host first. The column A names the line of the acceptance table in the [specification](../../specifications/U-001.md).

# | A | Step on the PC and the SHIELD | Expected | Result
---:|---:|---|---|---
1 | 1 | Turn on **Start with Windows**, sign out and sign in. | The icon appears, without a console or a window. | Passed in part
2 | 2 | Start the program and connect the cable. Connect on the tablet. | The tablet connects by USB without a script. The window and the icon show it. | Passed
3 | 3 | Unplug the cable, wait and plug it in again. | The tablet connects again without a restart. | Passed in part
4 | 4 | Turn on **Wi-Fi** on a private network. Connect over Wi-Fi. Then mark the network as public. | It connects first. Then the PC stops listening, and the window says why. | Passed in part
5 | 5 | Give the PC another address. | The window shows the new one within a few seconds, and the tablet connects to it. | Pending
6 | 6 | Before the start, map device port 38471 to another PC port with `adb reverse`. Repeat with another program on PC port 38471. | A clear USB message each time. Wi-Fi still works, and the foreign mapping stays. | Pending
7 | 7 | Run a long task. Close the window, then choose **Exit**. Answer **No**, then **Yes**. | The Host stays after the close. It asks first. **No** keeps the task, **Yes** ends it. | Passed
8 | 8 | Allow `counter.increment`, tap it, choose **Block everything** and tap again. | The second tap is blocked, and every box is empty. | Passed
9 | 9 | Leave the program running and keep using the tablet. | Actions run. The limit of 4,096 is covered by a unit test. | Pending
10 | | Start the program a second time, with the window hidden. | The window of the first one shows in front. | Passed
11 | | Start the program while a console Host runs, then type `host.exit` there. | It says that another Host runs, then starts by itself. | Passed
12 | | Start the program on a PC without a pairing, then pair with `Pair-USB.ps1`. | It says what to do, and starts after the pairing without a restart. | Pending
13 | | Remove `adb` from `PATH` and choose `adb.exe` in the window. Restart the program. | USB works, and the choice is kept. | Passed in part
14 | | Exit while the program's mapping exists, and run `adb reverse --list`. | The mapping is gone. | Passed
15 | | Use the window and the icon menu with the keyboard only, and with Narrator. | Every control is reachable and has a name. Space toggles a permission. **Esc** hides the window. | Pending
16 | | Double-click a permission row, away from its box. | No permission changes. | Pending
17 | | Set the display to 150 and 200 percent, and move the window between two screens. | Text and columns stay readable and nothing is cut off. | Pending
18 | | Read the window and the log while the cable is connected. | No device serial, file content or agent text. | Passed
19 | | Turn on **Wi-Fi** for the first time and watch Windows. | Note whether Windows asks about the firewall. The program changes no rule. | Pending
20 | | Turn off **Start with Windows** and read the `Run` key. | The `ShieldBreaker` value is gone. | Passed

Automated tests in `host/ShieldBreaker.Host.Tests/Desktop` cover lines 1 to 9 of the acceptance table with a fake cable, fake networks and loopback listeners. Line 1 is covered only up to the `Run` entry, and line 9 is in `RemoteActionTests`.
