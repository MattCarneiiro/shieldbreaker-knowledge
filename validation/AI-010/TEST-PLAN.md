# AI-010 · Multiple session management test plan

## Prepare

Follow the preparation of the [AI-004 test plan](../AI-004/TEST-PLAN.md#prepare). Register a second disposable project named `Other`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and `dev.allow agent.prompt`, and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Start two sessions of the same agent with different prompts and run `agent.list`. | Two sessions, and the first one kept its events. The console shows no prompt text. | Passed
2 | Open **Dev → Agent sessions**. | Both with agent, project, the start of their first prompt, their state and the running count. The latest used one is first. | Passed
3 | Start two more and then a fifth. | The fifth is refused because too many agents run. | Passed
4 | Tap a session of `Demo` while `Other` is selected, refuse the switch, then accept it. | Nothing opens after refusing. After accepting, the header project changes and the session screen opens. | Passed
5 | Choose **End session** while the grant `agent.cancel` is missing. | The blocked message, and the session stays. | Passed
6 | Run `dev.allow agent.cancel` and end an idle session. | It leaves the list, its process is gone in Task Manager and the saved conversation is still listed. | Passed
7 | Try to end a working session. | The agent is still working, and the session stays. | Passed
8 | Continue one saved conversation twice. | The same session both times. | Passed
9 | Open a session after its process was ended in Task Manager, then end it in the list. | Its events are readable, and it can be removed. | Passed

## Restore

Follow the [AI-004 restore](../AI-004/TEST-PLAN.md#restore).
