# UI-006 · Basic widget checks

The Android debug and Dev builds succeeded. All 85 unit tests passed, including three new widget tests. Lint reported zero errors and the two existing warnings (OldTargetApi and CustomX509TrustManager).

## Physical SHIELD

The side-by-side Dev installation on the SHIELD Tablet K1 (API 24) was updated in place to 0.16.0, keeping its pairing. The authenticated USB Host ran from the existing Release build with the local .NET 10 runtime. The known [Play Store crash dialog](../FND-005/PLAY-STORE.md) was dismissed before testing.

Observed on a new page named Status:

- Add widget listed Clock, Connection and Host uptime. After all three were added, the control disappeared. Offline, the cards read the local time and long date, **Disconnected** and **Not connected**. The date followed the device locale and the time used the 24-hour setting.
- After **Connect → USB**, Connection read **USB · Connected** and Host uptime read 2m 36s while `host.uptime` printed 2m 40s. Six seconds later the card read 2m 51s.
- The clock changed from 00:59 to 01:00 at the minute boundary.
- After `host.exit`, Connection read **USB · Reconnecting…** and Host uptime returned to **Not connected**. After a Host restart, the session reconnected without input and uptime read 30s.
- Rotation to landscape restored all three cards with the page and closed the session, as documented.
- Using only D-pad keys, focus reached the Clock card and its Remove control. The confirmation named the widget. Confirmed removal moved focus to **Add widget**, which returned because a type was available again.
- Home showed no widget cards.
- The Host logged no action requests during these checks.

Both Host runs exited normally, the reverse mapping was removed and automatic rotation was restored. The first console command of each Host run was garbled by the test driver's stdin encoding, not by the product. It was sent again.

## Limitations

Widgets end with a fresh launch until UI-008. Card size, order and colors follow UI-007. Only data the client already receives is shown. Screenshots and raw logs stay outside Git.
