---
allowed-tools: mcp__gitlab-mcp__get_merge_request, mcp__gitlab-mcp__get_merge_request_diffs, mcp__gitlab-mcp__list_merge_request_diffs, mcp__gitlab-mcp__mr_discussions, mcp__gitlab-mcp__list_merge_requests, mcp__gitlab-mcp__get_file_contents, mcp__gitlab-mcp__get_repository_tree, mcp__gitlab-mcp__create_merge_request_note, mcp__gitlab-mcp__create_merge_request_thread, mcp__gitlab-mcp__list_commits, mcp__gitlab-mcp__get_commit, mcp__gitlab-mcp__get_commit_diff, mcp__gitlab-mcp__get_branch_diffs, Bash(git log:*), Bash(git blame:*), Bash(git rev-parse:*), Bash(git remote:*), Glob, Grep, Read, Agent
description: Code review a GitLab merge request
argument-hint: <MR_IID>
---

Provide a code review for the given GitLab merge request.

To do this, follow these steps precisely:

## Step 0: Determine GitLab project

Determine the GitLab project ID or path from the git remote:
- Run `git remote get-url origin` to get the remote URL
- Extract the project path (e.g., `group/subgroup/project`) from the URL
- Extract the GitLab instance base URL (e.g., `https://gitlab.com`)
- This will be used as `project_id` in all GitLab MCP tool calls

If a merge request IID was provided as an argument, use it. Otherwise, determine the current branch and find any open MR for it using `mcp__gitlab-mcp__get_merge_request` with `source_branch`.

## Step 1: Eligibility check

Use a Haiku agent to check if the merge request (a) is closed/merged, (b) is a draft/WIP, (c) does not need a code review (e.g., automated MR or trivially simple), or (d) already has a code review comment from a previous run (look for "### Code review" in existing discussions). If so, do not proceed.

Use `mcp__gitlab-mcp__get_merge_request` and `mcp__gitlab-mcp__mr_discussions` for this check.

## Step 2: Gather CLAUDE.md files

Use a Haiku agent to give you a list of file paths to (but not the contents of) any relevant CLAUDE.md files from the codebase: the root CLAUDE.md file (if one exists), as well as any CLAUDE.md files in the directories whose files the merge request modified.

## Step 3: Summarize the change

Use a Haiku agent to view the merge request details and diffs, and ask the agent to return a summary of the change.

Use `mcp__gitlab-mcp__get_merge_request` and `mcp__gitlab-mcp__get_merge_request_diffs` for this. Use the `excluded_file_patterns` parameter to skip lock and generated files (e.g., `["package-lock\\.json", "yarn\\.lock", "pnpm-lock\\.yaml", "Gemfile\\.lock", "go\\.sum", "\\.generated\\."]`). If the diff response appears truncated, use `mcp__gitlab-mcp__list_merge_request_diffs` with pagination to retrieve the full set of changes.

Also extract and save the `diff_refs` from the merge request response (`base_sha`, `head_sha`, `start_sha`) — these are needed in Step 8 for posting inline comments.

## Step 4: Launch 7 parallel review agents

Launch these review agents in parallel. Provide each with the MR diffs from Step 3, the CLAUDE.md file paths from Step 2, and the project path. Each agent should return a list of issues and the reason each issue was flagged.

**Each issue must include** the precise file path (`new_path` for added/modified lines, `old_path` for deleted lines) and line number (`new_line` or `old_line`) from the diff, so that inline comments can be posted on the exact diff lines in Step 8.

a. `claude-md-compliance` - also provide the CLAUDE.md file paths from Step 2
b. `bug-detection`
c. `historical-context`
d. `previous-mr-comments` - also provide the project path and current MR IID
e. `code-comments-compliance`
f. `security-review`
g. `performance-review`

## Step 5: Confidence scoring

For each issue found in Step 4, launch a parallel `confidence-scorer` agent. Provide it with the MR data, the issue description, and the list of CLAUDE.md files from Step 2.

## Step 6: Filter issues

Filter out any issues with a score less than 80. If there are no issues that meet this criteria, do not proceed to commenting, but still post a "no issues found" comment.

## Step 7: Re-check eligibility

Use a Haiku agent to repeat the eligibility check from Step 1, to make sure that the merge request is still eligible for code review (not closed/merged in the meantime).

## Step 8: Post review comments

Post the review in two parts: inline threaded comments on specific diff lines, and a summary note.

### 8a. Post inline threaded comments

For each filtered issue, use `mcp__gitlab-mcp__create_merge_request_thread` to post an inline comment directly on the relevant diff line. Use the `diff_refs` saved from Step 3 and the file/line info from the agents:

- `position.position_type`: `"text"`
- `position.base_sha`: from `diff_refs.base_sha`
- `position.head_sha`: from `diff_refs.head_sha`
- `position.start_sha`: from `diff_refs.start_sha`
- `position.new_path` and `position.old_path`: the file path (use the same value for both if the file was not renamed)
- `position.new_line`: the line number in the modified file (for added/modified lines)
- `position.old_line`: the line number in the original file (for deleted lines; set to `null` for added lines)

The `body` should be a concise description of the issue, prefixed with the category in bold (e.g., `**Bug**: ...`, `**Security**: ...`).

If a thread creation fails (e.g., line number mismatch), skip it — the issue will still appear in the summary note.

### 8b. Post summary note

Use `mcp__gitlab-mcp__create_merge_request_note` to post a summary comment on the merge request. Provide the `project_id` (project path) and `merge_request_iid`.

When writing your comment, keep in mind to:
a. Keep your output brief
b. Avoid emojis
c. Link and cite relevant code, files, and URLs
d. Categorize issues by type (Bug, Security, Performance, CLAUDE.md, etc.)

Examples of false positives, for steps 4 and 5:

- Pre-existing issues
- Something that looks like a bug but is not actually a bug
- Pedantic nitpicks that a senior engineer wouldn't call out
- Issues that a linter, typechecker, or compiler would catch (e.g., missing or incorrect imports, type errors, broken tests, formatting issues, pedantic style issues like newlines). No need to run these build steps yourself -- it is safe to assume that they will be run separately as part of CI.
- General code quality issues (e.g., lack of test coverage, general security issues, poor documentation), unless explicitly required in CLAUDE.md
- Issues that are called out in CLAUDE.md, but explicitly silenced in the code (e.g., due to a lint ignore comment)
- Changes in functionality that are likely intentional or are directly related to the broader change
- Real issues, but on lines that the user did not modify in their merge request
- Theoretical security issues that require specific conditions unlikely in this codebase
- Performance issues that would only matter at extreme scale not relevant to this application

Notes:

- Do not check build signal or attempt to build or typecheck the app. These will run separately, and are not relevant to your code review.
- Use GitLab MCP tools to interact with GitLab (e.g., to fetch a merge request, or to create comments), NOT web fetch or curl.
- Make a todo list first
- You must cite and link each bug (e.g., if referring to a CLAUDE.md, you must link it)
- For your final comment, follow the following format precisely (assuming for this example that you found 3 issues):

---

### Code review

Found 3 issues:

**Security**

1. SQL injection vulnerability in query builder - unescaped user input passed directly to query

[`src/db/queries.ts#L45-L50`](https://gitlab.com/group/project/-/blob/FULL_SHA/src/db/queries.ts#L45-50)

**Bug**

2. Missing null check causes crash when user has no profile (CLAUDE.md says "Always handle nullable relations")

[`src/handlers/user.ts#L23-L28`](https://gitlab.com/group/project/-/blob/FULL_SHA/src/handlers/user.ts#L23-28)

**Performance**

3. N+1 query in user list endpoint - fetches roles individually per user inside loop

[`src/api/users.go#L67-L75`](https://gitlab.com/group/project/-/blob/FULL_SHA/src/api/users.go#L67-75)

Generated with [Claude Code](https://claude.ai/code)

<sub>If this review was useful, react with :thumbsup:. Otherwise, react with :thumbsdown:.</sub>

---

- Or, if you found no issues:

---

### Code review

No issues found. Checked for bugs, security vulnerabilities, performance issues, and CLAUDE.md compliance.

Generated with [Claude Code](https://claude.ai/code)

---

- When linking to code, follow this GitLab format precisely, otherwise the Markdown won't render correctly: `https://gitlab.com/group/project/-/blob/FULL_COMMIT_SHA/path/to/file.ext#L10-15`
  - Requires full git SHA (40 characters)
  - You must resolve the full SHA yourself using `git rev-parse HEAD` or from the MR data. Do NOT use abbreviated SHAs.
  - Use the actual GitLab instance URL from the git remote (may not be gitlab.com)
  - `#` sign after the file name
  - Line range format is `L[start]-[end]`
  - Provide at least 1 line of context before and after, centered on the line you are commenting about
