# UI-002 · Interactive button checks

Product revision `f8a7a1d`, Android debug client 0.11.0, version code 14.

| Check | Result | Evidence |
| --- | --- | --- |
| Android | PASS | All 59 tests passed. API 24 and 35 simulations covered independent counts, repeated taps, distinct progress, completion, reset and Activity recreation. |
| Input | PASS | Tests covered a held press, release, cancellation, moving out of bounds, disabled clicks, Enter, accessibility click and the four local IDs. |
| English labels | PASS | A Brazilian Portuguese system locale initially selected the singular English fallback for zero. The explicit zero label passed both locale regression tests. |
| Layout | PASS | Portrait and landscape renders passed with the bars hidden and with space reserved for them. The fixtures show three triangle taps and one cross tap with two distinct pads tested. |
| APK | PASS | The signer matched 0.10.0 and the permissions were unchanged. Updated the physical SHIELD Tablet K1 in place. The installed APK matched the local build byte for byte. The app started without a new crash event. A separate Play Store dialog temporarily covered it. |
| Android lint | WARNING | Zero errors. The existing CustomX509TrustManager warning remains open for review. |

## Physical SHIELD results

The API 24 tablet was in landscape and disconnected from the Host. ADB injected each gesture after checking application focus. The test read the four accessible labels, progress and Reset availability after each step.

| Gesture | Triangle | Circle | Square | Cross | Distinct pads |
| --- | ---: | ---: | ---: | ---: | ---: |
| Start | 0 | 0 | 0 | 0 | 0 |
| Tap Triangle | 1 | 0 | 0 | 0 | 1 |
| Tap Triangle again | 2 | 0 | 0 | 0 | 1 |
| Hold Circle for 950 ms and release | 2 | 1 | 0 | 0 | 2 |
| Drag from Square to Cross and release | 2 | 1 | 0 | 0 | 2 |
| Tap Square | 2 | 1 | 1 | 0 | 3 |
| Tap Cross | 2 | 1 | 1 | 1 | 4 |
| Tap Cross again | 2 | 1 | 1 | 2 | 4 |
| Reset | 0 | 0 | 0 | 0 | 0 |

All checks passed. The drag activated neither button. Reset returned the controls to zero and disabled itself. No Host or USB reverse mapping was used. The tablet finished at 94% charge and 32.9 °C.

Portrait, rotation, keyboard, accessibility activation and explicit Android cancellation events were covered in simulation. The device test used injected input. It did not assess touch sensitivity or a live screen reader.

[Task](../../tasks/UI-002.md) · [Design](../../specifications/UI-002.md)
