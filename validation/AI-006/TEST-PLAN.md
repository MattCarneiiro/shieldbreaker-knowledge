# AI-006 · Execution state test plan

## Prepare

Follow the preparation of the [AI-004 test plan](../AI-004/TEST-PLAN.md#prepare). Register a second disposable project named `Empty`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and `dev.allow agent.prompt`, and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Send a prompt that takes a while. | **Working for** with a growing time, and **Prompt** is off. | Passed
2 | Wait for the answer. | **Ready. The latest turn completed.** and **Prompt** is on. | Passed
3 | Send another prompt, close the screen and choose **Current session**. | The screen returns with all events and the current state. | Passed
4 | Select `Empty` and choose **Current session**. | No session runs, and **New session** opens the form. | Passed
5 | Select `Demo`, open the current session and end the agent's process in Task Manager. | The session ended, with its events still readable. | Passed
6 | Leave an idle session open for a minute and read the Host console. | No new lines, and the screen stays responsive. | Not run

## Restore

Follow the [AI-004 restore](../AI-004/TEST-PLAN.md#restore).
