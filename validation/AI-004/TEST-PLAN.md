# AI-004 · Prompt submission test plan

## Prepare

1. Build the Host with an agent adapter and ShieldBreaker Dev from a branch that has AI-004. Install Dev over the existing Dev installation.
2. Register a disposable project named `Demo`, as in the [DEV-008 test plan](../DEV-008/TEST-PLAN.md#prepare). Back up an existing `agents.json` and add one agent with `"access": "read"`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Open **Dev → AI agents**, choose the agent and **New session**. Type a short question and tap **Send**. | The blocked message. After reopening the form, the text is still there. | Passed
2 | Run `dev.allow agent.prompt` and send it again. | The PC accepts the prompt. | Passed
3 | Read the Host console and run `agent.list`. | One line with the agent and `Demo`, never the text, and one session. | Passed
4 | Send a prompt that takes a while, then send another one from a new form. | The agent is still working, and the text stays. | Passed
5 | Try only spaces, more than 500 characters and a long text of emoji. | A message for each, and nothing reaches the PC. | Passed for spaces and 504 characters. Emoji were not run
6 | Type two lines, close the form, open it again and send. | Both lines are still there and arrive. | Passed
7 | Set a wrong program path and restart the Host. Try a new session. | The agent is not available. | Not run
8 | Type a text, disconnect, connect again and open the form. | The text is there, and nothing was sent by itself. | Not run

## Restore

Exit the Host. Restore `agents.json` and the files that the DEV-008 plan changed.
