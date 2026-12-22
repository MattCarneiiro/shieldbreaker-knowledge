# FND-002 · Android client checks

Product revision `21b0058`. Windows x64 with JDK 17, Gradle 8.11.1, Android Gradle Plugin 8.9.2, Kotlin 2.1.21, Android platform 35 and Build Tools 35.0.0. Run `.\gradlew.bat assembleDebug testDebugUnitTest lintDebug` from the product's client directory.

| Check | Result | Evidence |
| --- | --- | --- |
| Debug build | PASS | AAPT identified the launcher, minimum API 24, target 35 and no requested permissions. No native libraries were packaged. APK signature v2 verified for API 24. |
| Activity behavior | PASS | Six Robolectric tests across APIs 24 and 35 covered launch state, repeated taps, completion, reset and selection restoration from a portrait Activity into a new landscape Activity. |
| Reference layouts | PASS | Two API 35 native graphics tests rendered portrait and landscape at xhdpi. Both fit the available area after reserving 72 dp for system bars. The checks cover layout direction and a minimum 48 dp touch target. |
| Static checks | PASS | Android Lint found no issues in the debug variant. |
| Installed build | PASS | The installed 847,032-byte APK matched the local debug artifact by SHA-256 on the SHIELD Tablet K1 running API 24. Android launched version 0.1.0 successfully. |
| Physical SHIELD session | PASS | In landscape, the Activity reported zero pads tested, then one after two taps on the triangle. The other three pads completed the set. Reset cleared it and became disabled. The connection label remained Disconnected. |

An initial landscape check exposed a resource selection error. The narrower portrait layout's pad height took precedence on a wide screen. Width-based dimensions now select the intended height. The restoration test also asserts both orientations explicitly.

The initial ADB installation lost its connection before confirmation. On reconnection, the complete APK was present. The original transfer path is unconfirmed. The test did not require another installation or an interrupted-transfer retry.

The renders are simulated app content, excluding the system bars. The physical test used synthetic ADB taps with the app in the foreground. It verifies app behavior on this tablet, not physical digitizer response. Charge was 88% and the reported battery temperature was 31.8 °C at both ends of the short input test. Physical rotation, sustained load, battery health and host communication remain untested. Review and acceptance remain pending.

[Screen specification](../../specifications/FND-002.md) · [Task](../../tasks/FND-002.md)
