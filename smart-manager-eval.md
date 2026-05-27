# SmartManager - GitHub Work Evaluator

Evaluate a person's GitHub work using the SmartManager CLI tool. Analyzes commits, pull requests, code reviews, and releases over a configurable time window.

## Prerequisites

- Project location: `~/Projects/SmartManager`
- Python virtual env: `~/Projects/SmartManager/venv`
- Dependencies: PyGithub, python-dateutil, rich (installed in venv)

### Required Environment Variables

| Variable | Purpose |
|----------|---------|
| `GITHUB_TOKEN` | GitHub Personal Access Token (fine-grained or classic) |
| `GITHUB_BASE_URL` | (Optional) GitHub Enterprise URL, e.g. `https://github.intuit.com` |

If `GITHUB_TOKEN` is not set, prompt the user. Token creation instructions are in `~/Projects/SmartManager/README.md`.

## Running the Tool

Always activate the venv first:

```bash
source ~/Projects/SmartManager/venv/bin/activate
```

### Command Format

```bash
python -m smart_manager --username <github_username> [options]
```

### Options

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `--username` | `-u` | GitHub username to evaluate (required) | — |
| `--base-url` | `-b` | GitHub Enterprise base URL | `https://api.github.com` |
| `--org` | `-o` | Scope to a specific GitHub organization | all user repos |
| `--repos` | `-r` | Specific repos (`owner/repo` format, space-separated) | all user repos |
| `--days` | `-d` | Number of days to look back | 30 |
| `--token` | `-t` | GitHub PAT (alternative to env var) | `GITHUB_TOKEN` env |

### GitHub Enterprise (Intuit)

For Intuit's GitHub Enterprise, always include `--base-url https://github.intuit.com`. The username is the Enterprise login (e.g. `skalgaonkar`), not an email address.

```bash
export GITHUB_TOKEN="<token>"
python -m smart_manager --username <user> --base-url https://github.intuit.com
```

## What the Tool Analyzes

| Dimension | Metrics |
|-----------|---------|
| **Commits** | Total count, lines added/deleted, files changed, repos contributed to, active days, commits per day, distribution by weekday |
| **Pull Requests** | Opened/merged/closed counts, merge rate, time-to-merge, lines per PR, files per PR, size distribution (XS/S/M/L/XL), comments per PR |
| **Code Reviews** | Reviews given (approved/changes requested/commented), review comments, avg comment length, unique PRs reviewed, repos reviewed |
| **Releases** | Releases involved in, releases authored, repos with releases |

## Interpreting the Report

The tool outputs an **Overall Assessment** with four rated dimensions:

| Dimension | High | Moderate | Low | None/N/A |
|-----------|------|----------|-----|----------|
| Output Volume | 50+ commits | 20-49 commits | 1-19 commits | 0 commits |
| Code Complexity | 200+ lines/commit avg | 50-200 lines/commit | <50 lines/commit | No data |
| Review Engagement | 15+ reviews | 5-14 reviews | 1-4 reviews | 0 reviews |
| Consistency | 20+ active days | 12-19 days | 5-11 days | <5 days |

### Common Patterns to Flag

- **High PRs, 0 comments**: Possible rubber-stamp reviews or auto-merging
- **Many XL PRs**: May indicate PRs that should be broken into smaller units
- **Low review engagement**: Not participating in team code review
- **Sporadic consistency**: Work concentrated in bursts rather than steady flow
- **0 commits but PRs exist**: Token may lack Contents read permission, or commits are in org repos not directly linked to user profile — try scoping with `--org`

## Workflow

1. Confirm username and GitHub instance (public vs Enterprise)
2. Ensure `GITHUB_TOKEN` is set
3. Run the command from `~/Projects/SmartManager` with venv activated
4. Present findings to the user with interpretation
5. Suggest follow-ups: different time window, scoping to an org, comparing team members
