# UI-003 · Launcher checks

Product revision `3bcfc9a`, Android debug client 0.14.0, version code 17.

| Check | Result | Evidence |
| --- | --- | --- |
| Android | PASS | All 75 tests passed. API 24 and 35 simulations covered locked tiles, keyboard focus, accessibility activation, restoration, progress and preserving execution feedback without sending another action. |
| Navigation | PASS | The API 24 test covered Android Back from each tool. The keyboard check focused the USB shortcut before sending Enter. |
| Layout | PASS | Connected and offline renders covered 1200 × 1920 and 1920 × 1200, plus reduced viewports for system bars. Tests checked full visibility and touch target size on the deck and both tool screens. |
| APK | PASS | The signature, minimum API and permission list matched 0.13.0. The SHIELD update preserved application data. The installed bytes matched the build. No new app crash was recorded at launch. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning remains. |

## Physical SHIELD

The API 24 tablet reported version 0.14.0 after the in-place update. A Play Store dialog covered the app at launch. Navigation and paired USB checks are pending foreground access.

[Task](../../tasks/UI-003.md) · [Design](../../specifications/UI-003.md)
