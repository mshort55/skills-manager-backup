# UX Research Engagements Spreadsheet — Source of Truth

The **only catalog** of eligible UX research reports is the [User Research and User Engagements spreadsheet](https://docs.google.com/spreadsheets/d/1gdiYnzLB6knn_JS6RFbAgdwJa5r6NL0tH9IhJwcMqPQ/edit?gid=603259644#gid=603259644). Use the **Google Workspace MCP server** to read this spreadsheet, then fetch linked report artifacts (Slides, Docs, PDFs) by file ID.

**Do not** use the old Context Folder on Drive as a catalog. Reports outside this spreadsheet (or rows that fail the eligibility filter below) are out of scope.

---

## Spreadsheet identifiers

| Field | Value |
|-------|-------|
| **Spreadsheet ID** | `1gdiYnzLB6knn_JS6RFbAgdwJa5r6NL0tH9IhJwcMqPQ` |
| **Sheet name** | `Completed (Formal) Research` |
| **Sheet GID** | `603259644` |
| **Header row** | Row **2** (column titles) |
| **First data row** | Row **3** |

---

## Column map (sheet tab `Completed (Formal) Research`)

| Column | Header | Use in Archie |
|--------|--------|---------------|
| **B** | Product area | Citation product-area tag; keyword search |
| **C** | Study Title | Primary title for citations and keyword search |
| **D** | Owners & Contributors | `Author(s):` line when not in the report body |
| **E** | Goal | Keyword search |
| **F** | Report (Slides or document) | **Required for eligibility.** Report link or title; fetch content from resolved file ID |
| **G** | Method (structured) | Study context (method) |
| **H** | UXR Offering (research type, multi-select) | Study context |
| **I** | # External participants … | Study context (n) |
| **J** | # Internal participants … | Study context (n) |
| **O** | Month Study was completed (research readout complete and ready to share) | **Required for eligibility.** Recency ranking |
| **P** | Year | Recency ranking; citation year |

---

## Eligibility filter (mandatory)

Include a row **only if both** are true:

1. **Report (Slides or document)** (column F) has a non-empty value.
2. **Month Study was completed (research readout complete and ready to share)** (column O) has a non-empty value.

Skip all other rows — even if they have a report link but no completion month, or a completion month but no report.

---

## Google Workspace MCP commands

**Prerequisites:** Google Workspace MCP configured and authenticated. For least privilege, use the [Workspace read-only profile](https://gitlab.cee.redhat.com/uxd/internal-ai-helpers/-/blob/main/docs/mcps/GOOGLE_WORKSPACE.md#workspace-read-only-profile). Pass `user_google_email` on every call.

### 1. Read the catalog

```text
get_drive_file_content
  user_google_email: YOUR_EMAIL@redhat.com
  file_id: 1gdiYnzLB6knn_JS6RFbAgdwJa5r6NL0tH9IhJwcMqPQ
```

Sheets are returned as text/CSV. Prefer dedicated Sheets tools if your MCP install exposes them, and scope to tab **Completed (Formal) Research** (GID `603259644`) when possible.

Parse each data row starting at spreadsheet row **3** (columns B–P):

| Index in range `B:P` | Column |
|----------------------|--------|
| 0 | B — Product area |
| 1 | C — Study Title |
| 2 | D — Owners & Contributors |
| 3 | E — Goal |
| 4 | F — Report (Slides or document) |
| 5 | G — Method |
| 6 | H — UXR Offering |
| 7 | I — External n |
| 8 | J — Internal n |
| 12 | O — Month completed |
| 13 | P — Year |

### 2. Resolve report file IDs

For each eligible row, resolve the Drive file ID from column F (in order):

1. **Full URL** in the cell text (`http…` Drive / Docs / Slides / Sheets link).
2. **Fallback:** `search_drive_files` with a name query for the report title — pick the best title match for **that spreadsheet row only**. Do not browse Drive outside resolving a catalog entry.

Extract file ID from URLs: `/d/{id}/`, `/file/d/{id}/`, or `?id={id}`.

Cells may contain **multiple report lines** (newline-separated). Resolve each line; fetch the **2–4 most relevant** reports total for the query.

### 3. Fetch report content

| File type | MCP tool |
|-----------|----------|
| Native Google Slides | `get_presentation` (`presentation_id`: FILE_ID) |
| Google Docs | `get_doc_content` (`document_id`: FILE_ID) |
| PDF / Office uploads | `get_drive_file_content` (`file_id`: FILE_ID) |

---

## Search and ranking workflow

1. Load eligible catalog rows via step 1 above.
2. Score rows against the user's query using **Study Title**, **Product area**, **Goal**, **Report** text, and **Owners**.
3. **Recency:** Rank by **Year (P) + Month (O)** — treat as study completion date. For current-product questions, prefer studies completed in the **last 12–18 months** (same tiers as INSTRUCTIONS.md: priority ≤18 mo, aging 18–24, legacy ≥24).
4. Select **2–4** best-matching eligible reports; resolve file IDs; fetch content.
5. Present findings **without synthesis** — same rules as INSTRUCTIONS.md / RESPONSE_FORMAT.md.
