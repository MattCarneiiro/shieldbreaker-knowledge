# QA-003 · Security validation checks

Checked on 2026-12-28 with the Host and ShieldBreaker Dev 0.48.0 from the combined branch of QA-001, QA-003 and QA-006. On this branch, stacked on QA-001, all 780 Host and 459 Android tests passed.

One earlier run had one failure in `TaskRunnerTests.TheTimeLimitStopsTheTree` while another full run used the same PC. This feature does not change that test. It passed in the four runs that followed. It allows two seconds for a child process to start, which is the likely cause. QA-005 corrects the test.

## Physical SHIELD

The SHIELD Tablet K1 (API 24) used its existing pairing and disposable projects, scripts and folders.

| Check | Observed behavior |
| --- | --- |
| Silent connections | With three plain connections open and silent, the tablet connected at once. The Host closed each of them after 8 seconds. Over Wi-Fi the tablet also connected while three were open. |
| Blocked tools | VS Code, Docker, WSL, the agents and their sessions, and a task start said that they are blocked. The console named the missing grant. |
| Grant and revoke | VS Code opened the project with the grant and was blocked again after `dev.revoke`. |
| Script folder with a comma | The listed script ran in `Demo,1`, and no other file ran. |
| Target folder | Explorer opened exactly the listed folder. |
| Skipped entries | A `.ps1` path with brackets and a file without an extension were skipped with a message each. |
| Hidden character | U+202E appeared as `\u202E` in the output of a task. |
| Touch | The run of a task and an agent approval accepted a normal tap. |

The output of this Host went to a file, and VS Code wrote its own messages with a local path into it. A Host in a console window does not show them, as the [DEV-005 checks](../DEV-005/REPORT.md) found. Do not share redirected output of the Host without reading it.

## Not tested

A plain connection from another device on the network and a tap while another app covers the screen were not checked on hardware. Automated tests cover the tap.
