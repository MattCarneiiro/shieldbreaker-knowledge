# UI-007 · Theme checks

Dev 0.17.0 built successfully. All 89 unit tests passed. Lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

## Physical SHIELD

The Dev package was updated on the SHIELD Tablet K1 (API 24). Its saved USB enrollment worked with the existing Windows Host.

On a custom page with Connection and Host uptime widgets and a counter button, the Dev client switched from Original to High contrast and back during one authenticated USB session. The page and the result **PC counter · 1** remained visible. On the final build, displayed uptime advanced from 9 to 19 to 39 seconds. The Host logged one counter increment, one session opening and one closure. The test removed its temporary USB reverse mapping.

The first visual check exposed unreadable labels on custom buttons in Original on API 24. The final APK explicitly colors button fills and labels. The repeat USB run confirmed readable buttons and feedback in both palettes. An automated check verifies that switching back restores the intended colors.

On the initial build, the same page and High contrast selection survived both portrait and landscape rotation. The original rotation settings were restored. A repeat of the physical rotation check after the color fix was interrupted by ADB disconnecting before any rotation setting changed. The final APK passed the automated saved-state checks on API 24 and 35.

The USB connection needed a cable reconnection before installation. The known Play Store crash dialog recurred during the retest. The Play Store process was stopped for the run, without clearing its data.
