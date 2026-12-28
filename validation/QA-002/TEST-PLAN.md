# QA-002 · Connectivity test plan

Use client 0.48.0 and the matching Host with an existing pairing. Record times from the tablet and the Host console. Keep raw logs outside Git.

## USB

Step | Action | Expected | Result
---:|---|---|---
1 | Connect, disconnect and connect again five times. | Each attempt connects. The Host logs one opening and one closure per session. | Passed
2 | Exit the Host during a session and start it again. | The tablet shows **Reconnecting…** and connects without a tap. | Passed
3 | Remove the USB mapping for 20 seconds and restore it. The Host keeps running. | The session returns without a tap. | Passed with `adb reconnect`
4 | Keep the Host off for over a minute, then start it. | The tablet waits at most 30 seconds between attempts and connects. | Passed
5 | Tap **Disconnect** while the tablet is reconnecting, then start the Host. | No session opens. | Passed
6 | Select a project and allow an action, then lose the connection. | The new session has no project. The grant stays until the Host exits. | Passed
7 | Restart the Host after allowing an action. | The action is blocked again. | Passed
8 | Press Home and return to the app. | The session ends and the tablet says so. **Connect** works again. | Passed
9 | Turn the screen off and on. | The session ends or continues, and the header matches the Host. | Passed. The session ends
10 | Leave a session open for 30 minutes. | The Host logs no closure, and the uptime keeps changing. | Passed
11 | Unplug the cable for 20 seconds and plug it in again. | The tablet says that the connection is lost. It connects again after the launcher restores the mapping. | Not run
12 | Let the PC sleep and wake it. | The session returns or the tablet says what to do. | Not run

## Wi-Fi

Step | Action | Expected | Result
---:|---|---|---
13 | Connect with the inbound block in place. | The tablet reports a failure and never falls back to plaintext or USB. | Passed
14 | Connect with a temporary rule for this Host, tablet and port. | The tablet shows **Wi-Fi · Connected**. | Passed
15 | Restart the Host. | The session returns without a tap. | Passed
16 | Turn Wi-Fi off and on during the session. | The session returns without a tap. | Passed
17 | Run an action, read a run output and open an agent session over Wi-Fi. | They work as over USB. | Passed
18 | Remove the temporary rule. | No rule and no listener remain. | Passed
