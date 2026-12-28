# MAC-012 · Contextual profile checks

The .NET 10 Release build passed all 195 Host tests. Dev 0.27.0 passed all 136 Android tests. The six Host-state examples passed schema validation. Android lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

## Physical SHIELD USB

ShieldBreaker Dev was updated in place on the SHIELD Tablet K1 (API 24) and connected to the Windows Host using its existing pairing. A temporary rule mapped the Notepad process to the Escrita page. The original tablet selection was recorded before setting up the test pages.

With **Follow PC context** enabled and Calculator in front, the tablet stayed on the manual page. Focusing an empty Notepad tab changed the displayed page to **Escrita** while the header still showed **USB · Connected**. Bringing Calculator to the foreground restored the manual page in the same session. Returning focus to Notepad selected Escrita again, and disconnecting USB in the client restored the manual page.

The Host recorded one paired session opening and closure, and no tablet action requests. The temporary profile file, test pages and USB mapping were removed. The original page selection was restored. The test's Calculator window and empty Notepad tab were closed.

ADB initially did not detect the tablet. Reconnecting the cable and restarting ADB restored the connection before the update.
