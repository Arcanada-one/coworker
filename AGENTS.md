# AGENTS.md

Coworker: a vendor-neutral CLI that moves bulk input and output off your reasoning model. This file is a router: rules live in the files it links.

Galaxy canon: [Arcanada galaxy canon](https://github.com/Arcanada-one/collective-mailbox/blob/main/docs/knowledge-collective/galaxy/CANON.md) (local: `/home/dev/arcanada/Projects/Collective-Mailbox/code/collective-mailbox/docs/knowledge-collective/galaxy/CANON.md`) — rules for every Arcanada repository; read it before work. The canon is in a private repository; outside contributors follow this file and CONTRIBUTING.md.

## Post-merge cleanup
After a merge to `main` and its deploy, delete the merged branch, local worktrees and clones, build outputs, and unused CI artifacts.
Never delete unmerged work; finish it into `main`.
See [the ecosystem mandate](https://github.com/Arcanada-one/arcanada-workspace/blob/main/documentation/mandates/post-merge-cleanup-mandate.md).
