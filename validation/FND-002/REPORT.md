# FND-002 · Android client checks

Product revision `21b0058`. Windows x64 with JDK 17, Gradle 8.11.1, Android Gradle Plugin 8.9.2, Kotlin 2.1.21, Android platform 35 and Build Tools 35.0.0. Run `.\gradlew.bat assembleDebug testDebugUnitTest lintDebug` from the product's client directory.

| Check | Result | Evidence |
| --- | --- | --- |
| Debug build | PASS | AAPT identified the launcher, minimum API 24, target 35 and no requested permissions. No native libraries were packaged. APK signature v2 verified for API 24. |
| Activity behavior | PASS | Six Robolectric tests across APIs 24 and 35 covered launch state, repeated taps, completion, reset and selection restoration from a portrait Activity into a new landscape Activity. |
| Reference layouts | PASS | Two API 35 native graphics tests rendered portrait and landscape at xhdpi. Both fit the available area after reserving 72 dp for system bars. The checks cover layout direction and a minimum 48 dp touch target. |
| Static checks | PASS | Android Lint found no issues in the debug variant. |
| Physical SHIELD | NOT_TESTED | No installation, input, rendering, battery or performance results from the tablet. |

An initial landscape check exposed a resource selection error. The narrower portrait layout's pad height took precedence on a wide screen. Width-based dimensions now select the intended height. The restoration test also asserts both orientations explicitly.

The renders are simulated app content, excluding the system bars. The APK is a development build. These results do not establish hardware compatibility or end-to-end communication. Review and acceptance remain pending.

[Screen specification](../../specifications/FND-002.md) · [Task](../../tasks/FND-002.md)
