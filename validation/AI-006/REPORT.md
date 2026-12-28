# AI-006 · Execution state checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 488 Host and 346 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Codex 0.180.0 with `read` access.

| Check | Observed behavior |
| --- | --- |
| Working | The state showed the running time, and **Prompt** was off. |
| Ready | After the answer, the state said that the turn completed, and **Prompt** was on. |
| Current session | The screen returned with all events. In another project, no session was found and a new one was offered. |
| Ended agent | After the agent process was ended on the PC, the text stayed readable and both **Prompt** and **Stop** were off. `agent.list` showed the session as ended. |

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

An idle session that stays open for a minute and the waiting state were not checked. The Host declines approvals at once until AI-013. Wi-Fi was not checked.
