# AI-007 · Operation cancellation test plan

## Prepare

Follow the preparation of the [AI-004 test plan](../AI-004/TEST-PLAN.md#prepare).

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and `dev.allow agent.prompt`, and select `Demo`. Use a prompt that keeps the agent busy for a minute, such as a request to count slowly with a command.

# | Step | Expected | Result
---:|---|---|---
1 | Send the prompt and tap **Stop**. | The blocked message. | Passed
2 | Run `dev.allow agent.cancel`, choose **Current session** and tap **Stop**. | **Stopping…**, then **Ready. The latest turn was interrupted.** | Passed. **Stopping…** was too brief to see
3 | Read the Host console and check Task Manager. | One line for the stop. The command of the turn no longer runs. | Passed. The running command was checked on the PC only
4 | Send another prompt in the same session. | The agent answers and remembers the conversation. | Passed
5 | Send the long prompt and run `agent.stop` on the PC. | The console counts one session, and the tablet shows the interrupted turn. | Passed
6 | Run `agent.stop` again. | No agent is working. | Not run
7 | Send the long prompt, tap **Stop** and tap it again if it is still enabled. | Only one stop reaches the agent. | Passed

## Restore

Follow the [AI-004 restore](../AI-004/TEST-PLAN.md#restore).
