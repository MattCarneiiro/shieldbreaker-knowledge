# ADR-0004 · A screen that the owner puts together on the PC

Status — Accepted for design by MattCarneiiro on 2026-12-31. Only the shared types and messages exist.

## Context and constraints

After [UI-009](../specifications/UI-009.md) and U-005 to U-011, the tablet opens with every function in reach. In use, that is too much on one screen. Someone who only reviews code wants one button for it and nothing else.

## Alternatives and choice

Question | Alternatives | Maintainer decision
---|---|---
What does the tablet show? | Every function, or only what the owner chose. | Only what the owner chose
Where is the screen put together? | On the PC and the tablet, or only on the PC. | Only on the PC, by dragging
What does placing a piece do to its permission? | Allow it at once, leave it separate, or ask for risky ones. | Allow it at once, and block it again when the last piece that needs it goes
How does a change by Claude reach the tablet? | At once with the permissions, at once without them, or as a proposal to accept. | At once, with the permissions

## Consequences

- The places **Home**, **Control**, **Projects** and **Agents**, the catalogue and the editor leave the tablet. Their tools stay as pieces.
- The screen is a file of the Windows user. The tablet keeps the last one it got, with the names of the programs on it.
- Pages that were made on the tablet are not taken over. The app leaves their saved data alone and no longer shows them.
- This changes [ADR-0002](ADR-0002-host-for-daily-use.md): a click on a permission is no longer the only way to allow it. Placing a piece allows what it needs, scripts and the keyboard too.
- The toolkit lets Claude allow permissions without a click. An agent that the tablet started can have the toolkit too, so a person with the unlocked, paired tablet and the piece **Agents** may be able to widen what the tablet can do. The toolkit places only known pieces. It can't fill a slot, write a script or a macro, or choose a path.
- The Windows program shows and logs each change of the toolkit, and one click undoes it. **Block everything** still ends every permission.
- A program on the screen needs only `app.screen`, which opens nothing else. Two programs no longer need the whole Start menu.

## Evidence and decision

The maintainer described the need on 2026-12-31 and chose three of the options from lists. See [U-012](../specifications/U-012.md), [U-013](../specifications/U-013.md), [U-014](../specifications/U-014.md) and [U-015](../specifications/U-015.md).
