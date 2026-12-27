# DEV-001 · Workspace registration test plan

State: NOT_TESTED. This checklist is for the serialized physical test queue. Automated results are in the [task](../../tasks/DEV-001.md).

## Prepare

1. Build the Host from `feature/DEV-001-workspace-registration` or from the integrated branch. Use the client build that is already installed. This feature doesn't change the client.
2. Stop any running Host. If `%LOCALAPPDATA%\ShieldBreaker\workspaces.json` exists, back it up.
3. In Windows PowerShell 5.1, create the test folders and configuration:

```powershell
$root = Join-Path $env:TEMP 'sb-dev001'
New-Item -ItemType Directory -Force "$root\alpha", "$root\beta" | Out-Null
Set-Content "$root\notes.txt" 'test'
@{ version = 1; workspaces = @(
    @{ name = 'Alpha'; path = "$root\alpha" }
    @{ name = 'Beta project'; path = "$root\beta" }
    @{ name = 'ALPHA'; path = "$root\beta" }
    @{ name = 'Notes'; path = "$root\notes.txt" }
    @{ name = 'Drive'; path = 'C:\' }
    @{ name = 'Gone'; path = "$root\missing" }
) } | ConvertTo-Json -Depth 3 | Set-Content -Encoding UTF8 "$env:LOCALAPPDATA\ShieldBreaker\workspaces.json"
```

If `$env:TEMP` contains a short name such as `ABCDEF~1`, use a folder with a full path instead. The Host refuses paths that Windows would rewrite.

## Checks

Start the Host in `--auth` mode. Checks 1 to 5 need only the PC. Check 6 needs the tablet.

# | Step | Expected | Result
---:|---|---|---
1 | Start the Host. | It prints four warnings, for entry 3, `Notes`, `Drive` and `Gone`, then `Workspaces loaded: 2. See workspace.list.` | NOT_TESTED
2 | Run `workspace.list`. | It shows `Alpha` and then `Beta project`, each with its path. | NOT_TESTED
3 | Rename the `beta` folder and run `workspace.list`. Restore the name and run it again. | `Beta project` ends with `[missing]` the first time only. The Host isn't restarted. | NOT_TESTED
4 | Run `action.list`, then `action.allow Alpha`. | No workspace appears as an action. The second command is unknown. | NOT_TESTED
5 | Try `workspace.list Alpha`. | The command is unknown and prints the available commands. | NOT_TESTED
6 | Connect the paired tablet over USB. Grant `counter.increment` and tap **PC counter +1**. Look through the deck and the button editor. | The connection and counter work as before. No workspace name or path appears on the tablet. | NOT_TESTED
7 | Exit the Host. Replace the file content with `{`. Start the Host. | It prints one `Workspaces ignored` warning and still accepts commands. | NOT_TESTED
8 | Exit the Host. Delete the file. Start the Host and run `workspace.list`. | Startup prints nothing about workspaces. The command says that none are registered. | NOT_TESTED

## Clean up

Exit the Host, delete the test folder and restore any backup of `workspaces.json`. Before publishing evidence, replace local paths with placeholders. Follow the [evidence checklist](../../workflows/evidence-sanitization.md).
