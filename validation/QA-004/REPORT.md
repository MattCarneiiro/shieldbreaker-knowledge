# QA-004 · Hardware checks

Checked on 2026-12-28 with ShieldBreaker Dev 0.48.0 on the SHIELD Tablet K1 (API 24), over USB.

## Measurements

| Measure | Result | Limit |
| --- | --- | --- |
| Cold start | 385 to 708 ms in five starts, no crash | Under 2 s |
| CPU while idle and connected | About 1.1% of one core | Under 5% |
| CPU in constant use | About 7.3% of one core over 30 minutes | None |
| Memory | 68 to 97 MB over 30 minutes and 35 rounds of use. The peaks stayed level, and the lowest values rose by about 4 MB. | No steady growth |
| Temperature | 31.5 to 33.2 °C | Under 40 °C |
| Charge | From 97% to 93% in 30 minutes, with the cable in a USB port of the PC and the screen on | No falling charge |

The charge failed its limit. That port does not give enough power for constant use. At this rate a full battery lasts about 12 hours. A desk panel needs a stronger port or a wall charger with Wi-Fi.

The rise of the lowest memory values is small, but only a longer run can show whether it goes on.

## Behavior

| Check | Observed behavior |
| --- | --- |
| Update | 0.48.0 replaced 0.29.0. The deck file kept its hash, and the pairing worked. |
| Scrolling | Half of the frames of a long agent text took 5 ms or less, and 5% took more than 22 ms. For a run output the values were 6 and 28 ms. |
| Orientations | The deck and **Dev** were complete in portrait and landscape. |
| High contrast | The deck and **Dev** were readable in both orientations. |
| Restart | After a restart of the tablet, the deck and the pairing were unchanged, and it connected. |

The clock of the tablet is one hour ahead, because its old time zone data still has daylight saving time in Brazil. The Clock widget shows that hour.

The Wi-Fi of the tablet can't stay on a WPA3 network. See the [connectivity checks](../QA-002/REPORT.md#wi-fi).

## Not tested

Four fingers on **Touch test**, a real Docker container, a terminal of a WSL distribution and a signed-in Claude Code. DEV-006, DEV-007, DEV-012, AI-008 and AI-009 keep their open checks.
