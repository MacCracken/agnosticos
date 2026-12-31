---
name: GPU / display / HDMI-audio prior art — the measured record
description: One doc for the DCN 2.1 display, HDMI-audio and GPU-raster arcs — register answer keys, offset audit, instrument calibration, burn ledger, falsified list, rung ladder, benchmarks, and the index mapping every .txt capture to its claim
type: prior-art
---

# GPU / Display / HDMI-Audio — Prior Art

Every number here was bought with an iron burn on archaemenid. `.txt` captures named below are the raw
evidence and are never edited.

---

# PART 1 — WHAT IS TRUE

## 1.1 Platform identity

| Thing | Value |
|---|---|
| Box | archaemenid — AMD Cezanne APU, x86_64, 4 CPUs, 62305 MB usable, RAM top `0x1030000000` |
| GPU | `1002:1638` at PCI `0000:04:00.0`, gfx90c / DCN 2.1, umr asic name `green_sardine` |
| BAR5 | size `0x80000`, mapped UC; observed base `0xfcb00000` |
| VRAM | 3072 MB (UMA carveout via framebuffer aperture) |
| HDMI-audio function | **separate PCI function** `1002:1637` at `04:00.1` |
| HDA controller | `1022:15e3`, OSS=4 ISS=4, v1.0 |
| Analog codec | `0x10ec0897` (Realtek ALC897) |
| HDMI codec | ATI R6xx HDMI, Vendor Id `0x1002aa01`, Subsystem `0x00aa0100`, Revision `0x100700` |
| Panel | Acer XB323U over HDMI |
| NIC (context) | r8169 at `0xfcf04000` |

## 1.2 Register bases and the ftrace decode rule

```
SEG1 (BASE_IDX 1) = 0xC0        SEG2 (BASE_IDX 2) = 0x34C0
byte address = (SEG + dword_offset) * 4
```

⛔ **amdgpu ftrace prints BAR5-ABSOLUTE dword indices.** Subtract `0x34C0` for BASE_IDX 2 and `0xC0` for
BASE_IDX 1 *before* looking a symbol up in `dcn_2_1_0_offset.h`. Worked examples: abs `0x556F` =
`DIG0_DIG_BE_CNTL`, abs `0x566F` = `DIG1_DIG_BE_CNTL` — **DIG back-end registers, NOT PHY.** Three
independent verifiers nearly mis-decoded these.

Dump-header convention after the M12 fix: `(offset value, both decimal; rd=+0x34C0  rd1=+0xC0  rda=absolute)`.
The pre-fix header said `(rd offset value, both decimal; rd1 = BASE_IDX 1)` and had no absolute form — which
is why the first M12-pixclk group read zero (see §3.7).

## 1.3 Display link — measured repeatedly

| Quantity | Value |
|---|---|
| Active | 2560 x 1440 |
| Total | 2720 x 1481 (blanking 160 x 41) |
| Field reads | `OTG_H_TOTAL` = 2719 (=2720), `OTG_V_TOTAL` = 1480 (=1481) |
| Refresh | 59951 mHz; independent windows agree to **5–13 ppm** |
| Pixel clock | `pixclk_100hz` 2415014–2415020 → 241502–241503 kHz, **11–13 ppm** off the 241500 kHz step |
| DPREFCLK | **598,875,000** (`0x23B21B78`) at `DP_DTO0_MODULO`, BASE_IDX 1 dword `0x82` (abs dword 322) |

The DPREFCLK read is the hardware anchor proving the DCCG BASE_IDX-1 base + offsets are right.

Timing anchors on the GOP pipe: `H_SYNC_A 0x1B2C = 0x00200000`, `V_SYNC_A 0x1B37 = 0x00050000`,
`OTG_CONTROL 0x1B41 = 0x80011301` (lit). `V_TOTAL_MIN/_MAX` (`0x1B30`/`0x1B31`) read **0** on the GOP pipe
where amdgpu programs 1480, and `V_TOTAL_CONTROL 0x1B33 = 0` corroborates ⇒ MIN/MAX writes are INERT until
the SEL bits are set; the raster change lands through `V_TOTAL` alone.

Surface-vs-raster: the firmware leaves an **800x600 surface DCN-scaled up to 2560x1440**. HUBP viewport abs
`0x5EA` = `0x02580320` = 800 x 600; real pitch `0x607` = 832 px (800 aligned up to 64); `SCL_MODE 0x0CEC` = 1
(active, not bypass=6). The 1.33x-wide-ellipse artifact is exactly (2560/800)/(1440/600) = 1.333.

---

## 1.4 THE ANSWER KEYS — amdgpu-playing vs GOP-DVI inherited

Two columns, both kept. **Left** = `dcn-audio-live-amdgpu-known-good-2026-07-15.md` (36 DIG regs x 5 encoders
+ 34 Azalia ordinals x 8 endpoints, captured while a tone was AUDIBLY playing). **Right** =
`dcn-audio-gop-dvi-full-0724.txt` (98 registers, 2026-07-24, amdgpu blacklisted via `l1.py --bisect N0:4`).

⭐ **The GOP-DVI capture is the artifact the arc lacked for its whole first half.** Every earlier
"known-good" came from an amdgpu-DRIVEN pipe — i.e. the *complement* of amdgpu's work. This is the state
agnos actually inherits at boot. It is irreplaceable without another amdgpu-blacklisted boot.

| Register | amdgpu-playing (HDMI) | GOP-DVI inherited |
|---|---|---|
| `DIG1_DIG_BE_CNTL` | `0x10030200` (DIG_MODE=3 HDMI, FE_SOURCE_SELECT=0x2) | `0x10020200` (DIG_MODE=2 DVI, FE_SOURCE_SELECT=0x2) |
| `DIG1_DIG_BE_EN_CNTL` | `0x00000101` | `0x00000101` |
| `DIG1_DIG_FE_CNTL` | `0x01000100` | `0x01000000` |
| `DIG1_HDMI_CONTROL` | `0x00010019` | `0x00010011` |
| `DIG1_HDMI_STATUS` | `0x00000000` | — |
| `DIG1_HDMI_AUDIO_PACKET_CONTROL` | `0x00000010` | `0x00000010` |
| `DIG1_HDMI_ACR_PACKET_CONTROL` | `0x00011000` | `0x00010000` |
| `DIG1_HDMI_VBI_PACKET_CONTROL` | `0x00000031` | `0x00000000` |
| `DIG1_HDMI_INFOFRAME_CONTROL0 / 1` | `0x00000010` / `0x00000200` | `0` / `0` |
| `DIG1_HDMI_GENERIC_PACKET_CONTROL0 / 1` | `0x00000003` / `0x00000002` | `0` / `0` |
| `DIG1_HDMI_GC` | `0x00000004` (AVMUTE clear) | `0x00000004` (AVMUTE clear) |
| `DIG1_HDMI_DB_CONTROL` | `0x00001000` | `0x00010010` |
| `DIG1_AFMT_AUDIO_PACKET_CONTROL2` | `0x00000300` | `0x00000000` |
| `DIG1_AFMT_GENERIC_HDR` | `0x000d0282` | `0xF6ADB4AC` (garbage) |
| `DIG1_AFMT_GENERIC_0` | `0x80885e8f` | `0x82EBFD3E` (garbage) |
| `DIG1_AFMT_GENERIC_1` | `0x00000000` | `0x8174F5BE` |
| `DIG1_AFMT_GENERIC_2` | `0x000005ca` | `0x49AFF47E` |
| `DIG1_AFMT_GENERIC_3` | `0x00000aa1` | `0xD5A6ADD1` |
| `DIG1_AFMT_GENERIC_4..7` | `0` / `0` / `0` / `0` | `0xB3A77026` / `0xFB1697B8` / `0xAD708EE4` / `0xCF8AFCD5` |
| `DIG1_HDMI_ACR_STATUS_0` | **`0x3af5c000`** | `0` |
| `DIG1_HDMI_ACR_STATUS_1` | `0x00001800` | — |
| `DIG1_HDMI_ACR_32_0 / _1` | `0x3af5c000` / `0x00001000` | `0` / `0` |
| `DIG1_HDMI_ACR_44_0 / _1` | `0x3af5c000` / `0x00001880` | `0` / `0` |
| `DIG1_HDMI_ACR_48_0 / _1` | `0x3af5c000` / `0x00001800` | `0` / `0` |
| `DIG1_AFMT_AUDIO_INFO0 / INFO1` | `0x00000170` / `0x00000000` | `0x00000170` / — |
| `DIG1_AFMT_60958_0 / _1 / _2` | `0x00100000` / `0x00200000` / `0x00876543` | `0` / `0` / `0` |
| `DIG1_AFMT_AUDIO_CRC_CONTROL` | `0x00000000` (**amdgpu never arms it**) | — |
| `DIG1_AFMT_AUDIO_CRC_RESULT` | `0x00000000` | — |
| `DIG1_AFMT_STATUS` | `0x40000010` | `0x00000000` |
| `DIG1_AFMT_AUDIO_PACKET_CONTROL` | `0x00000801` | **`0x04000800`** (exactly amdgpu's *muted-staging* value) |
| `DIG1_AFMT_VBI_PACKET_CONTROL / 1` | `0` / `0` | `0` / `0` |
| `DIG1_AFMT_INFOFRAME_CONTROL0` | `0x00000000` | `0x00000000` |
| `DIG1_AFMT_AUDIO_SRC_CONTROL` | `0x00000001` | `0x00000000` |
| `DIG1_AFMT_CNTL` | `0x00000101` | `0x00000100` |
| `DCCG_AUDIO_DTO_SOURCE` | `0x00000000` | **`0x00000030`** |
| `DCCG_AUDIO_DTO0_PHASE` | `0x0003a980` | `0x00000000` |
| `DCCG_AUDIO_DTO0_MODULE` | **`0x0024d998`** | **`0x00000001`** |
| `DCCG_AUDIO_DTO1_PHASE / MODULE` | `0x00000000` / `0x00000001` | — |
| `DP_DTO0_PHASE / MODULO` | `0x0e64ff60` / `0x23b21b78` | `0x00000000` / `0x23b21b78` |
| `OTG0_PIXEL_RATE_CNTL` | `0x00000000` | `0x00000000` |
| `OTG0_PHYPLL_PIXEL_RATE_CNTL` | `0x00000001` (PIXEL_RATE_SOURCE=1) | — |
| `OTG1_PIXEL_RATE_CNTL` | `0x0000c000` (DIO_FIFO_ERROR [15:14] = 0x3) | — |
| `DCHUBBUB_ARB_DRAM_CNTL` | `0x00000000` | `0x00000002` |

GOP-DVI additional reads (all `dcn-audio-gop-dvi-full-0724.txt`, absolute dword):
`OTG_CONTROL 0x5001 = 0x80011301` · `OTG_H_TOTAL 0x4FEA = 0x00000A9F` (2720) ·
`OTG_H_BLANK_START_END 0x4FEB = 0x00700A70` · `OTG_H_SYNC_A 0x4FEC = 0x00200000` ·
`OTG_V_TOTAL 0x4FEF = 0x000005C8` (1481) · `OTG_V_TOTAL_MIN/MAX 0x4FF0/0x4FF1 = 0/0` ·
`OTG_V_BLANK_START_END 0x4FF6 = 0x002605C6` · `OTG_V_SYNC_A 0x4FF7 = 0x00050000` ·
`OTG_FRAME_COUNT 0x500C = 0x000073AF` · `OTG_CLOCK_CONTROL 0x5046 = 0x00010101` ·
`OTG_VSTARTUP_PARAM 0x5047 = 0x0000000D` · `OTG_VUPDATE_PARAM 0x5048 = 0x014002A8` ·
`OTG_VREADY_PARAM 0x5049 = 0x0000012C` · `OPTC_DATA_SOURCE_SELECT 0x4F8B = 0x0000F000` ·
`OPTC_INPUT_CLOCK_CONTROL 0x4F8F = 0x00000006` · `OPP_PIPE_CONTROL 0x4D4C = 0x00000003` ·
`VTG0_CONTROL 0x39E8 = 0x85C40000` · `DPG_CONTROL 0x4D14 = 0x00000030` ·
`DIG0/2/3/4 DIG_BE_CNTL = 0x00010000`, `BE_EN_CNTL = 0x00000100`, `FE_CNTL = 0` (all off) ·
`DMCUB_INBOX1_WPTR 0x6740 = 0x00000000`.

**Live amdgpu Azalia endpoint 1 ordinals** (`--az`): `ix0x01 WIDGET_CAPS 0x221` · `ix0x02 CONVERTER_FORMAT
0x31` in the 07-15 capture but **`0x11` in the 07-16/07-17 captures** — a real observed variance between two
"amdgpu playing" snapshots; `0x11` = 48 kHz / 16-bit / 2ch, which is what agnos writes · `ix0x03
CHANNEL_STREAM_ID 0x30` (tag 3) · `ix0x04 DIGITAL_CONVERTER 0x1` · `ix0x05 STREAM_FORMATS 0x1` · `ix0x06
SUPPORTED_SIZE_RATES 0x00020070` · `ix0x21 PIN_CAPS 0x94` · `ix0x23 PIN_SENSE 0x7fffffff` · `ix0x24
WIDGET_CONTROL 0x40` · `ix0x25 CHANNEL_SPEAKER 0x00010001` · `ix0x28 AUDIO_DESCRIPTOR0 0x07070701` · `ix0x36
MULTICHANNEL_ENABLE 0x1` · `ix0x38 RESPONSE_HBR 0x1` · `ix0x3a SINK_INFO0 0x07757204` · `0x3b 0x00000007` ·
`0x3c 0x5558859e` · `0x3d 0x0d989449` · `0x3e 0x32334258` · `0x3f 0x00005533` · `0x40-0x42 0` · `ix0x54
HOT_PLUG_CONTROL 0x80000000` · `ix0x56 RESPONSE_CONFIGURATION_DEFAULT 0x185600f0` · `ix0x58
MULTICHANNEL_MODE 0x1` · `ix0x63 DIGITAL_OUTPUT_STATUS 0x1` · `ix0x67 CODING_TYPE 0` · `ix0x68
FORMAT_CHANGED 0` · `ix0x6b AUDIO_ENABLE_STATUS 0x1`.

## 1.5 PHY / RDPCS — identical on both pipes, and read-safe

`dcn-gop-dvi-readonly-0720.txt` vs `dcn-amdgpu-hdmi-phy-0720.txt`, same box, both read-only. The entire
PHY/RDPCS block reads **identically** on the GOP-DVI pipe and the amdgpu-HDMI pipe:

```
UNIPHYA_LINK_CNTL      0x5d2d  0x01000100      UNIPHYB_LINK_CNTL      0x5d2f  0x00000100
UNIPHYA_CHANNEL_XBAR   0x5d2e  0x03020100      UNIPHYB_CHANNEL_XBAR   0x5d30  0x11000302
RDPCSTX0_RDPCSTX_CNTL  0x5df0  0x00d00000      RDPCSTX1_RDPCSTX_CNTL  0x5ec8  0x00d1f000
RDPCSTX0_PHY_CNTL0     0x5e00  0x30300204      RDPCSTX1_PHY_CNTL0     0x5ed8  0x30300304
RDPCSTX0_PHY_CNTL6     0x5e06  0x001d3333      RDPCSTX1_PHY_CNTL6     0x5ede  0x001d4444
```

Both dumps end `GROUP C completed without hanging -> the 0x5Dxx domain is read-safe for agnos.` That was the
first agnos-side touch of the `0x5Dxx` domain.

Also identical across both pipes: `OTG0_OTG_STATUS 0x00020002`, `DIG1_DIG_LANE_ENABLE 0x056a1 = 0x0000010f`.
Differing: `OTG0_OTG_CONTROL` `0x80011301` (GOP, 800x600 fb) vs `0x80010301` (amdgpu, 1440p);
`OTG0_STATUS_FRAME_COUNT` `0x000088c0` vs `0x0000343e`.

**Categorical phyid rule, recorded in both dumps:** *the DIG that is LIVE with `DIG_MODE != 0` names the phyid
the ATOM tables must target.* On this box that is **DIG1** (DIG_ENABLE=1, DIG_MODE=2 or 3,
FE_SOURCE_SELECT=0x2). DIG0 is off (DIG_MODE=1 DP, DIG_ENABLE=0).

## 1.6 P4 HUBP crack — the read-only anchor idiom

`dcn-hubp-regdump-p4-anchor-iron-0720.txt`, 1.55.27. Read-only HUBP dump anchored the real viewport and pitch
against known geometry. This idiom ended ~8 burns of derived-offset guessing.

```
gpu: scanout sw_mode 0 dcc 0 hubp_pitch_px 832 fb_pitch_by 10240 pixfmt 8
gpu: reg603 pitch_px 0 reg609 prim_hi 0 reg60b sec_hi 244
gpu: real pitch 0x603 differs from fb stride -- narrow/scaled surface, fix 0x603
rd 1488 960051513   rd 1509 8          rd 1511 128        rd 1514 39322400
rd 1518 39322400    rd 1521 89981696   rd 1523 806289410  rd 1524 15798545
rd 1526 256         rd 1527 67108864   rd 1534 387389207  rd 1543 832
rd 1547 244         rd 1551 244        rd 1563 68157440   rd 1564 64
rd 1568 327680      rd 1574 244        rd 1580 85         rd 1581 110231552
rd 1582 3758098602  rd 1583 134217728  rd 1591 3997696    rd 1592 4009984
```

---

## 1.7 REGISTER-OFFSET AUDIT — 105/105, zero burns

`dcn-audio-register-offset-audit-0720.md`, 2026-07-20. **105 of 105 agnos audio-block register offsets match
Linux v6.6 `dcn_2_1_0_offset.h` + `dce_11_0_d.h` EXACTLY. 0 mismatches. Every `_BASE_IDX` correct.**
The offset-correctness axis is CLOSED; no `gpu_regs.cyr` change is warranted.

Headers fetched **raw via `curl`, NOT WebFetch** — WebFetch's summariser garbles hex (the documented ATOM
lesson). sha256 prefixes: `dcn_2_1_0_offset.h` = `068e063f6801ccab…`, `dce_11_0_d.h` = `2481a7c7a22be120…`.

**Why the byte-identical diff could not have caught a mislabelled offset:** `scripts/dump-dcn-audio.py`
hardcodes the **same offsets** as `gpu_regs.cyr` and reads them on **both** the agnos-silent and
amdgpu-playing sides. A wrong offset reads the same wrong register on both sides → byte-match → invisible.
The value-class diff inherited agnos's labels; it never validated them.

**Why the HUBP block was wrong and the audio block is right:** HUBP DCSURF offsets were **DERIVED** by
counting from one anchor (`0x60A`) and the count was wrong — agnos labelled `0x607`
`DCSURF_SURFACE_PITCH`, but `0x607` is actually `DCSURF_SURFACE_EARLIEST_INUSE_C` and the real pitch is
`0x603`. The audio-block offsets were each **looked up BY NAME** against `dcn_2_1_0_offset.h` + umr's
`green_sardine.asic`. All 105 right.

**Two near-misses that are NOT bugs** (recorded so they are not re-flagged):
- `AUDIO_ENABLE_STATUS = 0x6B` is `ixAZALIA_F0_AUDIO_ENABLE_STATUS`, a function-level `F0_AUDIO_*` register,
  **not** an `F0_CODEC_*` one — a grep for the `_CODEC_` infix misses it. Read-only diagnostic, not a gate.
- `GPU_AZ_IX_SINK_INFO0 = 0x3A` is correct **0-based**, matching
  `ixAZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO0 = 0x3a`. There is no off-by-one.

### Appendix — full 105-row reconciliation, verbatim

```
agnos register                                agnos   header  verdict
----------------------------------------------------------------------
GPU_AZ_IX_AUDIO_DESCRIPTOR0                   0x00028 0x00028  OK
GPU_AZ_IX_AUDIO_DESCRIPTOR1                   0x00029 0x00029  OK
GPU_AZ_IX_AUDIO_DESCRIPTOR2                   0x0002a 0x0002a  OK
GPU_AZ_IX_AUDIO_ENABLE_STATUS                 0x0006b 0x0006b  OK
GPU_AZ_IX_CHANNEL_SPEAKER                     0x00025 0x00025  OK
GPU_AZ_IX_CODING_TYPE                         0x00067 0x00067  OK
GPU_AZ_IX_CONV_DIGITAL_CONVERTER              0x00004 0x00004  OK
GPU_AZ_IX_CONV_FORMAT                         0x00002 0x00002  OK
GPU_AZ_IX_CONV_STREAM_ID                      0x00003 0x00003  OK
GPU_AZ_IX_CONV_WIDGET_CAPS                    0x00001 0x00001  OK
GPU_AZ_IX_DIGITAL_OUTPUT_STATUS               0x00063 0x00063  OK
GPU_AZ_IX_FORMAT_CHANGED                      0x00068 0x00068  OK
GPU_AZ_IX_HOT_PLUG_CONTROL                    0x00054 0x00054  OK
GPU_AZ_IX_LPIB                                0x00065 0x00065  OK
GPU_AZ_IX_MULTICHANNEL_ENABLE                 0x00036 0x00036  OK
GPU_AZ_IX_MULTICHANNEL_MODE                   0x00058 0x00058  OK
GPU_AZ_IX_PIN_CAPS                            0x00021 0x00021  OK
GPU_AZ_IX_PIN_SENSE                           0x00023 0x00023  OK
GPU_AZ_IX_PIN_WIDGET_CONTROL                  0x00024 0x00024  OK
GPU_AZ_IX_RESPONSE_CFG_DEF                    0x00056 0x00056  OK
GPU_AZ_IX_RESPONSE_HBR                        0x00038 0x00038  OK
GPU_AZ_IX_RESPONSE_LIPSYNC                    0x00037 0x00037  OK
GPU_AZ_IX_SINK_INFO0                          0x0003a 0x0003a  OK
GPU_AZ_IX_SINK_INFO1                          0x0003b 0x0003b  OK
GPU_AZ_IX_SINK_INFO2                          0x0003c 0x0003c  OK
GPU_AZ_IX_SINK_INFO3                          0x0003d 0x0003d  OK
GPU_AZ_IX_SINK_INFO4                          0x0003e 0x0003e  OK
GPU_AZ_IX_SINK_INFO5                          0x0003f 0x0003f  OK
GPU_AZ_IX_SINK_INFO6                          0x00040 0x00040  OK
GPU_AZ_IX_SINK_INFO7                          0x00041 0x00041  OK
GPU_AZ_IX_SINK_INFO8                          0x00042 0x00042  OK
GPU_R_AFMT_60958_0                            0x020a0 0x020a0  OK
GPU_R_AFMT_60958_1                            0x020a1 0x020a1  OK
GPU_R_AFMT_60958_2                            0x020a7 0x020a7  OK
GPU_R_AFMT_AUDIO_CRC_CONTROL                  0x020a2 0x020a2  OK
GPU_R_AFMT_AUDIO_CRC_RESULT                   0x020a8 0x020a8  OK
GPU_R_AFMT_AUDIO_INFO0                        0x0209e 0x0209e  OK
GPU_R_AFMT_AUDIO_INFO1                        0x0209f 0x0209f  OK
GPU_R_AFMT_AUDIO_PACKET_CONTROL               0x020aa 0x020aa  OK
GPU_R_AFMT_AUDIO_PACKET_CONTROL2              0x0207c 0x0207c  OK
GPU_R_AFMT_AUDIO_SRC_CONTROL                  0x020ad 0x020ad  OK
GPU_R_AFMT_CNTL                               0x020e6 0x020e6  OK
GPU_R_AFMT_GENERIC_0                          0x0208d 0x0208d  OK
GPU_R_AFMT_GENERIC_1                          0x0208e 0x0208e  OK
GPU_R_AFMT_GENERIC_2                          0x0208f 0x0208f  OK
GPU_R_AFMT_GENERIC_3                          0x02090 0x02090  OK
GPU_R_AFMT_GENERIC_4                          0x02091 0x02091  OK
GPU_R_AFMT_GENERIC_5                          0x02092 0x02092  OK
GPU_R_AFMT_GENERIC_6                          0x02093 0x02093  OK
GPU_R_AFMT_GENERIC_7                          0x02094 0x02094  OK
GPU_R_AFMT_GENERIC_HDR                        0x0208c 0x0208c  OK
GPU_R_AFMT_INFOFRAME_CONTROL0                 0x020ac 0x020ac  OK
GPU_R_AFMT_INTERRUPT_STATUS                   0x02079 0x02079  OK
GPU_R_AFMT_RAMP_CONTROL0                      0x020a3 0x020a3  OK
GPU_R_AFMT_RAMP_CONTROL1                      0x020a4 0x020a4  OK
GPU_R_AFMT_RAMP_CONTROL2                      0x020a5 0x020a5  OK
GPU_R_AFMT_RAMP_CONTROL3                      0x020a6 0x020a6  OK
GPU_R_AFMT_STATUS                             0x020a9 0x020a9  OK
GPU_R_AFMT_VBI_PACKET_CONTROL                 0x020ab 0x020ab  OK
GPU_R_AFMT_VBI_PACKET_CONTROL1                0x020e7 0x020e7  OK
GPU_R_AZ_ENDPOINT_DATA                        0x00387 0x00387  OK
GPU_R_AZ_ENDPOINT_INDEX                       0x00386 0x00386  OK
GPU_R_CC_DC_PIPE_DIS                          0x000ca 0x000ca  OK
GPU_R_DCCG_AUDIO_DTO0_MODULE                  0x000ad 0x000ad  OK
GPU_R_DCCG_AUDIO_DTO0_PHASE                   0x000ac 0x000ac  OK
GPU_R_DCCG_AUDIO_DTO1_MODULE                  0x000af 0x000af  OK
GPU_R_DCCG_AUDIO_DTO1_PHASE                   0x000ae 0x000ae  OK
GPU_R_DCCG_AUDIO_DTO_SRC                      0x000ab 0x000ab  OK
GPU_R_DIG_BE_CNTL                             0x020af 0x020af  OK
GPU_R_DIG_BE_EN_CNTL                          0x020b0 0x020b0  OK
GPU_R_DIG_FE_CNTL                             0x02068 0x02068  OK
GPU_R_DMCUB_CNTL                              0x032a0 0x032a0  OK
GPU_R_DMCUB_INBOX1_BASE                       0x0327e 0x0327e  OK
GPU_R_DMCUB_INBOX1_RPTR                       0x03281 0x03281  OK
GPU_R_DMCUB_INBOX1_SIZE                       0x0327f 0x0327f  OK
GPU_R_DMCUB_INBOX1_WPTR                       0x03280 0x03280  OK
GPU_R_DMCUB_SCRATCH0                          0x0328d 0x0328d  OK
GPU_R_DMCUB_SCRATCH14                         0x0329b 0x0329b  OK
GPU_R_DP_DTO_MODULO                           0x00082 0x00082  OK
GPU_R_DP_DTO_PHASE                            0x00081 0x00081  OK
GPU_R_DP_VID_STREAM_CNTL                      0x0210c 0x0210c  OK
GPU_R_HDMI_ACR_32_0                           0x02096 0x02096  OK
GPU_R_HDMI_ACR_32_1                           0x02097 0x02097  OK
GPU_R_HDMI_ACR_44_0                           0x02098 0x02098  OK
GPU_R_HDMI_ACR_44_1                           0x02099 0x02099  OK
GPU_R_HDMI_ACR_48_0                           0x0209a 0x0209a  OK
GPU_R_HDMI_ACR_48_1                           0x0209b 0x0209b  OK
GPU_R_HDMI_ACR_PACKET_CONTROL                 0x02074 0x02074  OK
GPU_R_HDMI_ACR_STATUS_0                       0x0209c 0x0209c  OK
GPU_R_HDMI_ACR_STATUS_1                       0x0209d 0x0209d  OK
GPU_R_HDMI_AUDIO_PACKET_CONTROL               0x02073 0x02073  OK
GPU_R_HDMI_CONTROL                            0x02071 0x02071  OK
GPU_R_HDMI_DB_CONTROL                         0x02088 0x02088  OK
GPU_R_HDMI_GC                                 0x0207b 0x0207b  OK
GPU_R_HDMI_GENERIC_PACKET_CONTROL0            0x02078 0x02078  OK
GPU_R_HDMI_GENERIC_PACKET_CONTROL1            0x02095 0x02095  OK
GPU_R_HDMI_INFOFRAME_CONTROL0                 0x02076 0x02076  OK
GPU_R_HDMI_INFOFRAME_CONTROL1                 0x02077 0x02077  OK
GPU_R_HDMI_STATUS                             0x02072 0x02072  OK
GPU_R_HDMI_VBI_PACKET_CONTROL                 0x02075 0x02075  OK
GPU_R_OTG_PIXEL_RATE_CNTL                     0x00080 0x00080  OK
----------------------------------------------------------------------
OTG timing (verified by direct grep, BASE_IDX 2):
GPU_R_OTG_H_TOTAL            0x01b2a 0x01b2a  OK   (mmOTG0_OTG_H_TOTAL)
GPU_R_OTG_H_TIMING_CNTL      0x01b2e 0x01b2e  OK   (mmOTG0_OTG_H_TIMING_CNTL)
GPU_R_OTG_V_TOTAL            0x01b2f 0x01b2f  OK   (mmOTG0_OTG_V_TOTAL)
GPU_R_OTG_INTERLACE_CONTROL  0x01b44 0x01b44  OK   (mmOTG0_OTG_INTERLACE_CONTROL)
----------------------------------------------------------------------
TOTAL: 105 OK / 0 MISMATCH
```

Independent hardware corroboration for the same offsets: `DP_DTO_MODULO` (`0x82`, base `0xC0`) read
598,875,000 = DPREFCLK · `DIG_FE_CNTL` (`0x2068`) read `0x01000000` and `AFMT_STATUS` (`0x20a9`) read
`0x40000010`, both byte-matching amdgpu-playing · `HDMI_ACR_STATUS_0` CTS counted `241502 → 483006 → 241502`
(2x with N) · AZ endpoint INDEX write/readback stuck at `rcd=0x185600f0`.

---

## 1.8 INSTRUMENT CALIBRATION — AFMT_AUDIO_CRC, fully calibrated, zero burns

`AFMT_AUDIO_CRC_SOURCE` is a bare 1-bit field (shift `0x8`, mask `0x100`) with no enum, no prose and **no
consumer anywhere in the kernel tree** — the only in-tree writes are legacy DCE parking it disabled
(`dce_v8_0.c:1553`, `dce_v10_0.c:1601`, `dce_v11_0.c:1650`, all `0x1000`). Three Linux-side experiments on
2026-07-15 calibrated it against known stimuli on the audibly-working amdgpu path.

```
=== CASE A: DIGITAL SILENCE playing ===
  silence  source=0 :  RESULT = 0x00000001  ->  CRC_DONE=1  CRC=0x000000
  silence  source=1 :  RESULT = 0x00000001  ->  CRC_DONE=1  CRC=0x000000

=== CASE B: 440 Hz TONE playing ===
  tone     source=0 :  RESULT = 0x80fd3801  ->  CRC_DONE=1  CRC=0x80fd38
  tone     source=1 :  RESULT = 0x15f00201  ->  CRC_DONE=1  CRC=0x15f002

=== CASE C: nothing playing at all ===
  null     source=0 :  RESULT = 0x3d370600  ->  CRC_DONE=0 (did not complete in ~300ms)
  null     source=1 :  RESULT = 0x3d370600  ->  CRC_DONE=0 (did not complete in ~300ms)
  DIG1_AFMT_CNTL = 0x00000101      <- audio clock STILL ON => the case is CONCLUSIVE
```

**Conclusion: both taps are PCM-CONTENT-SENSITIVE, and the counter genuinely requires samples to traverse.**
A zero CRC with `DONE=1` really does mean **2048 ZERO SAMPLES**. Case C is conclusive because `AFMT_CNTL`
stayed `0x101` — amdgpu did not tear the audio clock down on close, so the "inconclusive by this route"
escape does not apply. The read is coherent: in Case C `RESULT` retains Case B's stale CRC `0x3d3706` with
`DONE` cleared — the register holds the last measurement and `DONE` tracks the current arm.

Reading notes: the two tone CRCs differ (`0x80fd38` vs `0x15f002`) and **that means nothing** — the probes
run sequentially, so each checksums a different 2048-sample window of a continuous tone; only **zero vs
non-zero** is comparable across taps. `CRC_CH_SEL` was `0` in every run, so `SOURCE` selects a **stage**, not
a channel (a channel selector already exists at `CH_SEL` [15:12]). The experiment does not prove tap 0 is
upstream of tap 1 — it proves both observe PCM.

**Control run on the working path** (`dcn-audio-crc-probe-control-2026-07-15.md`): both taps complete with
different CRCs — `source=0 RESULT = 0x7fe22801` (CRC `0x7fe228`), `source=1 RESULT = 0x525ae001` (CRC
`0x525ae0`), `CONTROL@0x015988`, `RESULT@0x0159a0`, amdgpu leaving `CONTROL = 0x00000000`.

## 1.9 CRC MODEL A vs B — settled by the mute experiment

`dcn-audio-crc-model-discriminator-2026-07-15.md/.txt`. **Prediction pre-registered in the script before the
run**, with the decision rule written down and the confound controlled.

Method: use the encoder's own mute. `enc1_se_audio_mute_control()` is literally
`REG_UPDATE(AFMT_AUDIO_PACKET_CONTROL, AFMT_AUDIO_SAMPLE_SEND, !mute)`, bound by `dcn20_stream_encoder.c` —
Cezanne's live path. **DIG1 `AFMT_AUDIO_PACKET_CONTROL` = dword `0x21AA` BASE_IDX 2 = byte `0x159A8`.**
While muted the input keeps flowing: HDA DMA runs, LPIB advances, the codec keeps feeding the AFMT.

```
BASELINE (tone playing):  tap0 DONE=1 CRC=0x0d0827   tap1 DONE=1 CRC=0x81b8cf   AFMT_STATUS=0x40000010
MUTED D1 (bit11 set):     tap0 DONE=0               tap1 DONE=0                AFMT_STATUS=0x41000010
MUTED D2 (bit11 clear):   tap0 DONE=0               tap1 DONE=0                AFMT_STATUS=0x41000010
RESTORED:                 tap0 DONE=1 CRC=0x57bc7a   tap1 DONE=1 CRC=0xba4251
```

**Model B predicted `DONE=1 / CRC=0x000000` under mute; BOTH COUNTERS STOPPED DEAD instead ⇒ MODEL A. The
counter is gated PER-TAP.** Confound controlled: D1 (bit11 `AFMT_RESET_FIFO_WHEN_AUDIO_DIS` set) and D2
(bit11 cleared, matching agnos's non-reset FIFO) give identical results.

**agnos is in a THIRD state matching neither amdgpu state:**

| | tap 0 | tap 1 | AFMT_STATUS bit24 |
|---|---|---|---|
| amdgpu playing | `DONE=1` content | `DONE=1` **content** | **0** |
| amdgpu muted | `DONE=0` | `DONE=0` | 1 |
| agnos (1.55.14 era) | `DONE=1` content `0x25EB75` | `DONE=1` **ZERO** | 1 |

**The sticky-overflow quirk — recorded as UNRECONCILED, not explained.** Muting a WORKING amdgpu path SETS
`AFMT_STATUS` bit24 (`0x40000010` → `0x41000010`) and it is **sticky** — it stayed set after restore because
nothing acks it. But agnos's counters *complete*, which under Model A means samples are traversing the drain.
Fill outpacing a drain that demonstrably runs is not reconciled. Do not resolve this by assertion.

⚠ **CURRENCY CORRECTION.** From **1.55.19 (2026-07-16) onward** agnos's own dump reads `AFMT_STATUS =
0x40000010` — **bit24 CLEAR, byte-identical to amdgpu-playing** — and the kernel explicitly logs
`gpu: hdmi AFMT drain steady after feed (bit24 clear)` in every burn 0716–0720. **The "agnos bit24 set /
amdgpu clear" divergence that the 2026-07-15 CRC prose treats as the single measured control-domain
difference does NOT hold for 1.55.19+ burns.**

---

## 1.10 HDMI-AUDIO BURN LEDGER

One row per burn. Kernel logs `gpu: hdmi audio tap N saw samples (crc X)`. In **every** burn both taps first
read `saw no samples (crc did not complete)` on the empty FIFO before the feed — the built-in negative
control. All sink verdicts are the operator's ear.

| Date | Ver | What changed | tap0 | tap1 | Ear | Killed |
|---|---|---|---|---|---|---|
| 07-16 | 1.55.19 | burn3, drain-before-feed baseline | `7cebb6` | `9c4a3a` | silent | — (baseline) |
| 07-16 | 1.55.19 | burn4, repeat | `37c0ff` | `9c4a3a` | silent | reproducibility established |
| 07-16 | 1.55.20 | AFMT RAMP envelope (`0xffffff`/`0x7fffff`/1/1) | `ebabaf` | `a059a0` | silent **AND the shutdown pop DISAPPEARED** | ⛔ RAMP — non-zero envelope values actively WORSEN DCN 2.1 |
| 07-16 | 1.55.20 | AVMUTE pulse | `c88cc4` | `71539c` | silent; first **shutdown release-pop** observation | AVMUTE pulse |
| 07-17 | 1.55.21 | sample magnitude, amp 30000 = −0.8 dBFS, full `tonegen` battery (SINE/SQUARE/SAW/TRIANGLE 440 Hz 2 s each, then 220–990 Hz sweep) | `0bf193` | `4af41e` | silent | ⛔ MAGNITUDE exonerated |
| 07-19 | 1.55.23 | encoder-only ATOM (`transmitter SKIPPED, PHY untouched`; `encoder rc=0`; 5r/5w/2d; `HDMI bringup OK`) | `01f8b3` | `d97638` | silent, display-SAFE (reached shell), register file byte-identical to the silent baseline | ⛔ the ATOM ENCODER half exonerated as the fix |
| 07-19 | 1.55.24 | DCCG symclk armed | `9e490d` | `07d9f3` | (noise-floor claim — later retracted, see §2.1) | — |
| 07-19 | 1.55.24 | symclk in-boot A/B + ACR N-scale | `249f2f` | `b9b93c` | unchanged between A and B windows | ⛔ SYMCLK lead, behavioural half |
| 07-20 | 1.55.26 | ACR CTS forced to amdgpu's literal | `965cfd` | **"saw samples, but they are SILENCE"** | silent | ⛔ the whole register-poke class |

**agnos LPIB pairs** (`AZ_LPIB <x> then <y>`, two reads apart) — all five in one place:
`0x2adc → 0x2e60` (burn3) · `0x3724 → 0x3aac` (burn4) · `0x79ac → 0x7d34` (ramp) ·
`0xd4b8 → 0xd83c` (symclk-ab) · `0xefa0 → 0xf328` (acr-cts).
Also recorded: `0x43a4 → 0x4728` (avmute) · `0x55d4 → 0x595c` (magnitude) ·
`0x1fdc → 0x2364` (encoder-only) · `0x5868 → 0x5bf0` (symclk-armed).

⛔ **`state: RUNNING`, an advancing `hw_ptr`, and an advancing `LPIB` are NOT evidence of audibility.**
That is the exact class of evidence that read green through twelve mute burns. Do not let a future register
capture stand in for the ear.

### ⭐ THE STRONGEST BYTE-IDENTITY FACT

At **1.55.26** (`hdmi-acr-cts-burn-tap1-zeroed-iron-0720.txt`, 2026-07-20) agnos's dump became
**byte-identical to the amdgpu-playing answer key on the last three diverging registers**:

- `DCCG_AUDIO_DTO0_MODULE` `0x24d998` (was `0x24d9b2`)
- `HDMI_ACR_STATUS_0` `0x3af5c000` (was `0x3af5e000`)
- `HDMI_ACR_48_0 / 44_0 / 32_0` all `0x3af5c000` (were 0)

The kernel logged `gpu: hdmi acr cts programmed (241500, amdgpu-match)` — **and the sink was STILL SILENT**,
with tap1 reading silence.

**Register-value equality with a working driver does not produce sound.**

### agnos steady-state dump (identical across the 0716–0720 burns unless noted)

`DCCG_AUDIO_DTO_SOURCE 0` · `DTO0_PHASE 0x3a980` · `DIG_FE_CNTL 0x1000100` · `HDMI_CONTROL 0x10019` ·
`HDMI_STATUS 0` · `HDMI_DB_CONTROL 0x1000` · `HDMI_ACR_STATUS_1 0x1800` · `HDMI_AUDIO_PKT_CONTROL 0x10` ·
`HDMI_ACR_PKT_CONTROL 0x11000` · `HDMI_VBI_PKT_CONTROL 0x31` · `HDMI_INFOFRAME_CNTL0 0x10 / CNTL1 0x200` ·
`HDMI_GENERIC_PKT_CNTL0 3 / CNTL1 2` · `HDMI_GC 4` · `AFMT_GENERIC_HDR 0xd0282` ·
`AFMT_GENERIC_0 0x81ecf` (amdgpu `0x80885e8f` — AVI payload, expected to differ) · `GENERIC_2 0x5ca` ·
`GENERIC_3 0xaa1` · `AFMT_VBI_PKT_CONTROL 0` · `AFMT_AUDIO_PKT_CONTROL 0x801` · `PKT_CNTL2 0x300` ·
`AUDIO_SRC_CONTROL 1` · `AFMT_INFOFRAME_CNTL0 0` · `AFMT_AUDIO_INFO0 0x170` ·
`AFMT_60958_0 0x100000 / _1 0x200000 / _2 0x876543` · `AFMT_STATUS 0x40000010` · `AFMT_CNTL 0x101` ·
`AFMT_RAMP_CONTROL0-3 all 0` · `AFMT_INTERRUPT_STATUS 0` · `AFMT_AUDIO_CRC_CONTROL 0` ·
`HDMI_ACR_48_1 0x1800` · `DIG_BE_CNTL 0x10030200` · `AZ_CONVERTER_FORMAT 0x11` · `AZ_CHANNEL_STREAM_ID 0x30` ·
`AZ_CHANNEL_SPEAKER 0x10001` · `AZ_MULTICHANNEL_ENABLE 1` · `AZ_HOT_PLUG_CONTROL 0x80000000` ·
`AZ_AUDIO_ENABLE_STATUS 1` · `AZ_DIGITAL_OUT_STATUS 1` · `AZ_DIGITAL_CONVERTER 1` · `AZ_CONV_WIDGET_CAPS
0x221` · `AZ_PIN_WIDGET_CONTROL 0x40` · `AZ_PIN_CAPS 0x94` · `AZ_PIN_SENSE 0x7fffffff` ·
`AZ_AUDIO_DESCRIPTOR0 0x7070701` · `AZ_MULTICHANNEL_MODE 1` · `AZ_RESPONSE_HBR 1` · `AZ_SINK_INFO0 0x7757204`
· `AZ_CODING_TYPE 0` · `AZ_FORMAT_CHANGED 0`.

**agnos boot audio probe** (constant across all burns): `audio probe rate=0 pixclk=0 dpref=23b21b78` ·
`dtosrc=30 dto0=0/1 dto1=0/1` · `dig0 fe=0 be=100 mode=1` · `dig1 fe=1000000 be=101 mode=2` (inherited DVI) ·
`dig2/3/4 fe=0 be=100 mode=1` · all DIGs `dpvid=100200 afmt=0` · `az0..az3 pre=0 back=54 hpc=0
rcd=185600f0 csi=30` · `audio endpoint window alive on 4 of 4` · `display audio path is HDMI on dig 1`.

**⭐ The audio clock is alive** (1.55.24, `hdmi-audio-symclk-ab-acr-nscale-iron-0719.txt`):
`gpu: acr cts 241502 -> 483006 -> 241502 (n doubled then restored)` and
`gpu: acr cts scaled with n -- audio clock is in the measurement loop`. Exactly 2x. The CTS engine counts
TMDS clocks gated by the audio clock; a dead or stalled read clock cannot produce a stable 241502 that
tracks the pixel clock to 11 ppm and doubles precisely with N. This is a genuine measurement, not an echo:
agnos declines to write CTS (`ACR_SOURCE=0` = HW-measured) so `HDMI_ACR_48_0/44_0/32_0` all read 0.

---

## 1.11 ⭐ SINK AUDIBILITY IS SETTLED

**The Acer XB323U DOES emit sound over HDMI under amdgpu.** Confirmed by the operator, by ear, 2026-07-15.

**Method — a stimulus the listener could not have guessed.** A distinctive 9-second sequence was played to
`hw:0,7` and *then* described: **three short 880 Hz beeps, a pause, then one 300→3000 Hz rising sweep —
repeated twice.** The operator's report matched. A listener hearing nothing cannot reproduce that
description. ("I believe I heard a tone" was offered first and is not evidence.)

**Twelve prior agnos burns had ASSUMED sink audibility**, on nothing but a 1.55.14-era capture taken "while
Firefox was playing" — which proves ALSA *opened* the device and nothing more.
**Consequence: agnos's silence is agnos's bug.**

### Codec-side known-good, captured while the tone played

```
Codec: ATI R6xx HDMI     Vendor Id: 0x1002aa01     Subsystem Id: 0x00aa0100    Revision Id: 0x100700
Default PCM rates [0x70] = 32000/44100/48000, bits [0x2] = 16, formats [0x1] = PCM

Node 0x04 [Audio Output] wcaps 0x221: Stereo Digital Stripe
  Device: name="HDMI 1", type="HDMI", device=7
  Converter: stream=3, channel=0        Digital: Enabled
Node 0x05 [Pin Complex] wcaps 0x400381: Stereo Digital
  Pincap 0x00000094: OUT Detect HDMI
  Pin Default 0x185600f0: [Jack] Digital Out at Int HDMI
  Pin-ctls: 0x40: OUT      Connection: 1 -> 0x04
```

```
/proc/asound/card0/pcm7p/sub0/status      /proc/asound/card0/pcm7p/sub0/hw_params
state: RUNNING                            access: RW_INTERLEAVED   format: S16_LE
delay : 129584   avail : 1488             subformat: STD   channels: 2
hw_ptr: 189916   appl_ptr: 319500         rate: 48000 (48000/1)
                                          period_size: 4096   buffer_size: 131072
```

agnos's HDA constants were independently spec-checked and are correct: `WCAP_DIGITAL = 0x200` matches
`wcaps 0x221`; `PINCAP_HDMI = 0x80` matches `Pincap 0x94`; `PINCTL_OUT_EN = 0x40` matches `Pin-ctls 0x40`;
`HDA_FMT_48K_16_2 = 0x0011` matches the DCN mirror `AZ_CONVERTER_FORMAT 0x11`. **The codec-side sequence
agnos performs is the sequence Linux performs.**

**Stream tag delta** (a real difference, not a suspect): Linux uses tag 3 (`Converter: stream=3`); agnos
writes tag 1 (`AZ_CHANNEL_STREAM_ID 0x10`), though the iron burns read `0x30` = tag 3 after the bind. Tags
are per-link and driver-chosen; both are legal.

### ALSA device ↔ pin map on this box

**Not sequential and not the pin nid.** Derive it: each `pcmNp/info` carries `id: HDMI <k>`, and `<k>` is the
same ordinal as `eld#0.<k>`.

| ALSA device | `pcmNp/info` id | ELD | codec pin | converter | monitor |
|---|---|---|---|---|---|
| `hw:0,3` | HDMI 0 | `eld#0.0` | `0x03` | `0x02` | — (`monitor_present 0`) |
| **`hw:0,7`** | **HDMI 1** | **`eld#0.1`** | **`0x05`** | **`0x04`** | **Acer XB323U** |
| `hw:0,8` | HDMI 2 | `eld#0.2` | `0x07` | `0x06` | — |
| `hw:0,9` | HDMI 3 | `eld#0.3` | `0x09` | `0x08` | — |

agnos logs the same enumeration: `hda: hdmi enable pin=0x03 cvt=0x02 / 0x05 0x04 / 0x07 0x06 / 0x09 0x08`
then `hda: hdmi bound pin 0x05 cvt 0x04 only (others unbound)`.

⚠ **ELD and pin presence are DYNAMIC — they vanish when the panel sleeps.** Observed live: `eld#0.1` read
`monitor_present 1` / `XB323U`, then all four pins read `0` once the display slept, then `1` again on wake.
**A capture is only valid with the display awake.** `codec_cvt_nid` reads `0x0` when idle and `0x4` once a
stream is bound — a *binding* indicator, not static topology; do not read `0x0` from an idle capture as a
fault.

### Capture gotchas (each cost real time; now encoded in the scripts)

- **`ffmpeg -f lavfi -i sine` emits MONO, and an HDMI pin REFUSES a 1-channel stream.** ALSA rejects the open
  with `cannot set channel count to 1 (Invalid argument)` and ffmpeg dies before a sample moves. **`-ac 2` is
  mandatory.** This looks alarmingly like a hardware finding and is not one.
- **PipeWire is not a usable path on this box** — WirePlumber claims no ALSA cards at all (Devices empty,
  only a Dummy Output sink) and `alsa-utils` is not installed (no `aplay`, no `speaker-test`). Play straight
  to ALSA via `ffmpeg`.
- `/proc/asound` is world-readable and `/dev/snd/pcmC0D7p` carries an ACL (`user:macro:rw-`), so the codec
  half needs **no sudo**; the BAR5 half does.

---

## 1.12 THE ATOM ORACLE

`atom-oracle-writes-0718.txt` — `atom-interp.py` dry-run expected write sequences, verbatim:

```
## DIGxEncoderControl #4 STREAM_SETUP(HDMI, DIG1) — 5 writes
w=569A v=00000000
w=562B v=0000001F
w=5628 v=00000000
w=5628 v=00000400
w=5628 v=00000000

## DIG1TransmitterControl #76 ENABLE(HDMI, phyid=0) — 17 writes
w=556F v=00000200      w=5E0F v=0000403A      w=5D2E v=10000000
w=556F v=00020000      w=5E10 v=0000403A      w=5DF0 v=0000F000
w=5D2E v=01000302      w=5E11 v=0000403A      w=5DF0 v=00010000
w=5D2D v=00000000      w=5E12 v=0000403A      w=5DE9 v=00010000
w=5E03 v=01010101      w=5570 v=00000001      w=5E03 v=08080808
w=5E03 v=00000000      w=55A1 v=0000010F
```

### ⭐ The sovereign ATOM interpreter is bit-correct on iron, with NO amdgpu

`atom-iron-dry-trace-0718.txt`, 1.55.23, 2026-07-18, DRY build (no MMIO):

```
atom: DRY build (no MMIO)
gpu: vbios VFCT vid=1002 did=1638 len=55296
gpu: vbios copied, sig=aa55 atomhdr=188
gpu: vbios ATOM image acquired OK
atom: rom=188 cmd=93fa data=94a0
atom: running DIGxEncoderControl HDMI setup
atom: encoder rc=0
atom: reads=5 writes=5 delays=2
atom: running DIG1TransmitterControl ENABLE HDMI
atom: transmitter rc=0
atom: reads=21 writes=17 delays=5
atom: HDMI transmitter bringup OK
```

Encoder emitted exactly the oracle's 5 writes; transmitter exactly the oracle's 17. VBIOS acquired from the
ACPI VFCT table (Cezanne is an APU — no discrete flash ROM).

### The M9 live traces — the only on-iron register-level record of these tables

From `dcn-modeset-m9-audio-arm-iron-0724.txt` (1.56.14, 501 lines, two arms in ONE boot).

**ATOM #4 live:**
```
atom r=569a v=0      atom w=569a v=0
atom r=562b v=1f     atom w=562b v=1f
atom r=5628 v=0      atom w=5628 v=0
atom r=5628 v=0      atom w=5628 v=400
atom r=5628 v=400    atom w=5628 v=0
```

**ATOM #76 DISABLE live (`atom: #76 DISABLE phyid 1 (PHY down -- panel goes dark)`):**
```
r=5670 v=101         r=5ec8 v=d1f000      w=5ec8 v=d08000
r=566f v=10030000    w=5ec8 v=d0f000      r=5ec8 v=d08000
r=5670 v=101         r=5ec8 v=d0f000      w=5ec8 v=d00000
w=5670 v=0           w=5ec8 v=d0e000      r=5ec1 v=1c000
r=5edb v=c0c0c0c     r=5ec8 v=d0e000      w=5ec1 v=c000
w=5edb v=4040404     w=5ec8 v=d0c000      r=5d30 v=11000302
r=5ede v=1d4444      r=5ec8 v=d0c000      w=5d30 v=1000302
r=5ede v=1d4444                           r=56a1 v=10f
w=5ede v=1d7777      r=5edb v=4040404     w=56a1 v=0
r=5edb v=4040404     r=5ed4 v=0           r=5670 v=100
w=5edb v=14141414    r=5edb v=34343434    w=5670 v=100
r=5ed4 v=0           r=5edb v=34343434    r=566f v=10030000
r=5edb v=34343434    w=5edb v=24242424    w=566f v=10030000
                     r=5ed4 v=0           r=5635 v=31   w=5635 v=21
                                          r=56c8 v=0    w=56c8 v=0
                                          r=56d8 v=0    w=56d8 v=0
modeset: transmit -- transmitter DISABLE rc 0
```

**ATOM #76 ENABLE live (`atom: #76 ENABLE phyid 1 (derived from the live DIG_BE_CNTL, not hardcoded)`):**
```
r=566f v=10030000  w=566f v=10030200   r=5edb v=25252525  w=5edb v=24242424
r=5635 v=21                            r=5ee7 v=b008403a  w=5ee7 v=b008403a
r=566f v=10030200  w=566f v=10020200   r=5ee8 v=1e14403a  w=5ee8 v=1e14403a
r=5670 v=100                           r=5ee9 v=3f00403a  w=5ee9 v=3f00403a
                   w=5d30 v=1000302    r=5eea v=7434403a  w=5eea v=7434403a
r=5d2f v=100       w=5d2f v=100        r=5670 v=100       w=5670 v=101
r=5ecf v=300                           r=56a1 v=0         w=56a1 v=10f
r=5edb v=4040404   w=5edb v=5050505    r=5ed4 v=0
                                       r=5d30 v=1000302   w=5d30 v=11000302
                                       r=5ec8 v=d00000    w=5ec8 v=d0f000
                                       r=5ec8 v=d0f000    w=5ec8 v=d1f000
                                       r=5ec1 v=c000      w=5ec1 v=1c000
                                       r=5ede v=1d7777
```

⛔ **ATOM #76 ENABLE resets DIG_MODE itself** — the trace shows `r=566f v=10030200` then
`w=566f v=10020200`, i.e. the table writes `DIG_BE_CNTL` back to **DVI**. An HDMI flip made at the disconnect
does NOT survive the edge. agnos re-asserts DIG_MODE after #76 (`DIG_MODE re-asserted to 3 after #76 (ATOM
reset it to 2)`). ⚠ amdgpu ftrace could never show this — amdgpu drives the PHY through native `link_enc`
code and never runs ATOM #76.

### M9 arm structure

Boot suppressed the usual paths: `atom: boot-time transmitter bringup SUPPRESSED (M9 -- the modeset op owns
it)` and `gpu: boot-time hdmi audio SUPPRESSED (M9 -- the modeset op owns staging + unmute)`.

- **ARM 1 CONTROL (`--audio-pre`, unmute BEFORE the edge):** `DIG_MODE 2→3` → ATOM #4 rc 0 →
  `hdmi endpoint clock on (hotplug 11)` → ⚠ `hdmi audio clock ack did not arrive` → `hdmi audio STAGED MUTED`
  → `hdmi audio UNMUTED (AUDIO_ENABLED + slot map + SAMPLE_SEND + GC)` → ATOM #76 DISABLE/ENABLE rc 0 →
  DIG_MODE re-asserted → BE↔FE pulse + replay → envelope close → 59951 mHz.
  `be_cntl 268567040 → 268632576` (`0x10020200 → 0x10030200`, DVI→HDMI).
- **ARM 2 TREATMENT (`--audio-post`, unmute AFTER the edge):** identical path; pre-state `be_cntl` already
  `0x10030200`; `hdmi endpoint clock on (hotplug 80000011)`; same `audio clock ack did not arrive`.

Both arms **exit 95**. The kernel prints its own limit: `rc 0 means the WRITES went out -- it does NOT mean
sound came out. The ear is the oracle.`

⚠ **M9 as run streamed digital silence in both arms** (no `HDA_TONE`, no ring-3 feed), so "both silent"
was a null experiment, not a falsification. See §2.1.

### phyid — measured, not derived

`md2-phyid-derivation-0724.txt` derived from the VBIOS object-info table (Object_Header @`0xD46E` rev 1.4;
HDMI path connector `0x3113`, internal encoder `enum_id=1`) that `phyid (best-effort = enc_enum-1) = 0
[TODO confirm on iron]`, and agnos **hardcoded phyid=0** at `atom.cyr:971`. **That was WRONG.** Running ATOM
#76 against the H5 register snapshot (`dcn-modeset-h5-regsnapshot-seed-0724.txt`, 87 registers, decoded from
an iron `modeset --dump` by `scripts/m1-decode.py`) showed **phyid=0 causes a POLL STORM of 87,292 reads
while phyid=1 is clean at 21 reads / 17 writes / 5 delays.** Derived-not-measured cost a burn.

Per-instance DIG back-end read from the M8 dump (101 registers, exit 95): inst 0/2/3/4 all read
`BE=0x00010000 mode=1 FE_SOURCE=0x00 EN=0x00000100 enable=0`; **inst 1 reads `BE=0x10020200 mode=2
FE_SOURCE=0x02 EN=0x00000101 enable=1`.** Exactly ONE live instance. Closed-loop across three independent
implementations (kernel `gpu_phy_discover`, `m1-decode.py`, `atom-interp.py`).

**H5 snapshot seed** (87 absolute BASE_IDX-2 dword/value pairs, the input `atom-interp.py --regsnapshot`
needs to replay ATOM tables off-box): `0x1B41 0x80011301` · `0x1B2A 0x00000A9F` · `0x1B2F 0x000005C8` ·
`0x566F 0x10020200` · `0x5670 0x00000101` · `0x5D2D 0x01000100` · `0x5D30 0x11000302` · `0x5DF0 0x00D00000` ·
`0x5E00 0x30300204` · `0x5E0F 0xB008003E` · `0x5E10 0x2620003E` · `0x5E11 0x3F00003E` · `0x5E12 0x7434003E` ·
`0x5EC8 0x00D1F000` · `0x5ED8 0x30300304` · `0x5EDE 0x001D4444`.

**DMCUB is dormant** (`dmcub-dormant-probe-iron-0718.txt`, 1.55.22, read-only): `dmcub: CC_DC_PIPE_DIS
0x10000` · `CNTL 0x20000` · `SCRATCH0 0` · `INBOX1 base 0 size 0 wptr 0 rptr 0` · `NOT attach-ready -> Path B
(PSP-load fw)`. The GOP leaves DMCUB in soft-reset with no ring and no firmware. **This reading RETIRED the
whole T-series and redirected the arc to host-ATOM.**

---

## 1.13 L1 — VERDICT: VOID

`l1-verdict-0724.md`. archaemenid, 2026-07-24/25, amdgpu-blacklisted boot, **zero agnos burns.**
Session `l1-bisect-20260724-211713`.

**Arm D — the POSITIVE CONTROL, which unmutes both BEFORE and AFTER the transmitter edge — was SILENT**,
with all four validity conditions independently verified:

| condition | evidence |
|---|---|
| feed actually running | `feed_start lpib_advanced=True lpib=4768` |
| ATOM edge actually ran | `#4` ret=0 · `#76 DISABLE` ret=0 (r=30 w=23) · `#76 ENABLE` ret=0 (r=74 w=45) |
| audio actually played | PLAY requested 6,000,000 us, **actual 6,000,351 us** |
| link actually in HDMI mode | `W 0x566F <- 0x10030200`, readback `mode=3`, restored to 2 |

⛔ **This VOIDS the session; it is NOT a negative result about M9.** The pre-registered gate is `sound(D)`.
A positive control that cannot sound means the harness cannot carry audio at all, so the P-vs-Q comparison
carries **no information**. **DO NOT RECORD THIS AS "sequencing does not matter." L1 said L1 CANNOT ANSWER.**

### THE TWO MEASURED WEDGES — write landing, readback confirming, then death

| write | outcome | evidence |
|---|---|---|
| `OTG_MASTER_EN` → 0 (the envelope) | **hard APU wedge** | bisect N0:5 — absolute dword idx **20481** (`0x5001` `OTG0_OTG_CONTROL`) byte **81924**; `W 2147554048` (`0x80011300`) from pre `2147554049` (`0x80011301`); readback `R 2147488512` (`0x80001300`) **confirmed**; box died before the next MMIO read. **Reproduced with fbcon UNBOUND**, which falsifies "the console was scanning it out" |
| `FE_SOURCE_SELECT` teardown (the BE↔FE bracket) | **hard APU wedge** | battery w2 (Rlit) — `W 0x566F <- 0x10030200 / 0x10030000 / 0x10030200`, **died on the third**, with the GPU already returning the bus-error pattern `0xEF0CFC55` on reads |
| `DIG_MODE` 2→3 alone (routing untouched) | **survives** | this session |

**Structural conclusion:** agnos performs BOTH wedging writes routinely (M6 and M8e, iron, exit 95) because
**agnos OWNS the machine**. Those conditions are not reproducible from Linux userspace, so the only program
userspace can execute is a **strict SUBSET** of agnos's — and that subset does not produce audio.
⚠ The dropped parts (envelope, BE↔FE bracket, `E_pulse`, `E_replay`) are plausibly **exactly the parts that
matter**, which is why this cannot be read as evidence against sequencing.

### ⭐ L1's THREE POSITIVE FINDINGS

1. **ATOM #4 and #76 EXECUTE FROM LINUX USERSPACE.** `atom-interp.py`'s LiveCard, never previously
   exercised, drives both tables clean (ret=0, ~3.5 ms; `#76 DISABLE` 3.61 ms 30r/23w/3 delays; `#76 ENABLE`
   3.22 ms 74r/45w/15 delays). A real PHY DISABLE→ENABLE power cycle from userspace, box surviving.
   **This overturns the premise that the edge would have to be a hand-rolled `DIG_BE_CNTL` flip.**
2. **agnos's display-pipe bracket is NOT REPLAYABLE from Linux userspace** — both halves wedge,
   independently, with the write landing and the readback confirming first.
3. **It produced the FIRST GOP-DVI register dump the arc ever had** (`dcn-audio-gop-dvi-full-0724.txt`).
   It also **closes X-7**: `HDMI_CONTROL` on DIG1 reads `0x00010011`, a value never previously read because
   `gop-dvi-dump.py:52` omitted `+ DIG*0x100` and printed DIG0 under a DIG1 label.

### L1 blinded battery results

All 12 windows in session `l1-20260724-2108` reported `0-----` / free_text `nothing` across arms P, Q, D, N0,
N1. Session `l1-20260724-2102` reported `nothing` for 7 windows then ABORTED as CONTAMINATED
(`1 out-of-whitelist mismatches — session CONTAMINATED from here`). Session `l1-20260724-2039` reported
`nothing` for window 1 (arm N0). Sessions 2047 and 2050 were operator-aborted after 1 window each.

**Commit record format** (`commit.txt`, hash-chained reports with a `chain` field each):
```
L1-COMMIT  key=sha256:db790caab4b3db47…  script=sha256:feb277cc75d7d833…
consts=sha256:ac2852258821842…  ftrace=sha256:54267a403101c82c…
seedhash=sha256:ee0874170b7f6f32…  n_windows=12  edge=HDMIMODE  utc=2026-07-25T04:08:56Z
```

**Derived topology, identical across all 27 sessions:** `phy=1 dig=1 az=1 pipe=0 h_total=2720` (field 2719)
`v_total=1481` (field 1480) `fe_source_select_raw=2 index=1`; `dig_be_scan` = inst0 `be_cntl 65536 be_en 256
mode 1 live false` · inst1 `be_cntl 268567040 be_en 257 mode 2 LIVE` · inst2/3/4 `be_cntl 65536 be_en 256
mode 1 live false`. HDA gcap `{gcap: 16385, iss: 0, oss: 4, sd_base: 128}`; rirb `immediate_vendor_id
268610049` (`0x1002AA01`). Pristine snapshot = 85 registers, PCI command 6. Arm plan sizes: D = 84 ops
(P/Q ~70, N0 88 as planned); op kinds RMW, R, AZW, AZR, ATOM, FN, DELAY.

⚠ **Rlit was EXCLUDED** from the final battery (its 201-write replay wedged the APU twice), so the
session-validity gate was ABSENT. The D failure is its own gate and is sufficient to VOID, but without Rlit
one cannot separate "userspace cannot drive this path" from "our reduced program is missing something amdgpu
does". Both remain live. Sessions stamp `EDGE=HDMIMODE` or `EDGE=NOENV` into every artifact.

### L1's surviving method requirements (all that is kept of the runbook)

- **COLD power cycle, not a warm reboot** — a cold power-off lets UEFI/GOP program the DCN pipe from a
  genuine cold state, which is exactly the pipe agnos inherits; a warm reboot risks residual DCN state, so
  "the GOP-DVI pipe" would not be the thing under test. Mechanism:
  `sudo bootctl set-oneshot l1.conf && sudo systemctl poweroff` — `LoaderEntryOneShot` is an EFI NVRAM
  variable that survives power-off and the loader **deletes it as it uses it**.
  ⛔ **NOT `systemctl reboot --boot-loader-entry=`** — that is warm.
- Pre-session: 2 MB hugepages enabled; pipewire/wireplumber stopped.
- **The 6-char report grammar**, plus a free-text line (blank rejected; `0` alone accepted for "nothing"):

  | char | meaning | values |
  |---|---|---|
  | 1 | grade | `0` nothing · `1` noise floor only · `2` something, wrong or weak · `3` clear programme |
  | 2 | bursts | `2`–`5` or `-` |
  | 3 | pitch | `A` low · `B` · `C` · `D` high, or `-` |
  | 4 | sweep | `U` up · `D` down · `-` |
  | 5 | channels | `L` left first · `R` right first · `B` both, or `-` |
  | 6 | level vs the loudest window so far | `<` `=` `>` `-` |

- **Scroll-lock LED semantics:** solid on = window playing, listen · off = silent gap · slow blink = waiting
  for the two lines · 2 fast blinks = accepted · 3 fast blinks = rejected, retype.
- **The panel blanks and relights in EVERY window, including the silent ones — by design**, to remove the
  visual side channel that would otherwise tell the operator which windows are "real". It is not a fault.
- The operator is not told which arm is running, what the pattern is, or how many windows should sound.
- **THE TWO HONEST LIMITS:** (a) if ATOM's live path is refused by the pre-flight the edge degrades to
  `EDGE=SOFT`, stamped into every artifact, and **the silence branch stops being decisive** — a SOFT session
  can show sequencing but cannot rule it OUT; (b) **userspace MMIO ordering is not ring-0 ordering** — every
  ordering-critical store is readback-flushed, but this is an ordering experiment run through a path whose
  ordering differs. It is common-mode across arms so the within-session comparison survives; the transfer
  claim to agnos is weaker.
- The shutdown release pop is the arc's ONLY sink-side instrument, so L1 deliberately does NOT power down the
  link and codec at final restore.

---

## 1.14 GPU RASTER RUNG LADDER

| Rung | What closed it | Release | Exit | Digests / numbers |
|---|---|---|---|---|
| Shader bring-up | `shader alpha blend online (64 px, bit-correct vs CPU)` — first bit-correct shader arithmetic on the CUs | 1.56.0–1.56.5 | 95 | first attempt stored 64/64 lanes but `MISMATCH at lane 1 got 4294638330` |
| Rect / width guard | `shader rect blend online (256x64 grid, bit-correct, presented)`; `blend width guard ok (200 px, 56 px tail untouched)` | 1.56.x | 95 | — |
| Glyph / gradient | `shader glyph expand online (1bpp text, bit-exact, 558 px set)` + `gradient online (row 0 exact, max dev 1)` | 1.56.x | 95 | — |
| VOP3P packed | `packed blend bit-identical to float blend (64 px)` | 1.56.x | 95 | 27 VALU/px packed vs 31 float |
| Batch | `batched frame pixel-identical to op-by-op (6 ops, 1 submission)` | 1.56.x | 95 | `batch frame seq 107 us  batched 60 us` |
| 5 — wedge recovery | Detect + degrade proven; clear NOT proven | 1.56.16 | 91 / 89 | see below |
| 6 — RT/arena audit | `RT AUDIT PASS -- the region is provably unclaimed` | 1.56.17 / 1.56.30 | 95 | see §1.16 |
| 9b — edge raster | **20 of 20 byte-identical to `refraster.cyr`, every negative control N1–N8 fired** | 1.56.17 | 95 | table below |
| 10 — CPU/GPU crossover | Measured crossover **1751 covered px** for both unbatched and batched-16 | 1.56.18–19 | 142 | §1.15 |
| 11 — barycentric RGBA | 15-case corpus via `#92` op `0x09` | 1.56.19 | 95 | table below |
| 12 — overlapping batch | `gpu digest 0xfc6f8c42 == reference, 0 px differ`; P2 now EXACT | 1.56.21 | 95 | ten-burn bisect below |
| 13 — nearest affine tex | RGBA8 5/5 and IDX8 5/5 exact, byte-identical to `texcore` in both formats | 1.56.21–22 | 95 | wrap defect below |
| 14 — op `0x0C` column batching | op `0x0C` byte-identical to 32 individual op `0x0B` dispatches, and again with a SECOND `0x0C` in the same array; `texl seam IDENTICAL batched and alone -- the prep slot survives the seam` | 1.56.23 | 95 | 2.7x–5.1x, 23–24x fewer waves |
| 15 — bilinear | BILINEAR 5/5 EXACT, 680 px separate it from nearest, **frame 0 `vs NEAREST: 0`** (was 35) | 1.56.29 | 95 | green burn concealed a defect — below |
| 17 — depth clear (op `0x0D`) | `cost scaled with size -- the fill is doing real work` | 1.56.30 | 95 | §1.15 |
| 17 — depth test (op `0x0E`, z read via `0x10`) | Both orders byte-identical in COLOUR and DEPTH, both match the CPU reference at 0 px differ, all 1024 lane witnesses self-consistent. **Deterministic with no atomics and no binning — TD-5 never needed** | 1.56.30 | 95 | failing burn below |
| 18 — perspective (op `0x0F`) | Byte-identical to the PERSPECTIVE reference at every covered pixel on a corpus whose two references provably differ at **731 covered px**, "so the per-pixel perspective divide demonstrably ran" | 1.56.31 | 95 | four burns |
| 19 — mine-cart consumer close | `mine-cart --verify` frame 120, 64 triangles in ONE op `0x0F` record at (80,96): reference drew 250,536 px, GPU buffer untouched at 0 of 256,000 px, **`DIFFER: 0 of 256000 px`** | 1.56.32 | 95 | landed on a byte compare, not a photograph |

### The 20-case coverage oracle — reference digests (every later rung regresses against these)

`gpu-edge-coverage-20-of-20-exact-iron-0725.txt`. **`--cov` must STILL be 20/20 before anything else in a
later burn is believed.** Must match the host `./build/cpuref` line for line.

```
 1 plain triangle                            64x64   edges 3   0x4b493a41
 2 zero-area (collinear)                     64x64   edges 3   0x76efddc5
 3 backfacing (CW)                           64x64   edges 3   0xc07c1e5d
 4 sliver (1px tall)                         64x64   edges 3   0x4b657786
 5 off-screen (negative coords)              64x64   edges 3   0x5440139d
 6 fully outside                             64x64   edges 3   0x76efddc5
 7 pixel-centre straddle                     64x64   edges 3   0x3b0a2060
 8 full-canvas cover                         64x64   edges 3   0x86576a9c
 9 bowtie (self-intersecting)                64x64   edges 4   0xe8e91315
10 overlap pair + SUB-PIXEL-GAP pair         64x64   edges 14  0xb3e825b3
11 shared-edge quad, axis-aligned            64x64   edges 4   0xa10bd985
12 shared-edge quad, skewed                  64x64   edges 4   0x78e67f69
13 shared-edge quad, near-full               64x64   edges 4   0xe3686670
14 OPEN 3-edge path (not closed)             64x64   edges 3   0xec955771
15 x-asymmetric triangle                    128x64   edges 3   0x470faff1
16 width not a multiple of 64 (37x29)        37x29   edges 3   0x8afb5563
17 tile boundary, edge on x=64              128x64   edges 3   0x93bedd65
18 tile boundary, corner                    128x64   edges 3   0x69681bb5
19 WIDE mask 200x64                         200x64   edges 3   0x34eee961
20 regular 64-gon (n_edges at cap)         128x128   edges 64  0x97161ddd
```

### Rung 11 — 15-case barycentric RGBA corpus, per-case refdigests

`gpu-tri-corpus-digest-15-cases-iron-0726.txt`, corpus digest **`0x8aed72de`**, exit 95.
⚠ Per-case digests are corpus-specific; corpus digests seen across burns are `0x8aed72de`, `0x3433f179`,
`0x3b53f44d`. ⚠ N16's *dispatched-coverage fold* digest is NOT comparable to the plain corpus digest.

```
case  0 tri3col-xvary        distinct=64  rowspan=63   0x4cdd2ec5
case  1 tri3col-rotated      distinct=64  rowspan=63   0x4cdd2ec5
case  2 tri3col-mirrored     distinct=64  rowspan=63   0x4ed78f45
case  3 flat-CONTROL         distinct=1   rowspan=0    0xcec31dc5
case  4 grad-even-h64        distinct=17  rowspan=0    0x842449c5
case  5 grad-odd-h200        distinct=6   rowspan=0    0xe54f56c5
case  6 quad-one-record      distinct=64  rowspan=31   0x00650105
case  7 quad-other-frame     distinct=64  rowspan=31   0x8afe4285
case  8 decoupled-frame      distinct=12  rowspan=11   0x5d024b9d
case  9 skew-frame           distinct=9   rowspan=8    0x383e6306
case 11 small-frame-low-t    distinct=17  rowspan=247  0xf49268c5
case 12 large-frame-high-t   distinct=5   rowspan=4    0xfac1caea
case 13 alpha-varying        distinct=18  rowspan=6    0x0a466bc3
case 14 premul-boundary      distinct=74  rowspan=30   0x4bbee402
case 15 extrapolation-premul distinct=11  rowspan=46   0xf195816b
```

Rung 11 negative controls: N9 comparator distinguishes a one-byte poison · N10 prefill sentinel survives to
read-back · N11 5–6 cases carry ≥64 distinct values · N12 4–5 cases vary ≥32 levels along a row · N13
rounding correction fired 120,684 / 122,808 / 145,886 times depending on corpus · N14 premultiplied restore
fired 12,096 times (**and FAILED once** — `min(q_ch, q_a) never fired`, exit 86) · N15 same case twice in one
boot is byte-identical · N16 corpus digest must equal the host `triref` digest.

### Rung 12 — the overlapping-batch defect, a ten-burn bisect on hardware

| Step | Result |
|---|---|
| First contact | 6 overlapping triangles from ONE vertex slot, ONE record → gpu digest `0xda27e77a` vs reference `0x9697fa43`, **3186 px differ, worst delta 249** |
| Re-run under a moved corpus (`0x3433f179`) | **3188 px differ, worst delta 237**; gpu digest still `0xda27e77a`, reference `0xfc6f8c42` |
| Singleton sweep | **Every one of the 6 triangles is EXACT ALONE ⇒ the defect is in the COMPOSITION** |
| Prefix bisect | n=1 ref `0x7dfa3797` gpu `0x7dfa3797` differing **0** · n=2 ref `0xbbde4a03` gpu `0xa70d44e9` differing **1711** · n=3 ref `0x7aec2899` gpu `0xb2854731` differing 2884 · n=4 ref `0xa15be882` gpu `0xef01eb26` differing 3124 · n=5 ref `0x670b2364` gpu `0x4742417e` differing 2824 · n=6 ref `0xfc6f8c42` gpu `0xefd67dae` differing 3188. **FIRST DIVERGENCE AT n=2, triangle 1, vertices (60,2) (60,60) (2,60)** |
| Probe P1 | six SEPARATE n=1 calls with no refill = **EXACT ⇒ the defect is INSIDE `gpu_tri_list`'s loop** — work done once per CALL that must be done once per TRIANGLE |
| Probe P3 | a bare op `0x08` coverage dispatch after a rendered rect = **STILL EXACT ⇒ the coverage pass is INNOCENT**; the destroyer is the INTERPOLATION dispatch |
| Probe P2 | an n=2 whose second triangle covers nothing **still lost 1711 px ⇒ triangle 0 is LOST to a dispatch that draws NOTHING**; blending and overlap exonerated |
| Located diffs | `diff @ x=2 y=2 cov[last]=0 want=0xfffb0202 got=0xff101010` (and x=3/4/5 y=2 similarly) — `got` is the clear colour |
| **CLOSED (1.56.21)** | gpu digest **`0xfc6f8c42`**, **0 px differ**, every prefix n=1..6 matches, and **P2 now reads EXACT** — so the loss depended on the second triangle actually **WRITING**. exit 95 |

### Rung 13 — texture, first contact and the wrap defect

First contact: RGBA8 3 of 4 and IDX8 3 of 4 exact, **26 px differ total**, exit 85. The failure was case 1
non-integer-scale, 13 px each format; located diffs `@ x=6 y=0 cov=255 want=0xff043b0c got=0xff033c09` — a
consistent one-LSB-per-channel offset. Case names: 0 `1:1-identity`, 1 `non-integer-scale`,
2 `magnified-3tex`, 3 `skewed`, 4 `negative-UV`. **CLOSED:** RGBA8 5/5 and IDX8 5/5 exact.

**WRAP defect** (exit 87): WRAP **0 of 2 exact** — case 0 `wrap-3x-tile` **903 differing px**, case 1
`wrap-negative-UV` **923 differing px**; located diffs `@ x=8 y=0 want=0xff003f00 got=0xff073815` show `got`
pinned to one texel while `want` walks. **Cause: the negative index was CLAMPED rather than AND-ed** — the
shader took the clamp tail with the WRAP flag set. Fixed: WRAP 2 of 2 exact, exit 95.

### Rung 14 — op `0x0C` column batching

32 x op `0x0B` = **706–858 us** vs 1 x op `0x0C` = **136–312 us** ⇒ **2.7x–5.1x**. Waves: row-major
**1504–1536** vs col-major **64** (**23–24x fewer**); 1 x `0x0C` col-major = 108–272 us vs row-major,
1.0x–1.4x. Cases: texl RGBA8, texl IDX8, texl ragged (the `py>=ph` guard holds on iron), texl seam.

**FIRST BURN exit 89** — `the SOLO list-B call was REJECTED`, so the two-op **seam** case could not run. It
is the ONLY case exercising op `0x0C` with the batch OPEN across two dispatches, i.e. **the shape a DOOM
frame actually has**, so a green run without it does not cover the real shape.

### Rung 15 — bilinear: the green result that concealed a defect

First burn: **BILINEAR 5 of 5 EXACT** with 751 px separating it from nearest — GREEN — **but frame 0 (1:1
identity) reported `vs NEAREST: 35 px differ`, falsifying the pre-registered prediction.** Cause: the taps
were `floor(u)`; they must be `floor(u-0.5)`. Validated burn: BILINEAR 5/5 EXACT, 680 px separate it from
nearest, frame 0 `vs NEAREST: 0`. ⭐ **Byte-identity between shader and reference is STRUCTURALLY BLIND to a
SHARED convention error** — only the discrimination gate, the one measurement NOT compared against the
reference, caught it.

### Rung 17 — depth: the failing burns are the important ones

**Depth clear, failing burn** (`gpu-depth-clear-cost-no-scale-iron-0728.txt`, exit 94, **three of four
predictions falsified**): 800x600 (1.92 MB) x 20 = **491,461 us** total; 4096x2048 (32 MB) x 20 =
**17,465 us** total; bytes ratio 17x against time ratio 0.0–1.0x — **32 MB cost LESS than 2x the time of
1.92 MB**, so the cost did NOT scale and the worker was a no-op. A zero return code proves only that the
syscall returned; the target is kernel-owned and unreadable from ring 3, so **TIME is the only oracle**.

**Depth clear, validated burn** (`gpu-depth-clear-op0d-validated-iron-0729.txt`, exit 95):
```
gpudepth: 800x600 (1.92 MB) x 20 = 2602 us total
gpudepth: 4096x2048 (32 MB) x 20 = 16958 us total
gpudepth: bytes ratio 17x    time ratio 65/10x
gpudepth: cost scaled with size -- the fill is doing real work.
```
An intermediate run had 1,788,344 us / 4,437,491 us with ratio 2.4x because the instrument was timing its own
rung-6 audit; the fix was `armed (the rung-6 audit ran OUTSIDE the timed region)`. The other defect the
oracle caught was a **262x per-row dispatch bug**.

**Depth test, failing burn** (`gpu-depth-rung17-1024px-differ-iron-0729.txt`, exit 91):
`witness -- 0 poison, 0 mislabelled, 0 stray word-1 writes`, `colour buffer touched at 1024 of 1024 px`,
`both submission orders -- colour differs at 0 px, z differs at 0 px` — perfectly order-independent and
deterministic — **yet `vs the CPU reference -- colour 1024 px differ, z 1024 px differ`.**
⭐ **THE TRAP: a wave-uniform kernarg misread is DETERMINISTIC**, so no order/determinism test can see one;
only the external comparison caught it.

### Rung 18 — perspective, four burns

Burn 1: the `--persp` arm printed its banner and returned **exit 100** with no comparison emitted.
Burn 2, **exit 86**: buffer touched 4096 of 4096 px; **vs PERSPECTIVE reference 748 of 1541 covered px
differ; vs AFFINE reference 769 of 1541 differ** — differs from BOTH, so the divide is not merely falling
back to affine. Burn 3, **exit 87**: vs PERSPECTIVE **0 of 1541** differ and vs AFFINE **731** — the right
numbers, but the `covered nothing` guard still fired. **CLOSED exit 95.**

### Rung 19 — mine-cart, the consumer close

Burn 1 (`gpu-mine-cart-rung19-arena-race-iron-0730.txt`): `--check` host gate PASS — 300 frames built (240 on
the ride path, 60 at extremes), **19,762 triangles**, per frame 66 of 66 possible, dropped coord 0 / w-band 0
/ oversize 0, dropped degenerate 38 (cross EXACTLY 0, so they cover no pixel and are not holes), **peak |D|
260,066,240 of 2,147,483,647 permitted (margin 8x)**, peak |N| 6,424,821,699,405,760 against a 2^62 bound,
every packed record re-parsed by the kernel's rules with 0 violations, worst RIDE frame fills 15,660 of
16,000 samples with background excluded, floor/ceiling and walls contend for 11 of 16,000 samples at worst,
MUTATION gate (one fraction bit set in one coordinate) caught and reported `GPO_E_SUBPIXEL`. RIDE drew 900
frames / 2700 world units / 0 dropped / peak |D| 259,600,320.
⛔ **But the PANEL showed floor and ceiling missing and walls drawn twice ⇒ a kernel arena race, and this
game is the first caller that could expose it.**

Burn 2 (closed): `--check` now 420 frames (240 ride + 120 at real screen offsets + 60 extremes), **19,162
triangles**, per frame 64 of 64, with two NEW gates — `the frame is ONE op 0x0F record (0 frames emitted a
second list): PASS -- op 0x0F REPLACES its rect, so records cannot be layered` and `vertices are
FRAMEBUFFER-ABSOLUTE: moving dstxy by (80,96) moves every vertex with it: PASS`. RIDE 600 frames PRESENTED /
600 drawn / 0 dropped, twice.

### Rung 5 — GPU wedge recovery: recovery is worse than the hang

`gpu-wedge-recovery-arm-console-survival-iron-0725.txt`, 1.56.16.

- **ARM C baseline:** `recover: ARM C -- matmul bit-correct`, exit 95.
- **ARM A, deliberate wedge** (a `WAIT_REG_MEM` that can never be satisfied): `command ring not responding`;
  forensic block `rptr 529 wptr 529 hqd_active 1` · `grbm_status 3028 grbm_status2 8 cp_stat 0` ·
  `fence expected c2f0d02e saw 0` · **`breadcrumb NEVER WRITTEN -- the CP executed no packet at all`**,
  plus a 16-dword ring dump. exit 95 (wedged as designed).
- **ARM B, recovery ladder:** `recover R-2 FAILED -- CP_HQD_ACTIVE stuck at 1` → `R-3 MEC halt/un-halt
  cycled` → `R-2 FAILED` again → `R-4 GIVING UP. gpu_wedged=1; GPU syscalls will refuse.` — **exit 91.**
- **ARM C after recovery:** forensic block `rptr 534 wptr 614 hqd_active 1` · `grbm_status a0003028
  grbm_status2 10100008` · `fence expected c2f0d02e saw deadbeef` · `breadcrumb seq 1 of 2 -- the hang is
  AFTER this packet block`; `matmul dispatch did not complete`, **exit 89.**
- **ARM D:** the console and shell remain alive on the CPU blit path while the GPU is wedged.

⇒ **agnos can DETECT a GPU hang and SURVIVE it; it CANNOT CLEAR one.** R-4 must be the default on any
ambiguity.

### The GPU tool exit-code vocabulary (a red exit names WHICH oracle fired)

`85` digest/pixel mismatch · `86` a negative control failed · `87` covered nothing / a sub-case failed ·
`89` tgid or a case could not run · `91` shape/reference mismatch · `94` a ratio check failed ·
`96` no live display (QEMU has no DCN) · `98` latch blocked · `100` no measurement emitted ·
**`95` = the assertion PASSING, not merely the absence of failure.**

---

## 1.15 BENCHMARKS

### Rung-10 crossover — the kill gate (1.56.18; re-run at 1.56.19 within noise)

**PRE-REGISTERED prediction: unbatched crossover ~12,000 covered px, batched ~50,000 covered px/frame.
MEASURED: 1,751 for BOTH.** Wrong by ~7x, in the **favourable** direction. A crossover ABOVE a real frame's
coverage would have KILLED the tier-1 coverage justification for rungs 11–12; it did not.

Timed via `uptime_us` syscall #95 (rdtsc), each point repeated to ≥100 ms and divided; both sides same boot,
same geometry, same edge list.

| size | covered px | CPU | GPU unbatched | GPU batched-16 |
|---|---|---|---|---|
| 32x32 | 423 | 27 us | 33 us — CPU wins (gpu 122% of cpu) | 28 us — CPU wins (103%) |
| 64x64 | 1751 | 101 us | 35 us — GPU wins (285%) | 31 us (322%) |
| 96x96 | 3968 | 219 us | 50 us (436%) | 46 us (473%) |
| 128x128 | 7156 | 384 us | 58 us (662%) | 54 us (711%) |
| 192x192 | 16128 | 844 us | 87 us (968%) | 84 us (1004%) |
| 256x256 | 28851 | 1484 us | 124 us (1197%) | 117 us (1270%) |

### Edge-cap sweep (128x128 fixed, `n_edges` varied)

```
ne   4  covered 6384   gpu   66us   (9.50 us/edge)
ne   8  covered 9060   gpu  105us   (9.62)
ne  16  covered 9776   gpu  186us   (9.87)
ne  32  covered 9976   gpu  342us   (9.81)
ne  64  covered 10012  gpu  655us   (9.79)
ne 128  covered 10016  gpu 1278us   (9.76)
ne 256  covered 10016  gpu 2525us   (9.75)
```

**us-per-edge is FLAT** (9.50 → 9.75, ~2.6% across a 64x range), so cost is linear in E.

⛔ **NOT MEASURED, DO NOT EXTRAPOLATE: `n_edges` ABOVE the shipped `EDGE_CAP` of 64.** Linearity is
plausible, but **the cap must move on a direct `EDGE_CAP_PROBE=1` measurement, never on the arithmetic model
that set it.**

### Texture cost model (rung 13 bench, consistent across five burns)

32x32 = **49.8–56.3 us/dispatch**; 256x256 = **157.1–162.5 us/dispatch** ⇒ **FIXED OVERHEAD ~48–54
us/dispatch** and **SLOPE ~1582–1677 ps/px (1.5–1.6 ns/px)**. Two-point fit: **52.7 us fixed + 1.64 ns/px**.
At 256x256 that is ≥3629–3753 MB/s (a **LOWER BOUND** — texel traffic counted one dword per covered pixel
while the cache serves repeats). Rung-14 budget @35 fps: 521–593 dispatches/frame before ANY pixels, or
17–18 Mpx/frame if fused into one.

**FULLCOV path** (coverage passes skipped, byte-identical to a 255 mask): 32x32 = 23.4–28.7 us,
256x256 = 58.5–62.8 us ⇒ a **25–29 us saving at 32x32 (46–53%), two of three dispatches removed**, raising
the budget to 992–1218 dispatches/frame @35 fps. Headline: **52% saving.**

### Rung 14 — op `0x0C`

32 x op `0x0B` = 706–858 us vs 1 x op `0x0C` = 136–312 us ⇒ **2.7x–5.1x** with **23–24x fewer waves**
(1504–1536 row-major vs 64 col-major).

### Depth clear cost model

**FIXED 86.5 us/dispatch + 22.7 ps/byte = 44.1 GB/s marginal.** Fixed share 67% at 1.92 MB, 10% at 32 MB.

### Dispatch-cost verdict — the fixed term is PER-PRIMITIVE

`gpu-prof-fixed-term-per-primitive-iron-0728.txt`, 1.56.28:
```
gpuprof: LO  n=32   copyin=0us validate=4us  build=91us  wait=205us  cpu=95us   grid=32x32  waves=1024 (predicted 1024)
gpuprof: HI  n=256  copyin=0us validate=11us build=648us wait=762us  cpu=659us  grid=256x32 waves=8192 (predicted 8192)
gpuprof: CPU(hi)/CPU(lo) = 6.9x  against 8.0x if PER-PRIMITIVE, 1.0x if PER-DISPATCH
gpuprof: VERDICT -- CPU scales with primitive count. F IS PER-PRIMITIVE.
```
**A 640-column frame carries this cost and NO transpose removes it.** This capture is what corrected the
earlier claim that lane occupancy was the lever — the lever is `gpu_tex_prep` on the CPU.

### ⛔ THE INSTRUMENT MEASURED ITSELF

`gpu_rt_arm`'s first call of a boot runs the entire rung-6 audit, ending in `klug_spill()` — a **64 KB ext2
write to NVMe** — **INSIDE the first timed loop**. That is **~490 ms of filesystem I/O amortised across 20
iterations of ~50 us of real work: ~500x the real work.**

**The published "89 ms per clear / ~21 MB/s" was CONTAMINATED; the true per-clear cost was 64.9 ms**
(108.2 us x 600 rows, ~30 MB/s). The per-row diagnosis was confirmed to 0.1%: small
(1,788,344 − 490,462)/20 = 64,894 us / 600 rows = **108.2 us/row**; large 221,875 us / 2048 rows =
**108.3 us/row**. Fixed by issuing a throwaway 64x64 clear before any timer starts.

---

## 1.16 ARENA / RENDER-TARGET AUDIT — verbatim

Repeated verbatim in every rung-17+ burn:

```
gpu: MC_VM_FB_OFFSET raw f70 => carveout phys base f70000000
gpu: arena phys ff0000000  mc f480000000  size 200000
gpu: highest published slot c0000   sacrificial slot 1f0000
```
```
gpu: ---- RENDER-TARGET REGION AUDIT (read-only) ----
gpu: carveout phys base f70000000  mc base f400000000  vram 3072 MB
gpu: rt region offset b0000000 size 10000000 ends c0000000
gpu: rt phys 1020000000  mc f4b0000000
gpu: live scanout mc f400000000
gpu: RT AUDIT PASS -- the region is provably unclaimed
gpu: ---- END RENDER-TARGET REGION AUDIT ----
```

The region ends at **`0x1030000000`** = **exactly the `top=1030000000`** the boot path reports from an
**INDEPENDENT** source (`RAM: usable=62305MB top=1030000000`) — two unrelated witnesses agreeing.
**Check 7 (the live scanout address read out of DCN) is the only witness agnos did not write.**

⚠ **The `gpuwedge --audit` arm's "READ-ONLY" label was FALSE** — despite its banner it audited and then
fired an **unguarded write**. Renamed `--slot-audit`. *A capture is only read-only if the code is read-only,
not if the banner says so.*

---

## 1.17 GL2 / SCANOUT / CP-DMA COHERENCE — the S3 pair, and it disagrees

⚠ **KEEP BOTH RUNS. The pair IS the evidence that the invalidate arm is not stable across runs.**

**Run 1** — `gpu-shader-coherence-s3-four-arm-iron-0722.txt`:
```
gpu: S3-A shader->fb  WB=on  cpu-read 4096 of 4096  COHERENT
gpu: S3-B shader->fb  WB=off cpu-read 0 of 4096  STALE
gpu: S3-C shader->cpdma WB=on  read  4096 of 4096  COHERENT
gpu: S3-C shader->cpdma WB=off read  0 of 4096  STALE
gpu: S3-D cpdma->shader INV=on  new  4096 of 4096  COHERENT   stale 0
gpu: S3-D cpdma->shader INV=off new  4096 of 4096  COHERENT   stale 0
```

**Run 2** — `gpu-shader-coherence-s3-inv-off-stale-iron-0722.txt`, **same 1.56.4**, `S3-D primes executed
3 of 3`. A/B/C identical, but:
```
gpu: S3-D cpdma->shader INV=off new  0 of 4096  STALE       stale 4096
gpu: S3-D CONTROL cpu-wr INV=off new 0 of 4096  STALE       stale 4096
```

⚠ **The four-arm file is cited BY LINE NUMBER (`:133-141`) by `agnos/docs/development/planning/edge-cov-9b.md`,
which uses it to show `gpu.cyr` credits the 4096-of-4096 stale result to the pre-dispatch INVALIDATE when the
capture proves it belongs to the WRITE-BACK. THOSE LINE NUMBERS MUST NOT SHIFT.**

---

## 1.18 MODESET — latch protocol, exit codes, M-series results

### The latch protocol

`/.modeset-armed` is an **arm-once-per-boot latch that SURVIVES REBOOTS ON PURPOSE**, so a wedging modeset
cannot re-fire. A latch left behind by a previous boot **BLOCKS EVERY ARM of the next one** —
`modeset: previous attempt did not disarm -- SKIPPED` at boot, then
`arm refused -- latch already blocked this boot` / exit 98 per arm, before a single register is touched.

**Recovery is `rm /.modeset-armed`. NO REFLASH, EVER.** Disarm and re-run in the same boot. Its omission
voided the 2026-07-31 re-run. Deliberately NOT auto-disarmed at boot (`modeset_latch.cyr:250-273`):
disarming too early gives an unbounded, filesystem-invisible re-attempt loop escapable only by reflash; too
late costs one `rm`.

Log lines: `modeset: latch ready ino=<n>` · `latch consts BLOCKED=1 ARMED=1 TOKEN=1297040453` ·
`latch armed at site=<N> ticks=<n>` · disarm → `modeset: verified good, latch cleared`.

⛔ **The disarm bug — FIXED 2026-07-31.** `modeset_disarm()` deleted the latch file, verified it gone,
printed `verified good, latch cleared` — **and then left arming DEAD for the rest of the boot, two separate
ways**: it never cleared the boot-lifetime `blocked` flag, and it zeroed the latch inode without re-creating
it. **So the recovery the kernel printed three times per boot BRICKED arming**, whether the boot was blocked
or clean. Both fixed; the QEMU disarm lane now asserts that arming works after the `rm`, and that assertion
was mutation-tested to fail without the fix.

⚠ **`modeset --x` and `run /bin/modeset --x` are IRON-PROVEN IDENTICAL** (2026-07-31, both forms in one boot,
byte-identical output, same exit 95). Any future claim that the prefix matters is false.

⛔ **`rc 0` / `exit 95` means the WRITES went out. It does NOT mean sound came out.** Every command spills its
log to `/klug.txt` as it goes, so even a hang leaves evidence.

### Modeset exit codes

`95` OK · `98` latch already blocked this boot · `96` arm-first / display DARK (QEMU's answer) / no
GPU-carveout · `93` an ATOM step failed · `92` off-rate · `91` watchdog fired · `90` every CPU phase read
0 us (TSC calibration or profile wiring broken — **VOID**, not "instant") · `89` disable never stopped the
pipe, or a `#92`/`#86` call failed · `88` BE↔FE · `87` the kernel predates the `#89` profile tail ⇒ **a STALE
KERNEL was flashed** (`--update-fs` instead of `--update-all`) · `84`/`83` usage / no-arg.

### M-series iron results

| Burn | Ver | Result |
|---|---|---|
| First clean readout | 1.56.10 | `caps OK · opmask=3 · flags=11 · h_active=2560 · v_active=0 · h_total=2720 · v_total=1481 · pixclk_100hz=2415014 · refresh_mHz=59950 · latch-armable YES · display LIT · pixclk MEASURED`, exit 95 |
| M4 lock cycle | 1.56.11 | `lock begin pipe 0 vtotal 1480 (written back unchanged)` → `lock ack 1 readback 1480 hold 120 ms` → `I1 frames 1683 -> 1694 advanced 1`. ⚠ A green M4 does NOT prove a write commits — V_TOTAL written back to its own value makes "committed" / "shadow-only" / "never left shadow" indistinguishable |
| **M5 — THE FIRST REAL MODESET** | 1.56.11 | Pre-state `v_total 1481 h_total 2720 ctrl 0 pixclk_100hz 2415020`. `[T+1931ms] A v_total 1481 refresh 59951 mHz predicted 59951` → `[T+4053ms] B v_total 1501 refresh 59152 mHz predicted 59152 lock ack 1` → `[T+6151ms] C v_total 1481 refresh 59951 mHz`. **A ~13,300 ppm step against a 12–17 ppm noise floor. Proves shadow→VUPDATE→live commit.** exit 95 |
| M6 recommit envelope | 1.56.12 | Pre-state `v_total 1481 ctrl 2147554049 (0x80011301) otg_clk 65793 (0x10101) optc_clk 6`. `OTG_MASTER_EN 0` → `frame count 2615 -> 0 stopped 1` → reprogram → `OTG_MASTER_EN 1` → `resumed 1 frame count 115 refresh 59951 mHz = predicted`. Notes: `OTG_CLOCK_CONTROL was 65793 not 0x3` and `OPTC_INPUT_CLOCK_CONTROL was 6 not 0x3` — **forcing 0x3 would very likely have left the panel DARK; writing back the SAVED values is why it relit.** exit 95, **but the instrument is BLIND to a black screen** — a green OK with a black screen is the underflow-dark case |
| M8d encoder-only edge | 1.56.13 | 93-register dump. Pre-state `dig 1 be_cntl 268567040 (0x10020200) v_total 1481`; envelope open → `frame 3201 -> 0 stopped 1` → ATOM #4 `encoder rc 0` → stream attributes + infoframes → **ATOM #76 SKIPPED** (built without `ATOM_RUN_TRANSMITTER`) → envelope close → `resumed 1, 59951 mHz`; `be_cntl` unchanged `0x10020200`, `DIG_MODE 2 -> 2`. exit 95 |
| **M8e REAL PHY EDGE** | 1.56.14 | Pre-state `dig 1 phyid 1 be_cntl 0x10020200 be_en 257 v_total 1481`; envelope open, `frame 1907 -> 0`; ATOM #4 rc 0; **ATOM #76 CYCLE DISABLE (rc 0) then ENABLE (rc 0) — a real PHY power cycle, panel goes dark**; BE↔FE pulse + post-#76 replay; envelope close; `resumed 1, 59951 mHz`; `be_cntl 0x10020200` unchanged, `DIG_MODE 2 -> 2`. exit 95. **The operator kept typing afterwards.** RDPCSTX1 lane enables stepped DOWN `0xd1f000→0xd0e000→0xd0c000→0xd08000→0xd00000` and back UP →`0xd1f000` — a perfect round-trip. ZERO writes to `556F`, UNIPHYA (`5D2D`/`5D2E`) or RDPCSTX0 (`5DE9`/`5DF0`/`5E00`-`5E12`) — the phyid fix validated at the write level |
| M9 audio arm | 1.56.14 | Two arms in one boot, both exit 95, both silent — **and both streamed digital silence** (§2.1) |

**D8 ANSWERED:** the PHY does **not** need a running pixel clock to lock — the #76 cycle ran with the OTG
DISABLED and came back (`ENABLE rc 0`, `resumed 1`, refresh exact). agnos's envelope placement is validated;
the "move the cycle after the envelope close" contingency is not needed.

### ⛔ OPTC underflow bit10 is a DEGRADED instrument on this box

`OPTC0_UNDERFLOW` bit10 is **STICKY and already reads 1 at boot on this pipe.** Every modeset run logs
`underflow bit10 1 -> 1` and `NOTE OPTC underflow bit10 was already set BEFORE the modeset -- pre-existing`.
An absolute `bit10 != 0` check false-fails; **only a before/after DELTA is valid**, and the write-1-to-clear
bit is **unverified** in agnos. The picture oracle is the operator's eyes.

The D-lane burns (`dcn-dlane-underflow-check/-prelatched/-otg-lock-acked-iron-0722.txt`, 1.56.5) recorded the
same: `gpu: d1 hubpret0 saved 14942208 underflow 1`, `d1/d2 underflow was ALREADY latched at entry - check
degraded`, `d1/d2 otg lock acked 1`. **The D-lane cost five burns wired as boot selftests. Visual tests must
NOT be boot selftests.**

### Modeset `--dump` group inventory

M1-OTG0 (21 regs) · M1-VTG (1) · M1-OPTC (5) · M1-OPP/FMT (8) · M1-MPC (6) · M1-HUBP0 (11) · M1-PG (3) ·
M1-BASE1 (13) · M2-PHY/RDPCS (10) · M3-scaler (4) · M8-76readset (12) · M8-digbe (8) · M12-pixclk (6 then
10) · M12-pllblk (9 / 49 / 95). Totals seen on iron: **81 (M1) → 93 (M8d) → 101 (M8) → 107 (M12) → 120 / 160
/ 206** (pllblk narrow / safe / wide).

⛔ **Decode M1 dumps with `scripts/m1-decode.py`, NEVER BY EYE — decoding by eye cost a burn** (the D-lane
burn-3 read `4294902881` as `0xFFFF0A61` when it is `0xFFFF0461`, and the two differ in exactly the field
that decides whether the blender runs).

---

# PART 2 — WHAT IS FALSIFIED

Each row: the claim, and what killed it.

## 2.1 HDMI audio

| Falsified claim | What killed it |
|---|---|
| **The DCCG SYMCLK lead** ("re-priming SYMCLKA arms the sink") | **Two independent kills.** (1) **Register identity** — abs `0x159`–`0x15C` are `DPPCLK0..3_DTO_PARAM` and abs `0x176` is `DPPCLK_DTO_CTRL`, display-pipe clock DTO parameters, **not** symbol-clock enables. The real `SYMCLKA_CLOCK_ENABLE` is abs `0x160`, and **amdgpu writes ZERO SYMCLK registers anywhere in the 11,582-entry modeset capture.** (2) **Behavioural** — the 1.55.24 in-boot A/B ran two passes of window A (symclk OFF: `159=0 15a=0 15b=0 15c=0 176=0`) against window B (symclk ON: `159=0xd000d 15a=0xd000a 15b=0xd000a 15c=0xd000a 176=0x1111`). **The writes demonstrably LANDED and the sound was unchanged.** Also: abs `0x159` reads 0 while the display is lit and working — if it were DIG1's symbol-clock enable, 0 would mean no picture |
| **The AFMT RAMP hypothesis** | 1.55.20. Radeon-lineage `AFMT_RAMP_CONTROL0-3` programmed (`0xffffff` / `0x7fffff` / 1 / 1, confirmed in the dump). **Still silent AND the shutdown release pop DISAPPEARED** ⇒ non-zero envelope values **actively WORSEN** DCN 2.1. Reverted. **NEVER RE-PROPOSE** |
| **Sample MAGNITUDE** | 1.55.21. HDMI instance driven at **−0.8 dBFS** (amp 30000) with the full `tonegen` battery — still silent. `AFMT_AUDIO_CRC` is amplitude-blind and the sink's amp was armed, so magnitude was the last never-measured quantity |
| **"The ATOM ENCODER setup is the missing step"** | 1.55.23. An encoder-setup-only run (`transmitter SKIPPED (encoder-only, PHY untouched)`, `encoder rc=0`, 5r/5w/2d, `HDMI bringup OK`) was display-SAFE (reached the shell) but **STILL SILENT**, with the register file byte-identical to the silent baseline |
| **"The silence is a MISLABELLED REGISTER, the `0x607` class of bug"** | The offset audit: 105/105 offsets match the canonical v6.6 headers, 0 mismatches, all BASE_IDX correct. **The offset axis is CLOSED** |
| **The IEC-60958 FRAMING reading of the CRC taps** | If either tap read 60958 framing its CRC would be **NON-ZERO over an all-zero PCM stream**, because `AFMT_60958_0/1/2` are programmed non-zero and byte-identical on both paths. **Digital silence read exactly `0x000000` at BOTH taps.** `CRC_SOURCE` selects a STAGE, not a channel |
| **CRC reading (2): "the counter completed and nothing traversed"** | CASE C, the null. With nothing playing and the audio clock still on (`AFMT_CNTL 0x101`), **`CRC_DONE` NEVER ASSERTS at either tap.** The counter genuinely requires samples to traverse |
| **CRC MODEL B** ("one counter gated by the shared INPUT strobe; SOURCE only muxes which data bus feeds the CRC") | **Refuted BY DEMONSTRATION.** Model B predicted `DONE=1 / CRC=0` under mute (the input never stopped: HDA DMA runs, LPIB advances, the codec keeps feeding). **BOTH COUNTERS STOPPED DEAD instead**, in both the bit11-set and bit11-cleared confound arms |
| **The entire Azalia / codec / HDA-link / DMA / converter / stream-tag class** | **EXONERATED, FINAL, NOT PROVISIONAL.** Includes `CONVERTER_FORMAT` (ix `0x02`), `AUDIO_DESCRIPTOR0` (`0x28`), `SINK_INFO0` (`0x3a`), `MULTICHANNEL_MODE` (`0x58`), the un-issued verb `0x789`, and the whole `dce_aud_az_configure` gap. All are UPSTREAM of tap 0, and tap 0 carries real samples. **Do not re-chase** |
| **The whole REGISTER-POKE class of fix** | Every AFMT control register is byte-identical to a working amdgpu and the audio is still silent — and by 1.55.26 the last three diverging registers (`DTO0_MODULE`, `ACR_STATUS_0`, `ACR_48/44/32_0`) were **also** made byte-identical, **still silent**. The cause is not register-visible |
| **The DMCUB T-series** (DMCUB-mediated bring-up) | `DMCUB_CNTL 0x20000`, `SCRATCH0 0`, INBOX1 base/size/wptr/rptr all 0, `NOT attach-ready` — the GOP leaves DMCUB in soft-reset with no ring and no firmware. Arc redirected to host-ATOM |
| **`phyid = 0`** | A best-effort VBIOS object-info derivation (`enc_enum − 1`) carrying its own `[TODO confirm on iron]`, hardcoded at `atom.cyr:971`. Replaying ATOM #76 against the H5 iron snapshot showed phyid=0 produces an **87,292-read POLL STORM** while phyid=1 is clean (21r/17w/5d). The live-silicon rule: the phyid is the DIG that is LIVE with `DIG_MODE != 0` — DIG1 |
| **L1 as a userspace discriminator** | STRUCTURAL, not a bug to fix. The two writes agnos performs routinely (`OTG_MASTER_EN → 0` and the `FE_SOURCE_SELECT` BE↔FE bracket) each **hard-wedge the APU from userspace**, so userspace can only run a strict SUBSET of agnos's program, and that subset produces no audio. The positive control (arm D) was silent with all four validity conditions verified, which **VOIDS** the session |
| **"The console was scanning the pipe out, which is why the `OTG_MASTER_EN` write wedged"** | The wedge **reproduced with fbcon UNBOUND** from the framebuffer |
| **"The sink might be deaf"** | Killed 2026-07-15 by the pattern-matching ear test. Twelve burns had assumed audibility with no evidence beyond "a 1.55.14-era capture was taken while Firefox was playing", which proves only that ALSA opened the device |
| **"`state: RUNNING` / advancing `hw_ptr` / advancing `LPIB` prove audibility"** | That is the exact class of evidence that read green through twelve mute burns |
| ⚠ **"M9 eliminated SEQUENCING"** | **RETRACTED — the M9 burn was a NULL EXPERIMENT.** Both arms streamed DIGITAL SILENCE (no `HDA_TONE`, no ring-3 feed ⇒ both arms fed a zero-filled ring), and "both silent" was recorded as the falsification of the sequencing candidate. **Sequencing is RE-OPENED.** A silent ring prints a complete, healthy, entirely believable log — nothing downstream can tell it from a hardware answer, which is why it survived three cuts |
| ⚠ **The tap-bisection premise that excluded the whole HDA/codec half** | STALE. It rests on `tap1 = 0x000000`, which appears in **exactly ONE capture** — the burn that forced amdgpu's CTS literal and made the output worse. Nine other captures read non-zero at both taps |

## 2.2 ⛔ NEVER REPLAY `amdgpu-hdmi-transmitter-phy-seq-0717.txt`

**RETRACTED 2026-07-19.** This file is **NOT** the RDPCS/DPCS PHY bring-up sequence its own header claims.
It is **HUBPREQ0/HUBPREQ3 PAGE-FLIP traffic**: every offset decodes to `DCSURF_*_SURFACE_ADDRESS` /
`FLIP_CONTROL`, and the recurring values `0xb2f00000` / `0xb2000000` / `0x000000f4` are **framebuffer
addresses**. It was never "the P5b input."

⛔ **NEVER REPLAY IT — doing so writes framebuffer addresses and flip control into the live scanout HUBP.**

**The bytes are a valid capture; the header is wrong.** Kept on disk for exactly that reason.

## 2.3 GPU raster

| Falsified claim | What killed it |
|---|---|
| Rung 12: "overlap ORDER is the first suspect — a list is composited in submission order" | The tool printed that line twice and was wrong both times. The actual defect was work done once per CALL that had to be done once per TRIANGLE, inside `gpu_tri_list`'s loop. P3 exonerated the coverage pass; P2 exonerated blending and overlap entirely |
| Rung 12: "suspect the EMISSION" (twice) | Both times the defect was in **THIS TOOL's reference** — the instrument was feeding the reference the wrong coverage. `trimodel` proves the algorithm and two assemblers agree on the code; **the instrument is NOT above suspicion** |
| Rung 12: cache/coherence and fence-sequence theories | The PM4 per dispatch (`ACQUIRE_MEM(INV)` → `DISPATCH` → `CS_PARTIAL_FLUSH` → `ACQUIRE_MEM(TCWB)` → fence) was correct on paper and was **never wrong**. Declining to "fix" it through three burns was right |
| The pre-registered rung-10 crossover (~12,000 unbatched / ~50,000 batched px/frame) | **MEASURED 1,751 for both — wrong by ~7x**, in the favourable direction |
| Rung 17: three of four depth-clear predictions | 32 MB cost **LESS** than 2x the time of 1.92 MB (bytes ratio 17x vs time ratio ~0), so the op-`0x0D` worker was a **no-op** even though both clears returned 0 |
| **"A green oracle proves the shader"** — paid for with a burn at rung 15 AND again at rung 17 | Rung 15: BILINEAR was 5/5 byte-exact against the reference **while both sides used `floor(u)` instead of `floor(u-0.5)`**; only the discrimination gate caught it. Rung 17: colour and z agreed at 0 px across **both** submission orders while differing from the CPU reference at 1024 px in both — a wave-uniform kernarg misread is deterministic |
| `v_rcp_f32` for the perspective divide (rung 18) | **REJECTED despite the plan prescribing it** — using the hardware's own reciprocal in the reference would have made the reference a **MODEL OF THE HARDWARE**, the same shared-premise structure that already cost rungs 15 and 17 a burn each |
| "Recovery clears a GPU wedge" | The ladder (R-2 dequeue+re-map, R-3 MEC halt/un-halt) never cleared `CP_HQD_ACTIVE`, and after it ran the ARM-C negative control (previously bit-correct matmul) **FAILED**. R-4 must be the DEFAULT on any ambiguity. ⚠ Do NOT read ARM C-after as "recovery corrupts the GPU" — the GPU was still wedged (`hqd_active 1`) when C ran because R-4 had given up. That branch remains **UNTESTED** |
| The `gpuwedge --audit` "READ-ONLY" label | FALSE — it audited and then fired an unguarded write. Renamed `--slot-audit` |
| The D-lane underflow check as a fresh-underflow detector | OPTC bit10 and the HUBP RET underflow are **ALREADY LATCHED AT ENTRY on every boot**. Cost five burns wired as boot selftests |
| ⛔ **`n_edges` above `EDGE_CAP` 64** | **NOT MEASURED. DO NOT EXTRAPOLATE.** The sweep covers 4..64 only |

## 2.4 Other

- **SDMA is PARKED, not broken hardware.** `sdma-ring-up-verified-iron-0721.txt` (1.55.28): ring up **FIRST
  TRY** — `SDMA firmware loaded (PSP-validated)`, `sdma halt 0 idle 1 rptr 0 wptr 0`, `sdma ring ready (F32
  running, idle)`. `sdma-no-fetch-final-state-iron-0721.txt` (1.55.29): `sdma halt 0 idle 1 rptr 0 wptr 0
  cntl 262146` then `sdma copy TIMEOUT rptr 0 wptr 44 cnt 266269 base 4102029824 halt 0 cap 0 cntl 262146`
  — neither the NBIO-routed doorbell (`cap 0` = CAPTURED=0) nor a bare register-wptr made the engine fetch,
  even with `AUTO_CTXSW` set (`cntl 0x40002` ⇒ b18 latched, so scheduling was not the gate).
  ⚠ **This is an agnos SETUP gap, NOT a hardware limit — Linux drives SDMA on this box.**
- **CP-DMA: all three 2D primitives green in one boot** (`cpdma-copy-fill-blit-verified-iron-0722.txt`,
  1.55.31): `CP-DMA hardware copy verified (4KB, dst==src)` · `fill verified (4KB, all=pattern)` ·
  `blit verified (8 rows, strides differ)`. The blit line's untouched-padding assert proves real per-row
  stride addressing, not a linear copy.
- **Shader state registers are NOT readable on gfx90c** — a structural limit, confirmed by re-read. The probe
  reports `shader state rsrc1 221 vgpr 29 sgpr 3 · rsrc2 0 usersgpr 0 tgid_x 0 tgid_y 0 · threads 0 l2cntl
  525827 · scratch ring 0 rsrc1 deselected 221` then either `shader state reported (SH regs not readable;
  L2 on)` or `shader state probe DISAGREES (context or field layout wrong)`. Both the first DISAGREES and the
  deliberate re-read fired.
- **ACPI S5 ground truth** (`acpi-s5-known-good-archaemenid-0719.txt`): archaemenid's AMI DSDT is 36,097
  bytes, revision 2, OEM `ALASKA A M I `. `_S5_` is `Package(0x04){0x05, Zero, Zero, Zero}` ⇒ **SLP_TYPa = 5,
  SLP_TYPb = 0.** Reached two independent ways (`iasl -d` + agnos's own `acpi_find_s5` scanner re-run
  byte-for-byte: `_S5_` at DSDT offset 12422, exactly one occurrence; preceding byte `0x08` NameOp; PackageOp
  `0x12` present; PkgLength lead `0x07` ⇒ 0 extra bytes; element 0 = `0x0A 0x05` BytePrefix 5; element 1 =
  `0x00` ZeroOp). Raw bytes at 12406..12445:
  `00 00 08 5f 53 34 5f 12 07 04 0a 04 00 00 00 08 5f 53 35 5f 12 07 04 0a 05 00 00 00 14 4d 04 5f 50 54 53
  01 a0 45 04 68`. ⚠ **QEMU CANNOT validate this** — its `_S5` is a package of all zeroes, so a completely
  broken scanner passes there.
- **`amdgpu-hdmi-modeset-writes-0717.txt` is a KEEPER and the capture is sound** — ftrace (nop) of amdgpu's
  entire HDMI-modeset MMIO write stream, 11,582 entries / 11,594 lines, ~1.2 MB, captured across an
  unplug/replug. Format: `amdgpu_device_wreg: 0x1638, <abs dword>, <value>`. **Two READINGS of it were
  wrong** (the SYMCLK lead, §2.1); the bytes were never wrong.

---

# PART 3 — WHAT IS OPEN

- **HDMI audio.** Sequencing is **RE-OPENED** (the M9 null, §2.1). Surviving candidates after ~24
  un-adjudicable burns: **(b) a write that does not latch** and **(c) the bare-metal environment**.
  ⛔ **Every future burn needs a NEGATIVE CONTROL IN THE SAME BOOT.**
- **The CRC null on agnos's own path.** The arc's CRC probe prints "saw samples, but they are silence" on a
  zero CRC and has never earned that *on agnos* — the calibration that proved both taps content-sensitive
  used only stimuli that FLOWED, on amdgpu. `MDO_OP_CRCCAL` takes the null in one boot: feed STOPPED →
  measure · RUNNING → measure · STOPPED again → measure. It needs **no ear**, which is why it is immune to
  the sink-latched state that made ~24 prior burns un-adjudicable.
- **The sticky-overflow tension** (§1.9) — fill outpacing a drain that demonstrably runs. Not reconciled.
  Possibilities, none established: agnos's drain runs slower than 48 kHz; overflow has a second cause; the
  overflow latched once during setup.
- **The `EDGE_CAP` above 64** — must move on a direct `EDGE_CAP_PROBE=1` measurement.
- **The S3-D invalidate arm** — two runs of the same kernel version disagree (§1.17).
- **GPU wedge recovery after a *successful* recovery** — never tested; R-4 gave up before ARM C ran.
- **The OPTC underflow write-1-to-clear bit** — unverified in agnos.

---

# PART 4 — FILE INDEX

The `.txt` captures are the raw evidence. **They stay on disk untouched and are referenced only by name.**
94 `.txt` files + 27 `l1-*` session directories.

⚠ **`dcn-audio-live-amdgpu-known-good-2026-07-15.md` is KEPT ON DISK despite the `.md` extension — it is a
~1,100-line BAR5 register dump captured while HDMI audio was audibly playing, not prose.**

## 4.1 Display / audio ground truth

| File | Claim |
|---|---|
| `dcn-audio-live-amdgpu-known-good-2026-07-15.md` | THE ANSWER KEY — complete BAR5 state amdgpu leaves while HDMI audio AUDIBLY plays; 36 DIG regs x 5 encoders + 34 Azalia ordinals x 8 endpoints |
| `dcn-audio-gop-dvi-full-0724.txt` | ⭐ THE GOP-DVI PIPE agnos actually inherits — 98 registers, amdgpu blacklisted. Irreplaceable without another blacklisted boot |
| `dcn-audio-known-good-full-0716.txt` | amdgpu-playing DCN 2.1 display-audio BAR5 dump, pure read-only |
| `dcn-audio-known-good-az-0716.txt` | Same, with the Azalia INDEX written (`az_indexed=YES`) |
| `hda-codec-known-good-716.txt` | ATI R6xx HDMI HDA codec dump (codec / PCM / ELD) from a working amdgpu path |
| `dcn-gop-dvi-readonly-0720.txt` | GOP-DVI read-only pipe dump; categorical phyid rule; 0x5Dxx proven read-safe |
| `dcn-amdgpu-hdmi-phy-0720.txt` | The amdgpu-HDMI side-by-side of the above; PHY block identical on both pipes |
| `dcn-pipe-state-readonly-0717.txt` | Full read-only DCN 2.1 display-audio dump (946 lines), broad pipe-state reference |
| `dcn-hubp-regdump-p4-anchor-iron-0720.txt` | ⭐ CRACKED P4 — anchored the real viewport (`0x5EA` = 800x600) and pitch (`0x607` = 832 px); ended ~8 burns of derived-offset guessing |
| `amdgpu-hdmi-modeset-writes-0717.txt` | amdgpu's ENTIRE HDMI-modeset MMIO write stream, ftrace nop, 11,582 entries, ~1.2 MB. KEEPER — capture sound, two readings of it were not |
| `amdgpu-hdmi-transmitter-phy-seq-0717.txt` | ⛔ **MISATTRIBUTED, RETRACTED.** HUBPREQ0/3 PAGE-FLIP traffic, not PHY bring-up. **NEVER REPLAY** |
| `acpi-s5-known-good-archaemenid-0719.txt` | `\_S5_` sleep-type values (SLP_TYPa=5, SLP_TYPb=0) from the real AMI DSDT, reached two independent ways. QEMU cannot validate it |

## 4.2 HDMI-audio burn ledger captures

| File | Claim |
|---|---|
| `hdmi-audio-burn3-iron-0716.txt` | 1.55.19 silent baseline; taps `7cebb6` / `9c4a3a`; LPIB `2adc→2e60` |
| `hdmi-audio-burn4-iron-0716.txt` | 1.55.19 repeat; taps `37c0ff` / `9c4a3a`; LPIB `3724→3aac` |
| `hdmi-audio-ramp-falsified-iron-0716.txt` | ⛔ AFMT RAMP FALSIFIED — still silent AND the shutdown pop disappeared. Never re-propose |
| `hdmi-audio-avmute-release-pop-iron-0716.txt` | 1.55.20 — the FIRST shutdown release-pop observation (sink amp armed + driven); RAMP rows still all-zero here |
| `hdmi-audio-magnitude-exonerated-iron-0717.txt` | ⛔ MAGNITUDE EXONERATED — driven at −0.8 dBFS and still silent |
| `hdmi-audio-encoder-only-silent-iron-0719.txt` | ⛔ ATOM ENCODER HALF EXONERATED — display-safe, still silent, register file byte-identical to baseline |
| `hdmi-audio-symclk-sink-armed-iron-0719.txt` | 1.55.24 symclk re-prime; the "sink armed" claim it carries was later RETRACTED (§2.1). Baseline for the DTO discriminator; `DTO0_MODULE` reads `0x24d9b2` vs amdgpu's `0x24d998` |
| `hdmi-audio-symclk-ab-acr-nscale-iron-0719.txt` | ⛔ SYMCLK FALSIFIED by in-boot A/B — writes land, sound unchanged. ⭐ Also carries the ACR CTS `241502 → 483006 → 241502` proof that the audio clock is alive |
| `hdmi-acr-cts-burn-tap1-zeroed-iron-0720.txt` | ⭐ THE STRONGEST BYTE-IDENTITY FACT — last three diverging registers made byte-identical to the answer key, still silent |

## 4.3 ATOM / DMCUB / SDMA / CP-DMA

| File | Claim |
|---|---|
| `atom-oracle-writes-0718.txt` | The ATOM interpreter ORACLE — expected dry-run write sequences (#4 = 5 writes, #76 = 17 writes) |
| `atom-iron-dry-trace-0718.txt` | ⭐ agnos's sovereign ATOM interpreter proven BIT-CORRECT on iron with no amdgpu (enc 5r/5w/2d; xmit 21r/17w/5d, both rc=0) |
| `md2-phyid-derivation-0724.txt` | The VBIOS object-info derivation that produced the WRONG `phyid=0` (with its own `[TODO confirm on iron]`) |
| `dmcub-dormant-probe-iron-0718.txt` | ⛔ DMCUB dormant — GOP leaves it in soft-reset, no ring, no firmware. RETIRED the whole T-series |
| `sdma-ring-up-verified-iron-0721.txt` | SDMA0 GFX ring up FIRST TRY (PSP ucode + F32 un-halt + ring program all correct) |
| `sdma-no-fetch-final-state-iron-0721.txt` | The FINAL SDMA state before parking: `rptr 0 wptr 44 cap 0 cntl 0x40002`. An agnos SETUP gap, not a hardware limit |
| `cpdma-copy-fill-blit-verified-iron-0722.txt` | All three CP-DMA 2D primitives green in one log; the blit's untouched-padding assert proves real per-row stride addressing |

## 4.4 Shader bring-up (1.56.0–1.56.5, Jul 22)

| File | Claim |
|---|---|
| `gpu-shader-state-probe-ok-iron-0722.txt` | First compute-shader execution on gfx90c; state probe reports OK |
| `gpu-shader-state-probe-disagrees-iron-0722.txt` | Same probe DISAGREES — the SH registers are not readable, which IS the finding |
| `gpu-shader-state-probe-reread-disagrees-iron-0722.txt` | Deliberate re-read, same verdict — the readback limit is structural |
| `gpu-shader-blend-lane-mismatch-iron-0722.txt` | 64/64 lanes stored but MISMATCH at lane 1 — the first alpha-blend attempt, wrong |
| `gpu-shader-alpha-blend-bit-correct-iron-0722.txt` | ⭐ First bit-correct shader arithmetic on the CUs (64 px) |
| `gpu-shader-rect-blend-grid-iron-0722.txt` | Rect blend online, 256x64 grid, bit-correct and presented |
| `gpu-shader-blend-width-guard-iron-0722.txt` | 200 px blended, 56 px tail untouched — the store respects the rect bound |
| `gpu-shader-glyph-expand-gradient-iron-0722.txt` | 1bpp glyph expand bit-exact (558 px set) + gradient (row 0 exact, max dev 1) |
| `gpu-shader-coherence-s3-four-arm-iron-0722.txt` | ⭐ The four-arm GL2/scanout/CP-DMA coherence table. **CITED BY LINE (`:133-141`) — do not shift those lines** |
| `gpu-shader-coherence-s3-inv-off-stale-iron-0722.txt` | Same version, S3-D `INV=off` reads 4096 of 4096 STALE — the opposite. **Keep both; the pair IS the evidence** |
| `gpu-shader-packed-blend-vop3p-iron-0722.txt` | VOP3P packed blend bit-identical to float (64 px); 27 VALU/px vs 31 |
| `gpu-shader-batch-one-submission-iron-0722.txt` | Batched frame pixel-identical to op-by-op (6 ops, 1 submission); 107 us → 60 us |

## 4.5 D-lane / DCN underflow (1.56.5, Jul 22)

| File | Claim |
|---|---|
| `dcn-dlane-underflow-check-iron-0722.txt` | D-lane boot with the underflow check in place, no latch reported |
| `dcn-dlane-underflow-prelatched-iron-0722.txt` | `d1`/`d2` underflow ALREADY latched at entry ⇒ the check is degraded |
| `dcn-dlane-otg-lock-acked-iron-0722.txt` | `d1`/`d2` OTG lock acked 1, both still pre-latched — the read that ended the D-lane |

## 4.6 Modeset M-series (1.56.10–1.56.33)

| File | Claim |
|---|---|
| `dcn-modeset-display-lit-pixclk-measured-iron-0723.txt` | First clean modeset readout — `display LIT` + `pixclk MEASURED`, exit 95 |
| `dcn-modeset-m1-register-dump-81-iron-0724.txt` | M1 read-only pipe dump, 81 registers. ⛔ Decode with `m1-decode.py`, never by eye |
| `dcn-modeset-m4-m5-first-commit-vtotal-iron-0724.txt` | ⭐ M4/M5 — THE FIRST MODESET COMMITTED; refresh 59951→59152→59951 mHz, landing on prediction to the milliHz |
| `dcn-modeset-m6-recommit-envelope-iron-0724.txt` | M6 — OTG envelope 0→reprogram→1, stopped then resumed, rate restored. Instrument blind to a black screen |
| `dcn-modeset-m8-phyid-dump-101-iron-0724.txt` | M8 dump, 101 registers — the capture behind the phyid re-derivation; exactly ONE live DIG instance |
| `dcn-modeset-h5-regsnapshot-seed-0724.txt` | ⭐ The 87-register H5 seed for `atom-interp.py --regsnapshot`; running #76 under it OVERTURNED `phyid=0` |
| `dcn-modeset-m8d-transmitter-edge-iron-0724.txt` | M8d — enveloped ENCODER-ONLY edge survived (#76 skipped); 93-register dump |
| `dcn-modeset-m8e-transmitter-edge-iron-0724.txt` | ⭐ M8e — the REAL PHY power cycle at phyid 1; RDPCSTX1 lane enables round-tripped exactly; operator kept typing |
| `dcn-modeset-m9-audio-arm-iron-0724.txt` | M9 — two audio-arm arms in ONE boot, both exit 95, both silent. ⚠ Both streamed digital silence ⇒ NULL EXPERIMENT. Carries the only on-iron register-level ATOM #4 and #76 traces |
| `dcn-modeset-pixclk-m12-iron-0730.txt` | M12 pixel clock — measured `pixclk_100hz 2415014` then REFUSED to name a PLL (`#93 pixclk idx=0 reason=24`, `MDO_E_NOPLL -- and that is the PASS`). Also read ZERO at dword 320 because the group used the `rd` prefix, not `rda` |
| `dcn-modeset-pllblk-iron-0730.txt` | M12-pllblk narrow — 9 registers, 120 total |
| `dcn-modeset-pllblk-safe-iron-0730.txt` | M12-pllblk safe — 49 registers, 160 total, absolute-addressed. `rda 320=0 · 321=0 · 322=598875000 · 323=1 · 324=49152 · 325=0 · 326=598875000 · 327=0`. Verdict: `the DTO is off, so this pipe is PLL-driven and ATOM 12 is the right command`; `pll instance NOT derivable yet -- refusing to name one` |
| `dcn-modeset-pllblk-wide-iron-0730.txt` | M12-pllblk wide — 95 registers, 206 total. This is the run that poisoned the register aperture |

## 4.7 Wedge recovery, arena, edge coverage (1.56.16–1.56.17, Jul 25)

| File | Claim |
|---|---|
| `gpu-wedge-recovery-arm-console-survival-iron-0725.txt` | ⛔ Recovery is WORSE THAN THE HANG — R-4 must be the default. ⭐ ARM D: the console survives a wedged GPU |
| `gpu-arena-audit-read-only-pass-iron-0725.txt` | ARENA AUDIT PASS, region provably unclaimed. ⚠ This arm's "READ-ONLY" label was FALSE; renamed `--slot-audit` |
| `gpu-edge-coverage-20-of-20-exact-iron-0725.txt` | ⭐ 20 of 20 byte-identical to `refraster.cyr`, every control fired — the oracle every later rung regresses against |
| `gpu-rt-arena-audit-rung6-closed-iron-0728.txt` | ⭐ RUNG 6 CLOSED — region ends at `0x1030000000` = exactly the `top=` the boot path reports from an INDEPENDENT source |

## 4.8 Coverage benchmark (1.56.18–1.56.19, Jul 26)

| File | Claim |
|---|---|
| `gpu-coverage-bench-cpu-gpu-crossover-iron-0726.txt` | ⭐ The kill gate — MEASURED crossover 1751 covered px for BOTH modes against a pre-registered ~12000/~50000. Exit 142 |
| `gpu-coverage-bench-edge-cap-sweep-iron-0726.txt` | Edge-cap sweep ne 4..256 — us/edge FLAT at 9.50→9.75 ⇒ cost linear in E. ⚠ Above `EDGE_CAP` 64 is extrapolated, not measured |

## 4.9 Triangle rung 12 — the ten-burn bisect (1.56.19–1.56.21, Jul 26–27)

| File | Claim |
|---|---|
| `gpu-tri-corpus-digest-15-cases-iron-0726.txt` | Baseline N16 corpus digest `0x8aed72de` over 15 cases, exit 95 |
| `gpu-tri-rung12-overlap-3186px-differ-iron-0726.txt` | First contact — 6 overlapping triangles from ONE vertex slot ⇒ 3186 px differ, worst delta 249 |
| `gpu-tri-rung12-overlap-3188px-differ-rerun-iron-0726.txt` | Re-run under a moved corpus — 3188 px, worst delta 237. Keep alongside the above; the pair shows the defect is stable while the corpus moved |
| `gpu-tri-corpus-digest-3433f179-iron-0726.txt` | The corpus re-baseline (`0x3433f179`), with the log's own warning that a wrong coverage feed makes the reference lie |
| `gpu-tri-rung12-prefix-bisect-n2-iron-0727.txt` | ⭐ FIRST DIVERGENCE AT n=2 ⇒ triangle 1 breaks the batch |
| `gpu-tri-corpus-n16-digest-3b53f44d-iron-0727.txt` | Corpus re-proof (`0x3b53f44d`, exit 95) alongside the bisect |
| `gpu-tri-rung12-each-triangle-exact-alone-iron-0727.txt` | ⭐ EVERY triangle EXACT alone ⇒ the defect is in the COMPOSITION |
| `gpu-tri-rung12-p2-triangle0-lost-iron-0727.txt` | P2 — a second triangle covering nothing still costs 1711 px ⇒ triangle 0 is LOST to a dispatch that draws NOTHING |
| `gpu-tri-rung12-p3-coverage-innocent-iron-0727.txt` | P3 — still exact after a bare op `0x08` ⇒ the coverage pass is INNOCENT |
| `gpu-tri-rung12-closed-0px-differ-iron-0727.txt` | ⭐ RUNG 12 CLOSED — digest `0xfc6f8c42` == reference, 0 px differ, P2 now EXACT |

## 4.10 Texture rungs 13 / 14 / 15 (1.56.21–1.56.29, Jul 27–28)

| File | Claim |
|---|---|
| `gpu-tex-rung13-26px-differ-iron-0727.txt` | Rung 13 first contact — RGBA8 3/4 and IDX8 3/4 exact, 26 px differ, exit 85 |
| `gpu-tex-rung13-affine-exact-iron-0727.txt` | ⭐ Nearest-neighbour affine texturing via op `0x0B` — RGBA8 5/5 and IDX8 5/5 exact vs `texcore` |
| `gpu-tex-rung13-bench-slope-intercept-iron-0727.txt` | 54.4 us at 32x32, 160.2 us at 256x256 ⇒ ~52 us fixed + ~1639 ps/px |
| `gpu-tex-rung13-bench-budget-iron-0727.txt` | Same bench as a rung-14 budget: 540 dispatches/frame @35 fps, or 17 Mpx/frame fused |
| `gpu-tex-rung13-fullcov-saving-iron-0727.txt` | FULLCOV measured — 27.0 us at 32x32, a 52% saving (two of three dispatches removed) |
| `gpu-tex-rung13-wrap-clamp-defect-iron-0727.txt` | ⛔ WRAP 0/2, exit 87 — the negative index was CLAMPED rather than AND-ed |
| `gpu-tex-rung13-wrap-fixed-iron-0727.txt` | WRAP fix confirmed — 5/5 exact both formats, exit 95 |
| `gpu-tex-rung14-seam-instrument-bug-iron-0727.txt` | ⛔ Exit 89 — the two-op SEAM case could not run; it is the only case exercising op `0x0C` with the batch OPEN across two dispatches, i.e. the shape a DOOM frame has |
| `gpu-tex-rung14-op0c-closed-iron-0727.txt` | ⭐ RUNG 14 CLOSED — op `0x0C` byte-identical to 32 individual `0x0B` dispatches, and again with a SECOND `0x0C` in the same array |
| `gpu-tex-rung15-bilinear-first-burn-iron-0728.txt` | ⛔ A GREEN RESULT THAT CONCEALED A DEFECT — 5/5 EXACT but frame 0 reported `vs NEAREST: 35 px differ`. Taps were `floor(u)`, must be `floor(u-0.5)` |
| `gpu-tex-rung15-bilinear-validated-iron-0728.txt` | ⭐ RUNG 15 CLOSED — 5/5 EXACT with frame 0 `vs NEAREST: 0`. Byte-identity is structurally blind to a SHARED convention error |

## 4.11 Dispatch-cost profiling, depth, perspective, mine-cart (1.56.28–1.56.32)

| File | Claim |
|---|---|
| `gpu-prof-fixed-term-per-primitive-iron-0728.txt` | ⭐ VERDICT — the fixed term is PER-PRIMITIVE, not per-dispatch. CPU(hi)/CPU(lo) = 6.9x. "A 640-column frame carries this cost and NO transpose removes it" |
| `gpu-depth-clear-cost-no-scale-iron-0728.txt` | ⛔ Exit 94, three of four predictions falsified — 32 MB cost less than 2x the time of 1.92 MB ⇒ the worker was a no-op |
| `gpu-depth-clear-op0d-validated-iron-0729.txt` | ⭐ op `0x0D` DEPTH_CLEAR live — bytes ratio 17x vs time ratio 6.5x, "the fill is doing real work". The timing oracle caught TWO defects on a target ring 3 cannot read back |
| `gpu-depth-rung17-1024px-differ-iron-0729.txt` | ⛔ Exit 91 — both orders agree at 0 px, but 1024 px differ from the CPU reference in colour AND z. A wave-uniform kernarg misread is deterministic |
| `gpu-depth-rung17-closed-iron-0729.txt` | ⭐ RUNG 17 CLOSED — the depth test runs on gfx90c deterministically with no atomics and no binning; TD-5 never needed |
| `gpu-persp-rung18-first-burn-aborted-iron-0729.txt` | Rung 18 first contact — the `--persp` arm printed its banner and returned exit 100 with no comparison |
| `gpu-persp-rung18-748px-differ-iron-0729.txt` | ⛔ Exit 86 — 748 of 1541 differ from perspective, 769 from affine: differs from BOTH, so the divide is not falling back to affine |
| `gpu-persp-rung18-0px-differ-exit87-iron-0729.txt` | 0 of 1541 from perspective and 731 from affine — the right numbers, but the `covered nothing` guard still fired |
| `gpu-persp-rung18-closed-iron-0730.txt` | ⭐ RUNG 18 CLOSED — byte-identical to the PERSPECTIVE reference on a corpus whose references differ at 731 covered px. `v_rcp_f32` REJECTED |
| `gpu-mine-cart-rung19-arena-race-iron-0730.txt` | ⭐/⛔ Burn 1 — `--check` byte-identical to the host, ride 900 frames 0 dropped, BUT the panel showed floor/ceiling missing and walls drawn twice ⇒ a kernel arena race |
| `gpu-mine-cart-rung19-closed-0px-differ-iron-0730.txt` | ⭐ RUNG 19 CLOSED — `DIFFER: 0 of 256000 px`. The consumer close landed on a byte compare, not a photograph |

## 4.12 Raw companions

| File | Claim |
|---|---|
| `dcn-audio-crc-model-discriminator-2026-07-15.txt` | Raw probe output behind the model-discriminator `.md` (baseline tone + mute/restore CRC results) |

## 4.13 L1 session directories (27)

Each holds `console.log`, `derived.json`, `journal.ndjson`, `writes.jsonl`, `writelists/`, `dumps/`, `env/`;
completed sessions add `commit.txt`, `key.sealed`, `reports.ndjson` (hash-chained per-window operator
reports). All 27 derive the identical topology `phy=1 dig=1 az=1 pipe=0 h_total=2720 v_total=1481`.

| Directory | Claim |
|---|---|
| `l1-20260724-1937/` | Early bring-up — gating, derivation, snapshot; no completed battery |
| `l1-20260724-1941/` | Early bring-up; no completed battery |
| `l1-20260724-1942/` | Early bring-up; no completed battery |
| `l1-20260724-1950/` | Early bring-up; no completed battery |
| `l1-20260724-1956/` | Early bring-up; no completed battery |
| `l1-20260724-1957/` | Early bring-up; no completed battery |
| `l1-20260724-2000/` | Early bring-up; no completed battery |
| `l1-20260724-2001/` | Early bring-up; no completed battery |
| `l1-20260724-2033/` | Bring-up continued; no completed battery |
| `l1-20260724-2038/` | Bring-up continued; no completed battery |
| `l1-20260724-2039/` | Reported `nothing` for window 1 (arm N0) |
| `l1-20260724-2047/` | Operator-aborted after 1 window |
| `l1-20260724-2050/` | Operator-aborted after 1 window |
| `l1-20260724-2052/` | Bring-up / aborted |
| `l1-20260724-2055/` | Bring-up / aborted |
| `l1-20260724-2102/` | Reported `nothing` for 7 windows, then ABORTED as CONTAMINATED (`1 out-of-whitelist mismatches — session CONTAMINATED from here`) |
| `l1-20260724-2108/` | **The completed 12-window blinded battery — all 12 reported `0-----` / `nothing` across arms P, Q, D, N0, N1.** `commit.txt` names `n_windows=12 edge=HDMIMODE` |
| `l1-bisect-20260724-201121/` | Write-by-write bisect narrowing the wedging writes |
| `l1-bisect-20260724-201654/` | Bisect continued |
| `l1-bisect-20260724-202810/` | Bisect continued |
| `l1-bisect-20260724-203328/` | Bisect continued |
| `l1-bisect-20260724-204721/` | Bisect continued |
| `l1-bisect-20260724-210241/` | Bisect continued |
| `l1-bisect-20260724-210837/` | Bisect continued |
| `l1-bisect-20260724-211402/` | Bisect continued |
| `l1-bisect-20260724-211605/` | Bisect continued; the N0:4 read-only prefix produced `dcn-audio-gop-dvi-full-0724.txt`, and N0:5 is the arm that wedged on `OTG_MASTER_EN → 0` |
| `l1-bisect-20260724-211713/` | ⛔ **THE VERDICT SESSION — arm D (the positive control) SILENT with all four validity conditions verified ⇒ VOID** |
