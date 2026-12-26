# MAC-004 · Keyboard shortcut checks

The .NET 10 Release build passed all 91 Host tests with simulated keyboard input. The Android Dev 0.19.0 build passed all 99 tests. The six action fixtures passed schema validation. Lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

## Physical SHIELD and Windows

The Dev package was updated in place on the SHIELD Tablet K1 (API 24). Its saved pairing worked with the Windows Host over USB after reconnecting the cable. A scratch tab contained 23 characters in Windows Notepad. The app's existing tabs were left open.

| Check | Observed behavior |
| --- | --- |
| Default and independent grants | The tablet reported **Blocked** for Ctrl+A before a grant. Ctrl+F remained blocked after only Ctrl+A was granted. |
| Ctrl+A | One tablet tap reported **Sent**. Notepad highlighted the entire scratch line and showed 23 of 23 characters selected. |
| Ctrl+F | After granting Ctrl+F, one tap reported **Sent**. Notepad opened its Find bar with the selected scratch text in the search field. |
| Revocation and counter regression | Both shortcuts reported **Blocked** after revocation. An independently granted counter action returned 1. |
| Host and cleanup | The Host recorded one successful delivery per shortcut and one USB session opening and closure. The USB reverse mapping, temporary tablet page and scratch Notepad tab were removed. |
