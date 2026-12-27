# Engineering status

**Accepted · [DEV-013 — Local Server Monitoring](tasks/DEV-013.md)** — All 371 Host and 242 Android tests passed on client 0.37.0. The paired tablet shows whether the development servers that the PC owner registered are answering. The [physical SHIELD USB checks](validation/DEV-013/REPORT.md) passed, and the report lists what was not tested. The [combined check](validation/DEV-013/REPORT.md#combined-check) ran DEV-005 through DEV-013 together. Accepted under the maintainer's standing pre-approval. Integration is pending after DEV-012.

**Implemented, physical checks incomplete · [DEV-012 — WSL Integration](tasks/DEV-012.md)** — All 319 Host and 222 Android tests passed on client 0.36.0. The paired tablet lists WSL distributions and opens a terminal for one. The [SHIELD checks](validation/DEV-012/REPORT.md) covered the grant and an empty list. No terminal has been opened from the tablet. Integration is pending after DEV-010.

**Accepted · [DEV-010 — Build Execution](tasks/DEV-010.md)** — All 301 Host and 208 Android tests passed on client 0.35.0. The paired tablet runs builds that the PC owner listed and shows **Passed** or **Failed**. The [physical SHIELD USB checks](validation/DEV-010/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. Integration is pending after DEV-009.

**Accepted · [DEV-009 — Test Execution](tasks/DEV-009.md)** — All 299 Host and 204 Android tests passed on client 0.34.0. The paired tablet runs tests that the PC owner listed and shows **Passed** or **Failed**. The [physical SHIELD USB checks](validation/DEV-009/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. Integration is pending after DEV-008.

**Accepted · [DEV-008 — Authorized Task Execution](tasks/DEV-008.md)** — All 297 Host and 200 Android tests passed on client 0.33.0. The paired tablet runs commands that the PC owner listed for the selected project. The [physical SHIELD USB checks](validation/DEV-008/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. Integration is pending after DEV-007.

**Implemented, physical checks pending · [DEV-007 — Docker Container Control](tasks/DEV-007.md)** — All 250 Host and 176 Android tests passed on client 0.32.0. The tablet can start, stop or restart a listed container after a confirmation. Automated tests cover it with a fake engine. [Nothing has run against a real Docker engine](validation/DEV-007/REPORT.md). Integration is pending after DEV-006.

**Implemented, physical checks incomplete · [DEV-006 — Docker Container Listing](tasks/DEV-006.md)** — All 231 Host and 164 Android tests passed on client 0.31.0. The paired tablet lists local Docker containers, read only. The [SHIELD checks](validation/DEV-006/REPORT.md) covered the grant and a closed Docker Desktop. No list from a real Docker engine has been checked. Integration is pending after DEV-005.

**Accepted · [DEV-005 — VS Code Integration](tasks/DEV-005.md)** — All 215 Host and 156 Android tests passed on client 0.30.0. The paired tablet opens its selected project in VS Code on the PC. The [physical SHIELD USB checks](validation/DEV-005/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. Integration is pending after DEV-003.

**Accepted · [DEV-003 — Git Status and Branch](tasks/DEV-003.md)** — All 203 Host tests, 144 Android tests and the [physical SHIELD USB checks](validation/DEV-003/REPORT.md) passed. The maintainer accepted the feature. Integration is pending after DEV-002.

**Accepted · [DEV-002 — Project Selection](tasks/DEV-002.md)** — All 199 Host and 140 Android tests passed. The [physical SHIELD checks](validation/DEV-002/REPORT.md) confirmed name-only selection and clearing on USB reconnect. The maintainer accepted the feature. Integration is pending after MAC-012.

**Accepted · [MAC-012 — Contextual Profiles](tasks/MAC-012.md)** — All 195 Host tests, 136 Android tests and the [physical SHIELD USB checks](validation/MAC-012/REPORT.md) passed. The maintainer accepted the feature. Integration is pending after DEV-001.

**Accepted · [DEV-001 — Workspace Registration](tasks/DEV-001.md)** — All 192 Host and 133 Android tests passed. The Android client is unchanged. The PC owner registers up to eight project folders by name, and nothing about them reaches the tablet yet. The [combined check](validation/DEV-001/REPORT.md#combined-check) ran MAC-009 through DEV-001 together. The [physical SHIELD USB checks](validation/DEV-001/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #139](https://github.com/MattCarneiiro/shieldbreaker/pull/139) and [knowledge PR #34](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/34). Integration is pending after MAC-014.

**Accepted · [MAC-014 — Configuration Import and Export](tasks/MAC-014.md)** — All 156 Host and 133 Android tests passed. Client 0.26.0 exports the deck layout to a JSON file and imports it after a confirmation. The file holds no grants or pairing material. The [physical SHIELD USB checks](validation/MAC-014/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #138](https://github.com/MattCarneiiro/shieldbreaker/pull/138) and [knowledge PR #33](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/33). Integration is pending after MAC-013.

**Accepted · [MAC-013 — Dynamic Button State](tasks/MAC-013.md)** — All 156 Host and 111 Android tests passed. Client 0.25.0 marks PC buttons that the Host currently blocks. The Host still checks every request. The [physical SHIELD USB checks](validation/MAC-013/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #137](https://github.com/MattCarneiiro/shieldbreaker/pull/137) and [knowledge PR #32](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/32). Integration is pending after MAC-011.

**Accepted · [MAC-011 — Active Window Detection](tasks/MAC-011.md)** — All 153 Host tests passed. The Android client is unchanged. A macro condition and `host.window` read the name of the process in front. That name never reaches the tablet. The [physical SHIELD USB checks](validation/MAC-011/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #136](https://github.com/MattCarneiiro/shieldbreaker/pull/136) and [knowledge PR #31](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/31). Integration is pending after MAC-010.

**Accepted · [MAC-010 — Audio and Media Control](tasks/MAC-010.md)** — All 146 Host and 109 Android tests passed. Client 0.24.0 offers six fixed media and volume keys, and each needs its own grant. The [physical SHIELD USB checks](validation/MAC-010/REPORT.md) passed, and the report lists what was not tested. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #135](https://github.com/MattCarneiiro/shieldbreaker/pull/135) and [knowledge PR #30](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/30). Integration is pending after MAC-009.

**Accepted · [MAC-009 — Conditional Macros](tasks/MAC-009.md)** — All 133 Host tests passed. The Android client is unchanged. A macro step can check a process, a path or a time window and run one of two branches. The [physical SHIELD USB checks](validation/MAC-009/REPORT.md) confirmed all three conditions and the grant rule. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #134](https://github.com/MattCarneiiro/shieldbreaker/pull/134) and [knowledge PR #29](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/29). Integration is pending after MAC-008.

**Accepted · [MAC-008 — Sequential Macros](tasks/MAC-008.md)** — All 126 Host and 107 Android tests passed. The tablet sends only a slot number. The Host runs the owner's steps in the background, one macro at a time, and every step needs its own grant. The [physical SHIELD USB checks](validation/MAC-008/REPORT.md) opened Calculator and then Notepad, and confirmed the missing-grant, busy, empty and revoked cases. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #133](https://github.com/MattCarneiiro/shieldbreaker/pull/133) and [knowledge PR #28](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/28). Integration is pending after MAC-007.

**Accepted · [MAC-007 — Authorized Scripts](tasks/MAC-007.md)** — All 119 Host and 105 Android tests passed. The tablet sends only a slot number. The Host runs a script only while it matches the SHA-256 that the PC owner pinned, and keeps it locked for the whole run. The [physical SHIELD USB checks](validation/MAC-007/REPORT.md) ran PowerShell and batch scripts and confirmed the busy, changed, empty and revoked cases. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #132](https://github.com/MattCarneiiro/shieldbreaker/pull/132) and [knowledge PR #27](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/27). Integration is pending after MAC-006.

**Accepted · [MAC-006 — File and Directory Launch](tasks/MAC-006.md)** — All 111 Host and 103 Android tests passed. The tablet sends only a slot number, and the Host maps it to a file or folder that the PC owner configured. The [physical SHIELD USB checks](validation/MAC-006/REPORT.md) opened a folder and a file and confirmed the blocked, revoked and changed-target cases. Accepted under the maintainer's standing pre-approval. It was submitted in [product PR #131](https://github.com/MattCarneiiro/shieldbreaker/pull/131) and [knowledge PR #26](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/26). Integration is pending after MAC-005.

**Accepted · [MAC-005 — Application Launch](tasks/MAC-005.md)** — All 96 Host and 101 Android tests passed. The [physical SHIELD USB checks](validation/MAC-005/REPORT.md) confirmed both Windows launches. The maintainer accepted the feature. It was submitted in [product PR #130](https://github.com/MattCarneiiro/shieldbreaker/pull/130) and [knowledge PR #25](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/25). Integration is pending after MAC-004.

**Accepted · [MAC-004 — Keyboard Shortcuts](tasks/MAC-004.md)** — The implementation is stacked on UI-008. All 91 Host tests and 99 Android tests passed. The [physical SHIELD and Notepad checks](validation/MAC-004/REPORT.md) passed over USB. The maintainer accepted the feature. Integration is pending after UI-008.

**Accepted · [UI-008 — Layout Persistence](tasks/UI-008.md)** — Dev passed all 97 Android tests and the [physical SHIELD restart checks](validation/UI-008/REPORT.md). The maintainer accepted the feature. Integration is pending after UI-007.

**Accepted · [UI-007 — Themes](tasks/UI-007.md)** — Dev passed all 89 Android tests and the [physical SHIELD USB check](validation/UI-007/REPORT.md). The maintainer accepted the feature. Integration is pending after UI-006.

**Accepted · [UI-006 — Basic Widgets](tasks/UI-006.md)** — Client 0.16.0 adds Clock, Connection and Host uptime cards to custom pages. It passed all 85 Android tests and the [physical SHIELD checks](validation/UI-006/REPORT.md) over paired USB. All gates were pre-approved by the maintainer. It was submitted in [product PR #126](https://github.com/MattCarneiiro/shieldbreaker/pull/126) and [knowledge PR #21](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/21). Both target main and include UI-004 and UI-005 until those PRs are merged.

**Accepted · [UI-005 — Button Configuration](tasks/UI-005.md)** — Client 0.15.0 adds configurable PC buttons to custom pages. It passed all 82 Android tests and the [physical SHIELD checks](validation/UI-005/REPORT.md) over paired USB. Acceptance was pre-approved by the maintainer. It was submitted in [product PR #125](https://github.com/MattCarneiiro/shieldbreaker/pull/125) and [knowledge PR #20](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/20). Both target main and include UI-004 until [#124](https://github.com/MattCarneiiro/shieldbreaker/pull/124) and [#19](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/19) are merged.

**Accepted · [UI-004 — Page Management](tasks/UI-004.md)** — The [physical SHIELD checks](validation/UI-004/REPORT.md) passed with the side-by-side Dev installation and a paired USB Host. The maintainer accepted the feature. Integration is pending.

[UI-003 — Custom Launcher](tasks/UI-003.md) reached main in [product PR #123](https://github.com/MattCarneiiro/shieldbreaker/pull/123) and [knowledge PR #18](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/18). Client 0.14.0 passed all 75 Android tests and the [physical SHIELD checks](validation/UI-003/REPORT.md#physical-shield).

[MAC-003](tasks/MAC-003.md) was submitted to main in [product PR #122](https://github.com/MattCarneiiro/shieldbreaker/pull/122) and [knowledge PR #17](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/17). Review MAC-001 and MAC-002 first. The SHIELD displayed 1, then 3 after a PC-only increment and 0 after reset during the [USB checks](validation/MAC-003/REPORT.md#physical-usb-verification).

[MAC-002](tasks/MAC-002.md) was submitted to main in [product PR #121](https://github.com/MattCarneiiro/shieldbreaker/pull/121) and [knowledge PR #16](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/16). Review MAC-001 first in both repositories. Client 0.12.0 passed [six physical USB requests](validation/MAC-002/REPORT.md).

[MAC-001](tasks/MAC-001.md) was submitted to main in [product PR #120](https://github.com/MattCarneiiro/shieldbreaker/pull/120) and [knowledge PR #15](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/15). The [local console checks](validation/MAC-001/REPORT.md) covered independent grants and revocation.

[UI-002](tasks/UI-002.md) reached main in [product PR #119](https://github.com/MattCarneiiro/shieldbreaker/pull/119) and [knowledge PR #14](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/14). All 59 Android tests and the [physical button checks](validation/UI-002/REPORT.md) passed with client 0.11.0.

[UI-001](tasks/UI-001.md) reached main in [product PR #118](https://github.com/MattCarneiiro/shieldbreaker/pull/118) and [knowledge PR #13](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/13). These PRs include the FND-008 through FND-010 dependencies because their earlier merges targeted predecessor branches. At submission main contained FND-007. See the [physical fullscreen checks](validation/UI-001/REPORT.md).

[FND-010](tasks/FND-010.md) was submitted in [product PR #117](https://github.com/MattCarneiiro/shieldbreaker/pull/117) and [knowledge PR #12](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/12) on the FND-009 branches. Check the targets before integration. The [physical USB restart checks](validation/FND-010/REPORT.md) passed with client 0.9.0.

[FND-009](tasks/FND-009.md) was submitted in [product PR #116](https://github.com/MattCarneiiro/shieldbreaker/pull/116) and [knowledge PR #11](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/11) on the FND-008 branches. Check the targets before integration. The [physical USB state comparison](validation/FND-009/REPORT.md) passed with client 0.8.0.

[FND-008](tasks/FND-008.md) was submitted in [product PR #115](https://github.com/MattCarneiiro/shieldbreaker/pull/115) and [knowledge PR #10](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/10) on the FND-007 branches. Confirm both bases after integrating FND-007. [Physical USB and Wi-Fi restart checks](validation/FND-008/REPORT.md) passed with client 0.7.1.

[FND-007](tasks/FND-007.md) was submitted in [product PR #114](https://github.com/MattCarneiiro/shieldbreaker/pull/114) and [knowledge PR #9](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/9). [Wi-Fi verification](validation/FND-007/REPORT.md) passed with temporary access. Ongoing firewall access remains undecided.

[FND-006](tasks/FND-006.md) was submitted in [product PR #113](https://github.com/MattCarneiiro/shieldbreaker/pull/113) and [knowledge PR #8](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/8). Both target main. The [USB pairing checks](validation/FND-006/REPORT.md) passed on the physical SHIELD.

[FND-005](tasks/FND-005.md) was submitted in [product PR #112](https://github.com/MattCarneiiro/shieldbreaker/pull/112) and [knowledge PR #7](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/7). A separate [Play Store crash](validation/FND-005/PLAY-STORE.md) can interrupt device tests.

[FND-004](tasks/FND-004.md) was submitted in [product PR #111](https://github.com/MattCarneiiro/shieldbreaker/pull/111) and [knowledge PR #6](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/6).

[FND-003](tasks/FND-003.md) is in review in [product PR #110](https://github.com/MattCarneiiro/shieldbreaker/pull/110) and [knowledge PR #5](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/5).

[FND-002](tasks/FND-002.md) was submitted in [product PR #109](https://github.com/MattCarneiiro/shieldbreaker/pull/109) and [knowledge PR #4](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/4).

[FND-001](tasks/FND-001.md) was submitted in [product PR #108](https://github.com/MattCarneiiro/shieldbreaker/pull/108) and [knowledge PR #3](https://github.com/MattCarneiiro/shieldbreaker-knowledge/pull/3). Check the target branches of stacked PRs before assuming all changes reached main.

[SETUP-001](tasks/SETUP-001.md) and [SETUP-002](tasks/SETUP-002.md) are complete. See the [setup checks](validation/SETUP-006/REPORT.md) for toolchain evidence and limits.

FND-004 uses the [SETUP-006](tasks/SETUP-006.md) handshake independently of the console. Check the [contract PR](https://github.com/MattCarneiiro/shieldbreaker/pull/107) for integration status.

[Hardware discovery](validation/DISC-001/REPORT.md) and [device readiness](validation/DISC-002/REPORT.md) are complete. CONDITIONAL_GO covers short sessions only.

[Live board](https://github.com/users/MattCarneiiro/projects/2)
