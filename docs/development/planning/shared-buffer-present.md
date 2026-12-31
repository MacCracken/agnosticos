# Shared-Buffer Present — Desktop Arc (Option A)

> **HISTORICAL (2026-12-10).** All five bites are done. Bites 1–3 and the bite-5 cuts shipped 2026-07-09
> (setu 0.3.1, agnos 1.53.9). Bite 4's July green was void (see below); the agnos runtime proof came later,
> un-rigged, on iron: client windows on archaemenid's panel 2026-08-03 over the CPU blit path (agnos 1.56.35,
> control channel still TCP loopback:7700), on the `#97` channel band 2026-08-07 (1.56.41 kernel) with their
> surfaces composited on the GPU (`AE-6`), and every frame layer on the GPU from 2026-08-08 (`AE-9`). On
> agnos today the client names its buffer by id over the `#97` channel band — `anu` below was the band's
> dropped working name — using the GPU-visible `#86` slot, else `#71` (setu `src/buf.cyr`). Current state:
> aethersafha
> [`docs/development/state.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/state.md).
> The body is the July plan, kept as the record.

> ⛔ **TRANSPORT PREMISE RETIRED 2026-08-03.** Everything in this doc that describes the setu
> **control channel** assumes TCP on loopback:7700. That premise is **wrong** and is being removed.
> The replacement is the agnos socket (`anu`) — agnos
> [`planning/ipc.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/planning/ipc.md)
> §9 (design) and §10 (the removal inventory). The retirement is an **architectural** ruling — TCP is
> the wrong primitive for local display IPC — not a verdict that it could never work.
> ⛔ **No "on agnos" result *in this doc* is valid.** Every one came from a kernel built with the
> `AETHERSAFHA_SETU_SELFTEST` hook, which assigned `net_ip = 0x7F000001` before launching the
> compositor. agnos puts `net_ip` in a SYN's SOURCE address, so a client dialling `127.0.0.1` got its
> SYN-ACK addressed to `net_ip` and `tcp_find_conn` never matched — **unless** the selftest had made
> src == dst == 127.0.0.1. **Before the kernel's `net_src_for` (agnos 1.56.34) the compositor↔client
> handshake could not complete on a normal boot.** See agnos `kernel/core/net.cyr:183-190`.
> ⚠ **Do not generalise that into "setu never connected on agnos"** — after `net_src_for` it did, in
> an un-rigged run (`aethersafha-clients-test.py`, 2 clients connected + presented, QEMU `-smp 1`,
> 2026-08-02); that run is not one of the results in this doc, and it produced no framebuffer-level
> pixel evidence. The **shared-buffer design itself (§2-§4) is unaffected** — pixels on `sys_shm` is
> correct and survives; only the control-channel transport it rides is retired.
>
> **Status:** planned 2026-07-09, right after the on-device setu present reached
> both protocol round-trips (CREATE→SURFACE_CREATED→ATTACH) on the sovereign kernel
> but **deadlocked on the 240 KB inline-pixel blit**. This doc is the plan to replace
> inline-pixel streaming with a **shared memory buffer** — the sovereign design the
> dhancha arc always intended ("Present = CPU shared-buffer first; memfd/mmap submit").
>
> Cross-arc anchors: aethersafha
> [`desktop-arc-handoff.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/desktop-arc-handoff.md)
> (the agnosticos copy this named is a pointer stub since 2026-12-10) ·
> memory [[project_agnos_two_proc_concurrency_blocker]] · [[project_dhancha_arc]].

## 1. Why (the deadlock this fixes)

The setu ATTACH currently carries **inline pixels** streamed over the TCP transport.
On Linux that's fine. On agnos it deadlocks for any payload bigger than the RX ring:

- `TCP_RX_RING = 2048` (2 KB); a 320×192×4 surface is **240 KB**.
- Small frames (CREATE/ATTACH < 2 KB) fit the ring and self-ACK via the sender's own
  `net_poll` — they work.
- The pixel payload fills the ring and needs the **receiver (compositor, a separate
  proc)** to drain it mid-send. But `#48 sock_send` runs `tcp_send` in a
  **preempt-DISABLED, IF=1 window** (syscall.cyr `num==48`: "IF=1 + preempt-held
  window as #47"), so on the single CPU the receiver can never be scheduled to drain
  → **deadlock**.

The inline-pixel path is NOT deleted — it's correct and will work once agnos runs
multi-core (the receiver drains on another CPU). Shared-buffer sidesteps the
single-CPU flow-control wall entirely AND is the lower-copy, correct long-term design.

## 2. Design — a buffer referenced by ID, mapped by both procs (agnostic)

The setu wire stops carrying pixels. Instead:

1. The **client** allocates a shared buffer (`w*h*4` BGRA), gets an opaque **buffer id**.
2. The client renders its frame into the mapped buffer.
3. ATTACH carries the **buffer id** (+ w/h/stride/format), NOT the pixels.
4. On COMMIT, the **compositor** maps the same buffer by id and blits from it.

The buffer id is a small integer sent over the existing setu transport — **no fd
passing** (⛔ *written when agnos setu was TCP loopback; that transport is retired — the constraint
that matters is simply that the id rides the control channel, whatever it is*). Both platforms
resolve the id to the same physical pages via a platform backend:

| Platform | Shared-buffer backend |
|----------|----------------------|
| **Linux** | POSIX `shm_open("/setu-buf-<id>")` + `ftruncate` + `mmap` in both procs (or memfd + a name registry). Userland; no kernel change. |
| **agnos** | **NEW kernel shared-memory syscalls** (below). agnos `mmap#27` is anonymous-PRIVATE, so a new id'd, cross-proc-mappable region is required. |

This keeps setu **agnostic** (same protocol, same message shape; only the transport-side
buffer resolver differs per platform) and **provable on Linux first** (the whole present
works on Linux with POSIX shm before agnos runtime).

## 3. The agnos kernel bite — shared memory (foundational)

New syscalls (numbers TBD; slot after the current tail). Physical pages from the PMM,
mapped into the mmap arena `[0x10000000, 0x40000000)` (same region `mmap#27` uses), with
a small kernel table of `{id → phys base, size, refcount}`:

- `shm_create(size) → id` — allocate a shared region (2 MB-granular, like mmap), refcount=1,
  return an id (0..N-1). Owner maps it too (or a paired `shm_map`).
- `shm_map(id) → vaddr` — map region `id`'s physical pages into the caller's address space
  (into the mmap arena), refcount++. Returns the base vaddr or 0.
- `shm_unmap(id)` / `shm_close(id)` — unmap + refcount--; free phys when refcount hits 0.

Both procs map the SAME physical pages → true zero-copy. Reuses the `mmap#27`/`munmap#28`
machinery (2 MB pages, arena, per-proc CR3 mapping) — the delta is the shared phys +
the id table + refcounting. Security: id-namespaced, refcounted, bounded table (mirror
the 8-slot socket/listen table discipline); a mapper must present a valid id (no raw
phys). Keep `fb_phys` unexposed — this shares an anonymous buffer, not the framebuffer.

## 4. The setu protocol change

- ATTACH grows a **buffer-id** variant (or a new `SETU_BUFFER_ATTACH`): args become
  `(surface_id, buffer_id, w, h, stride, format)` — no inline pixel payload.
- Drop the inline-pixel write from `setu_client_present` / `setu_srv_recv_committed`
  (the `setu_write_all(pix, nbytes)` / `setu_srv_read_exact(pix, nbytes)` pair) — replaced
  by the shared-buffer map on the server side.
- A small buffer-lifecycle surface: the client creates the buffer (platform backend),
  the compositor maps it on COMMIT and unmaps on surface teardown.
- Bump setu (protocol change → minor). This rides the SAME setu cut that already owes the
  `sys_read`/`sys_write` tagged-fd fix (currently proven via aethersafha's temp path-override).

## 5. Bites (small, verify each)

1. **[Linux, setu] ✅ DONE 2026-07-09.** Protocol: ATTACH argc 5→6 (arg5 = `buf_id`;
   `0` = inline legacy, `>0` = shared buffer) + `setu_attach_buf` + a platform buffer
   abstraction (`setu/src/buf.cyr`: `setu_buf_create`/`_map`/`_unmap`/`_close`) with a
   Linux **`/dev/shm/setu-buf-<id>` + ftruncate + mmap MAP_SHARED** backend (agnos path
   stubbed). `setu_client_present` now shm-copies + ATTACH-by-id (inline fallback kept);
   `setu_srv_recv_committed` maps `buf_id>0` instead of reading an inline stream. **Proven
   on Linux**: `setu_serve_probe` (server) + `present_probe` (client) → `PASS`, the shm
   file `/dev/shm/setu-buf-…` is exactly 245760 B (320×192×4), and the PPM has 2032
   green-border + 61440 non-black px (correct pixels composited, zero inline streaming).
   Follow-ups: buffer REUSE across presents (currently create-per-present) + unmap/unlink
   cleanup (currently leaks one small tmpfs file + the server's mapping — fine for a proof).
   **NOTE (design pivot):** switched from MAP-based to **COPY-based** (`setu_buf_create`/
   `_write`/`_read`/`_close`) — a shared *page* mapped into both procs' arenas hits a
   proc-exit lifetime hazard on agnos (`proc_free_address_space` frees every arena page on
   exit, so a client exiting after present would free pages the compositor still reads).
   Copy-based keeps the buffer kernel/OS-OWNED, one small copy each way. Linux backend =
   `/dev/shm/setu-buf-<id>` write()/read() (re-proven, identical PPM result).
2. **[agnos kernel] ✅ DONE 2026-07-09.** `shm_create#71`/`shm_write#72`/`shm_read#73`/
   `shm_free#74` in `kernel/core/syscall.cyr`: a 16-slot table over single 2 MB pmm pages
   (kmalloc caps out below a surface), 1-based ids (0 = the setu inline sentinel), the page's
   `pmm_kva_for_access` KVA lives in the kernel mirror so the client's write + the compositor's
   read reach it from their own syscall CR3 — pure copy, no cross-proc mapping. Rides the
   pending **agnos 1.53.9** (with pause + #57).
3. **[setu] ✅ DONE.** No cyrius change needed — `buf.cyr`'s agnos path calls `syscall(71..74)`
   directly (setu already links `syscalls`). Cyrius stayed hands-off.
4. **[agnos runtime] ⛔ NOT PROVEN — the 2026-07-09 "GATE 4 GREEN" was a FALSE GREEN.** The gate
   was `aethersafha-setu-smoke.sh`, which built its kernel with `AETHERSAFHA_SETU_SELFTEST=1`. That
   hook assigned `net_ip = 0x7F000001` before launching the compositor, which is the only reason the
   client's `127.0.0.1` connect matched a connection **on the July kernel** — before `net_src_for`
   (agnos 1.56.34) the setu handshake could **not** complete on an ordinary boot, so `PASS: setu
   client CONNECTED + PRESENTED + composited on agnos` describes the rig, not the system. The script
   has been **deleted** and the hook removed; do not cite this result, and do not treat the agnos
   shared-buffer present as runtime-proven.
   (The Linux half — bite 1 — is unaffected: it uses no such hook.) ⚠ A later un-rigged run
   (`aethersafha-clients-test.py`, post-`net_src_for`, QEMU `-smp 1`, 2026-08-02) did get two clients
   connected and presented, so do **not** restate this as "no client ever connected"; what that run
   did not produce is framebuffer evidence, which is what a shared-buffer present needs. A real agnos
   pixel proof waits on the `anu` control channel; the `sys_shm` path is expected to carry over
   unchanged.
   **Also unresolved and never explained:** the screendump green-border count was 0 even under the
   rig, i.e. the composited window was not visibly scanned out.
5. **[cut — pending user git]** setu (protocol argc-6 + `buf.cyr` + the tagged-fd fix),
   revert aethersafha's path-override to the new tag; agnos **1.53.9** (shm + pause + #57).
   Follow-ups: buffer reuse across frames; shm multi-page (>2 MB surfaces); shm_free lifecycle
   (currently leaks a slot per present — 16-slot table, fine for the proof).

## 6. Constraints (carry-forward)

- **Cyrius hands-off** — no edits under `/home/macro/Repos/cyrius/` without per-edit
  permission; surface shm wrappers to the user (or keep them setu-scoped).
- **NEVER run git** — the user owns all commits/tags/cuts.
- **agnos 1.53.9** is authorized (user-named) for the kernel work; don't bump other kernel
  numbers unprompted.
- **`fb_phys` stays unexposed** — shared-buffer shares an anon buffer, blit#39 remains the
  only path to the framebuffer.
- The **inline-pixel path stays** as the multi-core fallback (works once the receiver can
  drain on another CPU); shared-buffer is the single-core-correct primary.
