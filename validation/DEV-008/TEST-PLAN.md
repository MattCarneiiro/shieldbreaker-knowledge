# DEV-008 · Authorized task execution test plan

The results from 2026-12-27 are in the [report](REPORT.md). Some steps ran with equivalent test data.

## Prepare

1. Build the Host and ShieldBreaker Dev from `feature/DEV-008-authorized-tasks` or from the integrated branch. Install Dev over the existing Dev installation.
2. Stop any running Host. Back up `workspaces.json` and `workspace-tasks.json` in `%LOCALAPPDATA%\ShieldBreaker` if they exist.
3. In Windows PowerShell 5.1, create the test project and both files. If `$env:TEMP` contains a short name such as `ABCDEF~1`, set `$root` to a full local path.

```powershell
$root = Join-Path $env:TEMP 'sb dev008'
New-Item -ItemType Directory -Force "$root\project", "$root\empty" | Out-Null
Set-Content -Encoding Ascii "$root\project\echo args.cmd" '@echo off', 'echo first=[%~1] in=[%CD%]'
Set-Content -Encoding Ascii "$root\project\fail.cmd" '@exit /b 3'
Set-Content -Encoding Ascii "$root\project\slow.cmd" '@echo off', 'ping -n 60 127.0.0.1 >nul', 'echo done> done.txt'
function Task($name, $program, $taskArgs = @()) {
    @{ workspace = 'Demo'; name = $name; kind = 'task'; program = $program; args = @($taskArgs) }
}
@{ version = 1; workspaces = @(
    @{ name = 'Demo'; path = "$root\project" }
    @{ name = 'Empty'; path = "$root\empty" }
) } | ConvertTo-Json -Depth 3 | Set-Content -Encoding UTF8 "$env:LOCALAPPDATA\ShieldBreaker\workspaces.json"
@{ version = 1; tasks = @(
    Task 'Echo' "$root\project\echo args.cmd" 'two words'
    Task 'Fail' "$root\project\fail.cmd"
    Task 'Slow' "$root\project\slow.cmd"
    Task 'Ping' "$env:SystemRoot\System32\ping.exe" '-n', '2', '127.0.0.1'
    Task 'echo' "$root\project\fail.cmd"
    Task 'Special' "$root\project\fail.cmd" 'a&b'
    Task 'Missing' "$root\project\absent.cmd"
) } | ConvertTo-Json -Depth 4 | Set-Content -Encoding UTF8 "$env:LOCALAPPDATA\ShieldBreaker\workspace-tasks.json"
```

## Checks

Start the Host in `--auth` mode and connect the tablet over USB.

# | Step | Expected | Result
---:|---|---|---
1 | Read the startup output. | Warnings for the duplicate `echo`, `Special` and `Missing`, then `Tasks loaded: 4. See task.list.` | Passed
2 | Run `task.list`, `task.output` and `dev.list`. | Four tasks with programs and args, `Nothing has run yet.` and `task.run [blocked]`. | Passed
3 | On the tablet, open **Dev → Run a task** with no project selected. | It asks to select a project. | Passed
4 | Select `Empty` and open it again. | It says that no tasks are configured. | Passed
5 | Select `Demo`, open it, choose `Echo` and tap **Cancel**. | Names `Echo`, `Fail`, `Slow` and `Ping` in order. Nothing runs. | Passed
6 | Choose `Echo` and **Run** without a grant. | Blocked message. Nothing runs. | Passed
7 | Run `dev.allow task.run`, then run `Echo` from the tablet. | Succeeded with exit code 0. `task.output` shows `first=[two words]` and the project folder. | Passed
8 | Run `Fail`. | Failed with exit code 3. | Passed
9 | Run `Ping`. | Succeeded. `task.output` shows the ping replies. | Not run
10 | Run `Slow`. Tap **OK**, then try to run `Echo`. | Running, then a message that another run is in progress. | Passed
11 | Open the list, tap **Last result**, then **Refresh** after about one minute. | Running changes to Succeeded. `done.txt` exists in the project. Delete it. | Passed
12 | Run `Slow`, type `task.stop` and tap **Refresh**. Wait 70 seconds. | Stopped on the PC, without an exit code. `done.txt` doesn't appear. | Passed
13 | Run `Slow` and type `host.exit`. Wait 70 seconds. | The tablet closes its dialog and reconnects or disconnects. `done.txt` doesn't appear and no `ping.exe` from the task remains. | Passed
14 | Start the Host again, allow `task.run`, run `Slow` and close the console window. Wait 70 seconds. | `done.txt` doesn't appear. | Passed
15 | Start the Host, select `Demo` and open the list. | No **Last result** button, and `task.run` is blocked again. | Passed
16 | Open the list, then disconnect. | The dialog closes. | Passed
17 | Review every dialog shown. | No path, argument or output appears on the tablet. | Passed
18 | Rename the `project` folder, run a task from an open confirmation dialog, then restore it. | It asks to select a project. Nothing runs. | Not run

The 30-minute limit is covered by an automated test with a short limit. To check it on hardware, raise the `ping` count in `slow.cmd` above 1800 and wait for **Timed out**.

## Clean up

Exit the Host, delete `$root` and restore the backed up files, or delete the two new ones. Replace local paths before publishing evidence. Follow the [evidence checklist](../../workflows/evidence-sanitization.md).
