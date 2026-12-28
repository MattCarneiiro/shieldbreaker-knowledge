# DEV-011 · Log streaming test plan

The results from 2026-12-27 are in the [report](REPORT.md). Some steps ran with equivalent test data.

## Prepare

1. Build the Host and ShieldBreaker Dev from `feature/DEV-011-log-streaming`. Install Dev over the existing Dev installation.
2. Follow the preparation of the [DEV-008 test plan](../DEV-008/TEST-PLAN.md#prepare) to create the test project and back up existing configuration.
3. In the same PowerShell window, add two batch files and replace the task file:

```powershell
Set-Content -Encoding ASCII "$root\project\ticks.cmd" "@echo off`r`nfor /l %%i in (1,1,20) do (echo tick %%i & ping -n 2 127.0.0.1 >nul)`r`nexit /b 3"
[IO.File]::WriteAllText("$root\project\long.txt", ((1..3000 | ForEach-Object { "line $_ $([char]0xE7)$([char]0xE3)o" }) -join "`r`n") + "`r`n")
Set-Content -Encoding ASCII "$root\project\long.cmd" "@type long.txt"
function Entry($name, $kind, $program) {
    @{ workspace = 'Demo'; name = $name; kind = $kind; program = $program; args = @() }
}
@{ version = 1; tasks = @(
    Entry 'Ticks' 'task' "$root\project\ticks.cmd"
    Entry 'Long' 'build' "$root\project\long.cmd"
) } | ConvertTo-Json -Depth 4 | Set-Content -Encoding UTF8 "$env:LOCALAPPDATA\ShieldBreaker\workspace-tasks.json"
```

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow task.run` and `dev.allow build.run`.

# | Step | Expected | Result
---:|---|---|---
1 | Run `dev.list`. Open **Dev → Run output** on the tablet. | `log.read` is blocked, and the tablet says so. | Passed
2 | Run `dev.allow log.read` and open it without a selected project. | A message to select a project. | Passed
3 | Select `Demo` and open it. | Nothing has run in this project. | Passed
4 | Run `Ticks` and tap **Output** in the status dialog. | Lines arrive about once a second, and the running time grows. | Passed
5 | Read the Host console. | One line says that the tablet is reading `Ticks`. | Passed
6 | Scroll up while it runs, wait, then scroll to the end. | The text stays in place, then follows new lines again. | Passed
7 | Wait for the end. | **Failed** with exit code 3, and `tick 20` is the last line. | Passed
8 | Run `Long` and open its output. | A marker, accented text without damage and `line 3000` at the end. | Passed
9 | Run `Ticks` again, open its output and run `dev.revoke log.read`. | The blocked message replaces the text. | Passed
10 | Allow it again, open the output and rotate the tablet. | The dialog closes and the session ends, as with every rotation. After a new connection, the output opens again. | Passed
11 | Open the output during a run and exit the Host. | The dialog closes. | Passed
12 | Repeat check 4 in landscape and with the High contrast theme. | The text is readable, and **Close** stays visible. | Passed

## Clean up

Follow the [DEV-008 clean-up](../DEV-008/TEST-PLAN.md#clean-up).
