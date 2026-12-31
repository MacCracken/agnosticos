---
name: ZFS (write) — multi-source prior art
description: What a writer must produce to mutate a pool that OpenZFS created and leave it 100% valid for OpenZFS — the txg commit and uberblock ring, pool ownership and the ZIL, block pointers a writer emits, DMU object/indirect/fill rules, metaslabs + space maps + log space maps, DSL accounting (born/kill/deadlist/free_bpobj), user/group/project accounting, micro/fat ZAP mutation, ZPL create/link/unlink/rename — as OpenZFS 2.4.2 and FreeBSD makefs do it, and where AGNOS 1.57.12 departs
type: prior-art
---

# ZFS — prior art (write; agnos 1.57.12)

> **Cycle**: agnos **1.57.12**. **Operator ruling 2026-10-09**: read shipped in 1.57.11, **write in 1.57.12** —
> create / write / truncate / unlink / mkdir / rmdir / rename (+ link / symlink if cheap) on a pool that real OpenZFS
> created, single top-level vdev (whole disk or a GPT partition), and the pool must stay **100 % valid for OpenZFS**:
> `zpool import` clean, `zdb -bcc` without leaks / double allocations / checksum errors, `zpool scrub` clean, `zfs list`
> accounting consistent. This is the WRITE companion to [`zfs-prior-art.md`](zfs-prior-art.md): label geometry, the XDR
> nvlist, `uberblock_t` field offsets, the BP word layout, checksum and compression framing, the dnode/objset/ZAP/DSL/SA
> read layouts are **there** and are not repeated here. Shaped like
> [`ext2-ext4-write-prior-art.md`](ext2-ext4-write-prior-art.md): the rules a writer must keep, then the departures, the
> oracle, the falsification rubric. The agnos design that follows from it is `zfs-write-design.md` (1.57.12).

**Classes used throughout.** **MUST** — break it and `zpool import` fails, `zdb` aborts or reports damage, scrub
errors, the FreeBSD kernel panics, or the pool is silently corrupted. **SHOULD** — tools report a wrong number, nothing
is corrupted. **MAY** — optional. Every MUST says whether a writer can **REFUSE** the case by name and what that costs.

**Citation convention.** `module/…`, `include/…`, `cmd/…`, `lib/…` are paths in the OpenZFS **2.4.2** tree (the exact
version that built the test pools — `zfs-2.4.2-1-FreeBSD_g6330a45b0`, fixture `main.summary` line 2). `makefs/…` is
FreeBSD `usr.sbin/makefs/…`.

## 0. Sources and what each is good for

| Source | What it is | Used for |
|---|---|---|
| OpenZFS 2.4.2 `module/zfs/{spa,spa_misc,spa_log_spacemap,vdev_label,uberblock,metaslab,space_map,dsl_pool,dsl_dataset,dsl_dir,dsl_deadlist,bpobj,dmu,dmu_objset,dnode,dnode_sync,dbuf,zio,zil,zap,zap_micro,zap_leaf,sa,zfs_quota,zle,zfeature}.c` + `module/os/freebsd/zfs/{zfs_znode_os,zfs_dir,zfs_vnops_os,zfs_acl}.c` + the matching `include/sys/*.h` | the only read-write implementation; the code that will import, scrub and keep writing the pool after agnos | every MUST in this doc: commit order, uberblock fields, log-space-map format, accounting, fills, ZAP/SA mutation |
| OpenZFS `cmd/zdb/zdb.c` | the offline checker | the oracle — exactly which inconsistencies abort (`VERIFY`), which only print, and which are compiled-out `ASSERT`s (§ 12) |
| FreeBSD `makefs -t zfs` (`makefs/zfs.c`, `makefs/zfs/{vdev,objset,dsl,zap,fs}.c`) | an independent minimal **writer** — but of a fresh pool, offline, one txg, no features | encodings that OpenZFS provably accepts (two-word SM entries, SA bonus, trivial ACL, micro/fat ZAP builders, embedded-checksum procedure) and the "allocate every block before encoding the space maps" discipline. **Not** a template for mutating existing state (§ 11, the makefs column) |
| FreeBSD loader / GRUB 2 / U-Boot `fs/zfs` | read-only readers | nothing to learn for writing — none of them writes pool data (the FreeBSD loader writes only the label boot-environment area). Listed so the departures table has its column |
| agnos 1.57.11 `kernel/core/zfs.cyr` + `docs/architecture/zfs-read-only.md` | the reader this writer extends | cache identity (DVA0, logical birth, prop), the single-walker `fs_lock` rule, the 6 MiB area, the refusal list |
| [`ext2-ext4-write-prior-art.md`](ext2-ext4-write-prior-art.md) | the agnos write arc that came before | how agnos stages a write path (gate, alloc, data, dirs, verify with the host's own checker) |

## 1. One txg: what OpenZFS writes, in what order

`spa_sync` (`module/zfs/spa.c:10799-10991`): wait for open-context I/O; turn pending vdev *state* changes into dirty
config (`:10835-10857`); **iterate to convergence** (`:10896`); **commit the uberblock** (`spa_sync_rewrite_vdev_config`
→ `vdev_config_sync`, `:10919`); then `vdev_sync_done` starts the free-deferral clock (`:10946-10948`).

Each convergence pass (`spa.c:10636-10726`) runs `dsl_pool_sync` → frees → scan/DDT/BRT → `spa_flush_metaslabs`
(log-space-map flushing, `:10673`) → `vdev_sync` (metaslab space maps, `:10676-10678`), and repeats **while the MOS is
dirty** — writing MOS blocks allocates space, which dirties space maps, which are MOS objects. From pass
`zfs_sync_pass_rewrite` (2) a block born in the syncing txg with an unchanged psize is **rewritten at the same DVA**
(`module/zfs/zio.c:2081-2095`); compression stops at pass 8 (`zio.c:1964`). That rewrite is **the only legal in-place
write in ZFS: a block born in the txg being written.** A pass-1 txg with nothing dirty writes nothing and no uberblock
(`spa.c:10710-10723`; `vdev_label.c:2070-2077`) — so **gaps in the on-disk txg sequence are normal.**

`dsl_pool_sync` (`module/zfs/dsl_pool.c:677-859`): dirty datasets → `dmu_objset_sync` (`:713-723`); **user/group/project
accounting** from the synced dnodes (`dmu_objset_sync_done`, `:741-745`), then each dataset is synced *again* so the
accounting ZAPs land (`:754-773`); deadlists/livelists (`:784-795`); dirty `dsl_dir`s (`:797-799`); the MOS's own space
delta charged to `$MOS` (`:806-815`); `dmu_objset_sync(MOS)` and `spa_set_rootblkptr` (`:817-819`, `:583-594`).

`dmu_objset_sync` (`module/zfs/dmu_objset.c:1636-1771`): the meta-dnode and the three special dnodes embedded in
`objset_phys` (`:1693-1710`); dirty dnodes; `zil_sync` and **`os_zil_header` rewritten with every objset write**
(`:1626-1627`); `objset_phys` last. **Objset BP fill = Σ `BP_GET_FILL(os_meta_dnode.dn_blkptr[i])`** — the allocated
non-special objects (`:1505-1518`). `dmu_objset_write_done` kills the old root BP and births the new one into the
dataset (`:1528-1545`), into `$MOS` for the MOS (`module/zfs/dsl_dataset.c:156-159`).

**The minimal dirty chain for one changed L0 of file F in dataset D, txg T** — every link a new block with logical
birth T, nothing born before T overwritten: data L0 → F's indirects → the meta-dnode L0 (16 KiB) holding F's dnode →
D's meta-dnode indirects (**6 levels on every OpenZFS-created ZPL dataset**: `dmu_objset.c:1108-1131` sizes it for
2^48 dnodes and it never grows) → D's `objset_phys` → the MOS dnode block holding D's `dsl_dataset` (bonus `ds_bp` +
byte counters) and the `dsl_dir` chain → the space-map record of every allocation and free (§ 6) → MOS dnode blocks →
MOS meta-dnode indirects → MOS `objset_phys` → **uberblock T**.

**MUST — a fixed point.** The space-map record of txg T must list the allocations of the MOS blocks that carry it,
including its own data block. OpenZFS converges by passes; makefs breaks the cycle by allocating every MOS and space-map
block **before** encoding any space map (`makefs/zfs/objset.c:165-191`, `makefs/zfs/vdev.c:322-334`). The only cyclic
quantity is **size**: content depends on addresses, checksums flow upward, but a *compressed* block on the log's
dependency path has a psize that is unknown until the log is final. Either write those blocks uncompressed (size =
lsize, known up front), or reserve a size, encode, and re-plan if it does not fit — OpenZFS's convergence in miniature.
Not refusable.

## 2. Uberblock, labels, crash consistency, txg numbering

### 2.1 Every uberblock field (`module/zfs/uberblock.c:48-75`; struct `include/sys/uberblock_impl.h:122-185`)

| Off | Field | A writer writes | Class / reason |
|---|---|---|---|
| 0 | `ub_magic` | `0x00bab10c` | MUST (`uberblock.c:57`) |
| 8 | `ub_version` | **copy from the best ub** — "we explicitly do not set ub_version" (`uberblock.c:53-56`) | MUST (`spa.c:4800-4805`) |
| 16 | `ub_txg` | T, strictly above every valid ub on every label × slot × leaf | MUST (`vdev_label.c:1495-1527`) |
| 24 | `ub_guid_sum` | **copy** (Σ guids of the MOS vdev tree, root guid = pool guid) | MUST — import fails `BAD_GUID_SUM` otherwise (`spa.c:5099-5106`; makefs `poolguid + vdevguid`, `makefs/zfs.c:619-649`) |
| 32 | `ub_timestamp` | UTC seconds; SHOULD be ≥ the previous ub's | SHOULD — tie-break only, rewind reports (`vdev_label.c:1502-1504`); makefs writes 0 |
| 40 | `ub_rootbp` | the new MOS objset BP (logical birth T) | MUST for a txg that changed anything. (review fix) `uberblock.c:74` only *reports* whether the rootbp is born in T; `vdev_config_sync` still writes the ub when the config is dirty or multihost is on (`vdev_label.c:2069-2077`), and the load path has no rootbp-birth check — a ub whose rootbp predates its txg is legal |
| 168 | `ub_software_version` | 5000 (`SPA_VERSION`) | SHOULD (`uberblock.c:61`) |
| 176 | `ub_mmp_magic` | `0xa11cea11` | SHOULD (`uberblock.c:62`) |
| 184 / 192 | `ub_mmp_delay` / `ub_mmp_config` | 0 / 0 | MUST unless MMP is implemented — non-zero turns on the import activity check (`spa.c:3843-3848`; `uberblock.c:63-70`) |
| 200 | `ub_checkpoint_txg` | 0 | MUST (`uberblock.c:72`) |
| 208 | `ub_raidz_reflow_info` | **copy** (0 off raidz) | MUST — never touched by `uberblock_update`; a mismatch with the latest ub fails the load (`vdev_label.c:1630-1644`) |

**Ring slot** `n = (ub_txg − [RRSS scratch valid]) % (VDEV_UBERBLOCK_COUNT − m)`, `m = 1` only with multihost
(`module/zfs/vdev_label.c:1781-1783`) — `T % 32` at ashift 12, `T % 128` at ashift ≤ 10. Slot bytes = the 216-byte
`uberblock_t`, zeros to the slot end (`:1786-1789`), and the 40-byte `zio_eck_t` in the **last** 40 bytes, SHA-256 with
verifier `(offset, 0, 0, 0)` where offset is **leaf-vdev-relative** (relative to the partition for a GPT partition vdev)
(`module/zfs/zio_checksum.c:295-298`, `:352`, `:389`; makefs `makefs/zfs/vdev.c:146-158`). Written into **all four
labels of every leaf** (`vdev_label.c:1791-1795`); the four copies carry four different checksums. A writer touches
only slot `n` — the others keep the rewind history. makefs fills every slot of every label (`makefs/zfs.c:619-649`):
legal for a fresh image, wrong for a live one.

### 2.2 Labels are not written

Labels (`vl_vdev_phys`) are rewritten only for vdevs on the config-dirty list (`vdev_label.c:1958-1983`): topology,
ashift/asize, DTL, metaslab array/shift, vdev ZAPs, state/hostid/name/guid, and **activating or deactivating a
`ZFEATURE_FLAG_MOS` feature** (`module/zfs/spa_misc.c:1526-1548`; `zfeature.c:329-332`) — hole_birth, embedded_data,
device_removal, draid, block_cloning_endian, raidz_expansion, dynamic_gang_header
(`module/zcommon/zfeature_common.c:417,466,600,697,744,762,798`). The label `txg` key means "the commit that wrote this
label" (`vdev_label.c:125`, `:1934`) and the reader keeps the newest label with `txg ≤` the chosen ub (`:846-856`,
`:1646`) — **a label that is never rewritten stays valid forever.** MUST: never write a label whose `txg` exceeds every
surviving ub. MAY (and the agnos choice): never write labels at all, never activate/deactivate a MOS feature. If labels
are ever rewritten, MUST use the two-phase order — flush; even labels; flush; uberblocks; flush; odd labels; flush
(`vdev_label.c:2027-2163`) — never all four at once as makefs does (`makefs/zfs/vdev.c:212`). If `hostid` is present,
`hostname` MUST be too (`lib/libzutil/zutil_import.c:629-636`).

### 2.3 Crash consistency — the whole argument

- **MUST** never overwrite, in txg T, a block reachable from ub T−1. A crash before ub T lands leaves T−1 current.
- **MUST** flush every leaf's write cache between "all blocks of T written" and "ub T written" (`vdev_label.c:2084-2097`),
  and after the ub writes (`:1825-1851`). `zio_flush` errors are ignored and a device without a write cache is skipped
  (`zio.c:1731-1743`). NVMe Flush / ATA FLUSH CACHE EXT / `VIRTIO_BLK_T_FLUSH`.
- **MUST** never reuse, in T, space freed in T (T−1 still references it) and never hand freed space out before the
  post-ub flush completed.
- **SHOULD** keep space freed in T unallocatable until T + `TXG_DEFER_SIZE` (2) + 1 (`include/sys/txg.h:48-49`;
  `module/zfs/metaslab.c:4571-4651`) — that is what keeps `zpool import -F` rewind to T−1/T−2 valid. OpenZFS itself
  drops the guarantee across export/import (the defer trees are in-memory only, `metaslab.c:2649-2652`).
- The ub is the atomic flip: a torn slot fails its embedded checksum and the previous ub (a different slot) wins. Any
  one valid copy of slot `n` selects T, and everything T references was flushed first.
- **Import verifies, by checksum, all metadata born at or after `ub_txg − TXG_DEFER_SIZE − 1`**
  (`spa_verify_min_txg`, `spa.c:4711-4712`; traversal `spa.c:3048-3139`). A writer's last three txgs of metadata are
  read back by every `zpool import` — a free oracle.

### 2.4 Txg numbering

**MUST**: the first txg is `T0 + 1`, T0 = the best `ub_txg` (OpenZFS: `spa_first_txg = last_synced + 1`,
`spa.c:4713-4714`); strictly increasing afterwards; every block written in T has **logical birth T and physical birth
word 0** (`BP_SET_BIRTH(bp, txg, 0)` stores 0 when physical == logical, `include/sys/spa.h:509-515`). Birth is load
bearing: snapshot ownership (`dsl_dataset.c:294`), ZIL claim (`zil.c:617-631`), hole births (`zio.c:2097-2105`), the
traversal that zdb and scrub run (`dmu_traverse.c:803-805` visits a dataset only for births > `ds_prev_snap_txg`), and
log-space-map keys. **MUST NOT enable features** (`feature_enabled_txg`, `zfeature.c:368-377`).

## 3. Who owns the pool: state, hostid, MMP, the ZIL, and pool-wide refusals

**`zpool import` needs `-f` iff `state != EXPORTED && hostid != system hostid`** (`cmd/zpool/zpool_main.c:3783`), or
MMP is not inactive (`:3786-3792`). After a writable import OpenZFS rewrites labels and the MOS config to ACTIVE with
its own hostid (`spa.c:5684-5699`, `:6199-6201`) and claims every dataset's ZIL in `spa_first_txg`
(`spa.c:5646-5668`). The fixtures are exported: label `state: 1`, `hostid: 2912281648`, `hostname: 'freebsd'`, label
`txg: 98` = best ub txg (fixture `main.summary` 422-457, 503-518).

| On disk | Writer action | Class |
|---|---|---|
| label `state` EXPORTED (1), multihost off | write; leave labels and the MOS `config` untouched — OpenZFS later imports without `-f`, picks the writer's ub, uses the export-time label | MAY (no flip needed) |
| ACTIVE (0) — imported elsewhere, or a FreeBSD root pool | **REFUSE** by default (the `-f` rule; a suspended owner resumes from memory and destroys the pool) | MUST-or-explicit-force |
| DESTROYED (2), SPARE, L2CACHE | REFUSE | MUST |
| `multihost=1` (MOS `pool_props`, `module/zcommon/zpool_prop.c:163`) or best ub with valid MMP magic and `ub_mmp_delay ≠ 0` | **REFUSE** — MMP needs the activity check (`mmp.c:69-160`), heartbeat slot, `count − 1` ring, sequence numbers; writing with delay 0 silently disables the other hosts' protection | MUST |
| checkpoint: `ub_checkpoint_txg ≠ 0`, MOS-dir `com.delphix:zpool_checkpoint` (`include/sys/dmu.h:414`), top-ZAP `com.delphix:pool_checkpoint_sm` | **REFUSE** — frees of blocks born ≤ the checkpoint must go to the checkpoint space map (`metaslab.c:6075-6100`) | MUST |
| device removal in progress (`com.delphix:removing`, `dmu.h:410`), indirect vdevs | REFUSE (`svr_sync`, `spa.c:10670`) | MUST |
| mirror (one top-level, N leaves) | every block, ub slot (and label) must go to **every** child at the same leaf offset (`vdev_mirror.c:506-515`); a missing child, a DTL, a `replacing`/`spare` vdev or a resilver (`dsl_scan_phys_t` `scn_func`@0 = 2, `scn_state`@8 = 1; `include/sys/dsl_scan.h:53-72`) → REFUSE; writing one side creates split-brain txgs | MUST |
| raidz, dRAID, > 1 top-level vdev, SLOG | REFUSE (already refused for read) | MUST |
| scrub in progress | MAY write (blocks born after `scn_max_txg` are out of range, `dsl_scan.c:892-894`); refusing costs "finish the scrub" | MAY |
| `ub_version` < 5000 | REFUSE writes — no `features_for_read`, no log space maps, different accounting generations | SHOULD |
| `com.delphix:log_spacemap` not active (makefs pools, pre-0.8 pools) | REFUSE, or implement direct metaslab-SM appends (§ 6.6) | MUST-or-implement |

**The ZIL (`zil_header_t` at `objset_phys` +512, 192 B: `zh_claim_txg` @512, `zh_replay_seq` @520, `zh_log` @528,
`zh_claim_blk_seq` @656, `zh_flags` @664, `zh_claim_lr_seq` @672; `include/sys/zil.h:63-77`).** A writer never writes
log blocks and **copies the header verbatim** into every objset it rewrites (OpenZFS rewrites it at every objset sync,
`dmu_objset.c:1626-1627`). Classify every head dataset before the first commit:

- **`zh_log` non-hole after a clean export is the normal state, not a live log.** `zil_close` syncs every lwb and leaves
  exactly one `LWB_STATE_NEW` block — allocated in a synced txg, never written (`module/zfs/zil.c:4401-4458`);
  `zil_sync` points `zh_log` at it (`:4194-4210`). The main fixture carries one such 4 KiB "ZIL intent log" block and
  zdb counts it allocated ("No leaks", `main.summary` 567-598). **Refusing on a non-hole `zh_log` would refuse every
  dataset that ever ran `fsync`; zeroing the header would leak that block.** Copy it.
- `zh_flags & ZIL_REPLAY_NEEDED` (0x1, `zil.h:76`) — a claimed, unreplayed log; OpenZFS replays it on the next mount
  (`zil.c:4789-4810`) **over the writer's changes** (TX_WRITE replay `zfs_zget`s by object number). **REFUSE writes to
  that dataset** (MUST); other datasets are fine. `zh_claim_txg ≠ 0` *without* the flag (claimed at a writable import,
  never mounted) is safe: the next mount runs `zil_destroy(keep_first)` and frees nothing (`zil.c:1085-1130`).
- `zh_claim_txg == 0`, `zh_log` non-hole and the head block **verifies** (ZILOG2: embedded fletcher4 with verifier
  `blk_cksum`, `zio_checksum.c:439-500`) — a live, unclaimed log (crash with fsync'd data). Its chain blocks are **not in
  the space maps**; once T0 advances, OpenZFS's claim treats them as already allocated (`zil.c:617-631`, birth <
  `first_txg`) and later frees them — double free. **REFUSE the pool** (MUST). Only reachable on a non-exported pool.
- same, head fails and `birth(head) > T0` — a dangling head into unallocated space (`zil_sync` records the head even when
  `lwb_alloc_txg > txg`, `zil.c:4194-4198`). REFUSE the pool or zero the whole header in T0+1 (OpenZFS's
  `SPA_LOG_CLEAR` does exactly `BP_ZERO(&zh->zh_log)`, `zil.c:1198-1210`). Only reachable on a non-exported pool.

## 4. Block pointers a writer emits

Read-side layout: `zfs-prior-art.md` § 2. **Correction for writing**: word 7 is `blk_prop2`, not padding — bit 63 is
the `zfs rewrite` flag R, and with R set `BP_GET_BIRTH` returns the physical birth (`include/sys/spa.h:143`,
`:505-507`, `:540-547`). **MUST: words 7 and 8 are 0.**

- **DVA**: `asize >> 9` in word0 bits 0–23, vdev in bits 32–55 (0), `offset >> 9` in word1 bits 0–62, gang bit 63 = 0.
  `asize = P2ROUNDUP(psize, 1 << ashift)`, offset ashift-aligned, `offset + asize ≤ vdev asize`, each extent inside one
  metaslab (`zio.c:1283-1291`; `metaslab.c:5505-5513`; `vdev.c:367-378`). DVAs packed from index 0; distinct DVAs never
  overlap anything. OpenZFS stores psize already rounded to the allocation unit with a zeroed tail
  (`zio_roundup_alloc_size`, `zio.c:2009-2023`) — so `asize == roundup(psize)` (SHOULD; no OpenZFS check found, keep it).
- **`blk_prop`**: lsize/psize `(x >> 9) − 1`, comp 32–38, E = 0, checksum 40–47, **type = `dn_type` at every level**
  (spill: `dn_bonustype`, `dmu.c:2540`), level 56–60, crypt 0, dedup 0, byteorder 1 (`spa.h:411-476`, `:629-633`).
- **Birth** word 10 = T, word 9 = 0. **Fill** word 11 (§ 5.3). **Checksum** over the **psize** physical bytes with the
  BP's algorithm (`zio_checksum.c:542-548`).
- **MUST — well formed** (`zfs_blkptr_verify`, `zio.c:1165-1298`): valid type, comp < 17, checksum < 15, sizes ≤ 16 MiB,
  non-hole ⇒ DVA0 asize ≠ 0, vdev valid, in range. A bad BP is ECKSUM on read, a scrub error, a panic on free
  (`zio.c:1422-1425`), and OpenZFS re-verifies every child BP with `BLK_VERIFY_HALT` the next time it rewrites the parent
  (`dbuf.c:5036-5062`, `:5073-5079`).
- **Holes with birth (`hole_birth` active on every fixture).** Freeing a written block: zero the BP, then set `LSIZE`,
  `TYPE`, `LEVEL` and `BP_SET_BIRTH(T, 0)` — byteorder 0, fill 0, checksum 0 (`module/zfs/dnode_sync.c:156-170`).
  OpenZFS's write path does the same for an all-zero block under compression, **but only if the replaced BP had a
  non-zero birth** — a never-written hole stays all-zero (`zio.c:1975-1979`, `:2097-2105`). An indirect whose children
  are all holes is zeroed and becomes a hole with birth T (`dbuf.c:5101-5134`). When a birth-B hole indirect is
  re-materialised, its children are holes of birth B with `LSIZE = datablksz` (L1) or `1 << ibs`, parent's type, level−1
  (`dbuf_handle_indirect_hole`, `dbuf.c:1449-1465`). **MUST**: incremental `zfs send` skips birth-0 holes
  (`dmu_traverse.c:249-276`); zdb `-ddddd` checks type and level on every BP with birth ≠ 0 (`zdb.c:2683-2696`).
  ⚠ With compression OFF OpenZFS never converts zeros to holes (`zio.c:1974`): a writer that writes metadata OFF must
  produce the hole BP itself, never a zero-filled indirect.
- **Embedded BPs**: produced only when a compressed L0 fits 112 bytes and `embedded_data` is enabled (`zio.c:1993-2008`).
  MAY never produce them; MUST handle killing one (dsize 0, frees nothing, still moves `uncompressed`; `spa.h:561-565`,
  `zio.c:1470-1471`). (review fix) "Still moves uncompressed" holds for data types only: `BP_GET_UCSIZE` is psize for
  metadata (`spa.h:558-559`) and an embedded BP's psize is 0 (`:421-423`). Any level-0 type except dnode/objset may be
  embedded (`zio.c:1993-1994`) — small ZPL directory microzaps and MOS ZAPs qualify.
- **Gang BPs**: OpenZFS gangs only when allocation fails (`zio.c:4420-4426`); a writer that returns ENOSPC instead never
  makes one (MAY). A gang DVA's asize is the whole tree (`spa.h:388-394`); the header's own allocation is
  `vdev_gang_header_asize` = `psize_to_asize(512)` (`include/sys/vdev.h:145-153`). Killing one: see § 7.3.
- **Checksum / compression / copies are per BP, not per property.** Verification uses the BP's algorithm
  (`zio_checksum.c:542-548`); OpenZFS writes OFF under `compression=lz4` whenever compression does not pay
  (`zio.c:1989-1992`, `:2018-2023`); makefs writes **every** block, MOS included, fletcher4 / OFF / one DVA
  (`makefs/zfs/vdev.c:48-72`) and OpenZFS imports and writes those pools. **MUST NOT** emit a block whose algorithm or
  size activates a per-dataset feature not already active on that dataset: sha512/skein/edonr/blake3, zstd, lsize >
  128 KiB (`dsl_dataset.c:173-191`, applied at `:2311-2320`; scrub asserts it, `dsl_scan.c:2391-2401`; zdb counts it,
  `zdb.c:8738-8746`).
- **What OpenZFS picks** (`dmu_write_policy`, `module/zfs/dmu.c:2356-2559`): metadata (`level > 0` or metadata type) =
  lz4 when `lz4_compress` is active (`zio_compress.c:94-115`), the dataset checksum if it is metadata-capable else
  fletcher4 (`dmu.c:2394-2398`), copies = `copies + 1` under `redundant_metadata=all` (`dmu.c:2400-2424`); data =
  the properties; **MOS = fletcher4, compress on, `os_copies = spa_max_replication` = 3 DVAs** (`dmu_objset.c:645-652`).
  The fixture shows it: MOS root BP `triple`, dataset root BP `double`, both `uncompressed` 4 KiB (`main.summary`
  511, 674).
- **ZLE** (comp 14, legacy, no feature; `module/zfs/zle.c:38-66`, n = 64): byte `b < 64` → `b+1` literal bytes; else
  `b + 1 − 64` zeros (runs ≤ 192); a literal stops at two consecutive zeros, so lone zeros stay literal. The decoder stops
  at a full output and requires exactly lsize (`:68-93`), so zero padding up to psize is harmless.

## 5. DMU objects, indirect trees, fills

- **New object** (`dnode_allocate`, `module/zfs/dnode.c:722-809`; `dnode_sync.c:729-742`): `dn_indblkshift` 17 (default
  ibs), `dn_nlevels` 1, `dn_nblkptr` = 1 for an SA bonus (`dnode.c:785-786`) else `min(3, 1 + (DN_SLOTS_TO_BONUSLEN −
  bonuslen) >> 7)` (`:787-790`), `dn_checksum` = `dn_compress` = **0 (inherit)** — SHOULD, an explicit OFF would pin
  OpenZFS's later writes (`dmu.c:2460-2476`); `dn_datablkszsec` 1 (512 B; `zfs_default_bs`, `dnode.c:82`, `:732-735`);
  `dn_flags` bit 0 `USED_BYTES` (makefs sets it always, `makefs/zfs/objset.c:74`). **A free slot is 512 zero bytes**
  — `dnode_allocate` asserts it (`dnode.c:748`); freeing zeroes all `1 + extra` slots (`dnode_sync.c:598`).
- **Slots** (`dnode.c:1540-1559`): `dn_type ≠ 0` → allocated and the next `dn_extra_slots` are interior (never read as
  dnodes; scrub/traverse/zdb step by `extra + 1`). An N-slot dnode needs N free slots inside one 16 KiB block
  (`dnode.c:1636-1651`). Object 0 and ≥ 2^48 invalid. Placement is free (OpenZFS's chunk cursor is in-memory,
  `dmu_object.c:45-224`). A meta-dnode block whose dnodes are all freed becomes a hole with birth T (SHOULD,
  `zio.c:1977-1978`). Syncing a multi-slot dnode activates `large_dnode` for the dataset (`dnode_sync.c:832-838`) —
  MAY never create one; MUST preserve the ones OpenZFS made.
- **Indirection** (`dnode.c:2111-2115`): `epbs = ibs − 7`; levels grow while `nblkptr << (epbs·(levels−1)) ≤ maxblkid`.
  Growing: a new top indirect at level `old_nlevels` takes the old `dn_blkptr[]` as its first entries, `dn_blkptr[0]`
  points at it, data unmoved, **`nlevels` never shrinks** (`dnode_sync.c:43-132`). MUST: indirects are `1 << ibs` lsize,
  every L0 (the last included) is `datablksz` (`dnode_sync.c:744-751`, `dbuf.c:5199-5200`).
- **Fills (MUST)** (`dbuf_write_ready`, `dbuf.c:5027-5084`): data L0 = 1; **dnode-block L0 = number of slots with
  `dn_type ≠ 0`, a multi-slot dnode counted once** (`:5036-5062`); indirect = Σ children; objset root = Σ meta-dnode top
  fills. `dnode_next_offset` prunes by fill (`dnode.c:2594-2606`) — it drives `dmu_object_next` (zdb `-d`, object
  allocation) and `SEEK_DATA`/`SEEK_HOLE` (`zfs_vnops.c:146-156`): a low fill silently hides objects and data. zdb
  `-ddddd` prints "Block pointer fill … does not match" and sets `corruption_found` (`zdb.c:2740-2749`); its
  object-count check is an `ASSERT` (`zdb.c:4329`, `:4445`). ⛔ makefs's meta-dnode L0 fill is `32 − used` / 0
  (`makefs/zfs/objset.c:129-136`) — inverted; do not copy.
- **`dn_used`** (SHOULD, exact is cheap): Σ dsize of the object's non-hole, non-embedded BPs at every level + spill,
  in bytes (`dbuf.c:5004-5006`, `dnode.c:2473-2498`). It feeds `st_blocks` and user accounting (§ 8).
- **Block size** (ZPL): a new file starts at 512 B (`zfs_znode_os.c:623-625`); while the file is one block it grows to
  `min(recordsize, P2ROUNDUP(end, 512))` (`zfs_vnops.c:807-825`); the block size may change only while `maxblkid == 0`
  (`dnode_set_blksz`, `dnode.c:1932-1995`) and is non-power-of-two only then (`dbuf.c:1297-1336`); truncate never
  shrinks it. `indblkshift` changes only while `nlevels == 1`; never touch it on existing objects.
- **Free range** (`dnode_free_range`, `dnode.c:2243-2430`; `dnode_sync_free_range_impl`, `dnode_sync.c:372-441`): zero
  the partial tail of the boundary block as a COW rewrite (MUST — a later extend exposes it); whole blocks become
  birth-T holes and go to the kill path (§ 7.3); all-hole indirects collapse to a birth-T hole; `maxblkid` drops to the
  last kept block; `nlevels` unchanged. Freeing an object frees everything incl. the spill and zeroes its slots.
- **`objset_phys`** (`include/sys/dmu_objset.h:54-95`): rewrite `os_meta_dnode`; preserve `os_type`, **`os_flags`**
  (`dmu_objset.c:1696`), the zero MACs, the ZIL header and the block's lsize (1/2/4 KiB; MAY grow to 4 KiB when
  `project_quota` is enabled, `dmu_objset.c:515-538`); rewrite the special dnodes @1024/@1536/@2048 when § 8 changes them.

## 6. Space: metaslabs, space maps, log space maps

### 6.1 Geometry

From the top-level `vdev_tree`: `metaslab_array`, `metaslab_shift`, `ashift`, `asize` (`include/sys/fs/zfs.h:748-751`;
loaded verbatim, `vdev.c:1011-1020`). **`com.delphix:vdev_zap_top` is in the MOS `config` object, not the label**
(fixture: label lacks it, `zdb -C` shows `vdev_zap_top: 131`, `main.summary` 475-495). `ms_count = asize >> ms_shift`
(truncated, `vdev.c:1620`); metaslab i = `[i << ms_shift, (i+1) << ms_shift)` in DVA-offset space (`metaslab.c:2897-2898`).
**MUST**: never allocate in the tail past `ms_count << ms_shift` — the log replay indexes `vdev_ms[offset >> ms_shift]`
unchecked (`spa_log_spacemap.c:1097`). Fixture main: 263,716,864 B asize, shift 24 → 15 metaslabs of 16 MiB.
`metaslab_array` (`DMU_OT_OBJECT_ARRAY`): u64 at `8·i` = metaslab i's space-map object, **0 = never synced, all free**
(`metaslab.c:2918-2930`); OpenZFS creates the SM object lazily at the metaslab's first sync (`metaslab.c:4302-4327`) —
fixtures have metaslabs with entry 0.

### 6.2 The space-map object (`space_map.c:913-932`; `include/sys/space_map.h:58-83`)

`dn_type` 8 SPACE_MAP, `dn_bonustype` 7, `dn_indblkshift` 14, data blocks 128 KiB with log_spacemap
(`zfs_metaslab_sm_blksz_with_log`, `metaslab.c:74,81`; logs `zfs_log_sm_blksz`, `spa_log_spacemap.c:181`),
**`dn_bonuslen` 320 when spacemap_histogram is enabled ⇒ `dn_nblkptr` 1** (`dnode.c:786-790`). Bonus: `smp_object`
@0 (SHOULD = the object id, `space_map.c:773`), `smp_length` @8 (bytes of entry words), `smp_alloc` @16 (s64, ΣALLOC −
ΣFREE), pad @24, `smp_histogram[32]` @64. ⛔ makefs's `nblkptr = 3` with a 320-byte bonus (`makefs/zfs/vdev.c:328-330,350`)
makes OpenZFS see a V0 map; do not copy.

**Refcount (MUST, no escape)**: every SM object with a 320-byte bonus **and every log space map, whatever its bonus**
counts in `features_for_write["com.delphix:spacemap_histogram"]`; zdb compares and prints "space map refcount mismatch"
→ rc 2 (`zdb.c:1535-1564`, `:8762-8763`); decrementing at 0 is a VERIFY panic (`zfeature.c:430-432`). +1 per object
created, −1 per object destroyed.

### 6.3 Entry encodings (`space_map.h:104-203`)

| Kind | Bits |
|---|---|
| debug | `2<<62 \| action<<60 \| syncpass<<50 \| txg` (action 0 ALLOC / 1 FREE; txg 50 bits); pad word `0x8000000000000000` |
| one-word | `offset<<16 \| type<<15 \| (run−1)` — offset 47 bits, run ≤ 2^15 units, **0 at bit 63** |
| two-word | w0 = `3<<62 \| (run−1)<<24 \| vdev` (run 36 bits, vdev 24); w1 = `type<<63 \| offset` (63 bits) |

Units: `byte = (raw << sm_shift) + sm_start`, `bytes = run << sm_shift` (`space_map.c:167-169`). Metaslab SM:
`sm_start = ms_start`, `sm_shift = ashift`. **Log SM: `sm_start = 0`, size `UINT64_MAX`, `sm_shift = 9`** — absolute
DVA offsets in 512-byte units (`spa_log_spacemap.c:987-994`). **MUST**: a two-word entry never straddles a data block
— pad the last word and continue in the next block (`space_map.c:615-631`; the reader only checks `≤ block_end`,
`:159-161`); never `run = 0`; split long runs (`:633-662`). **MUST (logs)**: every entry two-word with the real vdev id
(0) — a one-word entry decodes to `SM_NO_VDEVID` = 2^24 and the replay dereferences `vdev_lookup_top(2^24)` = NULL
(`spa_log_spacemap.c:1087-1094`). OpenZFS writes two words in metaslab SMs only when spacemap_v2 is **active** and the
entry needs it (`space_map.c:728-734`); readers decode both regardless. Each write is `[dbg ALLOC][allocs][dbg FREE]
[frees]` per metaslab (`metaslab.c:4381-4384`); log entries' debug txg == the log's key txg (`zdb -y` `ASSERT`s it,
`zdb.c:508` — compiled out in release zdb, so it is a format rule, not an oracle). **MUST**: a log entry never spans
two metaslabs (replay applies the run to `vdev_ms[offset >> ms_shift]`, `spa_log_spacemap.c:1097-1122`).

### 6.4 Reconstructing free space — the allocator's truth

Metaslab i's state = its SM applied in file order (ALLOC removes from free / FREE adds; a condensed SM is
`ALLOC(whole) FREE(free segs) …`, `metaslab.c:4005-4012`), **then every log with `txg ≥ U[i]`, ascending, entries for i
only**, where `U[i]` is the metaslab's unflushed txg (§ 6.5). OpenZFS replays into `ms_unflushed_allocs/frees` with
remove-xor-add (`spa_log_spacemap.c:1110-1122`) and applies them after the SM at load (`metaslab.c:2600-2603`); zdb does
the same in ALLOC mode (`zdb.c:6764-6842`). **Consequences, all MUST**: a log ALLOC of an already-allocated range or a
log FREE of a free range is "removing nonexistent segment" / "overlapping" — `zfs_panic_recover` = **kernel panic**
unless `vfs.zfs.recover=1` (`range_tree.c:351,497,534`; `spa_misc.c:1711-1717`); `zdb -y` prints `DOUBLE ALLOC` /
`DOUBLE FREE` (`zdb.c:436-481`). Allocated bytes after import = `smp_alloc + |unflushed allocs| − |unflushed frees|`
(`spa_log_spacemap.c:1251-1261`).

### 6.5 `log_spacemap` on disk (ACTIVE on the fixtures)

1. MOS-dir key `com.delphix:log_spacemap_zap` → a `DMU_OTN_ZAP_METADATA` ZAP created as a **microzap**
   (`zap_create(…, 0, tx)`, `spa_log_spacemap.c:963-977`). Entry name = the txg in **lowercase hex, no prefix**
   (`zap_add_int_key` → `"%llx"`, `zap.c:1245-1251`), value = 1 × u64, the log's object id (`:982-983`). Names are parsed
   with `zfs_strtonum` (`spa_misc.c:1720-1749`) — `0x`/uppercase misparse.
2. One log SM per syncing txg that touches a metaslab or flushes (`spa_generate_syncing_log_sm`, `:951-997`). Its
   `smp_alloc` = net of its entries; histogram never filled; never appended after its txg.
3. Per-metaslab `U[i]` = `metaslab_unflushed_phys_t { u64 msp_unflushed_txg }` at byte `8·i` of the object named by
   vdev-top-ZAP key `com.delphix:ms_unflushed_phys_txgs` (`DMU_OTN_UINT64_METADATA`, 128 KiB blocks;
   `metaslab.c:6327-6353`; `include/sys/metaslab_impl.h:524-542`). Meaning: "changes from txg U on are **not** in this
   metaslab's SM". 0 = not in the log system.
4. **No on-disk log summary** (`spa_log_summary` is in-memory, `include/sys/spa_impl.h:363`).

**Import** (`spa_ld_log_spacemaps`, `spa.c:5546-5557`): read every `U[i]`; enumerate the ZAP; **every metaslab with
`U ≠ 0` needs a log whose txg == U exactly, else the import fails ENOENT** (`spa_log_spacemap.c:1042-1066`); on a
writable import replay every log ascending, skipping entries with `log.txg < U[ms]` (`:1107-1108`). **An entry landing
in a metaslab with `U == 0` dereferences a NULL summary row** (`spa_log_summary_dirty_flushed_metaslab`, `:611-622`,
reached from `:1123-1127`) — MUST never happen.

**How OpenZFS records txg T** (`metaslab_sync`, `metaslab.c:4255-4410`): create the SM object if `ms_sm == NULL`
(write `ms_array[i]`, `:4309-4327`); `U == 0` → `metaslab_unflushed_add` sets U = T (`:4025-4041`); `U ≠ 0` and the
metaslab has no unflushed changes → `metaslab_unflushed_bump` sets U = T (`:4044-4077`); then two `space_map_write`s
into the **log**, with the real vdev id (`:4381-4384`). Flushing (`metaslab_flush`, `:4196-4231`) appends a metaslab's
unflushed trees to **its own SM** (updating `smp_alloc`), sets U = T, and `spa_cleanup_old_sm_logs` destroys logs with
txg < min U (`spa_log_spacemap.c:911-940`). A clean export flushes everything (`spa.c:2060-2094`).

### 6.6 What a foreign writer must do per txg

- **Correct and minimal**: one new log SM for T — object (type 8, bonus 7, bonuslen 320, nblkptr 1, ibs 14), bonus
  `{obj, length, ΣA − ΣF, 0, hist 0}`; ZAP entry `"%llx"(T) → obj`; spacemap_histogram += 1; entries `[dbg ALLOC,1,T]`
  two-word ALLOCs, `[dbg FREE,1,T]` two-word FREEs, 512-byte units, vdev 0, split at metaslab boundaries; ALLOCs and
  FREEs disjoint. **Every metaslab receiving an entry must have `U ≠ 0`** — write `U[i] = T` (COW the U block) for one
  that is 0; create its SM object first if `ms_array[i] == 0` (empty, bonus 320, refcount + 1, write `ms_array[i]`) or
  refuse to allocate there. All MUST. Do not touch metaslab `smp_alloc` (it changes only on flush/condense).
- **Rejected — append to the newest existing log**: debug txg ≠ key txg, wrong txg tags for the rewind rule, a closed
  log is no longer immutable.
- **Wrong while log_spacemap is active — append T's records straight to metaslab SMs**: the load applies the whole SM
  before the logs ≥ U, so a direct FREE of a block allocated by an unflushed log entry replays before that ALLOC →
  "overlapping" panic. Correct only as a *flush* (unflushed changes first, then U = T with log T existing) — which is
  exactly § 6.5's `metaslab_flush`, and the only path for a pool without log_spacemap.
- **Bounding the logs (MAY, but every txg leaves one)**: a log survives until every metaslab's U exceeds it. Without
  flushing, a writer's logs accumulate until OpenZFS imports and flushes (heuristic cap `zfs_unflushed_log_txg_max` =
  1000, in-memory only, `spa_log_spacemap.c:247-273`), and the log ZAP outgrows a microzap at 2048 entries.

### 6.7 Frees, deferral, reuse

OpenZFS: a free in T → `ms_freeing` → `ms_freed` → `ms_defer[T % 2]` → allocatable at T+3 (`metaslab.c:4493-4499`,
`:4571-4651`); allocate-and-free within one txg is never logged (`:5739-5785`). A writer **MUST** free every DVA of a
killed BP at that DVA's asize, never an embedded BP or a hole, never a range that is not allocated, never free and
reallocate a range within one log, never reuse T's frees in T (§ 2.3). Gang, dedup and BRT frees go through § 7.3's
deferral, not the space map.

**Slop (SHOULD, high priority)**: `slop = MAX(MIN(space >> 5, 128 GiB) − MIN(embedded_log, slop/2), MIN(space/2,
128 MiB))` (`spa_misc.c:1966-2000`, `:391-393`). On the 96–256 MiB fixtures **about half the pool is slop**; eating it can
leave OpenZFS unable to sync or delete. `dsl_pool_adjustedsize` subtracts it (`dsl_pool.c:917-947`).

## 7. DSL accounting

### 7.1 The three sizes

**used = dsize** = Σ DVA asize on a disk/mirror vdev (deflate ratio `(1<<17) / (psize_to_asize(128K) >> 9)` = 512,
`vdev.c:2082-2084`; `spa_misc.c:2292-2318`) — all ditto copies counted; embedded = 0; a gang DVA's asize is the whole
tree. **compressed = PSIZE** (0 embedded). **uncompressed = UCSIZE** = PSIZE for metadata (level > 0 or metadata type),
LSIZE for data (`spa.h:549-559`) — every MOS type is metadata, so MOS compressed == uncompressed (`dsl_pool.c:574`).

### 7.2 Born (`dsl_dataset_block_born`, `module/zfs/dsl_dataset.c:139-210`)

`delta = parent_delta(ds, used)` (= used without refreservation; `max(unique + used, R) − max(unique, R)` with one,
`:121-136`); `ds_referenced_bytes` @72, `ds_compressed_bytes` @80, `ds_uncompressed_bytes` @88, `ds_unique_bytes` @96
+= used/psize/ucsize/used (`:168-171`); then `dsl_dir_diduse_transfer_space(dd, delta, psize, ucsize, used, REFRSRV,
HEAD)` (`dsl_dir.c:1616-1663`): the dir's `dd_used_bytes` @40, `dd_compressed_bytes` @48, `dd_uncompressed_bytes` @56
and, with `DD_FLAG_USED_BREAKDOWN` (`dd_flags` @96 bit 0), `dd_used_breakdown[HEAD]` @104; each ancestor gets
`dd_used_bytes += parent_delta(dir, acc)` (reservation-aware, `dsl_dir.c:1155-1162`), comp/uncomp += unchanged,
breakdown `[CHILD]` @120 (or `[CHILD_RSRV]` @128), up to the root. **(review fix — the exact arithmetic,
`dsl_dir.c:1616-1663`)** `diduse_transfer(dd, used, comp, uncomp, tonew, old, new)`: `dd_used_bytes += used`,
comp/uncomp += as given, `bd[old] −= (tonew − used)`, `bd[new] += tonew`; then the parent is called with
`(parent_delta(dd, dd_used_bytes_before, used), comp, uncomp, tonew = used, CHILD_RSRV, CHILD)`. So at the dataset's
dir (`used` = the refreservation-adjusted delta, `tonew` = the full dsize): `HEAD += dsize`, `REFRSRV −= (dsize −
delta)`; at each ancestor: `CHILD += child's delta`, `CHILD_RSRV −= (child's delta − accounted)`. Both slots move
whenever a reservation is involved; "or" is wrong. Breakdown slots: HEAD 0, SNAP 1, CHILD 2,
CHILD_RSRV 3, REFRSRV 4 (`include/sys/dsl_dir.h:58-92`). **Every** BP of the objset tree is born into the dataset —
data, indirects, dnode blocks, the userused ZAP blocks and the **objset root block itself** (`dmu_objset.c:1528-1545`).
MOS births go to `dp_mos_*_delta` and, at the end of `dsl_pool_sync`, to `$MOS` HEAD and the root's CHILD
(`dsl_pool.c:571-580`, `:801-815`). Invariants: Σ breakdown == `dd_used_bytes`; non-clone `bd[HEAD] ==
ds_referenced_bytes` (unsnapshotted) — zdb never cross-checks these (§ 12).

### 7.3 Kill (`dsl_dataset_block_kill`, `dsl_dataset.c:254-376`) — three branches

Let P = `ds_prev_snap_txg` @16. `ds == NULL` (MOS): `dsl_free` + `$MOS` delta (`:266-271`).

- **A. birth > P — dead.** Normal BP: free every DVA (§ 6.7). **Gang, dedup, or possibly-BRT-cloned BP: append it to
  `dp_free_bpobj` (MOS-dir key `free_bpobj`) instead** (`:298-311`) and charge `$FREE` HEAD `+used/+psize/+ucsize`
  (`:327-331`) — OpenZFS's async-destroy frees it later and debits `$FREE` (`dsl_scan.c:3618-3625`, `:3712-3731`,
  `:3818-3840`). This deferral is **how a writer frees gang/dedup/clone blocks without walking gang trees or touching
  the DDT/BRT**, and it is legal for every kill ("lazy free"; OpenZFS uses it for destroyed snapshots,
  `dsl_destroy.c:415-420`) — at the price of space not returning until OpenZFS imports. Then `ds_unique −= used` and
  `dsl_dir_diduse_transfer_space(dd, delta, −psize, −ucsize, −used, REFRSRV, HEAD)` (`:318-325`).
- **B. birth ≤ P — a snapshot still owns it.** **MUST NOT free.** `dsl_deadlist_insert` (§ 7.4); if
  `prev.ds_next_snap_obj == this head` and birth > `prev.ds_prev_snap_txg`, `prev.ds_unique_bytes += used`
  (`:349-357`); if birth > `dd_origin_txg` (always, non-clone) `dsl_dir_transfer_space(dd, used, HEAD → SNAP)` — no change
  to `dd_used_bytes`, no parent propagation (`:358-361`; `dsl_dir.c:1592-1613`). Freeing it instead makes zdb's claim
  through the snapshot abort and, once the space is reused, the snapshot reads corrupt.
- **C. always**: `ds_referenced/compressed/uncompressed −= used/psize/ucsize` (`:366-373`) and
  `dsl_bookmark_block_killed` (bookmarks with `ZBM_FLAG_HAS_FBN`, `dsl_bookmark.c:1511-1548`).

Clones with a livelist (zapified-dir key `com.delphix:livelist`, `dsl_dir.c:272-283`) also append ALLOC/FREE records
(`dsl_dataset.c:197-204`, `:285-292`); zdb fails "livelist is incorrect" (`zdb.c:3273-3319`). REFUSE clones (cost: clones
read-only; `livelist` is only enabled on the fixtures).

### 7.4 Deadlists and bpobjs

**Detection**: every dataset's origin is `$ORIGIN@$ORIGIN` (txg 1, `dsl_pool.c:531-546`, `dsl_dataset.c:1186-1187`,
`:1755-1756`): **no user snapshots ⇔ `ds_prev_snap_txg == 1`**. The fixture root `agnostank` has `@snap1` (cr_txg 18,
`main.summary` 352, 542); its children do not.

`ds_deadlist_obj` @64 is a DEADLIST (50) ZAP with a 320-byte DEADLIST_HDR (51) bonus `{dl_used, dl_comp, dl_uncomp}`
(`include/sys/dsl_deadlist.h:42-47`); verify `doi_type == 50` (a bare BPOBJ is the old format — refuse). Keys = the
entry's `mintxg` in lowercase hex (`dsl_deadlist.c:171`), values = a bpobj object; entry K holds K < birth ≤ next key. A
fresh head has `{"0" → empty_bpobj}`; each snapshot copies keys and adds the old `ds_prev_snap_txg`
(`dsl_dataset.c:1830-1838`).

**Insert** (`dsl_deadlist.c:463-503`): bonus `dl_used += dsize`, `dl_comp += psize`, `dl_uncomp += ucsize`; entry =
the **largest key < birth** (an exact match takes the previous key; none → `zfs_panic_recover`, `:487-498`); if that
entry's bpobj **is** the pool's `empty_bpobj` (MOS-dir key), allocate a new BPOBJ (type 5, bonus BPOBJ_HDR 6 of
**48 bytes** — V2 — unless `livelist` is *active*, then 56; 128 KiB blocks; `bpobj.c:78-95`, `dsl_deadlist.c:417-432`),
`zap_update(hex(K) → new)`, and **decrement `features_for_write["com.delphix:empty_bpobj"]`**; at 0 the key is removed
from the MOS directory and the object freed (`bpobj.c:62-76`) — an under-count is a VERIFY panic on a later decrement
(`zfeature.c:430-433`), and zdb does not check this refcount (`zdb.c:8705-8706`).

**bpobj append** (`bpobj_enqueue`, `bpobj.c:872-941`): store the BP at index `bpo_num_blkptrs` (byte `n·128`, 1024 per
128 KiB block) with **checksum words zeroed unless dedup**, an embedded BP reduced to `blk_prop` + logical birth,
**fill = 0**, FREE bit 0; header `bpo_num_blkptrs` @0 ++, `bpo_bytes` @8 += dsize, and with ≥ 32-byte bonus `bpo_comp`
@16 / `bpo_uncomp` @24 += psize/ucsize (`include/sys/bpobj.h:41-58`). Every new bpobj must be reachable (zdb "MOS object
N (bpobj) leaked", rc 2, `zdb.c:8530-8552`); sums exact (snapshot destroy moves whole key ranges by them,
`dsl_destroy.c:400-424`).

### 7.5 Reservations, quotas

`dd_quota` @64, `dd_reserved` @72; `refquota`/`refreservation` only in `dd_props_zapobj` (`dsl_dataset.c:688-698`).
Reservations change the propagation (`parent_delta`), not validity — implement both or refuse (SHOULD\*). Quota
enforcement is open-context policy (`dsl_dataset_check_quota`, `dsl_dataset.c:4397-4444`; `dsl_dir.c:1199-1259`) —
OpenZFS tolerates over-quota datasets (SHOULD).

## 8. User / group / project accounting (objects −1 / −2 / −3)

Three USERGROUP_USED (39) ZAPs whose dnodes live in `objset_phys` @1024 / @1536 / @2048 (`dmu_objset.c:2109-2124`). Keys
`"%llx"(id)` for bytes and `"obj-%llx"(id)` for objects (`include/sys/dmu.h:329-337`); values one u64; **`zap_increment`
removes a key that reaches 0** (`zap.c:1274-1291`). For every synced non-special dnode with bonus SA (44) or ZNODE (17)
(`zfs_quota.c:48-49`): subtract `DNODE_MIN_SIZE (512) + DN_USED_BYTES(old)` under the old ids **iff the old `dn_flags`
had `USERUSED_ACCOUNTED` (bit 1)**, and 1 from `obj-` iff it had `USEROBJUSED_ACCOUNTED` (bit 3); add with the new
flags/ids if the object still exists (`dmu_objset.c:1919-1969`, `:2009-2025`); `dnode_sync` sets bits 1 and 3 on every
synced dnode of an accounting objset (`dnode_sync.c:703-713`). The project key is updated only when project quota is
enabled on the objset (`dmu_objset.c:1812-1818`). Ids are read at **fixed offsets after the SA header**: uid +24, gid
+32, flags +48, projid +128 iff `flags & ZFS_PROJID` (`0x0000800000000000`) (`zfs_quota.c:91-105`;
`include/sys/zfs_sa.h:86-93`). **Nothing checks these** — zdb only dumps objects −1/−2/−3 (`zdb.c:4406-4417`), scrub and
import read checksums — and a skipped delta is permanent: OpenZFS later nets (new − old-as-found), freed objects stay
charged, and a key can wrap negative (only exactly 0 removes it). Clearing `os_flags` `*_COMPLETE` (`dmu_objset.h:63-65`)
triggers `dmu_objset_*_upgrade` on the next read-write own (`dmu_objset.c:846-853`), which only re-dirties live dnodes
(`:2326-2371`) — **it is not a rebuild and repairs nothing**. Maintaining exact deltas is the only correct route.

## 9. ZAP mutation

**Microzap** (`include/sys/zap_impl.h:48-67`; `module/zfs/zap_micro.c`): add (`mzap_addent`, `:1455-1496`) into any free
64-byte slot, zeroed first: `mze_value` @0, `mze_cd` @8 = the **lowest cd unused by entries with the same 28-bit hash**
(`:447-472`; makefs's globally unique counter is also legal, `makefs/zfs/zap.c:219-226`), `mze_name` @14 NUL-terminated.
**Upgrade to fat** when the value is not one u64, `strlen(name) ≥ 50`, or too many same-hash entries (`:1510-1519`,
`:478-509`). **Growth**: when full on an add, the block grows **by 512 bytes** (`dmu_object_set_blocksize`, `:672-690`)
until `zap_micro_max_size` (128 KiB), then upgrades; past 128 KiB needs `large_microzap` (`:690-712`) — MUST NOT. Remove =
zero the entry; never shrinks. A new ZPL directory is a 512-byte microzap: header `mz_block_type` `ZBT_MICRO`, **non-zero
odd `mz_salt`** (`:845-849`, asserted `:124`), `mz_normflags`.

**Fat ZAP** (`module/zfs/zap.c`, `zap_leaf.c`; geometry from the object's own block size — makefs uses 128 KiB,
`makefs/zfs/zap.c:376`): leaf header 48 B (`lh_block_type` @0, `lh_pad1` @8 = 0, `lh_prefix` @16, `lh_magic` @24,
`lh_nfree` @28, `lh_nentries` @30, `lh_prefix_len` @32, `lh_freelist` @34, `lh_flags` @36 — `ZLF_ENTRIES_CDSORTED` only
when `zap_normflags ≠ 0`); `l_hash[2^(bs−5)]` u16 @48; 24-byte chunks, `NUMCHUNKS = (2^bs − 2·2^(bs−5))/24 − 2` = **638
at 16 KiB** (`include/sys/zap_leaf.h:50-126`). Free chunk = type 253, `lf_next` @22, 21 pad bytes zeroed
(`zap_leaf.c:193-206`). **Create** (`zap_entry_create`, `:592-676`): needs `1 + ceil((namelen+1)/21) + ceil(intsize·n/21)`
chunks (EAGAIN → split); cd = lowest unused among entries with the **same full hash** in the bucket chain (`:622-637`);
entry chunk (252) then name array then value array (251, `la_next` @22, **values big-endian**, name incl. NUL,
`:213-250`); insert in the bucket chain **sorted by cd** (`:727-747`); `lh_nentries++`, header `zap_num_entries`
@72 ++ (`zap.c:399-406`). **Remove** (`:571-589`): unlink, free value, name, entry; counts −1; leaf merge is MAY
(`zap_shrink`, `zap.c:1542ff`). **Split** (`zap_expand_leaf`, `zap.c:710-797`; `zap_leaf_split`, `zap_leaf.c:777-815`):
grow the pointer table first if `prefix_len == zt_shift`; new leaf at `zap_freeblk++`, `zap_num_leafs++`; old prefix
`<<= 1`, new = old | 1, both `prefix_len + 1`; move entries whose hash bit `63 − old_len` is set; repoint table entries
`[sibling, sibling + 2^d)`. Invariant: leaf (p, k) owns table indices `[p << (zt_shift−k), (p+1) << (zt_shift−k))`
(`zap.c:703-705`). **Pointer table**: embedded in block 0's second half (u64 index `2^(bs−4) + i`) until it outgrows it;
moving out writes each entry twice into a new block (`zap.c:350-396`); doubling an external table is incremental across
txgs with `zt_nextblk`/`zt_blks_copied` and dual writes (`:177-292`) — MUST handle a mid-grow ZAP or refuse it.
**Upgrade** (`mzap_upgrade`/`fzap_upgrade`, `zap_micro.c:773-818`, `zap.c:110-158`): block size 16 KiB; header
`ZBT_HEADER`, magic `0x2F52AB2AB`, `zt_shift = 10`, `zap_freeblk = 2`, `num_leafs = 1`, **`zap_salt = mz_salt`**,
normflags copied, flags 0; all 1024 embedded table slots = 1; block 1 a fresh leaf; re-add every micro entry **with its
own cd**. MUST: `zap_num_entries` exact (`sa_setup` and `zap_count` rely on it), `le_hash` = the 28-bit hash in the top
bits, table coverage exact. `zap_flags ≠ 0` (HASH64, UINT64_KEY, PRE_HASHED) changes hash width — ZPL never sets them;
refuse.

## 10. ZPL mutation (FreeBSD OpenZFS, `module/os/freebsd/zfs/`)

**Gates** (refuse by name): ZPL `VERSION < 5` (pre-SA; `zfs_znode.h:126`); objects with `dn_bonustype == 17` inside a
v5 dataset; `normalization ≠ 0` or `casesensitivity ≠ 0` (the ZAP hashes the normalised/upper-cased name,
`zap_micro.c:299-316`; `zfs_vfsops.c:829-855`) or a target ZAP with normflags; names ≥ 256 bytes (`longname`,
`zfs_vnops_os.c:1007-1012`); `utf8only=1` needs valid UTF-8 (`:3629-3633`, SHOULD).

**Create** (`zfs_mknode`, `zfs_znode_os.c:556-842`): a directory is `zap_create_norm_dnsize(…, DIRECTORY_CONTENTS 20,
SA 44, …)` → 512-byte microzap (`:613-615`); a file/symlink is `PLAIN_FILE_CONTENTS 19`, block 512 (`:623-625`); dnode
size from `dnodesize` (legacy 512 / auto 1024, `dmu_objset.c:316-340`) — one slot is always legal. **SA bulk order**
(`:739-799`): `MODE SIZE GEN UID GID PARENT FLAGS ATIME MTIME CTIME CRTIME LINKS [PROJID] [RDEV] DACL_COUNT DACL_ACES`,
symlinks append `SYMLINK` last (`sa.c:2042-2047`). **MUST keep that prefix**: quota ids are read at fixed offsets
(`zfs_sa.h:86-93`, `zfs_quota.c:91-105`), so `PROJID` sits at hdr+128 whenever `ZFS_PROJID` is set. Attribute numbers
**by name from REGISTRY** (legacy 0–15 fixed, `sa.c:183-200`; later ones in table order, typically DACL_COUNT 16,
SYMLINK 17, DACL_ACES 19, DXATTR 20, PROJID 21) — never hard-coded. **Values**: MODE `S_IFREG|perm` etc.; SIZE dir 2,
file 0, symlink = target length; **GEN = the creating txg, MUST ≠ 0** (`:481`, `:587`); UID caller, GID = parent's
(`zfs_acl.c:1657-1679`); PARENT; times `{sec, nsec}`; LINKS final file 1 / dir 2 / symlink 1 (mknode 0/1 then
`zfs_link_create` +1); FLAGS = `ZFS_ARCHIVE|ZFS_AV_MODIFIED` + `ZFS_PROJID` (VREG/VDIR when project quota is enabled) +
`ZFS_ACL_TRIVIAL` (+ `ZFS_ACL_AUTO_INHERIT` for dirs) + `ZFS_NO_EXECS_DENIED` iff all three classes have x
(`:649-692`; `zfs_acl.c:1036-1044`): 0644 file `0x0000840800000004`, 0755 dir `0x0000840800000144`. **Trivial NFSv4
ACL** (`zfs_acl_chmod`, `zfs_acl.c:1343-1440`): 8-byte `zfs_ace_hdr_t {u16 type, u16 flags, u32 mask}`
(`include/sys/zfs_acl.h:68-72`), optional `owner@ ALLOW/DENY`, `group@ DENY`, then always `owner@` (flags 0x1000),
`group@` (0x2040), `everyone@` (0x4000) ALLOW: 0644 → masks 0x1E019F / 0x120089 / 0x120089. MUST write one — no DACL
attributes makes every FreeBSD access check fail (`zfs_acl.c:380-388`). makefs writes the three-ACE form
(`makefs/zfs/fs.c:434-476`). **SA header** (`sa.c:660-812`): `sa_magic` 0x2F505A, `sa_layout_info = layout |
(hdrsize/8) << 10`, `sa_lengths[]` for variable attributes; hdrsize 8 (file/dir, one variable attr) or 16 (symlink);
attributes 8-aligned; `dn_bonuslen` = 176 for a 0644 file with PROJID, 168 without, `176 + len` for a symlink — targets
≤ 144 bytes fit a 512-byte dnode; longer ones spill. **Layouts** (`sa_find_layout`, `sa.c:463-490`): reuse an existing
LAYOUTS entry with the identical attribute array (SHOULD); a new one is number `count + 2` (0 and 1 are synthesised,
`sa.c:1099-1107`), key decimal, value BE u16 array in the fat LAYOUTS ZAP, **in the same txg as its first user**
(`sa.c:1780-1788`), `zap_num_entries` exact (`sa.c:1047-1057`). Same-length updates are in place in whichever buffer
holds the attribute (`sa.c:378-385`) — safe on spill objects; relayout of a spilled object: refuse.

**Directory entry** = `obj | IFTODT(mode) << 60` (DT_REG 8, DT_DIR 4, DT_LNK 10; `zfs_dir.c:566-574`). **link_create**
(`zfs_dir.c:580-671`): child LINKS++ (unless renaming), `zap_add`, child PARENT := dir, CTIME (unless new); dir **SIZE
+= 1**, **LINKS += is_dir**, MTIME = CTIME = now, FLAGS |= ARCHIVE|AV_MODIFIED. **link_destroy** (`:725-809`): a dir must
be empty — **`zfs_dirempty` is `SIZE == 2`** (`:815-818`); `zap_remove`; `--links == is_dir` → links 0, unlinked; a
count ≤ is_dir before the decrement is `zfs_panic_recover` (`:756-762`) — **MUST keep link counts exact**; dir SIZE −1,
LINKS −is_dir. **rename** (`zfs_vnops_os.c:3316-3543`): types must match, `zfs_rename_check` walks PARENT from the
target dir to the root and refuses EINVAL on meeting the source (`:3200-3247`) — MUST, else a cycle zdb flags; a
directory's PARENT moves; target replaced via link_destroy. zdb `-ddddd` (review fix: five d, gated `dump_opt['d'] > 4`) walks every znode's PARENT chain and counts
failures as "potentially leaked objects" unless the object is in `DELETE_QUEUE` (`zfs_znode.c:99-259`;
`zdb.c:3790-3798`). **DELETE_QUEUE** (master key, UNLINKED_SET 22 ZAP): entries `"%llx"(obj) → obj`; drained only at a
read-write mount (`zfs_dir.c:288-357`, `:429-564`) — `VERIFY(zap_remove_int == 0)` panics on a malformed name
(`:539-540`). Freeing immediately in the unlink txg and leaving the queue untouched is equally valid.

## 11. What the prior art does, and where AGNOS departs

| Concern | GRUB / U-Boot / FreeBSD loader | FreeBSD `makefs -t zfs` | OpenZFS 2.4.2 | **AGNOS 1.57.12** |
|---|---|---|---|---|
| Writes | none (loader: label boot-env only) | a whole new pool, offline | everything | file-level verbs on an **existing** pool |
| Txg | — | one, `TXG = 4`, `ub_txg = 8` to dodge load-verify (`makefs/zfs.c:629-639`) | open/quiescing/syncing, sync thread every 5 s | `T0 + 1, +1…`; one txg per namespace op, `write()`s coalesced per fd until close/sync/threshold (design § b) |
| Fixed point | — | allocate everything, then encode SMs | sync passes, in-place rewrite of T-born blocks | plan all allocations, then encode the log; log-path MOS blocks uncompressed (MAY: reserved-size ZLE + re-plan) |
| Uberblock | — | every slot of every label, timestamp 0 | one slot `txg % N`, 4 labels, flush before/after | OpenZFS rule; `ub_version`/`guid_sum`/`reflow` copied |
| Labels | — | written whole, once, EXPORTED, no hostid | rewritten two-phase when config dirty | **never written**; EXPORTED pools only (departure: no ownership flip) |
| Space record | — | full metaslab SMs, two-word ALLOC, no debug words | log SM per txg + metaslab flushes | log SM per txg in OpenZFS's exact format; flush/destroy old logs as a later bite |
| Allocator | — | bitmap of an empty disk, pow2-aligned first-fit, never frees | weighted metaslabs, range trees, 2-txg defer | per-metaslab bitmap rebuilt from SM + logs, first-fit; **frees never reused within a boot** |
| Frees | — | none | free / deadlist / `free_bpobj` (gang, dedup, BRT) | the same three branches |
| Compression | — | off | properties; metadata lz4 | data OFF (zero block → hole when compression ≠ off), metadata ZLE (departure, legal) |
| Checksum | — | fletcher4 | properties; metadata dataset-or-fletcher4 | OpenZFS's choice where agnos has the algorithm and no activation is needed, else fletcher4 |
| Copies | — | 1 | MOS 3, metadata copies+1, data `copies` | OpenZFS |
| Gang / embedded | — | never | on allocation failure / small compressible L0 | never created (ENOSPC first); killed correctly |
| Snapshots | — | none | deadlists | deadlist insert; clones refused |
| User/group/project | — | absent (`os_flags` 0) | deltas at sync | deltas at commit |
| ZAP | — | one-shot build; never grows the table | full | micro add/remove/grow, fat add/remove/split/upgrade, embedded→external table; external doubling refused |
| SA | — | own registry, layouts 2/3 | full | REGISTRY numbers by name, existing layout reused, new LAYOUTS entry if needed; no spill creation |
| ZIL | not replayed | zero header | claim + replay | never written; header copied; `REPLAY_NEEDED` dataset refused |
| Ownership | — | EXPORTED, no hostid | ACTIVE + hostid + MMP | EXPORTED only, labels untouched; ACTIVE/multihost refused |
| Mirror / raidz | read any child / parity | — | all | refused for write |
| Normalisation | — | none | Unicode tables | refused |

## 12. Oracle and gates

**The oracle is OpenZFS itself** in the existing FreeBSD 15.1 guest (`scripts/tool/zfs-fixture.sh`), never agnos
reading its own output. What each tool actually checks, and how — read before trusting a green:

- **`zpool import`** (no `-f`): label/ub selection, guid sum, `spa_ld_log_spacemaps` (§ 6.5 ENOENT / NULL rules), and
  `spa_load_verify` — metadata born in the last three txgs re-checksummed (§ 2.3). Space-map damage on a **writable**
  import is a FreeBSD **kernel panic** (`zfs_panic_recover`), so userland zdb runs first. **(review fix)** A
  *read-only* import proves almost nothing about space: it never opens the metaslab space maps
  (`metaslab.c:2918-2919`; only zdb sets `spa_read_spacemaps`, `spa.c:1778`, `zdb.c:9749`) and returns before reading
  the log data (`spa_log_spacemap.c:1141-1142`) — only the log-ZAP/`U[i]` ENOENT check runs — and its
  `zpool get allocated` reads 0 (fixture `main.summary` 33). Never take *allocated* from it.
- **`zdb -m`** prints each SM's `smp_alloc` but checks it against the entries ("INCONSISTENT") only at `-mmmm` /
  `-dddddd` (`zdb.c:1582-1583`, `:1669-1673`), and prints rather than failing — grep it. A log's `smp_alloc` is read by
  nothing else (OpenZFS and zdb sum log entries, `spa_log_spacemap.c:1251-1261`, `zdb.c:6725-6749`). (review fix)
- **`zdb -bcc`**: every BP claimed with `VERIFY0(zio_claim)` → a double reference / reference to free space **aborts**
  (`zdb.c:6300-6302`); leftovers print "leaked space:" and `block traversal size X != alloc Y` (`:7090-7117`,
  `:7371-7397`); success prints "No leaks (block sum matches space maps exactly)" (`:7380-7383`). **Exit status stays 0
  for ordinary leaks** — the harness must grep. `-c`/`-cc` checksum metadata/all, rc 3 on error (`:6318-6337`).
- **`zdb -d`**: per-dataset feature refcounts ("feature refcount mismatch", rc 2, `:8705-8753`), MOS object leaks
  ("MOS object N (type) leaked", `:8418-8556`); **every run** checks the spacemap_histogram refcount (`:1541-1564`).
- **`zdb -y`**: replays every metaslab SM and the logs ≥ U per metaslab and prints `DOUBLE ALLOC` / `DOUBLE FREE`
  (`:436-481`, `:617-670`).
- **`zdb -ddddd`**: indirect fill mismatches, BP type/level mismatches → `corruption_found` (`:2683-2749`).
- **Compiled out in release zdb** (`ASSERT`, `lib/libspl/include/assert.h:226-251`): object count == root fill
  (`:4329`, `:4445`), log debug txg == key (`:508`). The harness re-checks the object count itself (count `-dd` lines vs
  the header's "N objects").
- **zdb never checks** `dd_used`, `ds_referenced`, `$MOS`, userused, dir SIZE/LINKS (only PARENT reachability, `-ddddd` — review fix).
  Those are proven by: `zfs destroy` + `zpool wait -t free` + **`zpool get freeing,leaked` both 0** (a wrong
  `dd_used` lands in `$FREE`/`$LEAK`, `dsl_destroy.c:990-1007`, `dsl_scan.c:3905-3931`); `Δ zpool allocated == Δ root
  used`; `zfs userspace/groupspace/projectspace` vs a host recount; FreeBSD `rmdir` of agnos directories.
- **`zpool scrub`**: every block's checksum, "repaired 0B … with 0 errors". Catches overwritten live blocks, not
  space-map errors.
- **Round trip**: OpenZFS writes, frees and snapshots on top of agnos's state, exports, and zdb runs again — export
  flushes agnos's log entries into metaslab SMs (§ 6.5), proving them through OpenZFS's own `metaslab_flush`.
- **Rewind**: `zdb -t T−1` / `-t T−2` must be as clean as T (`zdb.c:9629-9636`) — proves no in-place write and the
  defer rule.

## 13. Falsification rubric

- **PASS** = after agnos's writes and a clean agnos shutdown: `zpool import` without `-f`; `zdb -bcc -d -y` prints
  "No leaks …" and no "leaked", "DOUBLE", "mismatch", "corruption" line and does not abort; the same at `-t T−1` and
  `-t T−2`; `zpool scrub` 0 errors; the post-write manifest equals the expected manifest byte for byte; `freeing` and
  `leaked` are 0 after destroying every agnos-written leaf dataset; userspace matches a recount; OpenZFS's own
  writes/frees/snapshot on top succeed and leave zdb clean; agnos reads OpenZFS's round-trip result exactly; images
  refused for write are byte-identical before and after.
- **FALSIFIED / rethink** =
  - zdb **abort in `zio_claim`** → a reachable DVA not allocated: a missing log ALLOC, a wrong metaslab split, an
    in-session reuse of a freed range (→ § 6.6 / § 6.7);
  - **"leaked space"** / `traversal != alloc` → a free not logged, a deadlisted block also freed, or an `smp_alloc` off
    (→ § 6.6, § 7.3);
  - **FreeBSD panic "removing nonexistent segment" / "overlapping"** on import or on OpenZFS's `rm` of an agnos file →
    the log replay order or `U[i]` (→ § 6.4–6.5);
  - import **ENOENT** "could not find log spacemap" → a metaslab with `U` naming no log (→ § 6.5);
  - "space map refcount mismatch" / "feature refcount mismatch" → § 6.2 / § 4 activation;
  - fill or type/level mismatch → § 5 / § 4;
  - checksum errors in scrub or import load-verify → BP checksum coverage, ZLE framing or the eck verifier offset
    (→ § 4, § 2.1);
  - `freeing`/`leaked` ≠ 0 after destroy → DSL deltas (→ § 7.2–7.3);
  - FreeBSD `rmdir` refuses an empty agnos dir, or "potentially leaked objects" → dir SIZE/LINKS/PARENT (→ § 10);
  - zdb clean at T but not at T−1 → an in-place write or a same-txg reuse (→ § 2.3).

## 14. References

OpenZFS 2.4.2 (`zfs-2.4.2-1-FreeBSD_g6330a45b0`): the files in § 0; `cmd/zdb/zdb.c`, `cmd/zpool/zpool_main.c`,
`lib/libzutil/zutil_import.c`. FreeBSD `usr.sbin/makefs/zfs.c`, `usr.sbin/makefs/zfs/{vdev,objset,dsl,zap,fs}.c`,
`usr.sbin/makefs/tests/makefs_zfs_tests.sh` (runs `zdb -mmm -ddddd` and import — never `-b`/`-bcc` or scrub, so makefs
is a layout reference, not a validity proof). zpool-features(7), zdb(8). AGNOS: [`zfs-prior-art.md`](zfs-prior-art.md)
(read), [`ext2-ext4-write-prior-art.md`](ext2-ext4-write-prior-art.md), `kernel/core/{zfs,zfs_codec,vfs,block}.cyr`,
`docs/architecture/zfs-read-only.md`, the fixture recipe `scripts/tool/zfs-fixture{,-guest}.sh`.
