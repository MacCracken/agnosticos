---
name: AGNOS Ecosystem State
description: Live state only — kernel head, last burns, cyrius pins, the open cycle (none right now), what stays open, closed-arc ledger, pointers
type: state
---
# AGNOS Ecosystem — Current State

> **⛔ 80-LINE HARD CAP. NOT A LOG.** A 2026-07-28 prune of ~170 lines regrew to 376 by 07-31 — a one-time prune does not hold, a cap plus a destination does. Burn narrative goes to **[`iron-nuc-zen-log.md`](iron-nuc-zen-log.md)**, the canonical log for NUC work (operator, 2026-09-28); the older logs are archived. Over 80: cut prose, never facts.

**Last refresh** 2027-01-01 — **voyager**, the web browser, is begun (0.0.2, QEMU only) · the desktop has a new pointer with two arrows to choose from, the Super key, titles, keys with Ctrl, and icons for programs and files (aethersafha 0.22.1, crab 0.15.0, settle 0.2.0, puka 0.8.0, QEMU only), and **the desktop arc is paused** (operator, 2027-01-01; where it goes on is in aethersafha's `docs/development/roadmap.md`) · agnos 1.59.2 is released and the burn waits for kiran's port and the projects beside it, cyrius 6.8.8 is out (2027-01-01), and the ML / AI arc is paused; the desktop is unchanged on iron since 2026-08-22. Verify any single item against the live `VERSION` / `cyrius.cyml` before acting.

## Kernel head
- **agnos 1.59.2 — released 2026-12-31, built + gated, NOT burned.** The hardware run waits for kiran's port and the projects begun beside it, and was to come before any cyrius pin moves (operator, 2026-12-30; since 2027-01-01 the pins wait for cyrius 6.8.9 instead); it is to be a review of all the work ([plan](ml-ai-handoff.md#the-hardware-review-wanted-by-the-maintainer)). ⛔ **Nothing after 1.57.1 has run on iron**, and agnos's `build/agnos.burn-tag` is stale (1.57.14). The unburned span, per the agnos [`CHANGELOG.md`](https://github.com/MacCracken/agnos/blob/main/CHANGELOG.md):
  - **1.57.2–1.57.10:** a kernel-embedded TrueType face · per-process kernel stacks · the blocking model (`kill`#16 acts, sockets have owners, `#106`–`#108`) · VT-d translation (QEMU q35 + `intel-iommu` only).
  - **1.57.11–1.57.12:** ZFS, read-only and then read-write (a single-vdev pool).
  - **1.57.13:** VT-d queued invalidation · `#109 sock_send_dl`, `#110 console_mode`, `#111 fd_kind` and SIGWINCH · aarch64 compiles and links.
  - **1.57.14–1.57.16:** toolchain moves to cyrius 6.6.20, 6.7.9 and 6.7.18.
  - **1.57.17:** crash-atomic ext2 `rename#31` over an existing file · `flock#59` on directories · `epoll_wait#21` waits.
  - **1.57.18:** `#112 chdir`, `#113 getcwd`, `#114 power_source`, `#115 fsync` (it has a Breaking section).
  - **1.57.19:** smoke and spawn-lane repairs.
  - **1.57.20** (2026-12-11): ext2 / ext4 files past 4 MiB and freeing extent files · directories that grow · a UDP listener queue · `#116 boot_kernel` (needs gnoboot 0.10.0, released).
  - **1.58.0** (2026-12-21): ring-3 threads, `#117`–`#120` (no program uses them yet: cyrius has the peers since 6.8.1, and agnos still pins 6.7.24) · appends append · `epoll` on pipes and raw keys · a hardening sweep (it has a Breaking section).
  - **1.58.1** (2026-12-21): FAT and exFAT files are written in place, where opening one for writing emptied it · an fd does only what it was opened for.
  - **1.58.2** (2026-12-21): one lock for every GPU call. QEMU drives no GPU, so its issue stays open until `gplk iron` runs on archaemenid.
  - **1.58.3–1.58.4** (2026-12-26, 12-27): rectangle fills and copies wait for the GPU once per 256 rows, not once a row · a TLB shootdown waits for a CPU in a long system call.
  - **1.59.0** (2026-12-28): it loads FAE, AGNOS's own executable format, beside ELF · a program replaced while it loads no longer runs as a mix of both. Full sweep 101 of 102 (the known red row). · **1.59.1** (2026-12-29): a warm restart comes back up, where every second boot panicked in QEMU. · **1.59.2** (2026-12-31): both Super keys reach a program (usages `0xE3` and `0xE7`).

  Next free syscall: `#121`. Next in the line: FAE's hash made faster, with the move to cyrius 6.8.x. The **Intel platform** (i225-V NIC) is 1.60.x after it (operator, 2026-12-28).
- ⭐ **Last burn — 1.57.1, 2026-09-08, PASS** ([card](iron-nuc-zen-log.md#tracker-iron-v4), capture [`kernel-1.57.1-burn-iron-0908.txt`](prior-art/kernel-1.57.1-burn-iron-0908.txt)): zero faults at 4 cores; `tlm` + `mlist` exit 95 — the first iron run of the chakshu telemetry repairs, and the AP idle-park fix confirmed on four real cores. ⛔ The HID-stall test was **VOID, not failed**: agnos binds ONE xHCI controller and archaemenid has two, the stick sat on the other one, and a stall has no software trigger (procedure on the card).
- Earlier this stretch, all PASS: **1.57.0** 2026-09-07 — the first cyrius-6.6-built kernel runs on iron ([card](iron-nuc-zen-log.md#tracker-iron-v3)) · **1.56.60** 2026-09-03 — `mountlist`#104 and the first ring-3 `#99` on iron, logged four days late ([card](iron-nuc-zen-log.md#tracker-iron-v2)) · **1.56.53** 2026-08-30 — the seven-cut validation burn: TSS I/O-map + `#DF` IST1 first iron runs, a real DHCP lease, DNS and an HTTPS fetch ([card](iron-nuc-zen-log.md#tracker-iron-v1)). ⚠ The 1.57.0 and 1.57.1 burns were taken past a RED `burn-prep` on purpose — `naad-ring3`, a cyrius parser bug, not agnos.
- **Desktop** — burns 2026-08-14 → 08-19 emptied the defect list from burns 2–8 (the background flicker closed 2026-08-19, aethersafha 0.16.18); the 08-22 burn opened new items (puka's `ls` columns, the frame cost). ⚠ **Measured 2026-08-22: the desktop runs ~7–15 fps on iron, and the clear is not why**; the phase instrument built to attribute it (0.16.27) has not burned. Since then aethersafha ran a Rust-parity arc and deleted `rust-old/` (0.17.x, 2026-10-09/10), and **0.18.2** (2026-11-06) is its first P(-1) pass: 38 of 44 findings fixed, and a CPU frame ten times faster. **0.18.3** (2026-12-22) marks a window whose client has gone; **0.18.4** and **0.18.5** (2026-12-26) keep a maximized window's title bar clear of the panel and send the GPU far fewer fills (one terminal: 2,814 → 966 packets a frame, counted, not timed). **0.19.0–0.19.8** (2026-12-29, 12-30) give it its new look: a panel with windows, clock and gauges, a Leave panel, settings, a remembered theme. **0.19.9** and **0.20.0** (12-31): a window goes with its program, a program that breaks is named, Super does what Ctrl does (needs agnos 1.59.2), and programs that ask get keys with Ctrl, a title and a pointer. **0.21.0** (2027-01-01): a new pointer, smooth and in the theme's colours, and a panel that no longer holds a frame up for 76 ms. **0.22.0** (the same day): an icon for each program, read from SVG by **rekhachitra**, as crab 0.15.0 has for folders and files. None of it has run on iron. Live handoff → [`aethersafha/docs/development/desktop-arc-handoff.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/desktop-arc-handoff.md) — this repo's [`planning/desktop-arc-handoff.md`](planning/desktop-arc-handoff.md) is a self-marked-stale 2026-08-10 copy.
- **1.56.45 → 1.56.60** in one line: console line preservation · `#99 proclist` · `#100 icmp_echo_ex` · mouse wheel · `#101 readdir_at` · the size-multiply overflow class and a toolchain pin `build.sh` now ENFORCES (1.56.51 — before it the pin was inert for the kernel build) · the ring-3 TSS I/O-map hole closed (1.56.52) · `#102 lstat` · `#96 fork` shipped (1.56.54, corrected 1.56.55) · `#103 statfs` · kernel-log timestamps · `#104 mountlist` · a recovery shell that can power off. `#105 blkstats` was minted and **withdrawn** within 1.56.59 (the cyrius peer's tombstone followed at 1.56.60).

## Cyrius pins
| Repo / project | Pin |
|---|---|
| 158 repos, plus this repo's boot pipeline (`scripts/`): every project but those below | **6.7.24** |
| bazaar, which waits for zugot's next tag | 6.7.18 |
| ganita, mabda, patra, sakshi, sandhi, sankoch, yantra, yukti (6.8.6) · bayan, niyama, sigil, vani (6.8.7) · vidya (6.8.8), by their `main` on GitHub: developed on another machine, so older checkouts here | **6.8.x** |
| cyrius released (newest tag) | **6.8.8** (2027-01-01). ⛔ **AGNOS stays on 6.7.x until 6.8.9 is released**: propose no pin move to 6.8 before. Then the projects probably move in one sweep, so that what it turns up is repaired before 6.8.x closes, because 6.9 will take little repair work (operator, 2027-01-01). voyager's 0.1.0 is its move to 6.8.9. 6.8.x is the RISC-V minor: a riscv64 Linux machine installs cyrius from a release of its own since 6.8.4. Since 6.8.6 a build leaves dead code out by default. ⚠ **cyrius's live tree, its open issues included, is on another machine**, neither here nor on GitHub |

Hard floor: `symlink` #63 needs `sys_symlink` ⇒ cyrius ≥ 6.3.6. **Since 1.56.51 `build.sh` compares the root pin against the `cycc` that will compile and FAILS on drift** (`AGNOS_ALLOW_PIN_DRIFT=1` overrides); ⛔ every "byte-identical across a pin move" result recorded before it compared a binary to itself. Cyrius is hands-off ([[feedback_cyrius_hands_off]]) and pin lag is often deliberate ([[feedback_sovereignty_over_slip_at_base]]).

## Cycle — agnos 1.59.2 is released; the burn waits for kiran's port

**1.58.0, 1.58.1 and 1.58.2 were all released on 2026-12-21, 1.58.3 on 12-26, 1.58.4 on 12-27, 1.59.0 on 12-28, 1.59.1 on 12-29 and 1.59.2 on 12-31.** The first three close the four issues filed that day from thoth and hoosh, and the FAT / exFAT and fd-access ones the sweep filed. Left for 1.58.x, per agnos's roadmap: fixes from the hardware run · the native build program · the out-of-band exec path · several TCP segments in flight · the ZFS ownership lock. Five issues came since: one from the 1.59.0 sweep (a directed yield sometimes waits for the timer; 1.58.4 does it too), one from thoth (without a GPU, a console line covers the desktop) and three from kriya (a directory open follows a link · every failure is -1 · `stat` names no filesystem and fails on FAT). ⛔ **Do not open the next one without the operator naming the number** ([[feedback_no_unprompted_version_bumps]]). The owed iron burn covers everything after 1.57.1; agnos's roadmap lists the checks (*Owed on hardware*). **Its card and tracker row are not written yet.**

**Still open** (agnos [`roadmap.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/roadmap.md) is the authority): **aarch64 compiles and links since 1.57.13 but has never booted** · **IPv6 is absent** end to end · **no program finds a host by name on AGNOS through the stdlib or sandhi** (found by voyager; filed in both on 2026-12-31; taar's users are not affected) · the syscall ABI gate is red by design until agnos moves to cyrius 6.8.x, which carries `#117`–`#120` · HID, uncertain until a burn **with the mouse attached**: the mouse half of the one-shot deferral and whether the composite keyboard's phantom mouse interface is mute; `hid_recover_halted()` has never executed on iron — closed as a *work item* by operator ruling 2026-09-21, since a controller halt cannot be provoked on demand; the code stays as a fail-safe.

⚠ **Printing the klug log destroys the klug log** — the ring is fed by every console-bound ring-3 byte, so a console dump re-appends it. `run /bin/klug > /f.txt` is required. Unfixed **by decision**; the header that hid it was corrected at 1.56.48.

**HDMI audio — ⏸ SHELVED 2026-08-11 after five burns.** Full evidence ledger: [`iron-nuc-zen-log.md`](iron-nuc-zen-log.md). ⭐ **Every source-side observable says PLAYING and there is no sound.** ⛔⛔ **tap 1 is frozen at `4dc450` across five burns and two DTO values** ⇒ "stuck instrument" leads; **tap 1 must not be cited as evidence until re-validated**. ⚠ Arm 1 was never a valid control, so **sequencing is re-opened**. ⛔ **Do not resume by re-running any instrument in the ledger** — this leg needs an oracle that observes the **WIRE**. ⚠ 1.57.5 moved the AZ audio-descriptor write to a new ordinal, so the audio path wants a re-burn before any old result is compared.

⛔ **TCP-on-loopback is RETIRED as the WRONG PRIMITIVE for local display IPC** (operator ruling 2026-08-03) — **replaced, not deprecated**: `chan_*` on `#97`, no codename ([[feedback_naming_lanes]]). Design → agnos `planning/ipc.md` §9–§10.

⛔ **The rigged greens stay retracted — and must not be over-retracted either.** `AETHERSAFHA_SETU_SELFTEST` / `MISHRAN_DUPLEX_SELFTEST` set `net_ip = 0x7F000001`; the hooks are deleted and every green resting on them is gone, including 1.53.x's two-proc column. ⭐ **But post-`net_src_for` (1.56.34) it worked un-rigged** — the hook-scanning harness still reaches 2/2.

⚠ **Desktop-arc negatives still standing** (the positives live in aethersafha's CHANGELOG): `#98` RESYNC is **not** iron-proven — the ring never overflowed; `#91` has no correct consumer and batched `#92` is unreachable. (No longer a negative: the **`#86` slot ceiling** held at **16 on all three compositor runs** in one boot on 2026-08-22, after setu 0.8.6 fixed the per-run slot loss — aethersafha CHANGELOG.)

⚠ **Worktree hazard, standing:** two sessions sharing `/home/macro/Repos/agnos` makes any `check.sh` / `sweep.sh` result **un-attributable**. It bit once (2026-07-31) and recurs the moment it happens again. A second session on this tree means **stop**, not "check the sizes".

## Closed arcs — history lives in the owning repo's CHANGELOG
1.31.x storage · 1.32.x networking · 1.33.x ext2/4 write · 1.34.x FAT/exFAT write · 1.35.x comms · 1.36.x refactor · 1.37.x ext4 extent-alloc · 1.38.x jbd2 ·
1.39.x VFS write-lift · 1.40.x exec-from-disk · 1.41.x shell→agnoshi · 1.42.x perf/sysinfo/klug · 1.43.x graphics/DOOM · 1.44.x preemptive sched ·
1.45.x TLS→net-tools · 1.46.x SMP · 1.47.x fault-resilience · 1.48.x FAT/exFAT perf · 1.49.x >256 MB RAM · 1.50.x full-RAM + high-VA mmap · 1.51.x pkg-mgr
kernel surface + net RX-IRQ · 1.52.x HDA audio · 1.53.x kernel FP/SIMD · 1.54.x GPU compute · 1.55.x display/scanout + ATOM · 1.56.0–1.56.38 3D raster,
modeset, native scanout + console pan · 1.56.39–1.56.44 the desktop's kernel half (channel band, pointer, PS/2 deleted, shader pipeline) · 1.56.45–1.56.60
consumer syscalls, audit hardening, power · 1.57.0–1.57.1 the cyrius 6.6 move. All iron-validated **except the exFAT half of 1.34.x** (FAT32 writes and the 1.39.x shell verbs ran on iron at 1.40.13; exFAT writes, power-cycle persistence and a host `fsck` have no iron record), **the two-proc half of 1.53.x** (retracted
2026-08-03, see the rigging note; FP/SIMD stands) and **HDMI audio** (shelved). ⚠ In 1.56.45–1.56.60 the kernels burned PASS (1.56.53, 1.56.60) but only part of the
new surface ran there — `#99` and `#104` did; `#96 fork`, the recovery shell's power verbs and the other new syscalls have no iron record. **1.57.2 onward is unburned**. MVP gate green since 1.30.9. Live SMP gates `exec_preempt=1` / `smp_sched_aps=1` / `smp_wake_enabled=1` — ⛔ IF=0 revert PROHIBITED.

## Pointers — the content lives at these, not here
GPU / display / HDMI audio → agnos [`planning/gpu.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/planning/gpu.md) · local
IPC → agnos [`planning/ipc.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/planning/ipc.md) · syscall ABI → agnos
[`agnos-userland-abi.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/agnos-userland-abi.md) · burns → [`iron-nuc-zen-log.md`](iron-nuc-zen-log.md) (canonical) +
captures → [`prior-art/`](prior-art/) · crates → [`planning/shared-crates.md`](planning/shared-crates.md),
[libs](../applications/libs/README.md), [binaries](../applications/binaries.md) · milestones → [`roadmap.md`](roadmap.md) · per-repo state → that repo's own `state.md` + `CHANGELOG.md`.

## Not here
The **ML/AI arc**, **Docker/ISO 0.1.0 arc**, **active sweeps** and **per-repo housekeeping** → the owning repo's docs, not here ([[project_agnosticos_role_meta_wrapper]]). Do not re-add them.
