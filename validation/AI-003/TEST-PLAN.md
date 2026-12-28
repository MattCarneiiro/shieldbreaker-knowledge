# AI-003 · Codex sessions test plan

## Prepare

1. Follow the preparation of the [AI-002 test plan](../AI-002/TEST-PLAN.md#prepare) with the builds from `feature/AI-003-codex-sessions`.
2. In the `Demo` project folder, hold one short Codex conversation that mentions a chosen word. Hold another one in a different folder.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB.

# | Step | Expected | Result
---:|---|---|---
1 | Open the Codex agent and **Continue a saved session**. | The blocked message. | Passed
2 | Run `dev.allow agent.read` and open the list in `Demo`. | A wait dialog, then the conversation of `Demo` with its date, and not the other one. | Passed. The wait dialog was too brief to see
3 | Choose it and confirm. | The blocked message, because `agent.prompt` is missing. | Passed
4 | Run `dev.allow agent.prompt`, list again, choose it and confirm. | A message with the session number. `agent.list` shows the session as idle. | Passed. With this build the session screen of AI-005 opened
5 | Read the Host console. | One line per search and resume, without titles or IDs. | Passed
6 | Open the list and close the wait dialog at once. | No further dialog appears. No `codex.exe` of the search stays. | Not run
7 | Exit the Host. | No `codex.exe` of the Host stays. | Passed

## Restore

Exit the Host. Restore the files as in the AI-002 test plan.
