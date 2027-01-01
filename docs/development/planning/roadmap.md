# Application Development Roadmap

> **Status**: Active | **Last Updated**: 2026-05-09 (status cells re-checked against the live repos 2026-09-27; the planning ledger, [`README.md`](README.md), is newer and wins where they differ)
>
> Future first-party applications planned for the AGNOS ecosystem.
> All follow the [First-Party Standards](../first-party/first-party-standards.md).
> Released applications are documented in [docs/applications/](../../applications/).
> Shared crates: [shared-crates.md](shared-crates.md) — count and v1.0+ subset live there (counts omitted here to avoid drift; refresh via shared-crates.md).
> Monolith extraction: [monolith-extraction.md](../../archive/monolith-extraction.md) (archived 2026-05-12).

---

## Priority 0 — Active Development

### Sahifa + Scriba — PDF / Document Suite

| Field | Value |
|-------|-------|
| Status | ~~**P0 — Design complete, ready to scaffold**~~ — never scaffolded: no `sahifa` or `scriba` repo exists (GitHub listing, 2026-09-27); the planning ledger holds the suite IDEA-ONLY |
| Engine | **sahifa** (صحيفة — page/document) — PDF engine, GPL-3.0-only |
| GUI | **scriba** (Latin: scribe) — desktop app, AGPL-3.0-only |
| Spec | [pdf-suite.md](pdf-suite.md) |

7 feature areas from real Acrobat Pro user: editing, AI assistant, conversion, security/redaction, e-signatures/forms, scan/OCR, document comparison.

---

## Priority 1 — Essential Desktop (needed for daily-driver OS)

---

### Email Client

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 1 — critical for desktop completeness |

**Why first-party**: Smart compose, priority inbox, thread summarization, phishing detection (aegis/phylax integration), auto-categorization.

**Scope**: Local-first, privacy-respecting, IMAP/SMTP. AI features via hoosh.

**Effort**: High

---

### File Manager

| Field | Value |
|-------|-------|
| Project | **crab** 🦀 (mascot: Bueller) — `~/Repos/crab` (scaffolded at v0.1.0; live version in [`shared-crates.md`](shared-crates.md)) |
| Status | **Shipping** — dual-pane on the dhancha/setu desktop stack; it browses, writes and previews, and ran as a real client window on agnos iron 2026-08-03. The AI-native organization below is still a design target, and there is no trash path yet |
| Priority | 1 — ship before beta |

**Why first-party**: Semantic file finding via RAG, duplicate detection, auto-tagging by content, predictive organization — another **view onto daimon's vector store** (files-as-memory, sibling to mneme's notes-as-memory), not app-with-bolted-on-AI.

**Scope**: Dual-pane GUI, thumbnail preview, batch rename. AI via the daimon vector store.

**Interim (retired)**: yazi (Rust TUI) + Thunar (GTK) were the stopgap; **crab** is the sovereign replacement — a sea-arthropod parity on KDE's Dolphin, wearing Rust's own mascot (Ferris) while it replaces the Rust interim. yazi stays bazaar-installable but is no longer the file-manager path.

---

### Web Browser

| Field | Value |
|-------|-------|
| Project | **voyager** — `~/Repos/voyager` (begun 2026-12-31; live version in [`shared-crates.md`](shared-crates.md)) |
| Status | **In development** — reads pages, on Linux and on agnos in QEMU. No scripts, forms, SVG or grid yet |
| Priority | 1 — needed for daily work |

**Why first-party**: an engine of our own, and the program that shows what AGNOS still lacks for one. It found on its first day that no program over the stdlib or sandhi finds a host by its name on AGNOS.

**Scope**: HTML, CSS, layout, painting, and later JavaScript in an engine of its own. Video and sound come through tarang, once that is ported. Milestones to 1.0.0: [its roadmap](https://github.com/MacCracken/voyager/blob/main/docs/development/roadmap.md).

**Until then**: Firefox and seven others have recipes in zugot (`browser/`), for Linux.

---

### Backup Manager

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 1 — data safety non-negotiable |

**Why first-party**: Priority-based restore, anomaly detection, smart scheduling. OS-level LUKS/dm-verity integration.

**Scope**: Incremental, encrypted, local + remote (SSH, S3-compatible).

---

## Priority 2 — Strong Utility (significant daily value)

### Murti — Model-Load Seam (idea-only, no repo)

| Field | Value |
|-------|-------|
| Status | **No repo.** The pre-pivot **Rust** scaffold (0.1.0, untouched since 2026-04-29) was **deleted** from GitHub and the local clone on 2026-11-10. The planning ledger holds murti IDEA-ONLY — do not scaffold a Cyrius repo. |
| Priority | Deferred / demand-gated — the seam is prototyped inside hoosh and becomes a repo only when a second consumer needs it outside hoosh |
| Spec | [murti.md](murti.md) |

The Rust-era plan was to pull model lifecycle out of ifran into a broker over 15 external inference backends, as an Ollama replacement. That plan is dead: AGNOS runs inference on its own kernels (rosnet f64, tentib ternary), and hoosh has served packed tentib models in its own process since 2.11.0 (hoosh ADR-014). What remains is a thin load → place → dispatch → pool seam, specified in [murti.md](murti.md).

---

### Tanur — Desktop LLM Studio

| Field | Value |
|-------|-------|
| Status | Scaffolded — 0.1.0 (a pre-pivot **Rust** scaffold, untouched since 2026-04-29; the planning ledger holds tanur IDEA-ONLY — advance puka instead) |
| Priority | 2 — desktop GUI for ifran |
| Spec | [tanur.md](tanur.md) |

Native GUI client for ifran. Connects over Unix socket. LM Studio replacement.

---

### Disk Analyzer

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 2 |

AI cleanup suggestions, safe-delete confidence scoring, treemap visualization, duplicate finder.

---

### Network Manager GUI

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 2 |

Visual WiFi/Ethernet/VPN management, firewall rule editor, bandwidth monitoring. Deep nftables + aegis integration.

**Interim**: nm-applet recipe shipping.

---

### Log Viewer

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 2 |

Aggregates journald + daimon audit + phylax findings + agent logs. Pattern detection, anomaly highlighting, root cause suggestions via hoosh.

---

### Dhara — Self-Hosted Media Streaming Server

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 2 — Plex/Jellyfin replacement |
| Spec | [dhara.md](../../applications/dhara.md) |

Self-hosted media server for music, video, and photos. Built on tarang (transcoding), ai-hwaccel (GPU encode), hoosh (NL search, recommendations, auto-tagging). HLS/DASH adaptive streaming, DLNA/UPnP, Subsonic API compatibility. Jalwa as native client. Multi-user with per-user libraries and parental controls.

**Prerequisites**: tarang v1.0+ (transcoding pipeline), ai-hwaccel (hardware encoder detection).

---

### RSS / Feed Reader

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 2 |

Article summarization, topic clustering, priority sorting, daily briefing via hoosh. Pairs with Mneme.

---

## Priority 3 — Developer & Power User Tools

### Database Browser

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 3 |

NL-to-SQL, query plan explanation, index suggestions. GUI for SQLite, PostgreSQL, Redis.

---

### API Client

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 3 |

HTTP client with request builder, collections, environments. Ships with daimon/hoosh API as built-in collection.

---

### Terminal Multiplexer

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 3 |

Session suggestions, command prediction, context-aware shell history. Native agnoshi integration. tmux/zellij alternative.

---

### Presentation Tool

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 3 |

NL-to-slides, auto-layout, speaker notes generation, image suggestions via rasa.

---

### Live Streaming / Broadcast Studio

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 3 |

AI scene switching, real-time chat moderation, stream health monitoring. Built on aethersafta (compositing), tarang (encoding), ai-hwaccel (GPU detection).

**Prerequisites**: aethersafta v0.8.0+ (RTMP/SRT output).

---

## Priority 4 — Creative & Interactive

### 3D Modeler / CAD

| Field | Value |
|-------|-------|
| Status | In development as **katachi** — 0.7.0 released 2026-12-30; first consumer cyrius-mine-cart |
| Priority | 4 |
| Spec | `katachi/docs/development/plan.md` |

Text-to-3D, parametric suggestions, topology optimization. Very High effort. The plan covers models as code with parameters; it leaves out CAD exchange and topology optimization.

---

### Font Manager

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 4 |

Font pairing suggestions, similarity search, mood/style classification. Low effort.

---

### Color Picker / Palette Generator

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 4 |

Auto-generate palettes from images, accessibility contrast checker, mood-based generation. Low effort.

---

### Joshua — Game Manager & Simulation Core

| Field | Value |
|-------|-------|
| Status | Scaffolded — 0.1.0 (a pre-pivot **Rust** scaffold, untouched since 2026-04-02; the planning ledger holds joshua IDEA-ONLY) |
| Priority | 4 |
| Spec | [joshua.md](joshua.md) |

AI-native game manager. NPCs are daimon agents with LLM brains. Headless simulation mode. Sits on kiran (engine) + impetus (physics). Very High effort but built on existing crates.

---

## Priority 5 — Communication & Collaboration

### Chat / Messaging

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 5 |

Agent-to-human and human-to-human with PQC encryption. Leverages federation module and pubsub broker.

---

### Video Conferencing

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 5 |

Real-time transcription, meeting summarization, action item extraction via hoosh. Very High effort.

---

## Priority 6 — Future / Exploratory

### Voice Assistant Shell (Vansh)

| Field | Value |
|-------|-------|
| Status | Started 2026-12-22 ([`vansh`](https://github.com/MacCracken/vansh) 0.1.0) |
| Priority | 6 |

TTS/STT voice interface for agnoshi. Already in named subsystems. The first version is the talk loop without a
microphone: it recognises four generated sounds and answers in words. A live microphone is next
([`talk-loop.md`](talk-loop.md)); recognising speech needs an engine that does not exist in Cyrius yet.

---

### IoT Dashboard

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 6 |

Visual management for edge fleet beyond Nazar's system focus.

---

### AI Training Studio

| Field | Value |
|-------|-------|
| Status | Planned |
| Priority | 6 |

Visual fine-tuning and dataset management. GUI on ifran/finetune APIs.

---

## Monolith Extraction — COMPLETE (2026-04-01)

The monolith is fully dismantled. `userland/agent-runtime/`, `userland/ai-shell/`, `userland/llm-gateway/`, and `userland/desktop-environment/` have been removed from the workspace. All code lives in standalone repos.

### Standalone Repos (extracted this session)

| Crate | From | Tests |
|-------|------|-------|
| **aethersafha** | desktop-environment/ | 785 |
| **agnoshi** | ai-shell/ | 736 |
| **sigil** 1.0.0 | agent-runtime/sigil/ + integrity + trust | 142 |
| **ark** | agent-runtime/ark/ | 71 |
| **nous** | agent-runtime/nous.rs | 57 |
| **takumi** | agent-runtime/takumi.rs | 57 |
| **argonaut** | agent-runtime/argonaut/ | 148 |
| **aegis** | agent-runtime/aegis.rs | 55 |
| **agnova** | agent-runtime/agnova/ | 104 |
| **mela** | agent-runtime/marketplace/ | 204 |
| **seema** | agent-runtime/edge/ | 135 |
| **samay** | agent-runtime/scheduler.rs | 53 |

### Absorptions (existing crates grew)

| Target | Absorbed | Version |
|--------|----------|---------|
| **bote** | MCP hosting types + registry | 0.90.0 |
| **kavach** | sandbox_mod runtime modules | 2.0.0 |
| **t-ron** | safety module (injection, circuit breaker, policy) | 0.90.0 |

### Already Standalone (prior work)

hoosh (1.1.0), kavach (2.0.0), majra, libro, bote (0.90.0), szal, agnosai, ai-hwaccel, agnosys, phylax, t-ron, daimon

### Crypto/Trust Architecture

**Sigil owns all AGNOS crypto and trust** (1.0.0 stable). PQC is a post-v1.0 feature on sigil — no separate crate. AGNOS sigil = OS-level trust. SY sy-crypto = agent-side session crypto. ⚠ *As of this extraction record (2026-04-01). The split still stands; two facts moved since: sigil shipped post-quantum signing (ML-DSA-65, default-on since sigil 3.7.6) inside itself, as planned; and SecureYeoman 0.5.0 (2026-04-18) folded `sy-crypto` into `sy-core` as its `crypto` module. This section supersedes the Rust-era note committed at `.claude/projects/-home-macro-Repos-agnosticos/memory/project_crypto_boundary.md` (2026-09-28).*

### Remaining workspace members

| Directory | Crate | Status |
|-----------|-------|--------|
| `examples/` | — | Workspace examples (depends on agnostik + agnosys via git deps) |

All subsystem code extracted. agnostik (0.90.0), agnosys (0.51.0), and shakti (0.1.0) are standalone repos.

### Open items

None — all extraction items resolved.

---

## Recent Shared Crate Additions (2026-03-31)

New library crates scaffolded — these support future apps and deepen the science/culture stack:

| Crate | Domain | Key Consumers |
|-------|--------|---------------|
| **mastishk** | Neuroscience — neurotransmitters, sleep, HPA, DMN | bhava v2.0, bodh, joshua |
| **rasayan** | Biochemistry — enzyme kinetics, metabolism, membrane transport | mastishk, sharira, jivanu |
| **varna** _(1.0.0)_ | Multilingual language — phonemes, scripts, grammar | shabda, shabdakosh, sankhya |
| **itihas** _(1.0.1)_ | World history — civilizations, eras, events, calendars | sankhya, avatara, joshua |
| **avatara** _(1.0.1)_ | Divine archetypes — mythological personality templates | bhava v2.0, joshua, kiran |

Planned (demand-gated, see [main roadmap](../roadmap.md)):
- Geography/GIS, Music theory, Typography/fonts, Nutrition, Economics/finance

---

## Notes

Released applications are documented in [docs/applications/](../../applications/).
Library crates are documented in [docs/applications/libs/](../../applications/libs/).

- All apps follow [First-Party Standards](../first-party/first-party-standards.md)
- Priority 1 items before beta
- Priority 2-3 strengthen daily-driver story
- Priority 4-6 are post-v1.0 or community-contributed
- Shared crate registry: [shared-crates.md](shared-crates.md) (counts live there to avoid drift)
- Orchestration platform: [k8s-roadmap.md](../ignore/vision/architecture/k8s-roadmap.md)

---

*Last Updated: 2026-05-09*
