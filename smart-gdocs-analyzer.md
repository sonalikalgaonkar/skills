# Smart Google Docs Analyzer

Assess a user's Google Drive document work — creation, editing, reviewing, commenting — with quality scores and performance insights.

## Prerequisites

- Project location: `~/Projects/SmartGoogleDocsAnalyzer`
- Python virtual env: `~/Projects/SmartGoogleDocsAnalyzer/.venv`
- Dependencies: google-api-python-client, google-auth-oauthlib, rich (installed in venv)
- OAuth credentials: `~/Projects/SmartGoogleDocsAnalyzer/credentials.json` (Google Cloud Console OAuth2 Desktop App)
- Google APIs enabled: **Google Drive API** and **Google Docs API**

### First-Time Setup

If the venv doesn't exist yet:

```bash
cd ~/Projects/SmartGoogleDocsAnalyzer
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

If `credentials.json` is missing, instruct the user to:
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Enable Google Drive API and Google Docs API
3. Create OAuth 2.0 Client ID (Desktop app type)
4. Download and save as `credentials.json` in the project root

## Running the Tool

Always activate the venv first:

```bash
cd ~/Projects/SmartGoogleDocsAnalyzer
source .venv/bin/activate
```

### Command Format

```bash
python -m smart_docs_analyzer --user <email> [options]
```

### Options

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `--user` | `-u` | Google account email to analyze (required) | — |
| `--days` | `-d` | Number of days to look back | 30 |
| `--start-date` | `-s` | Start date (YYYY-MM-DD), overrides --days | — |
| `--end-date` | `-e` | End date (YYYY-MM-DD) | today |
| `--credentials` | `-c` | Path to OAuth credentials.json | `./credentials.json` |
| `--export` | `-x` | Export report to markdown file at this path | — |
| `--max-files` | `-m` | Maximum files to analyze | 200 |

### Examples

```bash
# Analyze last 30 days (default)
python -m smart_docs_analyzer --user alice@company.com

# Analyze last 90 days with markdown export
python -m smart_docs_analyzer --user alice@company.com --days 90 --export report.md

# Specific date range
python -m smart_docs_analyzer --user alice@company.com \
  --start-date 2025-01-01 --end-date 2025-03-31
```

### First Run

On first run, a browser window opens for Google OAuth authorization. Grant read-only access. The token is cached in `token.json` for subsequent runs.

## Workflow

1. Confirm the target **email address** and **time frame** with the user
2. Check if `credentials.json` exists — if not, guide the user through setup
3. Ensure the venv exists and dependencies are installed
4. Run the command with the appropriate flags
5. If `--export` is used, read the generated markdown file and present a summary
6. Interpret the results for the user, highlighting strengths and areas for improvement

## What Gets Analyzed

| Category | Metrics |
|----------|---------|
| **Documents Created** | Count, types (Docs/Sheets/Slides), sharing status, creation timeline |
| **Editing Activity** | Revision count, files edited, edits/day, revision sizes, top edited files, weekday distribution |
| **Comments & Discussions** | Comments made, replies, avg comment length, resolution rate, comment depth distribution |
| **Document Reviews** | Documents reviewed (others' docs), review threads, suggestion comments |
| **Quality Scores** | Edit quality (1-10), comment quality (1-10), collaboration breadth (1-10), document quality (1-10), overall (1-10) |
| **Activity Timeline** | Weekly breakdown of creations, edits, and comments |
| **Document Structure** | Headings, paragraphs, tables, images, character count per document |

## Interpreting the Report

### Quality Score Dimensions

| Dimension | What It Measures | High Score Signals |
|-----------|------------------|--------------------|
| **Edit Quality** | Revision volume, consistency, file diversity, frequency | Regular edits across many files |
| **Comment Quality** | Comment depth, substantiveness, resolution rate, engagement | Detailed comments that get resolved |
| **Collaboration Breadth** | Role diversity (creator/editor/commenter/reviewer), footprint | Active in all roles across many docs |
| **Document Quality** | Structure (headings, tables, images), content depth | Well-organized, rich documents |

### Common Patterns to Flag

- **High creation, low sharing** — user creates docs but doesn't collaborate
- **Many short comments** — comments may be superficial (e.g. "ok", "+1")
- **Low review activity** — not reviewing others' documents
- **Sporadic editing** — work concentrated in bursts rather than steady flow
- **No document structure** — docs lack headings, tables, or organization
- **High resolution rate** — comments lead to actionable changes (positive signal)

## Important Notes

- The authenticated user must have access to the target user's shared documents to analyze their work
- For self-analysis, all owned documents are accessible
- Google Workspace files only (Docs, Sheets, Slides, Forms) — not uploaded PDFs/Word docs
- Rate limiting is handled automatically with exponential backoff
- Large drives may take several minutes to analyze; `--max-files` controls the scope

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `credentials.json` not found | Download OAuth2 credentials from Google Cloud Console |
| Authentication fails | Delete `token.json` and re-authenticate |
| Zero files found | Verify the email address is correct; check the authenticated user has access |
| Rate limit errors | Reduce `--max-files` or wait and retry |
| Permission denied on revisions | Some files restrict revision access; these are skipped automatically |
