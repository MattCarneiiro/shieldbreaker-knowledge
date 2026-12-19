# SETUP-002 · Knowledge System Validation

[Issue #4](https://github.com/MattCarneiiro/shieldbreaker/issues/4) · Foundation · Sprint 0 · Engineering

**Finding** — The documentation leads a new contributor to a completed task. The repository structure and roadmap checks passed. Correct the handoff before relying on it for the next session.

## Baseline and method

Read-only check on Windows using PowerShell, Node.js and GitHub CLI. Both working trees were clean. Knowledge revision [8963326](https://github.com/MattCarneiiro/shieldbreaker-knowledge/commit/8963326d371125d911fdd1322550752605a5bedc) matched remote main. Product revision [d194aab](https://github.com/MattCarneiiro/shieldbreaker/commit/d194aab55fdb636367d3789c733903a012daab20) supplied the cross-repository context.

Check | Result | Evidence
---|---|---
Structure | PASS | All 43 knowledge and 12 product Markdown documents were nonempty. The index leads to workflow rules, hardware, architecture, decisions, specifications, research, tasks and validation.
Relative links | PASS | Resolved 69 knowledge and 16 product inline destinations from each source directory. All matched paths with exact casing.
Navigation | PASS with observations | Both changelogs and PR templates sit outside the README link graphs. The product host and client READMEs also have no incoming path from the product README. All task and validation records in the knowledge baseline are reachable.
Roadmap | PASS | Parsed order, ID and title from each row and phase and sprint from its heading. Matched 106 unique IDs in positions 1–106 to 106 distinct product issue URLs in [Project 2](https://github.com/users/MattCarneiiro/projects/2). All compared fields matched.
Decision consistency | PASS | ADR-0001 records two independent repositories. DISC-002 and hardware/readiness.md limit CONDITIONAL_GO to short sessions. The architecture remains provisional pending SETUP-003.
Current handoff | FAIL | STATUS.md points to SETUP-001 and tasks/SETUP-001.md lists two pending gates. [Issue #3](https://github.com/MattCarneiiro/shieldbreaker/issues/3) is Done with all three approvals. The maintainer selected SETUP-002 for validation. The project snapshot still lists #4 in Backlog with approvals pending.

## Proposed correction

Update STATUS.md and the SETUP-001 task, preserve the original pre-commit report and add a SETUP-002 task with linked evidence. Keep the historical report intact so its pre-publication results remain reproducible. No changes to product code, project fields or device settings.

Recheck the path from INDEX.md through STATUS.md to the selected task and its report. Require one current task, completed bootstrap gates, an intact historical report and zero broken local links. Reconcile the board at review. No acceptance or merge is implied by this audit.

The link scan covered inline paths. External URL availability, fragment resolution, GitHub form rendering and hardware behavior were outside scope. Semantic checks covered the records listed above.
