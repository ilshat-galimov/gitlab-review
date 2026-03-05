# Code Review Plugin (GitLab)

Automated code review for GitLab merge requests using multiple specialized agents with confidence-based scoring.

Adapted from the [Anthropic code-review plugin](https://claude.com/plugins/code-review) for GitLab.

## Agents

The plugin uses specialized review agents (defined in `agents/`):

| Agent | Description |
|-------|-------------|
| `claude-md-compliance` | Checks adherence to project CLAUDE.md guidelines |
| `bug-detection` | Scans for obvious bugs in changes |
| `historical-context` | Analyzes git blame/history for context-based issues |
| `previous-mr-comments` | Checks if comments from past MRs apply |
| `code-comments-compliance` | Ensures changes follow guidance in code comments |
| `security-review` | Identifies security vulnerabilities (injection, auth, data exposure, etc.) |
| `performance-review` | Detects performance issues (N+1 queries, memory leaks, etc.) |
| `confidence-scorer` | Scores each finding 0-100 for confidence |

## Commands

### `/code-review <MR_IID>`

Reviews a GitLab merge request using 7 parallel review agents plus confidence scoring. Only issues scoring 80+ are posted as inline threaded comments and a summary note on the MR.

### `/code-review-local`

Reviews the current branch locally without posting anything to GitLab. Diffs the current branch against the target branch (`main`/`master`) using local git, runs 6 parallel agents (same as above minus `previous-mr-comments`), and outputs the review directly in the conversation.

Useful for:
- Reviewing changes before pushing
- Iterating on fixes without cluttering the MR with comments
- Reviewing work-in-progress code that doesn't have an MR yet

## Prerequisites

- GitLab MCP server configured and connected (see setup below)
- Git repository with GitLab remote
- CLAUDE.md files (optional, improves review quality)

### GitLab MCP Setup

This plugin requires the [`@zereight/mcp-gitlab`](https://github.com/zereight/gitlab-mcp) MCP server.

**Quick install via CLI:**

```bash
claude mcp add -e 'GITLAB_PERSONAL_ACCESS_TOKEN=${GITLAB_PERSONAL_ACCESS_TOKEN}' -s local gitlab-mcp -- npx -y @zereight/mcp-gitlab
```

For self-hosted GitLab:

```bash
claude mcp add \
  -e 'GITLAB_PERSONAL_ACCESS_TOKEN=${GITLAB_PERSONAL_ACCESS_TOKEN}' \
  -e 'GITLAB_API_URL=https://gitlab.example.com/api/v4' \
  -s local gitlab-mcp -- npx -y @zereight/mcp-gitlab
```

Use `-s user` to install globally, or `-s project` for a specific repo.

**Or manually** add to your `.mcp.json` (project root or `~/.claude/.mcp.json`):

```json
{
  "gitlab-mcp": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "@zereight/mcp-gitlab"],
    "env": {
      "GITLAB_PERSONAL_ACCESS_TOKEN": "<your-token>",
      "GITLAB_API_URL": "https://gitlab.com/api/v4"
    }
  }
}
```

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GITLAB_PERSONAL_ACCESS_TOKEN` | Yes | — | GitLab PAT with `api` scope |
| `GITLAB_API_URL` | No | `https://gitlab.com/api/v4` | API URL (change for self-hosted) |
| `USE_PIPELINE` | No | `false` | Enable pipeline tools |
| `USE_MILESTONE` | No | `false` | Enable milestone tools |
| `USE_GITLAB_WIKI` | No | `false` | Enable wiki tools |
| `GITLAB_READ_ONLY_MODE` | No | `false` | Restrict to read-only operations |

Verify the server is connected by running `/mcp` in Claude Code.

## Usage

```bash
# Review MR #123
/code-review 123

# On a branch with an open MR, review it automatically
/code-review

# Review current branch locally (no MR posting)
/code-review-local
```

## Configuration

### Adjusting confidence threshold

Edit `commands/code-review.md` or `commands/code-review-local.md` and change the threshold value (default: 80):
```
Filter out any issues with a score less than 80.
```

### Adding review focus areas

Add new agent files in `agents/` and reference them in the command files.
