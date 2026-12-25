# MAC-001 · Action registry checks

Product revision `75d653a`. Windows x64, .NET 10 Release build. The application tests used the default console mode without a tablet or a connection listener.

| Check | Result | Evidence |
| --- | --- | --- |
| Build | PASS | Release build with warnings treated as errors. Zero warnings and zero errors. |
| Test suite | PASS | 71 passed, zero failed, zero skipped. Coverage includes duplicate registration, malformed IDs, repeated grants and revocations, callback counts and independent registries. |
| Protocol isolation | PASS | Requests carrying a counter action ID were rejected in diagnostic, authenticated and active paired protocol tests. The existing transport and protocol code is unchanged. |
| Windows publish | PASS | Produced a self-contained single-file win-x64 executable. |
| Local console | PASS | Three independent processes ran the Release DLL through the installed .NET runtime in the workspace sandbox. All exited normally. |

## Console evidence

1. Both permissions started blocked. Testing increment was denied. Granting increment allowed the counter to reach 1. A blocked reset left the next increment at 2. Revoking increment blocked the next test. Both entries then displayed as blocked and `host.status` responded.
2. A new process blocked increment until granted. The first increment returned 1. Granting reset separately produced 0 on reset and 1 on the next increment. The process exited with both grants enabled.
3. The next process rejected both tests. `action.allow host.exit` was unknown and the console continued. `host.connection` reported off.

The standalone executable was packaged but its launch outside the sandbox could not be approved because the automated review service reached its usage limit. The console results cover the framework-dependent build. No Android, physical device or remote execution check was required for this local change.

[Task](../../tasks/MAC-001.md) · [Design](../../specifications/MAC-001.md)
