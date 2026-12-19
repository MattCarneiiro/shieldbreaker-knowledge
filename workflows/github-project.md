# GitHub Project 2

[Engineering Roadmap](https://github.com/users/MattCarneiiro/projects/2) uses one issue per [roadmap entry](../ROADMAP.md) in MattCarneiiro/shieldbreaker. Both repositories reference that issue.

Before adding an item, read all open and closed issues, project drafts and existing items across every page. Match Feature ID, the [ID] title prefix and the hidden marker `<!-- shieldbreaker-feature-id: ID -->`. Reuse the matching issue. Link it only if absent. Stop on conflicting matches. Never overwrite manual decisions, reopen an issue or retry a failed creation without reconciling.

Status options in order: Backlog, Ready, Specification, Design Review, Development, Testing, Code Review, Validation, Final Approval, Done, Blocked.

Field | Rule
---|---
Feature ID | Immutable text key
Order | Global roadmap position, independent of issue number
Phase, Module, Sprint | Approved grouping. Only Foundation has sprint assignments
Priority, Size | Leave blank until estimated by the maintainer
Design Approval, Code Approval, Final Approval | Pending, Approved or Changes Requested. Historical discovery approvals stay blank
Start Date, Target Date | Leave blank until scheduled

## Views and UI completion

The CLI GraphQL configuration exposed visible fields and filters. The REST create-view request returned HTTP 404. For the remaining layout preferences, open each view as a project editor, apply the settings below and save changes. Do not recreate existing views.

View | Layout | Setting
---|---|---
[Development Board](https://github.com/users/MattCarneiiro/projects/2/views/1) | Board | Verify column field Status
[Master Backlog](https://github.com/users/MattCarneiiro/projects/2/views/2) | Table | Sort by Order ascending and save
[Roadmap](https://github.com/users/MattCarneiiro/projects/2/views/3) | Roadmap | Group by Phase. In date fields select Start Date and Target Date. Leave items unscheduled
[Current Sprint](https://github.com/users/MattCarneiiro/projects/2/views/4) | Board | Verify Status columns. Filter Sprint 0. Change the filter only on explicit sprint transition
[Review Queue](https://github.com/users/MattCarneiiro/projects/2/views/5) | Table | Design Review, Code Review or Final Approval
[Completed](https://github.com/users/MattCarneiiro/projects/2/views/6) | Table | Done
[Blocked](https://github.com/users/MattCarneiiro/projects/2/views/7) | Table | Blocked

Reopen saved views and verify the first and last Order values, date field names, sprint membership and status filters. See the [approval rules](approval-gates.md).
