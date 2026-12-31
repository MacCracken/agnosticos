# L1 — VERDICT: VOID (POSITIVE CONTROL DID NOT SOUND)

**archaemenid, 2026-07-24/25, amdgpu-blacklisted boot. Zero agnos burns.**
Session: `l1-bisect-20260724-211713`

## The result

Arm **D** — the POSITIVE CONTROL, which unmutes both BEFORE and AFTER the transmitter edge —
was **SILENT**, with all four validity conditions independently verified:

| condition | evidence |
|---|---|
| feed actually running | `feed_start lpib_advanced=True lpib=4768` |
| ATOM edge actually ran | `#4` ret=0 · `#76 DISABLE` ret=0 (r=30 w=23) · `#76 ENABLE` ret=0 (r=74 w=45) |
| audio actually played | PLAY requested 6 000 000 us, **actual 6 000 351 us** |
| link actually in HDMI mode | `W 0x566F <- 0x10030200`, readback `mode=3`, restored to 2 |

⛔ **This VOIDS the session; it is NOT a negative result about M9.** The pre-registered gate is
`sound(D)`. A positive control that cannot sound means the harness cannot carry audio at all, so
the P-vs-Q comparison carries no information and MUST NOT be reported as "sequencing did not
matter."

## What it licenses

**L1, as a Linux-userspace method, cannot test the M9 hypothesis on this hardware.**

The reason is structural, not a bug to fix. Two measured wedges force the program to be reduced:

| write | outcome | evidence |
|---|---|---|
| `OTG_MASTER_EN` -> 0 (the envelope) | **hard APU wedge** | bisect N0:5 — `W 0x5001 <- 0x80011300` landed, readback `0x80001300` confirmed, box died before the next MMIO read. Reproduced with fbcon UNBOUND, which **falsifies** the "console was scanning it out" hypothesis |
| `FE_SOURCE_SELECT` teardown (BE<->FE bracket) | **hard APU wedge** | battery w2 (Rlit) — `W 0x566F <- 0x10030200 / 0x10030000 / 0x10030200`, died on the third; GPU already returning the bus-error pattern `0xEF0CFC55` on reads |
| `DIG_MODE` 2->3 alone (routing untouched) | **survives** | this session |

agnos performs BOTH wedging writes routinely (M6 and M8e, iron, exit 95) because agnos **owns the
machine**. Those conditions are not reproducible from Linux userspace, so the only program
userspace can execute is a strict SUBSET of agnos's — and that subset does not produce audio.
⚠ The dropped parts (envelope, BE<->FE bracket, E_pulse, E_replay) are plausibly exactly the
parts that matter, which is why this cannot be read as evidence against sequencing.

⚠ **Rlit was excluded** from this run (its 201-write replay wedged the APU twice), so the
session-validity gate was absent. The D failure is its own gate and is sufficient to VOID, but
without Rlit we cannot separate "userspace cannot drive this path" from "our reduced program is
missing something amdgpu does". Both remain live.

## What was ESTABLISHED (all measured, none inferred)

1. **★ ATOM #4 and #76 execute from Linux userspace.** `atom-interp.py`'s LiveCard, never
   previously exercised, drives both tables clean (ret=0, ~3.5 ms). A real PHY DISABLE->ENABLE
   power-cycle from userspace, box surviving. **This overturns the L1 row's premise that the
   edge would have to be a hand-rolled `DIG_BE_CNTL` flip.**
2. **★ agnos's display-pipe bracket is NOT replayable from Linux userspace.** Both halves wedge,
   independently, with the write landing and the readback confirming first.
3. **★ First GOP-DVI register dump the arc has ever had** —
   `dcn-audio-gop-dvi-full-0724.txt`. Every prior "known-good" capture came from an
   amdgpu-DRIVEN pipe, i.e. the complement of amdgpu's work. Notables: the inherited pipe
   already parks `AFMT_AUDIO_PACKET_CONTROL = 0x04000800` (exactly amdgpu's muted-staging
   value) and `HDMI_GC = 0x04` (AVMUTE clear). Also closes **X-7**: `HDMI_CONTROL` on DIG1
   reads `0x00010011`, a value never previously read because `gop-dvi-dump.py:52` omits
   `+ DIG*0x100` and printed DIG0 under a DIG1 label.
4. `DIG_MODE` 2->3 with routing untouched is survivable from userspace.

## Consequence for M9

L1 was to be the cheap discriminator run BEFORE booking `BURN_MODESET_AUDIO`. **It cannot
discriminate.** M9's kernel half is landed and swept green (incl. the M9d-fix, without which
staging never ran and both arms would have been identical non-experiments). The sequencing
question therefore returns to the iron burn, undiminished — L1 neither supports nor refutes it.

⚠ Do not record this as "L1 said sequencing does not matter." L1 said **L1 cannot answer**.
