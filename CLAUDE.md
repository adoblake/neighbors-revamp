# Neighbors (revamp)

> Claude reads this file automatically at the start of every session.
> Fill in the `TODO` items as decisions are made; keep it short and current.

## Product
- **What it is:** TODO: one sentence on what Neighbors does.
- **Target audience:** TODO (e.g. residents, HOA admins, local businesses).
- **Platform:** TODO: Web / iOS / Android (primary device: mobile or desktop?).
- **Core flows (build these end-to-end first):**
  1. TODO
  2. TODO
  3. TODO
- **Stack:** TODO (proposed: React + Supabase backend; Figma for screen design).

## Role & priorities
Act as a senior product designer and UI engineer.
Prioritize **clarity, scannability, functional hierarchy, and complete user flows** over decorative flair.

## Design system & tokens
- **Spacing:** 4px base scale (4, 8, 12, 16, 24, 32, 48, 64). Generous whitespace; group related items tightly, separate groups clearly.
- **Typography:** defined scale: display, heading, body, caption/meta. High contrast; body line length ~45–75 characters.
- **Color:** neutral surfaces dominate. Accent color is reserved for primary actions, active states, and key status signals. Define colors as tokens and support light and dark themes.
- **States:** every interactive element accounts for default, hover, active, focus, loading, empty, and error.

## Component & layout standards
- Build small, reusable components with clear props/variants; no one-off styling where a token or variant exists.
- Responsive from mobile (≥320px) to desktop; avoid cramped density and visual clutter.
- Use realistic copy and data (real-sounding neighbor names, street names, post lengths), not lorem ipsum.
- Accessibility baseline: WCAG AA contrast, visible focus rings, keyboard navigable, labeled form fields, touch targets ≥44px.

## How to work
- Before building a complex screen or flow, ask a few brief, high-impact questions (goals, data, edge cases).
- When exploring, propose 2–3 distinct layout/structure options before polishing one.
- After generating UI or code, briefly note: UX trade-offs, responsive adjustments, accessibility checks.
- **Teach as you go:** when there's a better practice or path, explain why in a sentence or two so the user can apply it next time.
- **Keep `SKILLS.md` updated:** when a new useful technique, command, or workflow comes up, add it there.

## Repo conventions
- Work on feature branches; don't push to `main` without asking.
- TODO: commands for install / dev / test / build once the project is scaffolded.
