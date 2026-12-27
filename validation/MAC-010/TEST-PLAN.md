# MAC-010 · Media key test plan

These physical checks have not run. Every result is NOT_TESTED until the coordinator records it.

## Prepare

- Use a Host build and a ShieldBreaker Dev client that both include MAC-010, on the SHIELD Tablet K1. Older clients don't list the media keys.
- Note the PC volume and mute state. Set the volume to 20% on a device that is safe to test.
- Open one media player with a playlist of at least three tracks and start the second track. Close other players and browser tabs with media, because Windows chooses which player gets the key.
- Move any existing `%LOCALAPPDATA%\ShieldBreaker\macros.json` aside. Write this file with Windows PowerShell 5.1:

```json
{ "version": 1, "macros": [ { "slot": 1, "steps": [ { "action": "media.mute" }, { "delayMs": 2000 }, { "action": "media.mute" } ] } ] }
```

- Start the Host with `--auth` over USB. Keep the tablet disconnected until check 3.

## Checks

| # | Action | Expected | Result |
| --- | --- | --- | --- |
| 1 | Run `action.list`. | Six `media.` actions appear, all blocked. Macro 1 loads. | NOT_TESTED |
| 2 | On a custom page in landscape, open **Add button** and move through the options with the D-pad. | The six **PC** media options appear. The D-pad reaches the last option and the dialog buttons stay visible. | NOT_TESTED |
| 3 | Save buttons for the six keys and **Run PC macro 1**. Connect the tablet. | Saving sends nothing to the console. The buttons unlock after the connection. | NOT_TESTED |
| 4 | Tap each media button. | Each shows **Blocked** with its own `action.allow` hint. The player and volume don't change. | NOT_TESTED |
| 5 | Grant `media.playpause`. Put Notepad in the foreground and tap play/pause twice. | The tablet shows **Sent · PC play/pause** each time. The player pauses, then resumes. Notepad stays in the foreground and gets no text. | NOT_TESTED |
| 6 | Tap **PC next track**. | It is still **Blocked**. | NOT_TESTED |
| 7 | Grant `media.next` and `media.previous`. Tap next, then previous twice. | The player moves forward and then back. Many players restart the track on the first previous. Record the player's behavior. | NOT_TESTED |
| 8 | Grant `media.volumeup` and `media.volumedown`. Tap up three times and down three times. | Each tap moves the volume once, usually by 2 points. The volume returns to 20%. Record the step size. | NOT_TESTED |
| 9 | Grant `media.mute` and tap it twice. | Windows mutes, then unmutes. | NOT_TESTED |
| 10 | Tap volume up quickly several times. | The button pauses while a tap is pending. The number of console lines matches the number of volume steps. | NOT_TESTED |
| 11 | Hold the volume down key on the PC keyboard and tap **PC volume down**. Skip this check if the keyboard has no such key. | The tablet shows **Media key failed**. The volume stops changing when you release the key. | NOT_TESTED |
| 12 | Revoke `media.mute`. Grant `macro.slot1` and tap macro 1. | The tablet shows **Could not run**. The console lists `media.mute` as a missing grant. | NOT_TESTED |
| 13 | Grant `media.mute` and tap macro 1. | The tablet shows **Macro started**. Windows mutes and unmutes about two seconds later. | NOT_TESTED |
| 14 | Restart the Host, reconnect and tap play/pause. | The saved buttons are still there. The key is **Blocked** again. | NOT_TESTED |
| 15 | Optional. Put an elevated app in the foreground, grant `media.volumeup` and tap it. | Record whether the volume changes and what the tablet shows. | NOT_TESTED |

## Clean up

Type `host.exit`. Restore the volume and mute state. Delete the test `macros.json` and restore the original file. Remove the test page and the USB mapping. Close the player and Notepad.

Record the outcome in `REPORT.md` in this folder. Leave out track names and account details.
