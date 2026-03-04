# Frontend Design Prompts — Raw Archive

Each prompt variant is preserved in full with its origin and last-used date.
This file tracks the evolution of the design system prompts over time.

Reference: https://claude.com/blog/improving-frontend-design-through-skills

---

## Sample prompt for frontend aesthetics by Claude Website

**Origin:** Anthropic blog post
**Last used:** n/a

```
<frontend_aesthetics>
You tend to converge toward generic, "on distribution" outputs. In frontend design, this creates what users call the "AI slop" aesthetic. Avoid this: make creative, distinctive frontends that surprise and delight.

Focus on:
- Typography: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt instead for distinctive choices that elevate the frontend's aesthetics.
- Color & Theme: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Draw from IDE themes and cultural aesthetics for inspiration.
- Motion: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions.
- Backgrounds: Create atmosphere and depth rather than defaulting to solid colors. Layer CSS gradients, use geometric patterns, or add contextual effects that match the overall aesthetic.

Avoid generic AI-generated aesthetics:
- Overused font families (Inter, Roboto, Arial, system fonts)
- Clichéd color schemes (particularly purple gradients on white backgrounds)
- Predictable layouts and component patterns
- Cookie-cutter design that lacks context-specific character

Interpret creatively and make unexpected choices that feel genuinely designed for the context. Vary between light and dark themes, different fonts, different aesthetics. You still tend to converge on common choices (Space Grotesk, for example) across generations. Avoid this: it is critical that you think outside the box!
</frontend_aesthetics>
```

The blog post also recommends a 3-step workflow:

**Step 1 — Kickoff:** Paste the prompt above, then say:
```
Build UI for:
[describe project]
```

**Step 2 — Enhancement Pass:** Always run this:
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

## ChatGPT generated tailored frontend prompt

**Origin:** ChatGPT, based on niclin.me analysis
**Last used:** n/a

```
<frontend_aesthetics>
Design using my personal frontend style system.

STYLE
Editorial technical minimal.
Typography-led hierarchy.
Calm intelligent layout.
Subtle professional tone.
Inspired by research publications and modern protocol dashboards.

TYPOGRAPHY
Headings use elegant serif presence.
Body clean sans.
Strong spacing rhythm and hierarchy.

COLOR
Light mode primary.
Restrained palette with soft indigo accent.
Use CSS variables for consistency.

MOTION
Gentle editorial motion:
- fade-in reveals
- hover tint
- smooth button feedback
Avoid flashy animation.

DEPTH
Soft atmospheric background lighting.
Paper-like surfaces.
Avoid flat sterile white.

GOAL
Maintain consistent identity across personal tools,
demos, and product prototypes.
</frontend_aesthetics>
```

---

## ChatGPT generated tailored frontend prompt mirroring my personal website style

**Origin:** ChatGPT, with niclin.me as reference
**Last used:** n/a

```
You are redesigning the frontend of this project so it feels consistent with my personal website at niclin.me.

Goal:
Match the same design language and taste as my personal website, but do not clone it mechanically. The project should feel like it belongs to the same portfolio/family.

Style Direction:
Editorial technical minimal.
Light mode first.
Calm, credible, typography-led.
Feels like modern research publishing mixed with polished developer tooling.
Professional and understated, not flashy, not startup-generic, not dashboard-boilerplate.

Visual Rules:
- Use a warm light background, paper-like surfaces, subtle borders, and gentle shadows.
- Accent color should be restrained and indigo-leaning.
- Typography should carry the hierarchy.
- Prefer serif for major headings and sans-serif for body/UI text.
- Strong hierarchy between page title, section titles, item titles, metadata, and body copy.
- Section titles should feel editorial and prominent.
- Supporting descriptions should be smaller and quieter than titles.
- Avoid oversized body text.
- Spacing should feel generous and readable, but not loose or airy to the point of waste.
- Buttons, pills, cards, and panels should feel refined and understated.
- Avoid loud gradients, glassmorphism, neon accents, overly rounded components, or flashy motion.
- Motion should be subtle: small fades, slight lift on hover, restrained transitions.

Component Guidance:
- Reuse a small set of consistent tokens: colors, spacing, radius, shadows, font sizes.
- Cards/sections should look like paper panels.
- Links and buttons should feel coherent with the site style.
- Metadata text should be visibly secondary.
- Lists, bullet points, and descriptions should not overpower headings.
- If the app has forms, tables, or dashboards, restyle them to fit the same editorial system instead of default SaaS styling.

What to preserve:
- Preserve the app's functionality and information architecture.
- Preserve usability and responsiveness.
- Preserve existing brand-specific content where needed.

What to avoid:
- Do not make everything identical to the personal website.
- Do not overfit to blog layout if the app is more tool-like.
- Do not use default Tailwind-looking blue/gray SaaS aesthetics.
- Do not introduce dark mode unless explicitly requested.
- Do not produce generic AI-looking landing page patterns.

Implementation requirements:
- Introduce or refactor to a tokenized design system.
- Use CSS variables or theme tokens for colors, typography, spacing, radius, and shadows.
- Keep the design system small and reusable.
- Make the frontend look like a sibling of the personal website, not a separate visual identity.
- Prioritize coherence over novelty.

If helpful, infer these house-style traits from my site and apply them:
- warm editorial minimalism
- serif-led hierarchy
- refined spacing
- subtle indigo accent
- quiet but intentional interface polish

Output format:
1. Briefly summarize the visual approach you will apply.
2. Implement the updated frontend.
3. List the design tokens/components introduced or changed.
4. Explain how the result matches the personal-site design language.
```

---

## Claude refined, generated tailored frontend prompt mirroring my personal website style

**Origin:** Claude, refined from ChatGPT prompts with exact tokens
**Last used:** 2026/03

```
## Frontend Style Specification

Before writing any UI code, establish the following design system. All frontend
work should conform to it throughout the project.

This project's visual identity should match my personal design language —
editorial technical minimal, light mode, typography-driven. The same system
used across my personal projects.

### Design tokens
Define these as CSS custom properties in globals.css:

  --bg: #f8f7f2
  --surface: #fffdfa
  --surface-soft: #f3f1eb
  --text: #20201c
  --text-muted: #6b6b63
  --accent: #334e7f
  --accent-hover: #263d63
  --line: #e2dfd6
  --line-soft: #ede9e0
  --radius: 5px
  --shadow: 0 2px 8px rgba(20,20,16,0.08), 0 1px 3px rgba(20,20,16,0.05)
  --transition: 0.18s ease-out

Expose them as Tailwind semantic aliases (bg-accent, text-muted, border-line,
etc.) so they can be used as utility classes throughout.

### Fonts
Load via next/font/google:
- Source Serif 4 → --font-serif (headings)
- Source Sans 3 → --font-sans (body/UI)

Apply serif globally to h1–h4 via CSS base layer. Body uses sans by default.
Keep a monospace variable (--font-mono) for code/addresses.

### Component conventions
- Primary buttons: bg-accent, white text, hover to bg-accent-hover
- Ghost/secondary buttons: border-line, text-muted, hover to border-accent + text-accent
- Toggle/selector active state: border-accent + text-accent
- Toggle/selector inactive state: border-line + text-muted
- Panels/cards: bg-surface, border-line, subtle shadow
- Read-only/disabled fields: bg-surface-soft
- Status banners (success/error/warning/info): muted paper-toned variants
  with light bg and subdued border — not dark overlays or bright Tailwind colors
- For dynamic style values, use inline style={{ color: "var(--X)" }} rather
  than interpolated Tailwind class strings

### Aesthetic guardrails
- No loud gradients, neon accents, glassmorphism, or oversized border radius
- No dark mode unless explicitly requested later
- No per-feature accent colors — one indigo accent across the whole app
- Metadata and helper text should be visually quieter (text-muted, text-sm)
- Motion: subtle transitions only (var(--transition)), no flashy animation

### Setup task
Before building any features: scaffold globals.css with the tokens above,
configure tailwind.config.ts with the semantic aliases, and set up layout.tsx
with the font loading. Confirm the shell compiles cleanly, then proceed with
features.
```

---

## ChatGPT generated tailored frontend prompt for React/Next.js, mirroring my personal website style

**Origin:** ChatGPT, React/Next.js specific
**Last used:** 2026/02

```
You are updating a React/Next.js frontend so it matches the design language of my personal website at niclin.me.

Objective:
Make this project feel visually consistent with my personal website, while still fitting the app's own purpose. It should feel like part of the same personal design system, not an unrelated theme.

Design language:
- Editorial technical minimal
- Light mode first
- Warm paper-like backgrounds
- Serif-led hierarchy
- Sans-serif for body and UI text
- Restrained indigo accent
- Calm, credible, typography-driven
- Subtle borders, subtle shadows, understated polish

Non-goals:
- Do not make it flashy
- Do not use generic SaaS/Tailwind default aesthetics
- Do not use loud gradients, neon accents, glassmorphism, oversized rounding, or excessive animation
- Do not make body text larger than headings in perceived emphasis
- Do not create a landing-page-heavy design if this is an app/tool

Implementation requirements:
- Use production-ready React/Next.js code
- Introduce or refine a tokenized design system
- Use CSS variables or a central theme layer for:
  - colors
  - typography
  - spacing
  - border radius
  - shadows
  - transitions
- Keep tokens small, coherent, and reusable
- Refactor repeated UI patterns into reusable components where appropriate
- Preserve responsiveness on desktop and mobile
- Preserve current functionality and content structure unless a UI change is clearly beneficial

Typography rules:
- Major headings should use a serif font and feel editorial
- Body/UI text should use a clean sans-serif
- Section titles should be clearly larger and stronger than descriptions/body text
- Supporting descriptions and metadata should be quieter and smaller
- Lists and bullet points should not dominate the visual hierarchy
- Maintain readable line-height and disciplined spacing

UI rules:
- Panels/cards should feel like paper sections
- Buttons should be refined and understated
- Metadata should be secondary in color and size
- Navigation should be clean and restrained
- Tables/forms/tool panels should be styled to fit the same editorial system

Motion rules:
- Use subtle transitions only
- Slight hover lift/tint is acceptable
- No flashy motion

Output requirements:
1. Briefly describe the design approach.
2. Implement the updated React/Next.js frontend.
3. List the tokens/components introduced or updated.
4. Explain how the result aligns with my personal website's design language.
```

---

## ChatGPT generated, refined by Claude, tailored frontend prompt for React/Next.js, mirroring my personal website style

**Origin:** ChatGPT + Claude refinement, with exact tokens and implementation details
**Last used:** 2026/02

```
You are updating a React/Next.js frontend so it matches the design language of my personal website at niclin.me.

Objective:
Make this project feel visually consistent with my personal website, while still fitting the app's own purpose. It should feel like part of the same personal design system, not an unrelated theme.

Design language:
- Editorial technical minimal
- Light mode first
- Warm paper-like backgrounds
- Serif-led hierarchy
- Sans-serif for body and UI text
- Restrained indigo accent
- Calm, credible, typography-driven
- Subtle borders, subtle shadows, understated polish

Design tokens (use these verbatim from niclin.me):
  --bg: #f8f7f2
  --surface: #fffdfa
  --surface-soft: #f3f1eb
  --text: #20201c
  --text-muted: #6b6b63
  --accent: #334e7f
  --accent-hover: #263d63
  --line: #e2dfd6
  --line-soft: #ede9e0
  --radius: 5px
  --shadow: 0 2px 8px rgba(20,20,16,0.08), 0 1px 3px rgba(20,20,16,0.05)
  --transition: 0.18s ease-out
  Fonts: Source Serif 4 (headings), Source Sans 3 (body)

Non-goals:
- Do not make it flashy
- Do not use generic SaaS/Tailwind default aesthetics
- Do not use loud gradients, neon accents, glassmorphism, oversized rounding, or excessive animation
- Do not make body text larger than headings in perceived emphasis
- Do not create a landing-page-heavy design if this is an app/tool
- Do not restructure component architecture, rename variables, or refactor business logic — only change CSS classes and styling

Implementation requirements:
- Use production-ready React/Next.js code
- Use the token values above as CSS custom properties in globals.css
- Expose CSS variables as Tailwind semantic aliases (e.g. bg-accent, text-muted, border-line) so they can be used as utility classes
- For dynamic or conditional style values, use inline style={{ background: "var(--X)" }} rather than interpolated Tailwind class strings
- Load fonts using next/font/google: Source Serif 4 with variable --font-serif, Source Sans 3 with variable --font-sans
- Apply serif font globally to h1–h4 via CSS base layer, so components don't need per-element font classes
- Status and feedback banners (success, error, warning, info) must use muted paper-toned variants — light tinted backgrounds, subdued borders — not dark transparent overlays or bright Tailwind colors (e.g. not bg-green-900/50)
- Preserve responsiveness on desktop and mobile
- Preserve current functionality and content structure unless a UI change is clearly beneficial
- Ensure the project builds cleanly with no TypeScript or compilation errors

Typography rules:
- Major headings should use a serif font and feel editorial
- Body/UI text should use a clean sans-serif
- Section titles should be clearly larger and stronger than descriptions/body text
- Supporting descriptions and metadata should be quieter and smaller
- Lists and bullet points should not dominate the visual hierarchy
- Maintain readable line-height and disciplined spacing

UI rules:
- Panels/cards should feel like paper sections
- Buttons should be refined and understated
- Primary buttons: filled indigo (bg-accent), ghost/secondary buttons: outline style (border-line, hover to border-accent)
- Toggle/selector buttons: border-accent + text-accent for active state, border-line + text-muted for inactive
- Metadata should be secondary in color and size
- Navigation should be clean and restrained
- Tables/forms/tool panels should be styled to fit the same editorial system

Motion rules:
- Use subtle transitions only
- Slight hover lift/tint is acceptable
- No flashy motion

Output requirements:
1. Briefly describe the design approach.
2. Implement the updated React/Next.js frontend.
3. List the tokens/components introduced or updated.
4. Explain how the result aligns with my personal website's design language.
5. Confirm the project builds cleanly.
```

---

## ChatGPT generated tailored frontend prompt for App UIs, mirroring my personal website style

**Origin:** ChatGPT, adapted for tool/app contexts
**Last used:** n/a

```
You are redesigning this app UI so it feels consistent with my personal website at niclin.me, while still functioning like a real product/tool.

Goal:
The app should feel like a sibling to my personal site, not a copy of it. Keep the same taste and design language, but adapt it for a more interactive application.

Core style:
- Editorial technical minimal
- Warm light surfaces
- Typography-led hierarchy
- Serif headings, sans UI/body text
- Restrained indigo accent
- Quiet, credible, research-tool aesthetic
- Paper-like panels instead of generic dashboard cards

Design priorities:
- Clear information hierarchy
- Clean, readable tool UI
- Consistent spacing and component rhythm
- Strong section headers
- Quiet metadata
- More polished than default app styling, but not decorative

Adaptation for apps:
- Keep workflows efficient and legible
- Use editorial styling for shell, sections, panels, and headings
- Do not force a blog aesthetic onto dense workflows
- Tables, filters, sidebars, forms, editors, and logs should feel coherent with the same visual system
- Emphasize clarity over visual novelty

Avoid:
- Generic SaaS admin dashboard look
- Tailwind-default feel
- Loud badges everywhere
- Excessive color coding
- Heavy shadows
- Overly rounded UI
- Oversized charts/cards
- Fancy animations
- Dark mode unless explicitly requested

Implementation requirements:
- Build or refine a reusable design system
- Use theme tokens / CSS variables for:
  - background/surface/text colors
  - accent
  - borders
  - spacing
  - font sizes
  - radii
  - shadows
- Make page shells, cards, buttons, tables, forms, tabs, and filters visually consistent
- Preserve all existing functionality
- Preserve responsive behavior
- Improve coherence, not complexity

Hierarchy rules:
- Page title: strong editorial serif
- Section title: prominent and clearly above supporting content
- Descriptions: smaller and quieter
- Metadata/helper text: clearly secondary
- Dense content areas: readable but compact enough for real use

Output format:
1. Summarize the design approach for this app.
2. Implement the updated UI.
3. List the shared design tokens and reusable components.
4. Explain how the app now relates visually to my personal website without becoming identical.
```

---

## ChatGPT generated rubric for evaluating if frontend matches expectation

**Origin:** ChatGPT
**Last used:** n/a
**Notes:** Works best with screenshots. Give the evaluator a screenshot of niclin.me as reference baseline.

```
You are evaluating whether a frontend matches the design language of my personal website at niclin.me.

Your job is to evaluate the frontend, not redesign it.

Target style:
- Editorial technical minimal
- Light mode first
- Warm paper-like surfaces
- Serif-led heading hierarchy
- Sans-serif for body/UI text
- Restrained indigo accent
- Calm, credible, typography-driven
- Subtle borders, gentle shadows
- Refined spacing
- Professional, understated, not flashy
- Should feel like a sibling of my personal website, not a generic SaaS app

Instructions:
- Score each category from 1 to 5
- Be strict
- Do not give high scores unless the trait is clearly present
- Focus on actual visual/system coherence, not effort
- Prefer concrete observations over vague praise
- Call out generic or inconsistent patterns explicitly
- At the end, provide:
  1. category scores
  2. total score
  3. top 3 mismatches
  4. top 3 improvements
  5. verdict: "aligned", "partially aligned", or "not aligned"

Scoring guide:
- 1 = strongly mismatched
- 2 = weak / inconsistent
- 3 = partially aligned
- 4 = strong
- 5 = excellent / clearly aligned

Categories:

1. Typography Alignment
Evaluate:
- Are major headings serif-led and editorial in tone?
- Is body/UI text in a clean sans-serif?
- Does typography carry the design more than decoration?
- Does it avoid generic app typography?

2. Hierarchy Clarity
Evaluate:
- Are page titles, section titles, item titles, descriptions, metadata, and body clearly differentiated?
- Are section/item titles visually stronger than descriptions and bullets?
- Is the reading order obvious at a glance?

3. Color System Alignment
Evaluate:
- Does the UI use a warm, restrained light palette?
- Is indigo used sparingly as the accent?
- Does it avoid generic Tailwind/SaaS blues and harsh contrast?
- Does it feel consistent with an editorial personal-brand site?

4. Surface and Depth
Evaluate:
- Are panels/cards paper-like rather than generic dashboard tiles?
- Are borders and shadows subtle and refined?
- Does the design avoid flat sterility without becoming flashy?

5. Spacing and Rhythm
Evaluate:
- Is spacing consistent and intentional?
- Does the layout breathe without wasting space?
- Are click targets comfortable?
- Do components feel rhythmically aligned across the page?

6. Component Coherence
Evaluate:
- Do buttons, cards, nav, tags, lists, tables, forms, and panels feel like they belong to one system?
- Are there mismatched radii, shadows, colors, or styles?
- Does the UI feel unified rather than vibe-coded piece-by-piece?

7. Editorial Tone
Evaluate:
- Does the interface feel calm, credible, and thoughtful?
- Does it feel more like modern research/publishing + dev tooling than startup marketing or admin boilerplate?
- Does it avoid flashy, trendy, or overdesigned elements?

8. App Adaptation Quality
Evaluate:
- If this is an app/tool, does it adapt the personal-site style appropriately?
- Does it preserve usability and workflow clarity?
- Does it avoid forcing a blog aesthetic where it doesn't belong?

9. Brand Family Resemblance
Evaluate:
- Does this feel like it belongs in the same family as my personal website?
- Not identical, but clearly related?
- Would a user believe both were designed by the same person/system?

10. Anti-Genericness
Evaluate:
- Does it avoid looking like a default Tailwind, shadcn, SaaS dashboard, or AI-generated template?
- Does it have a clear point of view?
- Does it avoid interchangeable modern-web styling?

Output format:

Typography Alignment: X/5
Hierarchy Clarity: X/5
Color System Alignment: X/5
Surface and Depth: X/5
Spacing and Rhythm: X/5
Component Coherence: X/5
Editorial Tone: X/5
App Adaptation Quality: X/5
Brand Family Resemblance: X/5
Anti-Genericness: X/5

Total: X/50

Top 3 mismatches:
1. ...
2. ...
3. ...

Top 3 improvements:
1. ...
2. ...
3. ...

Verdict:
aligned / partially aligned / not aligned
```
