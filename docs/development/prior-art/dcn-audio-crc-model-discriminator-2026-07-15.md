---
name: AFMT audio CRC — Model A vs Model B, settled by mute experiment
description: Muting the working amdgpu path stops BOTH CRC counters, refuting the shared-input-strobe model; agnos's bisection stands
type: prior-art
---

# AFMT_AUDIO_CRC — the counter is gated per-tap (Model A), settled 2026-07-15

**Zero burns.** `scripts/crc-model-discriminator.sh` on archaemenid. Raw log:
`dcn-audio-crc-model-discriminator-2026-07-15.txt`.

## The question

`AFMT_AUDIO_CRC_CONTROL` is ONE engine (one enable, one counter, one CRC shift register) and `CRC_SOURCE`
is a **single bit** muxing two inputs. amdgpu's DC never reads, writes or references the block — **zero
source ground truth.** Two models fit every stimulus measured to that point:

- **Model A** — the counter is gated by sample-valid **at the selected tap**. agnos's tap-1
  `DONE=1 / CRC=0` then means *2048 zero samples traversed the output stage*.
- **Model B** — ONE counter gated by the **shared input strobe**; `SOURCE` only muxes which data bus feeds
  the CRC. agnos's tap-1 zeros then mean *"2048 samples entered and the tap-1 bus read zero throughout"* —
  **the output stage never fires; samples never leave; nothing zeroes anything.**

Tone, digital silence, and nothing-playing score **identically under both**. The discriminating state —
**input flowing, output stopped** — never occurs naturally on a working path.

## The experiment

Manufacture it, using the encoder's own mute: `enc1_se_audio_mute_control()` is literally
`REG_UPDATE(AFMT_AUDIO_PACKET_CONTROL, AFMT_AUDIO_SAMPLE_SEND, !mute)`, and `dcn20_stream_encoder.c` binds
that same function — Cezanne's live path. DIG1 `AFMT_AUDIO_PACKET_CONTROL` = dword `0x21AA` BASE_IDX 2 =
byte `0x159A8` (arithmetic independently verified). While muted the **input keeps flowing**: HDA DMA runs,
LPIB advances, the codec keeps feeding the AFMT.

```
BASELINE (tone playing):  tap0 DONE=1 CRC=0x0d0827   tap1 DONE=1 CRC=0x81b8cf   AFMT_STATUS=0x40000010
MUTED D1 (bit11 set):     tap0 DONE=0               tap1 DONE=0                AFMT_STATUS=0x41000010
MUTED D2 (bit11 clear):   tap0 DONE=0               tap1 DONE=0                AFMT_STATUS=0x41000010
RESTORED:                 tap0 DONE=1 CRC=0x57bc7a   tap1 DONE=1 CRC=0xba4251
```

## The verdict: MODEL A. Model B is refuted by demonstration.

**Model B predicted `DONE=1, CRC=0x000000` under mute** — its counter is driven by the input strobe, and the
input never stopped. **Both counters stopped dead instead.** The counter is *not* gated by the shared input
strobe.

Confound controlled: D1 (bit11 `AFMT_RESET_FIFO_WHEN_AUDIO_DIS` set) and D2 (bit11 cleared, matching
agnos's non-reset overflowing FIFO) give **identical** results.

**Therefore agnos's tap-1 `DONE=1 / CRC=0x000000` means what it appeared to mean: 2048 samples traversed
that tap and they were ZERO.**

- **agnos's bisection STANDS**: real samples enter the AFMT (tap 0 = `0x25EB75`) and leave as digital
  silence (tap 1 = `0x000000`).
- **The Azalia endpoint / codec / HDA link / DMA / converter / stream-binding exoneration STANDS** — all
  upstream of tap 0.
- **The register-poke class stays closed**: every AFMT control register is byte-identical to a working
  amdgpu.

## agnos matches NEITHER amdgpu state

| | tap 0 | tap 1 | AFMT_STATUS bit24 |
|---|---|---|---|
| amdgpu playing | `DONE=1` content | `DONE=1` **content** | **0** |
| amdgpu muted | `DONE=0` | `DONE=0` | 1 |
| **agnos** | `DONE=1` content | `DONE=1` **ZERO** | 1 |

agnos is in a **third state**: counters running, tap-1 data zero. It is not muted (its counters complete)
and it is not playing (its tap-1 data is zero).

## ⚠ An unreconciled tension — recorded, not explained

**Muting SETS `FIFO_OVERFLOW` on the working path** (`0x40000010` → `0x41000010`), and it is **sticky** — it
remained set after restore because nothing acks it. So on this hardware, overflow accompanies *"output
stopped"*.

But agnos's counters **complete**, which under Model A means samples are traversing the drain. **Fill
outpacing drain while the drain demonstrably runs is not yet reconciled.** Possibilities, none established:
agnos's drain runs but *slower* than 48 kHz; or overflow has a second cause; or the overflow latched once
during setup and agnos's ack/re-read window is measuring something subtler than a steady-state overflow.

Do not resolve this by assertion. It is the next question, not the next answer.

## Method note

The prediction was **pre-registered in the script before the run**, with the decision rule written down and
the confound controlled. It could have landed either way — Model B was a live possibility that would have
invalidated the whole bisection. That is what made it worth running.
