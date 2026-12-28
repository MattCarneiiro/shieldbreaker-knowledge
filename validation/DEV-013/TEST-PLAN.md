# DEV-013 · Local server monitoring test plan

The results from 2026-12-27 are in the [report](REPORT.md). Some steps ran with equivalent test data.

## Prepare

1. Build the Host and the Dev client from `feature/DEV-013-server-monitoring` or from the integrated branch. Update the Host and the client together.
2. Stop any running Host. If `%LOCALAPPDATA%\ShieldBreaker\local-servers.json` exists, back it up.
3. Python 3 runs the test servers. Ports 8765 to 8768 must be free.
4. In Windows PowerShell, write the configuration:

```powershell
New-Item -ItemType Directory -Force "$env:TEMP\sb-dev013" | Out-Null
@{ version = 1; servers = @(
    @{ name = 'Web'; port = 8765 }
    @{ name = 'Web health'; port = 8765; health = '/' }
    @{ name = 'Missing page'; port = 8765; health = '/missing' }
    @{ name = 'IPv6 only'; port = 8766; health = '/' }
    @{ name = 'Silent'; port = 8767; health = '/health' }
    @{ name = 'Stopped'; port = 8768 }
    @{ name = 'web'; port = 8768 }
    @{ name = 'Bad port'; port = 0 }
) } | ConvertTo-Json -Depth 3 | Set-Content -Encoding UTF8 "$env:LOCALAPPDATA\ShieldBreaker\local-servers.json"
```

5. Start the servers, each in its own window. The first two print one line for every health check.

```powershell
python -m http.server 8765 --bind 127.0.0.1 --directory "$env:TEMP\sb-dev013"
```

```powershell
python -m http.server 8766 --bind ::1 --directory "$env:TEMP\sb-dev013"
```

The third accepts connections and never answers. Keep its window open.

```powershell
$silent = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Loopback, 8767); $silent.Start()
```

## Checks

Start the Host in `--auth` mode. Checks 1 and 2 need only the PC.

# | Step | Expected | Result
---:|---|---|---
1 | Start the Host. | It warns about entry 7 (`web` listed more than once) and `Bad port`, then prints `Local servers loaded: 6. See server.list.` | Passed
2 | Run `server.list`. | Six lines in file order with ports and paths. `Web`, `Web health` and `IPv6 only` are up, `Missing page` and `Silent` are unhealthy, `Stopped` is down. | Passed
3 | Connect the tablet over USB and tap **Dev → Local servers**. Don't grant anything. | Six rows in the same order with **Up**, **Unhealthy** or **Down** in words and a latency except for `Stopped`. No ports or paths. | Passed
4 | Keep the dialog open and watch the server windows. | New GET lines about every five seconds. The dialog doesn't flicker or jump. | Not run
5 | Stop the server on 8765, wait, then start it again. | Within about five seconds its three rows show **Down**, then their earlier states. | Passed
6 | Tap **Refresh** several times. | The dialog stays open and updates. | Passed
7 | Tap **Close**. Watch the server windows and the **Dev** button for 20 seconds. | No new GET lines. The button stays **Dev**. | Passed
8 | Open the dialog and press Back. Watch for 20 seconds. | The dialog closes and no new GET lines appear. | Passed
9 | Open the dialog, press Home, wait 20 seconds and return. | No new GET lines while away. The dialog is closed. | Passed
10 | Connect again, open the dialog and rotate the tablet. | The dialog closes and the checks stop. | Passed
11 | Connect again, open the dialog and run `host.exit`. | The dialog closes and nothing reopens. | Passed
12 | Start the Host, connect, open and close the dialog, then grant `counter.increment` and tap **PC counter +1**. | The counter works as before. | Passed
13 | Repeat check 3 over Wi-Fi. | The same states appear. | Not run
14 | Exit the Host. Delete `local-servers.json`, start the Host, run `server.list` and open the dialog. | The command and the dialog explain that no servers are registered. | Partly run
15 | Exit the Host. Put `{` in the file and start the Host. | One `Local servers ignored` warning, and the Host accepts commands. | Passed

## Clean up

Exit the Host, stop the three servers, delete `$env:TEMP\sb-dev013` and restore any backup of `local-servers.json`. Follow the [evidence checklist](../../workflows/evidence-sanitization.md) before publishing evidence.
