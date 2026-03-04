# Nic Lin — Frontend Design System

A unified reference for maintaining visual consistency across all personal
projects. Paste the relevant section into any AI coding tool as a system prompt
or project instruction.

---

## Core Identity

**Editorial technical minimal.**
Light mode first. Typography-driven. Calm, credible, and understated.
Feels like modern research publishing crossed with polished developer tooling.

Not flashy. Not startup-generic. Not dashboard-boilerplate.

---

## Design Tokens

Use these as CSS custom properties. They are extracted from niclin.me.

```css
:root {
  --bg:           #f8f7f2;
  --surface:      #fffdfa;
  --surface-soft: #f3f1eb;
  --text:         #20201c;
  --text-muted:   #6b6b63;
  --accent:       #334e7f;
  --accent-hover: #263d63;
  --line:         #e2dfd6;
  --line-soft:    #ede9e0;
  --radius:       5px;
  --shadow:       0 2px 8px rgba(20,20,16,0.08), 0 1px 3px rgba(20,20,16,0.05);
  --transition:   0.18s ease-out;
}
```

**Fonts:** Source Serif 4 (headings) · Source Sans 3 (body/UI) · monospace for code/addresses.

---

## Typography Rules

- Major headings use serif; they should feel editorial, not decorative.
- Body and UI text use clean sans-serif.
- Section titles are clearly larger and stronger than descriptions/body.
- Supporting descriptions and metadata are quieter and smaller (`text-muted`, `text-sm`).
- Lists and bullet points never dominate the visual hierarchy.
- Maintain readable line-height and disciplined spacing.
- Avoid oversized body text.

---

## Component Conventions

| Element | Style |
|---------|-------|
| Primary button | `bg-accent`, white text, hover → `bg-accent-hover` |
| Ghost / secondary button | `border-line`, `text-muted`, hover → `border-accent` + `text-accent` |
| Toggle active | `border-accent` + `text-accent` |
| Toggle inactive | `border-line` + `text-muted` |
| Panel / card | `bg-surface`, `border-line`, subtle shadow |
| Read-only / disabled | `bg-surface-soft` |
| Status banners | Muted paper-toned variants — light bg, subdued border. Never dark overlays or bright Tailwind defaults |
| Metadata | Secondary color and size (`text-muted`, smaller font) |
| Navigation | Clean and restrained |

---

## Aesthetic Guardrails

**Do:**
- Warm paper-like backgrounds with subtle depth
- One indigo accent across the whole app
- Subtle borders and gentle shadows
- Subtle transitions only (`var(--transition)`)
- Slight hover lift/tint

**Don't:**
- Loud gradients, neon accents, glassmorphism
- Oversized border radius
- Dark mode (unless explicitly requested)
- Per-feature accent colors
- Flashy animation
- Generic SaaS/Tailwind default blue/gray aesthetics
- AI-generated landing page patterns

---

## Workflow

From Claude's frontend design blog post — a 3-step process:

**Step 1 — Kickoff:** Paste the appropriate prompt below, then describe the project.

**Step 2 — Enhancement Pass:** Always run a second pass:
```
Improve:
- typography hierarchy
- editorial whitespace
- motion polish
- background depth
```

**Step 3 — Consistency Check:** Final pass:
```
Audit visual consistency:
- fonts
- spacing rhythm
- color tokens
- animation timing
```

---

## Evaluation Rubric

Score each category 1–5. Be strict. Total out of 50.

1. **Typography Alignment** — Serif headings, sans body, typography carries the design
2. **Hierarchy Clarity** — Page title > section title > item title > description > metadata
3. **Color System Alignment** — Warm restrained palette, indigo accent, no generic Tailwind blues
4. **Surface and Depth** — Paper-like panels, subtle borders/shadows, not flat or flashy
5. **Spacing and Rhythm** — Consistent, intentional, comfortable click targets
6. **Component Coherence** — Buttons/cards/nav/tables feel unified, no mismatched radii or colors
7. **Editorial Tone** — Calm, credible, research/publishing feel, not startup marketing
8. **App Adaptation Quality** — Style adapts to tool/app context without forcing blog aesthetic
9. **Brand Family Resemblance** — Feels like a sibling of niclin.me
10. **Anti-Genericness** — Avoids default Tailwind, shadcn, SaaS dashboard, or AI template look

**Verdict:** aligned / partially aligned / not aligned

---

## Framework-Specific Prompts

### For React / Next.js

Paste the core identity, tokens, and rules above, then add:

```
Implementation requirements:
- Use the token values as CSS custom properties in globals.css
- Expose CSS variables as Tailwind semantic aliases (bg-accent, text-muted, border-line)
- For dynamic style values, use inline style={{ color: "var(--X)" }} not interpolated Tailwind strings
- Load fonts via next/font/google: Source Serif 4 → --font-serif, Source Sans 3 → --font-sans
- Apply serif globally to h1–h4 via CSS base layer
- Keep a monospace variable (--font-mono) for code/addresses
- Status banners use muted paper-toned variants, not dark overlays or bright Tailwind colors
- Ensure the project builds cleanly with no TypeScript or compilation errors
- Do not restructure component architecture or refactor business logic — only change styling
```

### For App UIs (tool-like projects)

Paste the core identity, tokens, and rules above, then add:

```
Adaptation for apps:
- Keep workflows efficient and legible
- Use editorial styling for shell, sections, panels, and headings
- Do not force a blog aesthetic onto dense workflows
- Tables, filters, sidebars, forms, editors, and logs should feel coherent with the same visual system
- Emphasize clarity over visual novelty
- Dense content areas: readable but compact enough for real use
```

### For HTML / Vanilla JS Artifacts

Paste the core identity, tokens, and rules above, then add:

```
Implementation requirements:
- Define all tokens as CSS custom properties in a <style> block
- Import fonts from Google Fonts CDN
- Apply serif to headings via element selectors
- Use CSS-only transitions — no JS animation libraries needed
- Single-file HTML with embedded CSS and JS
```

### For Claude Artifacts (React JSX)

Paste the core identity, tokens, and rules above, then add:

```
Implementation requirements:
- Use Tailwind utility classes only (no compiler — use pre-defined classes)
- Define token values as inline CSS variables on the root wrapper element
- Import Google Fonts via @import in a style tag or use system serif/sans fallbacks
- Single component with default export, no required props
- Available: lucide-react, recharts, shadcn/ui, d3, lodash
```

---

## Tips Collected Along the Way

These are distilled from early prompt iterations and external references:

**From Anthropic's frontend design blog post:**
- AI tends to converge toward generic "on distribution" outputs — actively fight this
- Dominant colors with sharp accents outperform timid, evenly-distributed palettes
- One well-orchestrated page load with staggered reveals creates more delight than scattered micro-interactions
- Create atmosphere and depth rather than defaulting to solid colors

**From early prompt exploration:**
- "Inspired by research publications and modern protocol dashboards" is the right mental model
- Paper-like surfaces avoid flat sterile white without becoming flashy
- Serif presence in headings is the single strongest signal of this design system
- The goal is coherence across projects, not novelty within any single one
- Prioritize coherence over novelty

**Practical lessons from actual use (2026/02–03):**
- Always include exact token hex values — without them, AI tools will guess and drift
- "Do not restructure component architecture" is essential when restyling existing codebases
- Status banners need explicit guidance or AI defaults to dark overlays / bright Tailwind colors
- Including the Tailwind semantic alias mapping instruction prevents inline-style sprawl
- The enhancement pass (step 2) and consistency check (step 3) are worth doing every time

---

## Source Reference

The raw prompt variants this was consolidated from are tracked in `prompts-raw.md`
in the same repository. Each variant includes its origin, last-used date, and
full text for historical reference.
