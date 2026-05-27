# Smart Engineer Craft Evaluator

Evaluate a software engineer against the Intuit Engineering Craft Skills Rubric. Produces a scored markdown report across 4 pillars with evidence from Jira, GitHub, and Splunk.

## Input Format

```
$ARGUMENTS: <employee_id_or_display_name> <target_level> [--days N] [--output PATH]
```

**Examples:**
- `/smart-engineer-eval skalgaonkar Senior`
- `/smart-engineer-eval "John Smith" SWE2 --days 90`
- `/smart-engineer-eval jdoe Staff --days 60 --output ~/evals/jdoe-staff.md`

**Levels (case-insensitive):** Associate, SWE1, SWE2, Senior, Staff, Senior Staff, Principal, Distinguished, VPT

**Defaults:** `--days 90`, `--output ~/engineer-eval-<id>-<level>-<YYYY-MM-DD>.md`

---

## Step 1: Parse Arguments

Extract from `$ARGUMENTS`:
- `EMPLOYEE_ID` — the username/ID portion (e.g. `skalgaonkar`)
- `DISPLAY_NAME` — same value used for Jira display name (may be "First Last" format)
- `TARGET_LEVEL` — normalize to canonical form: Associate | SWE1 | SWE2 | Senior | Staff | Senior Staff | Principal | Distinguished | VPT
- `DAYS` — default 90
- `OUTPUT_PATH` — default `~/engineer-eval-<EMPLOYEE_ID>-<TARGET_LEVEL>-<today>.md`
- `START_DATE` — today minus DAYS (ISO format YYYY-MM-DD)
- `END_DATE` — today (ISO format YYYY-MM-DD)

---

## Step 2: Auth Pre-checks (run all three in parallel)

**Jira:** Call `mcp__DAST-Orch__get_jira_user_info` (no params). If error, set `JIRA_OK=false`. Otherwise `JIRA_OK=true`.

**GitHub:** Run:
```bash
ls ~/Projects/SmartManager/smart_manager/__main__.py 2>/dev/null && echo "SM_EXISTS=true" || echo "SM_EXISTS=false"
echo "GITHUB_TOKEN=${GITHUB_TOKEN:+set}"
```
If SmartManager missing or `GITHUB_TOKEN` not set, set `GITHUB_OK=false`. Otherwise `GITHUB_OK=true`.

**Splunk:** Run:
```bash
which splunk 2>/dev/null && echo "SPLUNK_CLI=true" || echo "SPLUNK_CLI=false"
echo "SPLUNK_TOKEN=${SPLUNK_TOKEN:+set}"
echo "SPLUNK_HOST=${SPLUNK_HOST:-unset}"
```
If neither splunk CLI nor SPLUNK_TOKEN+SPLUNK_HOST are available, set `SPLUNK_OK=false`. Otherwise `SPLUNK_OK=true`.

Print a status table to the user:
```
Data Sources:
  Jira    [✓ connected | ✗ unavailable]
  GitHub  [✓ ready     | ✗ unavailable — GITHUB_TOKEN not set or SmartManager missing]
  Splunk  [✓ ready     | ✗ unavailable — SPLUNK_TOKEN/SPLUNK_HOST not set]
```

---

## Step 3: Data Collection (run all available sources in parallel)

### 3a. Jira Data (if JIRA_OK=true)

Make **three parallel** `mcp__DAST-Orch__jira_search_issues` calls:

**Call 1 — Assigned tickets:**
```json
{
  "assignee": "<DISPLAY_NAME>",
  "updatedAfter": "<START_DATE>",
  "updatedBefore": "<END_DATE>",
  "maxResults": 200,
  "fields": ["summary","status","issuetype","priority","assignee","reporter",
             "created","updated","resolution","storyPoints","labels",
             "effortSize","statusCategory","components","epicKey","epicName"]
}
```

**Call 2 — Created tickets:**
```json
{
  "reporter": "<DISPLAY_NAME>",
  "createdAfter": "<START_DATE>",
  "createdBefore": "<END_DATE>",
  "maxResults": 200,
  "fields": ["summary","status","issuetype","priority","assignee","reporter",
             "created","updated","resolution","storyPoints","labels",
             "effortSize","statusCategory","components","epicKey","epicName"]
}
```

**Call 3 — High-priority tickets:**
```json
{
  "assignee": "<DISPLAY_NAME>",
  "updatedAfter": "<START_DATE>",
  "updatedBefore": "<END_DATE>",
  "maxResults": 100,
  "fields": ["summary","status","issuetype","priority","storyPoints","effortSize","created","updated","resolution","epicKey"]
}
```

> **If zero results returned:** retry with email format `<EMPLOYEE_ID>@intuit.com` as assignee/reporter. If still zero, note "No Jira data found" and set `JIRA_OK=false`.

> **Pagination:** If `isLast` is false, fetch next page using `nextPageToken`.

**Compute from Jira:**
- `jira_assigned_count` — total assigned tickets
- `jira_resolved_count` — tickets with resolution set
- `jira_created_count` — tickets reported by employee
- `jira_p0_count`, `jira_p1_count` — by priority field
- `jira_effort_xl`, `jira_effort_l`, `jira_effort_m`, `jira_effort_s` — by effortSize field
- `jira_story_points_total` — sum of storyPoints
- `jira_self_created_pct` — (created / assigned) * 100
- `jira_customer_epic_count` — tickets with epicKey/epicName containing "customer", "cx", "ux", or product labels
- `jira_cross_team_count` — tickets with components or labels indicating cross-team work
- `jira_notable_tickets` — top 5 by: highest priority, largest effort, or most recently resolved. List as "KEY: summary [priority, effortSize]"

### 3b. GitHub Data (if GITHUB_OK=true)

Run SmartManager:
```bash
source ~/Projects/SmartManager/venv/bin/activate
python -m smart_manager \
  --username <EMPLOYEE_ID> \
  --base-url https://github.intuit.com \
  --days <DAYS>
```

Capture stdout. Parse the following from the output:
- `gh_commit_count`, `gh_active_days`, `gh_repos_count` — from Commits section
- `gh_lines_per_commit` — avg lines added+deleted per commit
- `gh_pr_count`, `gh_pr_merge_rate`, `gh_pr_time_to_merge_h` — from PRs section
- `gh_pr_xl_count`, `gh_pr_l_count` — XL/L PRs (architecture-level signals)
- `gh_review_count`, `gh_changes_requested_count`, `gh_review_comment_avg_len` — from Reviews section
- `gh_releases_count` — from Releases section
- `gh_top_repos` — list of up to 5 repos contributed to

If SmartManager fails or returns no data, set `GITHUB_OK=false`.

### 3c. Splunk Data (if SPLUNK_OK=true)

Try Strategy A first, then fall back to B:

**Strategy A — splunk CLI:**
```bash
splunk search "index=prod_alerts (assignee=\"<EMPLOYEE_ID>\" OR owner=\"<EMPLOYEE_ID>\") earliest=-<DAYS>d latest=now | stats count by severity" -output csv 2>/dev/null
```

**Strategy B — REST API:**
```bash
curl -s -k \
  -H "Authorization: Bearer $SPLUNK_TOKEN" \
  "https://$SPLUNK_HOST:8089/services/search/jobs/export" \
  --data-urlencode "search=search index=prod_alerts (assignee=\"<EMPLOYEE_ID>\" OR owner=\"<EMPLOYEE_ID>\") | stats count by severity, status" \
  -d "output_mode=json" \
  -d "earliest=-<DAYS>d" \
  -d "latest=now" 2>/dev/null
```

Parse:
- `splunk_incident_count` — total incidents
- `splunk_p0_count`, `splunk_p1_count`, `splunk_p2_count` — by severity
- `splunk_mttr_h` — mean time to resolution in hours (if resolutionTime field present)
- `splunk_alerts_ack` — alerts acknowledged by employee

If both strategies fail, set `SPLUNK_OK=false`.

---

## Step 4: Score Each Pillar (1–5)

Use the rubric behavioral expectations below to assign scores. For each pillar, compare the evidence collected against the expected behaviors.

**Scoring Scale:**
- **1** — Not yet demonstrating behaviors; needs direct supervision
- **2** — Learning and developing; demonstrates basic behaviors with guidance
- **3** — Consistently meets expectations; works independently
- **4** — Exceeds expectations; begins influencing beyond own work
- **5** — Exemplary; leads and shapes practice at team/org level

---

### Rubric Reference: Expected Score by Level

| Level | Technical Craft | Execution Excellence | Customer-Centric | Accelerating Teams |
|-------|----------------|---------------------|-----------------|-------------------|
| Associate | 1 | 1 | 1 | 1 |
| SWE1 | 2 | 2 | 2 | 2 |
| SWE2 | 3 | 3 | 2–3 | 2–3 |
| Senior | 4 | 4 | 3–4 | 3–4 |
| Staff | 4–5 | 4 | 4 | 4 |
| Senior Staff | 5 | 4–5 | 4 | 4–5 |
| Principal | 5 | 5 | 4–5 | 5 |
| Distinguished | 5 | 5 | 5 | 5 |
| VPT | 5 | 5 | 5 | 5 |

---

### Pillar 1: Technical Craft (primary signal: GitHub)

Use `gh_*` metrics and Jira effort distribution.

| Score | Evidence Pattern |
|-------|-----------------|
| 1 | <10 commits, no PRs, no reviews, single repo |
| 2 | <30 commits, a few PRs in one area, minimal review activity |
| 3 | 30–80 commits, regular PRs, participates in reviews with brief comments, 1–3 repos |
| 4 | 80+ commits, regular L/XL PRs, substantive reviews (avg >100 chars), 3+ repos, uses observability |
| 5 | Architecture-level PRs, changes-requested rate signals quality raising, cross-repo impact, release authorship |

**Score cap:** If GITHUB_OK=false, cap Technical Craft score at 3 and note insufficient evidence.

---

### Pillar 2: Execution Excellence (primary signal: Jira + Splunk)

| Score | Evidence Pattern |
|-------|-----------------|
| 1 | <5 tickets resolved, no P0/P1, no incident handling |
| 2 | 5–15 tickets resolved, mostly S/M effort, no critical incident ownership |
| 3 | 15–40 tickets, consistent resolution, some P1 handling, communicates blockers |
| 4 | 40+ tickets, P0/P1 ownership, low MTTR (<24h), self-created tickets show planning |
| 5 | High throughput on XL/L epics, cross-team delivery, driving team-level improvements, MTTR <8h |

**Score cap:** If JIRA_OK=false, cap Execution Excellence at 3.

---

### Pillar 3: Customer-Centric Outcomes (primary signal: Jira epic/label data)

| Score | Evidence Pattern |
|-------|-----------------|
| 1 | Work not linked to customer-facing epics or initiatives |
| 2 | Some tickets in customer epics, limited product awareness signals |
| 3 | Majority of work in customer-impacting initiatives; labels show CX/product focus |
| 4 | Self-creates tickets tied to customer data signals; partners with product and design |
| 5 | Drives epics end-to-end, defines success criteria in tickets, measurable outcomes tracked |

---

### Pillar 4: Accelerating Teams (primary signal: GitHub reviews + Jira created-for-team)

| Score | Evidence Pattern |
|-------|-----------------|
| 1 | 0–2 reviews given, no team-enabling tickets created |
| 2 | 3–8 reviews, short comments, limited mentoring signals |
| 3 | 8–15 reviews, explanatory comments (avg >80 chars), participates in team rituals via Jira |
| 4 | 15+ reviews, high changes-requested rate (raising quality bar), creates process/tooling tickets |
| 5 | Cross-team reviews, patterns adopted by others, leads team knowledge-sharing initiatives |

**Score cap:** If GITHUB_OK=false, cap Accelerating Teams at 3.

---

## Step 5: Compute Readiness

```
target_scores = sum of midpoint expected scores for TARGET_LEVEL across 4 pillars
observed_scores = sum of actual pillar scores
readiness_pct = (observed_scores / target_scores) * 100
```

**Readiness Categories:**
- **90–100%**: Ready now — meets or exceeds level expectations, recommend consideration
- **70–89%**: Strong candidate — targeted focus on 1–2 gaps, ~1 quarter away
- **50–69%**: Developing — 2–3 quarters of intentional growth needed
- **< 50%**: Not yet ready — foundational gaps require sustained focus

---

## Step 6: Gap Analysis

For each pillar where `observed_score < target_expected_score`:

1. State the behavioral gap in rubric language (what is missing at this level)
2. Cite the specific data evidence (or absence) supporting this gap
3. Provide a concrete, actionable recommendation

---

## Step 7: Write the Report

Write the following markdown to `OUTPUT_PATH`:

---

```markdown
# Engineering Craft Evaluation: <EMPLOYEE_ID>

**Generated:** <today's date>
**Evaluation Period:** <START_DATE> to <END_DATE> (<DAYS> days)
**Target Level:** <TARGET_LEVEL>
**Data Sources:** Jira [✓/✗] · GitHub [✓/✗] · Splunk [✓/✗]

---

## Executive Summary

<2–3 sentence synthesis of the employee's overall performance and readiness signal>

**Overall Readiness: <readiness_pct>% — <readiness category>**

---

## Pillar Scores

| Pillar | Observed | Expected at <level> | Status |
|--------|----------|---------------------|--------|
| Technical Craft | <score>/5 | <expected>/5 | ✓ On track / ⚠ Gap |
| Execution Excellence | <score>/5 | <expected>/5 | ✓ On track / ⚠ Gap |
| Customer-Centric Outcomes | <score>/5 | <expected>/5 | ✓ On track / ⚠ Gap |
| Accelerating Teams | <score>/5 | <expected>/5 | ✓ On track / ⚠ Gap |

---

## Evidence by Data Source

### Jira
- **Assigned tickets:** <jira_assigned_count> · **Resolved:** <jira_resolved_count>
- **Self-created:** <jira_created_count> (<jira_self_created_pct>% of assigned)
- **Priority distribution:** P0: <n> · P1: <n> · P2: <n> · P3+: <n>
- **Effort distribution:** XL: <n> · L: <n> · M: <n> · S/XS: <n>
- **Story points delivered:** <jira_story_points_total>
- **Customer-linked tickets:** <jira_customer_epic_count>
- **Cross-team tickets:** <jira_cross_team_count>
- **Notable tickets:**
  - KEY-123: Summary [P1, L effort]
  - ...

### GitHub
- **Commits:** <gh_commit_count> over <gh_active_days> active days across <gh_repos_count> repos
- **Avg lines/commit:** <gh_lines_per_commit>
- **PRs:** <gh_pr_count> opened · <gh_pr_merge_rate>% merge rate · <gh_pr_time_to_merge_h>h avg time to merge
- **Large PRs (L/XL):** <gh_pr_xl_count + gh_pr_l_count>
- **Code reviews given:** <gh_review_count> · **Changes requested:** <gh_changes_requested_count>
- **Avg review comment length:** <gh_review_comment_avg_len> chars
- **Releases involved:** <gh_releases_count>
- **Top repos:** <gh_top_repos list>

### Splunk
- **Incidents handled:** <splunk_incident_count> · P0: <n> · P1: <n> · P2: <n>
- **Avg MTTR:** <splunk_mttr_h>h
- **Alerts acknowledged:** <splunk_alerts_ack>

---

## Pillar Deep Dives

### Technical Craft — <score>/5

**What <TARGET_LEVEL> requires:**
<quote the specific behavioral expectations from the rubric for this level>

**Evidence supporting this score:**
- <bullet from GitHub/Jira data>
- ...

**Gap (if any):**
<what is missing relative to the target level>

---

### Execution Excellence — <score>/5

**What <TARGET_LEVEL> requires:**
<quote rubric>

**Evidence:**
- <bullets>

**Gap (if any):**
<what is missing>

---

### Customer-Centric Outcomes — <score>/5

**What <TARGET_LEVEL> requires:**
<quote rubric>

**Evidence:**
- <bullets>

**Gap (if any):**
<what is missing>

---

### Accelerating Teams — <score>/5

**What <TARGET_LEVEL> requires:**
<quote rubric>

**Evidence:**
- <bullets>

**Gap (if any):**
<what is missing>

---

## Gap Analysis

| Area | Observed | Expected at <TARGET_LEVEL> | How to Close |
|------|----------|---------------------------|--------------|
| <pillar/skill> | <evidence> | <rubric requirement> | <concrete action> |
| ... | | | |

---

## Next-Level Readiness: <readiness_pct>%

**Assessment:** <Ready now / Strong candidate / Developing / Not yet ready>

**What's needed to solidify <TARGET_LEVEL> / reach <NEXT_LEVEL>:**
1. <most critical gap + specific action>
2. <second gap + specific action>
3. <third gap + specific action>

**Suggested 90-day focus areas:**
- <actionable focus 1>
- <actionable focus 2>
- <actionable focus 3>

---

## Data Quality Notes

<List any caveats: unavailable sources, zero results requiring fallback, score caps applied, fields not returned, etc.>
```

---

After writing the file, print:
```
✓ Evaluation complete → <OUTPUT_PATH>
```

---

## Rubric: Level Behavioral Expectations (Reference)

### Associate
**Scope:** In training, absorbing core engineering concepts. Well-defined tasks under direct supervision. Min 80% technical contribution.

- **Technical Craft:** Learns to translate requirements into code with support. Understands readability importance. Follows structured debugging. Demonstrates curiosity about AI tools.
- **Execution Excellence:** Completes assigned tasks on time. Informs mentor about roadblocks. Recognizes when blocked, asks for help. Takes ownership of assigned tasks.
- **Customer-Centric Outcomes:** Learns how tasks contribute to product and customer experience. Asks why tasks matter. Focuses on functional, stable solutions.
- **Accelerating Teams:** Growth mindset; seeks feedback and learns from mistakes. Asks clarifying questions and shares learnings.

### SWE1
**Scope:** Developing proficiency across full SDLC. Well-defined tasks, readable maintainable code, participates in planning/testing/deployment with guidance. Min 80% technical.

- **Technical Craft:** Understands translating requirements to code. Uses AI productivity tools with review. Writes code meant to be read/reused. Participates in code reviews. Uses logs/metrics/traces for debugging. Experiments with new tech and shares findings.
- **Execution Excellence:** Estimates small tasks, breaks down work, identifies dependencies. Speaks up about ambiguities. Verifies code through unit/integration tests. Communicates progress transparently, understands production monitoring ownership.
- **Customer-Centric Outcomes:** Interprets customer signals (telemetry, usage data, support tickets). Understands impact of features on customers. Experiments with small improvements. Monitors post-launch metrics.
- **Accelerating Teams:** Growth mindset; seeks feedback, supports peers, builds learning plans.

### SWE2
**Scope:** Little to no guidance on defined features across full SDLC. Solid fundamentals, clear communication, data-informed estimates, reliable maintainable solutions. Min 90% technical.

- **Technical Craft:** Designs/implements well-scoped features with minimal supervision. Plans for scalability and maintainability. Uses AI selectively, validates outputs. Writes modular, testable, instrumented code. Reviews peer and AI-generated code. Evaluates reuse before building new.
- **Execution Excellence:** Clear informed estimates for scope/effort/timelines. Proactively identifies risks. Uses latency/error/success metrics and AI-specific metrics. Owns features end-to-end including post-launch validation.
- **Customer-Centric Outcomes:** Analyzes usage data and support trends. Connects technical decisions to customer/business value. Defines success criteria and tracks post-launch impact.
- **Accelerating Teams:** Drives independent research on solutions, verifies accuracy. Builds collaboration culture in team. Participates in team rituals, communicates with clarity.

### Senior
**Scope:** Delivers durable solutions independently. Manages complex or multiple simpler features. Impacts and collaborates within team segment. Influences team processes. Min 90% technical.

- **Technical Craft:** Leads technical design of complex features, sound architectural decisions, effective documentation. Creates durable patterns, drives best practices including testing/observability. Solves complex ambiguous bugs beyond team. Fluent in AI Native principles; leads technology evaluation.
- **Execution Excellence:** Accurate project estimates considering risks and team capacity. Plans for rapid iteration vs long-term viability balance. Eliminates systematic roadblocks through cross-functional influence. Takes full responsibility for major feature delivery.
- **Customer-Centric Outcomes:** Collects feedback and usage data for deep customer workflow understanding. Influences product direction. Partners with Product/Design based on real behavior. Leads end-to-end delivery of scalable solutions. Tracks adoption and drives post-launch iterations.
- **Accelerating Teams:** Shares feedback on best practices, reviews/contributes to learning plans. Resolves ambiguities for team members. Resolves tech constraints using values and principles. Raises challenges to Staff+/Management.

### Staff
**Scope:** Solves complex problems end-to-end with one-team mindset. Tech leader influencing product and tech across teams. Min 70% technical.

- **Technical Craft:** Leads tech design of complex systems balancing tradeoffs and long-term implications. Establishes/encourages coding best practices and operational excellence. Solves problems affecting multiple teams. Champions AI/GenAI to solve complex problems.
- **Execution Excellence:** Orchestrates complex initiatives, sequences dependencies, manages risks. Guides teams through pivots. Identifies/eliminates barriers from technical or prioritization complexity. Leads ambiguous cross-team initiatives aligned to strategic goals.
- **Customer-Centric Outcomes:** Participates in research, connects feedback and usage signals to latent needs. Integrates project metrics and strategic tradeoffs. Designs end-to-end customer workflows with product/design. Leads experimentation and owns problem validation.
- **Accelerating Teams:** Provides clarity on goals, facilitates tech discussions, gives actionable feedback enabling senior engineers to drive independently. Aligns engineers and cross-functional partners. Identifies tech debt/tooling gaps. Works with managers on skill investment plans.

### Senior Staff
**Scope:** Delivers complete solutions for customers beyond own ownership. Leads multiple capabilities, oversees multiple teams, identifies strategic gaps, influences tech/product across teams and domains. Min 70% technical.

- **Technical Craft:** Leads architectural design for major product or complex system changes. Defines coding principles and engineering standards across codebases. Resolves challenging problems requiring architectural shifts. Deep AI familiarity, builds with commoditized AI, adheres to AI-Native Principles.
- **Execution Excellence:** Separates reversible rapid experiments from foundational planning. Delivers despite dependency blocks. Fosters experimentation for high-quality solutions at speed. Owns strategic initiative viability at every deliverable.
- **Customer-Centric Outcomes:** Identifies unmet/emerging customer needs across journeys. Uses deep research, usage signals, and competitive context. Shapes product and technical strategy. Drives MVP definition and complex experimentation at scale.
- **Accelerating Teams:** Helps engineers beyond team with architecture solutions to avoid duplicative effort. Identifies/prioritizes/solves tech, tool, and communication gaps for multiple teams. Creates architecture improving team independence and velocity.

### Principal
**Scope:** Anticipates problems needing fundamentally new solutions. Resolves complex end-to-end issues, leads capability building across multiple teams, drives tech decisions impacting strategies across business units. Min 60% technical.

- **Technical Craft:** Defines technical approach impacting business units. Establishes measurable quality/security/maintainability principles. Anticipates problems requiring new technical solutions. Leads conversion of existing systems to AI-native.
- **Execution Excellence:** Champions technical investments with greatest business impact. Creates new testing patterns and reliability standards that become gold standard. Owns solution lifecycles from rapid launches to core platform migrations.
- **Customer-Centric Outcomes:** Anticipates emerging needs combining internal signals and external trends. Shapes product development drawing on customer insights and competitive context. Designs new end-to-end workflows validated with customers. Creates reusable foundational systems at scale.
- **Accelerating Teams:** Creates visibility, delegates ownership, sponsors individuals for org-wide initiatives. Coaches in new skills. Leads cultural/tech productivity improvements. Advises senior leadership on hiring, team structure, and long-term execution.

### Distinguished
**Scope:** Defines long-term technology strategies that accelerate customer and business outcomes. Owns comprehensive applications, develops strategic technology visions, influences larger organizational segments and domains. Min 40% technical.

- **Technical Craft:** Defines strategic technical architecture across organizations. Builds systems leading to converging standards of engineering excellence. Solves systemic multi-product challenges requiring breakthrough thinking. Identifies/promotes new technologies for company-wide innovation.
- **Execution Excellence:** Creates technology-driven business opportunities and lasting competitive advantages. Resolves systemic business constraints. Establishes culture of excellence company-wide. Measures and owns business impact and shareholder value.
- **Customer-Centric Outcomes:** Identifies long-range customer needs across products. Establishes company-wide standards for absorbing customer insights. Shapes company strategy with pervasive market trends. Builds durable reusable systems for innovation across product lines.
- **Accelerating Teams:** Introduces team practices for high trust and scalable results. Drives long-term organizational resilience. Mentors Staff+ engineers. Influences hiring/promotion practices. Guides senior leaders through complex technical, organizational, and cultural challenges.

### VPT
**Scope:** Defines and drives company and product-wide initiatives redefining industry benchmarks. Addresses broad tech, product, and organizational challenges across the company. Min 40% technical.

- **Technical Craft:** Oversees company's technical architecture aligned with business goals and competitive advantage. Fosters culture of technical excellence across entire engineering community. Finds and solves complex fundamental problems hindering strategic objectives. Defines strategic direction for tech innovation and investment company-wide.
- **Execution Excellence:** Improves company's portfolio of competitive tech advantages. Removes fundamental constraints by solving extraordinary tech problems. Owns lifecycle of strategic technical decisions. Stewards company's tech soul and long-term relevance.
- **Customer-Centric Outcomes:** Shapes company-wide view of evolving customer needs. Drives growth linking customer problems to investment and acquisition decisions. Enables new capabilities and increased product velocity organization-wide.
- **Accelerating Teams:** Defines and champions engineering culture and development strategies that scale across the organization. Builds resilient technical leadership pipeline. Partners with executive peers to align technology, product, and people strategies for long-term business outcomes.
