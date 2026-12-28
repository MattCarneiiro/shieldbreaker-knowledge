# AI-001 · Generic agent contract test plan

## Prepare

1. Build the Host and ShieldBreaker Dev from `feature/AI-001-agent-contract`. Install Dev over the existing Dev installation.
2. Register a disposable project named `Demo`, as in the [DEV-008 test plan](../DEV-008/TEST-PLAN.md#prepare), and back up an existing `agents.json`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB.

# | Step | Expected | Result
---:|---|---|---
1 | Start without `agents.json` and run `agent.list`. | A hint with the file name. | Not run
2 | Add one valid agent, one with a relative path and one with an unknown kind. Restart the Host. | Two warnings without paths and one loaded agent. | Passed with a missing program. The other two were not run
3 | Open **Dev → AI agents** on the tablet. | The blocked message. | Passed
4 | Run `dev.allow agent.read` and open it without a project. | A message to select a project. | Passed
5 | Select `Demo` and open it. | The name and kind of the agent, without its path. | Passed
6 | Tap an agent that is not available. | A message that points to `agent.list`. | Not run

## Restore

Exit the Host. Restore `agents.json` and the files that the DEV-008 plan changed.
