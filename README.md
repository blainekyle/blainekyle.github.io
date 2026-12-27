# blainekyle.github.io

[![Live Site](https://img.shields.io/badge/Live-blainekyle.github.io-0d1117?style=flat-square&logo=github)](https://blainekyle.github.io/)

Interactive repository catalog browser and bioluminescent particle canvas for **[@blainekyle](https://github.com/blainekyle)**.

Visit live: **[blainekyle.github.io](https://blainekyle.github.io/)**

---

## Architecture

- **Left-Edge `100vh` Grouped Fluid Magnification Dock**:
  - Organizes curated repositories into categorized sections with visual dividers (**Tools & Utilities**, **Gaming**, **IT/LMS Tools**, and **Experiments**, plus the `@blainekyle` profile overview), scaling base icon dimensions automatically so the entire dock always fits within `100vh`.
  - **Hover Label Reveal & Fisheye Physics**: Hovering anywhere on the dock smoothly widens the frosted-glass rail to reveal section headers, project labels, and `LIVE` badges simultaneously, while a frame-rate-independent raised-cosine magnification engine enlarges the focused icon, reveals its concise description, and adjusts surrounding items to stay within `100vh`.
  - **Zero-Flash Multi-Tier Catalog Sync**: Renders at frame zero from `localStorage` / built-in catalog metadata while revalidating against [`assets/catalog.json`](assets/catalog.json) (auto-synced by [`.github/workflows/sync-pinned.yml`](.github/workflows/sync-pinned.yml)) and the live GitHub REST API, with automatic icon discovery for new repositories.
- **Graphical GitHub `README.md` Iframe Viewer ([`readme-viewer.html`](readme-viewer.html))**:
  - Clicking any project opens a ~70% fullscreen frosted-obsidian viewer over the open canvas with the repository's `README.md` rendered in GitHub Dark Primer styling—including relative image & `<picture>` dark-mode rewriting via `raw.githubusercontent.com`, GFM tables, alerts, syntax-highlighted code blocks with copy buttons, anchor scrolling, and click-to-zoom screenshots.
  - Includes quick header actions (`Launch Live App ↗` for GitHub Pages deployments and `View on GitHub ↗`) alongside a top-right curly return arrow (`Esc`) that dismisses the viewer back to the interactive particle field.
- **Interactive Bioluminescent Canvas**: High-DPI HTML5 `<canvas>` particle field with pointer trail interpolation, click/touch radial bursts, and idle geometric constellation formation (`triangle`, `square`, `circle`, `cross`, `star`) that spins and disintegrates on wake.
