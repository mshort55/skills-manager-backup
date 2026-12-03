---
name: design-html-diagram
description: "Generate architecture, flow, and process diagrams as self-contained HTML files"
category: workflow
role: [pm]
allowed-tools:
  - Read
  - Write
  - Bash(open *)
  - Bash(find *)
  - Bash(grep *)
---

# Design HTML Diagram

Generate architecture, flow, and process diagrams as self-contained HTML files using shared design tokens.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `type` | No | Diagram type: `component`, `flow`, `relationship`. Auto-detected if omitted. |
| `content` | Yes | Diagram spec — entities, relationships, hierarchy. Natural language or structured. |
| `--output <path>` | No | Output directory. Default: current working directory. |
| `--light` | No | Use light outer background (default: light for diagrams). |
| `--dark` | No | Use dark outer background. |

## Examples

```
/fleet-pm-toolkit:design-html-diagram component "OME multi-tenant architecture with provider and consumer scopes"
/fleet-pm-toolkit:design-html-diagram flow "Cluster registration: discover → import → verify → manage"
/fleet-pm-toolkit:design-html-diagram relationship "Four pillars: simplicity, security, continuity, extensibility"
/fleet-pm-toolkit:design-html-diagram "Fleet API request path from consumer through proxy to spoke clusters"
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

### Phase 2 — Interpret Diagram Spec (AI judgment)

From the user's prompt, determine:

1. **Diagram type** — if not specified, infer from content:
   - `component` — system architecture, tenancy models, layered components, containment hierarchies
   - `flow` — sequential processes, data paths, request lifecycles, step-by-step procedures
   - `relationship` — conceptual maps, pillar models, force diagrams, node-and-edge structures

2. **Entities** — extract each distinct box/node:
   - Name and label
   - Short description or detail text
   - Hierarchy level (container vs. contained)
   - Icon hint (emoji or symbol)

3. **Connections** — extract relationships between entities:
   - Direction (one-way, bidirectional, hierarchical)
   - Label (what the connection represents)
   - Style hint (solid, dashed, scoped)

4. **Layout** — determine spatial arrangement:
   - Top-down (hierarchy, component stacking)
   - Left-to-right (flows, sequences)
   - Radial/positioned (relationship maps, force diagrams)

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

  .diagram {
    /* Type-specific diagram container */
  }

  /* Type-specific component styles using var(--token) references */
</style>
</head>
<body>
  <div class="diagram">
    <!-- Diagram content -->
  </div>
</body>
</html>
```

#### Type-Specific Layout Rules

**component** — System architecture / tenancy / layers:
- Container boxes: `var(--surface-base)` bg, `var(--radius-canvas)` radius, `var(--surface-border-light)` border
- Inner boxes: `var(--diagram-box-bg)` bg, `var(--diagram-box-border)` border, `var(--radius-card)` radius
- Headers: icon + title + description in flex row
- Icon: 40-48px square, `var(--radius-icon)`, colored background with matching icon
- Containment: nested boxes with padding to show scope
- Scope arrows: CSS-drawn with `var(--diagram-arrow-color)`, `var(--diagram-arrow-width)`
- Arrow heads: CSS triangles (border trick) in `var(--diagram-arrow-color)`
- Labels on arrows: `var(--diagram-scope-label)` size, uppercase, `var(--rh-red)` color
- Badges: `var(--radius-badge)`, small text, used for isolation level or status

**flow** — Sequential processes / data paths:
- Steps in horizontal flex row: `display: flex; align-items: center`
- Each step: rounded box with title + optional subtitle
- Step boxes: `var(--radius-box)` radius, accent-colored or surface-colored
- Arrows between steps: `→` character or CSS-drawn arrow
- Arrow styling: `var(--diagram-arrow-color)` for primary flow, `var(--text-ghost)` for secondary
- Phase labels: uppercase above step groups, `var(--label-spacing)`
- Progressive emphasis: earlier steps lighter, later steps brighter (or reverse for degradation)
- Branch points: vertical fork with multiple downstream paths

**relationship** — Conceptual maps / pillar models:
- Positioned layout using `position: absolute` or CSS grid
- Center element: focal point (logo, core concept) with ring/glow effect
- Peripheral nodes: positioned around center at meaningful distances
- Tension lines: semi-transparent lines connecting nodes through center
  - Horizontal/vertical: `rgba(255,255,255, var(--diagram-connection-opacity))`
  - Diagonal: slightly lower opacity
  - Use CSS gradients for fade-to-edge effect
- Node styling: icon (48-68px, `var(--radius-icon)` or `var(--radius-canvas)`) + title + description
- Color coding: assign accent quad colors to nodes (blue, orange, purple, green)
- No explicit arrows — relationships implied by proximity and tension lines

#### Connection Drawing Techniques

Prefer CSS over SVG. Use SVG only when CSS cannot achieve the connection:

| Technique | When to Use |
|-----------|-------------|
| `→` / `←` / `↓` characters | Simple inline arrows between adjacent elements |
| CSS borders + transforms | Straight lines, L-shaped connectors, arrow heads |
| CSS `::before`/`::after` | Decorative lines, accent bars, connector stubs |
| CSS gradients | Tension lines, fade effects, glow |
| Inline SVG `<line>` / `<path>` | Curved connections, complex routing, multi-segment paths |

Arrow heads via CSS border trick:
```css
.arrow-head {
  width: 0;
  height: 0;
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-top: 6px solid var(--diagram-arrow-color);
}
```

### Phase 4 — Write + Open (deterministic)

1. Generate filename: `<descriptive-slug>.html` from the diagram subject
2. Write file to output directory
3. Run `open <filepath>` to preview in browser
4. Report: file path, diagram type used, entity count

## Key Design Decisions

- **Self-contained HTML** — no external dependencies except Google Fonts.
- **CSS-first connections** — SVG only as fallback for curves. CSS arrows are simpler and more consistent with the token system.
- **Light outer background default** — diagrams are typically embedded in docs/whitepapers where light bg is standard. Dark inner boxes provide contrast. Use `--dark` flag for presentation contexts.
- **No JavaScript** — pure HTML+CSS. Diagrams are static visual artifacts.
- **Position-based layout for relationships** — CSS absolute positioning gives precise control over node placement. Flexbox/grid for flow and component types.
- **Emoji icons** — use Unicode emoji for box icons rather than SVG icon libraries. Keeps output self-contained and renders consistently.

## Safety Rules

- **ALWAYS read design-tokens.css before generating** — never work from memory of token values.
- **ALWAYS use CSS custom properties** — never hardcode a color/font/spacing value that exists in tokens.
- **ALWAYS generate valid HTML5** — include DOCTYPE, close all tags.
- **NEVER include external dependencies** — no CDN links except Google Fonts.
- **NEVER generate JavaScript** — CSS-only output.
- **ALWAYS prefer CSS over SVG** for connections — use SVG only when CSS cannot achieve the visual.
- **ALWAYS use the accent quad for multi-entity color coding** — blue, orange, purple, green in that order.
- **NEVER overlap text** — ensure positioned elements have sufficient spacing. Test by visual inspection.

## Verification

### Phase completion
- [ ] Phase 1: `design-tokens.css` was read (not skipped, not from memory)
- [ ] Phase 2: diagram type identified, entities and connections extracted
- [ ] Phase 3: HTML file generated with all CSS variables from tokens
- [ ] Phase 4: file written and opened in browser

### Output contract
- [ ] Output file is valid self-contained HTML
- [ ] All colors reference CSS custom properties from tokens
- [ ] Font import URL present in `<style>` block
- [ ] All entities from spec are represented in diagram
- [ ] Connections between entities are visually clear

### Negative checks
- [ ] No hardcoded hex colors that exist in design-tokens.css
- [ ] No JavaScript in output
- [ ] No external CSS/JS dependencies (except Google Fonts)
- [ ] No broken HTML tags
- [ ] No overlapping text or clipped content
- [ ] No SVG used where CSS could achieve the same visual

## Return Value

File path to generated HTML diagram. One-line summary: `Wrote <type> diagram: <path> (<n> entities, <m> connections)`
