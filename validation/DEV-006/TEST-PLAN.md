# DEV-006 · Docker container list test plan

Physical tests are pending. Results go in a report next to this file.

## Prepare

1. Build the Host from the branch under test and install the matching ShieldBreaker Dev client over the existing Dev installation.
2. Start Docker Desktop with its Linux engine. Names of existing containers will appear on the tablet, so keep them out of published evidence.
3. Create disposable containers. The first command may download the `alpine:3` image.

```powershell
docker run -d --name sb-dev006-running alpine:3 sleep 3600
docker create --name sb-dev006-created alpine:3 sleep 3600
docker run --name sb-dev006-exited alpine:3 true
```

4. Start the authenticated Host and connect the paired SHIELD over USB.

## Checks

# | Step | Expected | Result
---:|---|---|---
1 | Run `dev.list` on the Host. | `docker.read` is listed as blocked. | Pending
2 | Tap **Dev → Docker containers**. | The tablet reports that the request is blocked on the PC. | Pending
3 | Run `dev.allow docker.read` and open the list again. | The three containers appear with image and state, the running one first. They match `docker ps -a`. The Host prints only a count. | Pending
4 | Run `docker pause sb-dev006-running` and tap **Refresh**. | The row shows Paused. | Pending
5 | Run `docker unpause sb-dev006-running` and `docker stop sb-dev006-running`, then tap **Refresh**. | The row shows Stopped. | Pending
6 | Run `1..25 \| ForEach-Object { docker create --name "sb-dev006-many-$_" alpine:3 }` and tap **Refresh**. | At most 24 rows appear after the partial-list notice. The dialog scrolls. | Pending
7 | Rotate the tablet with the list open and open it again in both orientations. | Names and images stay readable. | Pending
8 | Open the list, then disconnect. | The dialog closes and **Dev** is disabled. | Pending
9 | Reconnect and run `dev.revoke docker.read`. Open the list. | The request is blocked again. | Pending
10 | Only if the maintainer agrees to stop Docker: quit Docker Desktop, run `dev.allow docker.read` and open the list. Start Docker Desktop again. | The tablet reports that Docker is not running. The session stays connected. | Pending

## Clean up

```powershell
docker ps -aq --filter name=sb-dev006- | ForEach-Object { docker rm -f $_ }
```

Exit the Host and remove temporary USB mappings. Before publishing evidence, replace local names and paths with placeholders. Follow the [evidence checklist](../../workflows/evidence-sanitization.md).
