# DCN 2.1 audio register **offset** audit — agnos `gpu_regs.cyr` vs canonical AMD headers (2026-07-20)

**Verdict: CLEAN. 105/105 register offsets correct, 0 mismatches, BASE_IDX correct throughout.**
The A4 HDMI-audio silence is **not** a mislabeled register. The offset-correctness axis is closed.

## Why this audit exists (a different axis than the A4 arc exhausted)

The P4 display bug's root cause was a **wrong DCN register offset**: agnos labeled `0x607`
`DCSURF_SURFACE_PITCH`, but `0x607` is actually `DCSURF_SURFACE_EARLIEST_INUSE_C` (real pitch = `0x603`).
Those HUBP offsets were *"derived, not hardware-verified"* — only `0x60A` had a hardware anchor.
See [`../../../../.claude/.../reference_agnos_dcn_hubp_reg_offsets_derived.md`] and the iron-log P4 tracker.

The open question this audit answers: **could the parked A4 audio silence be the same class of bug —
a register in the audio block at a WRONG offset?**

The A4 arc's "byte-identical to amdgpu-playing" diff **could not have caught this.** Confirmed by
inspection of `agnosticos/scripts/dump-dcn-audio.py` (lines 138/145/212, …): the dump script
**hardcodes the same offsets as agnos's `gpu_regs.cyr`** (e.g. `DIG_FE_CNTL 0x2068`, `HDMI_AUDIO_PACKET_CONTROL
0x2073`, `AFMT_STATUS 0x20A9`) and reads them on **both** the agnos-silent and amdgpu-playing sides. A
mislabeled offset would read the *same wrong register* on both sides → byte-match → invisible. The
value-class diff inherited agnos's labels; it never validated them. **This audit is the first
independent offset-correctness check.**

## Method (reproducible, no derivation — direct diff against ground truth)

1. Fetched the canonical headers **raw via `curl`** (NOT WebFetch — its summarizer garbles hex, the
   documented ATOM lesson), from Linux **v6.6** — the exact version agnos's own provenance comments cite
   ("confirmed against Linux v6.6 `dcn_2_1_0_offset.h`"):
   - `dcn_2_1_0_offset.h` — `raw.githubusercontent.com/torvalds/linux/v6.6/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h` (sha256 `068e063f6801ccab…`)
   - `dce_11_0_d.h` — `raw.githubusercontent.com/torvalds/linux/v6.6/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h` (sha256 `2481a7c7a22be120…`)
2. Extracted **every** `var GPU_R_*`/`var GPU_AZ_IX_*` register-address definition from the audio block
   of `agnos/kernel/core/gpu_regs.cyr` (lines ~155–640).
3. Mapped each agnos name to its canonical header symbol (`mmDIG0_*`, `mmDCCG_*`, `mmDP_DTO0_*`,
   `mmOTG0_*`, `mmAZF0ENDPOINT0_*`, `mmDMCUB_*`, and the indirect `ixAZALIA_F0_*` codec ordinals) and
   diffed the offset. Also verified each `_BASE_IDX` matches the segment agnos adds
   (`GPU_BASE_DCN_2 = 0x34C0` = BASE_IDX 2; `GPU_BASE_DCN_1 = 0xC0` = BASE_IDX 1).
   To reproduce: `grep '^#define mm…' <header>` for the ground-truth offset of each symbol above and
   compare to the `var …` value in `gpu_regs.cyr`. The full row-by-row result is the appendix below.

## Result

**Every block matches the header exactly:**

| Block | Base (BASE_IDX) | Regs | Result |
|-------|-----------------|------|--------|
| DIG / AFMT / HDMI / ACR (incl. every transmission-gating reg the hypothesis named: `DIG_FE_CNTL 0x2068`, `DIG_BE_CNTL 0x20af`, `DIG_BE_EN_CNTL 0x20b0`, `AFMT_STATUS 0x20a9`, `HDMI_AUDIO_PACKET_CONTROL 0x2073`, `HDMI_ACR_PACKET_CONTROL 0x2074`, `HDMI_ACR_48/44/32_0/1`) | `0x34C0` (2) | ~55 | **all OK** |
| DCCG audio DTO (`DTO_SOURCE 0xab`, `DTO0_PHASE/MODULE 0xac/0xad`, `DTO1_* 0xae/0xaf`) — the current #1 payload suspect (read clock) | `0xC0` (1) | 5 | **all OK** |
| DCCG pixel-rate / DP_DTO (`PIXEL_RATE_CNTL 0x80`, `DP_DTO0_PHASE/MODULO 0x81/0x82`) | `0xC0` (1) | 3 | **all OK** |
| Azalia endpoint window + F0 codec ordinals (`ENDPOINT_INDEX/DATA 0x386/0x387`; `HOT_PLUG_CONTROL 0x54`, `CHANNEL_SPEAKER 0x25`, `MULTICHANNEL_ENABLE 0x36`, `SINK_INFO0-8 0x3a-0x42`, …) | `0x34C0` (2) | ~35 | **all OK** |
| DMCUB inbox (`CNTL 0x32a0`, `INBOX1_WPTR 0x3280`, `SCRATCH0 0x328d`, …) | `0x34C0` (2) | 8 | **all OK** |
| DP_VID_STREAM_CNTL `0x210c` (`mmDP0_*`); OTG timing (`H_TOTAL 0x1b2a`, `V_TOTAL 0x1b2f`, …) | `0x34C0` (2) | 5 | **all OK** |

**Totals: 105 offsets checked, 105 match, 0 mismatch.** Full row-by-row table in the appendix.

### Two near-misses that were NOT bugs (worth recording so they aren't re-flagged)

- **`AUDIO_ENABLE_STATUS = 0x6B`** — correct. It's `ixAZALIA_F0_AUDIO_ENABLE_STATUS` (a function-level
  `F0_AUDIO_*` register), **not** an `F0_CODEC_*` register; a naïve grep for the `_CODEC_` infix misses
  it. Read-only diagnostic dump, not a gate.
- **SINK_INFO 0-vs-1 base** — no off-by-one. `GPU_AZ_IX_SINK_INFO0 = 0x3A` is defined (gpu_regs.cyr:603)
  and the write site (gpu.cyr:3270) pairs `SINK_INFO0_VAL` (manufacturer/product id) with `0x3a`,
  matching the header's 0-based `ixAZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO0 = 0x3a`.

## Why the audio block is clean where the HUBP block was not

Different provenance rigor, and it shows. The HUBP DCSURF offsets were *derived* by counting relative
to one anchor (`0x60A`) and the count was wrong. The DIG/AFMT/HDMI/DCCG/AZ audio offsets were each
*looked up by name* against `dcn_2_1_0_offset.h` + umr's `green_sardine.asic` — and every lookup is
right. The agnos comments even flag the exact traps that would have caused a mis-derivation and get
them correct (e.g. `AFMT_60958_2` "NOT adjacent to 0/1 — sits at 0x20a7"; the F0-vs-F2 codec index-space
trap; `AFMT_VBI_PACKET_CONTROL 0x20ab` ≠ `HDMI_VBI_PACKET_CONTROL 0x2075`).

## Independent hardware corroboration (a second axis, agrees)

Several audio-block offsets have iron reads that only make sense if the offset is right — a
hardware anchor set stronger than the HUBP block's single `0x60A`:

- `DP_DTO_MODULO` (`0x82`, base `0xC0`) read **598,875,000** = DPREFCLK → anchors the DCCG base + offset.
- `DIG_FE_CNTL` (`0x2068`) read `0x01000000`; `AFMT_STATUS` (`0x20a9`) read `0x40000010` — both
  byte-match amdgpu-playing → anchors the DIG base + offsets.
- `HDMI_ACR_STATUS_0` CTS counter counted `241502 → 483006 → 241502` (2× with N) → anchors the ACR block.
- AZ endpoint INDEX write/readback stuck (`rcd=0x185600f0`, non-zero endpoint reg) → anchors the AZ window.

## Conclusion

The "invisible mislabeled audio register" hypothesis is **falsified**. There is no `0x607`-class bug in
the DCN audio register block. This is a clean **negative** result: it removes the offset axis from A4's
open question and reinforces the arc's own conclusion — the silence is the missing real HDMI modeset /
sequencing, not a register (value **or** offset). No `gpu_regs.cyr` change is warranted.

## Appendix — full reconciliation (agnos offset = header offset, all OK)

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
