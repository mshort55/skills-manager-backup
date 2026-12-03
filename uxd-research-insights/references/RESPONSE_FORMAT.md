# Response format — example and citation schema

Use this file for output structure, citation schema, and formatting when presenting UX research findings.

---

## Example response

**User query:** "What do we know about AI engineers from our UX research?"

```markdown
### [Red Hat AI (RH AI)] AI Engineer Persona Interviews (2025)

Author(s): Yahav Manor, Yingzhao Zhou
Study: interviews, n=12, conducted January 2025
Source: [AI Engineer Persona Interviews](https://docs.google.com/presentation/d/ABC123/edit)

- Participants described their primary workflow as iterating on model training configs and evaluating output quality in InstructLab. ([Slide 6](https://docs.google.com/presentation/d/ABC123/edit#slide=id.g3aabb11b398_0_6))
- "I need to see eval results side-by-side with the prompt I used — switching tabs kills my flow." (participant quote) ([Slide 11](https://docs.google.com/presentation/d/ABC123/edit#slide=id.g3aabb11b398_0_11))
- Most interviewees reported spending 30–60 minutes per iteration cycle on data prep and validation. ([Slide 14](https://docs.google.com/presentation/d/ABC123/edit#slide=id.g3aabb11b398_0_14))

### [Red Hat AI (RH AI)] RHOAI Power User Survey (2023)

Author(s): Marc Jackson
Study: survey, n=48, conducted August 2023
Source: [RHOAI Power User Survey Results](https://docs.google.com/presentation/d/DEF456/edit)

- 62% of respondents identified as ML engineers or AI engineers rather than data scientists. ([Slide 4](https://docs.google.com/presentation/d/DEF456/edit#slide=id.g7ccd22c401_0_4))
- Top reported pain point: unclear documentation for model-serving endpoints (cited by 19 of 48 respondents). ([Slide 9](https://docs.google.com/presentation/d/DEF456/edit#slide=id.g7ccd22c401_0_9))

> **Note:** This insight is sourced from a legacy 2023 study; product interfaces or user behaviors may have shifted since publication.

---

## Tracing

- Query terms: "AI engineers", "InstructLab", "RHOAI", "ML engineer"
- Catalog search matched 8 eligible rows; fetched 2 reports:
  - *AI Engineer Persona Interviews* (2025) — direct persona match, most recent RH AI study on AI engineers
  - *RHOAI Power User Survey* (2023) — included for role-definition data; no newer survey covered engineer vs. data-scientist split
- Keywords in reports: "AI engineer", "ML engineer", "iteration", "eval", "model serving"
- Slides cited: ABC123 slides 6, 11, 14; DEF456 slides 4, 9
```

For Google Docs or PDF sources, use the same schema block and bullet layout; link to the document URL on the `Source:` line and on each finding when slide IDs are unavailable.

---

## Required every response

**Tracing** — Include after the answer body on **every** response (research and roster queries). Log query terms, sources searched, keywords used, findings pulled, slide numbers, and **why** each major source was chosen.

---

## Footer (first response in a conversation only)

Include the feedback link, guidelines link, and limitations disclaimer **once per conversation** — on the **first** skill response only. Omit on follow-up replies in the same thread.

```markdown
**Feedback on UXD Research Insights:** https://forms.gle/zoHWJ1YcMNtkG1fX9
**Guidelines / best practices:** https://docs.google.com/document/d/1lr5gX9UPxwYz03sXitWWGOMI6LVgk4qd-whFdEzjNYQ/edit?tab=t.0

Findings above are presented as-is from source reports and have not been synthesized. This is an AI-assisted retrieval — verify against the cited sources and tracing log. This reply was informed by [N] research artifact(s); other relevant reports may exist that were not retrieved.
```

If the user asks about feedback or guidelines later, you may link to the appropriate URL in the answer body without repeating the full footer block.

---

## Source citation schema

Whenever you present an **insight, finding, or quote**, prefix it with a standardized citation block.

### Required block (per study)

```markdown
### [Product Area Name] Title of Study (Year)

Author(s): Name One, Name Two
```

All findings for that study go **below** this block — never above it and never without it.

### Product area name

1. **Prefer** a product area stated in the report.
2. **Else** infer from study topic and Red Hat portfolio language (e.g. OpenShift → Hybrid Platforms; InstructLab / RHOAI → Red Hat AI (RH AI)).
3. **Else** use the author's **Product space** from the UXR roster (**Ansible**, **Hybrid Platforms**, **Applied AI and UIE**, **Red Hat AI (RH AI)**, **Core Platforms**).
4. If unknown: `### [Product area unknown] Title of Study (Year)` — do not guess.

### Google Slides deep links

Append `#slide=id.{slide_object_id}` using the `objectId` from `get_presentation` when available. See **Example response** above for link placement on each bullet.

### Citation rules

- **One schema block per study** — keep studies grouped; avoid interleaving.
- **Never** surface a finding without the schema header and `Author(s):` line above it.
- **Never cite without a usable link.** If a link is unavailable after good-faith tool use, do not present that source as verified — note it in the tracing log.
