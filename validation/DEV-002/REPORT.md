# DEV-002 · Project selection checks

The .NET 10 Release run passed all 199 Host tests. Dev 0.28.0 built and passed all 140 Android tests. Both project fixtures passed schema validation. Android lint reported zero errors and the existing OldTargetApi and CustomX509TrustManager warnings.

## Physical SHIELD USB

ShieldBreaker Dev was updated in place on the SHIELD Tablet K1 (API 24). It used its existing pairing with the Windows Host. Two temporary workspaces with distinct folder paths were registered for this run.

| Check | Observed behavior |
| --- | --- |
| Offline | The Projects button was disabled. |
| First paired session | The picker showed the two registered names in order. The visible text and accessibility labels did not contain either workspace path or folder name. |
| Selection | Choosing the second name updated the Projects accessibility label. Reopening the picker showed that project checked. |
| Reconnect | After disconnecting and reconnecting over USB, the picker listed both names again with neither checked. |
| Cleanup | The Host recorded two session openings and two closures and no tablet action requests. The temporary USB mapping, registration and folders were removed. |
