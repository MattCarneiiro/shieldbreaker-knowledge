# U-010 · State of the PC test plan

Start with the Windows program and the tablet app of the same version, the paired SHIELD connected, and `pc.status` off. Have the Task Manager of Windows at hand.

# | Step | Expected
---:|---|---
1 | Open **Control** and scroll to the end. | **State of the PC** shows gauges with a lock and tells what to allow. A touch tells it in the bar.
2 | Allow `pc.status` in the group **This PC** of the Windows program. Wait 15 seconds. | The lock goes away and the values appear. The processor follows one reading later.
3 | Compare with the Task Manager and File Explorer. | Processor and memory are close. The free space of the disk of Windows matches, in whole GB.
4 | Start something heavy on the PC, then stop it. | The processor gauge walks up and down without a jump of the screen.
5 | Fill the memory or the processor above 90 %. | The gauge has the heat tone and says that it is high.
6 | Look at the battery on a laptop, with and without the charger. On a desktop PC look again. | The laptop shows the battery and its charging state. The desktop PC shows no battery gauge.
7 | Add the widget **PC load** to a page, with one, three and four widgets. | One piece with CPU and RAM. Nothing is cut.
8 | Turn the tablet to portrait and landscape. Use both themes. | Everything is whole and readable.
9 | Turn the animations of Android off. | The values change at once.
10 | Use TalkBack on the panel and on the widget. | One sentence for all gauges, and no speech on each change.
11 | Send the app to the background for a minute and come back. | The values are fresh again within a few seconds.
12 | Look at the log of the PC while the panel is open, allowed and then blocked. | No line for each reading. A blocked request is logged once.
13 | Export the layout file with the widget and import it again. | The widget stays on its page.
14 | Disconnect. | The gauges say that the tablet is not connected.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `PcStatusTests`, `ContractTests`, `PcStatusTest` | 2, 3
2 | `PcStatusTests`, `PcStatusTest` | 4
3 | `PcStatusTest` | 5
4 | `PcStatusTests`, `PcStatusScreenTest` | 6
5 | `PcStatusTest` | 7, 13
6 | `PcStatusTest` | 11
7 | `PcStatusTest`, `SecurityPermissionTests` | 1, 12
8 | `PcStatusScreenTest` | 14
