# Zugot

> **Zugot** (Hebrew: זוּגוֹת — pairs, as in the paired creatures that entered the ark) — Recipe repository

| Field | Value |
|-------|-------|
| Status | Active — live recipe counts in zugot's [README](https://github.com/MacCracken/zugot#recipe-categories); community recipes live in the separate bazaar repo |
| Repository | [MacCracken/zugot](https://github.com/MacCracken/zugot) |
| Type | Recipe database (`.cyml` files in TOML syntax; versioned releases, not a code crate) |
| License | GPL-3.0-only |

---

## What It Does

Zugot is the package database for AGNOS. Every package that can be built or installed — from the C library to the desktop compositor to the science crates — has a recipe here. Recipes are `.cyml` files (TOML syntax) defining source, dependencies, build steps, and security hardening flags.

Each recipe is a *zug* — a matched pair of definition and source. Without zugot, ark is an empty vessel.

## Consumers

- **[ark](../../applications/libs/ark.md)** — Package manager (installs from recipes)
- **[nous](../../applications/libs/nous.md)** — Resolver (reads dependency graphs from recipes)
- **[takumi](../../applications/libs/takumi.md)** — Build system (executes build steps from recipes)
- **[mela](../../applications/libs/mela.md)** — Marketplace (distributes marketplace packages)

## Structure

```
zugot/
├── base/          — LFS toolchain, kernel, core libs
├── desktops/      — Mesa, Wayland, PipeWire, GTK/Qt, X11 libs, codecs, fonts
├── marketplace/   — AGNOS crates + consumer apps
├── ai/            — CUDA, ONNX, PyTorch, whisper, llama.cpp
├── edge/          — fleet management, IoT, minimal profile
├── network/       — nftables, iproute2, wireless
├── browser/       — Firefox, Chromium and others
├── python/        — CPython versions
├── database/      — PostgreSQL, Redis, pgvector
├── sandbox/       — AGNOS sandbox images
└── build-order.txt — 225 packages in dependency order
```

**Totals**: 10 categories; per-category and total recipe counts live in zugot's README (they drifted here). Community recipes live in the separate bazaar repo.

## Recipe Format

```toml
[package]
name = "example"
version = "1.0.0"
description = "Example — one-line description"
license = "GPL-3.0-only"
groups = ["category"]

[source]
github_release = "MacCracken/example"
release_asset = "example-*-linux-amd64.tar.gz"
sha256 = "abc123..."

[depends]
runtime = ["glibc"]
build = ["rust"]

[build]
make = "cargo build --release"
check = "cargo test"
install = "cp target/release/example $PKG/usr/bin/"

[security]
hardening = ["pie", "fullrelro", "fortify", "stackprotector", "bindnow"]
```

## Build Order

`build-order.txt` contains 225 packages in dependency-sorted order for building the complete base + desktop system from source. This is the self-hosting critical path — AGNOS builds AGNOS using these recipes in this order.

## Architecture: The Three Arks

Three meanings of "ark" converge in the AGNOS package system:

1. **Noah's Ark** — zugot (the pairs) preserves the knowledge of how to build every package so the system can be rebuilt after any disruption
2. **Ark of the Covenant** — the OS is the vessel built to hold intelligence
3. **ark** (the package manager) — the tool that carries zugot and assembles the world

## Relationship to Other Subsystems

```
zugot (recipes — the what and how)
  ↓ consumed by
nous (resolver — the dependency graph)
  ↓ feeds
ark (package manager — the install plan)
  ↓ delegates to
takumi (build system — the actual build)
  ↓ verified by
sigil (trust — package signing)
  ↓ distributed via
mela (marketplace — discovery and access)
```

## Key Design Decisions

- **Recipes live separate from tools** — zugot is the database, ark/nous/takumi are the tools. Like how PKGBUILDs don't live in the pacman repo.
- **TOML format** — human-readable, parseable, versionable in git.
- **SHA256 required** — every source must have a verified hash. Placeholder with `# TODO` only for unreleased packages.
- **Security hardening mandatory** — every recipe specifies hardening flags. No package ships without PIE, RELRO, FORTIFY at minimum.
- **License audit enforced** — every recipe must use SPDX `-only` suffix. Verified against actual repo LICENSE files.

---

See also: [Philosophy](../../philosophy.md) (the *Three Arks* section this link used to anchor no longer exists there)
