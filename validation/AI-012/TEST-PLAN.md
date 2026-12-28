# AI-012 · Code changes viewer test plan

## Prepare

Follow the preparation of the [AI-004 test plan](../AI-004/TEST-PLAN.md#prepare), with `"access": "write"`. In `Demo`, create a text file `notes.txt` with a few lines and a file `old.txt`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and `dev.allow agent.prompt`, and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Send a prompt and open **Changes** before the agent edits anything. | The list is empty and says that terminal commands don't appear. | Passed
2 | Ask the agent to change one line of `notes.txt` and open **Changes**. | One **Modified** entry with `+1 −1`. | Passed
3 | Open the entry. | One `-` line and one `+` line, each in its own color, and no doubled signs. | Passed
4 | Ask for a new file whose lines start with `-`, and open its diff. | **Added** with Codex and **Modified** with Claude Code. Every line has one `+` before its own text. | Passed with Codex
5 | Ask to delete `old.txt` and open its diff. | With Codex, **Deleted** and every line with one `-`. | Passed
6 | Ask Codex to rename a file and change a line. | The entry shows `old → new`, and the diff has no full path. | Passed
7 | Ask for a file of 1,000 long lines, open it and scroll in both directions. | All lines arrive without a tap, the scrolling is smooth and a cut diff says so. | Passed with a deleted file of 1,000 lines, cut after line 471
8 | Tap **Back** twice, once with the button and once with the Back key. | The list, then the session screen. | Passed
9 | Switch to the high contrast theme and open a diff. | Lines and signs are readable. | Passed
10 | Read the Host console. | One line per opened diff, without a path or content. | Passed
11 | Set `"access": "read"`, restart the Host and ask for an edit. | The declined edit doesn't appear. | Passed
12 | Run `dev.revoke agent.read` and tap **Changes**. | The blocked message. | Passed. The blocked message had already replaced the session screen

## Restore

Delete the test files in `Demo`. Follow the [AI-004 restore](../AI-004/TEST-PLAN.md#restore).
