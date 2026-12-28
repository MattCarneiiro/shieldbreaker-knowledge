# AI-013 · Agent approvals test plan

## Prepare

Follow the preparation of the [AI-004 test plan](../AI-004/TEST-PLAN.md#prepare) with a Host and Dev from a branch that has AI-013. Use only the disposable project `Demo`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and `dev.allow agent.prompt`, and select `Demo`. Use a `read` agent, so that changes need an approval.

# | Step | Expected | Result
---:|---|---|---
1 | Ask the agent to create a file, without `agent.approve`. | A **Declined** event, no **Review request** and no file. | Passed
2 | Run `dev.allow agent.approve` and ask again. | **Waiting for your approval** and **Review request**. | Passed
3 | Open the request. | The title, the whole change and the agent's reason marked as its text. | Passed. The reason was seen with a command
4 | Tap **Later**, open it again and press Back, then tap outside. | Nothing is sent and the request keeps waiting. | Passed for **Later** and Back. The dialog left too little space for a tap outside
5 | Tap **Allow**. | An **Allowed** event, and exactly the shown change happens. | Passed
6 | Ask for a command and tap **Decline**. | A **Declined** event, and the command does not run. | Passed
7 | Ask for a long file of about 200 lines. | **Allow** is off until the end was on the screen. No button moves. | Passed
8 | Ask for a file of more than 20 KB. | The Host declines it, and the event says that it is too large. | Passed with the deletion of a file of 21 KB
9 | Ask for a file that contains the character U+202E. | The dialog shows `\u202E` at that place. | Passed
10 | Leave a request unanswered for 5 minutes, then tap **Allow** on the open dialog. | The Host declined it, and the tablet says that it no longer waits. | Passed for the limit. The dialog was not open
11 | While a request is open, run `agent.stop`, then tap **Allow**. | It no longer waits, the turn ends and nothing changes. | Passed
12 | Run `dev.revoke agent.approve` while a request waits and watch the session. | The request is declined, with the reason. | Passed
13 | Show another app's overlay over the dialog and tap **Allow**. | The tap is ignored. | Not run
14 | Read the Host console. | One line per answer with the agent, `Demo` and the decision, and no text. | Passed
15 | Repeat steps 2, 3, 5 and 6 with the other agent, with a command, an edit and a new file. | The same results, and the shown text matches what happens. | Not run. The sign-in of Claude Code had expired

## Restore

Follow the [AI-004 restore](../AI-004/TEST-PLAN.md#restore).
