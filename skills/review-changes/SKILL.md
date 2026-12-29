---
name: review-changes
description: Review a Git diff, branch, pull request, or local changes for actionable bugs and regressions. Use when the user asks for code review or wants to know what could break before merging.
---

# Review changes

Review the scope the user named. For a branch review, compare the head against its merge base with the requested target branch. When no target is supplied, use the PR base or the repository's default branch and identify the base in the review. For a working-tree review, check staged, unstaged, and relevant untracked files.

Trace changed behavior through its callers, configuration, migrations, and tests as needed. Look for concrete inputs or sequences that reach a failure, including older persisted records when the change affects stored data. Check whether adjacent code prevents the failure before reporting it.

Lead with findings ordered by impact. For each finding, cite the smallest relevant file and line, give the condition that triggers the problem, and explain the user-visible or operational consequence. If the evidence depends on an assumption, name it. Keep optional polish out of the findings unless the user asks for it.

When no actionable defect is found, state the reviewed scope and any verification gaps that matter. For a review-only request, keep the worktree read-only. Treat edits or posting review comments as actions that require a user request.
