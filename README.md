# issue-agent-worker

This is a set of Bash scripts intended to regularly pull issues from your Github repository, address them using Claude code, and open PRs.

## Prerequisites

- Have `gh` CLI installed
- Have `claude` CLI installed
- Have `jq` installed

## Install

1. Clone this repository
2. From the root, run `./setup` (this will suggest adding `bin/` to your PATH)
3. Open a new terminal or source your shell profile
4. `cd` into your repository

## Usage

1. Run `issue-agent-cron` from your repository

## Scripts

- **`issue-agent-cron`** — Fetches open issues and processes each one in its own git worktree, piping each issue to the configured `address-issue` script.

### API (`api/`)

Internal scripts used by the above. Not added to PATH.

- **`api/gh/list-issues`** — Lists open GitHub issues as JSON, including ID, title, body, author, and labels.
- **`api/claude/address-issue`** — Accepts an issue JSON object via stdin and runs it through Claude Code.

## Configuration (`issue-agent-config.json`)

Configuration is optional. Place an `issue-agent-config.json` in your repository to override defaults. If not present, `issue-agent-config.default.json` (bundled with the scripts) is used.

```json
{
    "worktreesLocation": "~/.issue-agent-worker/worktrees",
    "api": {
        "list-issues": "api/gh/list-issues",
        "address-issue": "api/claude/address-issue"
    }
}
```

- **`worktreesLocation`** — Directory where git worktrees will be created for each issue. Defaults to `~/.issue-agent-worker/worktrees`.
- **`api`** — Override the default API scripts. Paths are relative to the config file. Defaults to the bundled `api/gh/` and `api/claude/` scripts.
