# The Native Display Protocol — design proposal

> **Status 2026-12-10.** The DISPLAY plane is built and owned elsewhere — wire: setu
> [`src/proto.cyr`](https://github.com/MacCracken/setu/blob/main/src/proto.cyr) (setu 0.9.1); compositor
> behaviour: aethersafha
> [`docs/architecture/001-setu-client-contract.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/architecture/001-setu-client-contract.md);
> transport: the kernel `#97` channel band (agnos 1.56.40; on iron 2026-08-07 with the 1.56.41 kernel).
> `anu`, named below as the replacement transport, was the band's working name and was dropped. §2, §5–§7
> and the arc history are historical. The AGENT plane (§1, §3, §4, §8 items 1 and 3–5) remains an unsigned
> proposal; aethersafha links no bote or t-ron today (0.18.2). ⚠ aethersafha roadmap D10 plans "agent
> capture requests (new setu kinds)", which conflicts with §0's agent-free display wire (and with setu's own
> `proto.cyr` header) — reconcile the two before either lands. The 2026-08-03 correction below is kept as
> the record; later sections cite it as "the banner".

> ⛔ **STATUS CORRECTED 2026-08-03 — the DISPLAY plane is LIVE ON LINUX; on agnos the July claims are
> RETRACTED and the transport itself is RETIRED.** The former status line ("the DISPLAY plane is LIVE
> ON AGNOS — real apps run as windows … DOOM plays on the desktop with held-key input … jalwa + crab
> composite") is **retracted in full**. Every agnos result behind it was produced by a kernel built
> with `AETHERSAFHA_SETU_SELFTEST=1`, a hook that assigned `net_ip = 0x7F000001` before launching the
> compositor. agnos puts `net_ip` in a SYN's SOURCE address, so a client dialling `127.0.0.1` got its
> SYN-ACK addressed to `net_ip`, `tcp_find_conn` never matched, and the connection died — **except**
> under that assignment, which made src == dst by accident. **Before the kernel's `net_src_for`
> (agnos 1.56.34) the client↔compositor handshake could not complete on an ordinary boot.** The hook
> and the four smokes that used it are deleted. Diagnosis: agnos `kernel/core/net.cyr:183-190`;
> removal inventory: agnos `planning/ipc.md` §10.
>
> ⭐ **AFTER `net_src_for` it DID connect, un-rigged — do NOT over-retract this into "setu never worked
> on agnos".** On 2026-08-02, on 1.56.34+, `agnos/scripts/harness/aethersafha-clients-test.py` reached
> **"connected: 2, presented: 2"** — setu's `present_probe` (staged as `/bin/puka`) and the real
> dhancha `crab`. The harness byte-scans `build/agnos` and hard-exits if the kernel carries any
> selftest hook, and attaches a virtio NIC so DHCP yields a real `net_ip`; it is what **caught** the
> rigging. ⚠ Scope: **QEMU at `-smp 1`**, never on iron, `-smp 4` fault-kills, and "presented" is the
> compositor's own serial claim, not framebuffer evidence.
>
> **TCP on loopback:7700 is retired as the display transport — as the WRONG PRIMITIVE, not as
> something that could not work.** A local display protocol has nothing to route, nothing to checksum,
> no window to negotiate, no RTO and no business owning a port. The replacement is the agnos socket
> `anu` (agnos `planning/ipc.md` §9). ✅ Still true and unaffected: the **Linux** display chain
> (dhancha → setu → aethersafha → composited PPM, real content) and **agnos first light** — the
> compositor rendering its *own* desktop via `fbinfo#38`/`blit#39`, which used no such hook and has
> since composited on iron. The **AGENT plane** is still a proposal. Opened 2026-07-07. This is the F0 "design"
> artifact the aethersafha roadmap / parity-plan flag as the gate on Bite F. It
> makes the direction in [`aethersafha/docs/adr/0001-native-display-protocol.md`]
> and [`dhancha/docs/development/sovereign-desktop.md`] concrete, and turns the
> founder-led open questions into **specific recommendations to accept, reject,
> or amend**. Nothing here is scaffolded — no repo is created, no versions are
> bumped. Recommendations are marked ★.
>
> Canonical rationale for *why Wayland is refused* lives in
> [`../../design-patterns.md`](../../design-patterns.md) §"Sovereign
> substitution at the protocol layer". This doc is the *what we build instead*.

## Status (2026-07-10) — ⛔ RETRACTED 2026-08-03: the desktop was NOT live on agnos *in July*

⛔ **This section claimed "the desktop is LIVE ON AGNOS ✅" as of 2026-07-10. It was not, and the
claim is withdrawn in full.** Everything it asserted about a setu *client* on agnos was measured on
the `AETHERSAFHA_SETU_SELFTEST` rig described in the banner at the top of this file. Struck through
rather than deleted so the specific claims cannot be re-cited from a cached copy as if they had
merely gone stale — they were never true **as measured**. (A later, separately-measured un-rigged run
on 1.56.34+ did get two clients connected and presented — see the banner. It rehabilitates none of
the specific July results below, each of which involved apps that run was not running.)

- ⛔ ~~"The sovereign desktop runs real apps as WINDOWS on agnos, under the live scheduler, over
  setu."~~ **Never happened outside the rig.**
- ⛔ ~~DOOM plays as a window (cyrius-doom **0.33.2**, `PM_SETU`), composited next to crab's file
  manager; the **jalwa music player** composites too (`aethersafha-jalwa-smoke.sh`, jalwa + crab in
  one run).~~ **Rigged; both smokes deleted.** The `PM_SETU` and `setu_present.cyr` backends exist as
  code — that is all that is established.
- ⛔ ~~"Held-key input works end-to-end … proven **10 press / 10 release**,
  `aethersafha-doom-input-smoke.sh`."~~ **Rigged; smoke deleted.** setu 0.5.0's full-key protocol
  work (opt-in `SETU_SURF_FULL_KEYS` riding the CREATE_SURFACE flags, argc unchanged, nav clients
  byte-identical) and aethersafha 0.9.1's per-surface `W_KEYMODE` honoring are real *code*; no key
  has been shown reaching a setu client on an ordinary agnos boot.
- ⛔ ~~The surface-present composites via shared buffers, "sidesteps the 2 KB loopback-TCP window a
  256 KB frame can't fit".~~ The `sys_shm` #71-74 facility (cyrius 6.4.34+) **is real and stands**;
  the agnos present that "proved" it was rigged, and its motive (the TCP ring) is now moot.
- ⛔ ~~✅ **The audio plane genuinely is live** — an app streams PCM to the **mishran 0.4.1** mixer
  daemon → **vani 1.1.0** → HDA, two concurrent procs (`mishran-duplex-audio-smoke.sh`, RMS 2146).
  mishran's smokes never used the selftest hook. This is the one two-proc result that survives.~~
  **CORRECTED 2026-08-03 — this exemption was WRONG and is the most dangerous line that was in this
  file.** `mishran-duplex-audio-smoke.sh` **did** use a selftest hook: `MISHRAN_DUPLEX_SELFTEST`,
  which assigned `net_ip = 0x7F000001` exactly like `AETHERSAFHA_SETU_SELFTEST` (agnos
  `kernel/core/main.cyr:4808-4812` — *"**both** hooks assigned `net_ip = 0x7F000001`"*; `scripts/
  build.sh:228` — *"same defect as `AETHERSAFHA_SETU_SELFTEST`"*). Hook, define and smoke are all
  **deleted**. So **no two-proc AUDIO result survives** — the RMS 2146 green is a false green too.
  What survives is the **single-proc** mixer tone (`mishran-audio-smoke.sh`, `MISHRAN_AUDIO_SELFTEST`,
  no networking, honest) and the shm PCM payload path. Two-proc audio must be re-proven over `anu`.
  ⭐ Two-proc *scheduling* itself is not in doubt — the un-rigged `aethersafha-clients-test.py` run
  (compositor + two client procs, QEMU `-smp 1`, 2026-08-02) demonstrates it.

The two-proc concurrency needed **no kernel change** this arc — the fix is userland cooperative
`sched_yield` ("Path 1"), because the binding constraint is the **serial-kstack invariant** (the
SYSCALL stack is shared per-CPU, so the kernel can't preempt a blocking syscall); the general
per-proc-kstack fix ("Path 2") is deferred. That invariant and that cure are unaffected by the
retraction. ⛔ The recipe's 4th part, **"sub-window TCP chunks", is FALSIFIED** — do not follow it.
Read-first handoff: aethersafha
[`desktop-arc-handoff.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/desktop-arc-handoff.md)
(the agnosticos copy this line named is a pointer stub since 2026-12-10); agnos
`planning/blocking-syscall-concurrency.md`.

**Versions as of 2026-07-10 (historical):** setu **0.5.0** · aethersafha **0.9.1** · cyrius-doom
**0.33.2** · mishran **0.4.1** · vani **1.1.0** · crab 0.3.2 · jalwa **1.1.0**. ⛔ The "Next" list
here (mishran PCM over `sys_shm` · full puka `--agnos` · iron validation) predates the transport
ruling; the live sequencing is the `anu` migration in agnos `planning/ipc.md` §9.

<details><summary><b>Arc history</b> — display slice SHIPPED on Linux → RENDERS ON AGNOS → ⛔ the "3b transport / two-proc handshake / present" run is RETRACTED</summary>

> ⛔ **READ BEFORE THE HISTORY BELOW (2026-08-03).** The first two milestones are honest: the display
> slice really shipped on Linux, and agnos "first light" (the compositor rendering its own desktop via
> `fbinfo#38`/`blit#39`) really happened and has since composited on iron. **The 3b transport
> milestone and everything after it on agnos are retracted** — the "handshake COMPLETES on agnos"
> result was produced by the `AETHERSAFHA_SETU_SELFTEST` hook's `net_ip = 0x7F000001` assignment,
> without which a loopback SYN's SYN-ACK never matches. TCP-on-loopback:7700 is retired as the display
> transport. Kept below for the audit trail of the mistake, not as a record of achievement.

> **Update (2026-07-08 cont.):** the Linux desktop got real. **puka is the FIRST
> RESIDENT** — a setu client backend renders a live `$SHELL` over setu, and the
> compositor **launches** puka (`app_launch_terminal`, detached spawn). The
> built-in `TerminalApp` (a security allowlist runner) was repointed to the
> **Command Palette**; puka is the terminal. **Multi-window MANAGED desktop**:
> multiple clients (puka + dhancha) composited as **decorated** windows (titlebar
> + traffic-lights + focus). **setu owns the client** (0.2.0 promoted it in;
> dhancha 0.6.1 dedup). Draw-stack aligned to cyrius 6.4.25 (sadish 0.4.1 / rekha
> 0.3.1 / dhancha 0.6.2). ⛔ **3b — "the CROSS-PLATFORM transport — LANDED" is RETRACTED
> 2026-08-03.** setu 0.3.0 did replace the Linux-only AF_UNIX client with **TCP over
> loopback:7700** via `net.cyr` (Linux BSD sockets AND agnos kernel TCP #47-57) — but the
> conclusion "**so the same wire runs on the sovereign kernel**" was **not established at the time**:
> it compiled for agnos and, before `net_src_for` (1.56.34), worked there only on the selftest rig.
> (It did run un-rigged once the kernel fix landed — see the banner.) Retired as the wrong primitive;
> `anu` replaces it.
> **Proven e2e on Linux** (`puka` → `aethersafha` over TCP
> → composited PPM, real content); both build `--agnos`. aethersafha 0.8.0
> delegates its server half to setu's transport (+ fixed the Linux
> `sys_sleep_ms`-is-agnos-only SIGILL → portable `sleep_ms`). **Cut + out:** setu
> **0.3.0** · puka **0.6.4** (setu client backend / first resident on the 0.3.0
> transport) · dhancha **0.6.3** (dropped the obsolete `dh_setu_sockaddr`). All
> resolve the published setu 0.3.0 from GitHub + build green; the e2e re-passes
> against it. aethersafha **0.8.0** pins setu 0.3.0 (tag, release-clean — no local
> path); its own tag **holds** pending 3b bite 2.
> ⛔ **3b bite 2 (agnos RUNTIME) — "HANDSHAKE COMPLETES on agnos" (agnos 1.53.8, 2026-07-09) is
> RETRACTED 2026-08-03. This is the FALSE GREEN at the root of the whole corruption.** The claimed
> `SYN → passive-open → SYN-ACK → ACK` "verified in QEMU" was verified only on a kernel that had
> assigned `net_ip = 0x7F000001`; agnos sources a SYN from `net_ip`, so without that assignment the
> SYN-ACK is addressed somewhere `tcp_find_conn` will never match and the connection dies. **No client
> connected to the compositor on an ordinary agnos boot until `net_src_for` (1.56.34); this 1.53.8
> result specifically is void.** (The real puka still has no `--agnos` build at all; what later
> connected un-rigged under the name `/bin/puka` is setu's slim `present_probe`.) What IS real from this bite: the
> compositor runs as a background ring-3 proc under the live scheduler, and `spawn_path`#43 launches a
> second proc. The original text follows for the audit trail: ~~the compositor runs as a
> **background ring-3 proc under the live scheduler**, stands up
> the setu listener on loopback:7700, `spawn_path`#43's /bin/puka, and **puka CONNECTS
> over TCP loopback:7700 on-device** — the full `SYN → passive-open → SYN-ACK → ACK`
> handshake verified in QEMU, both running as two concurrent scheduler procs.~~ This closes
> the two-proc concurrency blocker (the earlier "background real-ELF load won't start under
> scheduler entry" AND the silent-halt were resolved: a scheduler-entry recipe — boot-CR3
> dance + exec_env + `proc_set_ring3` + `efer_sce_enable` — plus the console-lock ordering
> fix; the "2nd-syscall #DF" theory was WRONG, it was a `console_lock` preemption deadlock,
> QEMU-monitor root-caused). Enabled by a **loopback-TCP-without-NIC kernel fix**
> (`tcp_send_pkt` was dropping every loopback segment on a NIC-less box; now gated
> `nic_ready()==0 && net_is_loopback(dst)==0`).
> ⛔ **The "[RESOLVED 2026-07-10 — the shared-buffer present composites and real apps run as
> windows; input-over-setu + held keys shipped]" note is RETRACTED 2026-08-03** — that resolution
> was observed only on the selftest rig; on the July kernel the last mile was not actually crossed.
> (A connect + present did happen un-rigged post-`net_src_for`; input-over-setu on agnos never did.)
> Remaining last mile = PRESENT: the client's first `CREATE_SURFACE` write fails
> (`rc=-41`) because setu's data-plane (`setu_write_all`/`setu_read_blk`) uses **raw
> `syscall(SYS_WRITE/SYS_READ)`** on a userland tagged connect-fd instead of the
> tagged-fd-aware `sys_write`/`sys_read` shim — a **setu-in-scope** two-line swap (no cyrius
> edits). Then input-over-setu + the live multi-client WM loop. Next-session handoff:
> aethersafha [`desktop-arc-handoff.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/desktop-arc-handoff.md)
> (the agnosticos copy this named is a pointer stub since 2026-12-10); deep detail in memory
> [[project_agnos_two_proc_concurrency_blocker]] + `state.md`.

The **display plane is built, proven on Linux, and released** — 12 incremental
bites, each built green and verified:

- **`setu` 0.1.0** — the display-protocol contract lib (typed messages + wire
  codec, agent-free by construction).
- **`dhancha` 0.6.0** — the client side: `setu_client` transport + `setu_input`
  (INPUT_* → `DhEvent`) adapter + the `DhClient` app binding
  (`connect` / `present` / `next_event`).
- **`aethersafha` 0.6.0** — the server side: `setu_server` transport +
  `setu_dispatch` (`CREATE_SURFACE` → real `Window`; `ATTACH`+`COMMIT` →
  framebuffer blit) + the real `main.cyr` frame loop accepting + compositing setu
  clients.
- **Proven end-to-end on Linux:** a real dhancha widget tree (sadish-rasterized,
  rekha TrueType text) rendered → over setu → composited by the real aethersafha
  compositor; input events flowing back as `DhEvent`s. Keyboard + pointer, zero
  Wayland, zero stand-ins.

**On agnos (item 3a) — DONE ✅ (first light 2026-07-08):** `aethersafha` builds
`--agnos` (agnodrm 1.4.6 guarded its Linux DRM/udev; foreign-hosting guarded off,
compositor loop runs continuously) AND **renders on agnos in QEMU** — a DOOM-style
`AETHERSAFHA_SELFTEST` execs the 14.9 MB ELF from disk in ring 3; it opens the
bhumi backend (`bhumi backend up`), builds its desktop (`desktop up` — 2 windows +
`a11y nodes synced`), and blits to the framebuffer via `fbinfo#38`/`blit#39` — the
same seam DOOM uses. Screendump captured (Terminal + Files windows, focus state,
decorations, shell panel, rekha TrueType titles): proof at
`aethersafha/docs/development/agnos-render/proof/first-light-2026-07-08.png`;
harness + kernel-hook detail at `aethersafha/docs/development/agnos-render/`. **This first-light
proof is honest and stands** — its `AETHERSAFHA_SELFTEST` hook is a *different* hook from the
retired `AETHERSAFHA_SETU_SELFTEST`, it touches no network state, and the render has since been
reproduced on iron. ⛔ **The sentence that followed is RETRACTED:** ~~setu (the client↔compositor
path) **now speaks TCP over loopback:7700 on agnos too** (3b — setu 0.3.0 replaced the Linux-only
AF_UNIX client with a `net.cyr` transport that routes to agnos kernel TCP #47-57)~~ — it compiled
`--agnos` and was proven e2e **on Linux only**; on agnos, **at that time**, it worked only on the rig
(it did run un-rigged a month later, post-`net_src_for`), and the transport is now retired as the
wrong primitive. The follow-on **3b bite 2** ("the agnos RUNTIME") is likewise void. This
3a proof is the compositor rendering its *own* desktop, no external clients yet.

</details>

The **AGENT plane** (§1 B2 / §3 — surfaces as bote MCP resources, t-ron-gated,
daimon-driven) **remains future**, deferred by design: the desktop stands on its
own with zero AI. Everything below is the original design proposal, kept for the
rationale and the agent-plane design.

---

## The core move: two planes, not one

The road to the sovereign desktop narrows to the seam between the (complete)
dhancha client and the (running) aethersafha compositor. The key architectural
decision — **do not put the agent story in the display protocol.** It splits
cleanly into two independent planes that share no wire and no message type:

- **DISPLAY plane — `setu`** (dhancha ↔ aethersafha): pixels, input, surface
  lifecycle. **Zero agent-awareness.** This is what keeps the desktop AI-optional
  by construction ("the OS stands on its own with zero AI").
- **AGENT plane — aethersafha as a `bote` MCP host** (a *separate* endpoint, not
  the `setu` wire): surfaces exposed as MCP **resources**, drive-verbs as MCP
  **tools**, gated by **t-ron**, driven by **daimon**. This is the B2
  (agent-addressable) paradigm — built on the existing sovereign MCP stack, not
  invented.

The grounding for the agent plane (bote/t-ron/daimon API-level) is in this
session's `b2-mcp-plane-grounding` workflow; the concrete seam is §3.

---

## 1. The paradigm (the headline decision)

Two orthogonal axes.

**Axis A — window/interaction model.** Tiling · floating/stacking · spatial-zoom
· something new. The compositor already models `WinState { NORMAL, MINIMIZED,
MAXIMIZED, FULLSCREEN, FLOATING }` (`aethersafha/src/window.cyr`), so it is
paradigm-agnostic at the struct level. A taste/UX call that does **not** gate the
protocol — recommend conventional-floating for v1, evolve later.

**Axis B — what a surface *is* to the OS.** The one that must be decided up front:

- **B1 — opaque surfaces (the Wayland shape).** The compositor cannot see inside
  a client's buffer; it structurally *forbids* agent-owned, introspectable
  surfaces.
- **★ B2 — introspectable, agent-addressable surfaces (recommended).** A surface
  is a pixel buffer by default, but the compositor can expose its *structure* and
  *drive verbs* to authorized agents. The `W_AGENT` "agent-owned window" flag
  already in `window.cyr:23` has nowhere to point yet — B2 is what gives it
  meaning.

**Recommendation ★: adopt B2 — and realize it entirely on the MCP plane (§3),
not in `setu`.** The grounding confirmed the compositor already holds every
surface's state in-process (`C_WINDOWS`, `W_ID`, geometry/title/`W_AGENT`), so it
can *derive* what an agent needs to see without the client ever publishing
structure over the display wire. B2 therefore costs the display protocol
**nothing** and a plain GUI app **nothing** — it's an opt-in host feature that
lights up the agent story.

*Founder decision: accept B2-via-MCP as the north star (even if push
notifications land in a later cut), or stay B1 with "agent windows" as local
metadata only.*

---

## 2. The DISPLAY plane — `setu`

Designed against the real surfaces on both sides: the compositor `Window`
(`WinOff`), the client `DhSurface` (`+0 width / +8 height / +16 pixels /
+24 root / +32 dirty`), and `DhEvent` / `DhEventKind`. **Carries nothing
agent-shaped.**

### 2.1 Transport ★

> ⛔ **SUPERSEDED TWICE.** This section's original AF_UNIX recommendation is dead (AF_UNIX does not
> exist on agnos and `SCM_RIGHTS` has no agnos analogue). What replaced it — **TCP on loopback:7700**
> (setu 0.7.x, floor agnos ≥ 1.56.34), pixels on `sys_shm` rather than the wire — **is itself retired
> as of 2026-08-03, as the WRONG PRIMITIVE for local display IPC.** It could not complete on an
> ordinary agnos boot until the kernel's `net_src_for` (1.56.34) — every earlier agnos green came off
> the `AETHERSAFHA_SETU_SELFTEST` rig — but after that fix it did connect and present un-rigged
> (QEMU, `-smp 1`, 2026-08-02; see the banner at the top of this file). It is being replaced on
> architecture, not on failure. Only the *pixels-on-shared-memory* half of that interim survives. The
> **decided replacement is the agnos socket `anu`** — agnos
> [`planning/ipc.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/planning/ipc.md)
> **§9** for the design and the migration, **§10** for what is being removed. ⭐ Note that the
> "shared-memory command-ring… defer" aside below turned out to be much closer to the right
> primitive than the transport that actually shipped.
> **Two paragraphs of this section survive the rewrite and should be carried into it**: that the
> display endpoint is *distinct* from the MCP host endpoint, and that pixel buffers ride shared memory
> rather than the channel.

**A Unix-domain-socket control+event channel + memfd/shm for pixel buffers**
(fd passed over `SCM_RIGHTS`). A sovereign, named socket per compositor; dhancha
owns the client-side binding, each app owns its connection. *This is a distinct
endpoint from the compositor's MCP host socket (§3)* — display and agent traffic
never share a wire. (Shared-memory command-ring is a later latency lever; defer.)

### 2.2 Surface lifecycle ★

Client-facing handle = the compositor's `W_ID`:

| Message | Dir | Carries | Maps to |
|---|---|---|---|
| `HELLO` | C↔S | protocol version, client identity | handshake |
| `CREATE_SURFACE` | C→S | initial (w,h), flags | `win_new(...)` → returns `W_ID` |
| `CONFIGURE` | S→C | (w,h), `WinState` | client re-lays-out (`dh_layout_fit`) |
| `COMMIT` | C→S | "buffer N is ready" | compositor schedules composite |
| `CLOSE` | C↔S | surface id | `win` teardown (+ MCP resource deregister, §3) |

The client never sees compositor pointers, only the `W_ID` handle.

### 2.3 Buffer submission (present) ★

**CPU shared-memory first. No mabda/GPU in the first cut.** Client renders the
dhancha tree → `SdSurface` (BGRA) → memfd → `ATTACH { fd, w, h, stride,
format=BGRA8888 }` (fd over `SCM_RIGHTS`) → `COMMIT`; compositor mmaps and blits
via `render.cyr`. `dh_surface_present` (today a no-op) becomes this path. GPU
upload is a later drop-in behind the same `ATTACH`.

### 2.4 Input events ★

**Compositor → focused client, mapped 1:1 onto the model dhancha already built:**

| Wire event | `DhEventKind` | payload (`DhEvent` a / b) |
|---|---|---|
| key | `KEY` (0) | keysym in `a`, modifier mask in `b` |
| pointer motion | `POINTER_MOVE` (1) | x in `a`, y in `b` |
| pointer button | `POINTER_BTN` (2) | button code in `a`, state in `b` |
| focus enter/leave | `FOCUS` (3) | — |

Keysym space = **`puka/src/input/keymap.cyr`**. dhancha's `dh_run` swaps its
in-memory `DhQueue` pump for a transport-fd loop feeding the *same* `DhQueue`.

---

## 3. The AGENT plane — aethersafha as a `bote` MCP host

**This is B2, and it is greenfield host wiring, not a `setu` extension.** grep
confirmed aethersafha references *no* bote/t-ron/daimon/MCP today — the agent
plane is currently 100% local metadata (`AgentHUDState`, `W_AGENT`,
`security_ui`). B2 replaces the aspired "poll daimon:8090" relationship
(stubbed at `ai_features.cyr:736`) with a first-class host.

### 3.1 Surfaces → MCP resources (the introspect axis)

One resource per live window, `agnos-surface://<W_ID>`, whose read handler
**re-serializes the current window state on demand** from `C_WINDOWS` (geometry,
state, title, `W_AGENT`, and eventually the widget tree). Because bote's
read-handler re-serializes per call, `resources/read` always returns the current
tree with **zero bote changes** — no stored snapshot, no cache-coherency. The
only server hook is a `comp_*` walk that (de)registers a resource on window
open/close (`dispatcher_register_resource` + a needed small
`resource_registry_deregister`, see §4). **No message crosses `setu`.**

### 3.2 Drive verbs → MCP tools (the act axis)

`surface_focus` / `surface_move` / `surface_inject_input` / `surface_close` /
`surface_create` — thin wrappers over the compositor's existing pure fns
`comp_focus` / `comp_move_window_to_workspace` / `comp_close_window` /
`comp_create_window`. (bote's `validate_tool_name` mandates the underscore, so
`surface_focus` is the required form anyway.)

### 3.3 t-ron gate (the authz axis)

Wrap the dispatcher: `gate = security_gate_new(tron, dispatcher)`; every
`tools/call` passes t-ron's deny-by-default, per-agent × per-tool-name glob ACL
(signed, SIGHUP-hot-reloadable TOML, every verdict → libro chain) before inner
dispatch.

**★ The read-vs-inject split rides tool names — no t-ron change:**
`allow = ["surface_read_*", "surface_tree_*"]`, `deny = ["surface_inject_*",
"surface_input_*"]` yields "this agent may see the tree but not drive it" *today*.
The richer per-(agent, surface, verb) triple is t-ron roadmap Phase 2A
(capability-source policy), blocked on the agnosticos claims-schema firm-up — not
on us.

### 3.4 daimon driver

A daimon-spawned agent (LLM via hoosh) drives surfaces through daimon's existing
pipeline with **zero new daimon code on the HTTP path**: the compositor (or a
bote shim) `POST /v1/mcp/tools` to register, an agent `GET /v1/mcp/tools` →
reasons → `POST /v1/mcp/call {name, arguments}` → daimon SSRF-guards, forwards
JSON-RPC `tools/call` to the compositor, audits (`mcp.call`), injects a W3C
traceparent. **Caveat: daimon is tools-only — it has no MCP *resources* concept**,
so introspection *exposed to daimon* must be a **tool** (`surface_read` /
`surface_tree`), while a direct bote client can use the richer resource model.

### 3.5 Transport — the one real conflict to flag ★

The compositor MCP host is a *separate* endpoint from `setu`, and it needs two
faces because bote's transport is swappable (same `Dispatcher` backs all six):

- **Local seam (Linux proving ground): a Unix socket** in `/run/agnos`
  (`transport_unix_run`) — matches aethersafha's existing
  `/run/agnos/agents`, 0o600, local-fast. **Right for compositor ↔ local agent.**
- **daimon path needs HTTP.** daimon's forward (`sandhi_rpc_mcp_call`) rejects
  non-`http(s)` callback URLs, so a daimon-orchestrated agent requires the host
  to *also* expose an HTTP/streamable endpoint. Streamable is additionally the
  only transport with a server→client push channel (needed for §4 live updates).
- **stdio is a non-starter** for a persistent multi-agent compositor.
- **AF_UNIX fail-closes on agnos** (`transport_unix.cyr` returns 1 under
  `CYRIUS_TARGET_AGNOS`) → ⛔ this section then recommended that **on agnos the host falls to
  TCP/streamable**. **Do not carry that forward as a local-IPC answer** — "agnos has no local IPC,
  so use TCP" is exactly the reasoning that produced the retired display transport. Local
  agent↔compositor traffic on agnos is a consumer of the `#97` channel band (agnos `planning/ipc.md` §9). TCP stays
  correct for a *remote* agent over the network. Design the seam transport-swappable from day one
  (it already is).

**Recommendation ★:** Unix socket for the local seam **now** on Linux; add an
HTTP/streamable endpoint for the daimon path; keep transport swappable, and on agnos the local seam
is the `#97` channel band, ⛔ **not** TCP-on-loopback.

> ⚠ **This section is now an INPUT to the agnos-socket decision, not just a consumer of it.** The MCP
> host is the strongest candidate for the **independent second consumer** that the design session could
> not establish — three of four generality verdicts charged that the primitive is *"setu-shaped with a
> kernel number"*, and explicitly rejected mishran as a witness because mishran was modeled on setu.
> An MCP transport is a local IPC channel, and §2.1's requirement that the **display endpoint be
> separate from the agent endpoint** ("AI-optional by construction") is a real constraint on the
> primitive's shape — it means one process must hold **two independent channels with different
> authority**, which is a design question, not a configuration one. Recorded as item 6 of agnos
> [`planning/ipc.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/planning/ipc.md) §7.

---

## 4. Ready vs gap (the agent plane)

**READY today (reuse verbatim):** bote host assembly (`dispatcher_new` + register
tools/resources + transport; no global state → clean in-process embed);
surface-as-resource poll-on-read (zero bote changes); drive-verb tools + schemas
+ arg validation over existing `comp_*` fns; t-ron `security_gate_new` drop-in
wrapper (~59k checks/s, fail-closed); daimon register→forward→audit loop
(zero new daimon code); MCP notification *builders* exist (unused).

**GAPS (must be built — all small + inside aethersafha unless noted):**
1. **aethersafha has no MCP at all** → add the `bote` (+`t-ron`) dep to
   `cyrius.cyml` = **step 0**.
2. **Surface→resource projection + `surface_*` tool handlers + an in-frame-loop
   pump** — the actual B2 build (net-new, small).
3. **Live change-*push* is not wired** (bote advertises bare `"resources":{}` —
   no `subscribe`/`listChanged`; streamable has no resource-updated branch;
   delivery is polled). → **B2 gets pull/read-on-demand now; push
   (`resources/updated`) is a small, already-scoped bote 2.8.x fast-follow**, not
   new architecture and not a blocker.
4. **No `resource_registry_deregister`** for window-close churn — small bote add.
5. **daimon is tools-only** (§3.4) — expose introspection as a tool for the
   daimon path.
6. **Per-(agent,surface,verb) authz isn't first-class** — use the tool-name-glob
   idiom now (§3.3); richer triple = t-ron Phase 2A.
7. **Identity is unauthenticated at the gate** (t-ron `agent_id` is
   caller-asserted; bote `claims` threaded but ignored). For B2 MVP, agent_id is
   asserted by daimon-as-caller; real auth waits on the claims schema. **Shared
   t-ron/daimon gap — flag, don't solve here.**
8. **Redundant local authz:** let t-ron be the wire-level gate; keep
   `security_ui.cyr` as the desktop **UI/audit view** over it.

---

## 5. `setu` — the contract lib (display plane only)

**Name: `setu` (सेतु — *bridge*)** — chosen 2026-07-07 (system-lib Sanskrit/Hindi
lane). **Shape:** pure types + wire codec (marshal/unmarshal as pure functions),
headless RUN-testable (the dhancha discipline); **no I/O in the lib** — transport
lives in each side. Consumed by both aethersafha (server) + dhancha (client).
**Agent-free by construction** (the grounding confirmed no publish-tree hook is
needed). **Not scaffolded yet** — green-light gated only on the display-plane
sign-off (§2), since its message set no longer depends on the agent plane.

---

## 6. Provable on Linux (no agnos hardware)

The **display** chain — dhancha → `setu` → aethersafha → bhumi → screen — runs
on a dev box: headless codec tests (pure marshal/unmarshal + input→`DhEvent`
mapping) + a `programs/demo.cyr` live gate (windowed, keyboard-interactive widget
tree). ⚠ Verify bhumi's Linux/dev backend renders to a window vs stubs (flagged
in sovereign-desktop.md). The **agent** chain proves separately: aethersafha as a
bote host on a Unix socket + a t-ron policy + a scripted `tools/call` (no LLM
needed to prove the plumbing). **Keyboard-first, pointer-later** — agnos has
scanout + `kbscan#42` via bhumi but no pointer syscall yet; Linux has pointer, so
the slice uses it there.

The two planes are **independently buildable** — the display slice and the
agent-host step 0 can proceed in parallel.

---

## 7. Recommended sequencing

1. **F0 — this doc** signed off (paradigm §1 + two-plane split).
2. **`setu` scaffolded** (founder go) — types + codec, headless tests.
3. **Display slice** (co-designed): aethersafha `accept`/surface registry→`Window`
   /composite; dhancha real `dh_surface_present` + transport-fd `dh_run`;
   `demo.cyr` live gate. **Keyboard-only, CPU-present, single client.**
4. **Agent-host step 0** (parallel): add `bote`+`t-ron` deps; one resource per
   window + `surface_*` tools + `security_gate` wrap + a scripted-call proof.
5. **Later cuts**: pointer (Linux now / agnos on the syscall), live
   `resources/updated` push (bote 2.8.x), daimon-driven LLM agent, GPU present,
   multi-client.

---

## 8. Decisions for the founder (the checklist)

1. **★ Paradigm (§1):** adopt **B2 via the MCP plane** (aethersafha as a bote
   host) as the north star? Axis A conventional-floating for v1?
2. **Two-plane split (§0):** confirm `setu` stays **agent-free** and all
   introspection/drive rides bote/t-ron/daimon (rec).
3. **Transport (§3.5):** Unix socket local + HTTP for the daimon path,
   swappable for agnos (rec)?
4. **Authz idiom (§3.3):** read/inject split via tool names now
   (`surface_read_*` / `surface_inject_*`), richer triple deferred to t-ron
   Phase 2A (rec)?
5. **Introspection delivery (§4.3):** pull/read-on-demand now, push
   (`resources/updated`) as a bote 2.8.x fast-follow (rec)?
6. **`setu` scaffold (§5):** ✅ name chosen. Green-light to create the repo (now
   only gated on the §2 display-plane sign-off)?
7. **Sequencing (§7):** display slice + agent-host step 0 in parallel (rec)?

---

## 9. Relationship to existing docs

- Extends `dhancha/docs/development/sovereign-desktop.md`; implements
  `aethersafha/docs/adr/0001-native-display-protocol.md`.
- §1 (B2) is `agnosticos/docs/design-patterns.md`'s "agent-owned, introspectable
  surfaces" argument, now grounded on the existing bote/t-ron/daimon stack rather
  than a bespoke wire.
- On sign-off, §1–§3 become an aethersafha ADR (the "native protocol design" the
  roadmap flags beyond ADR 0001's refusal decision), and the agent-host wiring is
  worth its own ADR in aethersafha (new MCP-host dependency + surface projection).
