# AI-011 · Agent notifications checks

Checked on 2026-12-28 with the Host and ShieldBreaker Dev 0.48.0 from the combined branch of AI-010 through AI-013. On the branch of this feature, all 574 Host and 404 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and two disposable projects. The agents were a real Codex 0.180.0 with `read` access and one with `write` access.

| Check | Observed behavior |
| --- | --- |
| Finished turn | A banner named the agent and the project within a few seconds. With the session screen open, no banner appeared. |
| Several sessions | The latest notice came with a count of two sessions. **Dismiss** removed both. |
| Ended program | After its process was ended on the PC, the banner said that the agent ended. A stopped turn gave no banner. |
| Approval | With AI-013, the banner said that the agent needs an approval, and a tap led to the request. |
| Lost connection | A turn that finished while the tablet was disconnected was announced after the next connection. A restarted Host cleared the earlier notice. |
| Layout | The banner was readable over the header in portrait, landscape and High contrast. Outside full screen it stayed below the system bar. No deck button moved. |

The checks found two defects, which were corrected. After a rotation or a disconnection, the banner covered **Connect**, and only **Dismiss** could free it. The banner now waits for the first answer of the PC. A dialog that explained a tap without a connection closed by itself after about two seconds, and a short message replaced it. Both were checked again on the tablet with the corrected client.

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

A failed turn, a Host without notices and the question timing of the **Dev** button were not checked on hardware. Automated tests cover them. Wi-Fi was not checked.
