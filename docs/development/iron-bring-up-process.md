# Iron Bring-Up — Process

Process for bringing AGNOS up on a hardware target that does not exist yet. Per-target chronology lives in `iron-<target>-log.md`.

> ⚠ **Shell `grep` is aliased to a gitignore-respecting wrapper and `docs/development/` is gitignored — recursive `grep` SILENTLY misses every iron tracker. Always `command grep`.** Every `grep` in this document means `command grep`.

**Naming**: one `iron-<arch>-<class>-log.md` + one `iron-<target>-photos/` per target; never reuse a log across targets. Prefixes: `iron-nuc-zen-`, `iron-nuc-intel-`, `iron-rpi4-`/`iron-rpi5-`, `iron-skytech-`, `iron-x86-generic-` (last resort).

---

## TRUE

### Phase 0 — characterize before flashing anything

| # | Question | Consequence |
|---|---|---|
| 1 | Is the dev box the same machine as the iron target? | If single-machine, a serial cable is **structurally unavailable**; post-mortem signal must survive a triple-fault reset on the same hardware. |
| 2 | What CPU class? | AMD Zen has SMEP+SMAP, RDRAND, PDPE1GB; older Intel may lack `-cpu max` features; ARM is a different boot world. |
| 3 | What firmware / UEFI version? | Vendor UEFI 2024+ is strict-W^X: NX-marks `EfiLoaderData`, refuses self-patching `.text`, does not zero `AllocatePages` returns. |
| 4 | Legacy USB / XHCI Hand-off knob in BIOS, and does it *actually* work? | If absent or fake, plan a native XHCI + HID driver from day one. Verify behaviour, not the label. |
| 5 | Does `/dev/nvram` work on the live Linux you'd read CMOS from? | Some BIOSes set a non-standard CMOS checksum; the Linux `nvram` driver then rejects every read with `-EIO`. Fall back to `iopl(3)` + raw `out 0x70` / `in 0x71` (`scripts/src/read-boot-log.cyr`). |
| 6 | Which CMOS slots does the BIOS clobber on cold POST? | `read-boot-log --dump` reads 0x0E–0x7F; cold-boot several times, any slot that moves is BIOS-managed. On archaemenid the BIOS clobbers **0x42/0x43/0x44** every cold POST, so AGNOS signal slots live in **0x50–0x7F**. |
| 7 | USB topology; any PS/2 port at all? | No PS/2 ⇒ native XHCI + HID required. archaemenid has none and its firmware does not emulate PS/2 post-ExitBootServices. |

### The five-rung diagnostic-channel ladder

**RULE 1 — THE SINGLE-MACHINE RULE: if the dev box IS the iron target, a serial cable is STRUCTURALLY unavailable. Never recommend a channel that requires a second host on a single-machine setup. Three iron attempts were burned on exactly this misread.**

| Rung | Channel | Notes |
|---|---|---|
| 1 | Serial to a second host (UART / USB-TTL) | Highest bandwidth. **SKIP under Rule 1.** |
| 2 | `kprint` mirrored to the GOP framebuffer | Every `kprint*` writes to serial **and** the framebuffer whose address gnoboot captured into `boot_info + 0x48`. Works pre-shell; gives a continuous on-screen boot log. |
| 3 | Visual canary at kernel entry | ~26 bytes prepended to the boot shim; paints a 256-pixel stripe if `fb_phys != 0`. Proves the kernel reached instruction #1. **AMBIGUOUS ALONE** — no stripe means `fb_phys == 0` *or* the `jmp` never landed. Pair with rung 4. |
| 4 | CMOS persistent boot-log | 8-byte raw-asm writes per checkpoint that **survive a triple-fault reset**. Two slot pairs (gnoboot, kernel), each `(checkpoint counter, magic byte)`; the magic distinguishes "this stage ran this boot" from stale CMOS. Read back with `read-boot-log`. |
| 5 | MSI-X / interrupt-driven log to framebuffer | Post-MVP. Lets in-kernel drivers log without polling. |

### The premise-audit gate

**RULE: if one bug has consumed 3+ diagnostic rounds of stamp-and-bisect without resolving, STOP instrumenting and `command grep -r` `docs/development/`.**

The nuc-zen arc burned **NINE iron attempts and ELEVEN repair letters (F→N)** chasing a bug inside a memory-isolation test block. **Repair (O) — deleting the block entirely — landed only when the prior-art doc was re-read** and confirmed the block was post-MVP work already flagged as not on the MVP boot path. **The justification was on disk the entire time.**

Four trigger patterns:
1. The bisector ladder has more entries than the function it bisects has lines.
2. Each new repair narrows the death **window** but never changes the death **stage**.
3. You are considering instrumentation that follows from no hypothesis ("stamps everywhere, see what fires").
4. The bug only appears after a particular BIOS state transition (save-and-exit vs warm reset) — probably racy state, probably not where you have been looking.

When it fires, in order: (1) `command grep -r "<failing-function>" docs/development/`; (2) commit history of the failing file for a known-fragile path; (3) re-read the code as if someone else submitted it and ask whether the function belongs on the MVP path at all; (4) only then return to instrumentation. The answer is usually in step 1.

### The MVP-to-X re-audit pattern

**Before adding a subsystem to close a gap, `command grep` to confirm the gap is real.** The nuc-zen "MVP-to-typeable-shell gap" listed three items — fb glyph renderer, serial→fb mirror, USB keyboard. **Two of the three were already implemented**: `fb_console.cyr` had shipped an 8×8 CGA font plus `fb_putc`/`fb_print`/`fb_println` weeks earlier, and `kprint.cyr` had been mirroring serial+fb since the post-Repair-P cleanup. Only USB keyboard was a real gap. Cost of skipping the audit: a day or two implementing something that already existed.

### Repair-letter convention

- One letter per in-flight fix; resets per cycle (new minor → back to A). nuc-zen used Repairs A–P across Attempts 9–29; O and P were load-bearing for the close.
- **Assigned when a fix is PROPOSED, not when it lands.** A repair may stay proposed across several attempts when its premise depends on the previous burn's outcome.
- **Cross-reference the LETTER, never line numbers** — line numbers rot, letters are stable.
- At cycle close the per-letter entries **fold into the CHANGELOG's Fixed / Changed sections** and the scaffolding is dropped. It is working notation, not release history.

### Per-attempt log entry

`### Attempt N — YYYY-MM-DD HH:MM TZ → STATUS`, then **Symptom** (VERBATIM observed output — readers grep on literal strings), **Hypothesis** (citing the attempt that informed it), **Build under test** (artifact / bytes / cyrius pin for `agnos/build/agnos` and `gnoboot/build/BOOTX64.EFI`), **Verification gate** (success / partial / failure), **Outcome** (post-burn, photo ref), **Repairs proposed for N+1** (one line each). Timestamps approximate. Photos: `iron-<target>-photos/attempt-<N>-<descriptor>.jpg`.

### Walls on any new UEFI x86_64 target

| Wall | Mechanism | Mitigation |
|---|---|---|
| GRUB MB2-EFI dies under strict W^X | `grub_relocator64_efi_boot` self-patches its own `.text` via `movabs` to set kernel register state; 2024+ firmware refuses (`X64 Exception 0E #PF, ErrorCode 0x3 P=1 W=1`). | Path C (gnoboot). **GRUB-multiboot2-EFI is dead** — do not revive by patching GRUB. |
| `AllocatePages` returns undefined contents | UEFI 2.x §7.2. OVMF happens to return zeroes; real firmware leaves POST scratch, so `.bss` reads garbage and triple-faults at first reference. | gnoboot zeroes the BSS gap over `[p_filesz, p_memsz)` after the segment read. |
| `EfiLoaderData` is NX-marked | A `jmp` into it silently #PFs on iron (OVMF runs from LoaderData regardless, masking it). | Allocate the kernel destination as `EfiLoaderCode` (**1**), not `EfiLoaderData` (2). |
| **Scanout geometry ≠ reported geometry** (the banded-glyph / "tiled-DCC" wall) | ⛔ **NOT tiling and NOT DCC** — that thesis stood two months and was wrong. **Root cause (agnos 1.55.28): a surface/raster SCALE mismatch.** Firmware leaves an **800×600 surface DCN-scaled to 2560×1440** while `boot_info` reports the OUTPUT geometry, so the console renders 2560-wide and smears. Viewport `0x5EA` = `0x02580320` (800×600), real pitch `0x607` = **832 px**, `SCL_MODE 0x0CEC` = 1 (active, not bypass=6). The 1.33×-wide-ellipse artifact is exactly (2560/800)/(1440/600) = 1.333. | `gpu_scanout_matchgeom`: **read** the real viewport + pitch and override the console geometry. **READ-ONLY, no register writes.** ⛔ Writing the "correct" pitch 2560 to `0x607` under the OTG lock **BLACKED THE PIPE AND HUNG THE BOX**. Evidence: `prior-art/dcn-hubp-regdump-p4-anchor-iron-0720.txt`. Residual: the ~84 boot lines painted before the register aperture maps are still banded — accepted (until agnos 1.56.37, 2026-08-03: the panel is now held until the geometry is verified and the early log is replayed from klug, and 1.56.38 moved the native modeset to boot time). |
| **USB-HID keyboard: legacy SMM PS/2 emulation is off** | Modern firmware does not emulate PS/2 over XHCI post-`ExitBootServices`; input never reaches port 0x60. Native XHCI+HID-boot driver shipped agnos 1.30.0–1.30.5; MVP gate cleared **Attempt 68, 2026-05-18, agnos 1.30.9**. Two root causes cost the arc most of its burns, and both will recur on new silicon: **(a) the PORTSC double-mask** — `xhci_portsc_write` re-applied `& XHCI_PORTSC_NEUTRAL` to an already-neutralized-and-OR'd value, stripping **PR (bit 4, 0x10, RW1S)** which is correctly *excluded* from NEUTRAL, so every PORTSC.PR write across Attempts 32–54 wrote PR=0 and the controller correctly absorbed it (13 falsified hypotheses over 5 days / 19 attempts). Final masks: `RO=0x40003C09`, `RWS=0x0E00C3E0`, `NEUTRAL=0x4E00FFE9`, `W1C=0x00FE0002`. **Neutralization is a ONE-SHOT operation; the OR-in of RW1S bits is final** — EDK2 and Linux both do it that way. **(b) the IMAN.IP edge** (agnos 1.53.7) — MSI-X fires on the IP **0→1 edge** (xHCI 1.2 §5.5.2.1); the ISR EOI'd the LAPIC and advanced ERDP but never W1C-cleared `IMAN.IP`, so exactly ONE interrupt ever arrived. Fix: write `IMAN = 0x3` at the TOP of the poll handler. **QEMU regenerates the message regardless (lenient); real AMD FCH enforces the edge.** Iron-validated 2026-07-10. | Plan a native XHCI + HID-boot driver from day one on any target answering "no" to Phase-0 Q4/Q7. Historical scope: [`../archive/usb-hid-keyboard-driver-shipped.md`](../archive/usb-hid-keyboard-driver-shipped.md). |
| `/dev/nvram` dead on the live Linux | Non-standard BIOS CMOS checksum ⇒ `-EIO` on every read. | `iopl(3)` + raw port IO. No kernel driver needed. |
| BIOS clobbers CMOS slots each cold POST | Vendor-specific beyond the RTC's 0x00–0x0D. | `read-boot-log --dump` to find the safe range; AGNOS uses 0x50–0x7F. |
| gnoboot banner overlaid by the kernel banner | Cosmetic. gnoboot prints at firmware-font row height (~14 px); `fb_console` starts at y=8 with 8-px glyphs, so the kernel wins the row without erasing above it. | Accept, or `fb_clear_rect(0, 0, W, 8)` right after `fb_console_init()`. |

### Two Cyrius gotchas surfaced by iron work — **worked around in the kernel, never patched in place**; filed upstream at `cyrius/docs/development/issues/YYYY-MM-DD-<issue>.md`

1. **Module-scope initializers.** A top-level `var X = <literal>;` was not honored at runtime — the gvar-init block never executed in a `kmode==1` boot, so the declaration read **0** forever. Workaround: explicit assignment at the top of `init()` before any other code. This class cost a **ten-repair-letter ladder (FF→QQ)** chasing silicon quirks: `XHCI_CMD_TIMEOUT_SPINS = 10000000` read as 0 (so `while (wait < 0)` exited immediately) and `XHCI_EVT_RING_SEGMENT_SIZE = 256` read as 0 (so the ERST entry gave the controller **no event-ring slot** to post Command Completion Events into) — `events_seen=0` every burn. Fixed at the language level in **cyrius 5.11.64** (image-static init for literal-RHS gvars, all backends). The unlock was reproducing the identical symptom on a completely different controller under QEMU, which proved silicon could not be the cause.
2. **Positional `[rbp-N]` asm-block offsets.** Convention documented at `ring3.cyr:25` — **params at `rbp-0x08`, `-0x10`, `-0x18`; new locals start at `rbp-0x20`.** Multiple iron walls have been a single asm block with the wrong offset.

### Cycle close — five conditions for "iron-validated"

1. Cold boot lands at the AGNOS shell prompt on the target's own display.
2. The full kernel init log renders coherently on the framebuffer — no scrambled digits, no missing labels.
3. CMOS reaches the highest kernel checkpoint the build is designed to print before shell launch.
4. The post-mortem `read-boot-log` reads cleanly, i.e. the CMOS slots are stable.
5. The remaining gaps are **NAMED** — known blockers with a scoping doc and a roadmap entry, not unknown unknowns.

Fold all in-flight repair letters back into release-history form before tagging. **The per-target log stays OPEN — never archive it.** It is a living record of that hardware.

---

## FALSIFIED

| Killed | What killed it |
|---|---|
| **Path A** — ELF64 + multiboot2 via GRUB on UEFI | GRUB self-patching its own `.text` under strict W^X (2026-05-13). Do **not** revive by patching GRUB. Four workarounds already rejected: vendored GRUB fork, Linux-Boot-Protocol/bzImage pretender, loose-W^X OVMF rebuild, Path-B hand-rolled long-mode-exit prologue. |
| **The tiled / DCC scanout thesis** (OSDev #57150) | agnos 1.55.28 — the cause was a surface/raster **scale** mismatch. Neither parked remedy (HUBP `clear_tiling` port, simpledrm-style shadow-buffer console) was needed. |
| **GOP-side `SetMode` as a scanout workaround**, both shapes | Same-mode re-arm (gnoboot 0.4.1, Attempt 74) and different-mode bounce (gnoboot 0.4.2, Attempt 78) both produced **no visible flicker on VGA or HDMI** — AMD Zen UEFI elides both call shapes. Never re-propose on AMD iron. |
| **MTRR-UC overrides PAT-WC on the framebuffer** | Attempt 74 — installing MTRR-WC left the corruption unchanged **and locked the box** (suspected AMD `SYS_CFG_MSR` MtrrLock ⇒ `#GP(0)` on `wrmsr`). A nominally diagnostic change made things strictly worse and masked the real failure. Call sites removed at Attempt 76, bodies deleted at 1.30.12. |
| **"Quiet Boot reports a non-BGRX PixelFormat"** | The first CMOS geometry stamp (Attempt 71): `pf=1` (BGRX) under Quiet Boot, identical to VGA-spec. This was the hypothesis the whole cycle opened on. |
| **The ten-letter xHCI silicon-quirk ladder** (FF→QQ, Attempts 57–63) | Every letter falsified, and none *could* have been right — the bug was compile-time (see Cyrius gotcha 1). Includes Repair GG, which **proved AMD-Vi was firmware-enabled and successfully disabled it** (`amdvi: cap@64 mmio=4247781376 en=1` → `amdvi: disabled, ctrl_rb=0`) and the symptom persisted — eliminating the strongest platform-side DMA-gating candidate. |
| **The 13-hypothesis PORTSC "silent-absorb" ladder** (5 days, 19 attempts) | Not one hypothesis touched `xhci_portsc_write`, so every fix was downstream of a register write that never happened. |
| **Zero-risk convergent hygiene is a fix** | Repair NN landed two convergent prior-art divergences (ERDP before ERSTBA, 3-of-4 sources; CRCR after interrupter setup, 2-of-4) and `events_seen=0` persisted. They remain in the code as spec-correct hygiene. Being right is not being load-bearing. |

---

## OPEN

- **Rung 5** (MSI-X interrupt-driven framebuffer logging) is specified but unbuilt.
- **The pre-boot geometry window**: the ~84 kernel lines painted before the register aperture maps cannot yet read the real scanout geometry. Two deferred options, by risk: (1) agnos PCI-finds the GPU, maps BAR5 and reads viewport `0x5EA` before `fb_console_init`; (2) gnoboot reads the DCN viewport pre-ExitBootServices and writes real geometry into `boot_info` at +0x50/+0x54/+0x58. ⭐ **Closed another way at agnos 1.56.37–1.56.38 (2026-08-03/04)**: the kernel defers painting until `gpu_scanout_matchgeom` verifies the geometry, then replays the early log from klug, and the native modeset now runs at boot. Neither deferred option was needed. The 1.57.0 burn shows native 2560×1440 with the scaler in bypass.
- **The Intel cross-check is INCONCLUSIVE, not negative** (Attempt 79): the z890 box would not boot the AGNOS USB at all, and archintel had **no BGRT table** (so archaemenid's trigger condition is absent), a hybrid GPU whose NVIDIA dGPU took fbcon primary, and simpledrm rather than efifb. The parked discriminator — a single-iGPU Intel box with BGRT-publishing firmware — is still untested.

---

## Prior art

- [`uefi-boot-prior-art.md`](uefi-boot-prior-art.md) — how Linux, FreeBSD, OpenBSD, Windows and Limine boot under UEFI. Read first.
- [`path-c-sovereign-uefi.md`](path-c-sovereign-uefi.md) — the production handoff: gnoboot → kernel, **RDI = physical address of a 128-byte (0x80) `boot_info`** since gnoboot 0.7.1 (2026-08-29; 120 bytes / 0x78 through 0.7.0, still struct version 2), magic `0x41474E4F` ('AGNO'). ⚠ Any doc still saying "80-byte" is quoting gnoboot 0.1.0's version-1 size (it grew to 112 bytes at 0.2.0 and 120 at 0.4.0).
- [`prior-art/path-a-elf64-multiboot2.md`](prior-art/path-a-elf64-multiboot2.md) — dead end; prior-art for *why* Path C exists. Do not start a bring-up here. [`iron-nuc-zen-log.md`](iron-nuc-zen-log.md) — the canonical example arc, Attempts 1–29.
- `prior-art/*.txt` — the raw iron captures. Reference by filename; never edit.
