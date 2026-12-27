# DEV-012 · WSL integration test plan

The results from 2026-12-27 are in the [report](REPORT.md). Some steps ran with equivalent test data.

## Prepare

1. Build the Host and the Dev client from `feature/DEV-012-wsl-integration` or from the integrated branch, and install the client over the existing Dev installation.
2. The PC needs at least two installed distributions besides Docker Desktop's internal ones, preferably one WSL 1 and one WSL 2. `wsl --list --verbose` on the PC is the reference for names, versions, states and the default. Installing a distribution changes the PC, so ask the maintainer first. Without one, only checks 1, 2 and 8 apply, and the list must be empty.
3. Register one workspace whose folder name contains a space.
4. Stop the distributions with `wsl --shutdown` if nothing else is using them.

## Checks

Start the Host in `--auth` mode and connect over USB.

# | Step | Expected | Result
---:|---|---|---
1 | Tap **Dev → WSL** without a grant. | The tablet says it is blocked on the PC. | Passed
2 | Run `dev.list`, then `dev.allow wsl.read`. Open **WSL**. | `wsl.read` and `wsl.open` are listed. The names, versions and default match the reference. All show **Stopped**, `docker-desktop` entries are absent, and `wsl --list --running` still shows none of the listed ones. | Partly run
3 | Start one distribution on the PC and tap **Refresh**. | Only that one shows **Running**. | Not run
4 | Tap a distribution and **Open** without the second grant. | The tablet says it is blocked. No window opens. | Not run
5 | Run `dev.allow wsl.open`. Tap a stopped distribution, then **Cancel**. | No window opens and the distribution stays stopped. | Not run
6 | Without a selected project, confirm **Open**. | A visible terminal opens for that distribution in the Linux home folder. The tablet says so. | Not run
7 | Select the workspace under **Projects**, then open the other distribution. | `pwd` shows the workspace folder, spaces included. The tablet names the project and shows no path. | Not run
8 | Run `dev.revoke wsl.read` and tap **Refresh**. Then disconnect with a dialog open. | The list is blocked. The dialog closes on disconnect. | Not run

## Clean up

Close the terminals, restore the workspace configuration and remove the USB mapping. Before publishing evidence, replace distribution names that identify a person and all local paths with placeholders. Follow the [evidence checklist](../../workflows/evidence-sanitization.md).
