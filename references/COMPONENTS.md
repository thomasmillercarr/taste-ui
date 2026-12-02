# Component sourcing

Libraries supply behaviour. `design/STYLE.md` supplies the look.

## Order

1. **Already in the project?** Reuse or extend it.
2. **Native element covers it?** (`<dialog>`, `<details>`, `<input type="date">`, CSS transitions.) Use it.
3. **Library component.** Compare at most 2–3 candidates per interaction, then decide.

Search by need, not novelty: "command menu with keyboard navigation", "sortable data table", "empty state with action", "drag-and-drop upload".

## React + Tailwind projects

Inspect `components.json`, the package manifest, lockfile and existing component folders first. Use the project's package runner.

Pick by need. Start at shadcn/ui and only reach further when it doesn't solve the behaviour.

| Need | Source | What it is | Notes |
|---|---|---|---|
| Everyday primitives | [shadcn/ui](https://ui.shadcn.com/) | Buttons, forms, menus, dialogs, tabs, tables | Default first stop. Respect configured style, aliases, icon library. |
| Primitives with motion | [Kobra](https://kobra.systems/) | 120+ shadcn/ui-compatible components with motion and accessibility | Drop-in upgrade when a shadcn primitive needs crafted motion. Free + Pro. |
| Primitives + rich blocks | [Arc UI](https://uiarc.dev/) | 259 animated components, 133 blocks; shadcn CLI or MCP | Core set free; advanced charts and blocks are Pro. |
| Dashboards | [BoardUI](https://www.boardui.com/) | React design system for dashboards: 105 components, 19 charts, tokens, Figma kit | React 19, Tailwind v4, React Aria, TanStack Table. Free + Pro. It's a whole system: use it as the base or not at all, don't mix piecemeal into another system. |
| Charts | [Evil Charts](https://evilcharts.com/) | Animated chart components on Recharts / ECharts, styled for shadcn/ui | Copy-paste source, open on GitHub. Re-token colours to the brief. |
| AI / agent UI | [affectUI](https://www.affectui.com/) | Components for agent runs, tool calls, approvals, chat | 75 free, rest Pro. |
| Micro-interactions | [beUI](https://beui.dev/) | Crafted animated components | Use its MCP tools if available; otherwise its shadcn registry. Read the docs and every delivered file, including helpers. |
| Micro-interactions | [Bencho](https://bencho.dev/) | Interactive components (drag, swipe, sliders, counters), UI sounds, MCP | Free + Pro. Sounds off by default; never autoplay. |
| Transitions | [Transitions.dev](https://transitions.dev/) | 48+ UI transitions in React or HTML/CSS, plus a motion skill | Also works for non-React stacks via HTML/CSS. Free + Pro. |
| Signature moment | [Rare UI](https://rareui.com/) | Expressive, unusual animated components | At most one per page unless the brief says otherwise. |

**Pro tiers:** most of these sell paid components. Use a Pro component only if the user confirms they own it. Otherwise pick a free one or build it.

**Don't stack libraries.** One page should draw from as few sources as possible. Every added library is another default look to re-skin and another dependency set to maintain.

**Verify before running.** Check `npx shadcn@latest --help` for current subcommands, and confirm each library's slugs and install commands on its live docs page. Do not run a slug from memory. Typical shape: `npx shadcn@latest add <name-or-registry-url>`.

## Other stacks (Vue, Svelte, Astro, plain HTML, single-file artifacts)

Don't force React in. Read the chosen library component as a **behaviour spec**: states, keyboard map, focus handling, ARIA roles. Then implement it with native elements or the stack's own primitives (e.g. Radix-equivalent ports, Headless UI, Melt UI, Bits UI) if the project already uses them.

## Adapting (required)

Before editing, read every file and understand: props and state, keyboard and focus behaviour, ARIA, responsive behaviour, all states, animation and timers, reduced-motion handling, dependencies, assumed theme tokens.

Then:
1. Replace hard-coded colour, type, radius, border, shadow and spacing with brief tokens.
2. Keep keyboard, focus and screen-reader behaviour intact.
3. Delete demo content, unused helpers and motion that doesn't serve the product.
4. Match the codebase's naming, file placement and import aliases.
5. Use shared variants and sizes, not one-off styles per instance.

Don't add a dependency for an effect a few lines of CSS can do. Check licences and keep required notices. Never copy paid or proprietary source.

## COMPONENT-MAP.md entry

```
## <Component>
- Source: <library> · <slug or URL>
- Files: <paths>
- Dependencies added: <packages or none>
- Licence: <licence + attribution note>
- Changes: <what was re-skinned, removed, or altered>
```
