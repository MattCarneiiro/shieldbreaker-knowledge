# UI-005 · Button configuration checks

The Android debug and Dev builds succeeded. All 82 unit tests passed, including four new button tests. Lint reported zero errors and the two existing warnings (OldTargetApi and CustomX509TrustManager).

## Physical SHIELD

ADB detected an authorized SHIELD Tablet K1 running API 24. The side-by-side Dev installation was updated in place from 0.14.0 to 0.15.0. Its existing pairing worked without re-enrollment. The authenticated USB Host ran from the existing Release build with the locally installed .NET 10 runtime. A known [Play Store crash dialog](../FND-005/PLAY-STORE.md) was dismissed before testing.

Observed on a new page named Desk:

- A blank name and a duplicate in another case (`COUNT` after `Count`) kept the editor open with the name error. The field stopped accepting input at 24 characters.
- Count (increment) and Clear (reset) appeared as rows with Edit controls. Both stayed disabled while disconnected.
- After **Connect → USB**, the buttons became enabled. Before any grant, Count showed **Blocked** and the Host logged one denied request. After both grants, Count, Count and Clear produced **PC counter · 1**, **2** and **0**. Each tap matched one Host log line.
- Renaming Count to Plus during the live session added no Host log lines.
- Two taps about 150 ms apart produced two increments, because each USB reply arrived before the next tap. The in-flight rejection is covered by a unit test.
- Rotation to landscape restored the page and both buttons and closed the session, as documented.
- Using only D-pad keys, focus moved through Pages, each button and its Edit control. Saving an edit returned focus to that Edit control. Removal cancelled from the confirmation kept the button. Confirmed removal moved focus to **Add button**. In portrait, a button was added with D-pad keys alone. Focus returned to **Add button**, and Up then Right reached the new Edit control.
- A second page started empty. Returning to Desk showed its own button. Removing the last button showed **This page is empty.** in both orientations.

The Host exited normally after 692 seconds and the reverse mapping was removed. Automatic rotation was restored to its original setting.

## Limitations

Configuration ends with a fresh launch until UI-008. Disabled labels have low contrast. Add and Edit use the platform's uppercase button text, unlike the deck controls. Both are left to UI-007. Screenshots and raw logs stay outside Git.
