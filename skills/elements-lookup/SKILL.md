---
name: elements-lookup
description: >-
  Use when adding or reviewing UI patterns: tabs, tab system, modal, dialog, form, dropdown,
  select, menu, toast, table, accordion, checkbox, button, popover, keyboard, a11y, anti-pattern,
  skill tree, talent tree, mobile 3D, view in room, design-system lookup, or before PR ship checks.
  Look up Foundations Elements by name or alias, then fetch specs in batch via account MCP
  (not the x402 HTTP buyer skill).
---

# Elements lookup

Remote MCP server: `https://foundations.tensegrity.works/mcp` (OAuth / Foundations account).

This is the **account MCP** channel. It is not the x402 HTTP buyer skill at `/skills/foundations-elements/SKILL.md`. Outside agents pick one channel (wallet x402 or account MCP), not both required.

The tool names below are the platform contract (`packages/api-contract`). Public: `elements_kinds`, `elements_list`, `elements_search`, `elements_get`, `elements_index`, `elements_glyph`, `elements_machine`, `elements_compositions_search`, `elements_compositions_get`. Account: `personas_roster`, `personas_get`, `councils_run_guide`, `councils_run_submit`, `personas_findings_list`, `personas_findings_resolve`. `councils_run_submit` stores a run the caller already wrote. The server does not deliberate. Read `councils_run_guide` before the first submit. Operator tools (publish, stage, restore, blog write, `spells_*`, `franchises_*`, `research_*`) are not in this install.

## Phrase to search

| Utterance | Search q |
| --- | --- |
| tab system / tabs / settings tabs | tabs |
| modal / popup | dialog |
| confirm delete | alert-dialog |
| dropdown | select |
| menu button | dropdown-menu |
| toast / snackbar | toast |
| form / signup | form |
| skill tree / talent tree / perk tree / from these spells (progression) | skill-tree |
| bare spell / hotbar / put on my bar | action-bar |
| cast bar for spells | cast-bar |
| add 3D / product 3D | 3d-viewer |
| view in room / place in room | view-in-ar-button |

Put user content into slots. Do not invent a parallel primitive when a catalog match exists.

## Compose recipes

Success boundary: correct Element slug set + scaffold. Not full art or a playable engine scene.

### Skill tree from abilities/spells

1. `elements_search` `skill-tree` / `spell tree` / `talent tree` — **not** bare `spell`.
2. Prefer account MCP `elements_compositions_get` id `skill-tree-from-abilities` (thin `GET /compositions/skill-tree-from-abilities` free; full `.json` metered). On miss use: required `skill-tree`, `skill-tree-node`, `active-ability-node`, `passive-node`, `choice-node`, `multi-rank-node`, `prerequisite-edge`, `unspent-points-pip`, `point-budget-header`, `node-inspect-panel`. Optional: `skill-tree-canvas` only for large `panZoomCanvas` / mesh. Forbidden as the tree: `action-bar`, `cast-bar`.
3. Collect abilities `{ id, name, kind?, prereqs[], cost?, ranks?, iconUrl? }[]`. Default layout `columnGrid` or `indentedList` (DOM icons, one-axis scroll)—not pan/zoom for small branching trees.
4. Map nodes, emit table/edges/chrome, placeholder icons, scaffold; re-get antiPatterns before PR.

### 3D on a mobile page

1. Search `3d-viewer` and `view-in-ar-button` / `view in room`.
2. Prefer MCP `elements_compositions_get` id `mobile-product-3d` (or `view-in-room-only`). Thin free; full metered. On miss use required `3d-viewer`, `model-poster`, `model-load-progress`, `orbit-gesture`, `view-in-ar-button`, `ar-scene-shell`, `exit-ar-control`. Forbidden: `hotspot-beacon`, `world-anchored-label` as product hotspots; do not use `xr-session-button` as the primary View-in-room CTA.
3. Collect `{ modelUrl?, iosUrl?, posterUrl?, hotspots[], enableAr, pageSlot }`.
4. Compose viewer → `model-hotspot-marker` → AR chrome → exit; engine note; scaffold.

## Workflow

1. Call `elements_kinds` first if you need the kind map (0 credits).
2. Call `elements_search` with a name, slug, or alias before guessing a slug. Search returns briefs, never full spec bodies.
3. If search returns more than one hit, `elements_get` the top 1–3 and read `distinguishing` + `whenNotToUse` before scaffolding.
4. Call `elements_get` once with `terms` (up to 12) when you need multiple specs. Do not call it once per slug.
5. Use `term` on `elements_get` only for a single spec.
6. After scaffold and before PR, re-fetch antiPatterns/contract/checks and run `method: operate` checks in a real UI. Escape handlers in source are not a pass.
7. `elements_history` is Max entitlement only. Composition, machine, suggestedBehavior, glyphs, and history need Max — Starter/Pro do not include them.

## Empty good

If an antiPattern `good` is empty, treat it as incomplete; do not apply it as a fix.

## Do not

- Promise bulk export of the entire library.
- Treat paid HTTP x402 paths (`GET /mcp/elements/search`) as this MCP install — that channel is separate.
- Use Action Bar / Cast Bar as a skill tree, or Skill Tree for bare spell/hotbar HUD prompts.
