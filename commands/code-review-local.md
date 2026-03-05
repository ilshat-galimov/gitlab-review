---
allowed-tools: mcp__gitlab-mcp__list_commits, mcp__gitlab-mcp__get_commit, mcp__gitlab-mcp__get_commit_diff, Bash(git log:*), Bash(git blame:*), Bash(git rev-parse:*), Bash(git remote:*), Bash(git diff:*), Bash(git merge-base:*), Bash(git branch:*), Glob, Grep, Read, Agent
description: Code review the current branch locally (no MR posting)
---

Code review the current branch locally. Diffs are computed from the local git history, and the review is output directly in the conversation — nothing is posted to GitLab. This is useful for reviewing changes before pushing or opening a merge request.

To do this, follow these steps precisely:

## Step 0: Determine project and diff

Determine the GitLab project path and base URL from the git remote:
- Run `git remote get-url origin` to get the remote URL
- Extract the project path (e.g., `group/subgroup/project`) from the URL
- Extract the GitLab instance base URL (e.g., `https://gitlab.com`)

Determine the current branch with `git branch --show-current`, and the target branch by finding the merge base. Try `git merge-base main HEAD`, then `git merge-base master HEAD` if that fails, then the default remote HEAD (`git symbolic-ref refs/remotes/origin/HEAD`).

Compute the diff: `git diff $(git merge-base <target> HEAD)..HEAD`. Exclude lock/generated files by appending `-- . ':!package-lock.json' ':!yarn.lock' ':!pnpm-lock.yaml' ':!Gemfile.lock' ':!go.sum'`.

If the diff is empty, inform the user and stop.

## Step 1: Gather CLAUDE.md files

Use a Haiku agent to give you a list of file paths to (but not the contents of) any relevant CLAUDE.md files from the codebase: the root CLAUDE.md file (if one exists), as well as any CLAUDE.md files in the directories whose files were changed.

## Step 2: Summarize the change

Use a Haiku agent to view the diff and return a summary of the change.

## Step 3: Launch 6 parallel review agents

Launch these review agents in parallel. Provide each with the diff from Step 0, the CLAUDE.md file paths from Step 1, and the project path. Each agent should return a list of issues and the reason each issue was flagged.

**Each issue must include** the precise file path and line number so the developer can locate it.

a. `claude-md-compliance` - also provide the CLAUDE.md file paths from Step 1
b. `bug-detection`
c. `historical-context`
d. `code-comments-compliance`
e. `security-review`
f. `performance-review`

## Step 4: Confidence scoring

For each issue found in Step 3, launch a parallel `confidence-scorer` agent. Provide it with the diff, the issue description, and the list of CLAUDE.md files from Step 1.

## Step 5: Filter issues

Filter out any issues with a score less than 80.

## Step 6: Output review

Output the review directly in the conversation. Do **not** post anything to GitLab.

When writing the review, keep in mind to:
a. Keep your output brief
b. Avoid emojis
c. Cite relevant code with file paths and line numbers
d. Categorize issues by type (Bug, Security, Performance, CLAUDE.md, etc.)

Examples of false positives, for steps 3 and 4:

- Pre-existing issues
- Something that looks like a bug but is not actually a bug
- Pedantic nitpicks that a senior engineer wouldn't call out
- Issues that a linter, typechecker, or compiler would catch (e.g., missing or incorrect imports, type errors, broken tests, formatting issues, pedantic style issues like newlines). No need to run these build steps yourself -- it is safe to assume that they will be run separately as part of CI.
- General code quality issues (e.g., lack of test coverage, general security issues, poor documentation), unless explicitly required in CLAUDE.md
- Issues that are called out in CLAUDE.md, but explicitly silenced in the code (e.g., due to a lint ignore comment)
- Changes in functionality that are likely intentional or are directly related to the broader change
- Real issues, but on lines that the user did not modify
- Theoretical security issues that require specific conditions unlikely in this codebase
- Performance issues that would only matter at extreme scale not relevant to this application

Notes:

- Do not check build signal or attempt to build or typecheck the app. These will run separately, and are not relevant to your code review.
- Make a todo list first
- You must cite each issue with file path and line number (e.g., if referring to a CLAUDE.md, you must cite it)
- For your output, follow this format precisely (assuming for this example that you found 3 issues):

---

### Code review

Found 3 issues:

**Security**

1. SQL injection vulnerability in query builder - unescaped user input passed directly to query

`src/db/queries.ts:45-50`

**Bug**

2. Missing null check causes crash when user has no profile (CLAUDE.md says "Always handle nullable relations")

`src/handlers/user.ts:23-28`

**Performance**

3. N+1 query in user list endpoint - fetches roles individually per user inside loop

`src/api/users.go:67-75`

---

- Or, if you found no issues:

---

### Code review

No issues found. Checked for bugs, security vulnerabilities, performance issues, and CLAUDE.md compliance.

---
