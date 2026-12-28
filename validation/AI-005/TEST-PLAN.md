# AI-005 · Event streaming test plan

## Prepare

Follow the preparation of the [AI-004 test plan](../AI-004/TEST-PLAN.md#prepare). Put a small text file in `Demo`.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB. Run `dev.allow agent.read` and `dev.allow agent.prompt`, and select `Demo`.

# | Step | Expected | Result
---:|---|---|---
1 | Start a new session and ask the agent to read the file and describe it. | The screen opens with your prompt. Activities and the answer arrive while the agent works. | Passed
2 | Read the Host console. | One line says that the tablet reads the session, without any text of it. | Passed
3 | Ask for a long answer. Scroll up while it arrives, wait, then scroll to the end. | The view stays in place, then follows new lines again. | Passed
4 | Tap **Prompt**, send a question and wait. | The screen returns with the whole conversation and the new answer. | Passed
5 | Tap **Prompt** and cancel. | The screen returns. | Passed
6 | Open the screen, then run `dev.revoke agent.read`. | The blocked message replaces the text. | Passed
7 | Allow it again, open a session and exit the Host. | The screen closes. | Passed
8 | Check the text in landscape and with the High contrast theme. | Every kind is readable, and the buttons stay visible. | Passed for prompts, messages and commands. Errors were not run with High contrast

## Restore

Follow the [AI-004 restore](../AI-004/TEST-PLAN.md#restore).
