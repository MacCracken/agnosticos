# AGNOS Build Scripts

> Sovereign boot pipeline — written in Cyrius, compiled by `cycc`, zero bash dependencies.

## Quick Start

```bash
cd scripts/
cyrius build src/boot.cyr build/boot     # compile boot tool

# Interactive boot (default — fastest for development)
./build/boot

# Boot + validate AGNOS banner in serial output
./build/boot --test

# Show component versions and sizes across the sibling-repo tree
./build/boot --status

# Inventory of sibling-repo build artifacts (host builds; not an image check)
./build/boot --iso-check

# Override the kernel path
./build/boot --kernel /path/to/agnos
```

Build the disk image:

```bash
cyrius build src/iso.cyr build/iso       # compile the image builder
./build/iso --check                      # resolve everything the image needs, build nothing
./build/iso --boot                       # build build/image/agnos-x86_64.img and boot it under OVMF
```

## Programs

| Program | Purpose |
|---------|---------|
| `boot.cyr` | Assemble and boot AGNOS from sibling-repo components (kernel, toolchain, recipes). Sub-modes: `--test`, `--status`, `--iso-check`. |
| `iso.cyr` | Build the distributable disk image and, with `--boot`, boot it to the `agnsh` prompt. The manifest, layout and input checks are in `iso_plan.cyr`. |
| `read-boot-log.cyr` | Sovereign CMOS boot-log reader — reads the kernel's boot-stage checkpoint slots from RTC/CMOS by direct port I/O on the dev host (the Linux `/dev/nvram` driver rejects archaemenid's layout). |

## CLI

```
boot [OPTIONS]

Options:
  --test           Boot + validate AGNOS banner in serial output
  --status         Show component versions and sizes
  --iso-check      Verify all ISO components are present
  --kernel PATH    Path to AGNOS kernel binary
  -v, --verbose    Verbose output
  -h, --help       Show help
```

```
iso [--check] [--boot | --boot-only] [--out DIR] [--rootfs-mib N]

  --check          Resolve the kernel, gnoboot and every tool; build nothing
  --boot           After building, boot the image under OVMF to the agnsh banner
  --boot-only      Boot the image already in --out; build nothing
  --out DIR        Output directory (default build/image)
  --rootfs-mib N   Rootfs partition size in MiB, 128 to 25600 (default 1024)
```

## How It Works

> ⚠ **The interactive and `--test` modes cannot boot a current kernel.** Both hand the kernel to QEMU `-kernel`,
> and since agnos **1.30.0** the kernel is an ELF64 image with no PVH note, so QEMU refuses it
> (`Error loading uncompressed kernel without PVH ELF Note`). agnos boots through **gnoboot + OVMF** instead —
> see agnos's README and `scripts/smoke/`. `--iso-check` and `--status` work. (Since 2026-12-10, when the pipeline
> moved from cyrius 6.4.17 to 6.7.18 (6.7.24 since 2026-12-25), `--status` reads `cycc` instead of the retired `cc5` and lists `agnodrm` in
> place of `agnosys`.) ⚠ `--iso-check`'s READY is a host-artifact inventory, not an ISO readiness signal — see
> [`../docs/development/distribution.md`](../docs/development/distribution.md).

**Interactive boot** (default, fastest for development):
```
../../agnos/build/agnos → QEMU -kernel → serial output (Ctrl-C to quit; plain -serial stdio has no Ctrl-A escape)
```

**Test boot** (`--test`):
```
../../agnos/build/agnos → QEMU -kernel → capture serial → search for "AGNOS" banner
```

**ISO check** (`--iso-check`): walks every required and optional subsystem
in the sibling-repo tree and reports `READY / MISS / SKIP` per component.

**Disk image** (`iso.cyr`): a writable GPT `.img` with a FAT32 EFI System Partition (gnoboot's
`BOOTX64.EFI` + the kernel) and an ext4 rootfs — the layout `install-media.sh` writes to a real disk.
It needs no root and mounts nothing.

1. Resolve: host tools, the kernel (it must match agnos's own build record and be a plain production
   build), gnoboot, and every tool's source. Anything missing stops the run before it builds.
2. Build every tool in `/bin` with `cyrius build --agnos`, in its own repo at its own cyrius pin, and
   check each is a static x86-64 ELF. Nothing is taken from a sibling's `build/` directory.
3. Make the two filesystems (`mkfs.ext4 -d`, `mkfs.fat` + mtools), place them in a GPT image, then
   read the kernel, gnoboot and `/bin/agnsh` back out of the finished file and compare.
4. Write the SHA256 and a contents list (version, pin, size and hash per file), which also ships as
   `/etc/agnos-image.txt`.

It needs e2fsprogs, dosfstools, mtools, gptfdisk and, for `--boot`, QEMU and OVMF. The manifest and
what is still open: [`../docs/development/distribution.md`](../docs/development/distribution.md).
AGNOS does not use GRUB, ISO9660/xorriso or squashfs.

## Component Sources

| Component | Default Path | Override |
|-----------|--------------|----------|
| AGNOS kernel | `../../agnos/build/agnos` | `--kernel PATH` |
| Cyrius toolchain | `../../cyrius/build/cycc` | — (sibling repo) |
| Subsystems | `../../<name>/build/<name>` | — (sibling repo) |

Paths are relative to `scripts/` — the boot tool runs with `scripts/` as
its working directory and climbs `../../` to reach sibling repos.

## Testing

```bash
cyrius test tests/boot.tcyr
cyrius test tests/iso.tcyr
```

Tests cover path utilities, file-existence checks, vec-based arg building,
and the AGNOS-banner substring search pattern. They do not spawn QEMU;
full boot is an integration test. `iso.tcyr` covers the image's manifest, layout (it fails if
`install-media.sh` and the image disagree) and input checks; `./build/iso --boot` is the end-to-end check.

## Archive

Pre-Cyrius bash scripts preserved at `archive-pre-cyrius/` for reference.
These were written for the Rust era (cargo build, Debian debootstrap,
Linux 6.6 kernel). They are not maintained and should not be used for
new work.

## License

GPL-3.0-only — Part of [AGNOS](https://agnosticos.org)
