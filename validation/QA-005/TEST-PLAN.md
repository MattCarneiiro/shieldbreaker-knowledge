# QA-005 · Regression fixes test plan

# | Step | Expected | Result
---:|---|---|---
1 | Give the old test of the time limit a limit that passes before its child starts. | It fails. | Passed
2 | Run the Host tests of this branch and of QA-006 at the same time. | This branch passes. | Passed
3 | Run the Host tests of this branch while the Android build runs. | They pass. | Passed
4 | Follow the new rows of the troubleshooting page. | Each matches what the validation showed. | Passed for WPA3 and the firewall question. The cable was not plugged in again
