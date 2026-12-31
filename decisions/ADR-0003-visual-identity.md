# ADR-0003 · One drawn identity for both programs

Status — Accepted for design by MattCarneiiro on 2026-12-30.

## Context and constraints

The app and the Windows program looked generic and did not match. The maintainer asked for an identity of our own: inspired by the SHIELD devices, with something fluid that breaks out of them. The tablet runs Android 7 on a Tegra K1, so the system has no blur behind a view and no shaders. The Windows program uses Windows Forms. Nothing of NVIDIA may be copied: no logo, name, icon, picture or typeface.

## Alternatives and choice

Question | Alternatives | Choice
---|---|---
How does glass look without blur? | A real blur of the background, pictures made in advance, or gradients and edges drawn by code. | Drawn by code. A blur is too slow on this tablet, and pictures fit only one size.
Where do colors, shapes and icons live? | In each program, or in one place. | In `design/` of the product. A script writes the Android files and the Windows icon. The Windows program reads the same files.
Which typeface? | The ones of the systems, or one of our own. | Our own for titles and labels, made from Inter with cut curves, under the SIL Open Font License. Long texts keep the typeface of the system.
Which user interface technology? | Compose and WPF, or the ones that exist. | Android Views and Windows Forms stay. No new dependency.

## Consequences

- A change of a color or an icon is made once. A test on each side finds a file that does not match.
- The script needs Python with Pillow. Only who changes the design needs it.
- The release package also holds the license of the typeface.
- Android 12 and later could blur. They look the same as Android 7 for now.

## Evidence and decision

The maintainer saw seven pictures of the direction on 2026-12-29 and approved it with three changes: a quieter Play button, a quieter USB piece on Windows, and movement that confirms a touch at once. See [UI-009](../specifications/UI-009.md).
