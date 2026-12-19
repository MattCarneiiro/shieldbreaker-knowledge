# Git workflow

Review the uncommitted skeleton in each clone before creating its first main commit. Include documentation, policy and templates only. Check author identity, sanitized file list and empty remote again. Suggested subject: `chore: bootstrap project structure`.

After initialization keep main stable. Create one short-lived branch per task per affected repository. Use small commits and one PR per affected repository, both referencing the same product issue. Example: `feature/FND-003-usb-communication`. Never force push or auto-merge. Verify all linked changes are integrated before closing the issue.
