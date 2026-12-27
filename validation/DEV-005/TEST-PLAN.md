# DEV-005 · Open in VS Code test plan

Physical tests are pending. Automated results are in the [task](../../tasks/DEV-005.md).

## Prepare

1. Build the Host and the Android Dev client from `feature/DEV-005-vscode-integration` or from the integrated branch, and install the client on the SHIELD.
2. Use a PC with VS Code in one of the two standard locations. Stop any running Host. If `%LOCALAPPDATA%\ShieldBreaker\workspaces.json` exists, back it up.
3. In Windows PowerShell 5.1, create two disposable folders and register them:

```powershell
$root = Join-Path $env:TEMP 'sb-dev005'
New-Item -ItemType Directory -Force "$root\alpha project", "$root\beta" | Out-Null
Set-Content "$root\alpha project\alpha.txt" 'alpha'
@{ version = 1; workspaces = @(
    @{ name = 'Alpha'; path = "$root\alpha project" }
    @{ name = 'Beta'; path = "$root\beta" }
) } | ConvertTo-Json -Depth 3 | Set-Content -Encoding UTF8 "$env:LOCALAPPDATA\ShieldBreaker\workspaces.json"
```

If `$env:TEMP` contains a short name such as `ABCDEF~1`, use a folder with a full path instead.

## Checks

Start the Host in `--auth` mode from a normal terminal and connect the paired tablet over USB.

# | Step | Expected | Result
---:|---|---|---
1 | Run `dev.list`. | `vscode.open` is `blocked`. | Pending
2 | Select `Alpha` under **Projects**. Tap **Dev → Open in VS Code**. | The tablet reports that it is blocked on the PC. No VS Code window opens. | Pending
3 | Run `dev.allow vscode.open`. Clear the project selection and tap the tool again. | The tablet asks to choose a project under Projects. Nothing opens. | Pending
4 | Select `Alpha` and tap the tool. | A notice names `Alpha`. VS Code opens the `alpha project` folder. Note whether the window comes to the front. | Pending
5 | Look at the VS Code window. | It asks for Workspace Trust for the new folder, unless trust is off or a parent folder is already trusted. | Pending
6 | Look at the Host console. | The Host line names `Alpha` and no path. Note any output that VS Code itself adds. | Pending
7 | With that window still open, tap the tool again. | VS Code keeps one window for the folder. | Pending
8 | Select `Beta` and tap the tool. | VS Code opens `beta`. | Pending
9 | Close the `beta` window. Rename the `beta` folder and tap the tool. Restore the name. | The tablet asks to choose a project. Nothing opens. | Pending
10 | Run `dev.revoke vscode.open` and tap the tool. | Blocked again. Nothing opens. | Pending
11 | Exit the Host. Start it from the integrated terminal of VS Code, grant `vscode.open`, select `Alpha` and tap the tool. | A normal VS Code window opens with the folder. The terminal window stays as it was. | Pending
12 | Disconnect the tablet while a result dialog is open. | The dialog closes and **Dev** is disabled. | Pending

The missing-VS-Code and failed-start replies are covered by automated tests only.

## Clean up

Exit the Host, close the test windows, delete the test folder and restore any backup of `workspaces.json`. VS Code can keep the test folders in its recent list and trusted folders. Before publishing evidence, replace local paths with placeholders. Follow the [evidence checklist](../../workflows/evidence-sanitization.md).
