# taste-ui

A Claude Code skill for building frontend interfaces with taste: it researches three real visual references (Fonts In Use, Are.na, SiteInspire), writes a one-page style brief, then sources component behaviour from shadcn/ui and specialist libraries (Kobra, Arc UI, BoardUI, Evil Charts, affectUI, beUI, Bencho, Transitions.dev, Rare UI) and re-skins it to that brief.

**Source the behaviour; author the visual language.**

## Install

```sh
git clone https://github.com/thomasmillercarr/taste-ui ~/.claude/skills/taste-ui
```

## Files

- `SKILL.md` — the workflow (mode check → research → style brief → components → compose → quality gate)
- `references/RESEARCH.md` — reference research and access fallbacks
- `references/REFERENCE-REPORT-TEMPLATE.md` — `design/REFERENCES.md` template
- `references/STYLE-TEMPLATE.md` — `design/STYLE.md` template
- `references/COMPONENTS.md` — component sourcing and adaptation, incl. non-React stacks
- `references/QUALITY-GATE.md` — pre-handoff checklist with concrete thresholds
