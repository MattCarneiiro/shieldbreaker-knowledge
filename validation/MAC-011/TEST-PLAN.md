# MAC-011 · Active window test plan

The results, including checks that were not run, are in the [report](REPORT.md).

## Prepare

- Use the integrated Host build and the current ShieldBreaker Dev client on the SHIELD Tablet K1. MAC-011 needs no new client.
- Move any existing `%LOCALAPPDATA%\ShieldBreaker\macros.json` aside. Write this file with Windows PowerShell 5.1:

```json
{ "version": 1, "macros": [
  { "slot": 1, "steps": [ { "if": { "foreground": "notepad" }, "then": [ { "action": "counter.increment" } ], "else": [ { "action": "counter.reset" } ] } ] },
  { "slot": 2, "steps": [ { "delayMs": 6000 }, { "if": { "foreground": "notepad" }, "then": [ { "action": "counter.increment" } ] } ] },
  { "slot": 3, "steps": [ { "if": { "foreground": "notepad.exe" }, "then": [ { "action": "counter.reset" } ] } ] }
] }
```

- Save deck buttons for **Run PC macro 1** and **2**.
- Start the Host with `--auth` over USB and connect the tablet.
- Close all Notepad windows. Then open one with an unsaved line of test text.

## Checks

| # | Action | Expected | Result |
| --- | --- | --- | --- |
| 1 | Read the startup lines and run `action.list`. | Macros 1 and 2 load. Slot 3 is skipped with one warning. Slot 1 reads `if notepad is in the foreground then [counter.increment] else [counter.reset]`. | See report |
| 2 | Type `host.window`, then click Notepad. | The notice appears at once. About five seconds later the Host prints `Foreground process: Notepad.` No title or text from the window appears. | See report |
| 3 | Watch the tablet during check 2. | It stays connected during the wait. | See report |
| 4 | Type `host.window`, then click Calculator. | The Host prints `ApplicationFrameHost`. If it prints another name, correct the Host README and the task limits. | See report |
| 5 | Grant `macro.slot1` and `counter.increment` only. Tap macro 1. | The tablet shows **Could not run**. The console lists `counter.reset` as a missing grant. | See report |
| 6 | Grant `counter.reset`. Click Notepad on the PC, then tap macro 1. | The tablet shows **Macro started**. The console prints `notepad is in the foreground is true` and runs the then branch. Notepad keeps the focus. | See report |
| 7 | Leave Notepad open but click another program, then tap macro 1. | The condition is false and the else branch runs. The console and the tablet show neither the other program's name nor its title. | See report |
| 8 | Close Notepad and tap macro 1. | The condition is false and the else branch runs. | See report |
| 9 | Grant `macro.slot2`. Open Notepad, click another program, tap macro 2, then click Notepad within six seconds. | The condition is true, because the Host reads it after the pause. | See report |
| 10 | Repeat check 9 the other way: start in Notepad and click another program during the pause. | The condition is false and there is nothing to run. | See report |
| 11 | Optional. Type `host.window` and lock the PC within five seconds. Unlock it and read the console. | The Host keeps running. Record whether it prints **none** or a system process name. | See report |

## Clean up

Type `host.exit`. Delete the test `macros.json` and restore the original file. Remove the test buttons and the USB mapping. Close Notepad and Calculator.

Record the outcome in `REPORT.md` in this folder. Leave out the names of personal programs.
