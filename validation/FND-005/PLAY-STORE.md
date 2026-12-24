# Play Store interruption on the SHIELD

During FND-005 validation, the foreground window blocked the ShieldBreaker controls. The maintainer reported a Google Play dialog and dismissed it. The app then regained focus and passed the [USB checks](REPORT.md).

## Read-only observations

The available Android event buffer contained six native crashes of Google Play Store (`com.android.vending`, installed version 55.1.15). All six corresponding native records contained `JNI ERROR (app bug): local reference table overflow (max=512)` in ART, with `FindClass` in the trace. The last two occurred before the latest ShieldBreaker process launch. No matching crash or ANR was found for ShieldBreaker or Google Play services in the inspected event records.

The device reported approximately 947 MiB of available RAM and 6.9 GiB of free data storage after the test. These readings describe a later snapshot only.

## Interpretation and limits

The Store process exhausted a JNI local reference table. Android versions before 8.0 impose a version-specific cap, as described in the [Android JNI guide](https://developer.android.com/ndk/guides/jni-tips). The records identify the immediate failure. They do not identify the triggering operation or prove that an APK update caused it. No link to earlier CPU saturation has been established.

If this recurs, compare the same crash signature during ordinary idle time and after the next planned app update. No accounts, Store data, service settings or installed Google components were changed. No raw diagnostic logs or installation identifiers are included.
