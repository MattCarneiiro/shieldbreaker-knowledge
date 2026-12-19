# DISC-001 · Hardware discovery

Sanitized summary of DISCOVERY-001, 2026-12-17. The original private record was preserved.

Windows first saw a recovery-like USB interface. Reconnection and user authorization enabled ADB. Read-only Android properties, kernel counters, system service summaries and media configuration established the [hardware profile](../../hardware/SUMMARY.md). Confidence is high for reported values at collection time.

Short post-boot samples showed approximately 99% aggregate CPU and a task near 374% on a scale of 100% per core. Charge fell three percentage points. The leading task was unidentified. [DISC-002](../DISC-002/REPORT.md) investigated a later boot. No hardware modification, flashing or stress test was performed.
