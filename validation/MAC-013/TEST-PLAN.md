# MAC-013 · Physical test plan

The results, including checks that were not run, are in the [report](REPORT.md).

Needs the SHIELD over USB, the updated Host and a Dev build from the same branch. Update the Host first.

1. Add a test page with buttons for **PC counter +1**, **Open Notepad** and an unconfigured **Run PC macro 4**.
2. Connect with no grants. Expect a lock on all three buttons and on both counter tiles.
3. Run `action.allow app.notepad`. Expect only that lock to clear within about five seconds, without a tap.
4. Tap the blocked counter button. Expect **Blocked** with `action.allow counter.increment`.
5. Allow the counter and tap it. Expect the count and no lock. Revoke it. Expect the lock to return.
6. Switch pages, switch between both themes and rotate. Expect correct, readable marks.
7. Move across the buttons with the D-pad. Expect visible focus on blocked buttons.
8. Exit the Host. Expect disabled buttons without locks. Restart it. Expect all locks again after reconnecting, because grants were cleared.
9. Delete the test page, restore the rotation, exit the Host and confirm that the USB mapping is gone.
