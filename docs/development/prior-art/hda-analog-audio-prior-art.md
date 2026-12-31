# HDA Analog Audio — Silicon Reference (Intel HDA/Azalia, Realtek ALC897)

Consolidated from `planning/audio-arc-152x-plan.md` + `planning/audio-arc-152x.md`. TRUE → FALSIFIED → OPEN.

## Hardware identity (archaemenid, verified live)

- Controller: PCI **04:00.6**, AMD Ryzen HD Audio **[1022:15e3]** — a standard HDA/Azalia part (Linux binds `HD-Audio Generic`). **NOT** the ACP DSP at `04:00.5`, **NOT** the HDMI audio function at `04:00.1`. All three answer class 0x04 — verify vendor:device to disambiguate.
- Codec: **Realtek ALC897**, id **0x10ec0897**, codec address 0, ~30 widgets from ~NID 0x02.
- Output target: the front headphone jack.
- Probe: `pci_find_by_class(0x04,0x03,0x00)` → HDA MMIO is always BAR0, 64-bit → bus-master mandatory (CORB/RIRB/BDL are all DMA) → register BAR mapped UC.
- GCAP decode: `OSS=bits15:12  ISS=bits11:8  BSS=bits7:3  64OK=bit0`. QEMU `intel-hda` resets GCAP=`0x4401` → OSS=4 / ISS=4.
- Model shipped: **polled, no IRQ** — `INTCTL@0x20` stays 0 for the whole arc (the r8169 `IMR=0` posture).

## Controller register offsets (Linux `hda_register.h` + Intel HDA spec 1.0a)

```
GCAP=0x00      VMIN=0x02      VMAJ=0x03      GCTL=0x08
WAKEEN=0x0C    STATESTS=0x0E  GSTS=0x10
INTCTL=0x20    INTSTS=0x24    WALLCLK=0x30
CORBLBASE=0x40 CORBUBASE=0x44 CORBWP=0x48    CORBRP=0x4A
CORBCTL=0x4C   CORBSTS=0x4D   CORBSIZE=0x4E
RIRBLBASE=0x50 RIRBUBASE=0x54 RIRBWP=0x58    RINTCNT=0x5A
RIRBCTL=0x5C   RIRBSTS=0x5D   RIRBSIZE=0x5E
IC=0x60        IR=0x64        IRS=0x68        # immediate-command path
DPLBASE=0x70   DPUBASE=0x74                   # DMA-position buffer (leave disabled)
SD_BASE=0x80   SD_STRIDE=0x20
```

Stream-descriptor sub-offsets (add to per-stream base):

```
SD_CTL=0x00  SD_STS=0x03  SD_LPIB=0x04  SD_CBL=0x08  SD_LVI=0x0C
SD_FIFOW=0x0E  SD_FIFOSIZE=0x10  SD_FMT=0x12  SD_BDPL=0x18  SD_BDPU=0x1C
```

⛔ `SD_BDPU=0x1B` is an extract artifact and is **WRONG**. The value is `0x1C`.

Bit fields:

```
GCTL_CRST=0x1 (bit0)      STATESTS_MASK=0x7FFF
CORBRP_RST=0x8000         RIRBWP_RST=0x8000
CORBCTL_RUN=0x2           RIRBCTL_DMAEN=0x2
SD_SRST=0x1  SD_RUN=0x2   SD_STREAM_TAG_SHIFT=20
IRS_ICB=0x1  IRS_IRV=0x2
```

## SDnFMT encoding

```
BASE_48K=0x0000   # bit14 CLEAR = 48 kHz base
BASE_44K=0x4000   # bit14 SET   = 44.1 kHz base
BITS_16 =0x0010   # (1<<4)
chan(n) = (n-1) & 0xF
48k/16/2ch  = 0x0011      44.1k/16/2ch = 0x4011
```

48 kHz additionally requires MULT(13:11)=0 and DIV(10:8)=0 — both satisfied by `0x0011`. Encode from named fields, never a literal.

## Verbs, parameters, decodes

```
GET_PARAM=0xF00   GET_CFGDEF=0xF1C   GET_CONNLIST=0xF02  GET_CONNSEL=0xF01
GET_PINSENSE=0xF09 (presence bit31)  GET_PROC_COEF=0xC00
SET_STREAM_FMT=0x200  SET_AMP=0x300  SET_PROC_COEF=0x400  SET_COEF_IDX=0x500
SET_CONNSEL=0x701  SET_POWER=0x705   SET_STREAMID=0x706   SET_PINCTL=0x707
SET_EAPD=0x70C     SET_GPIO_DATA=0x715  SET_GPIO_MASK=0x716  SET_GPIO_DIR=0x717
GET_PARAM sub-ids: VENDOR=0x00 NODECOUNT=0x04 FNTYPE=0x05 WCAP=0x09
                   PCM=0x0A PINCAP=0x0C CONNLEN=0x0E AMP_OUT_CAP=0x12
Widget type = (WCAP>>20)&0xF: DAC=0x0 ADC=0x1 MIX=0x2 SEL=0x3 PIN=0x4
WCAP bit0=STEREO  bit2=OUT_AMP_PRESENT  bit8=CONN_LIST
PINCAP_OUT=0x10 (bit4)   PINCAP_EAPD=0x10000 (bit16)
PINCTL_OUT_EN=0x40  PINCTL_HP_EN=0x80   EAPD_ENABLE=0x02 (bit0=BALANCED, bit2=LR_SWAP)
AMP_OUT_UNMUTE=0xB000 (OUTPUT|LEFT|RIGHT, mute bit7=0, gain [6:0])
mixer input amp = 0x7000 | (idx<<8)
```

**Verb command dword** = `(codec_addr<<28) | (nid<<20) | verb_field`, where `verb_field` is `(verb12<<8)|data8` for 12-bit verbs, or `(verb4<<16)|data16` for the 4-bit verbs `SET_STREAM_FMT(0x2)` and `SET_AMP(0x3)`. A cmd path supporting only one frame shape silently malforms `SET_STREAM_FORMAT` and `SET_AMP` — no fault, wrong bits.

**CONFIG_DEFAULT (`GET_CFGDEF 0xF1C`) decode** (FreeBSD-header-confirmed):

```
default_device = (cfg>>20)&0xF   # 0x0=Line-Out 0x1=Speaker 0x2=HP-Out
port_conn      = (cfg>>30)&0x3   # 0=Jack 1=NONE 2=Fixed 3=Both
location       = (cfg>>24)&0x3F  # geometry + general location (Front vs Rear)
association    = (cfg>>4)&0xF    sequence = cfg&0xF
```

**NODECOUNT** returns start=bits23:16, count=bits7:0. `FNTYPE == 0x01` is the Audio Function Group.
**CONNLEN**: `length=cap&0x7F`, `long_form=cap&0x80`; walk `GET_CONNLIST` at index steps of 4 (short, 4×u8) or 2 (long, 2×u16); a high-bit-set entry expands as a **range** from the previous NID.

## CORB / RIRB init

CORB, exact order (`snd_hdac_bus_init_cmd_io`): `CORBLBASE/CORBUBASE` → `CORBSIZE=0x02` (256 entries) → `CORBWP=0` → **CORBRP two-step reset: write `0x8000`, poll bit15 until SET, write `0`, poll bit15 until CLEAR** (bound each poll ~1000 iters, warn-and-proceed on timeout, matching Linux) → `CORBCTL=RUN`.

⛔ Skipping the poll-set/poll-clear drops the first verbs **silently**. This is the single most-likely-under-implemented step in the whole driver.

RIRB: `RIRBLBASE/RIRBUBASE` → `RIRBSIZE=0x02` → `RIRBWP=0x8000` (single self-clearing write) → `RINTCNT=1` → `RIRBCTL=DMAEN` (bit1 only; bit0 IRQ stays 0).

Send/recv: store at `CORB[++wp]`, write `CORBWP` (doorbell = nvme SQ tail). Poll `RIRBWP != rirb_rp`; read the 8-byte RIRB entry (dword0 = response, dword1 = resp-ex: codec addr + solicited bit); advance `rirb_rp`. Bound every verb poll with a deadline; return error rather than hang.

**Immediate-command path** (`IC/IR/IRS`) does a single-verb round-trip with no ring DMA: write verb to `IC`, set `IRS bit0 (ICB)`, poll until clear and `IRS bit1 (IRV)` set, read `IR`. Sidesteps the CORBRP handshake entirely — useful for presence checks.

## Reset and codec discovery timing

1. If `GCTL bit0 == 1` already, write `STATESTS = 0x7FFF` to clear stale bits. **Never write STATESTS while in reset** (LKML erratum).
2. Enter reset: `GCTL &= ~CRST`; poll `GCTL bit0` until 0 (~100 ms bounded spin budget).
3. **Settle #1 — PLL/codec reset: ≥ 100 µs.**
4. Exit reset: `GCTL |= CRST`; **poll `GCTL bit0` until it reads back 1** — do not assume instantaneous.
5. **Settle #2 — codec discovery: ≥ 521 µs / 25 frames** (HDA 1.0a §4.3 spec floor). Distinct from and **larger than** the 100 µs PLL settle. FreeBSD uses ~1000 µs; **budget 1000 µs** to absorb AMD-vs-QEMU variance.
6. Read `STATESTS@0x0E` in a **re-read loop**, not one fixed spin. Branch: `0x00` = timing / no presence (settle length is first suspect) · `0xFF` = controller read failed / link down (force `codec_mask=0`, a different fault) · one bit set (expect `0x0001`, ALC897 at addr 0) = success.

## Stream arm

- **`sd_base = 0x80 + ISS*0x20`, with ISS read live from GCAP.** ISS=4 → `0x100`. Assert `OSS>=1` first.
- BDL: ≥2 entries, 16 bytes each `{addr_lo u32, addr_hi u32, len u32, flags u32 (bit0=IOC)}`, 128-byte aligned (page-align satisfies).
- Stream reset: `SD_CTL bit0 (SRST)=1`, poll until reads 1; clear, poll until reads 0.
- Program (Linux `setup_controller` order): `SD_CTL` tag `(tag<<20)` → `SD_CBL = total bytes` → `SD_FMT` → `SD_LVI = nentries-1` → `SD_BDPL/SD_BDPU`.
- `SD_FIFOSIZE@+0x10` nonzero = format-accepted sanity check.
- Codec side, same tag and **identical** format word: `SET_STREAM_FMT` on the DAC = the same word written to `SD_FMT`; `SET_STREAMID = (tag<<4)|channel` (tag=1 → `0x10`). **A controller/DAC format mismatch faults the stream.**
- `SD_CTL |= SD_RUN`; `SD_LPIB` advancing = DMA fetching. Poll `SD_LPIB` directly — QEMU only writes back the DMA-position buffer if `DPLBASE bit0` is set; leave it disabled.

## ALC897 output-enable order (the quirk chain)

1. **Realtek COEF init (mandatory).** On NID `0x20`, clear bit5 of COEF index 0x7: `SET_COEF_IDX=0x07` → `GET_PROC_COEF` → val → `SET_COEF_IDX=0x07` → `SET_PROC_COEF = val & ~(1<<5)`. Puts EAPD under verb control; **omitting it is a known no-output cause on ALC892/897.**
2. **`SET_POWER` D0 (0x00)** across AFG, DAC, every mixer/selector hop, and the PIN.
3. **`SET_PINCTL`**: `0x40` (OUT_EN) for line-out, **`0xC0`** (`|HP_EN`) for a headphone-capable jack. The ALC897 front jack is HP-drive capable → `0xC0`.
4. **EAPD**, only if that pin's `PINCAP` has bit16: `SET_EAPD = 0x02`. Candidate pins `{0x0f, 0x10, 0x14, 0x15, 0x17}`.
5. **GPIO fallback**, only if EAPD-only is silent on iron: read the AFG GPIO-count cap, then `SET_GPIO_MASK` / `SET_GPIO_DIR` / `SET_GPIO_DATA` driving GPIO0/GPIO1 high. Board-contingent, not codec-guaranteed.
6. **Unmute + gain** on the DAC out-amp and the PIN out-amp (each if `OUT_AMP_PRESENT`), plus the chosen mixer input amp (`0x7000|(idx<<8)`). **Never ship gain index 0 — on some amps index 0 is the floor (silent).** Read `AMP_OUT_CAP(0x12)` num-steps and set ~75% in bits[6:0], mute bit7=0.

## agnos-side constraints

- **No `usleep`/`udelay`/`mdelay` primitive exists.** Microsecond delays are an **rdtsc-calibrated spin** or a bounded non-posted-MMIO-read count (~0.5–1 µs/read). **Never a bare counting loop** — Zen clock speed varies.
- **Fence doctrine:** `mfence` **only** between two WB writes the device observes. Use a **readback flush**, not a fence, to push a posted MMIO doorbell (the nvme / r8169 `rtl_pci_commit` pattern).
- **Cache attributes (as designed):** CORB/RIRB/BDL WB/coherent; only the PCM ring WC; keep the WC ring and the UC BAR in **different 1 GB PDPT entries**. The real agnos hazard is **2 MB-page memory-type ALIASING** — a later WB map on a 2 MB PDE clobbers a sibling chunk an earlier remap set WC/UC. (⚠ iron corrected the WC half — see FALSIFIED.)
- **Syscall band #64–#69**: `snd_open`64 (→ `snd_id` 0..3, auto-released on proc exit) · `snd_config`65 · `snd_write`66 (blocking) · `snd_close`67 · `snd_drain`68 (blocking) · `snd_avail`69 (non-blocking, IF=0-safe). `snd_config` packs **`fmt_packed = (channels<<16) | (bit_depth<<8) | alsa_fmt`** — the `udp_send` packing precedent, collapsing ALSA's 608-byte HW_PARAMS to one call. Default 48k/2ch/S16_LE. Blocking calls gate `is_user_range(buf,len)` **before** opening the sti-window. The band moved from #63–#68 because **`symlink#63` landed first** (agnos 1.51.0).
- **Resample lives in the PRODUCER, not the kernel.** `snd_config` accepts native rates only (44100 / 48000), 16-bit, stereo; anything else is `-EINVAL`. 44100 is the DOOM path (`0x4011`, genuine 44.1 kHz — the one place that literal is correct); 48000 is the generic path (`0x0011`). **11025 Hz is format-register-legal via DIV=/4 (`0x4311`) but unadvertised in `AC_PAR_PCM` and unreliable on real silicon — never a path.**

## ⛔ FALSIFIED

**R1 — "SDnFMT `0x4011` means 48 kHz."** FALSE. Bit14 SET selects the **44.1 kHz** base; 48k/16/2ch is `0x0011`. A 48 kHz stream programmed `0x4011` plays ~8.1 % flat (44100/48000 = **−1.47 semitones**). Confirmed false four separate ways (Linux `hda_register.h`, Intel HDA 1.0a, FreeBSD headers, the QEMU model). **THE TRAP: QEMU's wav-RMS smoke MASKS it entirely** — acoustic energy is rate-invariant and QEMU silently resamples, so a wrong-base stream still passes RMS>0.

**R2 — "The front jack is the ALC897's Line-Out; select the Line-Out pin at the lowest sequence."** FALSE. On a real ALC897 the front headphone jack is almost always tasked **HP-Out (`default_device` 0x2)**, and pin `0x14` is frequently retasked to **Speaker** by board firmware. Sequence only orders channels **within one Association** — it is not a headphone-vs-line tie-breaker. Correct rule: accept **BOTH** HP-Out(0x2) and Line-Out(0x0) candidates, **reject `port_conn == 1 (NONE)`** (phantom pins advertise output device types with no connector), prefer `location == Front` and a jack-detect-capable pin, resolve the DAC by a **real connection-list walk** (follow `GET_CONNSEL` through Mixer/Selector hops, `SET_CONNSEL` to steer a Selector, verify the terminal is type DAC). **Never hardcode NID 0x14 or 0x1b** — keep them only as a sanity-check log line.

**R3 — "The output stream descriptor base is 0x160."** FALSE — that literal only holds if `ISS==7`. It is `sd_base = 0x80 + ISS*0x20` with ISS read live from GCAP (ISS=4 → `0x100`). **`0x80` itself is SDI0, an INPUT descriptor — arming it drives a capture stream, producing silence with no fault.**

**R4 — "Insert an `mfence` between the verb write and the CORBWP doorbell."** Unnecessary. With CORB mapped WB and CORBWP mapped UC, the two stores are already architecturally ordered on x86 (matching agnos's fence-free nvme doorbell). Surviving doctrine is narrower: `mfence` **only** between two WB writes the device observes; use a **readback flush**, not a fence, to push a posted MMIO doorbell.

**R5 — "RIRB has a phase/ownership bit like the nvme completion queue."** FALSE. RIRB has **no phase bit at all**; the nvme phase-tag poll does not transfer. Shadow a software `rirb_rp` and compare against `RIRBWP` with manual wrap; **zero the RIRB on init** so a stale entry cannot be misread; check `RIRBSTS bit2` (overrun) and keep the ring drained every verb.

**⛔ QEMU does NOT validate the codec graph walk.** QEMU's codec is a 3-node linear graph (AFG1 → DAC2 → PIN3), one LINE_OUT pin, no selector, no mixer, no EAPD, no amp model. It gates verb-ring **TRANSPORT** only (a `GET_PARAM(0, VENDOR_ID)` round-trip). The graph walk, CONFIG_DEFAULT pin selection and the COEF/EAPD/GPIO amp-enable chain are **iron-gated and QEMU-invisible**.

**⛔ Kernel-side resampling was REJECTED.** `cyrius-doom` already up-converts host-side in `audio_tick` (11025-mono-U8 → 44100-stereo-S16, exact 4× integer upsample, no drift/filter), and real codecs reject S8/mono/11025 at the analog jack anyway. A kernel converter would be redundant work on the wrong side of the ABI and would put a per-sample CPU convert inside the polled tick.

## Iron corrections to the above (agnos 1.52.5–1.52.8, archaemenid)

> Burn record: `iron-nuc-zen-log.md` tracker `{#tracker-152x-cycle}`. There is **no `.txt` capture** for this arc — archaemenid has no serial, and the analog burns were judged **by ear**. `prior-art/hda-codec-known-good-716.txt` is the **ATI R6xx HDMI** codec (`0x1002aa01`), a different function and a different arc — do not read it as ALC897 evidence.

- **THE first-tone fix was jack-detect priority, not CONFIG_DEFAULT.** Four instrumented burns; the all-output-pins `GET_PINSENSE` dump read `sense=0` on the config-default pick. BIOS config-default is fiction; jack-detect is ground truth. Three more iron-only ALC897 gates landed with it: **summing-mixer all-input unmute**; **EAPD broadcast to ALL output pins** (Linux `patch_alc662` / `alc_auto_setup_eapd`), not just the selected one; COEF idx7-clear-bit5 confirmed correct as specified.
- **⛔ The WC PCM ring was a no-op lie.** The ring was `vmm_remap_wc_2mb`'d on the **identity alias** while refill writes went through the **WB direct-map alias** returned by `pmm_kva_for_access`. B4 played anyway *because x86 PCIe DMA is cache-coherent*. The PCM ring is now honestly **WB/coherent** like every other agnos DMA ring — no WC, no sfence.
- **⛔ The ring's cached CPU VA must be the direct-map alias** (`DIRECTMAP_BASE + phys`, mirrored into every CR3), never the low identity VA — a phys below 256 MB lives in each process's **own** `PDPT[0]`, absent from a ring-3 CR3, so `snd_open#64`'s 64 KB zero-fill `#PF`'d the caller (`run: exit 142`). Same class as the 1.50.x PMM-bitmap bug.
- **⛔ LPIB is NOT the echo root.** Replacing the LPIB-absolute read with a fixed 480-frames-per-100 Hz-tick delta **REGRESSED** (4–5 repeats vs 1) — the servicer cadence is not a clean 100 Hz on iron, so the delta over-counted. Reverted; LPIB-absolute is robust to cadence jitter.
- **⛔ The TRUE echo/underrun root was an uncalibrated LAPIC timebase.** The timer was armed with a hardcoded `10000000` reload tuned to QEMU's ~1 GHz emulated bus; real Zen's LAPIC input is ~12× lower, so the "100 Hz" timebase actually ran **~8.3 Hz** — starving the 100 Hz HDA servicer *and* running the whole clock ~12× slow (a 6-hour soak clocked ~30 min uptime). Fixed at 1.52.8 by boot-time **PIT channel-0 calibration** of the LAPIC ÷1 frequency (sanity-banded, 10M fallback), plus a `snd_close` ring-silence so a final SFX cannot loop after a program exits.
- **Reusable rule:** a producer feeding a **free-running DAC** ring must be `snd_avail`-driven to a **deep** buffer target, never a fixed per-tick push on a quantized game/timer clock.

**Arc outcome:** shipped **agnos 1.52.0 – 1.52.8**, iron-validated — DOOM with real WAD `DS*` sound out the archaemenid front headphone jack during actual gameplay (2026-07-05).

## OPEN

- GPIO amp-gating fallback (quirk step 5) was never exercised — EAPD-only sufficed on this board. Board-contingent for any other target.
- IRQ escalation (a real BCIS → IDT vector) remains the fallback if underrun crackle reappears; the arc shipped polled.
- `AUDIO_AGNOS_TARGET` latency trim: 12288 frames (~256 ms, deepened to mask the then-unfixed slow clock) → ~60–90 ms for snappier in-game SFX.
- HDMI audio (the `04:00.1` function, a separate codec and stream from the analog ALC897) is a distinct arc — see the DCN/HDMI-audio prior-art set, not this document.
