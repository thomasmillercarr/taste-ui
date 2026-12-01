# Component sourcing

Libraries supply behaviour. `design/STYLE.md` supplies the look.

## Order

1. **Already in the project?** Reuse or extend it.
2. **Native element covers it?** (`<dialog>`, `<details>`, `<input type="date">`, CSS transitions.) Use it.
3. **Library component.** Compare at most 2–3 candidates per interaction, then decide.

Search by need, not novelty: "command menu with keyboard navigation", "sortable data table", "empty state with action", "drag-and-drop upload".

## React + Tailwind projects

Inspect `components.json`, the package manifest, lockfile and existing component folders first. Use the project's package runner.

| Source | Use for | Notes |
|---|---|---|
| [shadcn/ui](https://ui.shadcn.com/) | Everyday primitives: buttons, forms, menus, dialogs, tabs, tables | Default first stop. Respect configured style, aliases, icon library. |
| [beUI](https://beui.dev/) | Crafted interaction and micro-motion | Use its MCP tools if available; otherwise its shadcn registry. Read the component docs and every delivered file, including helpers. |
| [Rare UI](https://rareui.com/) | One expressive signature moment | Use sparingly, at most one per page unless the brief says otherwise. |

**Verify before running.** Check `npx shadcn@latest --help` for current subcommands, and confirm beUI / Rare UI slugs and install commands on their live pages. Do not run a slug from memory. Typical shape: `npx shadcn@latest add <name-or-registry-url>`.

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
