---
name: taste-ui
description: Use when building, redesigning or visually improving a web page, site or UI component where visual quality matters and no established design system already dictates the look. Researches three fresh visual references (Fonts In Use, SiteInspire, Hoverstat.es), writes a one-page style brief, then sources component behaviour from shadcn/ui and free, open-source specialist React libraries (dashboards, charts, motion, agent UI) and re-skins it to that brief. Not for backend work, copy-only edits, or projects whose brand system is already fixed (follow that system instead).
---

# Tasteful Interface Design

**Source the behaviour; author the visual language.** Take proven component behaviour from libraries, take direction from real references, and make the result look like one deliberate system, never a recoloured library demo.

## 0. Pick the mode first

| Mode | When | Do |
|---|---|---|
| **Full** | New page/product, redesign, new visual direction | Every step below |
| **Extend** | `design/STYLE.md` exists and the task fits it | Skip steps 2–3. Read `STYLE.md` + `REFERENCES.md`, build to them. |
| **Brand-locked** | Project has brand guidelines or a design system | Skip step 2. The system is the brief; references may only fill gaps it leaves open. |

Small edits (a hover state, spacing fix, one component) are always **Extend** or **Brand-locked**. Say which mode you chose in one line.

For a large redesign in Full mode, offer one checkpoint after step 3 ("Here's the direction — go?"). Skip it if the user said to just build.

## 1. Understand the job

Read the project before deciding anything: framework, styling system, routing, existing components and tokens, package manager. Preserve its conventions.

Establish purpose, audience, the one primary action, information hierarchy, what makes it trustworthy, and the real content available. Ask only when an answer would materially change the design; otherwise assume and proceed. Never invent testimonials, logos, metrics or awards. No placeholder copy when real copy can be written from the brief.

## 2. Research three references (Full mode)

Follow `references/RESEARCH.md`. In short:

- Search **Fonts In Use, SiteInspire and Hoverstat.es** with terms specific to this product's problem (e.g. "courier tracking", "editorial archive"), not "modern website".
- Shortlist 5–8 candidates, open each item page, and pick **exactly three** that each teach a different, transferable lesson. Relevance beats directory balance.
- Never invent a title, creator, URL or visual property. Be exact about inspection depth.
- If a directory is unreachable after the fallbacks, use fewer verified references and say so. Never pad.

Record them in `design/REFERENCES.md` using `references/REFERENCE-REPORT-TEMPLATE.md`, and report them to the user near the top of your response:

1. **[Title]** — [creator, if verifiable] · [Directory] · [direct URL]
   *Take:* [one or two concrete principles] · *Don't copy:* [identifying feature]

Then one short **Design synthesis** paragraph ending in the design thesis. This is a report, not an approval gate.

## 3. Write the style brief

Create or update `design/STYLE.md` from `references/STYLE-TEMPLATE.md`. About one page, all values as tokens. **Each major decision (type, palette, layout, signature moment) cites the reference or product reason behind it.** A decision with no reason gets cut or justified.

**Type licensing:** fonts on Fonts In Use are usually commercial. Identify the *quality* wanted, then use a face the project can legally ship (Google Fonts, Fontshare, an already-licensed face, or a system stack). Record the substitution in the brief. Never declare a font family that isn't loaded.

**No default palette.** Derive colour from the product and references. Avoid the generic AI look unless the product justifies it: electric gradients, glow blobs, glassmorphism, neon accents, decorative grids, pill overload, identical rounded cards, giant gradient headlines, fake dashboard metrics.

## 4. Source and adapt components

Follow `references/COMPONENTS.md`. In short:

- Reuse what the project already has first.
- **Free sources only.** Never use a library whose site sells anything (Pro tiers, paid blocks or templates), even its free parts. Check before adding any source not listed in `COMPONENTS.md`.
- **React + Tailwind:** start with shadcn/ui. Reach for a specialist only when it fits the need: coss ui (more primitives), Animate UI (primitives with motion), Motion Primitives (micro-interactions), Componentry (animated components and blocks), Tremor (dashboards), Evil Charts or Bklit UI (charts), AI Elements (agent/AI UI), Rare UI (one signature moment). Page transitions: the native View Transitions API. Use as few libraries as possible. Verify current slugs and commands before running them; don't trust remembered ones.
- **Any other stack** (Vue, Svelte, plain HTML, single-file artifacts): treat those libraries as a behaviour spec only (states, keyboard, ARIA). Build with native elements or the stack's own primitives.
- Read every installed file. Swap hard-coded colour/type/radius/shadow/spacing for brief tokens; keep keyboard, focus and screen-reader behaviour; delete demo content and unneeded motion.
- Log third-party source in `design/COMPONENT-MAP.md` (component, source + slug, files, deps, licence, changes).

No component may still show its library's default look.

## 5. Compose like a designer

- Strong first viewport: clear proposition, one primary action.
- Hierarchy from scale, contrast, alignment and whitespace before decoration.
- Vary section composition as content changes; use cards only for grouped or independently actionable content.
- Imagery with a role and consistent ratios, no filler stock. Icons clarify; one family, one stroke weight.
- Mobile is its own designed layout.
- **Data-heavy UI:** precision over minimalism: aligned numerals, readable rows, clear status, filters, visible data freshness.
- **Marketing/editorial:** message leads; real proof; clear conversion path.

Design every state: hover, focus-visible, pressed, disabled, loading, empty, error, success. Errors sit by the field and say how to fix them. Destructive actions confirm. Motion explains cause or state, never loops for attention, and honours `prefers-reduced-motion`.

## 6. Check, then hand off

Run `references/QUALITY-GATE.md`. Don't claim a check you didn't run.

Hand-off, short and factual: what changed, the design thesis, components used and how they were adapted, file paths (`REFERENCES.md`, `STYLE.md`, `COMPONENT-MAP.md`), checks passed and checks not run. For design-only requests, deliver an implementation-ready spec, not a claim of built code.
