# DEV-003 · Git status and branch checks

The .NET 10 Release suite passed all 203 Host tests. ShieldBreaker Dev 0.29.0 passed all 144 Android tests and built successfully. Both protocol fixtures passed schema validation. Android lint reported zero errors and the existing `OldTargetApi` and `CustomX509TrustManager` warnings.

## Physical SHIELD USB

ShieldBreaker Dev 0.29.0 was installed over the existing Dev installation on the SHIELD Tablet K1 (API 24). The tablet opened an authenticated USB session with its existing Windows Host pairing. The Host loaded a disposable Git worktree and a plain directory as test workspaces.

| Check | Observed behavior |
| --- | --- |
| Select the test project | The Projects button identified the selected workspace by its registered name. |
| Open Git status | The dialog showed branch `dev003-clean` and `Working tree clean`. |
| Change Git state on the Host | The dialog still showed the original branch and clean state until Refresh. |
| Tap Refresh | The dialog showed branch `dev003-refresh`, 1 staged entry, 1 unstaged modification, 1 untracked entry and 0 conflicts. Workspace paths and the fixture filenames stayed off the status dialog. |
| Detach HEAD and tap Refresh | The dialog showed `Detached HEAD` and retained the change counts. |
| Select the plain directory | The dialog reported that the selected folder was not a Git working-tree root. |
| Disconnect and clean up | The Host recorded one paired session opening and one closure. The temporary USB mapping, workspace registration and disposable folders were removed. |
