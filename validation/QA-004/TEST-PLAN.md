# QA-004 · Hardware test plan

Use client 0.48.0 on the physical SHIELD Tablet K1 with the matching Host. Keep the serial number and raw logs outside Git.

## Tablet

Step | Action | Expected | Result
---:|---|---|---
1 | Install 0.48.0 over 0.29.0. | Pages, theme and pairing stay. | Passed
2 | Start the app five times after a forced stop. | The deck appears in under two seconds, and no crash is logged. | Passed
3 | Switch pages, scroll a long agent text and open each screen in both orientations. | Taps answer at once. Nothing is cut. | Passed for the deck, **Dev**, a run output and an agent text. Not every screen was opened in landscape
4 | Read the memory after 30 minutes of use. | It does not keep growing. | Passed
5 | Read the CPU use of the app while connected and idle. | It stays under 5% of one core. | Passed
6 | Read the battery and temperature during a 30-minute session on USB. | The temperature stays under 40 °C, and the charge does not fall. | Failed. The charge fell from 97% to 93%. The temperature passed
7 | Press all four pads of **Touch test** together. | All four react. | Not run
8 | Repeat the main screens with **High contrast**. | All text is readable. | Passed for the deck and **Dev**
9 | Restart the tablet and open the app. | Pages, theme and pairing stay. | Passed

## Checks left open by earlier features

Step | Action | Expected | Result
---:|---|---|---
10 | List, stop, start and restart a real container (DEV-006, DEV-007). | The tablet shows the real state after each action. | Not run
11 | Open a terminal of a WSL distribution from the tablet (DEV-012). | The terminal opens on the PC. | Not run
12 | Send a prompt to a real Claude Code, read its answer, answer an approval, stop a turn and continue the conversation (AI-008, AI-009, AI-010 to AI-013). | It works as with Codex. | Not run
