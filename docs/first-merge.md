# First green merge

Start with an empty repository and push the project's public `main` history, including the pinned
tool commit. The queue reads that commit from the first-parent history of `main`.

1. Protect `main` with the merge queue, squash merges and the `ci-gate` check from GitHub Actions.
   Require the queue workflow from this repository's `main` through an organization ruleset.
2. Open a draft pull request from a separate worktree. Describe the change and its acceptance
   evidence. Mark it ready and verify both admission checks at the final head.
3. Use the [pinned launcher](delivery/merge-queue.md) from the main checkout. Follow the runs on
   the merge group. After the squash merge, check the audit for the resulting commit on `main`.

For a single-user documentation change outside the required review paths, the pull request provides
the order. The queue selects verification from the actual changes.
