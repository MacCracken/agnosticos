# Aethersafha — Native Compositor

- **Repo**: [MacCracken/aethersafha](https://github.com/MacCracken/aethersafha)
- **License**: AGPL-3.0-only
- **Tests**: live counts in aethersafha [`docs/development/state.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/state.md) (39 `.tcyr` suites, 5,405 assertions at 0.18.2)
- **Role**: AI-augmented desktop compositor

Native compositor (sovereign display protocol — **Wayland refused**, see aethersafha [ADR 0001](https://github.com/MacCracken/aethersafha/blob/main/docs/adr/0001-native-display-protocol.md)), AI features, plugin host, foreign-app swallow (mehman), screen capture/recording, accessibility, theme bridge, security UI, gesture recognition, HUD overlays.

**Backends**: **bhumi** — the platform seam (output / input / seat; agnos and host scanout), the sovereign DRM/KMS + libinput + logind replacement. **mehman** — the swallow/guest ABI that hosts foreign-ABI apps as compositor windows, kavach-sandboxed.

**Consumers**: AGNOS desktop, plugin authors, daimon (screen capture API)

## Status — 2026-12-10 (pointer; do not deepen)

- **Iron**: two client windows on archaemenid 2026-08-03 (CPU blit path, agnos 1.56.35). By the last desktop burn (2026-08-22): every frame layer on the GPU, a pointer with titlebar drag, a live agnoshi in puka's window, per-window opacity. That burn measured ~64 ms per frame, ~150 ms while typing (**~7–15 fps**); the clear is not the cause. The phase instrument that can name the cost (aethersafha 0.16.27) has not burned.
- **Since**: the 0.17.x Rust-parity arc (`rust-old/` deleted at 0.17.6, 2026-10-10); 0.18.2 (2026-11-06) is the first P(-1) pass, 38 of 44 findings fixed. Nothing from 0.16.26 on has run on iron.
- State → aethersafha [`state.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/state.md) · next → [`roadmap.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/roadmap.md) (0.18.x) · ladder → [`planning/desktop.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/planning/desktop.md).

**Transport**: the client↔compositor control channel was TCP on loopback:7700, ⛔ **retired 2026-08-03 as the wrong primitive** — a local display protocol has nothing to route, checksum, window or retransmit and no business owning a port. ⚠ The ruling is *architectural, not empirical*: after `net_src_for` (agnos 1.56.34) it did connect un-rigged, while every pre-1.56.34 green that rode the `AETHERSAFHA_SETU_SELFTEST` hook stays retracted. The replacement is the kernel **`chan_*` band on syscall `#97`** (`VFS_CHAN = 11`, ops `CH_*`) — it gets **no codename**, and the working name `anu` is dead. agnos 1.56.40 is that band — OPEN and not burned when this was written; it was released 2026-08-05 and passed on iron with the 1.56.41 kernel on 2026-08-07. setu deleted its agnos TCP arm at 0.8.0 (2026-08-06) and its Linux one at 0.8.4 (AF_UNIX / `SOCK_SEQPACKET`). Design: agnos [`planning/ipc.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/planning/ipc.md) §9.

## Desktop Components

### trump — Recycle Bin

The desktop recycle bin. Where everything deleted goes, nothing useful comes out.

- **Crate**: `trump`
- **Role**: Desktop trash management — soft-delete to `~/.local/share/trump/` with metadata (original path, delete timestamp), restore to original location, permanent purge (manual or scheduled, default 30-day retention), and trash size tracking.
- **Planned consumers**: aethersafha (desktop icon/widget), **crab** 🦀 (file manager — delete → trump soft-delete), agnoshi (shell `rm` → trump soft-delete)
- **Status**: Planned — still unscaffolded as of 2026-09-27. No `trump` repo exists (local or in the GitHub listing), and no consumer references it yet (crab 0.10.4 still has no trash path).
