# U-007 · Real volume and PC keys test plan

No report yet. The steps below are open.

Start with the Windows program and the app of the same version, the paired SHIELD on the cable, an unlocked PC with sound playing, and the volume of Windows in view. `media.level` and the five permissions of the keys are off.

# | Step | Expected
---:|---|---
1 | Look at **Home** and **Control**. | The bar shows a lock. The level of the PC does not change.
2 | Tap the bar, then tap mute. | The tablet tells to allow `media.level`.
3 | Allow `media.level`. Change the screen, or tap the bar. | The lock goes away and the level and the mute match Windows.
4 | Slide the bar slowly and quickly. | The volume of the PC follows. The bar does not jump back under the finger.
5 | Tap mute, move the bar, tap mute again. | The PC stays muted while the level changes, then plays at the new level.
6 | Change the volume and the mute on the PC. | The bar follows within five seconds.
7 | Use **Volume up**, **Volume down** and **Mute** of the controller. | The bar follows at once.
8 | Change the default output device of Windows, then slide the bar. | The new device changes.
9 | Disable every output device. | The bar says that there is no sound device.
10 | Open the group **This PC** and tap each piece without its permission. | A lock shows and nothing happens on the PC.
11 | Allow them. Tap **Desktop**, then **Task view**. | The desktop shows, then all windows.
12 | Tap **Screenshot**. | A new picture is in the Screenshots folder of Windows.
13 | Hold Shift on the PC and tap **Desktop**. | It is refused.
14 | Look at **This PC** in the app and in the Windows program. | There are five keys and none for the screen alone.
15 | Tap **Lock**, then tap **Desktop**. | The PC locks. The shortcut is refused.
16 | Unlock. Tap **Sleep** and cancel. | Nothing happens.
17 | Tap **Sleep** and confirm. Then wake the PC. | The tablet gets the answer, the PC sleeps and the connection returns after the wake.
18 | Put a piece of **This PC** on a page and in a macro, and use both. | The same result.
19 | Turn the tablet to landscape. Use both themes and TalkBack on the bar. | Everything is reachable, named and whole. TalkBack reads and changes the level.
20 | Read the log of the PC. | Mute changes have a line. Level changes have none.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `VolumeTest` | 3
2 | `VolumeTest` | 4
3 | `VolumeTest` | 6
4 | `AudioLevelTests`, `VolumeTest` | 5
5 | `PcKeyTests`, `PcKeysTest` | 11, 12, 14, 15
6 | `PcKeyTests`, `PcKeysTest` | 16, 17
7 | `AudioLevelTests`, `VolumeTest`, `PcKeysTest` | 1, 2, 10
8 | `PcKeyTests` | 13
