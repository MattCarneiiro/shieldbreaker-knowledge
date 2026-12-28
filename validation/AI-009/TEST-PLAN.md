# AI-009 · Claude Code sessions test plan

## Prepare

1. Build the Host and ShieldBreaker Dev from a branch that holds AI-009, AI-003 and the screen of AI-004 to AI-007.
2. Follow the preparation of the [AI-008 test plan](../AI-008/TEST-PLAN.md#prepare) and back up an existing `claude-sessions.json`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and `dev.allow agent.prompt`, and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Without the list file, open the saved conversations of the agent. | No conversation. | Passed
2 | Send a prompt that asks the agent to remember a word, then open the list. | One entry with the date and time. | Not run. The sign-in had expired
3 | Open `claude-sessions.json`. | ID, folder and time, without the word. | Not run. The sign-in had expired
4 | Restart the Host, continue the entry and ask for the word. | The answer holds the word. | Not run. The sign-in had expired
5 | Ask once more, then continue the same entry after another restart. | Both earlier turns are known, so the ID stayed the same. | Not run. The sign-in had expired
6 | Change one digit of the ID in the file, restart and continue it. | "Claude Code could not continue this conversation", and the entry is gone. Note the whole message. | Not run. The sign-in had expired
7 | Write `x` into the file, restart and complete a turn. | The Host works, and the file holds a new list. | Not run. The sign-in had expired

## Restore

Exit the Host. Restore `claude-sessions.json` and the files that the AI-008 plan changed.
