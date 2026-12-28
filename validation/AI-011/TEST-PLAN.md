# AI-011 · Notifications test plan

## Prepare

Follow the preparation of the [AI-004 test plan](../AI-004/TEST-PLAN.md#prepare). Register a second disposable project named `Other`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.prompt`, and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Without `dev.allow agent.read`, stay connected for a minute. | No banner, and no console line about notices. | Passed for 25 seconds
2 | Run `dev.allow agent.read`, send a prompt, close the session screen and wait for the turn to end. | A banner says that the agent finished, within a few seconds. The **Dev** button does not blink. | Passed for the banner. The **Dev** button was not watched
3 | Let a turn finish with its session screen open. | No banner. | Passed
4 | Finish turns in two sessions, one of them in `Other`. | The latest notice with the count of two. | Passed
5 | Tap the banner of the `Other` session, refuse the switch, tap again and accept. | The notice stays after refusing. After accepting, the session opens and its notice goes. | Passed. The switch was refused and accepted from **Agent sessions**, not from the banner
6 | Choose **Dismiss**. | The banner goes and does not return. | Passed
7 | Send a prompt, disconnect, wait for the turn to end and connect again. | The banner appears. | Passed
8 | Show a banner, then rotate the tablet, which ends the connection. Connect again. | The banner hides, so **Connect** is free, and returns with the connection. | Passed
9 | Show a banner, exit the Host and tap the banner. | A short message says that a connection is needed. | Passed
10 | End an agent process in Task Manager. | A banner says that it ended. | Passed
11 | Stop a turn, and end an idle session. | No banner. | Passed
12 | Show a banner in both orientations, in full screen and not, and with each theme. | It is readable over the header, below the system bar, and no deck button moves. | Passed. High contrast was checked in portrait only
13 | Restart the Host while a banner is shown and connect again. | The earlier notice goes with the first answer. | Passed

## Restore

Follow the [AI-004 restore](../AI-004/TEST-PLAN.md#restore).
