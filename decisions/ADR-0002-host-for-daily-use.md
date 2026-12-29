# ADR-0002 · Host for daily use

Status — Accepted for design by MattCarneiiro on 2026-12-29. No code exists yet.

## Context and constraints

Version 0.1.0 works, but each day starts with a script in PowerShell, a console window that stays open and one command per grant. The connection ends whenever the tablet app leaves the screen. Projects and slots are edited by hand in JSON files.

## Alternatives and choice

Question | Alternatives | Maintainer decision
---|---|---
Where are grants and settings managed? | A local page in the browser, a Windows program, or the tablet. | A Windows program with an icon near the clock
Which grants survive a restart? | All, only the marked ones, or only low-risk ones. | All that the user allowed
How does the tablet connect? | USB, Wi-Fi, or both. | Both, and the tablet uses what is available

## Consequences

- The tablet still can't grant anything. Only the person at the PC can.
- This replaces one rule of [MAC-001](../specifications/MAC-001.md): grants no longer end when the Host exits. Whoever holds the unlocked, paired tablet can use every allowed action after a restart of the PC, including scripts, Docker and the approval of agent requests.
- The grants are in a file of the Windows user. A program that runs as that user can change it, as it can already change the other configuration files.
- The PC keeps one port open on private networks while Wi-Fi is on.
- The Host starts `adb` for USB. The user still installs Platform-Tools.
- The console Host stays for development and tests, with the same rules for grants as before.

## Evidence and decision

The maintainer chose each option from a list on 2026-12-29. See [U-001](../specifications/U-001.md), [U-002](../specifications/U-002.md), [U-003](../specifications/U-003.md) and [U-004](../specifications/U-004.md).
