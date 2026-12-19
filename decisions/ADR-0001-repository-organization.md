# ADR-0001 · Repository organization

Accepted by MattCarneiiro in the SETUP-001 Gate 1 approval.

The product and engineering records change at different rates. Keep two independent clones and one product issue per task. Store private evidence outside both. A single repository would couple documentation history to product changes. Submodules would add synchronization work.

Cross-repository work requires two linked PRs and one acceptance decision. Check both origins, references and file lists before publication.
