# MAC-014 · Layout file checks

Checked on 2026-12-26 with ShieldBreaker Dev 0.23.0 built from the feature branch on the SHIELD Tablet K1 (API 24). The original layout was exported first and restored at the end.

| Check | Observed behavior |
| --- | --- |
| Export | The picker suggested `shieldbreaker-layout.json`, and **Layout exported** appeared. |
| File content | The file had only the format, version, theme, selected page, page names, buttons and widgets. |
| Import | The confirmation showed 2 pages, 3 buttons and 3 widgets. **Replace** restored the pages, buttons, widgets, selected page and High contrast. |
| Relaunch | The imported layout remained after a force-stop. The app started disconnected. |
| Cancel | Closing the export picker and cancelling the confirmation changed nothing. |
| Invalid files | A truncated file, another version, an unknown action and a duplicate button name were each rejected. The layout did not change. |
| Paired session | Opening the import picker ended the session. The Host logged no action. |
| Rotation | After rotating with the picker open, the confirmation appeared and **Replace** worked. |
| D-pad | **Layout** and its dialog were reachable in both orientations. The header fit without cut-off text. |
| Permissions | Android listed only network permissions. |

This picker ignores taps sent by ADB, so files were selected with the keyboard. Importing by finger still needs a check. When a name already existed, the picker created a second file instead of offering to replace it.

The later [combined check](../DEV-001/REPORT.md#combined-check) reconnected after an import without pairing again.

Not tested: overwriting a file, closing the import picker without a choice, a long page name on the tablet, relaunching after each rejected file, and moving files between Dev and ShieldBreaker. The test files were deleted and the picker's storage setting was restored.
