---
name: ZFS (read) — multi-source prior art
description: Offset-precise ZFS on-disk layout (vdev labels, XDR nvlist, uberblock ring, blkptr/DVA, embedded + gang blocks, checksums, compression framing, dnode/objset, micro/fat ZAP, DSL datasets + properties, SA/znode ZPL) as read by GRUB/U-Boot, the FreeBSD loader and OpenZFS, and the AGNOS read-only zfs.cyr design for agnos 1.57.11
type: prior-art
---

# ZFS — prior art (read; write is 1.57.12)

> **Cycle**: agnos **1.57.11** — the roadmap's top item, "FileSystem Expansion: ZFS". **Operator ruling 2026-10-09:**
> **read in 1.57.11, write in 1.57.12**; zstd-compressed file data is **refused with a clear error** this cut and is a
> follow-on. Multi-source per [[feedback_redesign_dont_reinvent]] / the ground-in-prior-art rule: the Sun on-disk
> specification, OpenZFS's own headers (the authoritative layout today), the two maintained *read-only* readers (FreeBSD's
> loader and GRUB 2 — U-Boot's `fs/zfs` is a GRUB port), FreeBSD `makefs -t zfs` (an independent userland writer), and
> vidya `filesystems`. The host oracle is real OpenZFS: a FreeBSD 15.1 VM builds the test pools (§ 12).

## 0. Sources and what each is good for

| Source | What it is | Used for |
|---|---|---|
| *ZFS On-Disk Specification*, Sun Microsystems, 2006 (draft) | the original layout document | vocabulary, the label/uberblock/DMU/DSL/ZAP/ZPL layering. ⚠ Predates feature flags, SA, lz4, embedded BPs, large dnodes — never trust it alone for a field offset. |
| OpenZFS `include/sys/{spa,vdev_impl,uberblock_impl,dnode,dmu,dmu_objset,zap_impl,zap_leaf,dsl_dir,dsl_dataset,sa_impl,zfs_znode,zio}.h`, `module/zfs/{zap_micro,zap,zap_leaf,lz4_zfs,lzjb,zle,gzip,sha2_zfs,blkptr,vdev_label,zio_checksum,sa}.c`, `module/zcommon/{zfeature_common,zfs_fletcher}.c`, `module/nvpair/nvpair.c` | the read-write implementation | every offset and bit in this doc; feature flags (`zfeature_register`) |
| FreeBSD `stand/libsa/zfs/zfsimpl.c` + `sys/cddl/boot/zfs/{zfsimpl.h,zfssubr.c}` + `stand/libsa/zfs/nvlist.c` | the boot loader's **read-only** reader, actively maintained (dynamic gang headers, SA registry parsing, label `features_for_read` gate) | reader flow: `vdev_probe` → `vdev_label_read_config` → `vdev_uberblock_load` → `zfs_spa_init` → `zfs_get_root` → `zfs_lookup`; raidz map; the feature gate |
| GRUB 2 `grub-core/fs/zfs/zfs.c` (U-Boot `fs/zfs/zfs.c` is its port) | the other **read-only** reader | SA by fixed offsets (`SA_SIZE_OFFSET 0x8`), MOS feature check, dataset path syntax |
| FreeBSD `usr.sbin/makefs/zfs/*.c` | a userland ZFS *writer* that needs no kernel | the minimal object set a valid pool contains; a second, independent producer for the oracle |
| vidya `content/filesystems/concept.toml` | agnos's own topic notes | VFS uniform interface; inode/dentry split (ZFS: dnode = inode, ZAP directory = dentries); path resolution belongs to the generic layer and each FS resolves one component (4.4BSD `VOP_LOOKUP`, recorded in `storage-fs-prior-art.md` § 11) |

## 1. Pool layout on one device

Every leaf vdev carries **4 labels of 256 KiB**: L0 at byte 0, L1 at 256 KiB, L2 at `psize − 512 KiB`, L3 at `psize − 256 KiB`,
where `psize` is the device size rounded **down** to 256 KiB (`vdev_label_offset`). Between L1 and the data area is a
3.5 MiB boot reserve, so **allocatable data starts at `VDEV_LABEL_START_SIZE` = 4 MiB**: the physical byte of a DVA is
`DVA offset + 4 MiB` on every leaf of a disk/file/mirror top-level vdev.

| Label offset | Size | Field |
|---|---|---|
| 0 | 8 KiB | `vl_pad1` — blank (VTOC/boot) |
| 8 KiB | 8 KiB | `vl_be` boot environment (may hold garbage — FreeBSD never trusts its checksum) |
| **16 KiB** | **112 KiB** | `vl_vdev_phys`: XDR nvlist (`vp_nvlist`) + a 40-byte `zio_eck_t` at the end |
| **128 KiB** | **128 KiB** | uberblock ring: slots of `1 << min(max(ashift, 10), 13)` bytes (`VDEV_UBERBLOCK_SHIFT`): 128 × 1 KiB at ashift ≤ 10, **32 × 4 KiB at ashift 12** |

**Probe signature** (cheap, one sector): at byte 16 KiB, `01 01 00 00` or `01 00 00 00` (XDR encoding, writer endian, 2× reserved), then
BE32 version `0`, BE32 flags `1` (`NV_UNIQUE_NAME`) — FreeBSD `nvlist_import` checks exactly these 12 bytes.

### 1.1 Embedded checksum (labels, uberblocks, gang headers)
`zio_eck_t` = `{ u64 zec_magic = 0x0210da7ab10c7a11; u64 zec_cksum[4] }`, the **last 40 bytes** of the block. Verify: save the
4 words, overwrite them with the **verifier**, SHA-256 the whole block, restore, compare. Verifier = `(absolute device byte
offset of this block, 0, 0, 0)` for a label nvlist or an uberblock slot (`zio_checksum_label_verifier`); `(DVA vdev, DVA
offset, physical birth, 0)` for a gang header (`zio_checksum_gang_verifier`). A byteswapped `zec_magic` marks a big-endian
writer.

### 1.2 XDR nvlist (`nvpair.c` `nvs_xdr_*`, FreeBSD `nvlist.c`)
All integers **big-endian**, everything 4-byte aligned. Stream: 4-byte header (encoding 1 = XDR, endian, 0, 0); then an nvlist =
`u32 version (0)`, `u32 nvflag (1)`, pairs, terminator `u32 0, u32 0`. A pair = `u32 encoded_size`, `u32 decoded_size`, name =
`u32 len` + bytes padded to 4, `u32 type`, `u32 nelem`, value. **The next pair starts at `pair + encoded_size`.** Values:
`UINT64` (8) = 8 bytes; `STRING` (9) = `u32 len` + bytes padded to 4; `NVLIST` (19) = an embedded nvlist (version, flag,
pairs, terminator); `NVLIST_ARRAY` (20) = `nelem` embedded nvlists back to back (element *k+1* starts after element *k*'s
terminator); `BOOLEAN` (1) = no value; arrays (`UINT64_ARRAY` 16 …) = `u32 count` + elements.
Label keys the reader needs: `version`, `name`, `state` (2 = destroyed — refuse), `txg`, `pool_guid`, `guid` (this leaf),
`top_guid`, `vdev_children` (number of top-level vdevs), `vdev_tree` (nvlist: `type` ∈ `disk`/`file`/`mirror`/`raidz`/
`draid`/`replacing`/`spare`/`indirect`/`hole`, `id`, `guid`, `ashift`, `asize`, `nparity`, `is_log`, `children` nvlist
array), `features_for_read` (nvlist of BOOLEAN names — the MOS-level features needed to read the pool at all).

### 1.3 Uberblock (`uberblock_impl.h`)
`ub_magic` 0x00bab10c @0 · `ub_version` @8 · `ub_txg` @16 · `ub_guid_sum` @24 · `ub_timestamp` @32 · **`ub_rootbp` @40
(128 B)** · `ub_software_version` @168 · `ub_mmp_magic` @176 (0xa11cea11) · `ub_mmp_delay` @184 · `ub_mmp_config` @192 (seq in
bits 32–47, valid bit 0x02) · `ub_checkpoint_txg` @200 · `ub_raidz_reflow_info` @208.
**Selection** (FreeBSD `vdev_uberblock_compare`, = OpenZFS `vdev_uberblock_compare`): over all 4 labels × all slots whose
embedded checksum and magic verify and whose version is supported, the best is the max of (`ub_txg`, `ub_timestamp`, MMP seq
when valid). The pool `version` must be 1–28 or 5000.

## 2. Block pointer (`spa.h`, 128 bytes = 16 words)

| Word | Content |
|---|---|
| 0–5 | `blk_dva[3]`: word0 = `asize` bits 0–23 (×512) · `grid` 24–31 · `vdev` 32–63; word1 = `offset` bits 0–62 (×512) · **gang** bit 63 |
| 6 | `blk_prop`: `lsize` 0–15 ((+1)×512) · `psize` 16–31 ((+1)×512) · `compress` 32–38 · **embedded** 39 · `checksum` 40–47 · `type` 48–55 · `level` 56–60 · **crypt** 61 · dedup 62 · **byteorder** 63 (1 = little-endian) |
| 7–8 | pad |
| 9 | physical birth (`blk_birth_word[0]`, 0 ⇒ same as logical) |
| 10 | logical birth (`blk_birth_word[1]`) |
| 11 | fill count |
| 12–15 | checksum, 4 × u64 |

- **Hole**: not embedded and DVA0 both words zero → the block reads as zeros (`lsize` may still be set).
- **Embedded** (`com.delphix:embedded_data`): `lsize` = bits 0–24 (+1), `psize` = bits 25–31 (+1, ≤ 112), `etype` = bits
  40–47 (0 = DATA; 2 = REDACTED — refuse), compression bits 32–38 as usual. Payload = words 0–5, 7–9, 11–15 (14 words, the
  prop and logical-birth words skipped), each word's bytes **little-endian, low byte first** (`decode_embedded_bp_compressed`).
  No checksum (the BP is inside an already-verified block).
- **Gang** (DVA word1 bit 63): the DVA points at a gang *header*: `nblk = (size − 40) / 128` child BPs then the 40-byte eck.
  Size is 512 B (`SPA_OLD_GANGBLOCKSIZE`) or, with `com.klarasystems:dynamic_gang_header`, `1 << min(ashift of the DVAs' vdevs)`
  — FreeBSD tries the ashift size, then falls back to 512 (`zio_read_gang`). The children's *physical* data concatenate (each
  `psize` long, holes skipped) into the parent's physical buffer; the **parent's** checksum is then verified over the assembly,
  then decompressed. The header itself verifies by embedded SHA-256 with the gang verifier (§ 1.1).
- **Crypt** bit 61: encrypted/authenticated (`com.datto:encryption`); in an encrypted BP DVA[2] holds salt+IV and checksum
  words 2–3 hold the MAC. Without keys nothing under it is readable.
- `psize`/`lsize` ≤ 16 MiB (`SPA_MAXBLOCKSIZE`, `org.open-zfs:large_blocks`); a data block > 128 KiB needs large_blocks.

**raidz/dRAID** map a DVA across children with parity (`vdev_raidz_map_alloc`: `b = off >> ashift`, `f = b % dcols`, column
offsets advance a row every `dcols` sectors, single-parity swaps columns 0/1 every 1 MiB) — every child must be reachable.

## 3. Checksums (`enum zio_checksum`)

| id | name | algorithm (AGNOS) |
|---|---|---|
| 2 | off | none (accepted — the writer said so) |
| 3 | label | embedded SHA-256 (§ 1.1) |
| 4 | gang_header | embedded SHA-256 (§ 1.1) |
| 5 / 9 | zilog / zilog2 | not read (no ZIL replay) |
| 6 | fletcher2 | over LE u64 pairs: `a0+=w0; a1+=w1; b0+=a0; b1+=a1` → (a0,a1,b0,b1) |
| **7** | **fletcher4** (default "on") | over LE u32: `a+=w; b+=a; c+=b; d+=c` (u64 wrap) → (a,b,c,d) |
| 8 | sha256 | FIPS 180-4; word i = big-endian u64 of digest bytes [8i, 8i+8) (`sha2_zfs.c` `BE_64`) |
| 11 | sha512 | **SHA-512/256**; native: the digest BYTES go straight into `zc_word[]`, so on an LE pool word i = `bswap64(H[i])` (unlike SHA-256's `BE_64`) |
| 12 / 13 / 14 | skein / edonr / blake3 | salted (`org.illumos:checksum_salt` in the MOS directory) — **not implemented: a block using one fails its read with a named error** |

The checksum covers the block's **physical** bytes (`psize`, compressed form).

## 4. Compression (`enum zio_compress`)

| id | name | on-disk framing |
|---|---|---|
| 2 | off | raw (`psize == lsize`) |
| 3 | lzjb | classic LZJB (`lzjb.c`), output exactly `lsize` |
| 5–13 | gzip-1…9 | a **zlib** stream (RFC 1950 header + RFC 1951 deflate + Adler-32) — `gzip.c` calls `z_uncompress` |
| 14 | zle | zero-length encoding with `n = 64` (`zle.c`): byte `L`: `L+1 ≤ 64` → copy `L+1` literal bytes, else `L+1−64` zeros |
| **15** | **lz4** (default "on" since `lz4_compress`) | **BE32 compressed length** then a raw LZ4 *block* (`lz4_zfs.c`) |
| 16 | zstd | 8-byte zfs header (BE32 length, BE32 version/level) + a zstd frame — **refused this cut** (follow-on) |

Metadata (dnode blocks, indirect blocks, ZAP, the MOS) is always compressed with "on" = lz4, or lzjb on a pool without
`lz4_compress` (`dmu_write_policy`) — so a zstd-only gap never blocks metadata.

## 5. DMU — dnodes and object sets

**`dnode_phys_t`** (512 B per slot): `dn_type` @0 · `dn_indblkshift` @1 · `dn_nlevels` @2 · `dn_nblkptr` @3 (1–3) ·
`dn_bonustype` @4 · `dn_checksum` @5 · `dn_compress` @6 · `dn_flags` @7 (bit 0 USED_BYTES, bit 2 **SPILL_BLKPTR**) ·
`dn_datablkszsec` @8 (u16, ×512) · `dn_bonuslen` @10 (u16) · **`dn_extra_slots` @12** (large dnodes, `org.zfsonlinux:large_dnode`:
the dnode occupies `1 + extra` slots) · `dn_maxblkid` @16 · `dn_used` @24 · `dn_blkptr[]` @64 · bonus @`64 + nblkptr × 128`
for `dn_bonuslen` bytes (may run into the extra slots) · spill BP = the **last 128 bytes of the whole multi-slot dnode**.

**Reading block `blkid` of an object** (FreeBSD `dnode_read`): `epbs = indblkshift − 7`; for level `L = nlevels−1 … 1`
pick child index `(blkid >> (L × epbs)) & (2^epbs − 1)` (the top level indexes `dn_blkptr[]`), read that indirect block,
descend; a hole at any level means the whole subtree reads as zeros. Data block size `datablkszsec × 512` need not be a power
of two when `maxblkid == 0`. Object `N` of an object set is the 512-byte slot at byte `N × 512` of the meta-dnode's data.

**`objset_phys_t`**: `os_meta_dnode` @0 (512) · `os_zil_header` @512 (192) · **`os_type` @704** (1 = META, 2 = ZFS, 3 = ZVOL) ·
`os_flags` @712 · MACs @720 · userused @1024 · groupused @1536 · projectused @2048 — 1 KiB (v1), 2 KiB (v2) or 4 KiB (v3)
long; read `lsize` bytes from the BP.

## 6. ZAP — every directory and every DSL/MOS table

Block 0's first u64 is the type: `ZBT_MICRO` = `(1<<63)+3`, `ZBT_HEADER` = `(1<<63)+1` (fat), `ZBT_LEAF` = `(1<<63)+0`.

**Microzap** (one block ≤ 128 KiB, or larger under `com.klarasystems:large_microzap`): header 64 B (`mz_block_type`,
`mz_salt` @8, `mz_normflags` @16, pad), then 64-byte entries: `mze_value` u64 @0, `mze_cd` u32 @8, pad @12, `mze_name[50]`
@14 (NUL-terminated; empty slot when `name[0] == 0`). Values are a single u64; names < 50 bytes. Lookup = linear scan.

**Fat ZAP** header (block 0): `zap_magic` @8 = `0x2F52AB2AB`; ptrtbl `zt_blk` @16, `zt_numblks` @24, `zt_shift` @32 ·
`zap_freeblk` @56 · `zap_num_leafs` @64 · `zap_num_entries` @72 · **`zap_salt` @80** · `zap_normflags` @88 · `zap_flags` @96.
Block size `bs = datablkszsec × 512` (16 KiB normally). **Pointer table**: entry `idx = hash >> (64 − zt_shift)`; when
`zt_numblks == 0` it is embedded — u64 number `idx + 2^(log2(bs) − 4)` of block 0 (its second half); otherwise u64 `idx` of
the array starting at block `zt_blk`. The entry is the leaf's block number.

**Hash** (`zap_hash`): `h = salt; for each name byte c (NOT the NUL): h = (h >> 8) ^ T[(h ^ c) & 0xFF]`, `T` = CRC-64 table
of reflected poly `0xC96C5795D7870F42`; keep the top **28** bits (**48** when `zap_flags & ZAP_FLAG_HASH64`).

**Leaf** (block `b`): header 48 B (`lh_block_type`, `lh_prefix` @16, `lh_magic` @24 = `0x2AB1EAF`, `lh_nentries` @30,
`lh_prefix_len` @32), then the hash table `l_hash[2^(log2(bs) − 5)]` (u16), then 24-byte chunks. Bucket =
`(h >> (64 − (log2(bs) − 5) − prefix_len)) & (n − 1)`; chains end at `0xFFFF`. **Entry chunk** (type 252): `le_value_intlen` @1,
`le_next` @2, `le_name_chunk` @4, `le_name_numints` @6 (bytes incl. NUL), `le_value_chunk` @8, `le_value_numints` @10,
`le_cd` @12, `le_hash` @16. **Array chunk** (type 251): 21 data bytes @1, `la_next` @22. **Values are stored big-endian**
across array chunks (`fzap_leaf_array`): a u64 value is the first 8 bytes; a u16 array (SA layouts) is consecutive BE pairs.

**Normalization**: a ZAP with `normflags ≠ 0` (a `normalization=`/`casesensitivity=` dataset) hashes the *normalized* name;
a byte-exact lookup must then fall back to scanning.

## 7. DSL — from the MOS to a file system

MOS = `ub_rootbp` → objset (type META). **Object 1** = the object directory (fat ZAP in practice — `org.illumos:checksum_salt`
is a byte array, which a microzap cannot hold): `root_dataset` → root `dsl_dir`, `config` (packed nvlist, the full vdev tree),
`features_for_read` → ZAP {feature name → refcount}, `pool_props` → ZAP (`bootfs` …).
**`dsl_dir_phys_t`** (bonus of a DSL_DIR object): `dd_head_dataset_obj` @8 · `dd_parent_obj` @16 · **`dd_child_dir_zapobj` @32**
(name → child dsl_dir) · `dd_used_bytes` @40 · `dd_quota` @64 · **`dd_props_zapobj` @80**.
**`dsl_dataset_phys_t`** (bonus of a DSL_DATASET object): `ds_dir_obj` @0 · `ds_snapnames_zapobj` @32 · `ds_referenced_bytes` @72 ·
`ds_fsid_guid` @104 · `ds_guid` @112 · `ds_flags` @120 (bit 0 INCONSISTENT) · **`ds_bp` @128** (→ the dataset's objset).
Hidden child dirs: `$MOS`, `$FREE`, `$ORIGIN`, and `%`-prefixed temporaries (in-flight `zfs recv`).
**Properties** live in `dd_props_zapobj`: `mountpoint` (string, intsize 1), `canmount` (u64: 0 off, 1 on, 2 noauto); a received
value is the same name + `$recvd`. `mountpoint` inherits: a child without it takes `parent's effective mountpoint + "/" + its
name`; `none`/`legacy` inherit verbatim; the root dataset defaults to `/<poolname>`. `canmount` does **not** inherit.

## 8. ZPL — files and directories

Object set type ZFS; **object 1 = master node** (ZAP): `ROOT` (root directory object), `VERSION` (ZPL version, SA from 5),
`SA_ATTRS` (→ SA master ZAP with `REGISTRY` and `LAYOUTS`), `normalization`, `casesensitivity`, `utf8only`, `DELETE_QUEUE`.
**Directory** = a ZAP: name → u64 `dirent` = `type << 60 | object` (type = DT_* of the mode: 4 dir, 8 regular, 10 symlink;
object in bits 0–47). No `.`/`..` entries on disk — the ZPL synthesizes them.

**System attributes** (`dn_bonustype == 44`, DMU_OT_SA): `REGISTRY` maps `ZPL_MODE`, `ZPL_SIZE`, `ZPL_LINKS`, `ZPL_MTIME`,
`ZPL_SYMLINK`, … to `num` (bits 0–15) · bswap (16–23) · **`length` (24–39, 0 = variable)**; `LAYOUTS` maps the decimal layout
number to a u16 array of attribute nums. Bonus/spill buffer: `sa_hdr_phys_t` = `u32 sa_magic` (0x2F505A) · `u16 layout_info`
(layout number bits 0–9, header size = bits 10–15 × 8) · `u16 sa_lengths[]` (one per variable-length attr, in layout order).
Attributes follow the header in layout order, each 8-byte aligned. An attribute absent from the bonus layout is looked up in
the spill block (`DNODE_FLAG_SPILL_BLKPTR`), which carries its own header (FreeBSD `zfs_dnode_sa_lookup`). ⚠ GRUB reads `size`
at a FIXED offset (`hdr + 8`) — it assumes the default ZPL layout; FreeBSD parses the registry (the right answer).
**Pre-SA** znodes (`dn_bonustype == 17`, ZPL ≤ 4): `znode_phys_t` — `zp_mtime` @16 · `zp_mode` @72 · `zp_size` @80 ·
`zp_links` @96 · `zp_flags` @120; a symlink target ≤ the bonus space lives right after the 264-byte znode, otherwise in the
object's data. SA symlinks: `ZPL_SYMLINK` (possibly in the spill block); FreeBSD falls back to the data block only for pre-SA.

## 9. The feature gate (`zfeature_common.c`)

A feature registered **without** `ZFEATURE_FLAG_READONLY_COMPAT` is in `features_for_read`; an *active* one (refcount > 0 in the
MOS ZAP; or named in the label's `features_for_read` when it is a `ZFEATURE_FLAG_MOS` feature) must be understood by a reader.
FreeBSD refuses import on any unknown name (`nvlist_check_features_for_read`, `check_mos_features`). AGNOS:

| Treatment | Features |
|---|---|
| **understood** | `org.illumos:lz4_compress`, `com.delphix:hole_birth`, `com.delphix:extensible_dataset`, `com.delphix:embedded_data`, `org.open-zfs:large_blocks` (≤ 1 MiB blocks, see § 11), `org.zfsonlinux:large_dnode`, `org.illumos:sha512`, `com.klarasystems:dynamic_gang_header`, `com.klarasystems:vdev_zaps_v2`, `com.joyent:multi_vdev_crash_dump`, `com.datto:bookmark_v2`, `com.delphix:bookmark_written`, `com.delphix:redaction_bookmarks`, `com.delphix:head_errlog`, `org.zfsonlinux:longname` (names > 255 B are skipped — the agnos VFS caps a name at 255) |
| **import, refuse per dataset/block with a named error** | `com.datto:encryption` (an encrypted dataset is not grafted), `org.freebsd:zstd_compress` (zstd blocks), `org.illumos:skein` / `org.illumos:edonr` / `org.openzfs:blake3` (blocks using them), `com.delphix:redacted_datasets` (redacted embedded BPs) |
| **refuse import** | `com.delphix:device_removal` (indirect-vdev remapping), `org.openzfs:draid`, `com.seagate:draid_failure_domains`, `org.openzfs:raidz_expansion`, and **any name not in this table** |

## 10. What the prior art does, and where AGNOS departs

| Concern | GRUB / U-Boot | FreeBSD loader | OpenZFS | **AGNOS 1.57.11** |
|---|---|---|---|---|
| Writes | none | label boot-env only | full | **none** (write = 1.57.12) |
| Uberblock | max txg | max (txg, timestamp, MMP seq) | same | **FreeBSD/OpenZFS rule** |
| Vdev types | disk, mirror, raidz | + raidz reconstruction, indirect remap | all | **disk/file, mirror (any one child)**; raidz/dRAID/indirect and >1 top-level vdev refused — agnos's block layer exposes one device per backend tag, so a multi-device pool cannot be assembled (departure, stated) |
| Feature gate | MOS `features_for_read` | label + MOS, unknown → refuse | n/a | **label + MOS, § 9 table** |
| Checksums | fletcher2/4, sha256 | + sha512, skein, blake3 | all | fletcher2/4, sha256, sha512; skein/edonr/blake3 refused per block |
| Compression | lzjb, lz4, zle, gzip | + zstd | all | lzjb, lz4, zle, gzip; **zstd refused per block** (follow-on) |
| SA attributes | fixed offsets | registry + layouts + spill | full | **registry + layouts + spill** (FreeBSD) |
| Large dnodes | 512 B read | 512 B read (bonus past slot 0 is not read) | full | **reads `1 + dn_extra_slots` slots** (departure: FreeBSD's struct read truncates a large bonus) |
| Fat-ZAP enumeration | leaves at blocks 1..n | assumes leaves are blocks `1..zap_num_leafs` | cursor via ptrtbl | **every block `1 .. zap_freeblk−1` whose header is a valid leaf** (departure: FreeBSD's assumption breaks once the ptrtbl moves out of block 0) |
| Datasets | one, by path syntax `/dataset@/path` | one (bootfs or root) | all, at their mountpoints | **every filesystem with `canmount=on` and a mountpoint, grafted under `/mnt/zfs` like `zpool import -o readonly=on -R /mnt/zfs` + `zfs mount -a`** |
| ZIL | not replayed | not replayed | replayed at import | **not replayed** — the last committed txg; un-replayed `fsync`s since it are invisible (same as both boot readers) |
| Caching | one block | one dnode block | ARC | **16 × 128 KiB metadata slots keyed by (DVA0, logical birth)** — the ARC's identity — plus the last data block |
| Byte order | both | both | both | **little-endian pools only**; a byteswapped uberblock is refused by name |

## 11. AGNOS mapping

- **Modules**: `kernel/core/zfs_codec.cyr` — fletcher2/4, SHA-256, SHA-512/256, lz4, lzjb, zle, inflate (zlib), the ZAP
  hash; proven on the host against Python/`lz4`-CLI vectors by `scripts/check/host-zfs-oracles.sh`. `kernel/core/zfs.cyr` —
  probe, labels, uberblock, block reads (gang, embedded, ditto copies), dnodes, ZAP, DSL grafts, ZPL, the VFS-facing calls.
- **Memory**: no large `.bss` — the image has ~97 KB under the `0x390000` wall. Three 2 MiB regions from
  `pmm_alloc_2mb_run`, through the direct map, allocated only when a probe finds a label: 1 MiB raw I/O + 1 MiB decompressed
  data block; 16 × 128 KiB metadata cache; label/uberblock buffers, gang headers, dnode slots (16 KiB, a full large dnode),
  path/name/symlink scratch. Blocks whose `lsize` > 1 MiB (data) or > 128 KiB (metadata) are refused by name.
- **Probe**: after exFAT, before `vfs_mount_init`; every registered backend, whole disk then every non-ESP GPT partition of
  `blk_active`; the 12-byte nvlist signature at 16 KiB first, then the full gate. First pool wins.
- **VFS**: `FS_ZFS = 4` (the next `FsBackend` id; `mountlist`#104 backend 4), mounted at **`/mnt/zfs`** (and at `/` only when no
  ext2/FAT/exFAT root exists, the existing rule). Read-only by construction: create/write/unlink/mkdir/rmdir/rename/link/symlink
  answer −1. New fd types `VFS_ZFS_FILE` (pos, size, dataset, object — a real streaming file, any size, `lseek`able) and
  `VFS_ZFS_DIR` (`getdents`). `stat`/`lstat`/`readlink`/`readdir`/`readdir_at`/`statfs` and exec-from-ZFS route by mount.
- **Locking**: every entry takes `fs_spin_lock` (module-global scratch, one walker at a time) — the FAT/exFAT/ext2 rule.

## 12. Oracle and gates

- `scripts/tool/zfs-fixture.sh` boots **FreeBSD 15.1** (OpenZFS in base, `makefs -t zfs`, `zdb`) under QEMU/KVM, builds the
  pools on raw files — default features, ashift 9 and 12, pool version 28, ZPL 4, a mirror, raidz (refusal), `makefs`, gzip /
  lzjb / zle / off / 1 MiB records / sha256 / sha512 / skein / blake3 / zstd / encrypted / legacy / custom / canmount=off
  datasets, forced gang blocks, a 3000-entry fat-ZAP directory, embedded blocks, holes, xattrs/spill — and writes a manifest
  of what `zpool import -o readonly=on -R` shows (`D`/`F size sha256`/`L target`/`M dataset`) plus `zdb` dumps.
- `zfs-smoke.sh`: a `ZFS_SELFTEST` kernel walks every grafted tree and prints each file's size + SHA-256; the smoke diffs that
  against the manifest (and a ring-3 exerciser reads through the syscalls and runs a binary exec'd **from** ZFS).
- Host: `host-zfs-oracles.sh` (codec vectors, mutation-proven).

## 13. Falsification rubric

- **PASS** = every manifest `F` line reproduced byte-exact (size + SHA-256) by the kernel, every `D`/`L`/`M` line present and
  nothing extra; the refused datasets/blocks fail with their named line and nothing else breaks; no regression to ext2 / FAT /
  exFAT / boot.
- **FALSIFIED / rethink** = a checksum mismatch on a block OpenZFS reads (→ re-derive the word order / covered length, § 3);
  a fat-ZAP directory missing entries (→ enumeration rule, § 6); a file whose tail is wrong (→ `datablkszsec` / `maxblkid` /
  hole handling, § 5); a small file reading as zeros (→ embedded decode, § 2); a mirror side that cannot be read alone
  (→ DVA vdev-id mapping, § 1/§ 2).

## 13a. Result (agnos 1.57.11, 2026-10-09)

First contact with real OpenZFS pools (FreeBSD 15.1's OpenZFS, `scripts/tool/zfs-fixture.sh`): **every lane
reproduced its manifest exactly on the first comparison** — main (3,086 readable files of 3,090; the four others are
under the skein / edonr / blake3 datasets, refused by property; one zstd file refused by name; 28 dirs, 6 symlinks,
14 grafts), ashift 9, pool v28, each mirror side alone, `makefs`, and raidz refused with nothing mounted. Two
findings from building it, both now in § 3 / § 10:
- **SHA-512/256 word order differs from SHA-256's** — OpenZFS's native SHA-512 writes the digest BYTES into
  `zc_word[]` (`sha2_zfs.c`), so on a little-endian pool word *i* = `bswap64(H[i])`; SHA-256 is `BE_64` of each
  digest word. Caught by the codec's host oracle before first boot.
- **lz4 and gzip must decode to exactly `lsize`** (current OpenZFS); the reader checks the decoder's output length.
The image cost (~100 KB) moved agnos's BSP boot stack up 256 KB (operator ruling: allow the growth).

## 14. References

Sun Microsystems, *ZFS On-Disk Specification* (2006, draft). OpenZFS master: `include/sys/*.h` and `module/zfs/*.c` listed in
§ 0. FreeBSD `stand/libsa/zfs/{zfsimpl.c,nvlist.c}`, `sys/cddl/boot/zfs/{zfsimpl.h,zfssubr.c,lzjb.c,zle.c,fletcher.c,
sha256.c}`, `usr.sbin/makefs/zfs/`. GRUB 2 `grub-core/fs/zfs/zfs.c`; U-Boot `fs/zfs/zfs.c`. RFC 1950 / 1951 (zlib/deflate);
the LZ4 block format; FIPS 180-4 (SHA-256, SHA-512/256). zpool-features(7). vidya `content/filesystems/concept.toml`. AGNOS:
[`storage-fs-prior-art.md`](storage-fs-prior-art.md) § 11 (VFS lift), [`exfat-prior-art.md`](exfat-prior-art.md) (the
module/mount pattern this follows), `kernel/core/{vfs,block,gpt,exfat}.cyr`.
