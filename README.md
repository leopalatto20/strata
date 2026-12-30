<div align="center">
  <img src="assets/logo.png" width="128" height="128" alt="Strata logo">
  <h1>Strata</h1>
  <p><strong>Explore any Git repository as a living isometric 3D city.</strong></p>
  <p>Built in Blood · Treemap Districts · Time-Travel Scrubber · Co-Change Sky Arcs</p>
</div>

---

Point Strata at any local Git repository and watch its history unfold as an interactive 3D skyline. Directories form stable treemap districts, files rise as buildings scaled by line count and Tree-Sitter AST complexity, and every commit animates the city as you scrub through time.

## Features

- **Four City Lenses**
  - **Churn Fire** — molten-to-obsidian heat map of recent file activity
  - **Language** — color-coded by source language
  - **Authors** — primary ownership and multi-author contention
  - **Clusters** — deterministic k-means grouping over churn, LOC, coupling, and author count
- **Time-Travel Scrubber** — play/pause commit history with adjustable speed, an activity sparkline, and a rolling-number HUD
- **Co-Change Sky Arcs** — glowing isometric Bézier arcs linking files that frequently change together
- **Jump Palette & File Inspector** — fuzzy-search files, districts, authors, and commits with spring camera fly-to, and click any building to inspect its commit timeline and syntax-highlighted diffs

## Controls

| Input | Action |
| :--- | :--- |
| `Drag` | Pan camera |
| `Scroll` | Zoom toward cursor |
| `Click` | Select building (opens inspector) or focus district |
| `Space` | Play / pause timeline |
| `←` / `→` | Step one commit back / forward |
| `⌘K` / `Ctrl+K` | Open fuzzy jump palette |
| `A` | Toggle persistent co-change sky arcs |
| `F` | Fit camera to the whole city |
| `Esc` | Clear focus & close inspector |

## Quick Start

Requires the Blood toolchain (`0.0.26`).

```sh
# Run directly on the current repo (or pass any local repo path)
blood run -- /path/to/repo

# Build a release binary
blood build --release -o strata
./strata /path/to/repo

# Run tests
blood test
```

---

<p align="center"><sub>A quick side project created in <a href="https://t3.codes">T3 Code</a>.</sub></p>
