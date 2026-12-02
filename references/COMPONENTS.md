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

| Need | Source | Licence | Notes |
|---|---|---|---|
| Everyday primitives | [shadcn/ui](https://ui.shadcn.com/) | MIT | Default first stop. Respect configured style, aliases, icon library. |
| More primitives | [coss ui](https://coss.com/ui) | MIT | Formerly Origin UI. Use when shadcn/ui lacks a variant. |
| Primitives with motion | [Animate UI](https://animate-ui.com/) | MIT + Commons Clause | Animated takes on shadcn-style primitives. |
| Micro-interactions | [Motion Primitives](https://motion-primitives.com/) | MIT | Small, composable motion pieces (text effects, morphs, transitions). |
| Animated components + blocks | [Componentry](https://componentry.dev/) | MIT | Animated React components and blocks; shadcn registry (`@componentry/<name>`) or MCP. |
| Dashboards | [Tremor](https://www.tremor.so/) | Apache-2.0 | Dashboard and chart components; [blocks and templates](https://blocks.tremor.so/) are free too. |
| Charts | [Evil Charts](https://evilcharts.com/) | MIT | Animated charts on Recharts / ECharts, styled for shadcn/ui. Re-token colours to the brief. |
| Charts | [Bklit UI](https://bklit.com/docs/components) | MIT | 200+ charts (incl. candlestick, sankey, choropleth, live lines), theming guide, free [Studio](https://bklit.com/studio) editor for tuning a chart before copying it. React Native in beta. |
| AI / agent UI | [AI Elements](https://elements.ai-sdk.dev/) | Apache-2.0 | Chat, messages, tool calls, reasoning, sources. Built for the Vercel AI SDK. |
| Page / view transitions | [View Transitions API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API) | Native | No library needed; works in any stack. Feature-detect and fall back to an instant change. |
| Signature moment | [Rare UI](https://rareui.com/) | MIT + Commons Clause + attribution | At most one per page. Keep the required attribution. |

## Free sources only (hard rule)

Never install, copy from, or recommend a component source that sells anything: no Pro tier, paid blocks, paid templates, or "lifetime" plans, even if the component you want is in the free part. Before adding a new source, check its site and licence; if it has any paid offering, find a free alternative instead. Excluded for this reason: beUI, Kobra, Arc UI, BoardUI, affectUI, Bencho, Transitions.dev, React Bits, Magic UI, Aceternity UI.

Commons Clause licences are fine for using a component in a project; they only forbid reselling the library itself.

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

Don't add a dependency for an effect a few lines of CSS can do. Check licences and keep required notices. Never copy paid or proprietary source, and never use a source with any paid offering (see above).

## COMPONENT-MAP.md entry

```
## <Component>
- Source: <library> · <slug or URL>
- Files: <paths>
- Dependencies added: <packages or none>
- Licence: <licence + attribution note>
- Changes: <what was re-skinned, removed, or altered>
```
