# Quality gate

Run what's available. In the hand-off, list each check as **passed**, **failed (fixed)**, or **not run (reason)**.

## Build
- [ ] Formatter, lint, typecheck, tests, build: all clean
- [ ] No unused packages, debug output, placeholder copy or dead code

## Render (real browser)
- [ ] Inspected at **375**, **768** and **1440** px wide
- [ ] No horizontal scroll at 375 px
- [ ] **200% zoom**: no clipped or overlapping text
- [ ] Long content (long names, empty strings, many rows) wraps or truncates cleanly
- [ ] No broken images; no layout shift as fonts and images load
- [ ] Declared fonts actually load (check computed font-family / network)
- [ ] Console: no errors. Network: no failed requests

## Accessibility
- [ ] Text contrast **≥ 4.5:1**; large text (≥ 24 px, or ≥ 18.66 px bold) **≥ 3:1**
- [ ] UI components and focus indicators **≥ 3:1** against adjacent colours
- [ ] Touch targets **≥ 44 × 44 px** (24 × 24 minimum with spacing for dense desktop UI)
- [ ] Full keyboard path: logical tab order, visible focus-visible, Esc closes overlays, focus returns
- [ ] Every input has a label; every icon-only button has an accessible name
- [ ] Status never shown by colour alone
- [ ] `prefers-reduced-motion: reduce` removes non-essential motion
- [ ] Semantic landmarks and heading order

## States
- [ ] Hover, focus-visible, pressed, disabled, loading, empty, error, success, as relevant
- [ ] Errors sit next to their field and say how to fix
- [ ] Destructive actions confirm

## Design integrity
- [ ] Every colour, size, radius and shadow comes from a STYLE.md token
- [ ] No component still shows its library's default look
- [ ] Primary action is unmistakable; nothing else competes with it
- [ ] None of the generic AI look slipped in without a stated reason
- [ ] Each major STYLE.md decision has its **Why** filled in
