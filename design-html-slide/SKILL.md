---
name: design-html-slide
description: "Generate presentation slide graphics as self-contained HTML files"
category: workflow
role: [pm]
allowed-tools:
  - Read
  - Write
  - Bash(open *)
  - Bash(find *)
  - Bash(grep *)
---

# Design HTML Slide

Generate presentation slide images as self-contained HTML files using shared design tokens.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `type` | No | Slide type: `problem`, `comparison`, `overview`, `divider`. Auto-detected if omitted. |
| `content` | Yes | Slide content — headline, items, labels. Natural language or structured. |
| `--output <path>` | No | Output directory. Default: current working directory. |
| `--dark` | No | Use dark background instead of light. |

## Examples

```
/fleet-pm-toolkit:design-html-slide problem "Three blockers preventing fleet-first adoption"
/fleet-pm-toolkit:design-html-slide comparison "Today's OCP-first motion vs fleet-first motion"
/fleet-pm-toolkit:design-html-slide overview "Four demo acts mapped to four pillars"
/fleet-pm-toolkit:design-html-slide divider "Act 1: Start Simple" --accent blue
/fleet-pm-toolkit:design-html-slide "Key metrics dashboard for fleet scale" --output _scratch/
```

## Paths

| Resource | Path |
|----------|------|
| Design tokens | `scripts/graphics/design-tokens.css` |
| Output | `<output-dir>/<descriptive-slug>.html` |

## Process

### Phase 1 — Load Tokens (deterministic, ~1s)

Read the shared design tokens file:

```
Read scripts/graphics/design-tokens.css
```

These CSS custom properties define all colors, typography, spacing, and shapes. Every generated HTML file MUST use these variables — never hardcode hex values that exist in the tokens file.

### Phase 2 — Interpret Content (AI judgment)

From the user's prompt, determine:

1. **Slide type** — if not specified, infer from content:
   - `problem` — pain points, blockers, challenges, "why" framing
   - `comparison` — before/after, today vs. future, two contrasting flows
   - `overview` — agenda, roadmap, multi-item summary, "what we'll cover"
   - `divider` — section break, act intro, single statement with emphasis

2. **Content structure** — extract:
   - Headline text
   - Subhead/tagline (if applicable)
   - Items (cards, steps, columns — depends on type)
   - Bottom-line callout (if applicable)
   - Accent color assignment (from the quad: blue, orange, purple, green)

### Phase 3 — Generate HTML (AI judgment)

Build a self-contained HTML file. Structure:

```html
<!DOCTYPE html>
<html>
<head>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Red+Hat+Display:wght@400;500;700;900&display=swap');

  :root {
    /* Paste all custom properties from design-tokens.css */
  }

  body {
    background: var(--canvas-bg-light);
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    font-family: var(--font-display);
  }

  .canvas {
    /* Type-specific canvas styles */
  }

  /* Type-specific component styles using var(--token) references */
</style>
</head>
<body>
  <div class="canvas">
    <!-- Slide content -->
  </div>
</body>
</html>
```

#### Type-Specific Layout Rules

**problem** — Pain points / challenge framing:
- Headline: `var(--rh-red)`, font `var(--text-headline)`
- Subhead: `var(--text-muted)`, one line below headline
- Card grid: `display: flex; gap: var(--space-3xl)` — equal-width cards
- Each card: `var(--surface-card)` bg, `var(--radius-card)` radius, `var(--bar-thin)` top border in `var(--rh-red)`
- Card icon: 48px square, `var(--radius-icon)` radius, `var(--rh-red-bg)` background
- Bottom-line callout: centered, `var(--rh-red)` text, separated by `var(--surface-border)` top border

**comparison** — Before/after or contrasting flows:
- Two flow rows separated by a centered "vs." badge
- Each flow: `display: flex; align-items: center` with step boxes and arrows between
- "Before" row: muted colors (`var(--surface-card)`, `var(--text-dim)`)
- "After" row: bright colors (`var(--rh-red)` primary, red-tinted background)
- Arrows: `→` character, sized to match flow
- Section labels: uppercase, `var(--label-spacing)`, above each flow

**overview** — Multi-column agenda or summary:
- Cards in flex row: `display: flex; gap: var(--space-xl); align-items: stretch`
- Each card: `var(--surface-inset)` bg, `var(--radius-card)` radius
- Left accent border: `var(--bar-thin) solid <accent-color>` — assign one accent per card from the quad
- Category label: uppercase, letter-spaced, accent color
- Title: `var(--text-primary)`, font `var(--text-title)`
- Item list: `var(--text-body)` color, custom bullet dots in accent color

**divider** — Section break / act intro:
- Full canvas: `var(--canvas-width-slide)` x 540px (16:9)
- Left accent bar: `var(--bar-thick)` wide, full height, accent color
- Content area: left-padded 80px
- Category label: uppercase, accent color, `var(--label-spacing-wide)`
- Title: `var(--text-hero)` font, `var(--text-primary)` color
- Tagline: `var(--text-dim)`, regular weight
- Optional badge: `var(--radius-badge)`, accent-bg, accent text, uppercase

### Phase 4 — Write + Open (deterministic)

1. Generate filename: `<descriptive-slug>.html` from the headline
2. Write file to output directory
3. Run `open <filepath>` to preview in browser
4. Report: file path, slide type used, dimensions

## Key Design Decisions

- **Self-contained HTML** — no external CSS links except Google Fonts. File works standalone, offline after first font load.
- **CSS variables from tokens** — copy `:root` block from `design-tokens.css` into each file. Enables future token updates without regenerating files.
- **Screenshot-optimized** — body uses flex centering with neutral background so browser screenshot captures clean edges.
- **No JavaScript** — pure HTML+CSS. Simplest possible output.
- **16:9 canvas for dividers** — matches Google Slides dimensions for direct paste.
- **Light default** — light background is the safe default for most contexts. `--dark` flag available for presentation-style dark aesthetics.

## Safety Rules

- **ALWAYS read design-tokens.css before generating** — never work from memory of token values.
- **ALWAYS use CSS custom properties** — never hardcode a color/font/spacing value that exists in tokens.
- **ALWAYS generate valid HTML5** — include DOCTYPE, close all tags.
- **NEVER include external dependencies** — no CDN links except Google Fonts.
- **NEVER generate JavaScript** — CSS-only output.
- **ALWAYS use the accent quad for multi-item color coding** — blue, orange, purple, green in that order.

## Verification

### Phase completion
- [ ] Phase 1: `design-tokens.css` was read (not skipped, not from memory)
- [ ] Phase 2: slide type identified and content structured
- [ ] Phase 3: HTML file generated with all CSS variables from tokens
- [ ] Phase 4: file written and opened in browser

### Output contract
- [ ] Output file is valid self-contained HTML
- [ ] All colors reference CSS custom properties from tokens
- [ ] Font import URL present in `<style>` block
- [ ] Canvas width matches type (880-960px content, 960x540 divider)
- [ ] Body has flex centering for screenshot capture

### Negative checks
- [ ] No hardcoded hex colors that exist in design-tokens.css
- [ ] No JavaScript in output
- [ ] No external CSS/JS dependencies (except Google Fonts)
- [ ] No broken HTML tags

## Return Value

File path to generated HTML slide. One-line summary: `Wrote <type> slide: <path>`
