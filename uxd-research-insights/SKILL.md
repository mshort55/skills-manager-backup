---
name: uxd-research-insights
description: >-
  Retrieve findings and quotes from past UX research reports via the engagements
  spreadsheet and Google Workspace MCP. Use when asking what we know about a
  persona, topic, or product from UX research, or when searching Slides, Docs, or
  PDF research artifacts. For UXR team roster questions, use UXR_TEAM.md.
  Requires Google Workspace MCP (read-only tools recommended — disable
  write/send/act-on-your-behalf tools after setup).
---

# UXD Research Insights — UX Research Knowledge from Google Workspace

This skill retrieves findings and quotes from past UX research by reading the **[User Research and User Engagements spreadsheet](https://docs.google.com/spreadsheets/d/1gdiYnzLB6knn_JS6RFbAgdwJa5r6NL0tH9IhJwcMqPQ/edit?gid=603259644#gid=603259644)** as the catalog of eligible reports, then fetching linked artifacts (Google Slides, Docs, PDFs) via the **Google Workspace MCP server** and presenting data directly from that content — **without synthesizing, interpreting, or editorializing**.

## When to Use This Skill

Apply this skill when the user:

- Asks what the team knows about a **persona, segment, or topic** based on UX research
- Wants **data, findings, or quotes** from past research reports
- Asks to **search or retrieve** findings from research decks, docs, or PDFs
- References "UX research", "research reports", "Slides", "research docs", or "talking to the data"
- Asks who is on the **UX research team**, which **product space** a researcher covers, or **who manages** whom (see [UXR_TEAM.md](references/UXR_TEAM.md))

## Prerequisites

- **This skill** — Install via the marketplace / [UXD internal AI helpers](https://gitlab.cee.redhat.com/uxd/internal-ai-helpers/-/tree/main/plugins/uxd-research/skills/uxd-research-insights?ref_type=heads), or clone this repo. See [README.md](README.md).
- **Google Workspace MCP server** — Required for research retrieval. Do **not** use the Google Workspace CLI (`gws`) for this skill.
- **Read-only MCP tools (strongly encouraged)** — After the Google Workspace MCP is connected, disable any tools that can **act on your behalf** (send email, create/edit Docs or Slides, update Drive files, manage calendar, etc.). This skill only needs **read** tools. See the [Workspace read-only profile](https://gitlab.cee.redhat.com/uxd/internal-ai-helpers/-/blob/main/docs/mcps/GOOGLE_WORKSPACE.md#workspace-read-only-profile).
- **Agent mode** — This skill calls Google Workspace MCP tools (Drive, Docs, Slides, Sheets). Ensure the `google-workspace` MCP server is enabled and authenticated.
- **Spreadsheet access** — Your Google account must be able to view the [User Research and User Engagements spreadsheet](https://docs.google.com/spreadsheets/d/1gdiYnzLB6knn_JS6RFbAgdwJa5r6NL0tH9IhJwcMqPQ/edit?gid=603259644#gid=603259644).

## Research catalog and retrieval

**Source of truth:** [SPREADSHEET.md](references/SPREADSHEET.md) — column map, eligibility filter, MCP tool usage, file-ID resolution, and recency ranking.

Use the **Google Workspace MCP** in **Agent** mode. Pass `user_google_email` on every call. Authenticate with `start_google_auth` if tools fail with an auth error.

Do **not** use the old Drive Context Folder as a catalog. Do not search Drive for reports outside eligible spreadsheet rows. Do **not** use the `gws` CLI.

## UX research team roster

For team or org questions (reporting lines, product assignments, managers), use [UXR_TEAM.md](references/UXR_TEAM.md).

## How to Fulfill a Request

1. **Clarify the question**  
   Identify the topic, persona, or artifact type (e.g. "AI engineers", "enterprise users", "research from 2024"). If the question is ambiguous, ask clarifying questions (max 3).

2. **Load, filter, and rank the catalog**  
   Follow [SPREADSHEET.md](references/SPREADSHEET.md) — read eligible rows via MCP, score against the query, rank by recency, and select **2–4** reports to fetch.

3. **Retrieve content**  
   Resolve file IDs and fetch report content per SPREADSHEET.md (`get_presentation`, `get_doc_content`, `get_drive_file_content`). Use column D for `Author(s):` when the report body lacks names. Record slide numbers and `objectId` values for Slides citations when available. Read **every** Google Doc tab/section returned.

4. **Present the retrieved data**  
   Quote or paraphrase source content faithfully. If nothing relevant is found among eligible catalog rows, say so and suggest refining the question or scope.

5. **Team or org questions (no spreadsheet search for findings)**  
   Use [UXR_TEAM.md](references/UXR_TEAM.md) — no catalog search required.

6. **Apply output behavior**  
   Follow [INSTRUCTIONS.md](references/INSTRUCTIONS.md) for guardrails and scope boundaries, and [RESPONSE_FORMAT.md](references/RESPONSE_FORMAT.md) for citation schema, formatting, tracing (every response), and footer/disclaimer (first response only).

## Example Queries

- "What do we know about AI engineers from our UX research reports?"
- "Pull findings about enterprise admins from last year's research."
- "Do we have any research on onboarding friction?"
- "Who is on the UX research team for Hybrid Platforms?"
- "Who manages Yahav Manor?"

## Additional Resources

- **Spreadsheet catalog (source of truth):** [SPREADSHEET.md](references/SPREADSHEET.md)
- **UX research team roster:** [UXR_TEAM.md](references/UXR_TEAM.md)
- **Output behavior (guardrails, scope):** [INSTRUCTIONS.md](references/INSTRUCTIONS.md)
- **Response format (example, citations, tracing, footer):** [RESPONSE_FORMAT.md](references/RESPONSE_FORMAT.md)
- **Setup and upgrade (human onboarding):** [README.md](README.md)
- **MCP setup guide:** [Google Workspace MCP setup](https://gitlab.cee.redhat.com/uxd/internal-ai-helpers/-/blob/main/docs/mcps/GOOGLE_WORKSPACE.md)
