# Smart Jira Analyzer

Assess developer performance from Jira ticket data via the DAST-Orch MCP server.

## Prerequisites

- The `user-DAST-Orch` MCP server must be connected (provides `jira_search_issues`)
- The SmartJiraAnalyzer Python project at `~/Projects/SmartJiraAnalyzer` must exist with its venv

## Workflow

### Step 1: Identify the user and time frame

Obtain from the user:
- **Jira display name** (e.g., "German Solis") — the `assignee`/`reporter` filter uses display names
- **Date range** — defaults to the last 6 months if not specified

### Step 2: Fetch data via MCP (three parallel calls)

Use `mcp__user-DAST-Orch__jira_search_issues` tool.

**Valid fields for the `fields` array:**
```
summary, status, issuetype, priority, assignee, reporter, created, updated,
resolution, storyPoints, labels, effortSize, statusCategory, components,
fixVersions, dueDate, description, epicKey, epicName, severity, impact
```

Make three calls **in parallel** with these arguments:

**Assigned (all tickets touched):**
```json
{
  "assignee": "<DISPLAY_NAME>",
  "updatedAfter": "<START_DATE>",
  "updatedBefore": "<END_DATE>",
  "maxResults": 200,
  "fields": ["summary","status","issuetype","priority","assignee","reporter",
             "created","updated","resolution","storyPoints","labels",
             "effortSize","statusCategory"]
}
```

**Created (tickets filed by user):**
```json
{
  "reporter": "<DISPLAY_NAME>",
  "createdAfter": "<START_DATE>",
  "createdBefore": "<END_DATE>",
  "maxResults": 200,
  "fields": ["summary","status","issuetype","priority","assignee","reporter",
             "created","updated","resolution","storyPoints","labels",
             "effortSize","statusCategory"]
}
```

**Resolved (tickets closed by user):**
```json
{
  "assignee": "<DISPLAY_NAME>",
  "resolvedAfter": "<START_DATE>",
  "resolvedBefore": "<END_DATE>",
  "maxResults": 200,
  "fields": ["summary","status","issuetype","priority","assignee","reporter",
             "created","updated","resolution","storyPoints","labels",
             "effortSize","statusCategory"]
}
```

**If zero results are returned**, try variations: full email (`first_last@intuit.com`), username prefix, or broader date range without filters to confirm the user exists.

### Step 3: Adapt MCP data to analyzer format

MCP returns flat ticket objects. The analyzer expects nested `fields` dicts. Transform each ticket:

```python
def adapt_ticket(t: dict) -> dict:
    return {
        "key": t.get("key", ""),
        "fields": {
            "summary": t.get("summary", ""),
            "status": {"name": t.get("status", "Unknown")},
            "issuetype": {"name": t.get("issuetype", "Unknown")},
            "priority": {"name": t.get("priority", "None")},
            "assignee": {"displayName": t.get("assignee", "")},
            "reporter": {"displayName": t.get("reporter", "")},
            "created": t.get("created"),
            "resolutiondate": t.get("updated") if t.get("resolution") else None,
            "resolution": {"name": t.get("resolution")} if t.get("resolution") else None,
            "customfield_10016": t.get("storyPoints"),
            "labels": t.get("labels", []),
        },
    }
```

### Step 4: Run analysis

Write a one-off Python script in the project directory that:
1. Loads the three MCP output files (assigned, created, resolved)
2. Adapts tickets using the transform above
3. Feeds them into `PerformanceAnalyzer().analyze()`
4. Renders with `ReportGenerator().print_report()`

```bash
cd ~/Projects/SmartJiraAnalyzer
source .venv/bin/activate
python run_mcp_analysis.py
```

### Step 5: Interpret and present results

After running the analysis, provide a narrative summary covering:

1. **Throughput** — total tickets created vs resolved; delivery volume rating
2. **Resolution speed** — emphasize the *median* (not average) as the representative metric; explain if the average is skewed by outliers
3. **Complexity** — go beyond the computed score; assess breadth of work across systems, components, and concern areas (UI, backend, ops, config, etc.)
4. **Velocity trend** — note spikes or dips and likely causes (sprint boundaries, releases, holidays)
5. **Ownership signal** — ratio of self-created vs externally-assigned tickets indicates autonomy level
6. **Key highlights** — fastest and slowest tickets, P1/P0 incident handling, cross-team contributions

## Metrics Produced

| Category | Metrics |
|---|---|
| Throughput | Created, resolved, in-progress, total touched |
| Speed | Avg, median, P90, min, max resolution time |
| Complexity | Issue type mix, priority distribution, story-point buckets, composite rating |
| Velocity | Weekly resolved-ticket counts |
| Top tickets | 5 fastest and 5 slowest resolutions |

## Pagination

The `jira_search_issues` tool returns up to `maxResults` tickets. If `isLast` is `false`, pass the returned `nextPageToken` as `nextPageToken` in a follow-up call to get more results.

## Troubleshooting

| Problem | Fix |
|---|---|
| Zero results for a name | Try email format, check spelling, or search without date filters first |
| Invalid field error | Only use fields from the valid list above; do NOT use `resolutiondate`, `customfield_*`, or `story_points` |
| Large output written to file | Read the output file path returned by the MCP call |

## Setup

If the project at `~/Projects/SmartJiraAnalyzer` is missing, create it:

```bash
mkdir -p ~/Projects/SmartJiraAnalyzer/jira_analyzer
cd ~/Projects/SmartJiraAnalyzer
python3 -m venv .venv
source .venv/bin/activate
```

Dependencies (`requirements.txt`):
```
requests>=2.31.0
rich>=13.7.0
python-dateutil>=2.9.0
```

Project structure:
```
SmartJiraAnalyzer/
├── requirements.txt
├── jira_analyzer/
│   ├── __init__.py       # Package init
│   ├── client.py         # Jira REST API v2 client (standalone mode)
│   ├── analyzer.py       # PerformanceAnalyzer + PerformanceReport dataclasses
│   └── report.py         # ReportGenerator (rich console + JSON output)
├── main.py               # CLI entry point
└── run_mcp_analysis.py   # MCP data adapter script
```

Key classes:
- `PerformanceAnalyzer` (analyzer.py) — takes `{"assigned": [...], "created": [...], "resolved": [...]}` and returns `PerformanceReport`
- `ReportGenerator` (report.py) — `print_report()` for console, `to_json()` for export

Each issue dict expected by PerformanceAnalyzer:
```python
{
    "key": "PROJ-123",
    "fields": {
        "summary": "...",
        "status": {"name": "Done"},
        "issuetype": {"name": "Story"},
        "priority": {"name": "P2: Medium"},
        "assignee": {"displayName": "..."},
        "reporter": {"displayName": "..."},
        "created": "2025-01-05T10:00:00+00:00",
        "resolutiondate": "2025-01-08T10:00:00+00:00",
        "resolution": {"name": "Done"},
        "customfield_10016": 3,
        "labels": [],
    }
}
```
