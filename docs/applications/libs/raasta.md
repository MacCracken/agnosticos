# Raasta

> **Raasta** (Hindi: path/road) — Navigation and pathfinding library

- **Repository**: [github.com/MacCracken/raasta](https://github.com/MacCracken/raasta)
- **License**: GPL-3.0-only
- **Status**: Stable - See Repo
- **Language**: Cyrius since 2.0.0 (2026-12-27), the port of the Rust crate 1.1.0

See the [libs registry](README.md) for the full catalog and dependency context.

---

## What It Does

- Grid searches: A* with cell costs, jump points, Theta* for straight ways at any angle, flow fields for many agents with
  one goal, D* Lite for a map that changes on the way, HPA* for large maps
- Navigation meshes: baking, search, path smoothing, tiles and layers
- Steering, obstacle avoidance (RVO / ORCA), formations and crowds
- The same answers to the bit on x86_64, aarch64 and Windows
- Beside other libraries, since 2.1.0: conversions for impetus, jantu and pavan; and for programs that have impetus's bodies, meshes round them, and
  agents and crowds that walk as bodies

## Consumers

- **kiran** — Game engine (entity navigation, AI movement)
- **joshua** — Game manager (NPC navigation and patrol routes)

## Architecture

- Flat library, `dist/raasta.cyr`; `dist/raasta-parallel.cyr` is the same with batches on several threads
- `dist/raasta-physics.cyr` goes beside either: the bridge to impetus's 3D bundle, which nobody else needs
- Built on hisab for its vector records and exact orientation test. A program names hisab first in its manifest
