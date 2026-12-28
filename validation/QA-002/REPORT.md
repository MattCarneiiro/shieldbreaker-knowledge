# QA-002 · Connectivity checks

Checked on 2026-12-28 with ShieldBreaker Dev 0.48.0. The USB steps used the Host from `main` before QA-001 and QA-003. A connection and a restart of the Host were repeated with both features included.

## USB

| Check | Observed behavior |
| --- | --- |
| Five connections | Each opened in 97 to 294 ms. The Host logged five openings and five closures. |
| Host off for over a minute | The tablet showed **Reconnecting…** and connected 14.7 s after the Host was ready, without a tap. |
| Lost link | After `adb reconnect`, the Host closed the session in 281 ms. The session returned 0.8 s after the mapping was restored. |
| **Disconnect** while reconnecting | No session opened in the following 32 s with the Host ready. |
| Project and grants | The new session had no project. The grant stayed until the Host exited and was gone after its restart. |
| Home and screen off | Both ended the session, and the tablet said **Disconnected**. **Connect** worked again. |
| Long session | One session stayed open for over 30 minutes while the deck, the agent and the projects were used 35 times. The Host logged no closure. |

Turning the screen off or leaving the app ends the session by design. For a tablet that stands on a desk, a new tap on **Connect** each time is inconvenient. The maintainer decides in QA-005 whether that changes.

After a restart of the tablet, the running `adb` server of the PC did not list it, although Windows did. A new `adb` server found it at once. The troubleshooting page has to say so.

## Wi-Fi

These steps used the combined branch of QA-001, QA-003 and QA-006, with both devices on a WPA2 network.

| Check | Observed behavior |
| --- | --- |
| Firewall question | When the Host first listened on Wi-Fi, Windows asked, and the answer was **Allow**. Windows then made two rules for the program with any port and any address. They were replaced by the rule of this check: one program, one port and one tablet address. |
| Connection | The header showed **Wi-Fi · Connected**, and `host.connection` said `connected via Wi-Fi`. No USB mapping existed. |
| Host restart | After about 20 s off, the session returned 5.2 s after the Host was ready, without a tap. |
| Wi-Fi off and on | The Host closed the session 14.7 s after the tablet turned its Wi-Fi off. The tablet showed **Reconnecting…**. The session returned 12.3 s after Wi-Fi was on again, 3.9 s after the tablet had an address. |
| Functions | An action, a task with its output and a Codex prompt with its answer worked as over USB. |
| Blocked by Windows | With the rule removed and the Host running, no session opened. **Connect** kept showing **Reconnecting…**, and **Verify once** ended with **Wi-Fi not verified**. Nothing fell back to USB or plaintext. |
| End | No rule, no Host and no listener remained. |

The tablet could not use the other network of the PC, which is WPA3-Personal. It joined the 5 GHz and the 2.4 GHz name and left again each time, with `Failed to configure IGTK to the driver` in its log. WPA3 needs management frame protection, which the Wi-Fi driver of this tablet does not appear to support. The troubleshooting page has to say so.

## Not tested

A real unplugged cable and a PC that sleeps.
