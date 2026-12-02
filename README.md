# taste-ui

A Claude Code skill for building frontend interfaces with taste: it researches three real visual references (Fonts In Use, SiteInspire, Hoverstat.es), writes a one-page style brief, then sources component behaviour from shadcn/ui and free, open-source specialist libraries (coss ui, Animate UI, Motion Primitives, Componentry, Tremor, Evil Charts, Bklit UI, AI Elements, Rare UI) and re-skins it to that brief. Sources with any paid tier are excluded.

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
