# TailGrids

> Tailwind UI blocks and dashboard sections for React or plain HTML.

| | |
|---|---|
| Tier | **recommended** |
| AI-readiness | **85/100** |
| Maintainer | TailGrids |
| Platforms | web |
| Frameworks | react, any |
| Styling | tailwind |
| Install | CLI copies component source into your repo (requires: tailwind, bundler) |
| Good for | marketing, dashboard; shapes: marketing-site, app-dashboard |
| Dark mode / RTL | yes / not detected |
| Package size (unpacked) | 393 KB |
| License | MIT |
| Last activity | 2026-12-01 |
| Docs | https://tailgrids.com |
| Source | https://github.com/TailGrids/tailgrids |

## Public usage & feedback
Numbers as reported by each source on 2026-12-07; nothing is estimated.

| Signal | Value | Source |
|---|---|---|
| GitHub stars | 1.7k | GitHub API (TailGrids/tailgrids) |
| GitHub forks | 137 | GitHub API |
| Contributors (incl. anonymous) | 11 | GitHub API |
| Issues closed / open | 22 / 0 (100% closed) | GitHub API |
| npm weekly downloads | 538 | npm (`@tailgrids/cli` 1.5.1) |

## AI resources (use these first)
- **llms.txt:** https://tailgrids.com/llms.txt
- **MCP server:**
  - npm package `@tailgrids/mcp`
    ```json
    {"mcpServers":{"tailgrids":{"command":"npx","args":["-y","@tailgrids/mcp"]}}}
    ```
  - in-repo package: https://github.com/TailGrids/tailgrids/tree/HEAD/packages/mcp-extension (see its README for setup)
- **Design tokens:** https://github.com/TailGrids/tailgrids/blob/HEAD/packages/cli/src/migrate/tokens.ts
- **Agent/contributor docs in repo:** https://github.com/TailGrids/tailgrids/blob/HEAD/AGENTS.md

## Consider an alternative if
- the project does not use (or cannot add) Tailwind CSS.
- you need a no-build page (plain HTML from a CDN). This needs a bundler.

_Generated guide (no hand-written guide yet). Prefer the official llms.txt / MCP server for exact setup._

## Install
```bash
npm install @tailgrids/cli
```
Then follow the framework setup in the official getting-started guide: https://tailgrids.com

## Agent tips
- Read https://tailgrids.com/llms.txt first. It indexes the official docs in markdown.
- Connect the MCP server listed above before writing code, and use it to look up components and props.
- Design tokens live in the repo (e.g. `packages/cli/src/migrate/tokens.ts`). Map brand colours and type onto these rather than hard-coding values.
- Use the system's own layout, form and feedback components before adding third-party UI libraries.

## Build checklist (any system)
1. **Install & provider:** follow the install section exactly for the detected framework and version.
2. **Brand → tokens:** set primary/neutral colours, radius, font family and density through the system's theme/tokens API, once, at the root. No hard-coded hex values in components.
3. **App shell first:** build navigation, header and page layout from the system's shell/layout components.
4. **Screens from components:** map each screen of the product idea to existing components and patterns (tables, forms, dialogs, empty states). Only write a custom component when nothing fits, and build it from the system's primitives and tokens.
5. **States:** loading, empty, error and success states for every data view, using the system's skeleton/alert/toast components.
6. **Accessibility:** keep the system's semantics (labels, roles, focus management); check keyboard navigation and colour contrast after theming.
7. **Dark mode & responsiveness:** enable the system's colour-scheme support; check at phone and desktop widths.
8. **Verify:** run the app, click through every screen, fix console errors and type errors.

## Score breakdown
| Capability | Points |
|---|---|
| Official MCP server (agent can query components/docs live) | 20/20 |
| llms.txt on the docs site | 15/15 |
| llms-full.txt (whole docs as one markdown file) | 0/5 |
| Machine-readable design tokens in the repo | 15/15 |
| Typed component API (TypeScript / Swift / Kotlin / Dart / C#) | 10/10 |
| Registry / CLI install of component source (e.g. shadcn registry) | 10/10 |
| Agent docs: skills shipped in the package, or AGENTS.md / CLAUDE.md / cursor rules in the repo | 5/5 |
| Storybook / live, inspectable examples | 0/5 |
| Figma Code Connect (design ↔ code mapping) | 0/5 |
| Accessibility guidance shipped with the source | 5/5 |
| Dedicated documentation site | 5/5 |

Quality gate: activity **active**; traction via stars.

_Data refreshed 2026-12-07. Agent-readable source: https://designrr.vercel.app/systems/tailgrids.md_
