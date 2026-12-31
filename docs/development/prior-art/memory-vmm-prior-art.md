# Memory / VMM prior art — huge pages, mmap arenas, munmap, W^X

Consolidates `mmap-prior-art.md` (agnosticos) + `mmap-arena-full-lift.md` (agnos). No iron `.txt` captures exist for this topic; every result below is QEMU or hermetic-selftest gated.

## TRUE

### The constraint everything else follows from

AGNOS user memory is **2 MB huge pages ONLY** — there is no 4 KB PT level for user mappings. `proc_map_page` writes a PD entry as `phys | 0x87` (present/RW/user/PS) — `proc.cyr:904` (kernel PD) and `:912` (KPTI user PD). The PMM is a **4 KB-page bitmap**.
Consequence: the smallest mapping is one 2 MB huge page, so **`mmap(4096)` returns a 2 MB region**. This is inherent to the VMM, **not a v1 shortcut**.

### ⛔ The latent aliasing hazard that forced a real 2 MB allocator

The pre-existing ELF-loader / stack idiom calls `pmm_alloc()` for **ONE 4 KB page**, then `proc_map_page` maps the **enclosing 2 MB region** as a huge page. The other **511 pages stay marked free** in the PMM and are eligible for re-handout — aliasing the same physical 2 MB. ELF and stack get away with it because their allocation is sequential and boot-time; a repeatedly-called `mmap` would not. Hence `pmm_alloc_2mb`.

`pmm_alloc_2mb()` scans the bitmap for **512 contiguous free 4 KB pages aligned to a 2 MB boundary**, marks all used, returns the 2 MB-aligned base (0 on failure). `pmm_free_2mb(addr)` clears all 512; it validates alignment + range and refuses the kernel region, so a malformed `phys` is a safe no-op.

### ABI

| Syscall | Num | Notes |
|---|---|---|
| `mmap(length)` | **27** | anonymous, zero-filled, 2 MB-granular. Slot **26 was already taken by `write_boot_checkpoint(byte)`**, a diagnostic added during iron-boot bring-up. |
| `munmap(addr, length)` | **28** | returns 0 / -1. |

v1 honors `length` only; `addr`/`prot`/`flags`/`fd`/`offset` are accepted-and-ignored (always anonymous, R/W/U). `length` rounds up to a 2 MB multiple. Multi-chunk mappings are vaddr-contiguous; their physical 2 MB regions need not be. Low-arena chunks are identity-mapped for kernel access via `vmm_map(phys, phys, 0x83)` before the zero-fill; the caller's address space is `proc_get_cr3(proc_current)`.

**The CVE-2026-31431 immunity anchor is the ABSENCE of the AF_ALG / socket / `splice` surface — NOT a raw syscall-table-size invariant.** Adding a pure memory syscall does not affect it.

### The two arenas

| | Low arena | High arena (1.50.2+) |
|---|---|---|
| Base | `0x10000000` (256 MB) | `USER_HIMMAP_BASE = 0x2000000000` (128 GB) |
| Range | ceiling `0x40000000` (1 GB) | `[128 GB, 512 GB)` |
| Slots | PD slots **128..511**, ~768 MB usable | per-process **PDPT[128..511]** |
| Step | +2 MB per huge page | +2 MB per huge page |

Low-arena placement was chosen because **code sits at ~2–34 MB and per-pid stacks at `0x800000 + pid*0x400000`**, so 256 MB–1 GB is clear. Single sanity cap on the high side: `length <= 64 GB`.

PDPT map (per-process CR3 = own PML4 + own PDPT copied from kernel `0x2000` + own 0–1 GB PD):

| PDPT | VA | Use |
|---|---|---|
| [0..3] | 0–4 GB | kernel identity + the 0–1 GB PD + device BARs + framebuffer |
| [8..71] | 8–72 GB | direct-map, `DIRECTMAP_BASE = 8 GB + phys` (the bitmap caps RAM at 64 GB → tops at [71]) |
| [128..511] | 128–512 GB | high user arena |

**PDPT[128..511] being kernel-zero is LOAD-BEARING**: a present entry there is unambiguously a per-process arena PD, so teardown can free it without risk of touching a shared kernel PD. (PDPT[4..7] = 4–8 GB is also free but yields only 4 GB before the direct-map begins; the 128 GB base gives 384 GB of arena plus a clean teardown boundary.)

**The direct-map matters ONLY for the kernel's zero-fill** of a freshly-allocated high region via `pmm_kva_for_access(phys)`, run under the caller's per-proc CR3 (which inherits PDPT[8..] from the kernel). Ring-3 reaches user pages through the high VA → per-proc PD → phys and needs **no direct-map**.

### munmap

Validate 2 MB alignment and containment; walk `PML4→PDPT→PD` once (the whole low arena is under one PD). Per 2 MB region: read the PDE, and if present recover `phys`, `proc_unmap_page` (clears the entry in **both** the kernel and the KPTI user PD), **`invlpg` the vaddr, THEN `pmm_free_2mb`**.

⛔ **The `invlpg` must land after clearing the PDE and before the free** — otherwise the live process keeps a stale TLB entry into now-freed physical, i.e. a **use-after-free**. `invlpg` flushes the kernel-CR3 entry; the KPTI CR3 switch on syscall-return flushes the user side.

Idempotent (a not-present entry is skipped — no double-free). **LIFO vaddr reclaim**: the cursor rewinds when `addr + len == cursor`. Non-top frees release physical but leave a vaddr hole.

**Why this is the literal inverse of the bump `mmap` and NOT a general range operation:** Linux's `do_munmap` is heavyweight because of the **VMA red–black tree** (`vm_area_struct` per address space) supporting mid-mapping splits, neighbour merges, and multi-VMA unmaps. **AGNOS has NO VMA layer — a mapping's only record is the PD entry itself.**

### W^X (1.50.5 / 1.50.6)

`proc_map_page_nx` backs the low arena and `proc_map_page_hi` NX's the high arena, while ELF code stays executable on `proc_map_page`. Every arena-PDE physical-address extraction uses the **bit-63-safe mask `0x000FFFFFFFE00000`** (bits 21–51), not `0xFFFF...E00000`.

⛔ **Segment-level W^X is MOOT for now**: cyrius/cyrld emits **ONE RWE `PT_LOAD` per binary** with code and data packed together, so `PF_X`-aware mapping changes nothing until cyrius emits separate RX/RW segments. The `PF_X` mechanism is future-proofing; **the NX user stack at `0x3FC00000` is the live win**. The remaining W^X surface is a cyrius-side change, out of agnos scope.

### Measured results

- **1.50.2 high-arena end-to-end**: **1.026 GB contiguous (513 × 2 MB) spanning PDPT[128] and [129]; free-count drops by 513 and teardown restores it fully**, at `qemu -m 4G` — `mmap-himem-e2e: >1GB map+free PASS`. `check.sh` 11/11, `agnsh-smoke` + 8G boot-to-prompt unaffected.
- Gates: `mmap: pmm2mb PASS` · `munmap: pmm-reuse PASS` (alloc→free→alloc restores the free count) · `mmap-himem: chain PASS` (asserts NX) · `mmap-himunmap: PASS` · `mmap-himem-perproc: PASS` · `exec-smoke` 15/15.
- Ship points: `mmap` 1.35.3 · `munmap` 1.35.4 · high arena + teardown 1.50.2 · high-range `sys_munmap` (`proc_unmap_2mb_hi`) 1.50.3 · per-process cursor (`proc_himmap_next[16]` + `himmap_reserve(pid,len)`) 1.50.4 · NX arena 1.50.5 · PF_X + NX stack 1.50.6.
- `proc_free_address_space` sweeps per-proc PDPT[128..511], freeing each present+user arena PD's 2 MB pages and the PD page. **Teardown was mandatory before wiring shipped** — without it every proc touching the high arena leaks its PDs and pages on exit. The 4 KB `pmm_alloc` for the on-demand PD stays ≤256 MB (identity-mapped); only the 2 MB user data pages go high.

### ⛔ DELIBERATE DEAD CODE — do not "fix"

`sys_mmap` pre-counts free 2 MB regions (`pmm_count_2mb_free() < npages → 0`, `proc.cyr:1183`) **before** the allocation loop, so a mid-loop `pmm_alloc_2mb == 0` is **unreachable in the single-core model** and the partial-rollback path is dead today. Left as-is and flagged for the **SMP arc, which must make the count→alloc pair atomic**. Writing a speculative rollback now would be untestable dead code.

Related failure of that same pre-count, root-caused in QEMU 2026-06-29 (`iron-nuc-zen-log.md:4183`): agnsh `#PF`'d (`CR2=0`, `e=0x7`) right after its banner because its first heap `alloc` → `mmap`#27 returned **0**. The RAM-backed PMM bitmap lives at phys **`0x400000`** and was reached by its *identity* VA — but `0x400000` is the FIXED ring-3 code VA (`PD[2]`) that **every per-proc CR3 overrides**, and a syscall runs under the *caller's* CR3, so `pmm_count_2mb_free()` read agnsh's ELF **code** (~40% of bits set → "0 free 2 MB regions").

## FALSIFIED / SUPERSEDED

| Claim | Killed by |
|---|---|
| "2 MB granularity is a v1 shortcut." | It is inherent to the VMM — there is no 4 KB PT level for user mappings at all. |
| "The high PDEs are `0x87` (user, **executable**; no NX) — mirrors the low arena, not a regression." | Superseded at **1.50.5**: both arenas are now NX (`proc_map_page_nx` / `proc_map_page_hi`). |
| "`PF_X`-aware ELF mapping delivers segment-level W^X." | cyrius/cyrld emits ONE RWE `PT_LOAD` per binary — code and data are packed together, so the distinction has nothing to bite on (1.50.6). |
| "The immunity argument is anchored on the syscall-table size, so adding syscall 27 weakens it." | The anchor is the *absence of the AF_ALG / socket / splice surface*; a pure memory syscall does not add it. |
| "The partial-rollback path in `sys_mmap` is live error handling." | The pre-count makes mid-loop allocation failure unreachable single-core. It is dead code by construction. |
| Global `himmap_next_vaddr` (1.50.2 shipped one, arguing 384 GB + LIFO made exhaustion remote). | Superseded at **1.50.4** by a per-process cursor; each proc gets its own `[128 GB, 512 GB)`. |

## OPEN

- **4 KB-granular `mmap` / partial-region `munmap`** — needs a 4 KB user-paging level (a PT layer under the PDs). A large VMM arc; also unblocks finer KPTI.
- **File-backed `mmap`** (`MAP_SHARED`/`MAP_PRIVATE` over an fd) — needs the VFS page cache.
- **`MAP_FIXED` / placement hints / `mremap`** — anonymous bump allocator only.
- **Retrofitting ELF/stack onto `pmm_alloc_2mb`** — would close the pre-existing aliasing hazard project-wide. Deliberately not bundled with the mmap work.
- **vaddr free-list** — reclaim non-top holes in the bump arena. Only worth it if a consumer shows real fragmentation.
- **Iron burn (bite 1c)** — the >1 GB map+free is QEMU-proven only; a per-proc-CR3 page-table change is iron-gated.
- **Ring-3 userland >1 GB program — DEFERRED** (user, 2026-06-29): nothing in the cyrius ecosystem demands >1 GB RAM yet; desktop is the natural trigger. The kernel mechanism is proven via `MMAP_HIMEM_E2E_SELFTEST`.
- **SMP**: make `pmm_count_2mb_free()` → `pmm_alloc_2mb()` atomic.
