# Style brief — [Project]

> One page. Tokens, not one-off values. Every **Why** cites a reference (#1–3 from REFERENCES.md) or a product reason.

## Thesis
[One sentence: the intended feeling and why it fits this product.]

**Feels:** [3–5 precise adjectives] · **Must not feel:** [the failure mode]

## Colour
| Token | HEX | Role | Contrast intent |
|---|---|---|---|
| `--bg` | | Page | — |
| `--surface` | | Raised surfaces | — |
| `--text` | | Body text | ≥ 4.5:1 on bg + surface |
| `--text-muted` | | Secondary text | ≥ 4.5:1 on bg |
| `--border` | | Dividers, inputs | ≥ 3:1 where it marks a control |
| `--primary` | | Main action | ≥ 3:1 vs bg; label ≥ 4.5:1 on it |
| `--accent` | | One restrained accent | |
| `--danger` / `--success` | | Status (never colour alone) | |

Dark mode: [yes, with values / no, and why].
**Why:**

## Typography
| Role | Face (as shipped) | Wanted quality / reference | Weights | Size / line-height / tracking |
|---|---|---|---|---|
| Display | | | | |
| Text / UI | | | | |
| Mono / numerals (optional) | | | | |

Scale: [e.g. 12 / 14 / 16 / 20 / 28 / 40 / 64]. Licence/source: [Google Fonts / Fontshare / licensed / system].
**Why:**

## Layout
Content width · grid and columns · section rhythm (spacing scale) · alignment rules · what changes at 375 / 768 / 1440.
**Why:**

## Shape and depth
Radius scale and where each is used · border use · shadow levels (or none) · surface hierarchy.

## Imagery
Subject · crop · light · texture · ratios · illustration rules (or "no imagery" and why).

## Motion
Durations · easing · what animates (state change, causality) · what never animates · reduced-motion fallback.

## Signature moment
[The one memorable decision, where it appears, and its reason.]
**Why:**

## Components
- **Button:** sizes, variants, states
- **Input:** label position, error placement, focus treatment
- **Card / list / table:** when each is used, density, row height
- **Navigation:**
- **Modal / sheet:**
- **Data viz (if any):**
