# Sprint 0 · Development baseline

## Scope

The first coding task is a Windows console host. No listener, device change or application installation is required. The toolchain checks used disposable projects outside the product repository.

## Evidence

- [SETUP-003](https://github.com/MattCarneiiro/shieldbreaker/issues/5) selected a modular C# host and a Kotlin client using Android Views. The PC owns authorization. The tablet must remain free of third-party credentials.
- [SETUP-004](https://github.com/MattCarneiiro/shieldbreaker/issues/6) verified .NET SDK 10.0.405 on Windows x64. A net10.0 console template restored locally, built in Release with zero errors or warnings and printed Hello, World!
- [SETUP-005](https://github.com/MattCarneiiro/shieldbreaker/issues/7) used Temurin 17, Gradle 8.11.1, Android Gradle Plugin 8.9.2, Kotlin 2.1.21, compile SDK 35, Build Tools 35.0.0 and minSdk 24. A Kotlin TextView probe built with assembleDebug. The SDK metadata version warning did not prevent packaging. AAPT confirmed API 24 as the minimum, apksigner verified the debug signature and the APK contained classes.dex with no native libraries.
- [SETUP-006](https://github.com/MattCarneiiro/shieldbreaker/pull/107/files) defined the offline v1 handshake. PowerShell 7.7 Test-Json accepted hello and hello_ack with matching request IDs. It rejected an unsupported version, a string version, an unknown type, an extra action, an invalid ID and three cases missing a required field.

## Limits

The schema checks one object at a time. Runtime correlation, transport security, pairing, replay protection, authorization and reconnect behavior require separate tests. Android device execution, battery behavior and performance remain outside this setup check.
