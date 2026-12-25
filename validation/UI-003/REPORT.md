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

**PASS** on the SHIELD Tablet K1 running Android API 24 and client 0.14.0. After the user dismissed a Play Store dialog, the test verified app focus before injecting input through ADB. It used the existing pairing and a temporary USB reverse tunnel to the MAC-003 Windows Host.

| Check | Observed behavior |
| --- | --- |
| Offline deck | Both PC shortcuts were visible and disabled. All four USB tools were enabled. The in-app return control opened the deck again. |
| Local progress | Tapping Triangle advanced progress to 1/4. Android Back returned to the deck with 1/4 on the shortcut. The touch screen still showed 1/4 after connecting. |
| Navigation while connected | Local Reset returned progress to 0/4. Both tool screens returned to the deck with the PC result still at 1. No extra Host action was logged. All four USB operations were disabled during the session. |
| Remote counter | Six requests produced six matching decisions. Increment was blocked, then returned 1 after a grant. Reset was blocked. A console increment reached 2, the next tablet increment returned 3, an authorized reset returned 0 and a final increment was blocked after revocation. |
| Session | The displayed uptime advanced from 1 to 41 seconds. The Host recorded exactly one session opening and one closure. The PC shortcuts were disabled again after disconnect. |
| Cleanup | The Host listed both grants as blocked and exited with code 0. A separate check confirmed that the USB mapping and Windows listener on port 38471 were gone. |

The tablet reported 96% charge at both checks. The battery temperature was 33.4 °C before the run and 33.7 °C afterward. This run used USB and injected input. Wi-Fi, live screen reader use and physical keyboard operation were outside the device check.

[Task](../../tasks/UI-003.md) · [Design](../../specifications/UI-003.md)
