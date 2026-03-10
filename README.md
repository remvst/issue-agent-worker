# gh-agent-worker

This is a set of Bash scripts intended to regularly pull issues from your Github repository, address them using Claude code, and open PRs.

## Prerequisites

- Have `gh` CLI installed
- Have `claude` CLI installed
- Have `jq` installed

## Install

1. Clone this repository
2. From the root, run `./setup` (this will add the scripts to your PATH and make them executable)
3. Open a new terminal or source your shell profile
4. Copy `gh-agent-config.sample.json` to `gh-agent-config.json` in your repository and configure it
5. `cd` into your repository

## Usage

1. Run `gh-agent-cron` from your repository

## Scripts

- **`gh-agent-cron`** — Main entry point. Fetches open issues and processes each one in its own git worktree.
- **`gh-agent-issues`** — Lists open GitHub issues as JSON.
- **`gh-agent-fetch-issue <issue-id>`** — Fetches a single issue's details as JSON.
- **`gh-agent-address-issue <issue-id>`** — Uses Claude Code to address an issue, commits the result, and opens a PR.

## Configuration (`gh-agent-config.json`)

```json
{
    "worktreesLocation": "/path/to/worktrees"
}
```

- **`worktreesLocation`** — Directory where git worktrees will be created for each issue.
