# AGNOS Desktop Arc — pointer (was a 2026-08-07 session handoff)

⏸ **Paused on 2027-01-01** (operator), after aethersafha 0.22.1. Nothing is half done. Its roadmap says under "Paused" where it goes on: with the burn.

The desktop arc lives in aethersafha:

- state → [`docs/development/state.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/state.md)
- next work and iron checks → [`docs/development/roadmap.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/roadmap.md) (0.18.x) and
  [`docs/development/burn-card-next.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/burn-card-next.md)
- `AE-` ladder and falsified list → [`docs/development/planning/desktop.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/planning/desktop.md)
- last-burn narrative (2026-08-22) → [`docs/development/desktop-arc-handoff.md`](https://github.com/MacCracken/aethersafha/blob/main/docs/development/desktop-arc-handoff.md)

Kernel side → agnos [`docs/development/roadmap.md`](https://github.com/MacCracken/agnos/blob/main/docs/development/roadmap.md).

This file was a session handoff written 2026-08-07 and self-marked stale 2026-08-10; it became this pointer
2026-12-10. Two of its sections are kept below as written 2026-08-07: the instrument lesson (also recorded in
aethersafha `planning/desktop.md` and in
[`iron-nuc-zen-log.md#tracker-15641-desktop-band`](../iron-nuc-zen-log.md#tracker-15641-desktop-band)), and the
gotchas, several of which are recorded nowhere else.

---

### ⛔⛔ The instrument lesson from this arc — do not let it recur

**A PIXEL COUNT CANNOT SEE A LAYOUT DEFECT.** `puka-terminal-test.py` passed the staircase build **before and
after** the fix with byte-identical numbers (4991 → 5176 → 6032): the same characters, in the wrong places.
The gate was blind by construction and the operator's eye was the only oracle that could see it.
⇒ **Whenever an oracle counts a quantity, ask what arrangement it is blind to.** The replacement gate's
thresholds transferred to hardware on the first try *because they were calibrated against the mutant.*

---

## Gotchas that cost real time — do not re-discover them

⛔ **`cyrius build` re-resolves `[deps]` and OVERWRITES the consumer's `lib/<dep>.cyr` from the pinned
tag.** Hand-patching a consumer's materialized lib to add a diagnostic is silently reverted *before the
compiler sees it*. Several instrumented runs were vacuous — they measured the tag while appearing to
measure the fix. **Verify a materialized lib AFTER the build, not before**, or use a `path` override.

⛔ **A CI that never builds a target is not evidence about it.** setu shipped three consecutive
agnos-arm defects through a green pipeline; puka had never been built for agnos at all; agnoshi has the
most thorough CI of the three and still could not see a bug in an `#ifdef CYRIUS_TARGET_AGNOS` arm. All
four repos now build `--agnos` in CI.

⛔ **`dist/*.deps` is not a dep contract.** `cyrius distlib` emits a fixed core subset — 8 leaves where
setu declares 12. A wrong sidecar does not merely mislead a reader: it **switches off `cyrius deps`'
own validation**, so an under-declared consumer builds `OK` with no error. setu corrects its own; every
other lib still has the hole. Turning the check on immediately found crab missing `chrono`.

⛔ **On a record transport, a read is not a peek.** A diagnostic that read the channel to find out *why*
a poll failed consumed the very handshake record it was explaining — the instrumented build failed
differently from the build under diagnosis.

⛔ **Function-local `var X[N]` is N BYTES; module-scope is N×u64.** Per-client arrays sized by the
module rule meant client 1's store at offset 8 smashed adjacent locals — one client worked, two did
not, and it read as an IPC bug for hours.

⛔ **A harness that types must have a key name for every character.** QEMU silently drops an unmapped
`sendkey`, so the guest receives a *different command* than the test believes it sent. A missing `|`
turned `grep . cert.pem | wc` into `grep . cert.pem  wc`; grep prefixed every line with a filename —
which it only does for multiple files — and that was the only tell.

⛔ **Do not let an oracle race the clock.** The terminal gate screendumped on a fixed delay and one run
in three captured before the first present, reporting 0 glyph px on a boot where everything worked. It
now waits for a marker. A timing-dependent oracle that sometimes says zero teaches you to distrust a
real red.

⭐ **Derive expected values from the system, not from a constant you typed.** The streaming gate first
asserted the file's 3232 lines and failed a byte-exact run, because `grep .` correctly drops its 120
blank lines. The guessed constant was wrong, not the kernel.

⛔ **`kprintln` lengths are unverified by the compiler** and `check.sh` catches them — three off-by-one
lengths this session, each of which would have truncated on the console.

⚠ **`stage-tools.sh` keys the binary name on the ROOTFS name**, not the source name, and `--build`
re-resolves deps and wipes local `lib/` overrides. ⚠ `/bin/puka` in the shared rootfs is setu's slim
`present_probe`; `puka-terminal-test.py` overrides it **in its own seed only**, because
`aethersafha-clients-test.py`'s oracle counts present_probe's own colours.
