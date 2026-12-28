# AI-002 · Codex adapter checks

Checked on 2026-12-27 with the Host and ShieldBreaker Dev 0.44.0 from the combined branch of AI-001 through AI-009. On the branch of this feature, all 427 Host and 278 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and a disposable project. The agent was a real Codex 0.180.0 with `read` access.

| Check | Observed behavior |
| --- | --- |
| Answer | Codex read a file of the project and described it. The command appeared without its shell. |
| Read access | Codex asked to create a file. The Host declined, the tablet said so and no file appeared. |
| Host exit | No `codex.exe` of the Host stayed after an exit during a turn. |

## Real Codex on the PC

A temporary program outside the repository ran the adapter with Codex 0.180.0 in disposable folders, without the tablet.

| Check | Observed behavior |
| --- | --- |
| Interruption | A turn ended in under a second, and the next prompt worked. |
| Running command | At first, a `ping` of the turn kept running after the interruption. The Host now also asks Codex to end such commands, and the repeated check found no `ping`. |
| Write access | Codex created a file without an approval. The first command in a new folder took over 50 seconds once. Later ones took less than a second. |

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

Write access was not checked from the tablet. Subagents, network failures and other versions of Codex were not checked with a real Codex. The slow first command was seen once, and its cause is not confirmed. Wi-Fi was not checked.
