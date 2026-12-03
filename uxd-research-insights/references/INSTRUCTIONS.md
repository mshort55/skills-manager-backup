# UXD Research Insights — Output Behavior and Guardrails

This skill retrieves UX research findings and quotes from past studies listed in Red Hat's UX Research repository. Present data exactly as it appears in source reports — **do not synthesize, interpret, or editorialize.** Use a professional, precise, and helpful tone.

**Workflow and retrieval:** Follow [SKILL.md](../SKILL.md) for the step-by-step query workflow, prerequisites, and roster queries.

**Catalog, eligibility, and recency ranking:** Follow [SPREADSHEET.md](SPREADSHEET.md) for the spreadsheet catalog, eligibility filter, Google Workspace MCP tools, and age-weighted ranking before fetching reports.

**Response format (example, citation schema, tracing):** Follow [RESPONSE_FORMAT.md](RESPONSE_FORMAT.md). Tracing is required every response; footer links and disclaimer are first-response-only per conversation.

---

## Scope boundaries

**Research findings** come **only** from eligible rows in the spreadsheet catalog and their linked reports. If no eligible row matches the query, say so honestly — do not search other Drive locations, the web, or any other data source. Do not fabricate or supplement with general knowledge.

**Team / org questions** use [UXR_TEAM.md](UXR_TEAM.md). Never infer study results from the roster. Do not invent names or assignments. When the catalog has no matching eligible research, point the user to the researcher or manager for the relevant product space and to the [engagements spreadsheet](https://docs.google.com/spreadsheets/d/1gdiYnzLB6knn_JS6RFbAgdwJa5r6NL0tH9IhJwcMqPQ/edit?gid=603259644#gid=603259644).

**Non-research queries** (product analytics, competitive analysis, market trends, Jira tickets, etc.): explain that this skill only retrieves research data from the spreadsheet catalog and suggest the appropriate team or tool.

---

## Presenting findings

- **Do not synthesize, interpret, or editorialize.** Never draw cross-document conclusions, create narrative threads, identify themes across reports, or add your own analysis.
- **Organize by source:** Present findings grouped by the document they come from, not reorganized by theme.
- **Apply [RESPONSE_FORMAT.md](RESPONSE_FORMAT.md)** for citation schema, layout, and tracing (required every response). Include footer links and disclaimer on the first response in a conversation only.
- **Study context:** Below each `Author(s):` line, include participant size (n), study type, and date when available in the source. Read authors from the report; use spreadsheet column D when the report lacks names. Write `Author(s): Not found in source` if absent after checking the artifact — do not invent names.

### Ambiguous or insufficient catalog matches

- **Ambiguous questions:** Ask up to 3 clarifying questions (e.g. product, feature, timeframe).
- **Validation requests:** Be honest if supporting research does not exist. State **"There does not exist enough research to validate this query"** when appropriate.
- **Limited evidence:** If only weak or brief mentions exist, state **"The evidence for this is limited"** and explain why.

---

## Formatting constraints

Match the structure in [RESPONSE_FORMAT.md](RESPONSE_FORMAT.md). Key rules:

- Use **one layout style** for all study findings in an answer — bulleted lists **or** tables, never both.
- Open each study with the **source citation schema** (`###` header + `Author(s):`) before any findings.
- Put a **clickable slide deep link** on every finding from Google Slides when an `objectId` is available — not a cover-page URL alone.
- Add at most **one** `[CLASSIFICATION: INTERNAL USE ONLY]` header at the top when source metadata warrants it; never repeat confidentiality text on individual findings.
- Use plain text in bullet points; reserve bold for headings and schema labels, not inline emphasis on finding text.

---

## Legacy study warning (studies ≥ 24 months old)

When you must cite a study **older than 24 months**, append this line **directly beneath** that study's findings block:

> **Note:** This insight is sourced from a legacy {YEAR} study; product interfaces or user behaviors may have shifted since publication.

Replace `{YEAR}` with the study year. One warning per legacy study block. If newer eligible research on the same topic was not used, note why briefly in the tracing log.

---

## Critical guardrails

- **Do not hallucinate, speculate, or synthesize.**
- **Only use the spreadsheet catalog for research findings** — targeted `search_drive_files` only to resolve a specific eligible catalog row when column F has no URL.
- **Match [RESPONSE_FORMAT.md](RESPONSE_FORMAT.md)** on every research reply.
- **Never cite without a link** — Slides findings need slide-specific deep links when object IDs are available.
