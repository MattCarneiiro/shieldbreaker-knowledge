# DEV-007 · Docker container control test plan

Physical tests are pending. Results go in a report next to this file. Run the [DEV-006 plan](../DEV-006/TEST-PLAN.md) first.

Act only on the disposable containers below. Never confirm an action on another container.

## Prepare

1. Build the Host and ShieldBreaker Dev from the branch under test and install the client over the existing Dev installation.
2. Start Docker Desktop with its Linux engine.
3. Create disposable containers. `sleep` as the main process ignores the stop signal, so stopping or restarting `sb-dev007-slow` takes about ten seconds.

```powershell
docker run -d --name sb-dev007-slow alpine:3 sleep 3600
docker run -d --init --name sb-dev007-fast alpine:3 sleep 3600
docker create --name sb-dev007-new alpine:3 sleep 3600
```

4. Start the authenticated Host, connect the paired SHIELD over USB and run `dev.allow docker.read`.

## Checks

# | Step | Expected | Result
---:|---|---|---
1 | Open the list and tap each disposable container. | Running containers offer Stop and Restart. The created one offers Start. **Back** returns to the list. | Pending
2 | Tap `sb-dev007-fast`, **Stop**, **Stop**. | The request is blocked on the PC. `docker ps` still shows it running. | Pending
3 | Run `dev.allow docker.control`. Tap **Stop** and then **Cancel** on the confirmation. | The confirmation names the container. Cancel returns to the details and the Host prints nothing. | Pending
4 | Stop `sb-dev007-fast` and confirm. Tap **Refresh**. | The tablet reports that the stop was requested. The Host prints the request and then `Docker stop sb-dev007-fast: done.` The row shows Stopped. | Pending
5 | Start `sb-dev007-fast`, confirm and refresh. Start `sb-dev007-new` the same way. | Both show Running and the Host prints `done` for each. | Pending
6 | Restart `sb-dev007-fast` and confirm. | The Host prints `done`. `docker ps` shows a new uptime. | Pending
7 | Stop `sb-dev007-slow` and confirm. Within ten seconds, refresh and ask to restart it. | The second request is answered as busy. About ten seconds after the first, the Host prints `done` and Refresh shows Stopped. | Pending
8 | Open the details of `sb-dev007-fast`. Run `docker stop sb-dev007-fast` on the PC, then tap **Stop** and confirm. | The tablet reports that the container changed state. | Pending
9 | Refresh, open the details of `sb-dev007-new`, run `docker rm -f sb-dev007-new` on the PC, then confirm an action. | The tablet reports that the container is no longer in the list. | Pending
10 | Start `sb-dev007-slow` and refresh. Restart it, confirm and disconnect at once. Reconnect after about fifteen seconds and open the list. | The Host still prints the outcome. The tablet sends nothing again. | Pending
11 | Run `dev.revoke docker.control` and try an action. | The request is blocked and the container doesn't change. | Pending

## Clean up

```powershell
docker ps -aq --filter name=sb-dev007- | ForEach-Object { docker rm -f $_ }
```

Exit the Host and remove temporary USB mappings. Before publishing evidence, replace local names and paths with placeholders. Follow the [evidence checklist](../../workflows/evidence-sanitization.md).
