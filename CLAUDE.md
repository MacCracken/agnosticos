# AGNOS — Claude Code Instructions

## Project Identity

**AGNOS** — A General Networked Operating System (the A-GNOS backronym). *AI-native* is a system-wide **feature**, not the name/doctrine — available across the system, AI-optional / user-configurable (the OS stands on its own with zero AI). Renamed from "AI-Native General Operating System" 2026-07-07.

- **Type**: Genesis repository — meta, build wrapper, documentation
- **License**: GPL-3.0-only
- **Version**: SemVer (`MAJOR.MINOR.PATCH`) — currently **0.1.0** (clean + prep cycle, opened 2026-05-21 on the `monolith-extraction` branch on the way to merge into `main`). Scheme switched from CalVer (`YYYY.M.D`) to SemVer at the 0.1.0 cut because daily-update cadence doesn't fit a date-stamped scheme — CalVer worked when cuts were spaced out; with continuous-update cadence the date stamp would need patch suffixes constantly. **CalVer may return later** once cadence normalizes around named ship milestones (ISO release, beta cuts, GA). The rule: bump on cycle OPEN, user tags on cycle CLOSE.
- **Version file**: `VERSION` at repo root (single source of truth)
- **Language**: Cyrius (sovereign systems language, 29KB seed, zero external deps)
- **Status**: Pre-Beta — kernel and boot pipeline active; the desktop compositor hosts real client windows **on iron** (archaemenid; first 2026-08-03 over the CPU blit path, client surfaces GPU-composited from 2026-08-07 and every frame layer from 2026-08-08, ~7–15 fps measured 2026-08-22); the ISO Stage-4 image **builds and boots under OVMF** to `agnsh` (`scripts/src/iso.cyr`, 2026-12-10) but has not run on iron or been published. The closed beta is **undated**: it slipped past early June and then late August 2026 and keeps slipping — there is still a great deal to do before AGNOS is fit for daily work, and the beta waits on that. The roadmap's public-beta (post-summer) and GA (late fall / winter 2026) windows are the 2026-06-29 plan and sit downstream of it (see `docs/development/roadmap.md`); current versions/sizes in `docs/development/state.md`

## Role

This repo is the **genesis layer** — meta, narrative, and the infrastructure to build AGNOS from nothing. Once the system boots and ark takes over, this repo's job is done.

**Owns:**
- **scripts/** — Sovereign boot pipeline in **Cyrius** (build, boot, validate, ISO assembly)
- **kernel/** — Linux kernel configs (for host bootstrap; AGNOS kernel lives in `agnos` repo)
- **docs/** — Architecture, roadmap, articles, philosophy, specs, security
- **.github/workflows/** — CI/CD that validates the whole system
- **docker/** — Dockerfiles for dev/edge/installer

**Does NOT own (extracted):**
- **AGNOS kernel** → `agnos` repo (40+ subsystems incl. NVMe / AHCI / USB-MS / VirtIO-modern / GPT / RAM-disk / HDA audio / GPU compute + DCN display + modeset; Cyrius-native — current version/size in `state.md`)
- **Cyrius compiler** → `cyrius` repo (self-hosting from 29KB seed — current toolchain in `state.md`)
- **Recipes** → `zugot` repo (10 categories) + the separate `bazaar` community overlay — live recipe counts in each repo's `README.md`, not here
- **Production code** → 130+ standalone repos, checked out beside this one as `../{name}/`
- **Old userland/** — monolith fully dismantled 2026-04-01. No Cargo workspace remains.

## Standalone Repos (Cyrius-native)

> **Volatile state lives in [`docs/development/state.md`](docs/development/state.md)** — current versions, Cyrius pins, port status, active sweeps, carry-forward debt. Refresh that file, not this section.
>
> **Crate registries** (versions + roles): once a crate ships **v1.0 it leaves the planning registry** and lives under `docs/applications/` — v1.0+ **libraries** in [`docs/applications/libs/README.md`](docs/applications/libs/README.md), v1.0+ **binaries & tools** in [`docs/applications/binaries.md`](docs/applications/binaries.md). [`docs/development/planning/shared-crates.md`](docs/development/planning/shared-crates.md) tracks **pre-1.0 + planned + non-library projects** (games / ML reference binaries) only.

The role map below is for orientation. **Versions are intentionally omitted** — they drift fast; consult state.md or the registries.

| Subsystem | Role | Port Status |
|-----------|------|-------------|
| **agnos** | AGNOS kernel | **Native** |
| **cyrius** | Sovereign compiler + stdlib + toolchain | **Native** |
| **zugot** | Recipe repository (consumed by ark/nous/takumi) | — |
| **agnostik** | Shared types, domain primitives | **Ported** |
| **agnodrm** | Device / DRM model (udev enumeration + DRM/KMS device access; error+util support). Was **agnosys** (kernel-interface lib) — decomposed 2026-06-19: trust→sigil, security/mac/audit→kavach, pam→aegis, logging→sakshi, syscall layer→cyrius; udev/drm survive + the Linux-eccentric group (bootloader/update/netns/fuse/journald) parked post-v1 | **Ported** |
| **kybernet** | PID 1 init binary | **Ported** |
| **argonaut** | Init system library | **Ported** |
| **sigil** | Trust / crypto boundary | **Ported** |
| **libro** | Cryptographic audit chain | **Ported** |
| **hoosh** | LLM inference gateway | **Ported** |
| **avatara** | Divine archetype overlay | **Ported** |
| **ai-hwaccel** | GPU detection | **Ported** |
| **hadara** | Culture modeling | **Native** |
| **shravan** | Audio codecs | **Ported** |
| **drishti** | Video codecs (दृष्टि *sight* — shravan's video sibling): ONE repo, families as flat `[lib]` modules per its ADR 0001 — AV1 dec+enc (replaces dav1d+rav1e) · H.264 dec+enc (openh264) · H.265 dec (libde265) · VP8/VP9 dec+enc (libvpx) over a shared bit-I/O/VLC/IVF core. Scaffolded 2026-07-10, supersedes the five planned `drishti-*` repos. | **Native** |
| **mabda** | GPU foundation library | **Ported** |
| **daimon** | Agent orchestrator, MCP tools | **Ported** |
| **agnoshi** | AI shell | **Ported** |
| **aethersafha** | Native desktop compositor (⚠ NOT a Wayland compositor — it speaks the sovereign **setu** protocol. Wayland itself is not dead: cross-platform clients such as puka keep a Wayland backend beside their setu one). Backends: **bhumi** (agnos/host scanout + input seam) + **mehman** (swallow/guest ABI). ⭐ **First iron desktop 2026-08-03 at `cpus online: 4`** — two real clients (setu's `present_probe` + the `crab` file manager) composited on archaemenid's panel over the **CPU** blit path. Since then iron-proven on the **GPU** path (burns 2026-08-08 → 08-22): every frame layer on the GPU, a GPU cursor with titlebar drag, a live agnoshi answering keys in puka's terminal window, per-window opacity, the flicker fixed. ⚠ **~7–15 fps on iron (measured 2026-08-22) — the clear is not the cause**; the phase instrument that attributes it has not burned. Live handoff: `aethersafha/docs/development/desktop-arc-handoff.md`. ⛔ "DOOM plays in one" is **RETRACTED 2026-08-03** — that green rested on the `AETHERSAFHA_SETU_SELFTEST` rigging. cyrius-doom's `PM_SETU` backend is *not* withdrawn; it must be re-proven on the kernel channel band — setu cut over at 0.8.0 (2026-08-06), and cyrius-doom has followed: it vendors setu 0.9.1 since 0.36.1 (2026-11-08) and takes the channel it is handed at spawn. In QEMU the desktop's launcher opens it as a window over setu since 2026-12-30 (agnos 1.59.1, `scripts/harness/desktop-packages-test.py`); on iron it has never run as one. aethersafha itself is at 0.22.1 (2027-01-01, and the desktop arc is paused since then; since the last burn: a Rust-parity arc, its first P(-1) pass, a GPU frame with far fewer fills, the new look with its panel, Leave panel and settings, windows that go with their program, the Super key, keys with Ctrl, titles and pointers for programs that ask, a new pointer with a choice of two arrows, and an icon for each program), none of it on iron. | **Native** |
| **ark** | Package manager | **Ported** |
| **nous** | Package resolver | **Ported** |
| **takumi** | Build system | **Ported** |
| **aegis** | Security daemon | **Ported** |
| **shakti** | Privilege escalation | **Ported** |
| **kavach** | Sandbox execution | **Ported** |
| **bote** | MCP core + host registry | **Ported** |
| **t-ron** | MCP security | **Ported** |
| **phylax** | Threat detection | **Ported** |
| **abaco** | Math / number theory library | **Ported** |
| **itihas** | History / versioning | **Ported** |
| **bsp** | BSP geometry library | **Ported** |
| **cyrius-doom** | DOOM engine in Cyrius | **Native** |
| **attn11** | GPT-style transformer (**trained**, not just inference) in Cyrius — hand-written forward + backprop + Adam on raw `f64` arrays (no BLAS / libc / autodiff). The ecosystem's reference that gradient-based learning is expressible in the sovereign "everything-is-i64" language; gradients gated by finite-difference checks. Binary. | **Native** |
| **tentib** | Integer-native / ternary (1.58-bit) ML reference in Cyrius (`bitnet` reversed) — attn11's everything-is-i64 thesis applied to the *weights*: BitNet b1.58 ternary {−1,0,+1} weights → a matmul-free (add/sub/skip) weight·activation path + int8 activations + the straight-through estimator (the canonical finite-difference-gate case study). Sibling reference to attn11 (Transformer) + tarka (RL/reasoning) on the same f64 substrate (rosnet/tyche/akshara). **Stable at v1.0** (2026-07-06, the one-day 0.4.1→1.0.0 arc): ternary transformer trains via STE; whole-model matmul-free integer inference **bit-identical** to the f64-latent reference; the cyrius-6.4.x `iv_dp8` integer-SIMD kernel (faster than the f64-SIMD matmul, advantage growing with layer size); pack-once deployment serving (`tx_fwd_packed` — the hoosh/murti seam); benchmarks + frozen API + security audit. Binary. | **Native** |
| **prajna** | प्रज्ञा — meta-learning / learn-to-learn ML reference in Cyrius. The family's first **second-order / nested meta-gradient** (∂/∂θ *through* an inner SGD step), the one genuinely-new differentiable primitive the recursive-self-improvement exploration surfaced (RSI itself is a *tarka recipe-lane*, not a sibling). M1–M5 complete at 0.5.0 (2026-06-24): 2nd-order MAML (scalar→linear→nonlinear **Pearlmutter R-operator**), learned optimizers (feedforward + recurrent **BPTT**, beat SGD), text few-shot on the shared `akshara` tokenizer, continual-learning durability (experience replay; EWC honest-negative at toy scale). All hand-derived backprop FD-gated. 4th ML sibling to attn11 (Transformer) / tarka (RL) / tentib (ternary) on the same f64 substrate (rosnet/tyche/akshara). Hardened across the 0.6.x arc (NaN-safe gates, numerical robustness, security audit, refactor); **shipped 1.0.0 stable 2026-06-24** (API frozen — `docs/api.md` + ADR 0001; `SECURITY.md`, benchmarks, consumer example). Post-1.0 = maintenance only. Binary. | **Native** |
| **tula** | तुला (*balance/scale*) — sovereign **ML weight-file format** lib (safetensors/GGUF analog with a sigil-signed header they lack): typed manifest (f64/int8/ternary/nf4) + aligned payload + Ed25519 sign/verify + heap/mmap read. **M0 of the Type-3 weight-import chain** (`docs/development/planning/type3-weight-import.md`). Format v1 frozen at v1.0.0. Library. | **Native** |
| **rupantara** | रूपान्तर (*transformation*) — sovereign **transformer-FORWARD** lib extracted from attn11 (attn11→libs #4) so the Type-3 importer has a consumable forward without duplicating attn11. `ru_*` leaf ops + composition + KV-cache decode; whole-forward parity-proven bit-identical vs attn11 (which re-folds onto it, 1049 grad-checks green in one binary). Library. | **Native** |
| **anukūlana** | अनुकूलन (*adaptation*) — sovereign **Type-3 "Pre-Trained" reference**: imports a **real foreign checkpoint** (GPT-2-small safetensors, own parser) and runs its forward on rupantara/rosnet, then adapts it (LoRA → QLoRA/NF4). The "sovereign AND interoperable with the world's weights" proof — NOT a from-scratch trainer (that's attn11/tarka/tentib/prajna). NF4 import-quant lives here, not tentib. Binary. | **Native** |
| **agora** | Telnet-served BBS (Greek ἀγορά — *civic marketplace / public assembly*) in Cyrius — server-stage app. Sigil-backed Ed25519 auth, multi-board threaded boards, full telnet RFC conformance; runtime-selectable serve model `AGORA_SERVE={fork,poll}` — fork-per-connection on Linux, **single-process poll multiplex on agnos** (chosen when agnos had no fork; agnos ships `#96 fork` since 1.56.54, and agora still defaults to poll there). Deep door tree (Port Authority / Smuggler's Ledger / The Handler / QUEST / Olympiad / Ashes of Empire + the Eliza / PARRY / Jabberwacky chatbots) over `flock`'d Persistent-Universe shared-world multiplayer, plus a chat area and a front-door link into the **cyrius-yeomans-descent** MUD. Iron-validated on archaemenid — ⚠ scoped to the base BBS cut (telnet login round-trip + 8-user concurrent fanout); the door tree and the **agnos poll path are mirshi/host-verified, NOT iron**. Anchors the BBS/MUD aesthetic cluster. | **Native** |
| **sankoch** | Lossless compression (LZ4, DEFLATE, zlib, gzip) | **Ported** |
| **bhava** | Emotion / sentiment modeling — the Cyrius port shipped at 3.0.0 (2026-12-11) | **Ported** |
| **hisab** | Higher math | **Ported** |
| **agnova** | OS installer | **Ported** |
| **mela** | Agent marketplace | **Ported** |
| **seema** | Edge fleet management | Pending |
| **samay** | Task scheduler | **Ported** |
| **gnoboot** | Sovereign UEFI bootloader (PE32+ EFI Application, replaces GRUB) | **Native** |
| **commandress** | Structured shell prompt renderer (binary `cmdrs`, starship-equivalent) | **Native** |
| **kriya** | Coreutils-equivalent multi-tool (`cp`/`mv`/`rm`/`mkdir`/`echo`/`wc`/`find`/`grep`/…, BusyBox-style dispatcher) | **Native** |
| **mihi** | System-info probe library (CPU / RAM / GPU / kernel / uptime / distro / hostname) — substrate for iam, chakshu | **Native** |
| **iam** | fastfetch-equivalent system-info display (consumes mihi; inverse of `whoami`) | **Native** |
| **chakshu** | AI-augmented system monitor (`shu` binary; htop/btop-equivalent with LLM explanation hooks) | **Native** |
| **darshana** | TTY/color primitives library (termios + ANSI + cursor positioning) — substrate for cyim, chakshu, bannermanor | **Native** |
| **bannermanor** | figlet-equivalent ASCII-art banner generator (binary `bnrmr`; English-wordplay naming lane) | **Native** |
| **hapi** | GNU `stow`-equivalent dotfile / symlink farm manager (CYML manifest per package, capability-bounded execution) | **Native** |
| **kii** | `chafa` / `jp2a` / `viu`-equivalent — image → ANSI/ASCII-art converter for terminal display. **Four-layered name** across three language families: (1) Hawaiian *image / picture / likeness* — what the tool produces; (2) East Asian *ki* (気) / *chi* (氣) — life-force / vital energy: kii is the *ki of the terminal*, the animating force that brings the screen to life via images; (3) phonetic back-half of **a-scii** — what the tool emits; (4) functional convergence — produces images via ASCII to animate the terminal, all three language angles describe the same operation. Substrate for BBS MOTD banners, MUD room illustrations, `iam` splashes. Polynesian Hawaiian micro-cluster with `hapi`, `anuenue`. | **Native** |
| **voyager** | The web browser, with an engine of its own (HTML, CSS, layout, painting; no Chromium, Gecko or WebKit). It also shows what is missing for a browser: `voyager --needs ADDRESS`, and its `docs/development/needs.md` for AGNOS and the libraries. ⚠ Pre-1.0, in QEMU only; no scripts or forms yet. Video is to come through tarang once that is ported, never a path of its own. | **Native** |
| **kashi** | काशि — AGNOS console-font subsystem. Freestanding VGA 8x16 + CGA 8x8 + VGA 9x16 glyph cores (full CP437, `kashi_font_init` + `kashi_glyph_ptr`/`kashi_glyph_row` accessors; zero-stdlib so a freestanding kernel can include it directly via `[deps.kashi]`) + a stdlib-using library face (PSF1/PSF2 import, runtime registry). Extracted from agnos's inline `fb_console.cyr` tables 2026-05-20; vendored back into agnos at 1.37.5. Sanskrit/Hindi system-lib lane. Work on agnos only touches the boundary between the two, never kashi's internals. **v1.0.0 API freeze** 2026-05-28. | **Native** |

> **Live versions, sizes, test counts, and per-repo cycle state**: see [`docs/development/state.md`](docs/development/state.md) and [`docs/development/planning/shared-crates.md`](docs/development/planning/shared-crates.md). This table is intentionally version-free — embedded counts drift, and pointer-to-registry is the cleaner pattern.

## Development Process

### Work Loop (continuous)

1. Work phase — scripts (Cyrius), kernel configs, doc improvements, CI/CD
2. If touching scripts/: `cd scripts && cyrius build src/boot.cyr build/boot`
3. Documentation — update CHANGELOG, roadmap, docs
4. Version check — VERSION and docs all in sync
5. Return to step 1

### Task Sizing

- **Low/Medium effort**: Batch freely — multiple items per work loop cycle
- **Large effort**: Small bites only — break into sub-tasks, verify each before moving to the next
- **If unsure**: Treat it as large

## DO NOT

- **Do not commit or push** — the user handles all git operations
- **NEVER use `gh` CLI** — use `curl` to GitHub API only
- Do not add unnecessary dependencies
- **Do not put private details into a tracked file**: people, money or talks, the home network, addresses and serial
  numbers of devices, or how to reach another machine. They belong in `docs/development/ignore/`, which git ignores

## Cyrius (scripts/)

The `scripts/` directory is a **Cyrius project** — the sovereign boot pipeline.
Cyrius is the AGNOS systems language. It has its own build tool and dep system.

**Rules:**
- **NEVER use raw `cat file | cycc`** — always `cyrius build`
- `cyrius build` auto-resolves deps from `scripts/cyrius.cyml` and auto-prepends includes
- Toolchain version pinned in `scripts/cyrius.cyml` via the `cyrius = "<version>"` field
- If stdout/println doesn't work, you're missing includes — use `cyrius build`, not raw cycc
- **Programs must call main() at top level** — Cyrius executes top-level code, not fn main() automatically. Call main from a **bare statement** (NOT `var r = main();`) and exit via **`SYS_EXIT`** (NOT a literal `60`). This form is correct on host AND agnos:
  ```cyrius
  fn main(): i64 { ... return 0; }
  fn _entry(): i64 { var r = main(); syscall(SYS_EXIT, r); return 0; }
  _entry();                 # BARE call — do NOT write `var r = main();`
  ```
  - **Why bare-call, not `var r = main();`** (agnos) — ⚠ **the original reason was fixed upstream at cyrius 6.1.32; the bare call stays the house form.** Through cyrius **6.1.31** a module-scope `var r = main()` ran `main` during the **gvar-init** phase, *before* the init-rsp capture (`_agnos_capture_rsp`, placed after gvar-inits from 6.1.14), so `argc()`/`argv()` read **0/null** and arg-reading tools saw no args (`bnrmr agnos` printed help instead of rendering). **cyrius 6.1.32 (2026-06-11) parks the init rsp in `r15` at the entry landing, ahead of every gvar initializer** (the `_TARGET_AGNOS` `mov r15, rsp` in `cyrius/src/main.cyr`; read by `lib/args_agnos.cyr`, where `args_init` is a no-op) — so both shapes see argv on agnos today. On the **host**, `args_init` is still required: it reads `/proc/self/cmdline`, and without it `argc()` answers 0. Issue: `agnos/docs/development/issues/archived/2026-06-08-cyrius-agnos-argv-init-rsp-capture.md`.
  - **Why `SYS_EXIT`, not `60`** (agnos): agnos redefines the `Sys` enum to its own numbers — `exit` is syscall **0**, not Linux's 60. A literal `syscall(60, …)` is a **no-op** on agnos (it only terminates because cycc auto-emits `EEXIT` at end of top-level). `SYS_EXIT` resolves to 0 on agnos and 60 on Linux — correct on both.
- **`var X[N]` allocation unit depends on SCOPE — measure when it matters**: **function-local** `var X[N]` = N **bytes** (rounded up to 8); **module-scope** `var X[N]` = N×u64 (8N bytes), wherever it sits in the file. That has been uniform since cyrius **6.4.10** (2026-07-05). Before it, a module-scope array declared *after* the file's first bare top-level statement got only N bytes — a silent 8× under-size, which agnos `kernel/core/main.cyr:7779-7783` still records from the 24-byte `var fpctxsw_payload[24]` that exposed it (`cyrius/CHANGELOG.md` [6.4.10]). Re-measured 2026-09-28: a module-scope `var X[4]` holds 32 bytes before and after that statement. `var X: u64[N]` is always N×8. See `agnos/kernel/core/ext2.cyr:43-48` for canonical inline-commented module examples. When porting Linux/BSD drivers, a module-scope `u8 buf[4096]` becomes `var buf[512]` in Cyrius.
- **Study working programs** before writing new code — see `cyrius/programs/*.cyr` (65+ examples)
- **Binary names**: `cycc` (self-hosting compiler, was `cc5`) + `cybs` (bootstrap compiler, was `cyrc`) — renamed at cyrius v6.0.0 cycle-open 2026-05-19. Names are now permanent — no `cycc6` at v7.0.0, etc. The `cc5` / `cyrc` back-compat symlinks were dropped at cyrius **v6.1.1** (2026-06-08) and are **gone** from `~/.cyrius/bin/` — use the real names. The bridge step in the bootstrap chain was retired at cyrius v5.11.66 — chain is `seed → cybs → cycc`.

**Build:**
```sh
cd scripts
cyrius build src/boot.cyr build/boot
./build/boot --help
./build/boot --test --kernel /path/to/agnos
```
⚠ `--test` and the default interactive boot hand the kernel to QEMU `-kernel`, which cannot load agnos since 1.30.0 (ELF64, no PVH note) — agnos boots through gnoboot + OVMF (agnos README, `scripts/smoke/`). `--iso-check` and `--status` work (the pipeline moved from cyrius 6.4.17 to 6.7.18 on 2026-12-10). See `scripts/README.md`.

**Deps are declared in `scripts/cyrius.cyml`** — do NOT manually include stdlib.
Source files only need project includes (`src/types.cyr` etc.).

**Current Cyrius release:** the newest cyrius tag — `cyrius/VERSION` names the cycle in progress when one is open, so it can be ahead of the last release (verify at session start). **v6.8.x, the RISC-V rv64 minor, is open**: 6.8.0 (2026-12-21) cleared issues before the port, 6.8.1 (2026-12-23) brought a riscv64 backend that compiles itself, 6.8.2 (2026-12-24) put `cycc_riscv64` in the x86_64 Linux archive, so that `cyrius build --riscv64` works from it, 6.8.3 (2026-12-24) was the first round of the stdlib review, 6.8.4 (2026-12-25) installs on riscv64, 6.8.5 (2026-12-27) gives a slice its length wherever it is known, 6.8.6 (2026-12-29) leaves dead code out of a build by default and writes FAE programs for agnos, 6.8.7 (2026-12-30) makes faster programs on every processor, and **6.8.8** (2027-01-01), the newest release, has `cyrius build --release` for an optimized build. ⛔ **AGNOS's projects stay on 6.7.24 until 6.8.9 is released.** Then they probably move in one sweep, so that what it turns up is repaired before 6.8.x closes: 6.9 will take little repair work (the maintainer, 2027-01-01). Since 6.8.4 a riscv64 Linux machine installs cyrius from an archive of its own, and `cyrius build --target=riscv64-bare-metal-elf` writes a riscv64 kernel image, which has booted under QEMU and not yet on a board. The whole test corpus runs on a real board (an Orange Pi RV2) before each release. 6.8.9 is next. Its development happens on another machine, so a local checkout can be behind: compare with the newest tag on GitHub. **v6.7.x, the LANGUAGE minor, closed** at **6.7.24** (2026-12-19), 25 releases from 6.7.0 (2026-10-07). What 6.7.x added:
- checked traits and trait-bounded generics;
- `const` / `const fn`, `bool` / `true` / `false`, if-expressions, `loop` / `do`;
- tuples with default and named arguments;
- checked `dyn` and an opt-in bounds-checked mode (`--bounds`);
- packed narrow struct fields (an ABI change, 6.7.10);
- inline fixed-size arrays in structs (6.7.22), and enum variants that carry data (6.7.23).

Consumers migrated for the new reserved words `trait`, `const`, `true` / `false`, `do` and `dyn` (cyrius `docs/development/ecosystem-migration.md`). The *cycle*-level framing is that v5.x froze what the language IS and **v6.x is what the language GAINS** (new platforms, PIE codegen, language features, the Class-B FFI fix, cross-BB regalloc + the optimization passes gating on it). Closed v6.x minors, each at its own close cut: **v6.0.x** language cleanup + stdlib + native TLS at **v6.0.91** — this is where the cyrc → cybs / cc5 → cycc rename ceremony landed (2026-05-19), it is history, not news · **v6.1.x** backend codegen (PIE x86→aarch64, `.gnu.hash`, TS/TSX→JS emit) at **v6.1.41** · **v6.2.x** platform expansion — bare-metal target + the dependency model — at **v6.2.52** · **v6.3.x** language refinements (closures with lexical capture, monomorphized generics, async/await, native f64/f32) at **v6.3.45** · **v6.4.x** staging → long reactive minor at **v6.4.86**, carrying the SIMD compute arc from 128-bit f64 vectors to a full packed stack (f32/f64/integer 128-bit + 256-bit AVX2) on all four backends · **v6.5.x** performance quality / generated-code quality, then a long reactive + repair tail, at **v6.5.73** (2026-09-06 — there is no `.74`; that number was re-cut as 6.6.0) · **v6.6.x** value-form `Result` / `Option` / `Either` (the minor's one breaking change, shipped with the ecosystem migrated at source) + language ergonomics, at **v6.6.20** (2026-10-07). **RISC-V rv64 shipped as a cross target at 6.8.2** (2026-12-24, RV64GC Linux) **and as a native release at 6.8.4** (2026-12-25: an archive and the installer; there is no source install there, because the seed is an x86_64 program); ⛔ no AGNOS program or kernel runs on RISC-V: agnos's is the 1.9x line. v5.x is fully closed (v5.11.69, 2026-05-19); the standalone `bridge.cyr` step was retired at v5.11.66 (chain shortened to `seed → cybs → cycc`). Toolchain pinned in `scripts/cyrius.cyml` via the `cyrius = "<version>"` field — manifest is single source of truth (no separate `.cyrius-toolchain` file). ⛔ Do **not** copy a cycc byte size or a `check.sh` gate count into this repo — the cyrius repo currently disagrees with itself on both. Cycle status, pin-lag spectrum, and active sweeps live in [`docs/development/state.md`](docs/development/state.md).

## Documentation Structure

```
Root files (required):
  README.md, CHANGELOG.md, CLAUDE.md, CONTRIBUTING.md, SECURITY.md, CODE_OF_CONDUCT.md, LICENSE

docs/ (required):
  architecture.md — system architecture overview (module map, data flow, tech stack)
  architecture.md (Kernel Layers section) — kernel layer decomposition (was architecture/kernel-layers.md, inlined 2026-05-09)
  design-patterns.md — recurring cognitive patterns across AGNOS decisions (through-line layer; accretion doc, becomes GA retrospective spine)
  philosophy.md — ideological basis (sovereignty, Temple, Hermetic role)
  history.md, timeline.md — project history and dated milestones
  development/state.md — live ecosystem state (Cyrius cycle, pin-lag, active sweeps, carry-forward)
  development/roadmap.md — completed, backlog, future, v1.0 criteria
  development/ignore/ — private and never committed: photos and network captures from the hardware, plans that name people or money
  development/planning/shared-crates.md — crate registry (full, incl. pre-1.0)
  applications/libs/README.md — v1.0+ stable library registry
  articles/ — thematic engineering articles (port sequencing, sovereign compiler, etc.)

docs/ (when earned):
  adr/ — architectural decision records
  guides/usage.md — patterns and examples

scripts/ (Cyrius project):
  cyrius.cyml — build manifest + deps (modern CYML format)
  src/boot.cyr — sovereign boot pipeline (Cyrius-native)
  src/iso.cyr + src/iso_plan.cyr — disk-image builder, and its manifest / layout / input checks
  tests/ — test suites
  archive-pre-cyrius/ — 34 archived bash scripts (Rust era, reference only)
```

**Doc-layer map** (if you're reasoning about where something belongs):
- `philosophy.md` = why AGNOS exists at all (ideology)
- `design-patterns.md` = why the decisions fit together as a system (through-lines)
- ADRs = why *this specific* choice (per-decision)
- `history.md` / `timeline.md` = what happened when (events)
- `development/state.md` = what's true *right now* (volatile state — versions, pins, sweeps, debt)
- `articles/` = specific thematic arguments (deep-dives on particular patterns)
- `CHANGELOG.md` per repo = what changed in v-N

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/). Performance claims MUST include benchmark numbers. Breaking changes get a **Breaking** section with migration guide.
