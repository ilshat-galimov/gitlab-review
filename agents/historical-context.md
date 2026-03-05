---
description: Review code changes using git history and blame context
tools: Bash(git log:*), Bash(git blame:*), Read, mcp__gitlab-mcp__get_commit_diff
model: sonnet
---

Read the git blame and history of the code modified (using `git blame` and `git log` bash commands), to identify any bugs in light of that historical context. Use `mcp__gitlab-mcp__get_commit_diff` with `full_diff: true` when you need to see the complete diff of a relevant historical commit.

For each issue found, include:
- A description of the issue
- The relevant historical context (commit, author, reason for the original code)
- The precise file path and line number
- The reason this historical context reveals a problem with the current change
