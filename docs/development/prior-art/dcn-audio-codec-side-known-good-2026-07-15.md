---
name: DCN 2.1 display-audio — codec-side known-good (live amdgpu)
description: The ATI HDMI codec's state on archaemenid while a tone actually played, captured from /proc/asound with no sudo — the half the BAR5 dump cannot see
type: prior-art
---

# DCN 2.1 Display-Audio — Codec-Side Known-Good

Captured **2026-07-15** on archaemenid (AMD Cezanne; GPU `1002:1638` @ `04:00.0`, HDMI audio controller
`1002:1637` @ `04:00.1`), **while a 440 Hz stereo tone was physically playing** to `hw:0,7` under
Arch + amdgpu.

## ✅ OPERATOR VERDICT — THE SINK IS AUDIBLE (settled 2026-07-15)

**The Acer XB323U emits sound over HDMI under amdgpu. Confirmed by the operator, by ear.**

This had never been verified. Twelve agnos burns assumed it; the only evidence on record was that a
1.55.14-era capture was taken "while Firefox was playing", which proves ALSA *opened* the device and
nothing about whether the monitor made a noise. It mattered enormously: had the panel no usable audio out,
every register on agnos's path could have been perfect and the result would have been exactly what twelve
burns observed.

**Method — a pattern the operator could not have guessed:** rather than accept "I believe I heard a tone"
(the answer that was actually offered first, and which is not evidence), a distinctive 9-second sequence
was played to `hw:0,7` and *then* described: **three short 880 Hz beeps, a pause, then one 300→3000 Hz
rising sweep — repeated twice.** The operator's report matched the pattern. A listener hearing nothing
cannot reproduce that description.

**Consequence: agnos's silence is agnos's bug.** The sink works, the premise of the display-audio arc is
sound, and the next step is the `AFMT_AUDIO_CRC` probe (agnos `[Unreleased]`), which asks the hardware
whether samples physically traverse the encoder instead of echoing our own writes back at us.

This is the half of the path the BAR5 register dump **cannot see**. `scripts/dump-dcn-audio.py` reads the
GPU's BAR5 (`04:00.0`) and shows the DCN's Azalia *endpoint mirror*; this shows the **HDA codec itself**
(`04:00.1`), which is a separate PCI function with its own driver and its own state.

**No sudo required** — `/proc/asound` is world-readable and `/dev/snd/pcmC0D7p` carries an ACL granting the
session user (`user:macro:rw-`), so the tone can be played and the state read without privilege. The
BAR5 half still needs root; run `scripts/capture-hdmi-audio-known-good.sh` for both together.

## Device / pin resolution (the mapping that is easy to get wrong)

The ALSA device numbers are **not sequential and not the pin nid**. Derive them: each `pcmNp/info` carries
`id: HDMI <k>`, and `<k>` is the same ordinal as `eld#0.<k>`.

| ALSA device | `pcmNp/info` id | ELD | codec pin | converter | monitor |
|---|---|---|---|---|---|
| `hw:0,3` | HDMI 0 | `eld#0.0` | `0x03` | `0x02` | — (`monitor_present 0`) |
| **`hw:0,7`** | **HDMI 1** | **`eld#0.1`** | **`0x05`** | **`0x04`** | **Acer XB323U** ✅ |
| `hw:0,8` | HDMI 2 | `eld#0.2` | `0x07` | `0x06` | — |
| `hw:0,9` | HDMI 3 | `eld#0.3` | `0x09` | `0x08` | — |

⚠ **The ELD and the audio pin presence are DYNAMIC — they vanish when the panel sleeps.** Observed live in
one session: `eld#0.1` read `monitor_present 1` / `XB323U`, then all four pins read `0` once the display
slept, then `1` again on wake. **A capture is only valid with the display awake.**

## Codec state WHILE THE TONE PLAYED — this is the known-good

```
Codec: ATI R6xx HDMI
Vendor Id: 0x1002aa01
Subsystem Id: 0x00aa0100

Node 0x04 [Audio Output] wcaps 0x221: Stereo Digital Stripe
  Device: name="HDMI 1", type="HDMI", device=7
  Converter: stream=3, channel=0
  Digital: Enabled
  Digital category: 0x0
  IEC Coding Type: 0x0

Node 0x05 [Pin Complex] wcaps 0x400381: Stereo Digital
  Pincap 0x00000094: OUT Detect HDMI
  Pin Default 0x185600f0: [Jack] Digital Out at Int HDMI
    Conn = Digital, Color = Unknown
    DefAssociation = 0xf, Sequence = 0x0
  Pin-ctls: 0x40: OUT
  Unsolicited: tag=00, enabled=0
  Connection: 1
     0x04
```

```
/proc/asound/card0/pcm7p/sub0/status      /proc/asound/card0/pcm7p/sub0/hw_params
state: RUNNING                            access: RW_INTERLEAVED
delay : 129584                            format: S16_LE
avail : 1488                              subformat: STD
hw_ptr: 189916                            channels: 2
appl_ptr: 319500                          rate: 48000 (48000/1)
                                          period_size: 4096
                                          buffer_size: 131072
```

## What this establishes, and what it does NOT

**Establishes:**
- **The codec-side sequence agnos performs is the same one Linux performs.** `Digital: Enabled` (DIGEN on
  converter `0x04`) and `Pin-ctls: 0x40: OUT` (`PINCTL_OUT_EN` on pin `0x05`) are exactly what agnos's
  digital-broadcast block writes. agnos's HDA constants were independently spec-checked and are correct:
  `WCAP_DIGITAL = 0x200` matches this node's `wcaps 0x221`; `PINCAP_HDMI = 0x80` matches `Pincap 0x94`;
  `PINCTL_OUT_EN = 0x40` matches `Pin-ctls: 0x40`; `HDA_FMT_48K_16_2 = 0x0011` matches the DCN's mirrored
  `AZ_CONVERTER_FORMAT 0x11`.
- **The format agnos streams is the format that works** — S16_LE / 2ch / 48000.
- **The hardware accepts and runs an HDMI audio stream on this pin.** `state: RUNNING`, `hw_ptr` advancing.

**Does NOT establish — read this before treating it as a pass:**
- **`state: RUNNING` does NOT prove the monitor made a noise.** It proves the DMA ran, which is the *same
  class of evidence* as agnos's `lpib` advancing — the exact evidence that read green through twelve mute
  burns. Audibility is a separate question, and here it was answered separately and by ear (see the
  operator verdict above). **Do not let a future capture of this file's registers stand in for that.**

## Deltas against agnos worth recording

- **Stream tag: Linux uses 3, agnos uses 1** (`Converter: stream=3` here; agnos's DCN mirror reads
  `AZ_CHANNEL_STREAM_ID = 0x10` = tag 1, channel 0). Stream tags are **per-link and driver-chosen**, so
  this is legal and self-consistent on both sides — recorded because it is a real difference, not because
  it is suspected. agnos uses tag 1 on *both* controllers, which is fine as they are separate links.
- `codec_cvt_nid` in the ELD reads `0x0` when idle and `0x4` once a stream is bound — i.e. it is a
  *binding* indicator, not static topology. Do not read a `0x0` from an idle capture as a fault.

## Gotchas that cost real time (encoded in the capture script)

- **`ffmpeg -f lavfi -i sine` emits MONO, and an HDMI pin refuses a 1-channel stream**: ALSA rejects the
  open with `cannot set channel count to 1 (Invalid argument)` and ffmpeg dies before a single sample
  moves. **`-ac 2` is mandatory.** This looks alarmingly like a hardware finding and is not one.
- **PipeWire is not a usable path on this box** — WirePlumber currently claims **no ALSA cards at all**
  (`wpctl status` shows Devices: empty, only a Dummy Output sink), and `alsa-utils` is not installed
  (no `aplay`, no `speaker-test`). Play straight to ALSA via `ffmpeg`.
