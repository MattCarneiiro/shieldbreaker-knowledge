# AI-013 · Agent approvals checks

Checked on 2026-12-28 with the Host and ShieldBreaker Dev 0.48.0 from the combined branch of AI-010 through AI-013. On the branch of this feature, all 735 Host and 450 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and two disposable projects. The agents were a real Codex 0.180.0 with `read` access and one with `write` access.

| Check | Observed behavior |
| --- | --- |
| Grant | Without `agent.approve`, Codex was declined at once and no file appeared. |
| Allow | The dialog showed the whole change. After **Allow**, exactly that file was created. |
| Decline | The command and the reason of Codex were shown apart. After **Decline**, the command did not run. |
| Long request | For a file of 200 lines, **Allow** stayed off until the end was on the screen. The buttons kept their places. |
| Large request | The deletion of a file of 21 KB was declined, and the event said that it is too large. |
| Hidden character | U+202E appeared as `\u202E`. |
| No answer | The Host declined a request after 5 minutes, and the event said why. |
| Stop and revoked grant | `agent.stop` and `dev.revoke agent.approve` declined an open request. **Allow** then said that it no longer waits. |
| Console | One line per answer with the agent, the project and the decision, and no text. |

Codex sent no request to write in a folder until the session ends. The Host declines such a request, and automated tests cover it.

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

A tap while another app covers the screen and an expired request with its dialog open were not checked on hardware. Automated tests cover the second one. Approvals of Claude Code need a signed-in Claude Code. Wi-Fi was not checked.
