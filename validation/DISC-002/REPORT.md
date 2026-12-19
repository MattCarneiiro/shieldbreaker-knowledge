# DISC-002 · Device readiness

Sanitized summary of DISCOVERY-002, 2026-12-17. Sixteen short CPU windows covered roughly seven minutes on USB with the display off. Occupancy excluded idle and I/O wait. Process percentages use one core as 100%.

**TRANSIENT_LOAD** — During one 99.3% window, dex2oat reached approximately 384%. The process security domain, compiler threads and installd parent supported the attribution. It exited naturally. This does not identify the earlier boot's process.

**PERSISTENT_LOAD** — Background work continued. A Play Store thread occupied nearly one core late in the session. Charge fell from 35% to 33% and then held for roughly 140 seconds. No stable idle baseline was demonstrated.

**CONDITIONAL_GO** — Start with short sessions. Long-term power balance and moderate-duration use remain unknown. No corrective action was taken.
