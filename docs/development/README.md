# Development Documentation

> **Last Updated**: 2026-12-30 (the split into public and private). Prior 2026-09-27 (index re-synced with the directory — every file here is listed; stale descriptions corrected)

> **What is private.** This folder is public, but for `ignore/`, which git ignores. What names people or money, shows the
> home network, or identifies a device goes in there: hardware photos, network captures, raw working data, private
> plans. Links into it work only on the maintainer's machine, and so do names in double brackets, `[[like this]]`,
> which are private notes. In the hardware logs `xx` stands for masked parts of addresses and serial numbers.

## Active

| Document | Description |
|----------|-------------|
| [roadmap.md](roadmap.md) | Master development roadmap — phases, blockers, release targets |
| [state.md](state.md) | **Live ecosystem state** — Cyrius cycle, pin-lag, sweeps, carry-forward debt |
| [doc-health.md](../doc-health.md) | **Living doc-health ledger** (relocated to `docs/doc-health.md` 2026-05-09 — sweeps the whole `docs/` tree, not just `development/`) |
| [sprint-history.md](sprint-history.md) | Completed phase archive |
| [monolith-extraction.md](../archive/monolith-extraction.md) | Extraction from monolith to standalone repos — **archived 2026-05-12** (extraction complete; live work tracked in state.md + iron-nuc-zen-log-mvp.md / iron-nuc-zen-log.md) |
| [ml-ai-handoff.md](ml-ai-handoff.md) | ML/AI arc entry point + next-step routing (owned by that arc; its status table predates the cyrius 6.6 re-release) |
| [ml-landscape-review.md](ml-landscape-review.md) | ML/AI arc field review (2026-12-12) — what is built, what is open, the gaps no roadmap holds, and what the field did since the June scout, mapped onto the lanes |
| [summer-2026-arc.md](ignore/summer-2026-arc.md) | **HISTORICAL (2026-12-10)** — the summer 2026 narrative arc (DEF CON / Black Hat beats); closed, every beat date passed unrecorded; live content moved to `roadmap.md` |
| [distribution.md](distribution.md) | **Distribution** — the iron-proven media layout, the locked ISO decisions, the rootfs manifest, the Docker image set; supersedes the two ISO docs below |

## Iron Boot Bring-up

| Document | Description |
|----------|-------------|
| [iron-bring-up-process.md](iron-bring-up-process.md) | Iron bring-up workflow (audit-first, burn-second, no-letter-codes) |
| [iron-nuc-zen-log.md](iron-nuc-zen-log.md) | **The hardware test log**: how a run is done, one line for each run on archaemenid, what is known, what is ruled out, what is open. Short since 2026-12-30; the five logs it replaced are private |
| [iron-nuc-zen-photos/](ignore/iron-nuc-zen-photos/) | Boot photo catalog — `attempt-NN-<handle>.jpg` through the MVP era, then `<label>-agnos-<version>-<handle>.jpg` from 1.32.5 on, often several shots per burn (its README holds the convention) |
| [exec-iron-manual-tests.md](exec-iron-manual-tests.md) | Manual on-iron checklist for the 1.39.x VFS lift + 1.40.x exec-from-disk arcs |

## Prior-Art Audits + Kernel Plans

Multi-source convergent reference documents written before each major kernel touch — the audit-and-execute pattern that landed NVMe, AHCI, USB-MS, RAM-disk + VirtIO modern first-iron-try (per `feedback_redesign_dont_reinvent`).

| Document | Subsystem | Status |
|----------|-----------|--------|
| [path-c-sovereign-uefi.md](path-c-sovereign-uefi.md) | Sovereign UEFI handoff (gnoboot ↔ kernel ABI) | Landed v1.30.0 |
| [uefi-boot-prior-art.md](uefi-boot-prior-art.md) | UEFI boot ecosystem audit + foot-gun catalog | Reference |
| [xhci-prior-art-audit.md](prior-art/xhci-prior-art-audit.md) | xHCI controller prior-art (Linux + SeaBIOS + FreeBSD + Haiku) | Landed v1.30.x USB arc |
| [true-font-swap-plan.md](prior-art/true-font-swap-plan.md) | VGA 8x16 BIOS-ROM font swap | Landed v1.30.12 |
| [ahci-iron-burn-audit.md](prior-art/ahci-iron-burn-audit.md) | AHCI/SATA Phase 1-4 risk surface + iron-burn plan | Landed v1.31.1 (Attempt 81 PASS) |
| [usb-ms-iron-burn-audit.md](prior-art/usb-ms-iron-burn-audit.md) | USB Mass Storage Phase 1-4 + iron-burn plan | Landed v1.31.2 → v1.31.3 (Attempt 87 PASS) |
| [msc-reset-recovery-prior-art.md](prior-art/msc-reset-recovery-prior-art.md) | USB MSC Reset Recovery multi-source audit (Linux + FreeBSD + OpenBSD + EDK2) | Drove Phase 2.6/2.7/2.8 stack |
| [ramdisk-virtio-modern-prior-art.md](prior-art/ramdisk-virtio-modern-prior-art.md) | RAM-disk + VirtIO 1.x modern multi-source audit (5 OS impls) | Landed v1.31.4 (QEMU 5/5 green) |
| [path-a-elf64-multiboot2.md](prior-art/path-a-elf64-multiboot2.md) | GRUB MB2-EFI dead-end audit | Archived in place (retired 2026-05-13) |
| [shell-separation-prior-art.md](shell-separation-prior-art.md) | Moving the interactive shell out of the kernel into the userland `agnsh` (agnoshi) | 1.41.x arc audit (agnsh is the shell today) |
| [prior-art/README.md](prior-art/README.md) | **Directory index** — the consolidated topic docs and the raw iron captures they cite | Index |

## Applications

| Document | Description |
|----------|-------------|
| [planning/README.md](planning/README.md) | **Planning ledger** — one row per subject (state, durable facts, owning repo), plus an index of the older per-subject files in `planning/` |
| [planning/shared-crates.md](planning/shared-crates.md) | Shared crate registry — pre-1.0 + planned + non-library projects (v1.0+ crates live in `docs/applications/`) |
| [first-party/first-party-standards.md](first-party/first-party-standards.md) | Standards for all AGNOS projects |
| [first-party/first-party-documentation.md](first-party/first-party-documentation.md) | Doc-tree standards (companion to first-party-standards.md) |
| [first-party/example_claude.md](first-party/example_claude.md) | CLAUDE.md template for new projects |
| [planning/roadmap.md](planning/roadmap.md) | Consumer application roadmap (forward planning, pre-v1) |

## Guides

| Document | Description | Status |
|----------|-------------|--------|
| [guides/mcp-tools-reference.md](guides/mcp-tools-reference.md) | MCP tool-group map (a 2026-03-14 snapshot; the live tool list is daimon's) | Snapshot (drift notice) |
| [guides/science-crate-specs.md](guides/science-crate-specs.md) | Science crate scaffolding specs (Rust era) | Pre-Cyrius (fossil notice) |
| [guides/testing.md](guides/testing.md) | Test conventions | Pre-Cyrius |
| [guides/agent-development.md](guides/agent-development.md) | Agent development guide | Pre-Cyrius (fossil notice) |
| [guides/kernel-guide.md](guides/kernel-guide.md) | Host kernel module docs | Pre-Cyrius (fossil notice) |

## Infrastructure

| Document | Description |
|----------|-------------|
| [infrastructure/ci-cd-guide.md](infrastructure/ci-cd-guide.md) | CI/CD pipeline documentation (Rust era, fossil notice — today's workflows are `ci.yml` + `release.yml`) |
| [infrastructure/rpi4-runner-setup.md](infrastructure/rpi4-runner-setup.md) | RPi4 self-hosted runner setup (Rust cross-compile era, fossil notice) |
| [infrastructure/dependency-watch.md](infrastructure/dependency-watch.md) | Dependency monitoring (cargo-audit era, fossil notice) |
| [infrastructure/performance-benchmarks.md](infrastructure/performance-benchmarks.md) | Benchmark framework (pre-Cyrius, fossil notice) |

## Vision

Future architecture, theoretical exploration, and long-range planning.

| Document | Description |
|----------|-------------|
| [vision/conscious-objects.md](ignore/vision/conscious-objects.md) | Quantum substrate / Layer 0 / companion-agent pattern (long-horizon vision) |
| [vision/creator-economy.md](ignore/vision/creator-economy.md) | Sovereign-distribution thesis (bootable USB / artifact ownership) |
| [vision/maat-42.md](ignore/vision/maat-42.md) | Ma'at 42 Confessions mapped to AGNOS crates |
| **vision/architecture/** | |
| [k8s-roadmap.md](ignore/vision/architecture/k8s-roadmap.md) | Kubernetes-equivalent orchestration |
| [network-evolution.md](ignore/vision/architecture/network-evolution.md) | TCP → QUIC → binary agent protocol |
| *kernel-layers moved* → | [`docs/architecture.md` § Kernel Layers](../architecture.md#kernel-layers) (was `architecture/kernel-layers.md`; inlined 2026-05-09) |
| **vision/applications/** | |
| [holodeck.md](ignore/vision/applications/holodeck.md) | Immersive simulation architecture |
| [time-machine.md](ignore/vision/applications/time-machine.md) | Temporal simulation engine |
| [semantic-audio.md](ignore/vision/applications/semantic-audio.md) | Recipe-based audio compression |
| [personality-architecture.md](ignore/vision/applications/personality-architecture.md) | Runtime personality via LLM + bhava |
| **vision/research/** | |
| [paper-unified-consciousness-model.md](ignore/vision/research/paper-unified-consciousness-model.md) | Unified consciousness framework |
| [theoretical.md](ignore/vision/research/theoretical.md) | Spatial transit, directed energy, programmable matter |
| [space-infrastructure.md](ignore/vision/research/space-infrastructure.md) | Orbital & deep space AGNOS nodes |

## OS Subsystems

| Directory | Description |
|-----------|-------------|
| [os/](os/) | OS subsystems categorization map — repos + roles. Live versions in [state.md](state.md) and [shared-crates.md](planning/shared-crates.md). |

## Issues & Retrospectives

| Document | Description |
|----------|-------------|
| [issues/2026-06-21-m6-chain-agnos-syscall-sweep.md](issues/2026-06-21-m6-chain-agnos-syscall-sweep.md) | The persistence chain's agnos syscall-gap sweep (patra / sigil / sakshi / libro) — resolved 2026-06-21 |
| [issues/archive/](issues/archive/) | Closed issue write-ups |
| [retro/](retro/) | Major-cycle retrospective pattern + [template](retro/template.md) |
