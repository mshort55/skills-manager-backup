# UXD Research Insights — Setup Guide

**UXD Research Insights** (formerly known as **Archie**) retrieves findings from past UX research reports via the [User Research and User Engagements spreadsheet](https://docs.google.com/spreadsheets/d/1gdiYnzLB6knn_JS6RFbAgdwJa5r6NL0tH9IhJwcMqPQ/edit?gid=603259644#gid=603259644) using the **Google Workspace MCP server**.

**Do not use the Google Workspace CLI (`gws`)** for this skill. For least privilege, use the [Workspace read-only profile](https://gitlab.cee.redhat.com/uxd/internal-ai-helpers/-/blob/main/docs/mcps/GOOGLE_WORKSPACE.md#workspace-read-only-profile) in the shared MCP setup guide.

---

## Install the skill

**UXD Research Insights** is an internal skill hosted on GitLab CEE (VPN required).

### Claude Code

```bash
# Add the internal marketplace (one time, requires VPN)
claude plugins marketplace add https://gitlab.cee.redhat.com/uxd/internal-ai-helpers.git

# Install the internal UXD plugin
claude plugins install uxd-research@uxd-internal-ai-helpers
```

### Codex and Cursor

For Codex and Cursor installation paths, use the [repository installation guide](../../../../README.md#installation).

---

## First-time setup checklist

1. Install the skill using the instructions above.
2. For least privilege, use the [Workspace read-only profile](https://gitlab.cee.redhat.com/uxd/internal-ai-helpers/-/blob/main/docs/mcps/GOOGLE_WORKSPACE.md#workspace-read-only-profile).
3. Confirm your Google account can view the [User Research and User Engagements spreadsheet](https://docs.google.com/spreadsheets/d/1gdiYnzLB6knn_JS6RFbAgdwJa5r6NL0tH9IhJwcMqPQ/edit?gid=603259644#gid=603259644).
4. Open any project in your AI tool with **Agent** mode enabled.
5. Launch Archie by asking a research question, such as "What do we know about AI engineers from our UX research reports?"

---

## Recommended model

Use **Agent** mode (not read-only or ask-only) so the agent can call Google Workspace MCP tools.

| Choice | Guidance |
|--------|----------|
| **Default** | Latest **Claude Sonnet** — best balance of tool reliability, instruction following (citations, tracing, no synthesis), and speed for routine UXR queries. |
| **Optional upgrade** | Latest **Claude Opus** — use for broad multi-report questions or if Sonnet skipped MCP calls, missed Doc tabs, or produced weak citations. |
| **Avoid** | **Claude Haiku** — more likely to skip retrieval steps or hallucinate quotes; **Ask-only chat** — will not read the spreadsheet catalog. |

---

## Upgrading from older versions

Current UXD Research Insights uses the **Google Workspace MCP** and the engagements spreadsheet. Older setups used a Drive Context Folder catalog and/or the `gws` CLI.

| Older setups | Current |
|--------------|---------|
| Drive Context Folder (manual sync) | Reads the **engagements spreadsheet** directly |
| Google Workspace CLI (`gws`) | **Google Workspace MCP read-only profile** |
| Optional Dataverse MCP for team roster | Team roster from **UXR_TEAM.md** only |

To upgrade:

1. Update or reinstall the skill using the relevant method under [Install the skill](#install-the-skill).
2. For least privilege, use the shared [Workspace read-only profile](https://gitlab.cee.redhat.com/uxd/internal-ai-helpers/-/blob/main/docs/mcps/GOOGLE_WORKSPACE.md#workspace-read-only-profile).
3. Remove `gws` or Dataverse MCP configuration if you no longer need it for other workflows.
4. Confirm the skill uses Google Workspace MCP tools for research retrieval and includes `references/SPREADSHEET.md`.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Skill not found | Repeat the relevant installation method above, then reload your AI client. |
| MCP setup, authentication, or tool error | Check the [Workspace MCP documentation](https://workspacemcp.com/docs) for current setup and tool guidance. |
| Permission denied on the spreadsheet | Confirm your Google account has view access to the engagements spreadsheet. |
| Agent does not call MCP tools | Use Agent mode and confirm the `google-workspace` MCP server is enabled. Do not substitute the `gws` CLI. |
| Confluence page will not load | Sign in to Red Hat Atlassian and use VPN if required by your network. |

---

## Per-machine portability

Each teammate must install the skill, configure and authenticate Google Workspace MCP on every machine they use. The read-only profile is recommended for least privilege. OAuth credentials and tokens remain in local configuration, not in this repository.
