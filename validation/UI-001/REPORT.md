# UI-001 · Fullscreen checks

Product revision `cd4f68a`, Android debug client 0.10.0, version code 13. Physical checks used the SHIELD Tablet K1 on API 24 in portrait.

## Physical result

| Step | Status and navigation bars | Content size | Sample pad size |
| --- | --- | ---: | ---: |
| Fresh launch | Hidden | 1200 × 1920 px | 504 × 516 px |
| Exit fullscreen | Visible | 1200 × 1776 px | 504 × 444 px |
| Enter fullscreen | Hidden | 1200 × 1920 px | 504 × 516 px |

The Activity content and ScrollView measurements confirmed the height change. The UI automation root reported a bottom coordinate of 1824 in both modes, so it was unsuitable for measuring available height. Android window policy confirmed both bars were hidden, visible and hidden again.

The triangle registered one local touch. The check mark survived the mode changes. Opening the connection dialog temporarily showed the bars. Cancelling the dialog restored fullscreen with the triangle still checked and the client disconnected. No connection request was submitted. No Host, reverse tunnel or firewall change was needed.

## Build and regression checks

| Check | Result | Evidence |
| --- | --- | --- |
| Android | PASS | All 49 tests passed. Coverage includes API 24 and 35, the toggle, focus return, saved choice, pad state, legacy flag preservation and modern transient bar behavior. |
| Reference layouts | PASS | Portrait and landscape rendered with the full viewport and with 72 dp reserved for system bars. Controls and pads fit, remained visible and met the 48 dp touch target minimum. |
| Update | PASS | The debug signer matched 0.9.0. The update preserved app data. The installed APK matched the build byte for byte. Permissions were unchanged and the app opened without a new crash event. A separate Play Store dialog initially covered the app. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning remains open for review. |

## Limits

Landscape, Activity recreation and the API 35 controller were tested in simulation. The physical test did not exercise a manual edge swipe or a live Host connection. The SHIELD finished in fullscreen, disconnected, at 94% charge and 32.6 °C.

[Task](../../tasks/UI-001.md) · [Design](../../specifications/UI-001.md)
