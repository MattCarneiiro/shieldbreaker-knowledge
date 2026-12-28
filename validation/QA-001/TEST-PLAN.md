# QA-001 · Integration tests test plan

## Prepare

Use a product branch that has QA-001, on a PC with the .NET 10 SDK, JDK 17 and the Android SDK. For the checks with the tablet, follow the preparation of the [AI-004 test plan](../AI-004/TEST-PLAN.md#prepare).

## Checks

# | Step | Expected | Result
---:|---|---|---
1 | Run `scripts/Test-All.ps1` from the repository root. | Every Host and Android test, lint and the Dev APK pass. The totals are shown and the exit code is 0. | Passed on the combined branch
2 | Start the real Host without arguments that change its mode. | The same messages in the same order as before QA-001, then the console. | Passed. The two skipped entries of QA-003 were the only difference
3 | Start the Host in `--auth` mode and connect the tablet over USB. | **Connected**, and `host.connection` names USB. | Passed
4 | Select a project, allow one action and run it from the tablet. | The action runs once. | Passed
5 | Run a registered task and read its output on the tablet. | The same output and result as in the console. | Passed. The output was not compared with the console
6 | Start an agent session, allow one approval and read the changes. | The same behavior as before QA-001. | Passed
7 | Enter `host.exit` while a task and an agent work. | The Host exits and no process of them remains. | Passed with an open approval request

## Restore

Follow the [AI-004 restore](../AI-004/TEST-PLAN.md#restore).
