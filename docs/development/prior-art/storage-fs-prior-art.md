# Storage & Filesystem Prior Art — the single consolidated doc

Block backends, on-disk formats, write commit-ordering, checksum recipes, the VFS lift, exec-from-disk, and every iron result. Supersedes: `ext2-ext4-extents-`, `ext2-ext4-write-`, `ext2-iron-burn-audit`, `ext4-64bit-`, `ext4-extent-alloc-`, `ext4-jbd2-`, `ext4-jbd2-iron-burn-audit`, `ahci-iron-burn-audit`, `ramdisk-virtio-modern-`, `fat-family-`, `exfat-`, `flush-cache-`, `metadata-csum-write-iron-burn-audit`, `vfs-generic-write-`, `exec-from-disk-`, `../exec-iron-manual-tests`.

# PART I — WHAT IS TRUE

## 1. Block layer

Tags: `BLK_NONE`, `BLK_VIRTIO`, `BLK_NVME`, `BLK_AHCI`, `BLK_USB_MS=4`, `BLK_RAMDISK=5`. Effective priority (highest active wins): **NVMe > AHCI > USB-MS > VIRTIO > RAMDISK > NONE**.

`blk_write` (`block.cyr:164`) dispatches: `nvme_blk_write` (`nvme.cyr:960` → `nvme_write_lba :784`, NVMe opcode 0x01, page-aligned scratch bounce) · `ahci_blk_write` (`ahci.cyr:1142` → `ahci_write_lba :1003`, ATA WRITE_DMA_EXT 0x35) · `msc_blk_write` (SCSI WRITE(10)) · `vblk_blk_write` · `ramdisk_blk_write`.

**The 1.33.x WRITE arc's biggest audit finding: the block-device WRITE primitives already existed and were iron-validated.** The whole arc was the ext2 metadata layer above an already-working block writer — zero driver work, zero DMA work.

`blk_mark_registered(tag)` closed a bypass where AHCI/USB-MS secondary/tertiary registration paths never set the `blk_registered` bit; the multi-backend ext2 probe is functional ONLY with that fix. `blk_lba_bytes(tag)` (established 1.31.2 for the USB-MS optical case) must be respected when computing byte offsets — never assume 512.

### GPT
512-B-sector layout: LBA 0 protective MBR · LBA 1 primary header · LBA 2-33 entry array (32 LBAs × 512 B = 16 KB = 128 × 128 B) · LBA 34..(end-34) data · (end-33)..(end-1) backup array · last LBA backup header. LBA 2 = entries 0-3, LBA 3 = 4-7, LBA 4 = 8-11, **LBA 5 = entries 12-15**, LBA 33 = 124-127. `gpt.cyr` 512 LOC at 1.31.5; `gpt_partition_info(idx)` → `{type_guid, first_lba, last_lba, name}`. Its CRC32 is **IEEE 0xEDB88320** — must NOT be reused for ext4 metadata checksums.

Partition gating uses the binary-stable Linux-FS type GUID `0FC63DAF-8483-4772-8E79-3D69D8477DE4`, never the human-readable name (parted and sgdisk write UTF-16LE names differently). `GPT_TYPE_LINUX_FS_LO` carried a byte typo (`0xC663AF` for `0xC63DAF`); before the fix, valid Linux-FS partitions displayed as `(unknown type)`.

### Flush-cache — per-transport opcodes

| Transport | Command | Opcode / type |
|---|---|---|
| NVMe | FLUSH | NVM cmd **0x00**, NSID 1, no PRP, CDW10-15 = 0 |
| ATA via AHCI | FLUSH CACHE EXT | **0xEA** (0xE7 = the 28-bit FLUSH CACHE) |
| SCSI via USB-MS BBB | SYNCHRONIZE CACHE(10) | **0x35** (0x91 = 16-byte variant) |
| VirtIO-blk | `VIRTIO_BLK_T_FLUSH` | type **4**, gated on `VIRTIO_BLK_F_FLUSH` bit 9 |
| RAM-disk | — | n/a, honest no-op returning success |

SYNCHRONIZE CACHE(10) whole-device CDB: `[0]=0x35` · `[1]=0x00` (IMMED clear → device completes flush before good CSW) · `[2..5]=0` (LBA BE u32) · `[6]=0x00` (group) · `[7..8]=0` (block count; 0 = to last LBA) · `[9]=0x00` (control). `dCBWDataTransferLength = 0`.

AHCI non-data shape for 0xEA: H2D Register FIS byte0=0x27, byte1=0x80, byte2=opcode, byte7=0x40 (LBA bit), rest zero; command header word0 = `CFL(5) | PRDTL(0<<16)`, W=0. `ahci_issue_rw` (`ahci.cyr:922`) is **data-only** (requires count>0, PRDTL=1) so FLUSH needs a `PRDTL=0` sibling.

**Timeout gotcha:** a flush is NOT bounded by the normal-I/O timeout. ATA8-ACS permits FLUSH CACHE EXT to take tens of seconds (~30 s); NVMe FLUSH likewise on a large dirty cache. `nvme_io_poll`'s 10M-iteration ceiling and `AHCI_TIMEOUT_SPINS` are tuned for single-sector transfers — the flush path needs its own `*_FLUSH_TIMEOUT_SPINS` (the way USB-MS got `XHCI_BULK_TIMEOUT_SPINS` at 1.31.3). A flush reporting timeout when the drive simply needed 3 s is a false durability failure. A device with no writeback cache may answer CHECK CONDITION / INVALID COMMAND OPCODE — **benign, not an error.**

`blk_flush_on(tag)` mirrors `blk_write_on`, same `blk_registered` gate. `ext2_sync()` (`ext2.cyr:598`) sets `EXT2_VALID_FS`, clears `ext2_fs_dirty`, writes the superblock, THEN `blk_flush_on(ext2_backend)` — the flush goes last because every preceding `blk_write_on` already completed at the controller; the flush pushes controller-acked data through the drive's own cache.

**SCOPE HONESTY (kept deliberately):** there is **no reproducible data-loss symptom to chase.** `persist.txt` survived a real power-cycle on the Crucial P3 with no explicit flush, because every write is synchronous through `blk_write` which completes the controller command before returning — kernel step-ordering IS on-disk ordering; there is no AGNOS writeback cache to reorder behind. FLUSH closes the **contract**, not a bug. **Falsification corollary:** if a backend's flush is genuinely a no-op under synchronous completion (VirtIO without `F_FLUSH`, RAM-disk), document it and return success; do **NOT** manufacture a writeback-cache layer AGNOS does not have.

## 2. ext2/ext4 on-disk layout

Superblock at **byte offset 1024** from partition start; AGNOS reads it as two 512-B sectors at `partition_first_lba + 2` and `+3`.

| Off | Sz | Field | Note |
|---|---|---|---|
| 4 | 4 | `s_blocks_count` | |
| **20** | 4 | **`s_first_data_block`** | 0 if blocksize ≥ 2048, **1 if blocksize == 1024** |
| **24** | 4 | **`s_log_block_size`** | blocksize = `1024 << s_log_block_size` (0/1/2/3 → 1K/2K/4K/8K) |
| 32 | 4 | `s_blocks_per_group` | |
| 40 | 4 | `s_inodes_per_group` | |
| **56** | 2 | **`s_magic`** | **MUST be 0xEF53** — first sanity gate |
| 76 | 4 | `s_rev_level` | 0 = GOOD_OLD (128-B inode), 1 = DYNAMIC |
| 84 | 4 | `s_first_ino` | 11 on dynamic-rev |
| **88** | 2 | **`s_inode_size`** | 128 ext2, 256 modern ext4 |
| **92/96/100** | 4 ea | `s_feature_compat` / `_incompat` / `_ro_compat` | |
| **0x68 (104)** | 16 | **`s_uuid`** | csum_seed source |
| 224 | 4 | `s_journal_inum` | typically 8 |
| **254** | 2 | **`s_desc_size`** | 32 or 64; read ONLY when 64BIT set, else default 32 |
| 0x150 | 4 | `s_blocks_count_hi` | |
| 0x270 | 4 | `s_checksum_seed` | only when incompat CSUM_SEED |
| **0x3FC (1020)** | 4 | **`s_checksum`** | |

**⛔ `s_first_data_block` is 0 when blocksize ≥ 2048 and 1 when blocksize == 1024** (the superblock IS block 1). BGDT lives at block `s_first_data_block + 1`. **Never hard-code "BGDT at block 1" — it reads garbage on a 1024-byte-block filesystem.**

### Block Group Descriptor (32 B legacy; `s_desc_size` — typically 64 — with INCOMPAT_64BIT)

| Off | Sz | Field | Off | Sz | Field |
|---|---|---|---|---|---|
| +0 | 4 | `bg_block_bitmap` | **0x20** | 4 | `bg_block_bitmap_hi` |
| +4 | 4 | `bg_inode_bitmap` | **0x24** | 4 | `bg_inode_bitmap_hi` |
| +8 | 4 | `bg_inode_table` | **0x28 (40)** | 4 | `bg_inode_table_hi` |
| +12 | 2 | `bg_free_blocks_count` | 0x2C | 2 | `bg_free_blocks_count_hi` |
| +14 | 2 | `bg_free_inodes_count` | 0x2E | 2 | `bg_free_inodes_count_hi` |
| +16 | 2 | `bg_used_dirs_count` | 0x30 | 2 | `bg_used_dirs_count_hi` |
| **0x18** | 2 | `bg_block_bitmap_csum_lo` | **0x38** | 2 | `bg_block_bitmap_csum_hi` |
| **0x1A** | 2 | `bg_inode_bitmap_csum_lo` | **0x3A** | 2 | `bg_inode_bitmap_csum_hi` |
| **0x1E (30)** | 2 | `bg_checksum` | | | |

### Inode (128 B legacy, 256 B typical ext4)

| Off | Sz | Field | Off | Sz | Field |
|---|---|---|---|---|---|
| 0 | 2 | `i_mode` (type = `& 0xF000`: REG 0x8000, DIR 0x4000, LNK 0xA000) | 32 | 4 | `i_flags` |
| 4 | 4 | `i_size` | **40** | **60** | **`i_block[15]`** |
| 8/12/16 | 4 ea | `i_atime` / `i_ctime` / `i_mtime` | **0x7C (124)** | 2 | **`i_checksum_lo`** |
| 26 | 2 | `i_links_count` | 108 | 4 | `i_size_high` |
| **28** | 4 | **`i_blocks`** | **0x82 (130)** | 2 | **`i_checksum_hi`** |

**⛔ `i_blocks` is in 512-byte SECTORS, not filesystem blocks** — a 4 KB block adds **8**. Getting it wrong makes e2fsck report "i_blocks wrong" on every file.

`i_flags` bit **0x80000** (bit 19) = `EXT4_EXTENTS_FL`; bit **0x1000** = `INDEX_FL` (htree).

**Inode-number → location** (identical across Linux / FreeBSD / OpenBSD / Haiku):
```
inode_num -= 1                                  # inodes are 1-indexed
block_group       = inode_num / s_inodes_per_group
index_in_group    = inode_num % s_inodes_per_group
inode_table_block = bgdt[block_group].bg_inode_table
byte_offset       = index_in_group * s_inode_size
target_block      = inode_table_block + byte_offset / blocksize
offset_in_block   = byte_offset % blocksize
```
Reserved inodes: 1 bad-blocks, **2 root dir (every path lookup starts here)**, 3/4 obsolete ACL, 5 boot loader, 6 undelete, 7 reserved GD, **8 journal**, 11 lost+found.

### Directory entry v2 (variable, 4-byte aligned)

| Off | Sz | Field |
|---|---|---|
| 0 | 4 | `inode` (0 = tombstone — skip but advance) |
| 4 | 2 | `rec_len` — always a multiple of 4, **minimum 12** |
| 6 | 1 | `name_len` |
| 7 | 1 | `file_type` — valid ONLY if INCOMPAT_FILETYPE (0x0002); else it is name_len's high byte. 0=UNK 1=REG 2=DIR 3=CHR 4=BLK 5=FIFO 6=SOCK 7=LNK |
| 8 | name_len | `name`, not NUL-terminated |

Validation predicates, each ABORTs the walk: `rec_len < 12` · `rec_len & 3` · `rec_len < 8 + name_len` · `block_offset + rec_len > blocksize` · `inode > s_inodes_count` · **`rec_len == 0`**.

**⛔ `rec_len == 0` is the single most important dirent defense — without it a corrupt filesystem infinite-loops the kernel.**

A directory's `i_size` is always a multiple of blocksize; the last entry's `rec_len` is inflated to consume the rest of the final block; there is no explicit terminator.

### Indirect tree
`i_block[0..11]` = 12 direct, `[12]` single-indirect, `[13]` double, `[14]` triple. `ptrs = blocksize/4` (1024 at 4 K, `ptrs_bits = 10`). Linux `ext2_block_to_path`: `<12` → depth 1; `-=12 < ptrs` → offsets[0]=12, depth 2; `-=ptrs < ptrs²` → offsets[0]=13, `[1]=i>>ptrs_bits`, `[2]=i&(ptrs-1)`, depth 3; `-=ptrs² < ptrs³` → offsets[0]=14, `[1]=i>>(2·ptrs_bits)`, `[2]=(i>>ptrs_bits)&(ptrs-1)`, `[3]=i&(ptrs-1)`, depth 4; else block-too-big. Size limits at 4 K blocks: direct 48 KB · +single 4.05 MB · +double ~4 GB · +triple ~4 TB (capped ~16 TB by 64-bit i_size). Needs exactly three 4 KB scratch pages, allocated once at mount.

### ext4 extents (all 12 B, packed)

```
ext4_extent_header: eh_magic(2)=0xF30A | eh_entries(2) | eh_max(2) | eh_depth(2) | eh_generation(4)
ext4_extent  (leaf): ee_block(4) | ee_len(2) | ee_start_hi(2) | ee_start_lo(4)
ext4_extent_idx    : ei_block(4) | ei_leaf_lo(4) | ei_leaf_hi(2) | ei_unused(2)
```
Inode-embedded root: bytes 0-11 of `i_block[]` = header, 12-59 = 4 entries (`eh_max ≈ (60-12)/12 = 4`). Tree blocks hold header + `(blocksize-12)/12` entries = **340 at 4 KB**. `EXT4_MAX_EXTENT_DEPTH = 5`.

**⛔ The 48-bit shift trap.** Linux writes `block |= ((ext4_fsblk_t)le16_to_cpu(ex->ee_start_hi) << 31) << 1;` — `<<31<<1` rather than `<<32` because `x << 32` is **UB in C when the type is 32-bit**. It trapped multiple BSD porters. Cyrius u64 is unambiguous so `(u64)hi << 32 | lo` is safe, but comment it for a future 32-bit target. **Silent failure mode: extents past block 2³² read with low-32 only → corruption with no error indication.**

**⛔ `ee_len > 32768` = UNWRITTEN extent.** `actual_len = ee_len - 32768`; physical blocks ARE allocated but content is undefined. Correct behavior: **ZERO-FILL the buffer, do NOT issue `blk_read`.** Linux, FreeBSD and OpenBSD all do this; a naive driver returns pre-allocation disk garbage.

Physical block from an extent = `(ee_start_hi << 32) | ee_start_lo` (48-bit).

### Feature-flag triage

`s_feature_incompat`: 0x0001 COMPRESSION · 0x0002 FILETYPE · 0x0004 RECOVER · 0x0008 JOURNAL_DEV · 0x0010 META_BG · 0x0040 EXTENTS · 0x0080 64BIT · 0x0100 MMP · 0x0200 FLEX_BG · 0x0400 EA_INODE · 0x1000 DIRDATA · 0x2000 CSUM_SEED · 0x4000 LARGEDIR · 0x8000 INLINE_DATA · 0x10000 ENCRYPT.

| Verdict | Bits | Reason |
|---|---|---|
| **REFUSE** | COMPRESSION, JOURNAL_DEV, DIRDATA, INLINE_DATA, ENCRYPT, BIGALLOC (ro_compat 0x0200) | data unreadable / not a filesystem / walkers return garbage / `cat` would print ciphertext — refuse rather than mislead / cluster-not-block allocation alters bitmap interpretation even for RO |
| **TOLERATE** | FILETYPE, RECOVER (read stale data RO — OpenBSD precedent), MMP, FLEX_BG, EA_INODE, CSUM_SEED, LARGEDIR | |
| deferred | META_BG (only needed >256 TB) | |

**Supported-incompat mask history: `0x6502` (Phase 1-3) → `0x6542` (+EXTENTS) → `0x6746` (shipped read) → `0x67C6` (+64BIT, 0x80).** Check is `(s_feature_incompat & ~SUPPORTED_MASK) == 0`, else `ext2: unsupported incompat bits: 0x<hex>`.

`s_feature_ro_compat`: 0x0001 SPARSE_SUPER · 0x0002 LARGE_FILE · 0x0008 HUGE_FILE · 0x0010 GDT_CSUM (uninit_bg, legacy crc16 — refuse-write) · 0x0020 DIR_NLINK · 0x0040 EXTRA_ISIZE · 0x0200 BIGALLOC · 0x0400 METADATA_CSUM · 0x8000 PROJECT. **Read tolerates ro_compat freely; WRITE must HONOR ro_compat or refuse — that is the whole meaning of the class.** Write mask = `SPARSE_SUPER | LARGE_FILE | HUGE_FILE | DIR_NLINK | EXTRA_ISIZE | PROJECT`.

Comparative RO support: Linux ext2 driver = FILETYPE + META_BG · FreeBSD ext2fs = FILETYPE + META_BG + EXTENTS + 64BIT + FLEX_BG + CSUM_SEED · OpenBSD ext2fs = EXTENTS + FLEX_BG + META_BG + RECOVER.

**64BIT changes** `s_desc_size` 32→64, BGDT stride, the `_hi` halves at 0x20-0x30, `s_blocks_count_hi`@0x150. **The on-disk inode block-pointer format does NOT widen** — `i_block` stays 60 bytes; >16 TB requires extents. Every reference reads `s_desc_size` only when the 64BIT bit is set, defaulting to 32. AGNOS refuses `s_desc_size > 64` and refuses `bg_inode_table_hi != 0`.

### Probe gating
Backend order NVMe → AHCI → USB-MS → VirtIO → RAMDISK, first-wins. Three-check false-positive gate: `s_magic == 0xEF53` **AND** `s_log_block_size <= 2` **AND** `s_inodes_per_group > 0`. btrfs uses magic `_BHRfS_M` at byte 65,536 (LBA 128), so LBA-2 of a btrfs partition cannot accidentally match 0xEF53.

## 3. Write commit ordering (no journal)

Converged across FreeBSD `ext2_alloc.c`, the ext2 design papers, and the e2fsprogs fsck-recovery model:

> **Write the thing being POINTED TO before the POINTER, and write the ALLOCATION BIT before the USE.**

| Operation | Order (each step one `blk_write`, completed before the next) |
|---|---|
| **Append block** | bitmap-set → data → (indirect) → inode → BGDT count → SB count |
| **Free block** | inode-clear-ptr → (indirect-clear) → bitmap-clear → BGDT count → SB count |
| **Create file** | inode-bitmap-set → inode-init (`put_inode`) → dirent-insert → BGDT/SB counts |
| **Unlink** | dirent-remove → inode links-- → (if 0) free blocks → inode-bitmap-clear → counts |
| **mkdir** | inode-bitmap-set → alloc dir block (bitmap + data with `.` and `..`) → inode-init → parent links++ and put → dirent-insert → counts + `used_dirs++` |
| **Extent append** | data block → tree-node block(s) → inode |

**ACCEPTED failure:** leaked blocks/inodes or a stale free-count — all `e2fsck -fy` fixable. **FORBIDDEN:** a live inode pointer to a block whose bitmap bit is clear, or two inodes pointing at one block. The ordering makes both impossible.

**The write gate is two-part: (a) the data reads back inside AGNOS, AND (b) `e2fsck -fn` on the host returns clean (exit 0, no "FIXED"). Part (b) is the load-bearing half — a file that reads back but leaves e2fsck screaming is a FAIL.**

FAT has the same contract (no journal): allocate + link the FAT entry before publishing the dirent's `FstClus`; free the dirent (or its `FstClus`) before freeing the FAT entries. Forbidden: a live dirent pointing at a chain the FAT marks free, or two dirents sharing a chain. Accepted: leaked clusters, stale `Free_Count`.

### Mechanics
- **Inode write-back is read-modify-write at BLOCK granularity** — read the inode-table block, splice `inode_size` bytes at the inode's offset, write the whole block. Never write a bare `inode_size` slice: you clobber adjacent inodes sharing the block.
- `i_links_count` on create: regular file starts at 1; a directory starts at **2** (`.` plus the parent's entry) and the parent's count goes +1 (the `..`).
- Block bitmap: one bit per block, LSB-first, ≤ one FS block (4096 B = 32768 bits = 32768 blocks/group, the mkfs default, never spills). Bit *b* of group *g* = block `s_first_data_block + g*blocks_per_group + b`. Reserved blocks at group start are **already set by mkfs** — a naive first-free-bit scan correctly skips them; **never compute the reserved region yourself, trust the bitmap** (the FreeBSD posture). `bg_block_bitmap` is the bitmap's own block number — read it from BGDT +0, never compute it.
- Inode allocator: inode *i* in group `(i-1)/ipg`, bit `(i-1)%ipg`; first non-reserved is `s_first_ino`.
- Dirent insert (FreeBSD `ext2_direnter` / Linux `ext2_add_link`): `needed = 8 + name_len` rounded up to 4. Reuse a tombstone if `inode==0 && rec_len>=needed`; else split a live entry's slack if `rec_len - real >= needed` (new entry at `off+real`, `new.rec_len = entry.rec_len - real`, `entry.rec_len = real`); else allocate a new dir block whose whole block is one entry with `rec_len = blocksize`, `i_size += blocksize`. mkfs-created dirs always have last-entry slack, so the alloc-new-block path only triggers on a genuinely full block.
- Dirent remove (FreeBSD `ext2_dirremove`): **do NOT shift bytes** — coalesce the victim's `rec_len` into the previous entry; if it is first in its block, tombstone it (`inode = 0`). e2fsck treats both as clean.
- htree posture: if `i_flags & 0x1000`, **clear INDEX_FL on first insert** and treat the dir as linear — e2fsck rebuilds the index with a benign warning.
- Timestamps: AGNOS has no RTC wired at the FS layer; a fixed sentinel epoch or the boot-tick counter is honest — **e2fsck does not validate timestamp VALUES**, only that the fields exist.
- Files AGNOS creates get `i_flags` WITHOUT `EXTENTS_FL` and use the indirect map. Legal on ext4 (the flag is per-inode); e2fsck accepts a mixed FS. 1.33.1 bite 1 added a guard refusing to mutate Linux-created extent-mapped files/dirs.

### Extent-allocation grow ladder (1.37.x)
Converged append: (1) descend to the rightmost leaf remembering the path; (2) **extend the last extent** if `new_logical == last.ee_block + last.ee_len` AND `new_phys == last_phys + last.ee_len` AND `ee_len < 32768` → `ee_len += 1` (the cheap common path); (3) else insert `{ee_block, ee_len=1, phys}` if `eh_entries < eh_max`; (4) else split — new tree block, move half the entries, add/extend a parent index entry; root full → grow depth (`ext4_ext_grow_indepth`); fix `ee_block`/`eh_entries` up the path. The block allocator takes a **goal hint preferring `last_phys+1`** (Linux `ext4_ext_find_goal`) so step 2 hits often.

Shipped 0→1→2: **1.37.0** depth-0 append · **1.37.1** `ext2_extent_grow_indepth` spills the 4 root extents into a new leaf (eh_max 340 at 4 K), root becomes one index entry · **1.37.2** `ext2_extent_add_sibling_leaf` gives up to 4 leaves (~4 × eh_max extents) without depth 2 · **1.37.3** `ext2_extent_grow_indepth2` spills the root's 4 index entries into an INDEX block (`eh_depth=1`), root becomes `eh_depth=2`. Depth-3 is unreachable in practice (~115,000 extents required); sibling index blocks and depth-3 deliberately not implemented. Extent tree-node checksum uses the same seed as the inode checksum, tail field at offset `12 + eh_max*12` (`ext2_extent_node_csum_stamp`). 1.37.3 QEMU smoke drove `eh_depth==2`, final depth=2, size 11.1 MB, ~1360 extents, e2fsck clean.

## 4. CRC32c metadata_csum recipes

ext4 metadata checksums use **CRC32c — Castagnoli polynomial `0x1EDC6F41`, bit-reflected `0x82F63B78`** — **NOT** the IEEE 802.3 CRC32 (`0xEDB88320`) that `gpt.cyr` implements. Different polynomial → a new routine; do not reuse `gpt_crc32`.

**e2fsprogs `ext2fs_crc32c_le(crc, buf, len)` has NO implicit init and NO final XOR** — it is a pure running update; the caller supplies the starting crc (a seed or `~0`) and uses the result as-is. Getting this wrong makes every checksum off by a constant transform and e2fsck rejects all of them.

**Self-test vector: `crc32c(~0, "123456789", 9) = 0x1CF96D7C`** (the raw non-finalized running value). The standard finalize-and-reflect value **`0xE3069283` is NOT what this code produces.**

**csum_seed**: if incompat CSUM_SEED (0x2000) → `s_checksum_seed` @ SB `0x270`; else `ext2_crc32c(0xFFFFFFFF, &s_uuid, 16)` with `s_uuid` @ SB `0x68`. **Default `mkfs.ext4` does NOT set CSUM_SEED.**

| Class | Seed | CRC span | Store | Width |
|---|---|---|---|---|
| **Superblock** | **`~0`** (NOT csum_seed) | bytes `[0, 0x3FC)` of the 1024-B SB | `s_checksum` @ 0x3FC | full 32 |
| **Group descriptor** | csum_seed, then group# as LE32 (4 B) | `desc[0, 0x1E)` ++ **two literal zero bytes** in place of `bg_checksum` ++ (64bit only) resume at 0x20 for `desc_size-0x20` | `bg_checksum` @ 0x1E | low 16 |
| **Block bitmap** | csum_seed | `(blocks_per_group+7)/8` bytes | `_lo` @ 0x18, `_hi` @ 0x38 (64bit) | 16+16 |
| **Inode bitmap** | csum_seed | **`(inodes_per_group+7)/8` bytes** | `_lo` @ 0x1A, `_hi` @ 0x3A (64bit) | 16+16 |
| **Inode** | csum_seed, then ino# LE32, then `i_generation` LE32 | full `inode_size` bytes with `i_checksum_lo`@0x7C and `i_checksum_hi`@0x82 **zeroed during the CRC** (restore after) | `_lo` @ 0x7C, `_hi` @ 0x82 (only if `i_extra_isize >= 4`) | 16+16 |
| **Directory leaf** | csum_seed, then dir-ino# LE32, then dir `i_generation` LE32 | dirents `[0, blocksize-12)` ++ the tail's first 8 bytes | `det_checksum` @ `blocksize-4` | full 32 |

For a 32-byte group descriptor the resume clause is empty (`0x20 == size`).

**⛔ THE #1 SILENT CHECKSUM TRAP: the inode-bitmap checksum span is `(inodes_per_group+7)/8`, NOT blocksize.** For ipg=8192 that is **1024 B** while the block is **4096 B** — and the block bitmap's span happens to equal the full 4096-B block at bpg=32768, so the two look like they should match and don't.

`struct ext4_dir_entry_tail` (12 B at the end of every leaf dir block):
```
det_reserved_zero1 (4) = 0      # looks like a dirent with inode=0
det_rec_len        (2) = 12
det_reserved_zero2 (1) = 0      # name_len=0
det_reserved_ft    (1) = 0xDE   # the EXT4_FT_DIR_CSUM marker
det_checksum       (4)
```
**Under metadata_csum, usable directory space is `blocksize-12`.** The 12-byte tail must never be walked as a reusable tombstone; new dir blocks get `rec_len = blocksize-12` plus a written tail.

**64BIT-write turned out to be very nearly a no-op**, contradicting the original blanket refusal: on this box every `_hi` half is genuinely 0 (FS < 16 TB, block numbers < 2³², per-group counts < 2¹⁶); the block-pointer `_hi` halves at 0x20/0x24/0x28 and the count `_hi` halves at 0x2C/0x2E/0x30 are preserved untouched by the whole-BGDT-block RMW; the `desc_size` stride in `ext2_grp_off` was already correct. The only real work was lifting the `incompat & 0x80` refusal. **The prior-art doc scoped 64BIT at "~200 LOC"; the actual implementation was ~25-30 LOC** — the 200 figure was a worst-case bound assuming block-number math widened throughout, only needed above 16 TB.

**THE VALIDATION METHOD THAT MADE THE 1.33.1 BURN SAFE — reusable pattern.** With writes still gated, a **compute-and-compare pass reproduced, for every checksum class, the value e2fsprogs had ALREADY written on disk** — superblock, group descriptor, block bitmap, inode bitmap, inode, and dir leaf all matched, and the UUID-derived `csum_seed` matched the host (`csum on=1 seed=e25418d4`). **That proves the algorithm against the same code e2fsck runs, before a single byte is written.** Only then did the full write smoke run on the checksummed image and land e2fsck -fn clean; the full image matrix (stripped / 64bit / metadata_csum) all PASS. e2fsprogs `lib/ext2fs/csum.c` is simultaneously the derivation source and the oracle — e2fsck IS that code in verify mode.

## 5. jbd2

The journal is a regular file at `s_journal_inum` (SB +224), typically inode 8. 32 MiB at 4 KiB = 8192 blocks; block 0 is the journal superblock. **ALL jbd2 on-disk fields are BIG-ENDIAN** (JBD inherited Tweedie's bigendian-on-disk choice from ext3).

**Journal superblock**: `h_magic`@0x00 = **0xC03B3998** · `h_blocktype`@0x04 = 4 (V2; 3 = V1) · `h_sequence`@0x08 · `s_blocksize`@0x0C · `s_maxlen`@0x10 · `s_first`@0x14 (usually 1) · `s_sequence`@0x18 · **`s_start`@0x1C (0 = clean/empty journal; non-zero = committed-or-running transactions start there)** · `s_errno`@0x20 · `s_feature_compat/incompat/ro_compat`@0x24 · **`s_uuid[16]`@0x30** · `s_nr_users`@0x40 · `s_dynsuper`@0x44 · `s_max_transaction/_trans_data`@0x48 · `s_checksum_type` u8 @0x50 + 3 reserved · `s_padding[42]`@0x54 · `s_checksum`@0xFC · `s_users[16][]`@0x100.

**Descriptor block** `h_blocktype = 1`; tags begin at **0x0C**.

Legacy `journal_block_tag_t` (no-csum and CSUM_V2): `t_blocknr` be32@**+0** · **`t_checksum` be16@+4** · **`t_flags` be16@+6** · `t_blocknr_high` be32@+8 (only if 64BIT). Tag size 8 without 64bit, 12 with.

`journal_block_tag3_t` (CSUM_V3, all be32): `t_blocknr`@+0 · **`t_flags`@+4 (4 bytes)** · `t_blocknr_high`@+8 · **`t_checksum`@+12**. **Tag size is always 16.** A 16-byte UUID follows the FIRST tag (the one without SAME_UUID set).

Tag flags: bit0 ESCAPE · bit1 SAME_UUID · bit2 DELETED · **bit3 LAST_TAG**.

After the tags, N data blocks in order — one per non-LAST_TAG entry, each a full FS block of new contents for `(t_blocknr_high << 32) | t_blocknr`. The block after the last data block is either another descriptor (chain continues) or a commit block.

**Commit block** `h_blocktype = 2`: `h_chksum_type` u8@0x0C (1=CRC32, 4=CRC32C) · `h_chksum_size` u8@0x0D · `h_padding[2]`@0x0E · `h_chksum[8]` u32be[]@**0x10** · `h_commit_sec` u64be@0x18 · `h_commit_nsec` u32be@0x20.

**CSUM_V2/V3 commit-block convention** (from `fs/jbd2/commit.c jbd2_commit_block_csum_set`): `h_chksum_type = 0`, `h_chksum_size = 0`, and **`h_chksum[0] = crc32c(j_csum_seed, entire_commit_block)`** computed with `h_chksum[0]` pre-zeroed and covering the WHOLE blocksize. The older `type=4 size=4` payload-over-descriptor+data form is the V1 ASYNC_COMMIT convention and is NOT used when CSUM_V2/V3 is set.

**Revoke block** `h_blocktype = 5`: `r_count` u32be@0x0C (total size incl. header) · `r_blocks[]` u64be@0x10 (u32be if not 64bit). Revokes tell replay NOT to re-apply earlier transactions' writes to specific blocks — used when ext4 frees and reuses a metadata block as data.

**`j_csum_seed = ext2_crc32c(0xFFFFFFFF, journal_sb + 0x30, 16)` — CRC32c of the JOURNAL superblock's `s_uuid[16]`. NOT the ext4 filesystem UUID, NOT `ext2_csum_seed`.**

Per-tag data csum (`jbd2_block_tag_csum_set`): `c = crc32c(j_csum_seed, be32(h_sequence), 4)` then `c = crc32c(c, data_block, blocksize)`. V3 → full 32 bits into `tag3.t_checksum`@+12; V2 → low 16 into `tag.t_checksum`@+4.

Descriptor tail (`jbd2_descriptor_block_csum_set`): reserve the last 4 bytes at `blocksize-4` (`struct jbd2_journal_block_tail = { be32 t_checksum }`), zero it, `c = crc32c(j_csum_seed, whole_descriptor_block, blocksize)`, store BE at `blocksize-4`. Tags must not overrun into the tail.

**Replay** (e2fsprogs `journal_recover()` + Tweedie §3.4): read journal block 0 · validate magic/version/blocksize · if `s_start == 0` the journal is clean, no work · else walk forward from `s_start` reading descriptor → N data blocks → commit; validate the commit checksum; for each tag (skipping blocks revoked in a LATER sequence) write the data block to its FS position · **halt at the FIRST malformed sequence — that is the torn transaction**; everything before stays applied, everything from there is discarded · rewrite the journal SB with `s_start=0`, `s_sequence=N+1`, issue FLUSH-CACHE. Only after that does the FS become mountable read-write.

**Commit**: allocate log space (advancing the head, wrapping circularly within `[s_first, s_maxlen)`) → descriptor block → all data blocks → **barrier** → commit block → **barrier** → in-place checkpoint → journal SB `s_start` advance.

**The three barriers are the load-bearing safety primitives:** (1) descriptor+data → barrier → commit block, so the commit block cannot outrun the data it commits; (2) commit → barrier → checkpoint, so a crash post-commit-pre-checkpoint leaves a replayable entry; (3) checkpoint complete → barrier → SB `s_start` advance, so the clean-journal state doesn't outrun the writes it covers. **Without them an SSD's write reordering leaves the commit block valid over garbage data and replay corrupts the FS.** 1.33.5's FLUSH-CACHE work was the prerequisite that made jbd2 implementable.

**Replay must exist BEFORE AGNOS writes its own journal:** mounting a Linux-written FS with unreplayed transactions and writing fresh data to it would corrupt the FS in a way e2fsck could not recover.

FreeBSD `sys/fs/ext2fs` and NetBSD do NOT support jbd2 — `has_journal` + a non-empty journal mounts read-only. Haiku is read-only with a journal-aware probe but no replay. **Probe-without-replay is a legitimate intermediate step** and is the posture 1.38.0 shipped.

1.38.6 narrow scope: only `put_inode`'s inode-table write was routed through the journal; allocator writes stay direct, so a grow-then-crash can leave e2fsck-fixable orphan blocks. AGNOS's jbd2 uses a **sync-checkpoint model that always resets `log_head = 1` after each commit**, so no log-fill/back-pressure scenario is reachable.

**JBD2 CMOS telemetry** (survives reboots, read by `read-boot-log.cyr`): `0xA0` PROBE_OUTCOME (0=no-journal, 1=clean, 2=dirty, 0xFF=malformed) · `0xA1` REPLAY_ATTEMPT (0/1) · `0xA2` REPLAY_OUTCOME (0=n/a, 1=success, 0xFF=failure) · `0xA3` REPLAY_TX_COUNT (saturating byte) · `0xA4` COMMIT_TX_COUNT. Host dirty-journal stager: `python3 scripts/tool/mk-dirty-journal-img.py /dev/nvme0n1p2 0 1` — the `s_start` field is at offset 28 of the journal-superblock block, big-endian.

**⛔ THE AGNOS JBD2 BUG, found by re-deriving from the live `jbd2.h` header rather than trusting a comment:** the legacy tag read (`ext2.cyr:3956`) and write (`ext2.cyr:4159-4164`) placed **`t_flags`@+4 and `t_checksum`@+6 — SWAPPED** versus the real struct. Self-consistent in QEMU (AGNOS reads AGNOS, csum=0), **but a journal AGNOS leaves dirty is NOT Linux-replayable because Linux reads the flags from the wrong offset and never sees LAST_TAG.** Fixed as a 2-line offset correction on each side, with its own QEMU smoke re-run because it touches the iron-validated no-csum path.

## 6. USB Mass Storage + xHCI recovery

MSC class triple: interface class **0x08** / subclass **0x06** (SCSI transparent) / protocol **0x50** (BOT). `bDeviceClass = 0x00` is the standard MSC shape, so the walker must drop to the Interface Descriptor to match.

GET_MAX_LUN is class-specific: `bmRequestType=0xA1`, `bRequest=0xFE`, wValue=0, wIndex=interface, wLength=1. Many real-vendor sticks **STALL** it; per spec a STALL means single-LUN. AGNOS returns 0 on any control-in failure.

CBW is 31 bytes: `dCBWSignature = 0x43425355` ('USBC' LE) @0 · per-slot tag @4 (echoed in the CSW) · `dCBWDataTransferLength` @8 · `bmCBWFlags` (bit 7 = direction) @12 · `bCBWLUN` low nibble @13 · `bCBWCBLength` 5-bit @14 · CDB from @15. CSW signature is **'USBS' = 0x53425355**.

**xHCI endpoint state machine.** On a Stall PID the endpoint → **Halted**, the xHC stops fetching TRBs, posts a Transfer Event with CC = **STALL_ERROR (6)**, and updates the EP Context's TR Dequeue Pointer to the halting TRB. Ringing the doorbell becomes a no-op until Reset Endpoint. **Reset Endpoint (TRB type 14) is legal ONLY from Halted** and moves Halted → Stopped; software MUST then issue **Set TR Dequeue Pointer (TRB type 16)** giving `dequeue_ptr | DCS`; the endpoint goes Stopped → Running on the next doorbell. **Stop Endpoint is TRB type 15.** EP State = Output EP Context dword 0 bits 0-2 (§6.2.3). `XHCI_CC_CONTEXT_STATE_ERROR = 19`.

```
Reset Endpoint TRB : d0=0 d1=0 d2=0
                     d3 = (slot_id<<24) | (ep_index<<16) | (TSP<<9) | (14<<10) | cycle   # TSP=0 = full state clear
Stop Endpoint TRB  : d3 = (slot_id<<24) | (ep_index<<16) | (15<<10) | cycle
Set TR Dequeue TRB : d0 = (deq_ptr_lo & ~0xF) | DCS       # DCS in bit 0
                     d1 = deq_ptr_hi
                     d2 = stream_id << 16                 # 0 for non-stream EPs
                     d3 = (slot_id<<24) | (ep_index<<16) | (16<<10) | cycle
```
**DCI formula:** bulk-IN at endpoint N → `DCI = 2N+1`; bulk-OUT at N → `DCI = 2N`; control EP0 → DCI 1. AGNOS stores the precomputed DCI at row+40 (in) / row+41 (out).

**Four-source convergence** (Linux deliberately confirmatory only): FreeBSD `xhci.c` `xhci_get_endpoint_state` + `xhci_configure_reset_endpoint` do state-aware dispatch (HALTED → Reset Endpoint, STOPPED → skip, default → Stop Endpoint) · FreeBSD `umass.c` gets ~50 ms implicitly via the state-machine `.interval` between RESET1→RESET2→RESET3 · OpenBSD `umass.c` issues unconditional CLEAR_FEATURE on both endpoints with no device-side halt check · **EDK2 `UsbMassBot.c` stalls an explicit 100 ms** (`USB_BOT_RESET_DEVICE_STALL`) after Bulk-Only Reset, quoting BBB §6.7.3 inline: *"The device shall NAK the host's request until the reset is complete."* Linux `usb_stor_Bulk_reset` does `msleep(100)`. **CONVERGENT MINIMUM = 100 ms**; AGNOS Phase 2.6 had **zero** delay.

**Final Phase-2.7 reset-recovery ordering:** (1) Bulk-Only MS Reset (0x21/0xFF/0/intf/0) → (2) **100 ms stall** → (3-4) CLEAR_FEATURE(ENDPOINT_HALT) ×2 (0x02/0x01/0/ep_addr/0) → (5) drain stale events → (6) Stop Endpoint ×2 → (7) Reset Endpoint ×2 **gated on Halted** → (8) ring rewind → (9) Set TR Dequeue ×2 → (10) clear the sticky. The 100 ms stall is a 50M-iteration busy-wait, calibrated against the existing 5M ≈ 5-10 ms loop at `msc.cyr:369`. Convergent behaviours all three non-Linux sources agree on: device-side reset FIRST before host-controller resync; CLEAR_FEATURE unconditional on both endpoints; Reset Endpoint gated on Halted; TSP=0; Stream ID = 0.

**Two latent `msc.cyr` ring bugs** found while the file was open, neither firing in steady state (64-TRB rings, ~3 TRBs per CBW round-trip = ~21 round-trips per wrap, and Reset Recovery rewinds idx to 0 first): `msc_bulk_enqueue` (`:526-532`) toggles `cycle` on wraparound but never writes it back to `row+cycle_off`, so the second pass reloads a wrong cycle; `msc_alloc_bulk_ring` (`:484-487`) writes the Link TRB with cycle=1 at allocation and never updates it, though xHCI 1.2 §4.9.2 requires the Link TRB's cycle to flip in sync with the producer each crossing.

### The Phase-2.8 eight-bug stack (what made Attempt 87 pass)
1. **PRIMARY ROOT CAUSE — `XHCI_CMD_TIMEOUT_SPINS` = 10M (~25-50 ms), the COMMAND-RING timeout, was being applied to BULK transfers**, abandoning the INQUIRY data phase mid-flight against real Silicon Motion silicon. Linux uses `USB_CTRL_GET_TIMEOUT = 5000 ms`. Fix: a bulk-specific **`XHCI_BULK_TIMEOUT_SPINS = 200M` (~1 s wall)**.
2. **Stale-completion-event misattribution.** `xhci_wait_transfer_event` (`xhci.cyr:762-812`) spins for a Transfer Event whose slot_id matches, returns 0 on timeout, and does NOT flush the event ring. The device later DMAs its late INQUIRY response, the xHC posts a Transfer Event, and the next call picks it up as the new CBW's completion — so the subsequent CSW read grabs the wrong CSW. Linux avoids this implicitly because Stop Endpoint generates a "Stopped" Transfer Event that flushes the EP's in-flight TD. Fix: `xhci_wait_transfer_for_trb(slot_id, expected_trb_phys, expected_len)` for strict matching, plus `xhci_drain_transfer_events(slot_id)`.
3. **Missing SHORT_PACKET residue check** — the direct cause of the repeating CSW signature mismatch. The device's ZLP-then-real-CSW pattern after Reset Recovery left `csw_phys[0..3] = 0`. Fix: read Transfer Event dw2 bits 23:0 (residue) and reject when `residue >= expected`.
4. Entry guard on `msc_bbb_exec` — `msc_scsi_exec(retries)` wrapper runs Reset Recovery BEFORE the first retry when the sticky is already set.
5. The event drain was mis-positioned BEFORE Stop Endpoint, but Stop Endpoint ×2 posts Transfer Events for pinned in-flight TRBs (§4.6.9.1) — the drain must run AFTER.
6. The hand-rolled TUR retry loop in `msc_probe_slot` duplicated the wrapper shape inconsistently; INQUIRY/TUR/RC10/REQUEST SENSE/READ/WRITE all migrated onto the unified wrapper.
7. Stop Endpoint on transfer-event timeout was missing; collapsed into the entry guard.
8. `xhci_cmd_set_tr_dequeue` had `param_hi = 0` hardcoded — harmless while PMM stays below 4 GB but malformed for future high-memory placement; now plumbed with the full 64-bit physical address.

Linux `unusual_devs.h` has ~200 commodity-stick quirk entries; Silicon Motion (0x090C) appears for several PIDs with `US_FL_NO_WP_DETECT`/`US_FL_NEEDS_CAP16`, but **PID 0x1000 (the Attempt-84 stick) has NO quirks entry** — default flow. No quirk-table investment is justified.

**Still true and still deferred:** SCSI MMC optical drives report `block_size 2048`, and GPT/fatfs consumers hardcode `* 512` — an optical iron burn WILL misinterpret the partition table. `msc_register_block_dev` does pass the real `lba_bytes` through. Also unimplemented: READ CAPACITY(16) (SBC-3 §5.11, service action 0x10) — a ≥2 TiB USB HDD returns `last_lba = 0xFFFFFFFF` from RC10 and capacity reads as 4 GiB.

## 7. VirtIO 1.x modern

PCI vendor capability (`cap_vndr = 0x09`, ≥16 bytes): `cap_vndr`@0 · `cap_next`@1 · `cap_len`@2 · **`cfg_type`@3** · `bar`@4 · `id`@5 · `padding[2]`@6 · `offset` LE32@8 · `length` LE32@12. `cfg_type`: 1 COMMON_CFG · 2 NOTIFY_CFG (**followed by an extra LE32 `notify_off_multiplier` at cap+16, making the cap 20 bytes**) · 3 ISR_CFG (ignored in polled mode) · 4 DEVICE_CFG · 5 PCI_CFG · 8 SHARED_MEMORY · 9 VENDOR. Driver rules (§4.1.4.1): ignore unknown cfg_type, ignore unknown bar, accept `cap_len > 16`, use the FIRST instance of each type.

**COMMON_CFG 60-byte block:** `device_feature_select`@0(4,RW) · `device_feature`@4(4,RO) · `driver_feature_select`@8(4,RW) · `driver_feature`@12(4,RW) · `config_msix_vector`@16(2, leave 0xFFFF) · `num_queues`@18(2,RO) · **`device_status`@20(1,RW)** · `config_generation`@21(1,RO) · `queue_select`@22(2) · `queue_size`@24(2) · `queue_msix_vector`@26(2, leave 0xFFFF) · `queue_enable`@28(2) · `queue_notify_off`@30(2,RO) · `queue_desc`@32(8) · `queue_driver`@40(8) · `queue_device`@48(8).

Status bits: ACKNOWLEDGE=1 · DRIVER=2 · DRIVER_OK=4 · **FEATURES_OK=8** · DEVICE_NEEDS_RESET=64 · FAILED=128. Write progression **0 → 1 → 3 → 11 → 15**.

**8-step init:** (1) write 0 to `device_status` and **SPIN until read-back returns 0** (§4.1.4.3.2, mandatory); (2) ACKNOWLEDGE; (3) DRIVER; (4) read 64-bit offered features via two select reads; (5) set FEATURES_OK — **the driver MUST NOT accept new bits after this**; (6) **RE-READ `device_status`; if FEATURES_OK is clear the device rejected the subset → set FAILED and abort with NO RETRY** (writing a "renegotiate with reduced bits" loop is a spec violation); (7) per-VQ setup; (8) DRIVER_OK.

Feature bits: `VIRTIO_F_VERSION_1` = **bit 32** (MUST accept). Deliberately NOT accepted: ACCESS_PLATFORM(33, IOMMU) · RING_PACKED(34) · NOTIFICATION_DATA(38) · RING_EVENT_IDX(29) · INDIRECT_DESC(28) · IN_ORDER(35) · ORDER_PLATFORM(36) · NOTIF_CONFIG_DATA(39) · RING_RESET(40) · SR_IOV(37). Accepted if offered: `VIRTIO_BLK_F_RO`(5). `VIRTIO_BLK_F_FLUSH` = bit 9 — per §5.2.5.1, if the driver does not ack FLUSH the device commits writes implicitly (writethrough-equivalent) and correctness is preserved.

**Split-ring regions (§2.7.1):** descriptor table 16-B aligned, `16 × queue_size` · available ring (Driver Area) 2-B aligned, `6 + 2 × queue_size` · used ring (Device Area) 4-B aligned, `6 + 8 × queue_size`. At queue_size = 256 (QEMU default): desc 4 KB, avail 518 B, used 2054 B. **Modern split rings have NO inter-region padding requirement** (the legacy 4 KB-aligned-used-ring rule is gone, §2.7.2) and addresses are written as **64-bit BYTE-physical values with NO PFN shift** (contrast the 0.9.5 `QUEUE_PFN = addr >> 12`), low half first then high half.

Notify address (§4.1.4.4): `notify_bar_base + NOTIFY_CFG_cap.offset + (queue_notify_off × notify_off_multiplier)`. The multiplier MUST be an even power of 2 or zero (zero = all VQs share one doorbell); QEMU typically uses 4. Without `NOTIFICATION_DATA` the doorbell write is a **16-bit value equal to the queue index**.

`virtio_blk_req` (§5.2.6): `le32 type` (0=IN/read, 1=OUT/write, 4=FLUSH, 8=GET_ID) · `le32 reserved` (was ioprio in legacy) · `le64 sector` (512-B offset; 0 for FLUSH) · `u8 data[]` · `u8 status` (0=OK, 1=IOERR, 2=UNSUPP). Read/write is a 3-descriptor chain (header device-readable + F_NEXT; data with F_WRITE set for IN, clear for OUT, + F_NEXT; status F_WRITE terminal). **FLUSH is a 2-descriptor chain — header + status, no data buffer.** §2.7.4.2 requires all device-readable descriptors precede device-writable ones.

**The three cross-implementation pitfalls:** (1) a **wmb** between the avail-ring slot write and the `avail->idx` increment, and a symmetric **rmb** between the `used->idx` read and the used-ring entry read — flagged explicitly by Linux `virtio_ring.c:1230`, FreeBSD `virtqueue.c:979`, OpenBSD `virtio_membar_producer`; (2) **`offset+length` overflow validation on the BAR submap** — Linux `virtio_pci_modern_dev.c:57-62` errors with `"map wrap-around %u+%u"`; without it a buggy or malicious device crashes the kernel; (3) **a cleared FEATURES_OK readback means reset, not retry.**

AGNOS emits mfence as inline asm `asm { 0x0F; 0xAE; 0xF0; }`; a future aarch64 port needs `dmb ish`. Transitional device ID **0x1001** exposes BOTH the legacy I/O BAR0 and the modern capability list — decide by cap-list presence test, not device ID. Modern block ID **0x1042**, vendor 0x1AF4. Port-reference order: OpenBSD `virtio.c` for state-machine shape (polled path explicit), FreeBSD `virtio_pci_modern.c` for cap-walk + VQ setup, Linux `virtio_ring.c` for barrier discipline. In polled mode no ISR-byte read is needed — OpenBSD's `virtio_pci_poll_intr` explicitly bypasses it.

## 8. RAM-disk

Convergent split: **"fancy" kernels** (Linux `brd`, FreeBSD `md` MD_MALLOC, Haiku) use a sparse radix-tree/xarray of 4 KB pages lazily allocated with zero-fill on read-miss; **"small" kernels** (OpenBSD `rd.c`, NetBSD `MD_KMEM_ALLOCATED`) use a single contiguous allocation sized at config time. **For a sovereign kernel with only `pmm_alloc()`, the small-kernel pattern is the correct port.**

AGNOS: preallocate at init, **512-byte sectors** (universal across all five references; only Haiku deviates upward to 4 KB), compile-time `RAMDISK_SIZE_PAGES = 64` (256 KB) default, hard max 128 (build error above). Physical addresses in `ramdisk_pages[N]` indexed by `sector >> 3` (8 sectors per 4 KB page), `offset = (sector & 7) * 512` — **O(1) lookup, no radix tree**. All five references use a bare memcpy for the inner loop and nobody adds caching above it — the RAM-disk IS the cache.

**archaemenid sizing budget: ~354 free pages post-boot (~1.4 MB).**

| Size | Pages | % of free budget | Verdict |
|---|---|---|---|
| 64 KB | 16 | 4.5% | sentinel smokes only |
| **256 KB** | **64** | **18%** | **the default** (matches OpenBSD `MINIROOTSIZE`) |
| 512 KB | 128 | 36% | recommended max |
| 1 MB+ | 256+ | 72%+ | **suffocates the kernel** |

AGNOS pmm has no free path, so on partial alloc failure the code leaves `ramdisk_npages = 0`, skips registration, and logs `ramdisk: pmm exhausted after N pages — disabled` WITHOUT freeing already-allocated pages — matching existing AGNOS convention. `blk_register_ramdisk` takes the slot only when `blk_active == BLK_NONE`, so it never overrides a real backend or modern virtio-blk.

## 9. FAT

**BPB** (LE): `BytsPerSec`@11(2) · `SecPerClus`@13(1) · `RsvdSecCnt`@14(2) · `NumFATs`@16(1) · `RootEntCnt`@17(2) · `TotSec16`@19(2) · `Media`@21(1) · `FATSz16`@22(2) · `HiddSec`@28(4) · `TotSec32`@32(4).
**FAT32 EBPB**: `FATSz32`@36(4) · `ExtFlags`@40(2, active-FAT/mirroring) · `FSVer`@42(2) · `RootClus`@44(4) · `FSInfo`@48(2) · `BkBootSec`@50(2) · `BS_FilSysType`@82(8). FAT12/16 EBPB has `BS_FilSysType`@54.

```
FATSz        = FATSz16 != 0 ? FATSz16 : FATSz32
TotSec       = TotSec16 != 0 ? TotSec16 : TotSec32
RootDirSecs  = ((RootEntCnt*32) + (BytsPerSec-1)) / BytsPerSec      # 0 on FAT32
FirstDataSec = RsvdSecCnt + NumFATs*FATSz + RootDirSecs
DataSec      = TotSec - FirstDataSec
CountOfClus  = DataSec / SecPerClus
```
**⛔ FAT type is determined ONLY by `CountOfClus` — the Microsoft spec is emphatic that no other field decides it:** `< 4085` → FAT12, `< 65525` → FAT16, else FAT32. It must be computed, never guessed from `RootEntCnt`.

**Entry widths:** FAT12 = 12 bits packed (1.5 bytes, odd/even nibble juggling) · FAT16 = 2 bytes · FAT32 = 4 bytes with only the **low 28 bits** used (mask on read, preserve the top 4 on write). Byte offset of entry N: FAT16 `FATStart*secsz + N*2` · FAT32 `+ N*4` · FAT12 `+ N + (N/2)`. **EOC** ≥ 0xFF8 / ≥ 0xFFF8 / ≥ 0x0FFFFFF8; **free** = 0; **bad** = 0xFF7 / 0xFFF7 / 0x0FFFFFF7. Clusters number from **2** (0 and 1 reserved). `NumFATs` copies (usually 2): reads use FAT #0, **writes must update all copies** unless `ExtFlags` mirroring is disabled (FAT32 only).

**8.3 dirent (32 B):** name@0(11, space-padded; `0xE5` = deleted, `0x00` = end-of-dir, `0x05` = escaped real-0xE5 kanji) · `Attr`@11 (0x01 RO, 0x02 HID, 0x04 SYS, 0x08 VOL, 0x10 DIR, 0x20 ARC, **0x0F = LFN**) · `NTRes`@12 · time/date@13-25 · `FstClusHI`@20(2, FAT32) · `FstClusLO`@26(2) · `FileSize`@28(4).

**LFN** (`Attr == 0x0F`, stored BEFORE the 8.3 entry in reverse order): `Ord`@0 (bit 0x40 = last/highest) · UTF-16 across @1-10 (5 chars) + @14-25 (6) + @28-31 (2) = **13 chars/entry** · `Chksum`@13 of the 8.3 name:
```
for c in the 11 name bytes:  sum = (((sum & 1) << 7) | (sum >> 1)) + c    # 8-bit wrap
```
A writer must also generate a unique 8.3 alias with `NAME~1.EXT` tail-numbering.

**FAT32 FSInfo** (located by `FSInfo`@48): `LeadSig`@0 = **0x41615252** · `StrucSig`@484 = **0x61417272** · `Free_Count`@488(4) · `Nxt_Free`@492(4) · `TrailSig`@508 = **0xAA550000**. Both counts are HINTS; `0xFFFFFFFF` = unknown — maintain on write, never trust blindly.

**Four driver gaps found by reading the 249-line `fatfs.cyr`, not its comments:**
1. `fatfs_init()` was wired **only inside the VirtIO-blk branch** (`main.cyr:306-315`), so on real iron (NVMe/AHCI/USB-MS, no virtio-blk) **it never ran**.
2. Whole-disk, **absolute LBA-0 only** — used `blk_active` with no partition base. On a GPT disk it reads the protective MBR at LBA 0, sees 0x55AA but `BytsPerSec`@11 = 0, and bails.
3. **`fatfs_fat_buf[64]` was DECLARED BUT NEVER USED — there was no FAT-chain traversal at all.** `fatfs_open`/`fatfs_read` read only the FIRST cluster and `fatfs_open` capped the memfile at 512 bytes.
4. **FAT16 layout math only.** `FATSz16`@22 was the only FAT-size field read and the region math assumed the fixed root-directory region — FAT32 (the ESP and most USB sticks) mis-parsed entirely.

FS-write safety guard (1.34.6): AGNOS **refuses FAT/exFAT writes on ESP-type GPT partitions** to protect the boot ESP; `FAT_ALLOW_ESP_WRITE` is the compile override for QEMU test images.

## 10. exFAT

**Main Boot Sector** (LE): `JumpBoot`@0(3) = `EB 76 90` · **`FileSystemName`@3(8) = `"EXFAT   "`** (5 chars + 3 spaces, the probe signature) · **`MustBeZero`@11(53)** · `PartitionOffset`@64(8) · `VolumeLength`@72(8) · **`FatOffset`@80(4)** · **`FatLength`@84(4)** · **`ClusterHeapOffset`@88(4)** · **`ClusterCount`@92(4)** · **`FirstClusterOfRootDirectory`@96(4)** · `VolumeSerialNumber`@100(4) · `FileSystemRevision`@104(2) = 0x0100 · `VolumeFlags`@106(2, bit1 = VolumeDirty) · **`BytesPerSectorShift`@108(1, log2; 9 = 512)** · **`SectorsPerClusterShift`@109(1, log2)** · `NumberOfFats`@110(1; always 1 except TexFAT) · `DriveSelect`@111(1) · `PercentInUse`@112(1) · `BootCode`@120(390) · `BootSignature`@510(2) = **0xAA55**.

`MustBeZero`@11(53) is exactly where a FAT BPB would be — **which is why fatfs self-excludes exFAT**: fatfs reads `BytsPerSec`@11, gets 0, sees `!= 512`, rejects. The two drivers coexist safely.

**Boot region = 12 sectors**: Main Boot Sector(0) · Extended Boot(1-8) · OEM Params(9) · Reserved(10) · Boot Checksum(11); then a full **Backup Boot Region at sectors 12-23**.

```
bytes_per_sector    = 1 << BytesPerSectorShift
sectors_per_cluster = 1 << SectorsPerClusterShift
cluster→sector(c)   = ClusterHeapOffset + (c - 2) * sectors_per_cluster    # clusters from 2
```
**FAT** at `FatOffset` for `FatLength` sectors, **32-bit entries**: EOC = 0xFFFFFFFF, bad = 0xFFFFFFF7, free = 0. **Used ONLY for fragmented files.**

**Allocation Bitmap** — a system file located by walking the root directory for a **type-0x81** entry (gives FirstCluster + DataLength): 1 bit/cluster, LSB-first, byte *b* bit *i* = cluster `2 + b*8 + i`, **SET = allocated**. This replaces the FAT free-scan as the allocator's free map.

**Up-case Table** — root **type-0x82** entry (FirstCluster + DataLength + TableChecksum). For ASCII names the standard table's upcase is identical to plain ASCII `a-z → A-Z`, so an ASCII-limited reader/writer can use ASCII-upcase for the NameHash and skip loading the table — **but the assumption must be documented and the real table loaded when non-ASCII names are supported.**

**Typed 32-byte dir entries.** `EntryType`@0 with high bit 0x80 = InUse; `0x00` = end-of-directory; a type with InUse cleared (e.g. 0x05 from 0x85) = deleted.

| Type | Fields |
|---|---|
| **0x81** Allocation Bitmap | `[1]`BitmapFlags · `[20:24]`FirstCluster · `[24:32]`DataLength |
| **0x82** Up-case Table | `[4:8]`TableChecksum · `[20:24]`FirstCluster · `[24:32]`DataLength |
| **0x83** Volume Label | `[1]`CharCount · `[2:24]`UTF-16 |
| **0x85** File (primary) | `[1]`**SecondaryCount** · `[2:4]`**SetChecksum** · `[4:6]`FileAttributes · `[8:]`timestamps |
| **0xC0** Stream Extension | `[1]`GeneralSecondaryFlags (**bit0** AllocationPossible, **bit1 NoFatChain**) · `[3]`NameLength (chars) · `[4:6]`**NameHash** · `[8:16]`ValidDataLength · `[20:24]`FirstCluster · `[24:32]`DataLength |
| **0xC1** File Name | `[2:32]` = 15 UTF-16 chars |

**A file is a SET**: one 0x85 + one 0xC0 + `ceil(NameLength/15)` 0xC1, contiguous, `SecondaryCount = 1 + ceil(NameLength/15)`.

**NoFatChain (0xC0 bit1):** when SET the clusters are contiguous — `FirstCluster .. FirstCluster + ceil(DataLength/clusterbytes) - 1` — and the FAT is NOT consulted; when clear, follow the FAT chain. `mkfs.exfat` writes small files contiguous with NoFatChain=1; AGNOS write always allocates contiguous and sets NoFatChain=1.

**Three rotate-add checksums:**
```
SetChecksum (16-bit) — over all 32*(SecondaryCount+1) bytes of the set, SKIPPING byte indices 2 and 3:
    chk = ((chk << 15) | (chk >> 1)) & 0xFFFF + byte[i]

NameHash (16-bit) — over the up-cased UTF-16 name, low byte then high byte per unit:
    hash = ((hash << 15) | (hash >> 1)) & 0xFFFF + byte

Boot checksum (32-bit) — over sectors 0..10, SKIPPING byte offsets 106, 107 and 112:
    chk = ((chk << 31) | (chk >> 1)) & 0xFFFFFFFF + byte[i]
```
The checksum sector is that 4-byte value repeated to fill sector 11. Reading does not require verifying it; AGNOS write never touches the boot region so it stays valid. **A writer MUST compute NameHash correctly or `fsck.exfat` flags the set**; a reader uses it to reject non-matching entries before a full name compare.

exFAT shares almost no on-disk structure with FAT12/16/32 — no BPB-shaped geometry, no 8.3/LFN, a bitmap instead of a FAT free-scan, typed dir-entry sets instead of one 32-byte record per file — so it lands as a separate `kernel/core/exfat.cyr` with its own mount/probe, **never a mode flag in fatfs**. exFAT probes Microsoft-Basic-Data GPT partitions; ext2 probes Linux-FS GUID partitions.

**Write oracles:** FAT = `fsck.fat -n` (dosfstools) + `mtools` (`mdir`/`mtype`/`mcopy`) for host persistence. exFAT = `exfatprogs` (`mkfs.exfat` seeder, `fsck.exfat` oracle), with Linux `mount -t exfat` as an alternate seed/verify path.

## 11. The VFS lift (1.39.x)

Pre-lift state (agnos 1.39.0, mapped 2026-05-28): `vfs.cyr` **258** LOC, `ext2.cyr` **5,212**, `fatfs.cyr` **1,560**, `exfat.cyr` **1,231**, `shell.cyr` **1,059**.

**`vfs.cyr` was an fd-TYPE dispatcher, not a filesystem abstraction.** `vfs_read`/`vfs_write` switched on a `VfsType` tag (`VFS_DEVICE` / `VFS_MEMFILE` / `VFS_PIPE` / `VFS_EXT2_FILE`); only `VFS_EXT2_FILE` tied to a real on-disk FS. **FAT files were slurped into a ≤4 KiB buffer and wrapped as `VFS_MEMFILE`** — read-once snapshots, not live files, with no `VFS_FAT_FILE` write arm at all.

Mount model was independent globals with no table (`ext2_active`/`ext2_backend`/`ext2_partition_first_lba`, `fatfs_active`/`fat_backend`/`fat_partition_first_lba`, `exfat_active`); the shell simply always tried ext2 first. There was **no notion of "the filesystem that owns this path."**

**Pre-lift shell guards, all `if (ext2_active == 0)`** (`shell.cyr` lines): `ls` 366 · `cat` 319 · `cd`/`pwd` 92 · `touch` 481 · `rm` 493 · `mkdir` 504 · `rmdir` 515 · `mv` 529 · `echo>` 670 · `sync` 661. **FAT and exFAT were unreachable from the shell — not even `cat`.**

**Pre-lift backend ops** — `ext2.cyr`: `ext2_path_lookup` 2717 · `ext2_open` 2806 · `ext2_read_at` 1844 · `ext2_write_at` 2916 · `ext2_create` 2247 · `ext2_unlink` 2268 · `ext2_mkdir` 2346 · `ext2_rmdir` 2389 · `ext2_rename` 2500 · `ext2_truncate_zero` 2995. `fatfs.cyr`: `fatfs_open` 448 · `fatfs_read` 472 · `fatfs_create` 679 · `fatfs_write_file` 697 · `fatfs_delete` 790 · `fatfs_truncate` 842. `exfat.cyr`: `exfat_read` 253 · `exfat_open` 526 · `exfat_create` 827 · `exfat_write_file` 919 · `exfat_delete` 1025 · `exfat_truncate_zero` 1057.

**The shape mismatch:** ext2 is inode-handle based (`(dir_ino, name) → ino`); FAT/exFAT are name/cluster based (most ops take a flat filename). Bridged by an **opaque handle packing `(fs_id, primary_id, pos, size, parent_id)`** where `primary_id` is an ext2 inode number OR a FAT/exFAT first-cluster, plus a generic `(parent_handle, name)` create/unlink contract.

**Design decision: tag-dispatch by an `FsId` enum if-chain, NOT function-pointer vtables** — `vfs.cyr` already dispatches by enum, AGNOS idiom prefers explicit enum dispatch, and an indirect-call vtable in a freestanding kernel is more failure surface than a switch.

**Four VFS prior-art lessons:** Kleiman's *Vnodes* (USENIX 1986) gives the canonical **two-object split** — a mount (a mounted FS instance with `vfsops`) and a vnode (a file within it with `vnodeops`), separating FS-independent handle from FS-dependent private data. 4.4BSD/FreeBSD `VOP_*` teaches that **path resolution belongs in the generic layer and each FS resolves ONE component within ONE directory**. Linux VFS teaches **separating open-file ops (read/write/seek) from directory/namespace ops (create/unlink/mkdir/rename)** because they have different lifetimes. Plan 9's 9P shows **a single narrow op set can cover every FS — resist per-FS special-case verbs**. xv6 confirms the minimum viable set: `namei`, `dirlookup`, `ialloc`/`iupdate`, `writei`/`readi`, `dirlink`.

**CONFIRMED FINDING (2026-05-28): FAT and exFAT had open/read/write/create/delete/truncate but NO mkdir, NO rmdir and no rename.** This forced the bite split — `rm` shipped at 1.39.4, FAT dir-create at 1.39.5, exFAT at 1.39.6, rename at 1.39.7.

**Neither FAT nor exFAT has atomic rename**; both AGNOS implementations are content-preserving with no copy — `fatfs_rename` is an in-place dirent rewrite, `exfat_rename` re-emits the dir-set at the same clusters and soft-deletes the old one. `mv` is bounded to SAME-PARENT; cross-directory move is a follow-on and both backends reject differing parents.

1.39.8 hardening: seven duplicated non-ESP-preference chains folded behind one `vfs_secondary_select()`; `vfs_sec_name_ok` (1..255) added at the generic seam to bound `fatfs_build_83`'s unbounded dot-scan and backstop the exFAT create/mkdir entries that carried no namelen guard; `exfat_set_buf[80]` = 640 B verified ≥ the 608 B maximum dir-set size; `exfat_name_buf` is 256 B with `<255` guards. 1.39.9 added subdirectory paths via `fatfs_resolve_parent` + `fatfs_find_in_dir`/`fatfs_find_free_slot_in_dir` (sentinel `dir_clus==0` = root, delegating to the existing root finders so bare names stay byte-identical; `..` now points at the real parent) and the exFAT mirror via `exfat_resolve_parent` + `_in(start_clus, …)` wrappers. 1.40.13 added **mount-namespace routing** so FAT shell verbs are reachable while ext2 owns `/`.

Build sizes: 1.39.1 993,088 · 1.39.2 994,824 · 1.39.3 997,560 · 1.39.4 998,312 · 1.39.5 1,002,800 · 1.39.6 1,005,184 · 1.39.7 1,008,816 · 1.39.8 → 1,007,696 · 1.39.9 → 1,014,528 B. `check.sh` 11/11 and `test.sh` 4/4 throughout.

## 12. exec-from-disk

`elf_load(elf_addr, elf_size)` at `elf.cyr:5` (~120 LOC) is a complete hardened static ELF64 loader from a memory buffer. **Hardening bounds:** validates ELF magic and class=2 · requires entry ≥ **0x200000** · bounds-checks the program-header table within `elf_size` · requires `phnum <= 64` and `phentsize >= 56` · per PT_LOAD validates `p_offset`/`p_filesz`/`p_memsz` within the file, `p_memsz >= p_filesz`, no overflow, `p_vaddr >= 0x200000`, segment ≤ **0x2000000 (32 MB)** · creates a per-process address space, maps 2 MB pages, memcpys each segment, zeros BSS, allocates a user stack with a guard gap, returns a pid. Exposed as **syscall #3 `spawn`** (`syscall.cyr:108`); **waitpid is #4**.

**The 4 KB `VFS_MEMFILE` cap was the concrete blocker:** `fatfs_open`/`exfat_open`/`initrd_open` all wrapped files as `VFS_MEMFILE` capped at 4096 bytes, while a real static binary is hundreds of KB to a few MB. `sh_exec` is at `shell.cyr:780`; the unrecognized-command fallthrough (`unknown: `) at `shell.cyr:1080` is the seam where a typed program name becomes a load+spawn.

**⛔ THE DEAD-KMALLOC FINDING (1.40.1):** both `kmalloc` AND `pmm_alloc` cap at a **single 4 KB page** — `heap.cyr`'s slab classes top out at 4096 and `pmm_alloc` returns one `i*0x1000` page. **AGNOS has no large-contiguous allocator, so a whole-ELF buffer cannot be allocated.** This forced the design reopening into (a) a streaming xv6-`loadseg`-style loader, (b) a fixed reserved load window, (c) a new `pmm_alloc_contiguous(n)` — and **(a) was chosen**.

**⛔ ABANDONED APPROACH (1.40.2): switching CR3 into a half-built address space HUNG.** The working form streams each PT_LOAD segment's bytes **directly into its physical pages via the kernel identity map with no CR3 switch at all.** Parsed `entry=0x400078` in the smoke. Clean for ext2 because `ext2_read_at` takes an offset; **FAT and exFAT have NO offset-read** (`fatfs_read`/`exfat_read` read from chain start), so FAT/exFAT exec would need cluster-skipping — deliberately deferred since the agnos-fs root is ext2.

**1.40.3 ring-3 bring-up cost TEN first-run bugs. The core blocker: the SYSCALL stub's `mov cr3, r10` was mis-encoded with REX.R (byte `0x44` → cr11 → #UD) instead of REX.B (`0x41`).** The other nine: LSTAR programmed via NX-stack bytecode · EFER.SCE not actually in effect · a KPTI dual-CR3 mismatch (collapsed to one full per-process CR3) · the syscall kernel-stack VA colliding with the user stack · SMAP blocking the user-buffer copy (needed STAC/CLAC) · an APIC read before the CR3 switch · timer-in-ring-3 with IF masked · a 2 MB-versus-4 KB page-allocation mismatch · fd 1/2 not wired to the console.

1.40.4 bounds: `run` refuses non-ELF with ENOEXEC and files over 16 MB with E2BIG. 1.40.5 fixed the ~17% exec flake by reserving the SYSCALL kernel stack immediately after `heap_init` so it lands at phys 0x200000 below user VAs, and implemented clean `exec_and_wait` return via a full setjmp/longjmp of callee-saved registers plus the caller frame. 1.40.6 multi-run: `kernel_resume` restores the boot CR3 on program exit (the per-process CR3 did not map the NVMe BAR, so the next run's ext2 read faulted); `sh_cmd_run` sets `proc_current = pid` for per-run exit codes. 1.40.7 argv: `elf_load_from_file` builds the SysV init stack (`rsp` → argc, argv[], NULL, envp NULL, auxv AT_NULL, strings higher, 16-byte aligned) and `sh_cmd_run` splits the path token from args; **envp and auxv CONTENTS remain deferred** (slots zeroed / AT_NULL).

Build sizes: 1.40.1 1,014,528 → 1,024,256 · 1.40.2 → 1,033,296 · 1.40.3 1,033,304 · 1.40.4 1,033,448 · 1.40.5 1,033,512 · 1.40.6 1,033,528 · 1.40.7 1,034,704 B.

**⛔ KNOWN LIMIT, NOT A REGRESSION: only TWO real execs per boot succeed.** Each exec leaks its 2 MB pages (no process teardown yet), so a THIRD `run` fails at load with `run: not an executable` (2 MB-page pool exhausted). Page reclaim on exit is the top exec follow-on. **On iron, expect prog2 and argv to both run; do NOT read a third-program failure as a regression.**

**⛔ THE LATENT ALIASING HAZARD, which bit twice.** The pre-existing ELF-loader/stack idiom calls `pmm_alloc()` for ONE 4 KB page, then `proc_map_page` maps the ENCLOSING 2 MB region as a huge page — leaving the other **511 pages marked free in the PMM and eligible to be handed out again, aliasing the same physical 2 MB.** ELF and stack got away with it because their allocation is sequential and boot-time. It **bit again at 1.44.4 in `spawn_user_proc`** (`pmm_alloc` 4 KB → the 4 KB-backed code page aliased to the 2 MB base → zeros → **#PF with CR2=0**), cracked with `qemu -d int` and fixed by switching to `pmm_alloc_2mb`. This is precisely why mmap required a real 2 MB-contiguous allocator.

**mmap arena.** `mmap` = syscall 27, `munmap` = 28 (slot 26 was already `write_boot_checkpoint(byte)`). AGNOS user memory is **2 MB huge pages ONLY** — there is no 4 KB PT level for user mappings; `proc_map_page` writes a PD entry as `phys | 0x87`. **The smallest mmap is one 2 MB huge page, so `mmap(4096)` returns a 2 MB region — inherent to the VMM, not a v1 shortcut.** Low arena: cursor `mmap_next_vaddr` from **0x10000000 (256 MB)**, +2 MB per page, ceiling **0x40000000 (1 GB)** — PD slots 128..511, ~768 MB usable (code sits at ~2-34 MB; per-pid stacks at `0x800000 + pid*0x400000`). High arena (1.50.2+): `USER_HIMMAP_BASE = 0x2000000000` (128 GB), arena [128 GB, 512 GB) via per-process PDPT[128..511]; **PDPT[128..511] being kernel-zero is load-bearing** — a present entry there is unambiguously a per-process arena PD, so teardown can free it without touching a shared kernel PD. `pmm_alloc_2mb` scans for 512 contiguous free 4 KB pages aligned to a 2 MB boundary. `sys_munmap` must `invlpg` the vaddr after clearing the PD entry — otherwise the live process keeps a stale TLB entry into now-freed physical memory (a use-after-free). Validated at 1.50.2: 1.026 GB contiguous (513 × 2 MB) spanning PDPT[128] and [129], free-count drops by 513, teardown restores it fully.

## 13. Cyrius scratch-buffer sizing

Module-global `var X[N]` = **N × u64 (8N bytes)**; function-local `var X[N]` = **N bytes**. A 4096-byte FS block is `var buf[512]` at module scope. **Critically, the kernel main body runs as a PARSE_PROG function, so `var X[N]` written there is FUNCTION-LOCAL (N bytes)** — a large fixed buffer must live at file top level (like `vfs_table`).

ext2 scratch budget: the read path owns module-scope `ext2_block_buf` (one FS block) + `ext2_indirect_buf_l1/l2/l3`; the write path adds `ext2_bitmap_buf` (one block — a block or inode bitmap is at most one block for ≤ 32768 blocks/group at 4 K) and `ext2_dir_scratch` (one block for dirent splice). All reused, never re-allocated per call.

## 14. Build flags, smokes, tooling, flashing

**Build flags** (all in `agnos/docs/development/build.md`): `KTEST` · `XHCI_VERBOSE` · `AHCI_RW_DEMO` · `MSC_RW_DEMO` · `RAMDISK_ENABLE` · `RAMDISK_SIZE_PAGES` · `EXT2_VERBOSE` · `EXT2_WRITE_SELFTEST` · `EXT2_EXTENT_WRITE_SELFTEST` · `EXT2_JBD2_WRITE` · `JBD2_LOGDUMP` · `JBD2_TX_SELFTEST` · `JBD2_WP_SELFTEST` · `JBD2_INT_SELFTEST` · `JBD2_CRASH_SELFTEST` · `JBD2_NO_REPLAY` · `FATFS_WRITE_SELFTEST` · `EXFAT_SELFTEST` · `EXFAT_WRITE_SELFTEST` · `FAT_ALLOW_ESP_WRITE` · `MMAP_SELFTEST` · `MMAP_HIMEM_SELFTEST` · `MMAP_HIMEM_E2E_SELFTEST` · `EXEC_SELFTEST` · `RING3_SELFTEST`.

**Smokes/tooling:** `ext2-smoke.sh` · `ext2-write-smoke.sh` · `ext2-uninit-smoke.sh` · `ext-extent-smoke.sh` · `jbd2-refusal-smoke.sh` · `jbd2-logdump-smoke.sh` · `jbd2-replay-smoke.sh` (5 gates) · `jbd2-tx-smoke.sh` · `jbd2-writepath-smoke.sh` (7 gates) · `jbd2-integration-smoke.sh` · `jbd2-crash-smoke.sh` (4/4) · `fat-smoke` · `fat-write` (31 gates at 1.39.5) · `exfat-smoke` · `exfat-write` · `exec-smoke.sh` · `mmap-smoke.sh` · `ring3-smoke` · `scripts/sweep.sh` (7/7) · `scripts/burn/burn-prep.sh` (runs the full sweep, **ABORTS if red**, then builds the iron EXEC selftest kernel) · `scripts/tool/mk-dirty-journal-img.py` · `agnosticos/scripts/iron-jbd2-prep.sh` · `iron-jbd2-validate.sh` · `agnos/scripts/build-ext2-test-image.sh` · `build-ext2-write-image.sh`.

**⛔ FLASHING RULE: `install-usb.sh --update` is ESP-only, so the agnos-fs partition survives across kernel burns — BUT `install-media.sh --update-all` is REQUIRED when the oracle is a userland tool, because an ESP-only refresh pairs a new kernel with a stale tool and fails SILENTLY.**

**CMOS checkpoint maps** (0x50-0x7F is virgin scratch on archaemenid; read via `agnosticos/scripts/build/read-boot-log` — `/dev/nvram` does not work on this box). AHCI: `0x4B` HBA probe · `0x4C` port enumeration · `0x4D` HBA reset (NOT in the default boot path — never appears) · `0x4E` per-port init · `0x4F` first successful IDENTIFY · `0x50` block-layer registration · `0x51` GPT CRC validation. ext2: `0x52` init entry · `0x53` SB magic OK · `0x54` BGDT read OK · `0x55` path-lookup ready · `0x56` multi-backend probe entry · `0x57` partition-aware probe entry · `0x58` mount success. USB-MS: `0x52` Phase 1 class-triple + bulk EP enum · `0x53` Configure Endpoint · `0x54` TUR pass · `0x55` INQUIRY decoded · `0x56` READ CAPACITY decoded · `0x57` registered as `blk_active=BLK_USB_MS` (**only fires when there is no NVMe/AHCI** — on archaemenid the correct outcome is that 0x57 is NOT set).

## 15. Iron results — Attempts 80-91 and the 13xx/14xx burns

archaemenid hardware: **NVMe** Crucial P3 2 TB CT2000P3SSD8, serial 2342E8xxxxxx, fw `'P9CR30A '`, 3907029168 LBAs × 512 B (1907729 MB), controller @ 4241489920, NVMe version 1.4.0 (MQES=65535 DSTRD=0 TO=255×500 ms CSS_NVM=1 MPSMIN=0 MPSMAX=0; VID=49321 SSVID=49321 NN=1 MDTS=6). **SATA** WD Blue SA510 2.5" 2 TB, serial 24313QDxxxxx, fw `'5304 00WD'`, LBA48 = 3907029168 sectors, controller @ 4240441344, AHCI version 1.769 (NP=1 NCS=32 ISS=3 SAM=1 SSS=0 SNCQ=1 S64A=1, GHC=2147483648, PI=1, port 0 DET=3 SPD=3 SIG=257, CL @ 12632064, FIS @ 12636160). **USB-MS** Silicon Motion VID=0x090C PID=0x1000, last_lba = 252051455, 512-B blocks, 123072 MiB; INQUIRY vendor `'General'` product `'USB Flash Disk'` rev `'1100'` type=block. Host toolchain **e2fsprogs 1.47.4 (6-Mar-2025)** — its defaults are why `metadata_csum` and `64bit` appear unbidden on a plain `mkfs.ext4`, and why the journal it creates is CSUM_V3.

| Burn | Date | Verdict | The one measured thing that proved it |
|---|---|---|---|
| **80** | 2026-05-20 | **PASS** | NVMe iron debut — Crucial P3 2 TB enumerated end-to-end and the kernel walked to shell, **first try**. Contrast with xHCI's 5-week / 19-attempt / 9-letter path: the structural argument for port-from-multi-source-then-redesign. |
| **81** | 2026-05-20 | **PASS-WITH-CAVEAT** | AHCI/SATA debut: WD Blue enumerated, LBA-5 sentinel write+read round-trip passed on real silicon; a follow-up IDENTIFY in the registration path **timed out (PxCI stuck)** so `ahci_register_block_dev` returned early and AHCI was NOT registered as secondary. Boot continued clean to shell v1.31.1. ~1,100 LOC of `ahci.cyr`; PHY handshake, controller bring-up, IDENTIFY decode and full bidirectional DMA all worked first-iron-try. |
| **82** | 2026-05-20 | **PASS** | AHCI carry-forward + agnos's first burn on cyrius **6.0.1** (pin graduated 5.11.64 → 6.0.1 at commit c70541c). `AHCI_RW_DEMO` defaulted OFF so the LBA-5 line was absent. Heap delta vs 81: base 6,025,184 → 13,578,208, free pages 3545 → 3543 — expected, because registration now allocates its second IDENTIFY buffer instead of leaking via the timeout bail. First end-to-end iron validation of "NVMe primary, AHCI secondary." |
| **83** | 2026-05-21 | **PARTIAL** | USB-MS debut. `msc: slot 2 BBB intf=0 bulk-IN=130 bulk-OUT=1 MPS 512/512 MaxLUN=0`; port 3, HS, slot=2, VID=2358 (0x0936) PID=5096 (0x13E8). TUR reported not-ready. ⚠ **the print was misleading generic else-branch prose — NO CSW was ever decoded**; the real trace was `xhci: transfer event timeout` → `msc: CSW transfer timeout` (`msc.cyr:660`) → sticky `transport_failed` at row+69. The TUR-pass gate (`msc.cyr:317-381`, branch at :323) stopped INQUIRY **and** RC10 **and** tertiary registration — a code-vs-audit gap: SPC-4 §6.6 says INQUIRY works regardless of Ready state. |
| **84** | 2026-05-21 | **PARTIAL / FALSIFIED** | **Device-side reset alone leaves the transport wedged.** Three Reset Recovery cycles each printed `Reset Recovery OK` and the NEXT bulk transfer wedged each time at a different step (INQUIRY data phase, then TUR retry-1 CSW receive, then TUR retries 2 and 3 CBW issue). **A CSW tag mismatch immediately before the first recovery — signature dword 0x53425355 validated but the tag echo did not match the CBW just issued — proved a stale device-side bulk-IN buffer.** Commodity USB 2.0 sticks frequently fail to drain bulk-IN buffers on Bulk-Only Reset despite BBB §6.7.3. Stick re-identified as Silicon Motion 0x090C/0x1000. |
| **85** | 2026-05-21 | **FALSIFIED** | **Reset Endpoint is legal ONLY from Halted.** `msc: Reset Endpoint(bulk-IN) failed` fired twice and aborted the chain before Set TR Dequeue could run. The wedge was a transfer-event **TIMEOUT, not a STALL**, so the endpoint never Halted; Stop Endpoint had already moved it to **Stopped**, and Reset Endpoint on Stopped returns **Context State Error CC=19**. In the Stopped-not-Halted case Reset Endpoint is not needed at all. Fix: `xhci_ep_state(slot_id, dci)` reading Output EP Context dword 0 bits 0-2, gating on HALTED, plus CSE tolerance as a defensive backstop. |
| **86** | 2026-05-21 | **FALSIFIED** | **The whole 2.7 stack executed correctly and every retry still returned CSW signature mismatch.** `Reset Recovery OK` ×3, no `Reset Endpoint failed` line (so the Attempt-85 path is dead), the 100 ms stall held — and every post-recovery TUR retry failed. Build 499,816 B. Root cause: bulk-vs-command timeout conflation + stale completion-event matching + missing residue check → the eight-bug Phase-2.8 stack. |
| **87** | 2026-05-21 | **PASS** | Phase-2.8 eight-bug stack. Verbatim: `msc: slot 2 INQUIRY: vendor='General' product='USB Flash Disk' rev='1100' type=block` → `TEST UNIT READY -> ready (Pass)` → `READ CAPACITY: last_lba=252051455 blk=512B -> 123072 MiB` → `1 mass-storage device(s) detected`. **`xhci: bulk transfer event timeout` was ABSENT.** 252,051,456 LBAs × 512 B ≈ 120 GiB, matching the nameplate. agnos cut to 1.31.3. The `MSC_RW_DEMO` LBA-100 sentinel round-trip was iron-validated here — what makes `msc_blk_write` a proven primitive. |
| **88** | 2026-05-21 PM | **PASS** | 1.31.4 RAM-disk + VirtIO no-regression. All three backends registered with prints byte-matching the 82/87 reference shapes. AHCI LBA0 first 8 bytes read `146 20 0 0 0 111 111 116` (a real GPT protective MBR), both IDENTIFYs completed. xHCI: port 1 FS slot=1 VID=1452 PID=591 (keyboard), port 3 HS slot=2 VID=2316 PID=4096 (the stick). |
| **89** | 2026-05-21 eve | **PASS** | 1.31.5 interim: the +47 KB ext2/ext4 drop regressed nothing. GPT `parts=3/128 hdr-CRC-OK arr-CRC-OK`, p3 `(unknown type) agnos-fs LBA 3898638336-3907026943 (4096 MiB)`; **p2's end LBA moved 3907026943 → 3898638335**, confirming the online btrfs shrink + sgdisk preservation round-tripped through the kernel parser. ext2 mount silently missed exactly as predicted. |
| **90** | 2026-05-22 | **PASS** | 1.31.6 ext4 victory lap. Build **571,296 B**, only +2,336 B vs 1.31.5 (well under the +270-LOC estimate). `ext2: probe matched backend=2 partition_lba=3898638336` → mounted `blocksize=4096 inode_size=256 inodes_per_group=8192`; `ls /` against real ext4 on iron NAND returned the full dirent list. The `GPT_TYPE_LINUX_FS_LO` byte-typo fix was iron-validated: p3 upgraded from `[2] (unknown type) agnos-fs` to `[2] Linux FS agnos-fs`. Test surfaces were `mkfs.ext4 -O extents,^huge_file,^64bit,^metadata_csum,^has_journal,^orphan_file,^resize_inode` → on-disk incompat **0x242** (extent \| flex_bg \| filetype), inside mask 0x6746, 4096-B blocks, no 64bit. |
| **91** | 2026-05-22 | **PASS** | 1.31.7 ext4 64BIT + shell-UX. Build **578,432 B** (+7,136 B). Phase-5 BGDT-stride-aware mount ran against a freshly re-carved NVMe agnos-fs p3 where the user **DROPPED `-O ^64bit`** (i.e. a default `mkfs.ext4`), seeded with `hello.txt` = `agnos 1.31.7 iron Attempt 91   ext4 64BIT validated   2026-05-22`. New shell verbs `cd` and bare-name `cat` iron-validated in the same burn. |
| **1330** | 2026-05-25 | **gate CONFIRMED** | 1.33.0 W5 against the UNMODIFIED default-`mkfs.ext4` agnos-fs (photos `1330_attempt_no_log_write` / `1330_failed_writes`). Clean boot through storage trio + GPT + `ext2: mounted (blocksize=4096, inode_size=256, inodes_per_group=8192)` + DHCP lease .142 + shell v1.33.0. The write self-test printed exactly the by-design refusal: `ext2w: grp0 free_blk=23507` → `ext2w: bitmap free-bits=23507` → **`ext2w: read-only FS -- write checks skipped`**, then every shell verb failed (`mkdir: failed`, `echo: no such directory`, `touch: failed`, `rm: failed`). **NOT a bug — the W2 safety gate firing as designed on a metadata_csum + 64bit filesystem.** |
| **1331** | 2026-05-25 | **PASS** | The demo→base maturity exit. GPT `[0] EFI System AGNOS-BOOT` 255 MiB + `[1] Linux FS agnos-fs` 25600 MiB; `ext2: probe matched backend=2 partition_lba=524280` → mounted 4096/256/8192 with **`write_ok=1` on the checksummed+64bit FS**. After `echo > /persist.txt` and a real POWER-CYCLE, `agnos> ls` returned `./ ../ lost+found/ hello.txt welcome.txt agnos/ persist.txt` — **persist.txt SURVIVED the reboot on the unmodified default `mkfs.ext4` partition with no re-carve.** Boot chain: Heap → SYSCALL/SYSRET → canary → interrupts → `Timer ticks before sched: 6` → `Activating scheduler...` → DHCP lease .142 (gw 192.168.1.1) → `arp: REPLY gw_mac=d4:6a:91:xx:xx:xx` → `net: L2 OK` → kybernet (0 processes, 3462 free pages) → `AGNOS shell v1.33.1`. Production build **675,152 B**, rebuilt 2026-05-25 22:45. |
| **1373** | 2026-05-28 | **PASS** | 1.37.3 extent-allocation, `EXT2_EXTENT_WRITE_SELFTEST=1`, **843,624 B**, flashed ESP-only. Boot 1: `ext-ext: seeded /extseed.dat (empty extent file)` · `ino=18 extent size0=0` · **`final depth=2 root_entries=1 size=11149376`** · `depth-2 PASS` · `append PASS` → `Activating scheduler...`. Boot 2: `ino=18 extent size0=11149376` and the same tree — **the file and its depth-2 extent tree persisted across a reboot.** |
| **1373 host** | 2026-05-28 | **dispositive** | `sudo e2fsck -fn /dev/nvme0n1p2` under e2fsprogs 1.47.4 ran all five passes: **`agnos-fs: 20/1638400 files (5.0% non-contiguous), 148269/6553600 blocks` — CLEAN.** Real-NAND extent records, leaf and index node checksums, and `i_blocks` all valid on archaemenid hardware. |
| **1389** | 2026-05-28 | **read-side PASS / write-side blocked** | The burn that falsified the CSUM_V2/V3 premise (below). Read-side probe + SB-csum-validate iron-proven, e2fsck stayed clean; the 1.38.5 narrow-scope refusal held safely. |
| **13810** | 2026-05-28 | **PASS** | Five-boot crash-recovery sequence on the unmodified CSUM_V3 + 64BIT archaemenid journal. **Boot 1** (production): `jbd2: clean journal ino=8 size=32760 seq=4`, `fat: mounted FAT32`, DHCP .151, shell v1.38.10; host e2fsck clean — `agnos-fs: 22/1638400 files (4.5% non-contiguous), 148271/6553600 blocks`; on-disk journal SB `magic=0xc03b3998 s_start=0 s_sequence=4`. **Boot 2** (integration): `jbd2-int: commit_tx: COMMITTED seq=4 n_blocks=1 -- checkpoint applied + journal clean` → `integration selftest PASS`; e2fsck clean; SB `s_sequence=5`. **Boot 3** (crash build): stress loop with `commit_tx: COMMITTED seq=78..104` scrolling → `100/100 done` → `stress loop PASS (clean shutdown)`. **Boot 4**: user cut power mid-cycle. **Boot 5** (recovery): `jbd2: clean journal ino=8 size=32760 seq=142`, shell reached, host e2fsck clean, SB `s_sequence=142`. **The journal advanced seq 4 → 142 across commit + stress + crash + recovery and landed clean every time.** |
| **1409** | 2026-05-30/31 | **PASS** | After the `boot_info_copy` fix: the complete `ext2w:` write suite (W2-W5, `Wsync state OK`, all idempotent), `shtest: SHELL-WROTE-IT`, then **`exec: running /bin/prog2` → `run: exit 42`**, **`exec: running /bin/argv Z` → `run: exit 90`** (argv[1][0]='Z'=0x5A — proves the argv STRING BYTES reach ring 3, subsuming the argc-count check), **`exec: selftest done`**. Rubric rows A1-A7 all green — **exec-from-disk runs in ring 3 on real silicon.** Tagged 1.40.9. The FIRST 1409 attempt HALTED at `exec: running /bin/prog2` rather than resetting; `read-boot-log.sh --verbose` read **CMOS[0x55]=0xE5** (the fault-handler magic — a real exception was caught this boot) plus **CMOS[0x54]=0x0E → vector 14 = #PF**, confirming the IDT now catches the transition fault instead of triple-faulting into a CPU reset. |
| **14013** | 2026-05-31 | **PASS** | Mount-routing: `ext2:` at `/` (clean journal seq=4) + `fat: mounted FAT32` both live, `vfsw: shell touch+echo over FAT` → `sync: clean` → `SUBDIR-FAT-OK` → `vfsrf: FAT whole-file read past 4KB OK`. **FAT-through-shell while ext2 owns `/`.** Boot completed through DHCP `ACK ip=192.168.1.157` → `Launching kybernet...` with **NO RESET**. |

**⛔ THE ATTEMPT-81 REAL HARM.** The build shipped **WITHOUT** the `AHCI_RW_DEMO` gate, so `ahci_rw_demo`'s 512-byte sentinel (`"AHCI-OK!"` = ASCII `65 72 67 73 45 79 75 33` at bytes 0-7, bytes 8-511 zero) was written to **LBA 5 on the user's WD Blue** (disk byte offset 2560-3071) — **inside GPT partition entries 12-15**. Consequence: the partition-array CRC32 fails on next probe (`arr-CRC-BAD`), and `parted`/`sgdisk`/`lsblk` may refuse the drive until the CRC is repaired (`sgdisk --backup`/`--load-backup`, or gdisk verify→rewrite-headers). Partition DATA (LBAs 34+) is never touched. **Every build since defaults the gate OFF** — `ahci_read_demo` (LBA-0 readback only) runs unconditionally and `ahci_write_demo` compiles out entirely.

Build-size trajectory across the arcs: ~395 KB at the v1.30.9 MVP gate → 1.31.x storage (421,912 B at 1.31.0 cycle-open → 571,296 at 1.31.6 = +149 KB / ~6,500 LOC) → 1.32.x networking → **675,152 B at 1.33.1** (ext2/4 write) → 798,936 at 1.34.6 (FAT-family) → 828,464 at 1.35.7 (comms + mmap + RTC) → 1.36.x refactor (byte-identical) → 843,624 selftest at 1.37.3 → **986,656 B at 1.38.8** → 1,014,528 at 1.39.9 → **1,034,704 B at 1.40.7**. `agnos/kernel/core` is 26 files; the storage set is block/nvme/ahci/virtio_blk/ramdisk/gpt, the filesystem set is ext2/fatfs/exfat; USB-MS lives at `kernel/arch/x86_64/usb/msc.cyr` among 9 USB files.

Iron dispositive bars: **exec A3+A4** = `EXEC-DISK-OK` plus `run: exit 42` on real Zen; **A4b** = `run: exit 90`; **FAT/exFAT B4** = host `fsck.fat -n` / `fsck.exfat -n` clean. The shell's FAT/exFAT verbs only fire when `ext2_active == 0`, so the FAT burn uses the `FATFS_WRITE_SELFTEST` / `EXFAT_WRITE_SELFTEST` self-driver kernels against a **non-ESP USB FAT32/exFAT data stick** (the non-ESP-preferring selector picks it over the boot ESP; using the boot ESP with `FAT_ALLOW_ESP_WRITE` risks corrupting boot).

archaemenid partition layouts: 1.31.x era — p1 EFI System LBA 2048-2099199 (1024 MiB) · p2 btrfs root LBA 2099200-3898638335 (1902607 MiB, shrunk online by 4 GiB) · p3 AGNOS-NVME-FS/agnos-fs LBA 3898638336-3907026943 (4096 MiB), Linux-FS GUID. 1.33.1+ era — `[0]` EFI System AGNOS-BOOT 255 MiB · `[1]` Linux FS agnos-fs 25600 MiB at partition_lba 524280 = `/dev/nvme0n1p2`. An AHCI agnos-fs also existed on `/dev/sda1` (4 GiB, same incompat 0x242).

# PART II — WHAT IS FALSIFIED

**⛔ "archaemenid's `mkfs.ext4` does not enable CSUM_V2/V3 by default."** Killed by the 2026-05-28 (1389) iron burn. **The real agnos-fs journal IS CSUM_V3 + 64BIT (journal incompat = 0x12, csum_type = 4 / CRC32C)**, because host e2fsprogs 1.47.4 enables `metadata_csum` by default and that produces a CSUM_V3 journal. Consequence: the entire write side of the 1.38.x arc (Tests 4 and 5) was iron-UNTESTABLE on that partition until CSUM_V2/V3 commit/descriptor/tag checksums were implemented. **What HID it: `jbd2-refusal-smoke.sh`'s "no SB csum to recompute" path only ever validated NON-csum QEMU images.** The fix included **regenerating every QEMU smoke image with `-O metadata_csum,64bit`** so the gap can never hide in QEMU again.

**⛔ The Phase-2.6 assumption that Reset Endpoint can be issued unconditionally** — killed at Attempt 85 (above): legal only from HALTED; a TIMEOUT wedge never Halts; Stop Endpoint left it Stopped; Reset Endpoint on Stopped returns CC=19.

**⛔ Phase-2.7's multi-source-converged Reset Recovery as the fix** — killed at Attempt 86: it executed exactly as designed and every retry still returned CSW signature mismatch.

**⛔ "Refuse write if the group is uninit."** WRONG POSTURE, corrected at 1.33.4 bite 3. Empirically a default `mkfs.ext4` does **NOT** set the `gdt_csum`/`uninit_bg` ro_compat bit 0x10 (that is the legacy crc16 group-desc-checksum feature — still refused, different algorithm), **but it DOES set `INODE_UNINIT`/`BLOCK_UNINIT` bg_flags under `metadata_csum`** on groups whose bitmaps mkfs left un-materialized. Because the real partition has metadata_csum and not gdt_csum it was already write-enabled, so allocating into an un-materialized bitmap was a **LATENT CORRUPTION RISK**. Fix: `ext2_materialize_inode_bitmap`/`ext2_materialize_block_bitmap` write the correct all-free-plus-padding bitmap (safe because flex_bg relocates all metadata to leader groups, so an uninit group is genuinely empty) and clear the flag on first allocation, with a `has_super`/in-group-metadata guard making the allocator skip any group that could carry metadata. Verified by `ext2-uninit-smoke.sh` on a 1.1 GiB flex_bg image, e2fsck clean.

**⛔ "The 1.33.0 iron burn's write failure was a bug."** It was not, and must not be re-investigated: the W2 safety gate fired exactly as designed on a metadata_csum + 64bit filesystem. The correct response was the user's path (b) — implement metadata_csum + 64BIT write so AGNOS can mutate an unmodified default partition — **not** path (a), re-carving a write-friendly filesystem.

**⛔ Attempt 1373 boot-2's `ext-ext: no sibling leaf formed FAIL` was a TEST bug, not a filesystem bug** — host `e2fsck -fn` was clean across BOTH boots. `ext2_extent_write_selftest` looped from `lblk=2` and set `got_sibling` only when it observed `eh_depth==1` with `eh_entries>=2` DURING the loop; boot 1 had persisted `/extseed.dat` at `eh_depth==2`, so boot 2's first iteration overwrote lblk=2 in place, the post-write inode read reported `d==2` → `got_depth2=1` → `lblk=6002` → loop exit, and `got_sibling` never flipped. **The selftest could not observe a depth-1 intermediate on a file already persisted at depth 2.** Fix (1.37.4): check `eh_depth` right after `ext2_get_inode`; if it is 2, emit `ext-ext: /extseed.dat already at depth=2 (prior boot) -- skip PASS` and return 0 — the persisted tree IS the durability proof, so skip-with-PASS preserves the evidence rather than tearing it down.

**⛔ The "~200 LOC" 64BIT estimate** — the actual implementation was ~25-30 LOC. The 200 figure was a worst-case upper bound assuming block-number math would widen throughout; that is only needed above 16 TB, which no realistic archaemenid surface reaches. Relatedly, **the original conservative blanket 64bit-write refusal was over-cautious**: every `_hi` half is genuinely 0 on this box and the whole-BGDT-block RMW already preserved them.

**⛔ The 1.40.1 `kmalloc` whole-ELF-buffer plan is DEAD** — both `kmalloc` and `pmm_alloc` cap at one 4 KB page; AGNOS has no large-contiguous allocator. **⛔ The 1.40.2 approach of switching CR3 into a half-built address space HUNG** — the working form streams into physical pages via the kernel identity map with no CR3 switch.

**⛔ Post-1409 reset root cause: it was NOT DHCP**, despite the box resetting immediately after `Activating scheduler...` → `dhcp: DISCOVER`. The now-WORKING exec selftest leaves `proc_count >= 2` with `proc_current` pointing at a dead exec proc, so the first timer tick after `sched_active=1` clears `do_context_switch`'s old `proc_count<2` early-return, falls back to the dead exec proc, `cr3_load`s its stale per-process CR3 and iretqs into a ring-3 RIP while in ring 0 → triple-fault reset. Fix (1.40.10): register proc 0 as the kernel main thread and proc 1 as a hlt idle thread, both on boot CR3 `0x1000`, BEFORE `sched_active=1`, so the equal-CR3 guard skips `cr3_load` and preemption becomes a pure register save/restore in one address space.

**⛔ The four FAT driver gaps** (§9) were found by **reading the code, not the comments** — the file header said `# FAT16 Filesystem (Read-Only)` while `fatfs_init` never ran on iron at all and `fatfs_fat_buf` was dead.

**⛔ W^X at segment level is moot for now (1.50.6):** cyrius/cyrld emits ONE RWE PT_LOAD per binary with code and data packed together, so mapping PF_X segments executable and non-PF_X segments NX changes nothing until cyrius emits separate RX/RW segments. The PF_X mechanism is future-proofing; the NX user stack (at 0x3FC00000) is the live win.

**⛔ Function-pointer vtables for the VFS lift** — rejected before it was built: `vfs.cyr` already dispatches by enum if-chain and an indirect-call vtable in a freestanding kernel is more failure surface than a plain `if (fs_id == FS_EXT2)` chain.

**⛔ The FLUSH-CACHE cycle has no reproducible data-loss symptom** (see §1 SCOPE HONESTY) — do not over-invest, and do not manufacture a writeback-cache layer AGNOS does not have.

# PART III — DELIBERATELY NOT PORTED

Do not revisit without a new reason: Linux's **Orlov** inode allocator (a placement optimization, ~150 LOC, zero base-stage value — AGNOS uses the FreeBSD-simple policy: a new dir's inode goes in the group with the most free inodes, a regular file's in its parent dir's group) · Linux's **dcache/dentry** layer (premature for a single-threaded small FS) · **packed virtqueues** (split rings are simpler and the QEMU default) · **IOMMU / `VIRTIO_F_ACCESS_PLATFORM`** (no IOMMU plumbing exists) · VirtIO **multiqueue / indirect descriptors / event-idx / notification-data** (all optimizations) · ext4 **META_BG** (only needed >256 TB) · **HUGE_FILE** · **BIGALLOC** · **inline data** · **encryption** · jbd2 **data=ordered** and **data=journal** modes · jbd2 **async commit / kernel-thread separation** · **external journal devices** · **online resize**.

Also still open: extent **merge** on truncate/delete (cosmetic, e2fsck-clean) · unwritten/preallocated extents (`fallocate`) · hole punch · cross-directory `mv` on FAT/exFAT · FAT/exFAT exec (needs cluster-skipping offset reads) · READ CAPACITY(16) · non-512-byte-sector consumers (GPT/fatfs hardcode `*512`) · process teardown / page reclaim on exit (the top exec follow-on) · envp and auxv contents.
