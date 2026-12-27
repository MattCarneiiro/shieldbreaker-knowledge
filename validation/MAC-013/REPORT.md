# MAC-013 · Button state checks

Checked on 2026-12-26 with the Host and ShieldBreaker Dev 0.23.0 built from the feature branch. The SHIELD Tablet K1 (API 24) used its existing USB pairing.

The first run found that the lock was hard to see on High contrast buttons. The lock now uses the button's label color, including after a live theme change. All 109 Android tests passed again and the themes were checked again on the tablet.

| Check | Observed behavior |
| --- | --- |
| No grants | All three buttons and both counter tiles showed a lock. The tiles read **Blocked on the PC**. |
| Live grant and revocation | The marks changed at the next refresh, within about six seconds and without a tap. Only the affected button changed. |
| Blocked tap | The tablet showed **Blocked** with `action.allow counter.increment`. |
| Allowed tap | The counter showed 1 and the button had no lock. |
| Unconfigured macro slot | It kept its lock. |
| Themes and pages | Marks were readable in both themes and correct after changing pages. |
| Landscape and D-pad | Marks were correct after reconnecting. Rotation ends the session, as before this feature. The D-pad moved past a blocked button to the next one. |
| Host exit and restart | Locks cleared and buttons were disabled. After reconnecting, all buttons were locked again. |

Accessibility text for blocked buttons was read from the Android view tree. No screen reader was used. The deck page and USB mapping were removed, and the original theme and rotation were restored.
