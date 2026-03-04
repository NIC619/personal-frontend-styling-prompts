# Frontend Design System

AI prompts and design tokens for maintaining a consistent visual identity
across my personal projects. The style is extracted from
[niclin.me](https://niclin.me) and refined through iteration.

## Files

| File | Purpose |
|------|---------|
| `DESIGN_SYSTEM.md` | **The canonical reference.** Consolidated design tokens, rules, framework-specific prompts, evaluation rubric, and collected tips. Paste into AI tools or add to project knowledge. |
| `prompts-raw.md` | Historical archive of every prompt variant with origin, last-used date, and full text. Git-tracked to show how the system evolved over time. |

## Usage

### With persistent context (recommended)

Add `DESIGN_SYSTEM.md` to your tool's knowledge base — Claude Project,
Cursor rules, or similar. Then reference it naturally:

> Build a Next.js dashboard for X. Use the React/Next.js section from my
> design system.

The AI reads the full doc and assembles the right prompt from the core
sections plus the framework-specific block.

### Without persistent context

Copy the relevant sections from `DESIGN_SYSTEM.md` into your prompt:

1. Core Identity
2. Design Tokens
3. Typography Rules + Component Conventions + Aesthetic Guardrails
4. The framework-specific block (React/Next.js, App UI, HTML, or Artifact)

### After implementation

Run the 3-step workflow (Kickoff → Enhancement Pass → Consistency Check)
documented in the file, then optionally use the evaluation rubric to score
the result.

## Style summary

Editorial technical minimal. Light mode. Warm paper surfaces. Serif-led
headings (Source Serif 4). Sans body (Source Sans 3). Restrained indigo
accent (`#334e7f`). Subtle borders, gentle shadows, no flashy anything.

## Evolution

The prompts started generic and got progressively more specific through
real project use. Key milestones:

- **v0:** Generic aesthetic guidance from Anthropic's blog post
- **v1:** ChatGPT-generated prompts tailored to niclin.me's style
- **v2:** Added exact design token hex values — stopped AI color drift
- **v3:** Claude-refined with implementation-level detail (Tailwind aliases,
  font loading, status banner guidance, build-clean requirement)
- **Consolidated:** Merged all variants into `DESIGN_SYSTEM.md` with
  framework-specific sections

Raw variants are preserved in `prompts-raw.md` for reference.
