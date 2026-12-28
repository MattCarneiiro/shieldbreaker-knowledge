# AI-002 · Codex adapter test plan

No tablet request starts a session in this feature. Checks 3 and 4 run with the builds that add the session requests, from AI-003 on.

## Prepare

1. Sign in to Codex on the PC and note the path of `codex.exe`.
2. Build the Host and ShieldBreaker Dev from `feature/AI-002-codex-adapter`. Register a disposable project named `Demo`, as in the [DEV-008 test plan](../DEV-008/TEST-PLAN.md#prepare).
3. Back up an existing `agents.json` and add a `codex` agent with `read` access.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read`.

# | Step | Expected | Result
---:|---|---|---
1 | Select `Demo` and open **Dev → AI agents**. | The Codex agent is not marked as unavailable. | Passed
2 | Rename `codex.exe` in `agents.json` to a missing file and restart the Host. | A warning without the path, and no agent. | Passed
3 | With a later build, open a conversation and send a prompt that only reads files. | An answer arrives, and `agent.list` shows the turn as completed. | Passed
4 | With a later build, ask for a file change with `read` access. | The change is declined, and no file changes. | Passed
5 | Exit the Host during a turn and check the running processes. | No `codex.exe` of the Host stays. | Passed

## Restore

Exit the Host. Restore `agents.json` and the files that the DEV-008 plan changed.
