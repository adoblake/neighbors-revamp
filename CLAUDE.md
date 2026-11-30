# Neighbors (revamp)

> Claude reads this file automatically at the start of every session.
> Fill in the `TODO` items as decisions are made; keep it short and current.

## Product
- **What it is:** Marketing site for Neighbors, a neighborhood bar at 507 Simpson St, Greensboro NC (lower Fisher Park). "Smart drinks & dumb food", open til 2AM. Current site: neighborsgso.com (Toast Sites).
- **Target audience:** locals and visitors deciding "should we go tonight?"; regulars checking what's on.
- **Platform:** Web, mobile-first (most visits are phones).
- **Core flows (build these end-to-end first):**
  1. Are they open / when / where (hours, status, map)
  2. What's on the menu (drinks + food, readable without ordering)
  3. Order pickup → hands off to Toast online ordering
- **Stack:** Custom site (decided 2026-11-30); keep Toast for online ordering only. Framework TBD.
- **Brand kit:** `brand/` (logos, fonts, colour tokens, usage rules in `brand/README.md`). Fonts: Herchey Script (headlines), Herchey Serif (small-caps labels/buttons/prices), Montserrat (body). Official wordmark + N logo. Script never on buttons. Existing art: building line drawing, hot dog mascot, illustrated map.
- **Layout direction:** leaning to the combined A+B+C layout (Storefront hero → "What you'll enjoy" photo mosaic → menu cards with photos → sticky-note week → map + mural photo → IG strip). Options compared (artifact: https://claude.ai/artifact/JZfgvg4Jf9iYCNiyhC5nv7). Inspiration: Nickel City (nickelcitybar.com).
- **Client pitch:** owner-facing proposal from Phalinx (the studio doing the redesign): https://claude.ai/artifact/CHYrdNZkChSxtkmSfM19G2. Ask: approve the combined direction. Keep internal notes (trade-offs, photo rights) out of client-facing pages.

## Role & priorities
Act as a senior product designer and UI engineer.
Prioritize **clarity, scannability, functional hierarchy, and complete user flows** over decorative flair.

## Design system & tokens
- **Spacing:** 4px base scale (4, 8, 12, 16, 24, 32, 48, 64). Generous whitespace; group related items tightly, separate groups clearly.
- **Typography:** defined scale: display, heading, body, caption/meta. High contrast; body line length ~45–75 characters. Brand fonts are single-weight: set `font-synthesis:none`, never fake bold. Confirm Herchey webfont license before launch.
- **Color:** neutral surfaces dominate. Accent color is reserved for primary actions, active states, and key status signals. Define colors as tokens and support light and dark themes.
- **States:** every interactive element accounts for default, hover, active, focus, loading, empty, and error.

## Component & layout standards
- Build small, reusable components with clear props/variants; no one-off styling where a token or variant exists.
- Responsive from mobile (≥320px) to desktop; avoid cramped density and visual clutter.
- Use realistic copy and data (real drink names, prices, hours), not lorem ipsum; mark sample content clearly.
- Photos: user approved using Google listing photos (2026-11-30). Before launch, confirm each customer-uploaded photo with its owner; owner uploads and the bar's IG are fine. Real-world detail: the building is pink with a big "Neighbors" script mural; 4.7 rating on Google.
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
