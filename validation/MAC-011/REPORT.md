# MAC-011 · Active window checks

Checked on 2026-12-26 with the Host built from the feature branch and ShieldBreaker Dev 0.23.0. The SHIELD Tablet K1 (API 24) used its existing USB pairing.

| Check | Observed behavior |
| --- | --- |
| Startup | Macros 1 and 2 loaded. Macro 3, which used `notepad.exe`, was skipped with one warning. |
| `host.window` | It printed `Notepad` for Notepad and `ApplicationFrameHost` for Calculator, without a title. The tablet stayed connected. |
| Grants | With `counter.reset` missing, macro 1 did not start and the console listed it. |
| Notepad in front | The condition was true and the counter increased. Notepad kept the focus. |
| Notepad behind another window | The condition was false and the counter was reset. The other program's name did not appear. |
| Notepad closed | The condition was false and the counter was reset. |
| Window changed during a pause | Switching to Notepad made the condition true. Switching away made it false. |

The first run of the check with Notepad behind another window was invalid, because the test script changed windows too late. It was repeated with the window order confirmed first.

Not tested: `host.window` while the PC is locked. The test windows, configuration, deck page and USB mapping were removed.
