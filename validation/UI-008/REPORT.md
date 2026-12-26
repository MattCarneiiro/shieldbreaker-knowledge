# UI-008 · Layout persistence checks

Dev 0.18.0 built successfully. All 97 Android tests passed. Lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

## Physical SHIELD

ShieldBreaker Dev was updated in place from 0.17.0 to 0.18.0 on the SHIELD Tablet K1 (API 24). Both app packages remained installed, and each still had its pairing records. The known Play Store crash dialog was dismissed to allow device input.

Two temporary pages were created. The first had the Count button configured to increment and the Clock widget. The second had the Clear button configured to reset and the Connection and Host uptime widgets. High contrast and the second page were selected.

The test force-stopped only ShieldBreaker Dev, confirmed that its process ended and relaunched it. The new process restored the second page, High contrast, the order of both pages, both configured actions and all three widgets. The app opened disconnected and both configured buttons were disabled.

After deleting the first page and removing the Connection widget from the second, a second force-stop and relaunch preserved both deletions. The remaining page, its reset button and the Host uptime widget still loaded. The temporary page was then removed, and the previous page selection and theme were restored.

The physical check covered process restarts and local state. The button assignments were inspected in the editor and no remote actions were sent.
