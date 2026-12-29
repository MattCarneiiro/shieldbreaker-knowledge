# U-003 · Automatic connection test plan

The [report](../EP-U/REPORT.md) says what was seen and what is open.

Start with a paired tablet, one registered project, USB and Wi-Fi available, and a disconnected app. Use the Host of [U-001](../../specifications/U-001.md), which serves USB and Wi-Fi together. The console Host serves one transport at a time.

# | Step on the SHIELD | Expected | Result
---:|---|---|---
1 | Tap **Connect**, type the PC address and tap **Connect**. Select a project. Rotate the tablet. | It connects again without a tap, with the same project. | Passed in part
2 | Turn the screen off and on. | It connects again, with the same project. | Passed
3 | Leave the app and return after an hour. | It connects again. | Pending
4 | Force stop the app and open it. Then restart the tablet and open it. | It connects without a tap, with the same project. | Passed
5 | Tap **Disconnect**, close the app and open it. | It stays disconnected. | Passed
6 | Tap **Connect**. | It connects with one tap, without a dialog. | Passed
7 | Unplug the cable with Wi-Fi available. | The header changes from **USB · Connected** to **Wi-Fi · Connected**. | Pending
8 | Plug the cable in during the Wi-Fi session. | The session stays on Wi-Fi. | Pending
9 | Run only the console Host for Wi-Fi and add the USB mapping with `adb reverse tcp:38471 tcp:38471`. Open the app. | The app connects over Wi-Fi without **Check pairing**. | Pending
10 | Close the Host, open the app, wait two minutes and start the Host. | It connects within 30 seconds after the Host is ready. | Passed in part
11 | On a PC with another pairing of its own, or after removing the pairing and pairing again without this tablet, start the Host. | **Check pairing**, and the attempts stop. | Pending
12 | Leave the app and return after step 11. | It tries once more and shows **Check pairing** again. | Pending
13 | Restore the pairing. Allow an action and cut the connection right after tapping it. | **Result unknown**, and the PC does not run it again. | Pending
14 | Open **Dev** and cut the connection. | The menu closes, and it works again after the reconnection. | Pending
15 | Remove the selected project from the PC and reconnect. | No project is selected, and it stays so after the next connection. | Pending
16 | Choose **Clear selection** and reconnect. | No project is selected. | Pending
17 | Disconnect, tap **USB tools → PC address** and change the address. Tap **Connect**, then unplug the cable. | The app uses the new address. | Pending
18 | Disconnect and run **Verify once** with and without an address. | **Wi-Fi verified** and **Verified**. | Pending
19 | Disconnect and use **Test USB** and **Identify**. | They work as before. | Pending

## Acceptance coverage

Each row of the [specification](../../specifications/U-003.md) has automated tests in the product and a step above.

Specification row | Automated test | Step
---:|---|---:
1 | `AutoConnectTest.comesBackWithoutATapAfterStopAndRecreationWithTheSameProject` | 1, 2
2 | `AutoConnectTest.comesBackWithoutATapAfterStopAndRecreationWithTheSameProject` | 3
3 | `AutoConnectTest.disconnectStaysOffWhenTheAppOpensAgain` | 5
4 | `AutoConnectTest.continuesOverWifiWhenTheCableSessionEndsAndTheHeaderNamesTheTransportInUse` | 7
5 | `ReconnectSessionTest.startingBeforeThePcRetriesBothTransportsAtMostThirtySecondsApart` | 10
6 | `ReconnectSessionTest.aPairingErrorOnOneTransportStopsAll`, `AutoConnectTest.aPairingErrorStopsTheAttemptsAndKeepsTheChoice` | 11
7 | `AutoConnectTest.aLostConnectionClosesDialogsAndNeverRepeatsTheAction` | 13
