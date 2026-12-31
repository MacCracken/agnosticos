# Boot / Firmware / Console — Prior Art

One ledger for the AGNOS boot chain: the sovereign handoff ABI, the UEFI post-ExitBootServices contract, the console font, the shell boundary, and every dead end that cost a burn.

---

## TRUE

### Sovereign `boot_info` ABI — normative and authoritative here

`RDI` = physical address of the struct at kernel entry (SysV arg 0). Magic `0x41474E4F` (`'AGNO'`), **not** multiboot2's `0x36D76289`; the kernel refuses a foreign loader on magic mismatch. `version` = 2. `struct_size` = **120 (0x78)**.

| Off | Field | Size | Notes |
|---|---|---|---|
| 0x00 | `magic` | u32 | `0x41474E4F` |
| 0x04 | `version` | u32 | 2 |
| 0x08 | `struct_size` | u32 | 120 (0x78) |
| 0x0C | `flags` | u32 | bit0 = serial enabled, bit1 = framebuffer present |
| 0x10 | `initramfs_phys` | u64 | 0 if absent; format-neutral (sovereign INDR, not cpio.gz) |
| 0x18 | `initramfs_size` | u64 | bytes, 0 if absent |
| 0x20 | `cmdline_phys` | u64 | NUL-terminated, 0 if none |
| 0x28 | `memmap_phys` | u64 | → `memmap_entry[]` |
| 0x30 | `memmap_count` | u32 | |
| 0x34 | `memmap_entsize` | u32 | firmware-reported; 0x30 or 0x38 |
| 0x38 | `acpi_rsdp_phys` | u64 | from UEFI config table, 0 if none |
| 0x40 | `efi_st_phys` | u64 | UEFI SystemTable*, for runtime services post-EBS |
| 0x48 | `fb_phys` | u64 | linear framebuffer, 0 if absent |
| 0x50 | `fb_pitch` | u32 | bytes/scanline (PixelsPerScanLine × 4 at 32 bpp) |
| 0x54 | `fb_width` | u32 | HorizontalResolution |
| 0x58 | `fb_height` | u32 | VerticalResolution |
| 0x5C | `fb_pixel_format` | u32 | 0 = RGB888x, 1 = BGR888x, 2 = bitmask, 3 = blt-only |
| 0x60 | `fb_mode_current` | u32 | GOP `Mode->Mode` |
| 0x64 | `fb_mode_max` | u32 | GOP `Mode->MaxMode` |
| 0x68 | `fb_size` | u64 | GOP `Mode->FrameBufferSize`; 0 ⇒ kernel falls back to pitch × height |
| 0x70 | tag stream / END | — | tags 8-byte aligned, `{u32 type, u32 size}`, terminated by type=0 |

Reserved tag types: `0` END, `2` boot_loader_name (UTF-8), `3` uefi_handle. Type `1` (framebuffer) was reserved in v1 and is now **inlined** — walkers MUST NOT expect a fb tag.

`memmap_entry` = `{u64 phys_addr, u64 size_bytes, u32 type, u32 attributes}`. Type enum: 1 usable, 2 reserved, 3 ACPI reclaim, 4 ACPI NVS, 5 bad, 6 boot-services code/data (now ours), 7 runtime-services (UEFI keeps). `attributes` forwards the UEFI memory-attribute flags verbatim.

**Why the framebuffer fields are inlined at fixed offsets rather than in the tag stream**: the agnos boot-shim canary reads `fb_phys` from raw asm at entry instruction #1 — before stack setup and before any cyrius fn call. Walking a tag stream in raw asm is impractical; inlining makes the canary 26 bytes.

⚠ **Three docs disagree on the struct size; 120 / 0x78 is correct.** `fb_size` was added at 0x68 in gnoboot 0.4.3 and END moved 0x68 → 0x70. Wire version stayed v2 because no consumer walks the tag stream — the kernel reads inlined fields at fixed offsets, so the END move is invisible. Stale and to be corrected: gnoboot's own `docs/architecture/001-sovereign-handoff-contract.md` (says 112 / 0x70); agnos `docs/development/state.md` and agnosticos `docs/doc-health.md` (both still say "80-byte boot-info struct" — the pre-0.1.0 v1 size). A pre-0.4.3 gnoboot leaves 0 at 0x68 and the kernel's `fb_size_or_fallback()` handles it.

### UEFI post-ExitBootServices entry contract

Converged across Linux EFI stub, FreeBSD `loader.efi`, OpenBSD `efiboot`, Windows `winload`, and Limine. This is the single most reusable artifact in the domain.

| Property | Contract |
|---|---|
| Entry mode | Long mode, ring 0, paging on, identity-mapped low memory |
| Page tables | UEFI's identity map (UEFI 2.10 §2.3.4). No loader hands off "proper" kernel tables; every kernel rebuilds its own |
| GDT | Firmware's survives; every kernel reloads its own. No contractual layout |
| IDT | Undefined. Every kernel installs its own |
| CR0 | `PG=1 PE=1 WP=1 NE=1` |
| CR4 | `PAE=1`; OSFXSR/OSXMMEXCPT typically set. **SMEP/SMAP NOT guaranteed** — kernel sets these |
| EFER | `LME=1 LMA=1 NXE=1` |
| Interrupts | `IF=0` |
| Direction flag | Clear |
| Framebuffer | Keeps displaying after EBS — just keep writing pixels |
| Memory map | **MUST be captured before EBS** — `GetMemoryMap` requires boot services |
| ACPI RSDP | Via `EFI_CONFIGURATION_TABLE` (`ACPI_20_TABLE_GUID` / `ACPI_10_TABLE_GUID`) while boot services live |
| Stack | Loader's allocation (typically EfiLoaderData, 64 KiB+); kernel switches immediately |
| Calling convention | SysV AMD64 (RDI = arg 0) everywhere except Windows (MS x64, RCX) |

**Two degrees of freedom, everything else is the firmware contract**: (a) loader+kernel as one PE binary (Linux UKI/stub) vs two (gnoboot+agnos, Windows, FreeBSD, OpenBSD, Limine); (b) data delivered via fixed struct (gnoboot, Windows, BOOTBOOT) vs request/response table (Limine) vs modinfo blob (FreeBSD).

**FreeBSD D30828 hazard**: `efi_copy_finish` (the historical `amd64_tramp` post-EBS relocation to physical 2M) could overwrite its own code when firmware loaded the trampoline near 2M — the well-known "freezes on certain UEFI firmware" class. Fixed in review D30828; modern non-copying staging runs the kernel from staging directly when it is below 4G, 2M-aligned, and low-4G is identity-mapped at handoff.

Loader sizes for trust-review scale: gnoboot ~35 KB · Limine ~100–300 KB · FreeBSD `loader.efi` ~700 KB · GRUB-EFI ~3 MB+.

### Three gnoboot rules earned on iron

- **UEFI `AllocatePages` returns UNDEFINED contents** (UEFI 2.x §7.2). QEMU OVMF happens to zero; real firmware leaves POST scratch, so kernel `.bss` reads garbage and triple-faults at first reference. gnoboot explicitly zeroes the BSS gap with a `store8(addr,0)` loop over `[p_filesz, p_memsz)` after the segment read.
- **Allocate the kernel destination as `EfiLoaderCode` (1), NOT `EfiLoaderData` (2).** Strict-W^X firmware NX-marks LoaderData, so a `jmp` into it `#PF`s silently on iron. OVMF runs from LoaderData regardless, which masks it.
- **The OVMF smoke REQUIRES `-cpu max`.** Default `qemu64` lacks RDRAND, so `pmm_init` → `kaslr_seed` → `rdrand_u64` faults silently and the kernel stalls at `Page tables: 1024MB mapped` (2026-05-13). Real iron has RDRAND.

**GOP capture-order rule**: UEFI 2.10 §11.9.1.2 permits firmware to reallocate the FB BAR and relocate `Mode->Info` on a `SetMode` call. So `mode_inf`, `max_mode`, `fb_phys`, `fb_size`, `fb_w`, `fb_h`, `pf`, `ppl` are all read **after** SetMode; only `cur_mode` is read before (it is the call argument).

### Scanout geometry — the real cause of the AMD Zen banding

Resolved at agnos **1.55.28**. The firmware leaves an **800×600 surface DCN-scaled to 2560×1440** while `boot_info` reports the OUTPUT geometry, so `fb_console` rendered 2560-wide and smeared. Fix = `gpu_scanout_matchgeom`: read the real viewport (HUBP `0x5EA` = 800×600) and pitch (`0x607` = 832 px) and override fb_console's geometry. **READ-ONLY, no register writes.** Anchored by `dcn-hubp-regdump-p4-anchor-iron-0720.txt` (`gpu: scanout sw_mode 0 dcc 0 hubp_pitch_px 832 fb_pitch_by 10240 pixfmt 8`; `rd 1543 832`, 1543 = 0x607).

Residual, accepted by operator decision 2026-07-20: the ~84 kernel boot lines painted before the register aperture maps (~log line 85, in `gpu_probe`) still band, because the real geometry is not readable until then.

### Console font

- Source: the **public-domain IBM VGA BIOS 8×16 ROM font** (in public use since 1981). `fb_font[1536]` = 96 glyphs × 16 bytes, replacing the hand-coded `fb_font[768]` 8×8 CGA table.
- Packing: `fset16(ch, hi, lo)` — `hi` = rows 0–7, `lo` = rows 8–15, **MSB-first** (bit 7 = leftmost pixel). Render reads `bits = load8(glyph + row)`, `on = (bits >> (7 - col)) & 1`.
- Verified against Linux `lib/fonts/font_8x16.c`: `fset16(0x41, 0x000010386CC6C6FE, 0xC6C6C6C600000000)` decodes to `00 00 10 38 6C C6 C6 FE C6 C6 C6 C6 00 00 00 00` — byte-for-byte match for `'A'`.
- **Cell split rule (load-bearing)**: `cell_w = 8 * fb_scale()`, `cell_h = 16 * fb_scale()`. **Every vertical extent uses `cell_h`** — `fb_fill_cell` y-loop, `fb_scroll_up` scroll distance and bottom-clear height, `max_rows = (height - FB_CONSOLE_Y0) / cell_h`, and both the newline and backspace Y advances. Audited clean across **8 sites** in `fb_console.cyr` (lines 469-485, 496-528, 544-545, 550-568, 590-599) at commit `75914e9`.
- `fb_scale()` policy collapsed from four tiers to **two**: `h <= 1200 → 1`, else `2`. With a real 8×16 font, scale=1 is legible at 1080p (16-px glyph = 1.5% of screen height); 2K+ gets a 16×32 cell.

| Font option | License | Verdict |
|---|---|---|
| **VGA 8×16 BIOS ROM** | Public domain | **CHOSEN** — drop-in shape match, no attribution coupling, 1,536 B |
| Spleen 16×32 | BSD-2-Clause (attribution) | Deferred quality bump; 6,144 B, multi-size |
| Terminus 16×32 | OFL-1.1, **RESERVED NAME** clause | Rejected — a modified version cannot ship under the name |
| Cozette 6×13 | MIT | Rejected — non-power-of-2 width breaks the clean `bits >> (7 - col)` pattern |

**kashi extraction cost**: the font tables were extracted out of `fb_console.cyr` into the `kashi` repo (2026-05-20) and vendored back at agnos 1.37.5 for **843,776 → 945,360 B (+101,584)**. kashi carries the full CP437 224-glyph range (0x20–0xFF) for both VGA 8×16 and CGA 8×8 plus `KASHI_FONT_VGA_9X16` and accessors, versus agnos's prior 96-glyph 0x20–0x7F single-font slice. `CYRIUS_DCE=1` flags 141 unreachable fns (48,203 B) and would reclaim roughly half; not enabled, to keep build behavior identical.

### Shell separation — outcome

Arc **hardware-closed at 1.41.15, burn `14115`, 2026-06-06**: agnsh types, echoes and dispatches on archaemenid (`help`/`mode`/`version` at the `[ASSIST] >` prompt) past a real DHCP lease.

- The in-kernel `shell.cyr` — a ~1150 LOC ring-0 REPL that read the keyboard directly (`kb_has_key` / `kb_read_scancode` / `scancode_to_ascii`) — is now a **recovery-only REPL**, shrunk **1149 → 813 LOC** at 1.41.8/1.41.9.
- `/bin/agnsh` in ring 3 is the interactive shell, exec'd from disk — **the first userland binary promoted to a system component**.
- **The verb-boundary split rule is "who needs the data."** User-facing verbs go to userland via syscalls: `help ps free uptime · cat ls cd pwd echo echo> touch rm mkdir rmdir mv ln sync · run · dns ping ntp date send recv tcp net · halt`. Kernel-internal diagnostics stay where the data lives: `lspci cpus pipe blkread disk parts jbd2 bench test`.
- **CWD is userland-owned.** agnsh tracks its own CWD and passes absolute paths to every syscall, so there is no kernel `chdir`/`getcwd`.
- **The gating prerequisite was CYRIUS-side, and the direction is load-bearing**: "Cyrius learns to emit agnos syscalls" (`CYRIUS_TARGET_AGNOS` — a `lib/syscalls_*_agnos.cyr` peer selected by a compiler `PP_PREDEFINE` target macro), NOT "agnos learns to answer Linux syscalls." The latter would erase the sovereign-surface / structural-immunity invariant. The agnos syscall table is canonical; the cyrius peer mirrors it, and they must stay in lockstep.
- ⚠ The prior burn `14111` (2026-06-04) cleared no-regression (exec/storage/net, real DHCP lease) but its **primary bar was UNOBSERVABLE**: ring-3 stdout was serial-only and archaemenid has no serial, so the agnsh banner was invisible and the boot LOOKED hung at `kybernet: exec /bin/agnsh`. Fixed at 1.41.12 by routing `serial_dev_write` through `kprint` (serial + FB mirror).

### Multiboot2 reference — kept only for reading old artifacts

Multiboot2 header, 48 bytes, 8-byte aligned, within the first 32 KB. It replaced multiboot1's `0x1BADB002 / 0x00000003 / 0xE4524FFB` (12 bytes, hardcoded at `fixup.cyr:738-740`).

```
0x00 u32 magic          0xE85250D6
0x04 u32 architecture   0x00000000   (i386, covers x86_64)
0x08 u32 header_length  0x00000030   (48)
0x0C u32 checksum       0x17ADAEFA   (magic+arch+length+checksum) & 0xFFFFFFFF == 0
0x10 ENTRY_ADDRESS_EFI64 tag: u16 type=9, u16 flags=0, u32 size=12, u32 entry_addr; 0x1C pad to 8-align
0x20 MODULE_ALIGN tag:        u16 type=6, u16 flags=0, u32 size=8
0x28 END tag:                 u16 type=0, u16 flags=0, u32 size=8
```

Tags deliberately omitted: `EFI_BS` (7 — not requested, so GRUB calls ExitBootServices itself), `INFORMATION_REQUEST` (1), `FRAMEBUFFER` (5), `CONSOLE_FLAGS` (4), `RELOCATABLE` (10).

MBI at `physical(RBX)`: `u32 total_size` @0x00, `u32 reserved` @0x04 (always 0), tag stream from 0x08 (8-byte aligned, END-terminated). Each tag: `u32 type` @0x00, `u32 size` @0x04 (includes the header; payload = size − 8), payload @0x08. Types: 1 BOOT_CMDLINE, 2 BOOT_LOADER_NAME, 3 MODULE, 4 BASIC_MEMINFO, 6 MMAP, 12 EFI64 (system-table ptr), 14/15 ACPI_OLD/ACPI_NEW (RSDP), 17 EFI_MMAP, 0 END.

**GRUB ELF requirement**: `e_shoff` must be non-zero and the section table valid, or `grub_elf64_get_shnum` rejects the binary the same way `grub_elf32_get_shnum` did. ELF64 section entries are 64 bytes (`shentsize = 64`) vs ELF32's 40.

---

## FALSIFIED

### ⛔ PATH A IS DEAD (2026-05-13). It must never be revived.

GRUB's `grub_relocator64_efi_boot` (`grub-core/lib/x86_64/efi/relocator.c`; stub `grub_relocator64_efi_start` at `lib/i386/relocator64.S:95-164`) patches **six `movabs %rax,<imm64>` immediates inside its OWN loaded `.text`** to set kernel register state. Positions verified via `.rela.text` offsets **0x342B–0x3471** mapping to `grub_relocator64_{rax,rbx,rcx,rdx,rip,rsi}` at `.text` **0x8AA–0x8F7**. Under OVMF 2024+ strict W^X those self-writes `#PF`.

Strict policy value `PcdDxeNxMemoryProtectionPolicy = 0xC000000000007FD5` vs bug-compatible `0xC000000000007FD1`. Strict makes `EfiLoaderData` non-executable AND makes loaded PE `.text` read-only at page granularity.

**The GRUB EFI64 stub performs NO long-mode-exit sequence** — no `cli`, no `lgdt`, no CR0.PG clear, no CR4.PAE clear, no EFER.LME clear via `wrmsr` — so an ELF32/EM_386 kernel triple-faults at its first instruction (32-bit opcodes decoded as 64-bit in long mode). Iron Attempts 3/4 produced a **bit-identical** `WARNING: no console will be available to OS` + silent reset; OVMF caught the same fault cleanly as **X64 Exception 0E `#PF`, ErrorCode 0x3** (P=1 W=1). On bare iron with no exception handlers it cascades to triple-fault → reset.

**Why Linux distros never trip it**: they boot via `linuxefi` / EFI stub, not multiboot2 — making the multiboot2 + GRUB-EFI path genuinely under-tested. **No public GRUB bug names `grub_relocator64_efi_boot` + W^X.** Nearest neighbours RH bugzilla 1858364 and 1691559 are both different issues. Fedora's Jan-2025 change proposal made strict NX the default for secure-boot edk2 builds.

Four Path-A workarounds considered and rejected:

| Workaround | Rejected because |
|---|---|
| Vendored patched GRUB fork (copy-before-patch trampoline) | Indefinite maintenance tail on an upstream fork |
| Linux Boot Protocol / bzImage pretender via `linuxefi` | Ties AGNOS's boot protocol to Linux's in perpetuity — anti-sovereignty |
| Loose-W^X OVMF rebuild | Diagnostic only; does not unblock iron |
| Path B — hand-rolled long-mode-exit prologue keeping ELF32 | Hand-rolls what GRUB should do; no path toward Path C |

**⛔ Cyrius was NOT at fault.** `EMITELF64_KERNEL` (cyrius 5.11.43, `src/backend/x86/fixup.cyr`) produced a correct ELF64 multiboot2 kernel that GRUB **accepted** — `grub-file --is-x86-multiboot2` PASS, RAX magic loaded, handoff prepared. The fault is upstream of any cyrius emission. **No cyrius issue was filed from that gate.**

### ⛔⛔ The tiled/DCC scanout thesis is FALSIFIED

OSDev #57150 names a real mechanism — AMD display engines can leave the scanout buffer tiled or DCC-compressed at GOP handoff while reporting linear pitch in `Mode->Info` — and it survived as the last standing hypothesis for two months. It was still wrong. The AMD Zen Quiet-Boot banded-glyph bug was resolved at **1.55.28** and the cause was a **surface/raster SCALE mismatch**, not tiling and not DCC (see TRUE § Scanout geometry). **NEITHER parked option — a HUBP `clear_tiling` port, nor a simpledrm-style shadow buffer — was needed.**

⚠ Three other docs still describe this as PARKED and are wrong: agnos `docs/development/state.md` (~line 468), agnosticos `docs/development/roadmap.md` (~line 282), and this file's predecessor `uefi-boot-prior-art.md` §8. agnosticos `state.md:68` records the resolution correctly.

### ⛔ Both GOP `SetMode` shapes are falsified on AMD Zen UEFI — never re-propose

| gnoboot | Form | Iron result | Attempt |
|---|---|---|---|
| 0.4.1 | `SetMode(gop, cur_mode)` — same-mode re-arm | No CRTC work observable; banded-glyph signature persists | 74 (2026-05-20) |
| 0.4.2 | `SetMode(gop, other) → SetMode(gop, cur)` — different-mode bounce | No mode-switch flicker on VGA or HDMI; signature identical to 0.4.1 | 78 (2026-05-20) |

Neither produced any visible flicker — consistent with the firmware **eliding the SetMode work** regardless of whether the requested mode differs. The GOP-side SetMode workaround is not a portable lever on AMD iron; the kernel-side reprogram is what Linux and FreeBSD actually ship, for exactly this reason.

### ⛔ The MTRR lesson (Attempt 74)

`fb_mtrr_install_wc(fb_phys, fb_size)` + `fb_audit_mtrr()` + `fb_audit_pci_bar()` were added on the hypothesis that MTRR-UC overrides PAT-WC (Intel SDM Vol 3A §11.5.2.2 / AMD APM Vol 2 §7.7.5 — MTRR-UC always wins). Iron falsified both halves at once: **the corruption was unchanged AND the box LOCKED UP post-`fb_console_init`**, suspected AMD `SYS_CFG_MSR` MtrrLock → `#GP(0)` on `wrmsr` to variable-range MTRR MSRs (AMD APM Vol 3 §3.3). Attempt 76 removed the call sites, recovering from "garbled visuals AND lockup" to "garbled visuals but typeable shell." 1.30.12 deleted the bodies plus `pci_cfg_addr` / `pci_cfg_read32` — **~150 lines and ~5 KB**. A nominally "diagnostic + repair" change made things strictly worse and masked the real failure.

### ⛔ Two font hypotheses killed without a burn (Attempt 77 research pass)

- **H1 "the render math still computes 8×8 somewhere"** — falsified by an **8-site audit** of `fb_console.cyr`: no site used `cell_w` for a vertical extent or `cell_h` for a horizontal one.
- **H3 "font data layout mismatch (row/column-major, MSB/LSB, padded/packed)"** — falsified by the byte-for-byte cross-reference against Linux `font_8x16.c` (see TRUE § Console font), plus the VGA path rendering cleanly.

The surviving hypothesis (H2, framebuffer-layer divergence) was right that the layer was the framebuffer and **still named the wrong mechanism** — scale, not tiling.

### ⛔ Other closed items

- **gnoboot Step 4a's "infrastructure probe PASS" was a MISREAD**, not a result. The displayed PASS came from firmware-preserved RDX in the post-capture banner walk, not from the captured global; Step 4's disassembly proved the capture was a no-op. At top-level `kernel;` mode a `var X = expr;` global has a **deferred initializer** and cyrius emits the following asm *before* the `&expr` lea, so RAX holds junk when a register-capture asm block runs. The `var p = &foo; asm` pattern only works **inside a fn body**.
- **The Intel cross-check (Attempt 79) was structurally INCONCLUSIVE, not negative.** ASRock z890 firmware did not recognise the AGNOS USB as bootable (separate issue). archintel (i9 Arrow Lake-S `[8086:7d67]` + RTX 5080 `[10de:2c02]`) was non-comparable three ways: **no BGRT table** (`/sys/firmware/acpi/tables/BGRT` → ENOENT, so archaemenid's trigger condition is absent), hybrid GPU with the NVIDIA dGPU taking fbcon primary, and Linux using `simpledrm` not `efifb`.

---

## OPEN

- **OpenBSD `ExitBootServices` retry — still unconfirmed in gnoboot.** OpenBSD's `efi_cleanup()` retries EBS **once** on `EFI_INVALID_PARAMETER`, re-calling `GetMemoryMap` for a fresh key (the UEFI spec permits the map to change between Get and Exit). gnoboot does a **pre-emptive `GetMemoryMap` ×2**, which is NOT the same as retry-on-INVALID_PARAMETER. Real iron firmware is likelier than OVMF to mutate the map between calls. Never verified in gnoboot's code.
- **Struct-size corrections owed** to three docs — see TRUE § boot_info ABI (gnoboot `001-sovereign-handoff-contract.md`, agnos `state.md`, agnosticos `doc-health.md`).
- **Tiling-thesis corrections owed** to two docs — see FALSIFIED § tiled/DCC.
- **The parked scanout discriminator**: a single-iGPU Intel box with a BGRT-publishing firmware. Untested. Low value now that 1.55.28 explained the mechanism, but it is the only surface that would say whether the Quiet-Boot trigger is AMD-firmware-class-specific.
- **Higher-half kernel mapping.** AGNOS enters at lower-half physical `0x1000a8`. Linux, the BSDs and Limine-protocol kernels all run higher-half (Limine maps at or above `0xffffffff80000000` with an HHDM of all physical memory). Named post-MVP item, not a defect.
- **Boot-line banding residual** — the ~84 lines painted before the register aperture maps. Two deferred fixes by risk: (1) agnos PCI-finds the GPU, maps BAR5 and reads viewport `0x5EA` before `fb_console_init`; (2) gnoboot reads the DCN viewport pre-EBS and writes real geometry into `boot_info` +0x50/54/58, base untouched.

---

Sources folded: `prior-art/path-a-elf64-multiboot2.md`, `uefi-boot-prior-art.md`, `path-c-sovereign-uefi.md`, `prior-art/true-font-swap-plan.md`, `shell-separation-prior-art.md`. Iron evidence: `prior-art/dcn-hubp-regdump-p4-anchor-iron-0720.txt`. Attempt narrative: `ignore/test-logs/iron-nuc-zen-log-mvp.md` (private), `ignore/test-logs/iron-nuc-zen-log-mvp2.md` (private), `iron-nuc-zen-log.md`.
