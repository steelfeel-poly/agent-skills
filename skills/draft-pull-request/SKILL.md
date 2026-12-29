---
name: draft-pull-request
description: Draft a pull request title and body from a branch, diff, or change description. Use when the user wants a PR description, review handoff, or copy-ready pull request draft.
---

# Draft a pull request

Identify the target branch from the user, existing PR metadata, or the repository default. For a branch, inspect the commits and diff since the merge base. Use any supplied changes and test results when repository access is unavailable. If working-tree edits are relevant but absent from the branch diff, account for them only when the user includes them in the requested scope.

Follow the repository's PR template and title conventions when present. Write a title that names the changed behavior. In the body, cover the reason for the change, the behavior reviewers should expect, and the verification actually performed. Group implementation details by behavior so reviewers can understand the change without reading a file-by-file inventory.

Highlight migration, configuration, compatibility, or rollout details when they matter to review or deployment. Record failed or pending checks accurately. Add issue references supplied by the user or verified from repository context. Use closing keywords only when the PR is intended to close the issue.

Return a copy-ready title and Markdown body. Creating, updating, or publishing a pull request requires the user to request that action.
