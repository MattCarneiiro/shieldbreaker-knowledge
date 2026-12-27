# MAC-010 · Media key checks

Checked on 2026-12-26 with the Host and ShieldBreaker Dev 0.23.0 built from the feature branch. The SHIELD Tablet K1 (API 24) used its existing USB pairing. A test player with three silent tracks and a volume monitor recorded the effect on Windows.

| Check | Observed behavior |
| --- | --- |
| Startup and saving | Six `media.` actions and macro 1 loaded, all blocked. Saving seven buttons sent nothing to the Host. |
| Blocked keys | Each key was denied. The player and volume did not change. |
| Play/pause | Two taps paused and resumed the player. The foreground window did not change. Next track stayed blocked. |
| Next and previous | Next moved from track 2 to 3. Two previous taps moved to tracks 2 and 1. |
| Volume | Three taps up and three down moved the volume by 2 points each, from 20% to 26% and back. |
| Mute | Two taps muted and unmuted. |
| Quick taps | Six quick taps produced six console lines and six volume steps. |
| Macro | Without the mute grant, the tablet showed **Could not run** and the console listed `media.mute`. With it, Windows muted and unmuted about two seconds later. |
| Host restart | The saved button remained and mute was **Blocked** again. |
| Landscape D-pad | Focus moved down the options to **Run PC macro 1**, the 21st. The dialog buttons stayed visible. |

Not tested: a volume key held on the PC keyboard and an elevated foreground app. Host tests cover the held key. The foreground check used an ordinary window instead of Notepad.

The original volume was restored. The test player, configuration, deck pages and USB mapping were removed.
