# Smart Slack Analyzer

Analyze an employee's Slack engagement across five dimensions using the Slack MCP (`user-slack`).

## Prerequisites

- The `user-slack` MCP server must be connected and authenticated.
- You need the target employee's name, display name, email, or Slack user ID.

## Workflow

### Step 1: Resolve the User

Use `slack_search_users` to find the target employee's `user_id`.

```
Tool: slack_search_users
Args: { "query": "<name or email>", "response_format": "detailed" }
```

Also fetch their profile:

```
Tool: slack_read_user_profile
Args: { "user_id": "<resolved_id>", "response_format": "detailed" }
```

Record: `user_id`, `real_name`, `title`, `email`, `timezone`.

### Step 2: Collect Messages Sent

Search for all messages the user sent in the analysis window (default: 30 days).
Paginate through all results using the `cursor` field.

```
Tool: slack_search_public_and_private
Args: {
  "query": "from:<@USER_ID> after:YYYY-MM-DD",
  "sort": "timestamp", "sort_dir": "desc",
  "limit": 20, "include_context": false,
  "response_format": "concise"
}
```

From each page, extract:
- **Total message count** (sum across all pages)
- **Channel names** where the user posted (public channels, DMs, group DMs)
- **Message texts** for tone analysis (collect ~25 diverse samples)

Paginate by passing the returned `cursor` value until no more pages.

### Step 3: Collect Thread Activity

Search for the user's thread replies:

```
Tool: slack_search_public_and_private
Args: {
  "query": "from:<@USER_ID> is:thread after:YYYY-MM-DD",
  "sort": "timestamp", "sort_dir": "desc",
  "limit": 20, "include_context": true,
  "response_format": "concise"
}
```

Context helps assess response timeliness — look at timestamps between the prior message and the user's reply.

### Step 4: Collect Mentions by Others

Search for messages where others @-mention the user:

```
Tool: slack_search_public_and_private
Args: {
  "query": "<@USER_ID> -from:<@USER_ID> after:YYYY-MM-DD",
  "sort": "timestamp", "sort_dir": "desc",
  "limit": 20, "include_context": true,
  "response_format": "detailed"  (first page, for full names)
}
```

Paginate to count total mentions. From the results extract:
- **Total mention count**
- **Unique mentioners** and frequency per person
- **Context** of why they were mentioned (escalation, FYI, question, etc.)

### Step 5: Collect Reaction Data

Search for the user's messages that received positive reactions:

```
Tool: slack_search_public_and_private
Args: { "query": "from:<@USER_ID> after:YYYY-MM-DD has::+1:", ... }
```

Repeat for `:heart:`, `:fire:`, `:tada:`, `:eyes:`, `:100:` etc.
Count messages with reactions as a signal of team engagement.

### Step 6: Analyze and Report

Compile findings into a structured report with these six sections:

#### 1. Contributions
| Metric | How to compute |
|--------|---------------|
| Total messages sent | Count from Step 2 pagination |
| Messages / day | Total / window_days |
| Thread replies | Count from Step 3 |
| Channels active in | Unique channel names from Step 2 |
| DM / Group DM conversations | Count unique DM and group DM partners |
| Reactions on messages | Counts from Step 5 |

#### 2. Response Timeliness
Analyze thread context from Step 3:
- Look at timestamp gaps between prior message and user's reply
- Categorize as: fast (<5 min), moderate (5-30 min), slow (>30 min)
- Note patterns: quick acknowledgments, proactive follow-ups, urgency language

#### 3. Tone & Clarity
Analyze the ~25 sample messages collected in Step 2. Score on 1-10:
- **Clarity**: Are messages easy to understand? Action items clear?
- **Professionalism**: Appropriate for workplace?
- **Constructiveness**: Positive, solution-oriented?
- **Warmth & Empathy**: People-focused, supportive?
- **Directness**: Clear expectations, no ambiguity?

Provide:
- Overall tone label (e.g., "Supportive-Directive Leader")
- Tone breakdown percentages (Directive, Supportive, Collaborative, Informational, Casual)
- Strengths and areas for improvement with specific message excerpts

#### 4. Mentions & Tags
From Step 4:
- Total @-mentions and mentions/day
- Unique mentioners count
- Top mentioners table with name, count, and context of why they tag this person

#### 5. Team Valuation
Synthesize signals of how valued the person is:
- **Mention frequency** — high mentions = go-to person
- **Who mentions them** — seniority/role of mentioners
- **Context of mentions** — escalations, FYIs, approvals, brainstorming
- **Reaction sentiment** — ratio of positive reactions
- **Thread engagement** — do others reply to their messages?
- Assign an **Influence Score** (1-10) based on evidence
- Identify **Perceived Role** (e.g., Go-to Expert, Connector, Leader)
- Identify **Collaboration Style** (e.g., Mentoring, Peer-to-peer, Directive)

#### 6. Activity Distribution
Note patterns from message timestamps: active hours, most active days, timezone coverage.

## Output Format

Present the report as a well-formatted message with clear sections, tables, and scores.
If the user requests export, generate a Markdown file with the same structure.

## Tips

- **Parallelize** independent MCP calls (e.g., messages-sent + mentions + reactions in one batch).
- **Paginate fully** for accurate counts — don't stop at the first page.
- The `response_format: "concise"` option reduces token usage for pagination pages after the first.
- Use `include_context: false` when you only need counts, `true` when analyzing response times.
- The logged-in user's ID is available in the MCP tool descriptions.
