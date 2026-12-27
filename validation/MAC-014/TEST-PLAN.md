# MAC-014 · Physical SHIELD test plan

The results, including checks that were not run, are in the [report](REPORT.md).

## Prepare

1. Build Dev from the integrated branch and update ShieldBreaker Dev in place. Record the version.
2. Export the tablet's current Dev layout to `original.json` first. Copy it to the PC and keep it until the end. If this export fails, stop: the later steps replace the layout.
3. Use `Download` in the tablet's internal storage for all test files. In the API 24 picker, internal storage may be hidden until **Show internal storage** is chosen in the overflow menu. Files copied from the PC may not appear in the picker's **Downloads** or **Recent** lists.
4. Prepare the invalid files on the PC from the `test.json` exported in check 1, changing one thing in each:

File | Change
---|---
`broken.json` | Delete the last `}`
`version.json` | `"version": 2`
`action.json` | Change one action ID to `counter.missing`
`duplicate.json` | Give two buttons on one page the same name with different case

Layout checks need no Host. Only check 8 needs a paired session.

## Checks

# | Do | Expect | Result
---|---|---|---
1 | Create pages A and B. Give A two buttons, one of them a script slot, and the Clock widget. Give B one button and two widgets. Choose High contrast, select B, and export as `test.json`. | The picker suggests `shieldbreaker-layout.json`. **Layout exported** appears and the layout is unchanged. | See report
2 | Read `test.json` on the PC. | Only the documented fields. No page IDs, installation ID, addresses, keys or paths. | See report
3 | Delete A, rename B, and choose Original. Import `test.json`, check the counts, and tap **Replace**. | The confirmation shows 2 pages, 3 buttons and 3 widgets. Pages, order, button actions, widgets, page B and High contrast all return. | See report
4 | Force-stop and relaunch Dev. | The imported layout and theme are restored. The app is disconnected and PC buttons are locked. | See report
5 | Close the export picker, close the import picker, then import `test.json` and tap **Cancel**. | No message and no change each time. | See report
6 | Import each invalid file. | Each shows **This file is not a valid layout for this version** and the layout stays, also after a relaunch. | See report
7 | Using only the D-pad, focus **Layout**, open both options, and reach **Replace** and **Cancel**. Repeat in the other orientation. | Every control is reachable with visible focus. The header fits with no cut-off text, also on a page with a long name. | See report
8 | With the Dev pairing working, connect, open the import picker, and import `test.json`. Then tap **Connect** again. | The session ends when the picker opens. The Host logs no action. Pairing still works without a new enrollment. | See report
9 | Open the import picker, rotate the tablet, and pick `test.json`. | The confirmation appears and **Replace** works. | See report
10 | Export over an existing larger file, if the picker offers to replace it. | The file imports correctly with no leftover text. | See report
11 | In ShieldBreaker, export its layout as a backup. Import `test.json`, then import the backup. | Files work across both apps, and pairing in both stays the same. Skip and record if the installed ShieldBreaker build doesn't have this feature. | See report
12 | Check the app's permissions in Android settings. | No storage permission is requested or listed. | See report

## Restore

Import `original.json` and compare the pages and theme with the state before the test. Delete the test files from the tablet. If a check fails, record the picker, orientation and message, and restore the original layout before continuing.
