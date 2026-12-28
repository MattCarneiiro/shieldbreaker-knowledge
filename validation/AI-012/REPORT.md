# AI-012 · Code changes viewer checks

Checked on 2026-12-28 with the Host and ShieldBreaker Dev 0.48.0 from the combined branch of AI-010 through AI-013. On the branch of this feature, all 635 Host and 424 Android tests passed.

## Physical SHIELD USB

The SHIELD Tablet K1 (API 24) used its existing pairing and two disposable projects. The agents were a real Codex 0.180.0 with `read` access and one with `write` access.

| Check | Observed behavior |
| --- | --- |
| Changed file | `notes.txt` showed `+1 −1` and one line of each color, with its context. |
| New file | Lines that start with `-` had one `+` before their own text. |
| Deleted file | Every line had one `-`. |
| Renamed file | The list showed `hello.txt → moved.txt`, and the diff showed only the added line. |
| Large diff | A deleted file of 1,000 long lines was cut after line 471, and the screen said so. The lines arrived without a tap, and the text scrolled in both directions. |
| Empty list and declined edit | The list was empty after a declined edit and explained that terminal commands are not shown. |
| Console | One line per opened diff, without a path or content. |

The test configuration, the test conversations and the USB mapping were removed, and the earlier Dev 0.29.0 client was installed again.

## Not tested

Changes of Claude Code need a signed-in Claude Code. Subagents were not checked. Wi-Fi was not checked.
