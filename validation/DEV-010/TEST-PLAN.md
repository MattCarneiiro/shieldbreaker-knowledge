# DEV-010 · Build execution test plan

The results from 2026-12-27 are in the [report](REPORT.md). Some steps ran with equivalent test data.

## Prepare

1. Build the Host and ShieldBreaker Dev from `feature/DEV-010-build-execution` or from the integrated branch. Install Dev over the existing Dev installation.
2. Follow the preparation of the [DEV-008 test plan](../DEV-008/TEST-PLAN.md#prepare) to create the test project and its two files.
3. In the same PowerShell window, replace the task file:

```powershell
function Entry($name, $kind, $program) {
    @{ workspace = 'Demo'; name = $name; kind = $kind; program = $program; args = @() }
}
@{ version = 1; tasks = @(
    Entry 'Slow' 'task' "$root\project\slow.cmd"
    Entry 'Release' 'build' "$root\project\echo args.cmd"
    Entry 'Broken' 'build' "$root\project\fail.cmd"
) } | ConvertTo-Json -Depth 4 | Set-Content -Encoding UTF8 "$env:LOCALAPPDATA\ShieldBreaker\workspace-tasks.json"
```

## Checks

Start the Host in `--auth` mode, connect the tablet over USB and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Run `task.list` and `dev.list`. | The entries show their kind. `build.run` starts blocked. | Passed
2 | Open **Dev → Run a build**, then **Dev → Run a task**. | The first lists `Release` and `Broken`. The second lists only `Slow`. | Passed
3 | Run `dev.allow task.run` only and run `Release`. | Blocked message. Nothing runs. | Passed
4 | Run `dev.allow build.run` and run `Release`. | **Passed** with exit code 0 and a duration. | Passed
5 | Run `Broken`. | **Failed** with exit code 3 and a duration. | Passed
6 | Start `Slow` as a task, then run `Release`. | A message that another run is in progress. Stop it with `task.stop`. | Not run
7 | Open **Run a build** after the stopped task. | No **Last result** button, because the latest run is a task. | Not run
8 | Review every dialog shown. | No path, argument or output appears on the tablet. | Passed

## Clean up

Follow the [DEV-008 clean-up](../DEV-008/TEST-PLAN.md#clean-up).
