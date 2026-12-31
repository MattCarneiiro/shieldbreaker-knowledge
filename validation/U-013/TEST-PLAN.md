# U-013 · The tablet shows only what was chosen, test plan

Start with the Windows program and the tablet app of the same version and the paired SHIELD. Before the update, choose **High contrast** and keep one custom page in the old app.

# | Step | Expected
---:|---|---
1 | Update the app and open it. | The theme is still **High contrast**. Nothing of the old pages shows.
2 | Without a screen on the PC, connect. | The tablet says to put the screen together on the PC.
3 | On the PC, put one program on the screen. Tap it on the tablet. | It shows within two seconds, fills the tablet and opens on the PC.
4 | Use 2, 3, 5, 12 and 24 pieces, in portrait and landscape, in both themes. | No hole in a row, no name cut beyond reading, every piece easy to touch. It scrolls only when the pieces don't fit.
5 | Put the volume, the clock and **PC load** on the screen. Drag the volume. | Each is drawn as itself and the volume of the PC follows.
6 | Change the screen on the PC while a finger holds a piece. | The screen changes after the finger lifts.
7 | Put each tool as the only piece and open it. Press Back. | It works, and Back returns to the screen.
8 | Open a tool that needs a project, with none selected. | The choice of project shows, then the tool. **Cancel** stays on the screen.
9 | Rotate with a tool open, then press Back. | The tool stays open and Back returns.
10 | Change the screen on the PC with a tool open. | The tool stays open.
11 | Block a permission of a piece on the PC and tap the piece. Allow it with **Ask the PC**. | A lock, the bar names the permission, and the lock goes away after **Allow**.
12 | Tap **Sleep**. | The tablet asks first.
13 | Make two pages, and a profile rule with the name of one. Bring that program to the front, then tap the other page. | The page follows the program. The page tapped stays until the profile changes.
14 | Disconnect, close the app and open it again. | The last screen, dimmed.
15 | Forget the pairing in **Settings**. | The tablet leads to the pairing and keeps no screen.
16 | Use TalkBack over the pieces. | Each piece has a name and says when it is blocked.
17 | Turn the animations of Android off. | Every state shows at once.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `ScreenViewTest`, `TabletLayoutTest` | 3
2 | `ScreenPlanTest`, `TabletLayoutTest` | 4
3 | `ScreenViewTest` | 3, 6
4 | `ScreenViewTest` | 14
5 | `PermissionAskTest`, `ScreenViewTest` | 11
6 | `ScreenViewTest` | 7, 8
7 | `ScreenViewTest` | 9
8 | `ScreenViewTest` | 4, 16
