# AI-008 · Claude Code adapter test plan

## Prepare

1. Build the Host from a branch that holds AI-008. Checks 3 to 8 also need the screen of AI-004 to AI-007.
2. Register a disposable Git project named `Demo`, as in the [DEV-008 test plan](../DEV-008/TEST-PLAN.md#prepare), and back up an existing `agents.json`.
3. Add a `claude_code` agent with the path of a signed-in `claude.exe` and `read` access. Note its version.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and `dev.allow agent.prompt`, and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Run `agent.list`. | The agent without "not available". | Passed
2 | Open **Dev → AI agents** on the tablet. | The agent is available. | Passed
3 | Send a prompt that asks what the project holds. | Activities and an answer arrive, and the turn completes. | Not run. The sign-in had expired
4 | Ask for a new file. | A notice that the request was declined, and no file. | Not run. The sign-in had expired
5 | Change the access to `write`, restart the Host and ask again. Then ask for a command that changes something, such as `git commit`. | The file appears. The command is declined. | Not run. The sign-in had expired
6 | Ask for a long answer and interrupt it. Send another prompt. | The turn is interrupted without an error, and the next one completes. | Not run. The sign-in had expired
7 | Exit the Host during a turn and open Task Manager. | No `claude.exe` of the Host is left. | Not run. The sign-in had expired
8 | Read the Host console. | No prompt, answer, command or path of the agent. | Not run. The sign-in had expired

## Restore

Exit the Host. Restore `agents.json` and the files that the DEV-008 plan changed.
