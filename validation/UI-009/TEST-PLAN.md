# UI-009 · Visual identity test plan

The [report](REPORT.md) says what was seen and what is open.

Steps 1 to 6 need no device. Steps 7 to 14 need the SHIELD, the Windows program and the app over the version in use.

# | Step | Expected | Result
---:|---|---|---
1 | Draw every screen of the app in both orientations and themes: connected, off, connecting, refused, done, a waiting agent, an empty page and a page in edit mode. | One look, no cut text and no control below 48 dp. | Passed
2 | Draw the dialogs of the pages, projects, Git, tasks, Docker, WSL, servers and agents, with long and missing contents. | As step 1. Every button is whole. | Passed
3 | Draw every window of the Windows program at 100 and 125 percent: connected, waiting, not paired, small, large, each settings page, each entry with an error, a message, a question and the menu. | As step 1. | Passed
4 | Draw the same windows with the colors of a contrast theme. | Every state is clear without the green. | Passed, simulated
5 | Compare the colors and icons of both programs with `design/`. | They match. | Passed
6 | Run all tests and lint. | They pass. | Passed
7 | Install the app over the one in use. | Pages, buttons, widgets, theme, pairing and address stay. | Partial
8 | Touch pieces with one and several fingers, with a fast and a slow PC. | They light at once, show the wait and show the result. | Partial
9 | Turn the tablet, change places and scroll a long page. | No visible jump and no missed frame. | Partial
10 | Leave the app on Home for ten minutes. | It draws only at a new minute or a new state. | Partial
11 | Use the app with TalkBack and with a keyboard. | Every piece has a name and a role, and the focus is visible. | Pending
12 | Turn the animations of Android and of Windows off. | States appear at once. | Pending
13 | Use the Windows program with the mouse, the keyboard, Narrator, a real contrast theme and at 150 and 200 percent. | Every control is reachable, named and whole. | Pending
14 | Look at the icon near the clock in the three states, on a dark and a light taskbar. | The states differ by shape too. | Pending

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `LauncherTest`, `TabletLayoutTest` | 1
2 | `DeckButtonTest`, `DeckPagesTest`, `DeckWidgetTest` | 8
3 | `RemoteActionsTest` | 8
4 | `DeckLayoutStoreTest`, `LayoutTransferTest`, `AutoConnectTest` | 7
5 | `TabletLayoutTest`, `DesignTest`, `DesignTests`, `ProjectPickerTest` for the buttons of a narrow dialog | 1 to 5
6 | `TabletLayoutTest` for the size, `DesignTests` for the contrast of texts | 11, 13
7 | None. | 12
8 | None. | 10
