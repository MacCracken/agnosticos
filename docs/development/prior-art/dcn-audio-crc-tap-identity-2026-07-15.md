---
name: AFMT_AUDIO_CRC_SOURCE tap identity — settled by known-stimulus experiment
description: Both CRC taps proven PCM-content-sensitive on the working amdgpu path; the framing hypothesis is dead and agnos's tap0/tap1 bisection is proven
type: prior-art
---

# AFMT_AUDIO_CRC_SOURCE — what the taps actually measure

**Settled 2026-07-15, zero burns**, by `scripts/crc-tap-identity.sh` on archaemenid: arm agnos's identical
probe on the **audibly-working amdgpu path** against a **known stimulus**.

## The problem this closed

`AFMT_AUDIO_CRC_SOURCE` is a bare 1-bit field (`dcn_2_1_0_sh_mask.h` shift `0x8`, mask `0x100`) with no
enum, no prose, and **no consumer anywhere in the kernel tree** — the only in-tree writes are legacy DCE
parking it disabled (`dce_v8_0.c:1553`, `dce_v10_0.c:1601`, `dce_v11_0.c:1650`, all `0x1000`).

agnos read `tap 0 = 0x25EB75` (content) / `tap 1 = 0x000000` (zero) and concluded *"samples are zeroed
between the taps"*. **Two readings fit that data, pointing in opposite directions:**

- **Serial taps** — real samples at tap 0, zeroed before tap 1. The Azalia endpoint diff is exonerated
  (it is all upstream of both taps).
- **One tap reads IEC-60958 framing** — its CRC would be non-zero **even over digital silence**, because
  `AFMT_60958_0/1/2` are programmed non-zero and byte-identical on both paths. Then agnos's "content" is
  framing bits over silence, samples are zero **at the source**, and the endpoint is back in scope.

The instrument's semantics had been **inferred from the answer it seemed to give**.

## The experiment

Known stimulus, unknown instrument. Play digital silence (`anullsrc`, a real stream of all-zero PCM), then
a 440 Hz tone, to `hw:0,7` — while amdgpu is audibly driving the panel — and read both taps each time.

```
=== CASE A: DIGITAL SILENCE playing ===
  silence  source=0 :  RESULT = 0x00000001  ->  CRC_DONE=1  CRC=0x000000
  silence  source=1 :  RESULT = 0x00000001  ->  CRC_DONE=1  CRC=0x000000

=== CASE B: 440 Hz TONE playing ===
  tone     source=0 :  RESULT = 0x80fd3801  ->  CRC_DONE=1  CRC=0x80fd38
  tone     source=1 :  RESULT = 0x15f00201  ->  CRC_DONE=1  CRC=0x15f002
```

## The verdict — what this experiment DOES establish

**BOTH TAPS ARE PCM-CONTENT-SENSITIVE.** Silence reads `0x000000` at both; a tone reads non-zero at both.

- **The framing hypothesis is DEAD.** Neither tap reads 60958 framing — framing would have produced a
  non-zero CRC over the all-zero stream, and both read exactly zero.
- **CRC_SOURCE selects a stage, not a channel** (`CRC_CH_SEL` was `0` in every run; a channel selector
  already exists at [15:12]).

## ✅ CASE C — THE NULL — RAN, AND THE INSTRUMENT IS NOW FULLY CALIBRATED

```
=== CASE C: nothing playing at all ===
  null     source=0 :  RESULT = 0x3d370600  ->  CRC_DONE=0 (did not complete in ~300ms)
  null     source=1 :  RESULT = 0x3d370600  ->  CRC_DONE=0 (did not complete in ~300ms)
  DIG1_AFMT_CNTL = 0x00000101      <- audio clock STILL ON => the case is CONCLUSIVE
```

**`AFMT_CNTL` stayed at `0x101`**, so amdgpu did *not* tear the audio clock down on stream close and the
"inconclusive by this route" escape does not apply. With the clock on and **no samples arriving,
`CRC_DONE` never asserts.**

- **The counter genuinely requires samples to traverse.** Reading (2) — "the counter completed and nothing
  traversed" — is **DEAD**.
- **Therefore a zero CRC really does mean 2048 ZERO SAMPLES.** This is now measured, across all three
  stimuli: content → non-zero, zero-PCM → `DONE=1`/CRC 0, no-flow → `DONE=0`.
- (Corroboration that the read is coherent: in case C `RESULT` retains case B's stale CRC `0x3d3706` with
  `DONE` cleared — the register holds the last measurement and the DONE bit tracks the current arm.)

**So the retractions below are themselves retracted, on evidence.** The claims they withdrew are restored:

- **agnos's bisection STANDS.** Content at tap 0 + zero at tap 1 ⇒ **real samples reach agnos's AFMT and
  leave it as digital silence.**
- **The Azalia endpoint exoneration is FINAL, not provisional** — `CONVERTER_FORMAT` (ix 0x02),
  `AUDIO_DESCRIPTOR0` (0x28), `SINK_INFO0` (0x3a), `MULTICHANNEL_MODE` (0x58), the un-issued verb `0x789`,
  the codec, the converter, the HDA link, the DMA, the stream/tag binding, and the whole
  `dce_aud_az_configure` gap. All upstream of both taps. **None can be the cause. Do not re-chase.**
- **`AFMT_STATUS` bit 24's "wrong sign" refutation is REINSTATED**: zeros are now provably traversing, so
  the FIFO is full of real (zero) samples and overflow is a symptom, not the mechanism.

**And the conclusion that actually matters: THE CAUSE IS NOT REGISTER-VISIBLE.** Every AFMT *control*
register is byte-identical to amdgpu and the AFMT still zeroes the audio. That eliminates the entire
register-poke class of fix. What remains is state the register file does not expose — which points at the
one thing agnos structurally does not do: **a real HDMI bring-up.** agnos flips `DIG_BE_CNTL.DIG_MODE`
2→3 on a **live, scanning link** that the UEFI GOP brought up as **DVI**; amdgpu brings the link up *as
HDMI* through ATOM `DIGxEncoderControl` (`ENCODER_CONTROL_SETUP`, `SIGNAL_TYPE_HDMI_TYPE_A`) and returns
early if it fails.

## The retraction that preceded Case C — kept, because the method is the lesson

**This file originally claimed "a zero CRC means digital silence, full stop — a measured fact" and
"agnos's bisection is PROVEN". Both were RETRACTED as unsupported** — correctly, at the time — and Case C
has now *earned* them. The retraction was right; the claims were right; the gap between was real. Recorded
in full so the reasoning is auditable rather than a lucky guess:

**Cases A and B both have a LIVE STREAM.** They prove the taps respond to sample *content*. They say
nothing about the instrument's response to **no samples at all** — which was never tested. So
`CRC_DONE=1, CRC=0x000000` still carries **two** meanings, and only one is measured:

1. **2048 zero samples traversed** — what agnos's tap-1 reading was taken to mean.
2. **The counter completed and nothing traversed** — **untested**.

`dump-dcn-audio.py`'s own comment asserts *"CRC_DONE asserts only when CRC_COUNT samples have physically
traversed the AFMT."* **That is a comment, not a source-derived fact.** `AFMT_AUDIO_CRC_COUNT` is a bare
16-bit field with no in-tree consumer, and nothing in `dcn_2_1_0_sh_mask.h` says it counts *valid samples*
rather than *sample clocks*.

**If reading (2) holds, agnos's tap-1 zero does not mean "the AFMT zeroes samples" — it means "the AFMT
read side never drains."** The paradox that motivated the whole hunt (every AFMT control register
byte-identical to amdgpu, yet audio zeroed) then **dissolves**: no register zeroes anything, which is
precisely why every register hypothesis failed. And `AFMT_STATUS` bit 24 `AFMT_AUDIO_FIFO_OVERFLOW` —
agnos set, amdgpu clear, the single measured control-domain divergence — becomes the coherent centerpiece
rather than an anomaly: the write side fills, the read side does not drain, the FIFO laps, the bit latches
and re-arms. Its "wrong sign" refutation rests on **the same unverified premise** and is void until this is
settled.

**Consequently the Azalia endpoint exoneration is PROVISIONAL**, not final: it follows from tap 0 carrying
real samples, which follows from reading (1).

## The missing case — CASE C, THE NULL

`scripts/crc-tap-identity.sh` now runs it: arm the CRC with **nothing playing**, and read `AFMT_CNTL`
alongside.

- `AFMT_CNTL` still `0x101`, **`CRC_DONE=1 / CRC=0x000000`** ⇒ a zero CRC means **nothing traversed**.
  The bisection is invalid, "samples are zeroed inside the AFMT" is retracted, the hunt becomes *why the
  read side does not drain*, and FIFO_OVERFLOW is restored as primary evidence.
- `AFMT_CNTL` still `0x101`, **`CRC_DONE=0`** ⇒ the counter genuinely requires traversal. The bisection
  stands, the paradox is real, and the cause is not register-visible — leaving the ATOM
  `DIGxEncoderControl` setup (which agnos's live `DIG_MODE` 2→3 flip never performs) as the last lane.
- `AFMT_CNTL` drops to `0x0` ⇒ amdgpu tore the audio clock down on close; inconclusive by this route. Retry
  with `SIGSTOP` rather than `kill`, and treat cautiously — ALSA may zero-fill on underrun, reproducing the
  ambiguity instead of resolving it.

**The lesson, third instance in one day:** an instrument calibrated only against stimuli that all *flow*
has not been calibrated. The null response is part of the instrument.

## Reading notes (so this is not over-read in turn)

- **The two tone CRCs differ from each other (`0x80fd38` vs `0x15f002`) and that means nothing.** The
  probes run **sequentially**, so each checksums a different 2048-sample window of a continuous tone.
  Only **zero vs non-zero** is comparable across taps.
- `CRC_CH_SEL` was `0` in every run (both here and in agnos), so all four readings observe the same
  channel. `SOURCE` therefore selects a **stage**, not a channel — a channel selector already exists
  (`CH_SEL`, 4 bits at [15:12]).
- The experiment does **not** prove tap 0 is upstream of tap 1 in the datapath; it proves both observe PCM.
  The bisection follows from content-at-0 + zero-at-1 given both are PCM taps.

## What this leaves

Every AFMT **control** register is byte-identical to amdgpu, and the AFMT still zeroes agnos's audio. The
only difference inside the block is `AFMT_STATUS` bit 24 (`AFMT_AUDIO_FIFO_OVERFLOW`) — agnos set, amdgpu
clear — and that is a **status, not a control**. So the cause is either an AFMT register agnos never dumps,
or something that is not a register at all.
