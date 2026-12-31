# Prior-Art Archive — Directory Index

One consolidated doc per topic, plus the raw iron captures they cite. Current state → [`../state.md`](../state.md).

| Topic doc | Covers |
|---|---|
| `gpu-display-audio-prior-art.md` | AMD Cezanne `1002:1638` gfx90c / DCN 2.1 — 1.55.x HDMI-audio + sovereign ATOM interpreter, 1.56.x shader / raster / texture / depth / perspective / modeset rungs, CP-DMA, SDMA (parked), GPU wedge recovery, the L1 Linux-userspace experiment. Owns every `dcn-*`, `gpu-*`, `hdmi-*`, `atom-*`, `amdgpu-*`, `cpdma-*`, `sdma-*`, `dmcub-*`, `md2-*`, `acpi-s5-*` capture and all `l1-*` directories. |
| `network-prior-art.md` | r8169 unicast-RX arc (root cause: RX ring 16 → 64), DHCP / ARP / L3 next-hop, DNS stub + cache, NTP/SNTP, TCP hardening B0–B4, IP ingress clamp, virtio-net legacy layout, `net.cyr` byte-identical split, RX IRQ + loopback. |
| `storage-fs-prior-art.md` | Block backends (NVMe / AHCI / USB-MS / VirtIO / RAM-disk), GPT, ext2+ext4 read / write / extents / metadata_csum / jbd2, FAT12/16/32 + exFAT, the generic VFS lift, exec-from-disk, flush-cache. |
| `zfs-prior-art.md` | ZFS read (agnos 1.57.11; write is 1.57.12): vdev labels, XDR nvlist, uberblock ring, blkptr/DVA/embedded/gang, checksum + compression framing, dnode/objset, micro/fat ZAP, DSL datasets + mountpoint grafting, SA/znode ZPL, the `features_for_read` gate — OpenZFS headers vs the FreeBSD loader vs GRUB/U-Boot, and where agnos departs. |
| `zfs-write-prior-art.md` | ZFS write (agnos 1.57.12): the txg commit and uberblock ring, pool ownership + the ZIL, the BPs a writer emits, DMU objects / indirects / fills, metaslabs + space maps + **log space maps**, DSL born/kill/deadlist/`free_bpobj`, user/group/project accounting, micro/fat ZAP mutation, ZPL create/link/unlink/rename — OpenZFS 2.4.2 vs FreeBSD `makefs -t zfs`, and where agnos departs. |
| `usb-input-prior-art.md` | xHCI bring-up (PORTSC double-mask, `events_seen=0`, IMAN.IP edge), USB-HID boot keyboard, USB Mass-Storage BBB transport + the Reset-Recovery ladder, the shell-separation boundary. |
| `boot-firmware-console-prior-art.md` | Path A death (GRUB MB2-EFI under strict W^X) → Path C / gnoboot, the sovereign `boot_info` ABI, framebuffer console + VGA 8×16 font, CMOS post-mortem channel, the iron bring-up process and repair-letter convention. |
| `memory-vmm-prior-art.md` | PMM 2 MB contiguous allocator, `mmap`/`munmap` low + high arenas, W^X and NX, shared memory (`shm_*`), syscall-ingress hardening (`is_user_ptr` / `is_user_range` bounds). |
| `hda-analog-audio-prior-art.md` | HDA/Azalia controller `1022:15e3` + Realtek ALC897 `0x10ec0897`, CORB/RIRB rings, SDnFMT encoding, codec graph walk / COEF / EAPD, the `snd_*` syscall band #64–#69. |

## Capture policy

**This file is an index. It does not grow a capture table.** Lines 29–284 of the previous README were
per-capture annotation tables for the 1.55.x display arc and the 1.56.x GPU arc (~90 `.txt` files). That
content MOVED into `gpu-display-audio-prior-art.md`, which is where per-capture annotation belongs. Adding
one back here is the regrowth this consolidation exists to stop.

**`.txt` promotion.** Root-level klug/burn output is **disposable**; a keeper capture is relocated into this
directory under a descriptive, dated name. Sweeps to date: 2026-07-22 promoted 10 of 32 root dumps (7
byte-identical duplicates deleted, 15 disposable); 2026-07-30 promoted **all 62** GPU-arc root dumps —
nothing deleted, nothing deduplicated, because where two captures look redundant no tracker supersedes
either and the pair carries information the single capture does not. 2026-12-10 promoted the last **17** root files, again deleting nothing: the 1.56.53, 1.56.60, 1.57.0 and
1.57.1 burn captures (`kernel-*-iron-*.txt`; agnos's `state.md` and CHANGELOG still cite the first as
`agnosticos/basictests.txt`), the eleven 2026-08-14 → 08-22 desktop-burn captures (`desktop-*-iron-08xx.txt`,
formerly `ae*.txt`, `opacity.txt`, `klug.txt`), and the Linux-side HDMI-audio playback reference
(`hdmi-audio-linux-*`). Five uncatalogued burn photos moved from a root `iron-nuc-zen-photos/` into
`../iron-nuc-zen-photos/`. `.gitignore` line 345 carries a
**ROOT-ONLY** `/*.txt` pattern, deliberately **not** a bare `*.txt`, which would match recursively and
shadow every promoted keeper in this directory.

⚠ **Generators are not citations.** Most tracker mentions of a capture filename are **runbook capture
commands** — `run /bin/klug > /tex4.txt` names a file on the **agnos box's own filesystem**, not a path in
this repo. Rewriting those to a `docs/development/prior-art/…` path BREAKS the operator procedure. The same
holds for `agnos/scripts/burn/burn-prep.sh`, the `CAPTURE:` comments in `agnos/tests/gpu/*.cyr` and
`agnos/kernel/core/syscall.cyr`, and `scripts/m1-decode.py`'s usage block. Repoint only genuine evidence
citations; leave every generator alone.

⛔ **The 94 `.txt` captures and the 27 `l1-*` directories are NEVER edited, truncated, deleted or tidied** —
each cost an iron burn on the operator's only machine. Every `l1-*/writes.jsonl` is the wedge-forensics
primitive: on a hang, the **last line is the killing write**.

`dcn-audio-live-amdgpu-known-good-2026-07-15.md` is a **register dump despite its `.md` extension** — the
amdgpu answer key (36 DIG regs × 5 encoders + 34 Azalia ordinals × 8 endpoints, captured while a tone was
audibly playing). Treat it as a capture, not as prose: do not reflow, summarize, or edit it.
