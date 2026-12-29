# REL-001 · Release v0.1 test plan

# | Step | Expected | Result
---:|---|---|---
1 | Build the package from a clean checkout. | One ZIP file and its SHA-256 file. | Passed
2 | Mark the ZIP file as downloaded, then follow the guide to compare, unblock and extract it. | The values match and no extracted file is blocked. | Passed
3 | Run the pairing script of the package. | It uses the Host of the package and builds nothing. | Passed with ShieldBreaker Dev
4 | Start the Host of the package and connect the tablet over USB. | **USB · Connected**, and allowed actions work. | Passed with ShieldBreaker Dev
5 | Install the APK of the package, pair and connect. | The app opens as 0.1.0 and connects. | Passed on 2026-12-29, after a fix for the first pairing
6 | Start `Start-UsbTest.ps1` and `Start-WifiTest.ps1` from the package. | Both use the Host of the package. | Passed over USB. Wi-Fi without a tablet connection
7 | Follow the guide on a PC that never had the project. | The tablet connects. | Not run
8 | The maintainer uses the app and decides about its usability. | Approved. | Approved on 2026-12-28, without notes for each task
