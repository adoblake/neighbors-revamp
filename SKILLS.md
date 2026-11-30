# Working with Claude: Skill List

A running reference of better and simpler ways to get things done. Claude adds to it as new techniques come up.
**Newest additions go in the changelog at the bottom.**

---

## 1. Set up once, benefit every session
| Do this | Why |
|---|---|
| Keep `CLAUDE.md` current | Claude reads it automatically, so you never re-paste preferences. Update it when you make a decision (stack, colors, core flows). |
| Say "remember this in CLAUDE.md" | Fastest way to make a decision stick across sessions. |
| Work on a branch per feature | Easy to review, undo, or throw away an experiment. |

## 2. Asking for design work
| Instead of… | Try… | Why |
|---|---|---|
| "Make the home screen" | "Show me 3 different layouts for the home screen, then we'll pick one" | Comparing structures early is cheaper than redoing a polished screen. |
| "Make it look better" | "The feed feels cluttered, so improve hierarchy and spacing" | A specific problem gets a specific fix. |
| Describing a screen in words | Paste a screenshot or Figma link | Claude can read images and Figma files directly. |
| "Redesign my site" | "Audit the current site: what to keep (vibe) vs. what to fix (structure), then find references" | Splits brand feel from usability problems, so you don't throw out what's working. |
| "Find sites I'd like" | "Find sites with *this specific trait* (e.g. illustrated building + clear hours)" | Specific traits beat a general vibe search; generic 'best bar sites' lists are mostly noise. |
| "Use photos from Google/IG" | "Find the brand's own assets first" | Sites often hold unused art (here: a hot dog mascot and map). Customer photos on Google aren't yours to reuse. |
| Mocking up only desktop | Ask for each option as desktop + phone side by side | The phone layout is a separate design decision, not a squished desktop. |
| "Grab photos from Google Maps" | Save the photos yourself and drop them in the chat | Google shows Claude only a limited, signed-out view, so a few seconds of your saving beats a failed scrape. |
| Letting Claude guess fonts and logos | Hand over the brand kit (logo files + font files) as early as possible | Mockups built on stand-in fonts need a second pass; real assets make every review more accurate. |
| Sending the client your working file | Make a separate client-facing pitch: their problem → the fix → one clear ask | Working pages hold trade-offs and caveats meant for you; a pitch leads with what they get and asks for one decision. |
| Emailing photos back and forth | Put an upload box on the pitch page itself | Clients add photos where they see them used, and you collect them in one place. |
| Building only the happy path | "Include empty, loading, and error states" | Real users hit these constantly; they're part of the flow. |

## 3. Commands worth knowing
| Command | When to use it |
|---|---|
| `/run` | Launch the app and screenshot it to see a change working, not just "it compiles." |
| `/code-review` | Before merging: catches bugs in the current changes. |
| `/simplify` | After a feature works: cleans up duplication and over-complex code. |
| `/security-review` | Before shipping anything with logins, user data, or Supabase policies. |
| `/init` | Regenerates `CLAUDE.md` from the codebase (useful once there's real code). |
| `/fewer-permission-prompts` | If approval prompts get annoying, allowlists safe read-only commands. |

## 4. Tools connected to this account
| Tool | Good for |
|---|---|
| **Figma** | Mock screens before coding; turn a Figma frame into code; push a built page back into Figma. |
| **Supabase** | Database tables, auth, row-level security. Ask Claude to inspect tables before changing them. |
| **Artifacts** | Shareable preview pages (prototypes, explainers, a design-decision write-up for someone else). |

## 5. Habits that save time
- **One goal per request** for big work; batch small fixes into one message.
- **Ask "what's the trade-off?"** when Claude picks an approach; you'll learn the reasoning.
- **Ask for a plan first** on large features ("plan this before writing code").
- **Review on a phone-width screen too**; most layout bugs show up there.

---

## Changelog
- **2026-11-30:** Added: let clients upload assets directly on the pitch.
- **2026-11-30:** Added: separate internal reviews from client pitches.
- **2026-11-30:** Added: share the brand kit early.
- **2026-11-30:** Added: send photos directly instead of asking Claude to scrape Google.
- **2026-11-30:** Added: dig for existing brand assets; always compare desktop + phone.
- **2026-11-30:** Added audit-first redesign and trait-based inspiration search.
- **2026-11-30:** Created list: setup, design prompting, commands, connected tools, habits.
