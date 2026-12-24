# FND-001 · Technical checks

Product commit `b6fa7b7` on Windows x64 with .NET SDK 10.0.405. The [console contract](../../specifications/FND-001.md) is the acceptance reference.

| Check | Result | Evidence |
| --- | --- | --- |
| Release build | PASS | Zero warnings and errors with warnings treated as errors. |
| xUnit | PASS | Nine cases passed with none skipped. Included independent domains, duplicate rejection, invalid input, exit, EOF and elapsed time. |
| Shared runtime | PASS | A test clock advanced across a day boundary. Uptime reported one day and one minute. Shutdown reported 86,460 seconds. |
| Standalone Windows executable | PASS | A child process stayed open while idle, accepted mixed-case status, returned uptime, recovered from an unknown command and exited with code 0. A second process exited on EOF. |

From the product root, run `dotnet test host/ShieldBreaker.slnx -c Release`. The build and standalone publish steps are in the product's host README. The elapsed-day check used simulated time. No tablet or network behavior was tested. Maintainer acceptance is separate from these checks.

[Task](../../tasks/FND-001.md)
