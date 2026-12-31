# Distribution — boot media, ISO/img, rootfs tiers, Docker images

Everything true, falsified, or open about shipping AGNOS as an artifact. **The single ISO doc**: it supersedes `iso-stage4-plan.md` and `iso-pipeline.md`, which are kept as history.

**Status 2026-12-10:** `scripts/src/iso.cyr` **builds `agnos-x86_64.img`, and it boots under OVMF to the `agnsh` prompt** (agnos 1.57.19, gnoboot 0.9.0; 16 tools, all on cyrius 6.7.18). It has **not been booted on hardware** and is not published. Run it with `make boot-iso`, or see [`scripts/README.md`](../../scripts/README.md).

## TRUE — the iron-proven media layout

`scripts/install-media.sh` (`install-usb.sh` is a thin shim to it). `parted mklabel gpt`, then:

| Part | Extent | FS / label | Contents |
|---|---|---|---|
| p1 | 1–256 MiB | FAT32 `AGNOSBOOT`, `set 1 esp on` | `EFI/BOOT/BOOTX64.EFI` (gnoboot) · `/boot/agnos` (kernel) · optional `/boot/initramfs` |
| p2 | 256–25856 MiB (25 GiB) | ext4 `agnos-fs` | rootfs the kernel mounts at `/` |
| p3 | 25856–26368 MiB (512 MiB) | FAT32 `fstest` | FS test partition the provisioning script also creates |
| — | rest | unallocated | |

`mkfs.fat -F32 -n AGNOSBOOT` · `mkfs.ext4 -F -L agnos-fs` · `mkfs.fat -F32 -n fstest` (install-media.sh:455-468). Update modes target by LABEL, no wipe: `--update` (ESP only) · `--update-fs` (agnos-fs only) · `--update-all` (both). **`iso.cyr` writes this same layout as a FILE**, with two differences: the rootfs partition is 1 GiB by default (`--rootfs-mib`), and p3 is left out because it is a test area. `tests/iso.tcyr` fails if the two layouts drift apart.

## TRUE — locked decisions

- **D1** — the agnos kernel direct; no Linux kernel in the chain. gnoboot loads `/boot/agnos` via SimpleFileSystemProtocol and hands off `RDI = &boot_info`, magic `0x41474E4F` `'AGNO'`.
- **D2** — fully sovereign, statically linked Cyrius; the rootfs needs **NO `/lib` and NO libc**.
- **D3** (boot→PID1 contract) — gnoboot → agnos → kernel mounts `agnos-fs` at `/` → exec PID 1 from disk. No `pivot_root`, no Linux initramfs flow.
- **D4** — a separate `scripts/src/iso.cyr` (binary `build/iso`), with the manifest, layout and input checks in `scripts/src/iso_plan.cyr`.
- **N1** — raw `.img` first cut (byte-mirror of install-media.sh to a file). **N2** — writable rootfs. **N3** — ext4 (the kernel has no squashfs read; roadmap row 23) — **re-confirmed 2026-12-10** by the operator over agnova's in-process ext2 writer.

## TRUE — rootfs manifest is TOOL BINARIES ONLY

⚠ **Correction to the original 26-component table: LIBRARIES DO NOT SHIP AS ROOTFS FILES.** Under D2 they are compiled *into* their consuming tools and leave no rootfs artifact.

- **ESP, not rootfs**: gnoboot → `EFI/BOOT/BOOTX64.EFI`; agnos kernel → `/boot/agnos`.
- **T0 minimal bootable** — `agnoshi`/`agnsh` (**mandatory at `/bin/agnsh`**) · `kriya` (coreutils) · `commandress`/`cmdrs`. ⚠ **PID 1 is not a rootfs file.** The kernel's own init (`kybernet_exec_agnsh`, agnos `kernel/user/init.cyr`) execs a hard-coded `/bin/agnsh` with `HOME=/ PWD=/`. The **kybernet repo** (1.12.0) is a Linux-style PID 1 (cgroups, seccomp, Landlock, dm-verity) that is never run on agnos, and argonaut plays no part in boot — both leave T0.
- **T1 base CLI** — `owl` · `cyim` · `sit` · `hapi` · `iam` · `chakshu`/`shu` · `bannermanor`/`bnrmr` · `kii`. `cyim-lsp` is **not a rootfs file**: cyim compiles it in (`[deps.cyim-lsp]`), and it spawns `cyrius-lsp`, which cannot run on agnos. Plus `klug`, the kernel-log reader every iron burn is read out with (added 2026-12-10). Both owl and sit build `--agnos` and run in the image; sit's `chdir` still returns −38 on agnos until cyrius maps `sys_chdir` to `#112` (an open cyrius issue).
- **T2 self-extension** — `ark`. `nous` is **not a rootfs file** (checked 2026-12-10): ark compiles it in (`[deps.nous]`), and nous's own program only runs a self-check.
- **T3 security/system** — `aegis` · `kavach` · `phylax`. ⚠ The first two ship but **protect nothing yet**: the `aegis` program prints "aegis ready" and exits, and `kavach` runs a demo self-check; both are libraries whose programs are still to be written. `phylax` joined at 1.3.4, the first version that builds for agnos; in the image it scans files, says when it could not read one, and since 1.4.0 has 18 built-in rules. `shakti` **is an agnos target** (operator ruling 2026-12-10, superseding the 2026-08-31 "AGNOS N/A by architecture" conclusion): its agnos backend is built on a privilege model in which **users and agents have separate ids** ([`planning/identity-and-authorization-model.md`](planning/identity-and-authorization-model.md)). The ids are **userland identities enforced by kavach** (decided the same day), so the kernel needs no uid model; shakti needs an agnos backend built on kavach's identity checks instead of Linux uid switching. Until that backend exists, shakti has no `--agnos` build and is not in the first cut.
- **T4 AI layer** — `daimon` · `hoosh` · `bote` · `t-ron` + a bundled model: **DEFERRED to a fast-follow profile** (needs model + network, most moving parts).
- **Build-time only, never rootfs files**: `agnostik`, `agnodrm`, `argonaut`, `sigil`, `libro`, `itihas`, `sankoch`, `mihi`, `darshana`, `abaco`, `hisab`, `mabda`, `bsp`.

## TRUE — how the image is built

`iso.cyr` needs no root and mounts nothing. In order:

1. **Resolve** — host tools, gnoboot, every tool's source, and the kernel. The kernel must match agnos's own build record (`build/agnos.flags`) and be a plain production build whose layout check passed. Anything missing or refused stops the run before it builds. `--check` stops here.
2. **Build `/bin`** — each tool with `cyrius build --agnos`, in its own repo at its own pin, into the output directory (the build also refreshes that repo's `lib/` and `cyrius.lock`); never a sibling's `build/`, where agnos artifacts were up to five months stale. Each result must be a static x86-64 ELF64. The eleven file commands (`ls`, `cp`, …) are links to `kriya`. bannermanor's fonts go to `/share/bannermanor/fonts`.
3. **Filesystems** — `mkfs.ext4 -d` for the rootfs (then every inode is set to uid/gid 0, because `-d` copies the builder's), `mkfs.fat` + mtools for the ESP. The rootfs must pass `e2fsck` and be marked clean.
4. **Combine** — `sgdisk` + `dd`, then the kernel, gnoboot and `/bin/agnsh` are read back out of the finished image and compared with what went in.
5. **Record** — the SHA256, and a contents list (version, pin, size, hash per file) that also ships as `/etc/agnos-image.txt`.
6. **`--boot`** — OVMF + QEMU until the shell prompt, with the guest's disk writes discarded. It fails if the kernel falls back to its emergency shell.

Measured 2026-12-10: build and boot in 27 s; the image is 1,281 MiB, about 38 MiB of it non-zero. Beyond the automated check, commands were typed into a booted image: each of the tools answered a command (for most of them only `--version` or `--help`), `sit init` / `sit status` worked in a new directory, and a file written to `/tmp` was still there after `poweroff` and a second boot. Removing `/bin/agnsh` from the image makes the boot check fail, as it should.

⚠ `./build/boot --iso-check` is the older inventory (host-target artifacts, and libraries that never ship). It is **not** an image check; `make iso-check` now runs `./build/iso --check`.

## TRUE — Docker image set

All `FROM scratch`, running the **real agnos-target userland ELF on the host kernel via mirshi** — no VM, no QEMU.

| Image | Size | Layers | Delta over parent | CMD |
|---|---|---|---|---|
| `agnos-thin` | ~430 KB | 3 | `/mirshi` + `iam` + `ark`, no shell | `/bin/iam` |
| `agnos-shell` | ~468 KB | 4 | `+ agnsh` | `/bin/agnsh` |
| `agnos-dev` | ~2.68 MB compressed (~82 MB uncompressed) | 5 | `+ kriya owl kii bnrmr cmdrs cyim sit shu hapi yo dig whirl darshini anuenue` + `agora` (telnet BBS :2323) + `descent` (MUD :4000) | `/bin/agnsh` |

`agora`/`descent` are ~14 MB apiece but ~99% zero-filled BSS heap reservation → only **+487 KB compressed**. All 16 delta tools verified `--agnos`-built + mirshi-run 2026-07-09.

**Run requires `--cap-add=SYS_PTRACE --security-opt seccomp=unconfined`** — stock Docker seccomp blocks `ptrace`, and mirshi ptraces the pico-process. Net users (yo/dig/whirl clients, agora/descent servers) need mirshi's net band: `--net`/`--net-allow` (egress default-deny) or `--net-listen-any`.

There is no `Dockerfile.installer` — the installer is the ISO. `Dockerfile.dev` deliberately ships no `qemu`/`ovmf`; the QEMU battery runs QEMU-direct on the host.

## FALSIFIED / DEAD

- **The GRUB + Linux `vmlinuz` + initramfs + `pivot_root` + squashfs live-CD framing** (original 2026-04-27 draft). Killed twice over: the GRUB MB2-EFI path died on strict W^X 2026-05-13 (gnoboot replaced it), and the kernel has no squashfs read support.
- **`mksquashfs` as the rootfs step.** ext4 is the only proven option; squashfs would be a new kernel-side port.
- **LFS Stages 1–2** (cross-toolchain bootstrap + chroot-from-source build) — deferred to Phase 2, not part of the first artifact.
- **Out of scope for the first cut**: read-only live `.iso` (N1b, blocked below) · persistent hardware install (that is `agnova`, server stage) · aarch64/RISC-V · desktop profile (aethersafha).

## OPEN — gaps the first image exposed, and where each fix stands

Found 2026-12-10 by running the tools in the image; the registries list all of these as ported.

| Gap | Planned fix |
|---|---|
| `phylax` did not compile for agnos | **Fixed and released** (1.3.4; the image carries 1.4.0). It also stopped calling files it could not read clean, and since 1.3.5 says when an archive was not fully scanned |
| `phylax` had seven built-in rules: it called the EICAR antivirus test file clean, on Linux too, and reported every ELF program as an INFO finding with exit 1 | **Fixed and released** in 1.4.0, and checked in the image: EICAR is CRITICAL and `/bin/agnsh` is clean. It has 18 rules; none has been tried on real malware |
| `aegis` prints "aegis ready" and exits | **Planned**: aegis `docs/development/roadmap.md` 1.3.x (run loop; an ADR on where scan targets come from goes first) and 1.4.x (its file access is Linux-only at runtime) |
| `kavach`'s program is a demo, and nothing is confined on agnos | **Waiting on the operator**: the identity surface in kavach's roadmap needs ADR-012's open questions answered. Confinement: [`planning/kavach-agnos-compat.md`](planning/kavach-agnos-compat.md) |
| `ark status` was hard-coded: it always reported 0 packages and sources that agnos does not have | **Fixed and released**: nous 1.7.5 finds marketplace packages on agnos, ark 1.5.2 reports what it counts. In the image (ark 1.5.4) it names the native backend and counts 0, which is true: the tools are copied in, not installed as packages (below) |
| The kernel could not write a file over 4,243,456 bytes (about 4 MiB), so `ark` could install few packages here. Deleting a file that the image shipped lost its space until `e2fsck` | **Fixed in agnos 1.57.20 (released).** Checked 2026-12-11 on an image with that kernel: files of 4,243,457 and 41,943,040 bytes copied byte for byte, shipped files of 6 and 40 MiB deleted, and `e2fsck` clean afterwards. The image was last built with 1.57.19; rebuild it to pick this up |
| No CA certificates, so `sit` over `https://` has no roots to verify a server against | **Not planned anywhere before today.** Needs a pinned bundle, not the build host's, which can carry locally added roots. zugot already has a `network/ca-certificates` recipe, the natural source; `iso.cyr` does not read recipes yet |
| `sit`'s `chdir` returned −38 | **Fixed upstream and released**: cyrius maps `chdir`#112 since 6.7.22, and sit 1.13.5 is built on 6.7.24. Not checked in the image yet: it was last built with an older `sit` |

`aegis` and `kavach` ship meanwhile (decided 2026-12-10, operator), though they protect nothing yet.

## OPEN — other

- ⚠ **The dev image has NO toolchain pin.** `docker/build-dev.sh:27` is only `command -v cyrius >/dev/null || exit 1`, then builds every tool with `cyrius build --agnos` off `PATH`; `grep -c -i cyrius` over `Dockerfile.thin`/`.shell`/`.dev` returns **0 / 0 / 0**. The 0.1.0 shippable's toolchain provenance is **AMBIENT** — two people building on different days can ship different binaries.
- **Kernel-side initramfs gap — blocks the read-only live `.iso`.** gnoboot v0.5.0 (2026-06-03) loads `\boot\initramfs` into a fresh `EfiLoaderData` region and fills `boot_info` `initramfs_phys` @0x10 / `initramfs_size` @0x18 (optional, benign-on-failure, **format-neutral**, 1 GiB size cap, short-read guard; no struct bump — magic `'AGNO'`, version 2, struct_size 0x78; the struct later grew to 128 B / 0x80 at gnoboot 0.7.1, still version 2). The agnos kernel does **not** read it — re-verified at agnos 1.57.19 (2026-12-10): the synthetic INDR pair `initrd_build_test(0x6000)` / `initrd_init(0x6000)` sits inside `#ifdef KTEST` (`kernel/core/main.cyr` ~8767–8842), so a normal boot mounts no initrd at all. Kernel format is sovereign **INDR**, *not* Linux `cpio.gz`.
- **Not on iron yet.** The image has only booted under OVMF. The owed iron burn is the next rung ([`roadmap.md`](roadmap.md)); after `dd` to a larger disk the backup GPT is no longer at the end of the disk, which is untested on real firmware.
- **The image's tools are not packages.** `iso.cyr` compiles them and copies them into `/bin`, so `ark` does not know them and cannot upgrade or verify them. Installing them from `.ark` files needs recipes that build each tool for agnos: zugot's package Linux builds, and a recipe has no field for the target system (zugot `docs/development/roadmap.md`).
- **The image is not reproducible**: partition GUIDs, the filesystem UUID and timestamps differ per run. The contents list is the stable record — and it names each repo's `VERSION`, not a commit, so build it from released trees.
- ~~**D3 residual**~~ — **answered 2026-12-10** from the kernel source: PID 1 is the kernel's built-in init exec'ing `/bin/agnsh`; no rootfs PID-1 binary, no argonaut (see T0).
- ~~ext4 or agnova's ext2~~ — **decided 2026-12-10 (operator): ext4**, as N3 locked, built through host `mkfs.ext4` for the first cut. agnova's in-process `native-file` writer (GPT + FAT32 ESP + journal-less ext2, booted by a production kernel in agnos `scripts/smoke/agnova-boot-smoke.sh`) stays the sovereign-assembler prototype for the server stage, not the first image's rootfs path.
- ~~This repo's `scripts/` is pinned to cyrius 6.4.17~~ — **done 2026-12-10**: the pipeline is on 6.7.18 (6.4.17 was no longer installed locally, so it could not build here). `boot.cyr` builds warning-free, its suite passes, `--status` and `--iso-check` run.
- ~~**Drift risk** between `iso.cyr` and install-media.sh~~ — covered since 2026-12-10 by `scripts/tests/iso.tcyr`, which reads install-media.sh and fails when the partition offsets, labels or mkfs options differ.
