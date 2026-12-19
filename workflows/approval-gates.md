# Approval gates

Gate | Evidence presented | Explicit maintainer decision
---|---|---
1 · Design Review | Goal, boundaries, dependencies, alternatives, risks, files, flow, proposed interfaces and code, teaching notes, criteria and tests | Authorize implementation
2 · Code Review | Complete diff, linked PRs, responsibilities, test output and limits | Authorize functional validation
3 · Final Approval | Observed behavior, hardware conditions when applicable, evidence and unmet criteria | Accept the result

Record the decision and source in the task. A change request keeps the gate open. Repeat affected checks after revisions. The maintainer performs merges. Keep initial file review separate from design approval.
