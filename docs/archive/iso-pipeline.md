# ISO Pipeline — Extraction Completion Plan

> **HISTORICAL (2026-12-10).** Superseded by [`distribution.md`](../development/distribution.md), the single ISO doc. Kept as the record of the long-term stage map. Stale here: its Stage 4 and Phase 1 step 6 use the falsified `vmlinuz` / `mksquashfs` model; Phase 3's "aethersafha (Wayland), Mesa, PipeWire" is dead (aethersafha is a native compositor speaking setu); the beta dates are past; RISC-V shipped in cyrius v6.8.x, and no AGNOS kernel runs on it yet. The LFS Stage 1–3 / Phase 2 material is the only part not yet carried into `distribution.md`.

> **Status**: Stage 0 implemented; Stage-4-only first cut planned next | **Last Updated**: 2026-04-15 (status note refreshed 2026-05-09)
>
> ⚠ **Superseded by [`distribution.md`](../development/distribution.md)** (the locked decisions, the media layout, what is falsified). This doc stays as the long-term stage map. Re-checked 2026-09-27: `scripts/src/iso.cyr` still does not exist and `make boot-iso` still exits 1. Stage 4's `vmlinuz` / initramfs / `mksquashfs` steps below are the pre-gnoboot framing that distribution.md falsifies (no Linux kernel in the chain; the kernel has no squashfs read; the first cut is an ext4 `.img`).
>
> Per [`iso-stage4-plan.md`](iso-stage4-plan.md), the next active work is the **Stage-4-only first cut** (live image with pre-built binaries) — its decisions were locked in 2026-07 (see that plan and `distribution.md`). Per [CHANGELOG 2026.4.27](../../CHANGELOG.md), `make iso-check` reports 26-of-26 components ready (Stage 0 cleanly passes); ISO assembly is unblocked. LFS Stages 1–3 (cross-toolchain + base-system build) are deferred to Phase 2 of the ISO arc.
>
> The monolith extraction moved every component into standalone repos.
> This document defines what it takes to **reassemble them into a bootable ISO** —
> the work that actually closes the extraction.

---

## The Problem

`boot.cyr` today is a thin QEMU launcher. It can direct-boot the kernel and
display component versions. It cannot build an ISO. The Makefile advertises
`make boot-iso` but it calls `--iso-only`, a flag `boot.cyr` doesn't implement.

The Rust-era scripts (`scripts/archive-pre-cyrius/`) had a full 4-stage
pipeline: download sources → bootstrap cross-toolchain → build base system
in chroot → package into ISO. That pipeline is dead — it references
`userland/`, `cargo build`, and a Debian-derived rootfs. The *structure*
is the reference; the implementation must be rewritten for Cyrius.

---

## What the ISO Pipeline Must Do

### Stage 0 — Resolve Components

Locate (or build) every artifact needed for the rootfs:

| Component | Source | Artifact |
|-----------|--------|----------|
| AGNOS kernel | `../agnos/build/agnos` | ELF binary (current size + version in state.md) |
| kybernet (PID 1) | `../kybernet/build/kybernet` | ELF binary (~486KB) |
| Cyrius toolchain | `../cyrius/build/cycc` | Self-hosting compiler (current size + version in state.md) |
| ark (package manager) | `../ark/build/ark` | Binary |
| nous (resolver) | `../nous/build/nous` | Binary |
| takumi (build system) | `../takumi/` | Build tool (Cyrius-ported since this table was written) |
| zugot recipes | `../zugot/` | TOML recipe files + build-order.txt |
| sigil (crypto) | `../sigil/build/sigil` | Library |
| kavach (sandbox) | `../kavach/build/kavach` | Library/binary |
| daimon (agents) | `../daimon/build/daimon` | Binary |
| hoosh (LLM gateway) | `../hoosh/build/hoosh` | Binary |
| agnoshi (AI shell) | `../agnoshi/build/agnoshi` | Binary |
| Config files | `config/` (this repo) | init, services, sysctl, etc. |

Stage 0 must **verify** each artifact exists and report what's missing before
proceeding. No silent fallbacks.

**Implemented**: `./build/boot --iso-check` (or `make iso-check`). Checks all
components, categorized as required/optional, reports READY/MISS/SKIP with
versions and artifact sizes, checks host tools (qemu, gnoboot's UEFI
toolchain + GPT/FAT-ESP assembly, mksquashfs), exits non-zero if any required
component is missing.

### Stage 1 — Bootstrap Toolchain

Build a cross-toolchain so the ISO's packages are host-independent.

The Rust-era pipeline followed LFS Ch. 5–6: binutils pass 1 → GCC pass 1 →
Linux headers → glibc → libstdc++ → binutils pass 2 → GCC pass 2. This
produced `x86_64-agnos-linux-gnu-gcc` under `$LFS/tools/`. <!-- cruft-swept 2026-05-25: cc5→cycc, v5.12.x→v6.0.x, sizes→state.md -->

**Cyrius-era question**: Does the Cyrius toolchain (`cycc`) replace GCC for
AGNOS-native packages, or do we still need GCC for the base system (glibc,
coreutils, etc.)? Current answer: **both**. Base system packages (glibc,
coreutils, bash, etc.) are C projects built with GCC from zugot recipes.
AGNOS-native components (kernel, kybernet, ark, etc.) are built with `cycc`
(the self-hosting compiler, renamed from cc5 at Cyrius v6.0.0; current pin in state.md).
The cross-toolchain bootstrap remains necessary for the C layer.

### Stage 2 — Build Base System

Enter chroot at `$LFS` and build packages from zugot recipes in dependency
order (`zugot/build-order.txt`). This is the LFS-style base: glibc, coreutils,
bash, util-linux, etc.

The build tool should be `takumi` (or `ark-build` until takumi is ported).
Each recipe is a TOML file in `zugot/base/`.

Build order currently has ~4 tiers:
- **Tier 1a**: Minimal build tools (m4, xz, zlib, sed, grep, tar, etc.)
- **Tier 1b**: Compilers and core libs (gcc, binutils, glibc, openssl, etc.)
- **Tier 2**: System infrastructure (util-linux, e2fsprogs, dbus, eudev, etc.)
- **Tier 3**: AGNOS identity (kernel, cyrius, kybernet, AGNOS services)

### Stage 3 — Install AGNOS Components

Install the AGNOS-native binaries into the rootfs. This replaces the old
`cargo build --workspace` step:

```
/usr/lib/agnos/kernel          ← AGNOS kernel
/usr/bin/kybernet              ← PID 1
/usr/bin/ark                   ← Package manager
/usr/bin/nous                  ← Resolver
/usr/bin/cyrius                ← Compiler
/usr/bin/cycc                  ← Compiler backend
/usr/bin/daimon                ← Agent orchestrator
/usr/bin/hoosh                 ← LLM gateway
/usr/bin/agnoshi               ← AI shell
/usr/lib/agnos/libsigil.a      ← Crypto
/usr/lib/agnos/libkavach.a     ← Sandbox
/etc/agnos/                    ← Configuration
/var/lib/agnos/{agents,models,cache,audit}
/var/log/agnos/audit
/run/agnos
```

Also install:
- `/etc/os-release` (AGNOS identity)
- `/etc/hostname`
- Init services from `config/services/`
- sysctl from `config/sysctl/`

### Stage 4 — Package ISO

1. Find/verify kernel (`vmlinuz`) and initramfs
2. Lay out the FAT ESP: `EFI/BOOT/BOOTX64.EFI` (gnoboot, sovereign UEFI PE32+ app) + `/boot/agnos` (kernel). No GRUB config — gnoboot loads `/boot/agnos` directly (the GRUB multiboot2 path was killed 2026-05-13 on the W^X blocker).
3. Create squashfs of rootfs (`mksquashfs`, zstd compression)
4. Assemble the image: GPT-combine the FAT ESP + rootfs into `agnos-x86_64.img` (or an El-Torito UEFI `.iso` carrying the ESP)
5. Generate SHA256 checksum
6. Optionally validate: boot the ISO in QEMU and check for AGNOS banner

### Stage 5 — Validate (optional but recommended)

Boot the ISO in QEMU and run `selfhost-validate`:
- Kernel boots and prints banner
- kybernet starts as PID 1
- Shell is responsive
- `cyrius --version` works (self-hosting proof)
- `ark --version` works
- Basic service startup (daimon, hoosh if models present)

---

## Blockers

Status verified 2026-05-09. Several previously-pending blockers have shipped — see [`state.md`](../development/state.md) for live versions.

| Blocker | Status | Impact |
|---------|--------|--------|
| **takumi** not ported to Cyrius | ✅ Resolved — takumi is a Cyrius binary now (live version in [`binaries.md`](../applications/binaries.md)); was "in port, rust-old/ authoritative until parity" at 2026-05-09 | Reads zugot `.cyml` recipes and produces `.ark` packages |
| **aegis** | ✅ Graduated 0.1.0 → 0.8.2 (real implementation underway during v5.9.x); v1.0+ since (live version in [`libs/README.md`](../applications/libs/README.md)) | Security daemon now scaffolded with real code; full integration pending |
| **aethersafha** not ported | ✅ Resolved — Cyrius-native; ⛔ **Wayland refused**, it speaks the sovereign `setu` protocol (aethersafha ADR 0001) | The desktop runs on agnos iron (see [`os/aethersafha.md`](../development/os/aethersafha.md)); no desktop ISO profile exists yet |
| **shakti** | ✅ Shipped v0.3.0 | Privilege escalation available |
| **phylax** | ✅ Shipped v1.1.0 (Cyrius-native) | Threat detection available |
| **Cyrius multi-platform** | ✅ Shipped v5.5.x (byte-identical builds across x86_64 Linux / aarch64 Linux on real Pi / Apple Silicon Mach-O / Windows PE32+) | Multi-arch ISO unblocked at the toolchain layer |
| **sankoch** | ✅ Shipped v2.2.4 | Compression for squashfs/initramfs available |
| **Bare-metal AGNOS target** (Cyrius v6.0.x) | ✅ Shipped in Cyrius **v6.2.x** (closed at v6.2.52) — not v6.0.x as planned here | Self-hosting ISO (Phase 2) was gated on this. RISC-V rv64 shipped in Cyrius **v6.8.x**: as a cross target at 6.8.2, natively at 6.8.4 |

---

## Implementation Path

The pipeline should be written in Cyrius (`scripts/src/`) as an extension of
or companion to `boot.cyr`. The Rust-era scripts are **reference only** — the
structure (4 stages, LFS-style, chroot, squashfs+GRUB) is proven, but the
implementation is dead.

### Phase 1 — Minimum viable ISO (first boot target)

Scope: x86_64, minimal profile (headless), host-built toolchain assumed.

1. Extend `boot.cyr` with `--iso` mode, or write `iso.cyr` as a new entry point
2. Implement Stage 0 (component resolution + verification)
3. Shell out to host tools for Stage 1 (cross-toolchain) — don't rewrite LFS in Cyrius
4. Drive recipe builds through `ark-build` or `takumi` in chroot
5. Install AGNOS binaries (Stage 3)
6. Package the boot media: GPT + FAT ESP carrying gnoboot's `BOOTX64.EFI` + kernel, rootfs via host `mksquashfs` (Stage 4)
7. QEMU validation (Stage 5)

### Phase 2 — Self-hosting ISO

Scope: the ISO can rebuild itself from source.

1. Include Cyrius toolchain + cycc in the rootfs
2. Include zugot recipes in `/usr/src/agnos/`
3. Include source for all AGNOS-native components
4. `selfhost-validate --phase all` passes inside the booted ISO

### Phase 3 — Desktop ISO

Scope: aethersafha (Wayland), Mesa, PipeWire, fonts.

Blocked on aethersafha Cyrius port. Desktop recipes exist in `zugot/desktop/`.

⚠ Out of date: aethersafha is Cyrius-native and **refuses Wayland** (it speaks `setu`), and the zugot directory is `desktops/`. The desktop on agnos draws through the kernel's own display and GPU syscalls; there is no Mesa or PipeWire on agnos.

### Phase 4 — Multi-arch

Scope: aarch64, RISC-V.

aarch64 multi-platform codegen shipped at Cyrius v5.5.x (byte-identical Linux + Apple Silicon Mach-O). RISC-V rv64 backend reserved for Cyrius v6.0.x — that's the gate for full RISC-V ISO. aarch64 ISO can begin earlier. RISC-V rv64 did not ship in v6.0.x; it shipped in v6.8.x, as a cross target at 6.8.2 and natively at 6.8.4 (December 2026).

---

## Profiles

Carried forward from the Rust era, adapted for current component names:

| Profile | Contents |
|---------|----------|
| **minimal** | Base system + kybernet + ark + agnoshi + daimon + hoosh. No GUI. SSH. |
| **server** | minimal + networking services + monitoring. No GUI. |
| **desktop** | server + aethersafha + fonts + apps (the Rust-era profile listed Wayland, Mesa and PipeWire; aethersafha refuses Wayland) |

---

## Relation to Beta Target

The original "May 1 (Beltane)" boot target is **superseded** by the two-stage beta rescope (2026-05-06): closed beta in **early June 2026**, public beta Q4 2026 — itself later re-rescoped (2026-06-29) to a **late-August 2026** closed beta behind a founder solo month, public deferred post-summer; see [roadmap](../development/roadmap.md).

The boot-in-QEMU milestone (`make boot-test` — kernel + kybernet PID 1) worked until agnos 1.30.0; its QEMU `-kernel` path cannot load the ELF64 kernel since, and agnos boots through gnoboot + OVMF instead ([`../../scripts/README.md`](../../scripts/README.md)). The ISO pipeline (`make boot-iso` producing a real bootable artifact) is the next gate, and it's the closed-beta dependency. ⚠ The closed beta is undated since its late-August 2026 date passed — AGNOS first has to become usable for its founder's own daily work (operator, 2026-09-28; [`roadmap.md`](../development/roadmap.md)); the ISO is still not started. Phase 1 (minimum viable ISO) is what closes the extraction branch.
