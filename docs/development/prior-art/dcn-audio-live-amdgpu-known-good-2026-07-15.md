---
name: DCN 2.1 display-audio live amdgpu register dump (known-good)
description: The complete BAR5 register state amdgpu leaves while HDMI audio is AUDIBLY playing on archaemenid — the answer key the arc lacked for 14 burns
type: prior-art
---

# DCN 2.1 Display-Audio — Live amdgpu Known-Good (BAR5)

Captured 2026-07-15 on archaemenid (AMD Cezanne, GPU 1002:1638 @ 04:00.0), **while a tone was
audibly playing** to the Acer XB323U over HDMI (operator-confirmed by ear). Read-only BAR5 mmap
plus the Azalia index/data window (`--az`).

This is the artifact fourteen burns were missing. Every prior "known-good" was ~13 registers
**quoted from a changelog**; every adversarial refutation on this arc ended in *"no known-good value
exists, so the read is uninterpretable"*. It is now 36 DIG registers x 5 encoders + 34 Azalia
ordinals x 8 endpoints.

Companion (the half BAR5 cannot see): `dcn-audio-codec-side-known-good-2026-07-15.md`.

```
# DCN 2.1 display-audio register dump (Renoir/Cezanne, umr asic name: green_sardine)
# dev=0000:04:00.0 bar5_size=0x80000 time=2026-07-15T09:27:02
# SEG1(BASE_IDX 1)=0xc0  SEG2(BASE_IDX 2)=0x34c0  byte=(SEG+off)*4
# az_indexed=YES (INDEX written)

== DCCG audio DTO (BASE_IDX 1) ==
  DCCG_AUDIO_DTO_SOURCE                          0x0005ac  0x00000000
      DCCG_AUDIO_DTO0_SOURCE_SEL                  [2:0] = 0x0
      DCCG_AUDIO_DTO_SEL                          [5:4] = 0x0
      DCCG_AUDIO_DTO2_SOURCE_SEL                [13:12] = 0x0
      DCCG_AUDIO_DTO2_CLOCK_EN                     [16] = 0x0
      DCCG_AUDIO_DTO2_USE_512FBR_DTO               [20] = 0x0
      DCCG_AUDIO_DTO0_USE_512FBR_DTO               [24] = 0x0
      DCCG_AUDIO_DTO1_USE_512FBR_DTO               [28] = 0x0
  DCCG_AUDIO_DTO0_PHASE                          0x0005b0  0x0003a980
  DCCG_AUDIO_DTO0_MODULE                         0x0005b4  0x0024d998
  DCCG_AUDIO_DTO1_PHASE                          0x0005b8  0x00000000
  DCCG_AUDIO_DTO1_MODULE                         0x0005bc  0x00000001

== OTG pixel rate / DP DTO (BASE_IDX 1) ==
  OTG0_PIXEL_RATE_CNTL                           0x000500  0x00000000
      PIXEL_RATE_SOURCE                           [1:0] = 0x0
      DP_DTO_ENABLE                                 [4] = 0x0
      DP_DTO_DS_DISABLE                             [5] = 0x0
      ADD_PIXEL                                     [8] = 0x0
      DROP_PIXEL                                    [9] = 0x0
      DISPOUT_HALF_RATE_EN                         [11] = 0x0
      DIO_FIFO_ERROR                            [15:14] = 0x0
      DIO_ERROR_COUNT                           [27:16] = 0x0
  DP_DTO0_PHASE                                  0x000504  0x0e64ff60
  DP_DTO0_MODULO                                 0x000508  0x23b21b78
  OTG0_PHYPLL_PIXEL_RATE_CNTL                    0x00050c  0x00000001
      PIXEL_RATE_SOURCE                           [1:0] = 0x1
      DP_DTO_ENABLE                                 [4] = 0x0
      DP_DTO_DS_DISABLE                             [5] = 0x0
      ADD_PIXEL                                     [8] = 0x0
      DROP_PIXEL                                    [9] = 0x0
      DISPOUT_HALF_RATE_EN                         [11] = 0x0
      DIO_FIFO_ERROR                            [15:14] = 0x0
      DIO_ERROR_COUNT                           [27:16] = 0x0
  OTG1_PIXEL_RATE_CNTL                           0x000510  0x0000c000
      PIXEL_RATE_SOURCE                           [1:0] = 0x0
      DP_DTO_ENABLE                                 [4] = 0x0
      DP_DTO_DS_DISABLE                             [5] = 0x0
      ADD_PIXEL                                     [8] = 0x0
      DROP_PIXEL                                    [9] = 0x0
      DISPOUT_HALF_RATE_EN                         [11] = 0x0
      DIO_FIFO_ERROR                            [15:14] = 0x3
      DIO_ERROR_COUNT                           [27:16] = 0x0
  DP_DTO1_PHASE                                  0x000514  0x00000000
  DP_DTO1_MODULO                                 0x000518  0x23b21b78
  OTG1_PHYPLL_PIXEL_RATE_CNTL                    0x00051c  0x00000000
      PIXEL_RATE_SOURCE                           [1:0] = 0x0
      DP_DTO_ENABLE                                 [4] = 0x0
      DP_DTO_DS_DISABLE                             [5] = 0x0
      ADD_PIXEL                                     [8] = 0x0
      DROP_PIXEL                                    [9] = 0x0
      DISPOUT_HALF_RATE_EN                         [11] = 0x0
      DIO_FIFO_ERROR                            [15:14] = 0x0
      DIO_ERROR_COUNT                           [27:16] = 0x0
  OTG2_PIXEL_RATE_CNTL                           0x000520  0x0000c000
      PIXEL_RATE_SOURCE                           [1:0] = 0x0
      DP_DTO_ENABLE                                 [4] = 0x0
      DP_DTO_DS_DISABLE                             [5] = 0x0
      ADD_PIXEL                                     [8] = 0x0
      DROP_PIXEL                                    [9] = 0x0
      DISPOUT_HALF_RATE_EN                         [11] = 0x0
      DIO_FIFO_ERROR                            [15:14] = 0x3
      DIO_ERROR_COUNT                           [27:16] = 0x0
  DP_DTO2_PHASE                                  0x000524  0x00000000
  DP_DTO2_MODULO                                 0x000528  0x23b21b78
  OTG2_PHYPLL_PIXEL_RATE_CNTL                    0x00052c  0x00000000
      PIXEL_RATE_SOURCE                           [1:0] = 0x0
      DP_DTO_ENABLE                                 [4] = 0x0
      DP_DTO_DS_DISABLE                             [5] = 0x0
      ADD_PIXEL                                     [8] = 0x0
      DROP_PIXEL                                    [9] = 0x0
      DISPOUT_HALF_RATE_EN                         [11] = 0x0
      DIO_FIFO_ERROR                            [15:14] = 0x0
      DIO_ERROR_COUNT                           [27:16] = 0x0
  OTG3_PIXEL_RATE_CNTL                           0x000530  0x0000c000
      PIXEL_RATE_SOURCE                           [1:0] = 0x0
      DP_DTO_ENABLE                                 [4] = 0x0
      DP_DTO_DS_DISABLE                             [5] = 0x0
      ADD_PIXEL                                     [8] = 0x0
      DROP_PIXEL                                    [9] = 0x0
      DISPOUT_HALF_RATE_EN                         [11] = 0x0
      DIO_FIFO_ERROR                            [15:14] = 0x3
      DIO_ERROR_COUNT                           [27:16] = 0x0
  DP_DTO3_PHASE                                  0x000534  0x00000000
  DP_DTO3_MODULO                                 0x000538  0x23b21b78
  OTG3_PHYPLL_PIXEL_RATE_CNTL                    0x00053c  0x00000000
      PIXEL_RATE_SOURCE                           [1:0] = 0x0
      DP_DTO_ENABLE                                 [4] = 0x0
      DP_DTO_DS_DISABLE                             [5] = 0x0
      ADD_PIXEL                                     [8] = 0x0
      DROP_PIXEL                                    [9] = 0x0
      DISPOUT_HALF_RATE_EN                         [11] = 0x0
      DIO_FIFO_ERROR                            [15:14] = 0x0
      DIO_ERROR_COUNT                           [27:16] = 0x0

== DIG0 encoder (BASE_IDX 2) ==
  DIG0_DIG_FE_CNTL                               0x0154a0  0x00000000
      DIG_SOURCE_SELECT                           [2:0] = 0x0
      DIG_STEREOSYNC_SELECT                       [6:4] = 0x0
      DIG_STEREOSYNC_GATE_EN                        [8] = 0x0
      DIG_START                                    [10] = 0x0
      DIG_DIGITAL_BYPASS_SELECT                 [14:12] = 0x0
      DIG_INPUT_PIXEL_SELECT                    [17:16] = 0x0
      DOLBY_VISION_EN                              [18] = 0x0
      DIG_SYMCLK_FE_ON                             [24] = 0x0
      TMDS_PIXEL_ENCODING                          [28] = 0x0
      TMDS_COLOR_FORMAT                         [31:30] = 0x0
  DIG0_HDMI_CONTROL                              0x0154c4  0x00010011
      HDMI_KEEPOUT_MODE                             [0] = 0x1
      HDMI_DATA_SCRAMBLE_EN                         [1] = 0x0
      HDMI_CLOCK_CHANNEL_RATE                       [2] = 0x0
      HDMI_NO_EXTRA_NULL_PACKET_FILLED              [3] = 0x0
      HDMI_PACKET_GEN_VERSION                       [4] = 0x1
      HDMI_ERROR_ACK                                [8] = 0x0
      HDMI_ERROR_MASK                               [9] = 0x0
      HDMI_UNSCRAMBLED_CONTROL_LINE_NUM         [21:16] = 0x1
      HDMI_DEEP_COLOR_ENABLE                       [24] = 0x0
      HDMI_DEEP_COLOR_DEPTH                     [29:28] = 0x0
  DIG0_HDMI_STATUS                               0x0154c8  0x00000000
      HDMI_ACTIVE_AVMUTE                            [0] = 0x0
      HDMI_AUDIO_PACKET_ERROR                      [16] = 0x0
      HDMI_VBI_PACKET_ERROR                        [20] = 0x0
      HDMI_ERROR_INT                               [27] = 0x0
  DIG0_HDMI_AUDIO_PACKET_CONTROL                 0x0154cc  0x00000010
      HDMI_AUDIO_DELAY_EN                         [5:4] = 0x1
      HDMI_AUDIO_SEND_MAX_PACKETS                   [8] = 0x0
      HDMI_AUDIO_PACKETS_PER_LINE               [20:16] = 0x0
  DIG0_HDMI_ACR_PACKET_CONTROL                   0x0154d0  0x00010000
      HDMI_ACR_SEND                                 [0] = 0x0
      HDMI_ACR_CONT                                 [1] = 0x0
      HDMI_ACR_SELECT                             [5:4] = 0x0
      HDMI_ACR_SOURCE                               [8] = 0x0
      HDMI_ACR_AUTO_SEND                           [12] = 0x0
      HDMI_ACR_N_MULTIPLE                       [18:16] = 0x1
      HDMI_ACR_AUDIO_PRIORITY                      [31] = 0x0
  DIG0_HDMI_VBI_PACKET_CONTROL                   0x0154d4  0x00000000
  DIG0_HDMI_INFOFRAME_CONTROL0                   0x0154d8  0x00000000
      HDMI_AUDIO_INFO_SEND                          [4] = 0x0
      HDMI_AUDIO_INFO_CONT                          [5] = 0x0
      HDMI_MPEG_INFO_SEND                           [8] = 0x0
      HDMI_MPEG_INFO_CONT                           [9] = 0x0
  DIG0_HDMI_INFOFRAME_CONTROL1                   0x0154dc  0x00000000
  DIG0_HDMI_GENERIC_PACKET_CONTROL0              0x0154e0  0x00000000
      HDMI_GENERIC0_SEND                            [0] = 0x0
      HDMI_GENERIC0_CONT                            [1] = 0x0
      HDMI_GENERIC0_LINE_REFERENCE                  [2] = 0x0
      HDMI_GENERIC1_SEND                            [4] = 0x0
      HDMI_GENERIC1_CONT                            [5] = 0x0
      HDMI_GENERIC2_SEND                            [8] = 0x0
      HDMI_GENERIC2_CONT                            [9] = 0x0
      HDMI_GENERIC3_SEND                           [12] = 0x0
      HDMI_GENERIC3_CONT                           [13] = 0x0
  DIG0_HDMI_GC                                   0x0154ec  0x00000004
  DIG0_AFMT_AUDIO_PACKET_CONTROL2                0x0154f0  0x00000000
      AFMT_AUDIO_LAYOUT_OVRD                        [0] = 0x0
      AFMT_AUDIO_LAYOUT_SELECT                      [1] = 0x0
      AFMT_AUDIO_CHANNEL_ENABLE                  [15:8] = 0x0
      AFMT_DP_AUDIO_STREAM_ID                   [23:16] = 0x0
      AFMT_HBR_ENABLE_OVRD                         [24] = 0x0
      AFMT_60958_OSF_OVRD                          [28] = 0x0
  DIG0_AFMT_GENERIC_HDR                          0x015530  0xa943ab50
  DIG0_AFMT_GENERIC_0                            0x015534  0xa943ab50
  DIG0_AFMT_GENERIC_1                            0x015538  0xa943ab50
  DIG0_AFMT_GENERIC_2                            0x01553c  0xa943ab50
  DIG0_AFMT_GENERIC_3                            0x015540  0xa943ab50
  DIG0_AFMT_GENERIC_4                            0x015544  0xa943ab50
  DIG0_AFMT_GENERIC_5                            0x015548  0xa943ab50
  DIG0_AFMT_GENERIC_6                            0x01554c  0xa943ab50
  DIG0_AFMT_GENERIC_7                            0x015550  0xa943ab50
  DIG0_HDMI_GENERIC_PACKET_CONTROL1              0x015554  0x00000000
  DIG0_AFMT_VBI_PACKET_CONTROL                   0x0155ac  0x00000000
      AFMT_GENERIC_LOCK_STATUS                      [0] = 0x0
      AFMT_GENERIC_CONFLICT                         [4] = 0x0
      AFMT_GENERIC_CONFLICT_CLR                    [17] = 0x0
      AFMT_GENERIC_INDEX                        [31:28] = 0x0
  DIG0_AFMT_VBI_PACKET_CONTROL1                  0x01569c  0x00000000
  DIG0_HDMI_DB_CONTROL                           0x015520  0x00000000
  DIG0_HDMI_ACR_STATUS_0                         0x015570  0x00000000
  DIG0_HDMI_ACR_STATUS_1                         0x015574  0x00000000
  DIG0_HDMI_ACR_32_0                             0x015558  0x00000000
  DIG0_HDMI_ACR_32_1                             0x01555c  0x00000000
  DIG0_HDMI_ACR_44_0                             0x015560  0x00000000
  DIG0_HDMI_ACR_44_1                             0x015564  0x00000000
  DIG0_HDMI_ACR_48_0                             0x015568  0x00000000
  DIG0_HDMI_ACR_48_1                             0x01556c  0x00000000
  DIG0_AFMT_AUDIO_INFO0                          0x015578  0x00000170
  DIG0_AFMT_AUDIO_INFO1                          0x01557c  0x00000000
  DIG0_AFMT_60958_0                              0x015580  0x00000000
  DIG0_AFMT_60958_1                              0x015584  0x00000000
  DIG0_AFMT_60958_2                              0x01559c  0x00000000
  DIG0_AFMT_AUDIO_CRC_CONTROL                    0x015588  0x00000000
      AFMT_AUDIO_CRC_EN                             [0] = 0x0
      AFMT_AUDIO_CRC_CONT                           [4] = 0x0
      AFMT_AUDIO_CRC_SOURCE                         [8] = 0x0
      AFMT_AUDIO_CRC_CH_SEL                     [15:12] = 0x0
      AFMT_AUDIO_CRC_COUNT                      [31:16] = 0x0
  DIG0_AFMT_AUDIO_CRC_RESULT                     0x0155a0  0x00000000
      AFMT_AUDIO_CRC_DONE                           [0] = 0x0
      AFMT_AUDIO_CRC                             [31:8] = 0x0
  DIG0_AFMT_STATUS                               0x0155a4  0x00000000
      AFMT_AUDIO_ENABLE                             [4] = 0x0
      AFMT_AZ_HBR_ENABLE                            [8] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW                     [24] = 0x0
      AFMT_AZ_AUDIO_ENABLE_CHG                     [30] = 0x0
  DIG0_AFMT_AUDIO_PACKET_CONTROL                 0x0155a8  0x04000800
      AFMT_AUDIO_SAMPLE_SEND                        [0] = 0x0
      AFMT_RESET_FIFO_WHEN_AUDIO_DIS               [11] = 0x1
      AFMT_AUDIO_TEST_EN                           [12] = 0x0
      AFMT_AUDIO_TEST_MODE                         [14] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW_ACK                 [23] = 0x0
      AFMT_AUDIO_CHANNEL_SWAP                      [24] = 0x0
      AFMT_60958_CS_UPDATE                         [26] = 0x1
      AFMT_AZ_AUDIO_ENABLE_CHG_ACK                 [30] = 0x0
      AFMT_BLANK_TEST_DATA_ON_ENC_ENB              [31] = 0x0
  DIG0_AFMT_INFOFRAME_CONTROL0                   0x0155b0  0x00000000
      AFMT_AUDIO_INFO_SOURCE                        [6] = 0x0
      AFMT_AUDIO_INFO_UPDATE                        [7] = 0x0
      AFMT_MPEG_INFO_UPDATE                        [10] = 0x0
  DIG0_AFMT_AUDIO_SRC_CONTROL                    0x0155b4  0x00000000
      AFMT_AUDIO_SRC_SELECT                       [2:0] = 0x0
  DIG0_DIG_BE_CNTL                               0x0155bc  0x00010000
      DIG_DUAL_LINK_ENABLE                          [0] = 0x0
      DIG_SWAP                                      [1] = 0x0
      DIG_RB_SWITCH_EN                              [2] = 0x0
      DIG_FE_SOURCE_SELECT                       [14:8] = 0x0
      DIG_MODE                                  [18:16] = 0x1  <- LVDS
      DIG_HPD_SELECT                            [30:28] = 0x0
  DIG0_DIG_BE_EN_CNTL                            0x0155c0  0x00000100
      DIG_ENABLE                                    [0] = 0x0
      DIG_SYMCLK_BE_ON                              [8] = 0x1
  DIG0_AFMT_CNTL                                 0x015698  0x00000000
      AFMT_AUDIO_CLOCK_EN                           [0] = 0x0
      AFMT_AUDIO_CLOCK_ON                           [8] = 0x0

== DIG1 encoder (BASE_IDX 2) ==
  DIG1_DIG_FE_CNTL                               0x0158a0  0x01000100
      DIG_SOURCE_SELECT                           [2:0] = 0x0
      DIG_STEREOSYNC_SELECT                       [6:4] = 0x0
      DIG_STEREOSYNC_GATE_EN                        [8] = 0x1
      DIG_START                                    [10] = 0x0
      DIG_DIGITAL_BYPASS_SELECT                 [14:12] = 0x0
      DIG_INPUT_PIXEL_SELECT                    [17:16] = 0x0
      DOLBY_VISION_EN                              [18] = 0x0
      DIG_SYMCLK_FE_ON                             [24] = 0x1
      TMDS_PIXEL_ENCODING                          [28] = 0x0
      TMDS_COLOR_FORMAT                         [31:30] = 0x0
  DIG1_HDMI_CONTROL                              0x0158c4  0x00010019
      HDMI_KEEPOUT_MODE                             [0] = 0x1
      HDMI_DATA_SCRAMBLE_EN                         [1] = 0x0
      HDMI_CLOCK_CHANNEL_RATE                       [2] = 0x0
      HDMI_NO_EXTRA_NULL_PACKET_FILLED              [3] = 0x1
      HDMI_PACKET_GEN_VERSION                       [4] = 0x1
      HDMI_ERROR_ACK                                [8] = 0x0
      HDMI_ERROR_MASK                               [9] = 0x0
      HDMI_UNSCRAMBLED_CONTROL_LINE_NUM         [21:16] = 0x1
      HDMI_DEEP_COLOR_ENABLE                       [24] = 0x0
      HDMI_DEEP_COLOR_DEPTH                     [29:28] = 0x0
  DIG1_HDMI_STATUS                               0x0158c8  0x00000000
      HDMI_ACTIVE_AVMUTE                            [0] = 0x0
      HDMI_AUDIO_PACKET_ERROR                      [16] = 0x0
      HDMI_VBI_PACKET_ERROR                        [20] = 0x0
      HDMI_ERROR_INT                               [27] = 0x0
  DIG1_HDMI_AUDIO_PACKET_CONTROL                 0x0158cc  0x00000010
      HDMI_AUDIO_DELAY_EN                         [5:4] = 0x1
      HDMI_AUDIO_SEND_MAX_PACKETS                   [8] = 0x0
      HDMI_AUDIO_PACKETS_PER_LINE               [20:16] = 0x0
  DIG1_HDMI_ACR_PACKET_CONTROL                   0x0158d0  0x00011000
      HDMI_ACR_SEND                                 [0] = 0x0
      HDMI_ACR_CONT                                 [1] = 0x0
      HDMI_ACR_SELECT                             [5:4] = 0x0
      HDMI_ACR_SOURCE                               [8] = 0x0
      HDMI_ACR_AUTO_SEND                           [12] = 0x1
      HDMI_ACR_N_MULTIPLE                       [18:16] = 0x1
      HDMI_ACR_AUDIO_PRIORITY                      [31] = 0x0
  DIG1_HDMI_VBI_PACKET_CONTROL                   0x0158d4  0x00000031
  DIG1_HDMI_INFOFRAME_CONTROL0                   0x0158d8  0x00000010
      HDMI_AUDIO_INFO_SEND                          [4] = 0x1
      HDMI_AUDIO_INFO_CONT                          [5] = 0x0
      HDMI_MPEG_INFO_SEND                           [8] = 0x0
      HDMI_MPEG_INFO_CONT                           [9] = 0x0
  DIG1_HDMI_INFOFRAME_CONTROL1                   0x0158dc  0x00000200
  DIG1_HDMI_GENERIC_PACKET_CONTROL0              0x0158e0  0x00000003
      HDMI_GENERIC0_SEND                            [0] = 0x1
      HDMI_GENERIC0_CONT                            [1] = 0x1
      HDMI_GENERIC0_LINE_REFERENCE                  [2] = 0x0
      HDMI_GENERIC1_SEND                            [4] = 0x0
      HDMI_GENERIC1_CONT                            [5] = 0x0
      HDMI_GENERIC2_SEND                            [8] = 0x0
      HDMI_GENERIC2_CONT                            [9] = 0x0
      HDMI_GENERIC3_SEND                           [12] = 0x0
      HDMI_GENERIC3_CONT                           [13] = 0x0
  DIG1_HDMI_GC                                   0x0158ec  0x00000004
  DIG1_AFMT_AUDIO_PACKET_CONTROL2                0x0158f0  0x00000300
      AFMT_AUDIO_LAYOUT_OVRD                        [0] = 0x0
      AFMT_AUDIO_LAYOUT_SELECT                      [1] = 0x0
      AFMT_AUDIO_CHANNEL_ENABLE                  [15:8] = 0x3
      AFMT_DP_AUDIO_STREAM_ID                   [23:16] = 0x0
      AFMT_HBR_ENABLE_OVRD                         [24] = 0x0
      AFMT_60958_OSF_OVRD                          [28] = 0x0
  DIG1_AFMT_GENERIC_HDR                          0x015930  0x000d0282
  DIG1_AFMT_GENERIC_0                            0x015934  0x80885e8f
  DIG1_AFMT_GENERIC_1                            0x015938  0x00000000
  DIG1_AFMT_GENERIC_2                            0x01593c  0x000005ca
  DIG1_AFMT_GENERIC_3                            0x015940  0x00000aa1
  DIG1_AFMT_GENERIC_4                            0x015944  0x00000000
  DIG1_AFMT_GENERIC_5                            0x015948  0x00000000
  DIG1_AFMT_GENERIC_6                            0x01594c  0x00000000
  DIG1_AFMT_GENERIC_7                            0x015950  0x00000000
  DIG1_HDMI_GENERIC_PACKET_CONTROL1              0x015954  0x00000002
  DIG1_AFMT_VBI_PACKET_CONTROL                   0x0159ac  0x00000000
      AFMT_GENERIC_LOCK_STATUS                      [0] = 0x0
      AFMT_GENERIC_CONFLICT                         [4] = 0x0
      AFMT_GENERIC_CONFLICT_CLR                    [17] = 0x0
      AFMT_GENERIC_INDEX                        [31:28] = 0x0
  DIG1_AFMT_VBI_PACKET_CONTROL1                  0x015a9c  0x00000000
  DIG1_HDMI_DB_CONTROL                           0x015920  0x00001000
  DIG1_HDMI_ACR_STATUS_0                         0x015970  0x3af5c000
  DIG1_HDMI_ACR_STATUS_1                         0x015974  0x00001800
  DIG1_HDMI_ACR_32_0                             0x015958  0x3af5c000
  DIG1_HDMI_ACR_32_1                             0x01595c  0x00001000
  DIG1_HDMI_ACR_44_0                             0x015960  0x3af5c000
  DIG1_HDMI_ACR_44_1                             0x015964  0x00001880
  DIG1_HDMI_ACR_48_0                             0x015968  0x3af5c000
  DIG1_HDMI_ACR_48_1                             0x01596c  0x00001800
  DIG1_AFMT_AUDIO_INFO0                          0x015978  0x00000170
  DIG1_AFMT_AUDIO_INFO1                          0x01597c  0x00000000
  DIG1_AFMT_60958_0                              0x015980  0x00100000
  DIG1_AFMT_60958_1                              0x015984  0x00200000
  DIG1_AFMT_60958_2                              0x01599c  0x00876543
  DIG1_AFMT_AUDIO_CRC_CONTROL                    0x015988  0x00000000
      AFMT_AUDIO_CRC_EN                             [0] = 0x0
      AFMT_AUDIO_CRC_CONT                           [4] = 0x0
      AFMT_AUDIO_CRC_SOURCE                         [8] = 0x0
      AFMT_AUDIO_CRC_CH_SEL                     [15:12] = 0x0
      AFMT_AUDIO_CRC_COUNT                      [31:16] = 0x0
  DIG1_AFMT_AUDIO_CRC_RESULT                     0x0159a0  0x00000000
      AFMT_AUDIO_CRC_DONE                           [0] = 0x0
      AFMT_AUDIO_CRC                             [31:8] = 0x0
  DIG1_AFMT_STATUS                               0x0159a4  0x40000010
      AFMT_AUDIO_ENABLE                             [4] = 0x1
      AFMT_AZ_HBR_ENABLE                            [8] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW                     [24] = 0x0
      AFMT_AZ_AUDIO_ENABLE_CHG                     [30] = 0x1
  DIG1_AFMT_AUDIO_PACKET_CONTROL                 0x0159a8  0x00000801
      AFMT_AUDIO_SAMPLE_SEND                        [0] = 0x1
      AFMT_RESET_FIFO_WHEN_AUDIO_DIS               [11] = 0x1
      AFMT_AUDIO_TEST_EN                           [12] = 0x0
      AFMT_AUDIO_TEST_MODE                         [14] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW_ACK                 [23] = 0x0
      AFMT_AUDIO_CHANNEL_SWAP                      [24] = 0x0
      AFMT_60958_CS_UPDATE                         [26] = 0x0
      AFMT_AZ_AUDIO_ENABLE_CHG_ACK                 [30] = 0x0
      AFMT_BLANK_TEST_DATA_ON_ENC_ENB              [31] = 0x0
  DIG1_AFMT_INFOFRAME_CONTROL0                   0x0159b0  0x00000000
      AFMT_AUDIO_INFO_SOURCE                        [6] = 0x0
      AFMT_AUDIO_INFO_UPDATE                        [7] = 0x0
      AFMT_MPEG_INFO_UPDATE                        [10] = 0x0
  DIG1_AFMT_AUDIO_SRC_CONTROL                    0x0159b4  0x00000001
      AFMT_AUDIO_SRC_SELECT                       [2:0] = 0x1
  DIG1_DIG_BE_CNTL                               0x0159bc  0x10030200
      DIG_DUAL_LINK_ENABLE                          [0] = 0x0
      DIG_SWAP                                      [1] = 0x0
      DIG_RB_SWITCH_EN                              [2] = 0x0
      DIG_FE_SOURCE_SELECT                       [14:8] = 0x2
      DIG_MODE                                  [18:16] = 0x3  <- TMDS-HDMI
      DIG_HPD_SELECT                            [30:28] = 0x1
  DIG1_DIG_BE_EN_CNTL                            0x0159c0  0x00000101
      DIG_ENABLE                                    [0] = 0x1
      DIG_SYMCLK_BE_ON                              [8] = 0x1
  DIG1_AFMT_CNTL                                 0x015a98  0x00000101
      AFMT_AUDIO_CLOCK_EN                           [0] = 0x1
      AFMT_AUDIO_CLOCK_ON                           [8] = 0x1

== DIG2 encoder (BASE_IDX 2) ==
  DIG2_DIG_FE_CNTL                               0x015ca0  0x00000000
      DIG_SOURCE_SELECT                           [2:0] = 0x0
      DIG_STEREOSYNC_SELECT                       [6:4] = 0x0
      DIG_STEREOSYNC_GATE_EN                        [8] = 0x0
      DIG_START                                    [10] = 0x0
      DIG_DIGITAL_BYPASS_SELECT                 [14:12] = 0x0
      DIG_INPUT_PIXEL_SELECT                    [17:16] = 0x0
      DOLBY_VISION_EN                              [18] = 0x0
      DIG_SYMCLK_FE_ON                             [24] = 0x0
      TMDS_PIXEL_ENCODING                          [28] = 0x0
      TMDS_COLOR_FORMAT                         [31:30] = 0x0
  DIG2_HDMI_CONTROL                              0x015cc4  0x00010011
      HDMI_KEEPOUT_MODE                             [0] = 0x1
      HDMI_DATA_SCRAMBLE_EN                         [1] = 0x0
      HDMI_CLOCK_CHANNEL_RATE                       [2] = 0x0
      HDMI_NO_EXTRA_NULL_PACKET_FILLED              [3] = 0x0
      HDMI_PACKET_GEN_VERSION                       [4] = 0x1
      HDMI_ERROR_ACK                                [8] = 0x0
      HDMI_ERROR_MASK                               [9] = 0x0
      HDMI_UNSCRAMBLED_CONTROL_LINE_NUM         [21:16] = 0x1
      HDMI_DEEP_COLOR_ENABLE                       [24] = 0x0
      HDMI_DEEP_COLOR_DEPTH                     [29:28] = 0x0
  DIG2_HDMI_STATUS                               0x015cc8  0x00000000
      HDMI_ACTIVE_AVMUTE                            [0] = 0x0
      HDMI_AUDIO_PACKET_ERROR                      [16] = 0x0
      HDMI_VBI_PACKET_ERROR                        [20] = 0x0
      HDMI_ERROR_INT                               [27] = 0x0
  DIG2_HDMI_AUDIO_PACKET_CONTROL                 0x015ccc  0x00000010
      HDMI_AUDIO_DELAY_EN                         [5:4] = 0x1
      HDMI_AUDIO_SEND_MAX_PACKETS                   [8] = 0x0
      HDMI_AUDIO_PACKETS_PER_LINE               [20:16] = 0x0
  DIG2_HDMI_ACR_PACKET_CONTROL                   0x015cd0  0x00010000
      HDMI_ACR_SEND                                 [0] = 0x0
      HDMI_ACR_CONT                                 [1] = 0x0
      HDMI_ACR_SELECT                             [5:4] = 0x0
      HDMI_ACR_SOURCE                               [8] = 0x0
      HDMI_ACR_AUTO_SEND                           [12] = 0x0
      HDMI_ACR_N_MULTIPLE                       [18:16] = 0x1
      HDMI_ACR_AUDIO_PRIORITY                      [31] = 0x0
  DIG2_HDMI_VBI_PACKET_CONTROL                   0x015cd4  0x00000000
  DIG2_HDMI_INFOFRAME_CONTROL0                   0x015cd8  0x00000000
      HDMI_AUDIO_INFO_SEND                          [4] = 0x0
      HDMI_AUDIO_INFO_CONT                          [5] = 0x0
      HDMI_MPEG_INFO_SEND                           [8] = 0x0
      HDMI_MPEG_INFO_CONT                           [9] = 0x0
  DIG2_HDMI_INFOFRAME_CONTROL1                   0x015cdc  0x00000000
  DIG2_HDMI_GENERIC_PACKET_CONTROL0              0x015ce0  0x00000000
      HDMI_GENERIC0_SEND                            [0] = 0x0
      HDMI_GENERIC0_CONT                            [1] = 0x0
      HDMI_GENERIC0_LINE_REFERENCE                  [2] = 0x0
      HDMI_GENERIC1_SEND                            [4] = 0x0
      HDMI_GENERIC1_CONT                            [5] = 0x0
      HDMI_GENERIC2_SEND                            [8] = 0x0
      HDMI_GENERIC2_CONT                            [9] = 0x0
      HDMI_GENERIC3_SEND                           [12] = 0x0
      HDMI_GENERIC3_CONT                           [13] = 0x0
  DIG2_HDMI_GC                                   0x015cec  0x00000004
  DIG2_AFMT_AUDIO_PACKET_CONTROL2                0x015cf0  0x00000000
      AFMT_AUDIO_LAYOUT_OVRD                        [0] = 0x0
      AFMT_AUDIO_LAYOUT_SELECT                      [1] = 0x0
      AFMT_AUDIO_CHANNEL_ENABLE                  [15:8] = 0x0
      AFMT_DP_AUDIO_STREAM_ID                   [23:16] = 0x0
      AFMT_HBR_ENABLE_OVRD                         [24] = 0x0
      AFMT_60958_OSF_OVRD                          [28] = 0x0
  DIG2_AFMT_GENERIC_HDR                          0x015d30  0xaaa0acf8
  DIG2_AFMT_GENERIC_0                            0x015d34  0xaaa0acf8
  DIG2_AFMT_GENERIC_1                            0x015d38  0xaaa0acf8
  DIG2_AFMT_GENERIC_2                            0x015d3c  0xaaa0acf8
  DIG2_AFMT_GENERIC_3                            0x015d40  0xaaa0acf8
  DIG2_AFMT_GENERIC_4                            0x015d44  0xaaa0acf8
  DIG2_AFMT_GENERIC_5                            0x015d48  0xaaa0acf8
  DIG2_AFMT_GENERIC_6                            0x015d4c  0xaaa0acf8
  DIG2_AFMT_GENERIC_7                            0x015d50  0xaaa0acf8
  DIG2_HDMI_GENERIC_PACKET_CONTROL1              0x015d54  0x00000000
  DIG2_AFMT_VBI_PACKET_CONTROL                   0x015dac  0x00000000
      AFMT_GENERIC_LOCK_STATUS                      [0] = 0x0
      AFMT_GENERIC_CONFLICT                         [4] = 0x0
      AFMT_GENERIC_CONFLICT_CLR                    [17] = 0x0
      AFMT_GENERIC_INDEX                        [31:28] = 0x0
  DIG2_AFMT_VBI_PACKET_CONTROL1                  0x015e9c  0x00000000
  DIG2_HDMI_DB_CONTROL                           0x015d20  0x00000000
  DIG2_HDMI_ACR_STATUS_0                         0x015d70  0x00000000
  DIG2_HDMI_ACR_STATUS_1                         0x015d74  0x00000000
  DIG2_HDMI_ACR_32_0                             0x015d58  0x00000000
  DIG2_HDMI_ACR_32_1                             0x015d5c  0x00000000
  DIG2_HDMI_ACR_44_0                             0x015d60  0x00000000
  DIG2_HDMI_ACR_44_1                             0x015d64  0x00000000
  DIG2_HDMI_ACR_48_0                             0x015d68  0x00000000
  DIG2_HDMI_ACR_48_1                             0x015d6c  0x00000000
  DIG2_AFMT_AUDIO_INFO0                          0x015d78  0x00000170
  DIG2_AFMT_AUDIO_INFO1                          0x015d7c  0x00000000
  DIG2_AFMT_60958_0                              0x015d80  0x00000000
  DIG2_AFMT_60958_1                              0x015d84  0x00000000
  DIG2_AFMT_60958_2                              0x015d9c  0x00000000
  DIG2_AFMT_AUDIO_CRC_CONTROL                    0x015d88  0x00000000
      AFMT_AUDIO_CRC_EN                             [0] = 0x0
      AFMT_AUDIO_CRC_CONT                           [4] = 0x0
      AFMT_AUDIO_CRC_SOURCE                         [8] = 0x0
      AFMT_AUDIO_CRC_CH_SEL                     [15:12] = 0x0
      AFMT_AUDIO_CRC_COUNT                      [31:16] = 0x0
  DIG2_AFMT_AUDIO_CRC_RESULT                     0x015da0  0x00000000
      AFMT_AUDIO_CRC_DONE                           [0] = 0x0
      AFMT_AUDIO_CRC                             [31:8] = 0x0
  DIG2_AFMT_STATUS                               0x015da4  0x00000000
      AFMT_AUDIO_ENABLE                             [4] = 0x0
      AFMT_AZ_HBR_ENABLE                            [8] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW                     [24] = 0x0
      AFMT_AZ_AUDIO_ENABLE_CHG                     [30] = 0x0
  DIG2_AFMT_AUDIO_PACKET_CONTROL                 0x015da8  0x04000800
      AFMT_AUDIO_SAMPLE_SEND                        [0] = 0x0
      AFMT_RESET_FIFO_WHEN_AUDIO_DIS               [11] = 0x1
      AFMT_AUDIO_TEST_EN                           [12] = 0x0
      AFMT_AUDIO_TEST_MODE                         [14] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW_ACK                 [23] = 0x0
      AFMT_AUDIO_CHANNEL_SWAP                      [24] = 0x0
      AFMT_60958_CS_UPDATE                         [26] = 0x1
      AFMT_AZ_AUDIO_ENABLE_CHG_ACK                 [30] = 0x0
      AFMT_BLANK_TEST_DATA_ON_ENC_ENB              [31] = 0x0
  DIG2_AFMT_INFOFRAME_CONTROL0                   0x015db0  0x00000000
      AFMT_AUDIO_INFO_SOURCE                        [6] = 0x0
      AFMT_AUDIO_INFO_UPDATE                        [7] = 0x0
      AFMT_MPEG_INFO_UPDATE                        [10] = 0x0
  DIG2_AFMT_AUDIO_SRC_CONTROL                    0x015db4  0x00000000
      AFMT_AUDIO_SRC_SELECT                       [2:0] = 0x0
  DIG2_DIG_BE_CNTL                               0x015dbc  0x00010000
      DIG_DUAL_LINK_ENABLE                          [0] = 0x0
      DIG_SWAP                                      [1] = 0x0
      DIG_RB_SWITCH_EN                              [2] = 0x0
      DIG_FE_SOURCE_SELECT                       [14:8] = 0x0
      DIG_MODE                                  [18:16] = 0x1  <- LVDS
      DIG_HPD_SELECT                            [30:28] = 0x0
  DIG2_DIG_BE_EN_CNTL                            0x015dc0  0x00000100
      DIG_ENABLE                                    [0] = 0x0
      DIG_SYMCLK_BE_ON                              [8] = 0x1
  DIG2_AFMT_CNTL                                 0x015e98  0x00000000
      AFMT_AUDIO_CLOCK_EN                           [0] = 0x0
      AFMT_AUDIO_CLOCK_ON                           [8] = 0x0

== DIG3 encoder (BASE_IDX 2) ==
  DIG3_DIG_FE_CNTL                               0x0160a0  0x00000000
      DIG_SOURCE_SELECT                           [2:0] = 0x0
      DIG_STEREOSYNC_SELECT                       [6:4] = 0x0
      DIG_STEREOSYNC_GATE_EN                        [8] = 0x0
      DIG_START                                    [10] = 0x0
      DIG_DIGITAL_BYPASS_SELECT                 [14:12] = 0x0
      DIG_INPUT_PIXEL_SELECT                    [17:16] = 0x0
      DOLBY_VISION_EN                              [18] = 0x0
      DIG_SYMCLK_FE_ON                             [24] = 0x0
      TMDS_PIXEL_ENCODING                          [28] = 0x0
      TMDS_COLOR_FORMAT                         [31:30] = 0x0
  DIG3_HDMI_CONTROL                              0x0160c4  0x00010011
      HDMI_KEEPOUT_MODE                             [0] = 0x1
      HDMI_DATA_SCRAMBLE_EN                         [1] = 0x0
      HDMI_CLOCK_CHANNEL_RATE                       [2] = 0x0
      HDMI_NO_EXTRA_NULL_PACKET_FILLED              [3] = 0x0
      HDMI_PACKET_GEN_VERSION                       [4] = 0x1
      HDMI_ERROR_ACK                                [8] = 0x0
      HDMI_ERROR_MASK                               [9] = 0x0
      HDMI_UNSCRAMBLED_CONTROL_LINE_NUM         [21:16] = 0x1
      HDMI_DEEP_COLOR_ENABLE                       [24] = 0x0
      HDMI_DEEP_COLOR_DEPTH                     [29:28] = 0x0
  DIG3_HDMI_STATUS                               0x0160c8  0x00000000
      HDMI_ACTIVE_AVMUTE                            [0] = 0x0
      HDMI_AUDIO_PACKET_ERROR                      [16] = 0x0
      HDMI_VBI_PACKET_ERROR                        [20] = 0x0
      HDMI_ERROR_INT                               [27] = 0x0
  DIG3_HDMI_AUDIO_PACKET_CONTROL                 0x0160cc  0x00000010
      HDMI_AUDIO_DELAY_EN                         [5:4] = 0x1
      HDMI_AUDIO_SEND_MAX_PACKETS                   [8] = 0x0
      HDMI_AUDIO_PACKETS_PER_LINE               [20:16] = 0x0
  DIG3_HDMI_ACR_PACKET_CONTROL                   0x0160d0  0x00010000
      HDMI_ACR_SEND                                 [0] = 0x0
      HDMI_ACR_CONT                                 [1] = 0x0
      HDMI_ACR_SELECT                             [5:4] = 0x0
      HDMI_ACR_SOURCE                               [8] = 0x0
      HDMI_ACR_AUTO_SEND                           [12] = 0x0
      HDMI_ACR_N_MULTIPLE                       [18:16] = 0x1
      HDMI_ACR_AUDIO_PRIORITY                      [31] = 0x0
  DIG3_HDMI_VBI_PACKET_CONTROL                   0x0160d4  0x00000000
  DIG3_HDMI_INFOFRAME_CONTROL0                   0x0160d8  0x00000000
      HDMI_AUDIO_INFO_SEND                          [4] = 0x0
      HDMI_AUDIO_INFO_CONT                          [5] = 0x0
      HDMI_MPEG_INFO_SEND                           [8] = 0x0
      HDMI_MPEG_INFO_CONT                           [9] = 0x0
  DIG3_HDMI_INFOFRAME_CONTROL1                   0x0160dc  0x00000000
  DIG3_HDMI_GENERIC_PACKET_CONTROL0              0x0160e0  0x00000000
      HDMI_GENERIC0_SEND                            [0] = 0x0
      HDMI_GENERIC0_CONT                            [1] = 0x0
      HDMI_GENERIC0_LINE_REFERENCE                  [2] = 0x0
      HDMI_GENERIC1_SEND                            [4] = 0x0
      HDMI_GENERIC1_CONT                            [5] = 0x0
      HDMI_GENERIC2_SEND                            [8] = 0x0
      HDMI_GENERIC2_CONT                            [9] = 0x0
      HDMI_GENERIC3_SEND                           [12] = 0x0
      HDMI_GENERIC3_CONT                           [13] = 0x0
  DIG3_HDMI_GC                                   0x0160ec  0x00000004
  DIG3_AFMT_AUDIO_PACKET_CONTROL2                0x0160f0  0x00000000
      AFMT_AUDIO_LAYOUT_OVRD                        [0] = 0x0
      AFMT_AUDIO_LAYOUT_SELECT                      [1] = 0x0
      AFMT_AUDIO_CHANNEL_ENABLE                  [15:8] = 0x0
      AFMT_DP_AUDIO_STREAM_ID                   [23:16] = 0x0
      AFMT_HBR_ENABLE_OVRD                         [24] = 0x0
      AFMT_60958_OSF_OVRD                          [28] = 0x0
  DIG3_AFMT_GENERIC_HDR                          0x016130  0x0c77633e
  DIG3_AFMT_GENERIC_0                            0x016134  0x0c77633e
  DIG3_AFMT_GENERIC_1                            0x016138  0x0c77633e
  DIG3_AFMT_GENERIC_2                            0x01613c  0x0c77633e
  DIG3_AFMT_GENERIC_3                            0x016140  0x0c77633e
  DIG3_AFMT_GENERIC_4                            0x016144  0x0c77633e
  DIG3_AFMT_GENERIC_5                            0x016148  0x0c77633e
  DIG3_AFMT_GENERIC_6                            0x01614c  0x0c77633e
  DIG3_AFMT_GENERIC_7                            0x016150  0x0c77633e
  DIG3_HDMI_GENERIC_PACKET_CONTROL1              0x016154  0x00000000
  DIG3_AFMT_VBI_PACKET_CONTROL                   0x0161ac  0x00000000
      AFMT_GENERIC_LOCK_STATUS                      [0] = 0x0
      AFMT_GENERIC_CONFLICT                         [4] = 0x0
      AFMT_GENERIC_CONFLICT_CLR                    [17] = 0x0
      AFMT_GENERIC_INDEX                        [31:28] = 0x0
  DIG3_AFMT_VBI_PACKET_CONTROL1                  0x01629c  0x00000000
  DIG3_HDMI_DB_CONTROL                           0x016120  0x00000000
  DIG3_HDMI_ACR_STATUS_0                         0x016170  0x00000000
  DIG3_HDMI_ACR_STATUS_1                         0x016174  0x00000000
  DIG3_HDMI_ACR_32_0                             0x016158  0x00000000
  DIG3_HDMI_ACR_32_1                             0x01615c  0x00000000
  DIG3_HDMI_ACR_44_0                             0x016160  0x00000000
  DIG3_HDMI_ACR_44_1                             0x016164  0x00000000
  DIG3_HDMI_ACR_48_0                             0x016168  0x00000000
  DIG3_HDMI_ACR_48_1                             0x01616c  0x00000000
  DIG3_AFMT_AUDIO_INFO0                          0x016178  0x00000170
  DIG3_AFMT_AUDIO_INFO1                          0x01617c  0x00000000
  DIG3_AFMT_60958_0                              0x016180  0x00000000
  DIG3_AFMT_60958_1                              0x016184  0x00000000
  DIG3_AFMT_60958_2                              0x01619c  0x00000000
  DIG3_AFMT_AUDIO_CRC_CONTROL                    0x016188  0x00000000
      AFMT_AUDIO_CRC_EN                             [0] = 0x0
      AFMT_AUDIO_CRC_CONT                           [4] = 0x0
      AFMT_AUDIO_CRC_SOURCE                         [8] = 0x0
      AFMT_AUDIO_CRC_CH_SEL                     [15:12] = 0x0
      AFMT_AUDIO_CRC_COUNT                      [31:16] = 0x0
  DIG3_AFMT_AUDIO_CRC_RESULT                     0x0161a0  0x00000000
      AFMT_AUDIO_CRC_DONE                           [0] = 0x0
      AFMT_AUDIO_CRC                             [31:8] = 0x0
  DIG3_AFMT_STATUS                               0x0161a4  0x00000000
      AFMT_AUDIO_ENABLE                             [4] = 0x0
      AFMT_AZ_HBR_ENABLE                            [8] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW                     [24] = 0x0
      AFMT_AZ_AUDIO_ENABLE_CHG                     [30] = 0x0
  DIG3_AFMT_AUDIO_PACKET_CONTROL                 0x0161a8  0x04000800
      AFMT_AUDIO_SAMPLE_SEND                        [0] = 0x0
      AFMT_RESET_FIFO_WHEN_AUDIO_DIS               [11] = 0x1
      AFMT_AUDIO_TEST_EN                           [12] = 0x0
      AFMT_AUDIO_TEST_MODE                         [14] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW_ACK                 [23] = 0x0
      AFMT_AUDIO_CHANNEL_SWAP                      [24] = 0x0
      AFMT_60958_CS_UPDATE                         [26] = 0x1
      AFMT_AZ_AUDIO_ENABLE_CHG_ACK                 [30] = 0x0
      AFMT_BLANK_TEST_DATA_ON_ENC_ENB              [31] = 0x0
  DIG3_AFMT_INFOFRAME_CONTROL0                   0x0161b0  0x00000000
      AFMT_AUDIO_INFO_SOURCE                        [6] = 0x0
      AFMT_AUDIO_INFO_UPDATE                        [7] = 0x0
      AFMT_MPEG_INFO_UPDATE                        [10] = 0x0
  DIG3_AFMT_AUDIO_SRC_CONTROL                    0x0161b4  0x00000000
      AFMT_AUDIO_SRC_SELECT                       [2:0] = 0x0
  DIG3_DIG_BE_CNTL                               0x0161bc  0x00010000
      DIG_DUAL_LINK_ENABLE                          [0] = 0x0
      DIG_SWAP                                      [1] = 0x0
      DIG_RB_SWITCH_EN                              [2] = 0x0
      DIG_FE_SOURCE_SELECT                       [14:8] = 0x0
      DIG_MODE                                  [18:16] = 0x1  <- LVDS
      DIG_HPD_SELECT                            [30:28] = 0x0
  DIG3_DIG_BE_EN_CNTL                            0x0161c0  0x00000100
      DIG_ENABLE                                    [0] = 0x0
      DIG_SYMCLK_BE_ON                              [8] = 0x1
  DIG3_AFMT_CNTL                                 0x016298  0x00000000
      AFMT_AUDIO_CLOCK_EN                           [0] = 0x0
      AFMT_AUDIO_CLOCK_ON                           [8] = 0x0

== DIG4 encoder (BASE_IDX 2) ==
  DIG4_DIG_FE_CNTL                               0x0164a0  0x00000000
      DIG_SOURCE_SELECT                           [2:0] = 0x0
      DIG_STEREOSYNC_SELECT                       [6:4] = 0x0
      DIG_STEREOSYNC_GATE_EN                        [8] = 0x0
      DIG_START                                    [10] = 0x0
      DIG_DIGITAL_BYPASS_SELECT                 [14:12] = 0x0
      DIG_INPUT_PIXEL_SELECT                    [17:16] = 0x0
      DOLBY_VISION_EN                              [18] = 0x0
      DIG_SYMCLK_FE_ON                             [24] = 0x0
      TMDS_PIXEL_ENCODING                          [28] = 0x0
      TMDS_COLOR_FORMAT                         [31:30] = 0x0
  DIG4_HDMI_CONTROL                              0x0164c4  0x00010011
      HDMI_KEEPOUT_MODE                             [0] = 0x1
      HDMI_DATA_SCRAMBLE_EN                         [1] = 0x0
      HDMI_CLOCK_CHANNEL_RATE                       [2] = 0x0
      HDMI_NO_EXTRA_NULL_PACKET_FILLED              [3] = 0x0
      HDMI_PACKET_GEN_VERSION                       [4] = 0x1
      HDMI_ERROR_ACK                                [8] = 0x0
      HDMI_ERROR_MASK                               [9] = 0x0
      HDMI_UNSCRAMBLED_CONTROL_LINE_NUM         [21:16] = 0x1
      HDMI_DEEP_COLOR_ENABLE                       [24] = 0x0
      HDMI_DEEP_COLOR_DEPTH                     [29:28] = 0x0
  DIG4_HDMI_STATUS                               0x0164c8  0x00000000
      HDMI_ACTIVE_AVMUTE                            [0] = 0x0
      HDMI_AUDIO_PACKET_ERROR                      [16] = 0x0
      HDMI_VBI_PACKET_ERROR                        [20] = 0x0
      HDMI_ERROR_INT                               [27] = 0x0
  DIG4_HDMI_AUDIO_PACKET_CONTROL                 0x0164cc  0x00000010
      HDMI_AUDIO_DELAY_EN                         [5:4] = 0x1
      HDMI_AUDIO_SEND_MAX_PACKETS                   [8] = 0x0
      HDMI_AUDIO_PACKETS_PER_LINE               [20:16] = 0x0
  DIG4_HDMI_ACR_PACKET_CONTROL                   0x0164d0  0x00010000
      HDMI_ACR_SEND                                 [0] = 0x0
      HDMI_ACR_CONT                                 [1] = 0x0
      HDMI_ACR_SELECT                             [5:4] = 0x0
      HDMI_ACR_SOURCE                               [8] = 0x0
      HDMI_ACR_AUTO_SEND                           [12] = 0x0
      HDMI_ACR_N_MULTIPLE                       [18:16] = 0x1
      HDMI_ACR_AUDIO_PRIORITY                      [31] = 0x0
  DIG4_HDMI_VBI_PACKET_CONTROL                   0x0164d4  0x00000000
  DIG4_HDMI_INFOFRAME_CONTROL0                   0x0164d8  0x00000000
      HDMI_AUDIO_INFO_SEND                          [4] = 0x0
      HDMI_AUDIO_INFO_CONT                          [5] = 0x0
      HDMI_MPEG_INFO_SEND                           [8] = 0x0
      HDMI_MPEG_INFO_CONT                           [9] = 0x0
  DIG4_HDMI_INFOFRAME_CONTROL1                   0x0164dc  0x00000000
  DIG4_HDMI_GENERIC_PACKET_CONTROL0              0x0164e0  0x00000000
      HDMI_GENERIC0_SEND                            [0] = 0x0
      HDMI_GENERIC0_CONT                            [1] = 0x0
      HDMI_GENERIC0_LINE_REFERENCE                  [2] = 0x0
      HDMI_GENERIC1_SEND                            [4] = 0x0
      HDMI_GENERIC1_CONT                            [5] = 0x0
      HDMI_GENERIC2_SEND                            [8] = 0x0
      HDMI_GENERIC2_CONT                            [9] = 0x0
      HDMI_GENERIC3_SEND                           [12] = 0x0
      HDMI_GENERIC3_CONT                           [13] = 0x0
  DIG4_HDMI_GC                                   0x0164ec  0x00000004
  DIG4_AFMT_AUDIO_PACKET_CONTROL2                0x0164f0  0x00000000
      AFMT_AUDIO_LAYOUT_OVRD                        [0] = 0x0
      AFMT_AUDIO_LAYOUT_SELECT                      [1] = 0x0
      AFMT_AUDIO_CHANNEL_ENABLE                  [15:8] = 0x0
      AFMT_DP_AUDIO_STREAM_ID                   [23:16] = 0x0
      AFMT_HBR_ENABLE_OVRD                         [24] = 0x0
      AFMT_60958_OSF_OVRD                          [28] = 0x0
  DIG4_AFMT_GENERIC_HDR                          0x016530  0x186eb4cb
  DIG4_AFMT_GENERIC_0                            0x016534  0x186eb4cb
  DIG4_AFMT_GENERIC_1                            0x016538  0x186eb4cb
  DIG4_AFMT_GENERIC_2                            0x01653c  0x186eb4cb
  DIG4_AFMT_GENERIC_3                            0x016540  0x186eb4cb
  DIG4_AFMT_GENERIC_4                            0x016544  0x186eb4cb
  DIG4_AFMT_GENERIC_5                            0x016548  0x186eb4cb
  DIG4_AFMT_GENERIC_6                            0x01654c  0x186eb4cb
  DIG4_AFMT_GENERIC_7                            0x016550  0x186eb4cb
  DIG4_HDMI_GENERIC_PACKET_CONTROL1              0x016554  0x00000000
  DIG4_AFMT_VBI_PACKET_CONTROL                   0x0165ac  0x00000000
      AFMT_GENERIC_LOCK_STATUS                      [0] = 0x0
      AFMT_GENERIC_CONFLICT                         [4] = 0x0
      AFMT_GENERIC_CONFLICT_CLR                    [17] = 0x0
      AFMT_GENERIC_INDEX                        [31:28] = 0x0
  DIG4_AFMT_VBI_PACKET_CONTROL1                  0x01669c  0x00000000
  DIG4_HDMI_DB_CONTROL                           0x016520  0x00000000
  DIG4_HDMI_ACR_STATUS_0                         0x016570  0x00000000
  DIG4_HDMI_ACR_STATUS_1                         0x016574  0x00000000
  DIG4_HDMI_ACR_32_0                             0x016558  0x00000000
  DIG4_HDMI_ACR_32_1                             0x01655c  0x00000000
  DIG4_HDMI_ACR_44_0                             0x016560  0x00000000
  DIG4_HDMI_ACR_44_1                             0x016564  0x00000000
  DIG4_HDMI_ACR_48_0                             0x016568  0x00000000
  DIG4_HDMI_ACR_48_1                             0x01656c  0x00000000
  DIG4_AFMT_AUDIO_INFO0                          0x016578  0x00000170
  DIG4_AFMT_AUDIO_INFO1                          0x01657c  0x00000000
  DIG4_AFMT_60958_0                              0x016580  0x00000000
  DIG4_AFMT_60958_1                              0x016584  0x00000000
  DIG4_AFMT_60958_2                              0x01659c  0x00000000
  DIG4_AFMT_AUDIO_CRC_CONTROL                    0x016588  0x00000000
      AFMT_AUDIO_CRC_EN                             [0] = 0x0
      AFMT_AUDIO_CRC_CONT                           [4] = 0x0
      AFMT_AUDIO_CRC_SOURCE                         [8] = 0x0
      AFMT_AUDIO_CRC_CH_SEL                     [15:12] = 0x0
      AFMT_AUDIO_CRC_COUNT                      [31:16] = 0x0
  DIG4_AFMT_AUDIO_CRC_RESULT                     0x0165a0  0x00000000
      AFMT_AUDIO_CRC_DONE                           [0] = 0x0
      AFMT_AUDIO_CRC                             [31:8] = 0x0
  DIG4_AFMT_STATUS                               0x0165a4  0x00000000
      AFMT_AUDIO_ENABLE                             [4] = 0x0
      AFMT_AZ_HBR_ENABLE                            [8] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW                     [24] = 0x0
      AFMT_AZ_AUDIO_ENABLE_CHG                     [30] = 0x0
  DIG4_AFMT_AUDIO_PACKET_CONTROL                 0x0165a8  0x04000800
      AFMT_AUDIO_SAMPLE_SEND                        [0] = 0x0
      AFMT_RESET_FIFO_WHEN_AUDIO_DIS               [11] = 0x1
      AFMT_AUDIO_TEST_EN                           [12] = 0x0
      AFMT_AUDIO_TEST_MODE                         [14] = 0x0
      AFMT_AUDIO_FIFO_OVERFLOW_ACK                 [23] = 0x0
      AFMT_AUDIO_CHANNEL_SWAP                      [24] = 0x0
      AFMT_60958_CS_UPDATE                         [26] = 0x1
      AFMT_AZ_AUDIO_ENABLE_CHG_ACK                 [30] = 0x0
      AFMT_BLANK_TEST_DATA_ON_ENC_ENB              [31] = 0x0
  DIG4_AFMT_INFOFRAME_CONTROL0                   0x0165b0  0x00000000
      AFMT_AUDIO_INFO_SOURCE                        [6] = 0x0
      AFMT_AUDIO_INFO_UPDATE                        [7] = 0x0
      AFMT_MPEG_INFO_UPDATE                        [10] = 0x0
  DIG4_AFMT_AUDIO_SRC_CONTROL                    0x0165b4  0x00000000
      AFMT_AUDIO_SRC_SELECT                       [2:0] = 0x0
  DIG4_DIG_BE_CNTL                               0x0165bc  0x00010000
      DIG_DUAL_LINK_ENABLE                          [0] = 0x0
      DIG_SWAP                                      [1] = 0x0
      DIG_RB_SWITCH_EN                              [2] = 0x0
      DIG_FE_SOURCE_SELECT                       [14:8] = 0x0
      DIG_MODE                                  [18:16] = 0x1  <- LVDS
      DIG_HPD_SELECT                            [30:28] = 0x0
  DIG4_DIG_BE_EN_CNTL                            0x0165c0  0x00000100
      DIG_ENABLE                                    [0] = 0x0
      DIG_SYMCLK_BE_ON                              [8] = 0x1
  DIG4_AFMT_CNTL                                 0x016698  0x00000000
      AFMT_AUDIO_CLOCK_EN                           [0] = 0x0
      AFMT_AUDIO_CLOCK_ON                           [8] = 0x0

== Azalia endpoint INDEX/DATA window regs (BASE_IDX 2, stride 6 dwords) ==
  AZF0ENDPOINT0_ENDPOINT_INDEX                   0x00e118  0x00000055
  AZF0ENDPOINT0_ENDPOINT_DATA                    0x00e11c  0x10000001
  AZF0ENDPOINT1_ENDPOINT_INDEX                   0x00e130  0x00000054
  AZF0ENDPOINT1_ENDPOINT_DATA                    0x00e134  0x80000000
  AZF0ENDPOINT2_ENDPOINT_INDEX                   0x00e148  0x00000056
  AZF0ENDPOINT2_ENDPOINT_DATA                    0x00e14c  0x185600f0
  AZF0ENDPOINT3_ENDPOINT_INDEX                   0x00e160  0x00000056
  AZF0ENDPOINT3_ENDPOINT_DATA                    0x00e164  0x185600f0
  AZF0ENDPOINT4_ENDPOINT_INDEX                   0x00e178  0x00000000
  AZF0ENDPOINT4_ENDPOINT_DATA                    0x00e17c  0x00000000
  AZF0ENDPOINT5_ENDPOINT_INDEX                   0x00e190  0x00000000
  AZF0ENDPOINT5_ENDPOINT_DATA                    0x00e194  0x00000000
  AZF0ENDPOINT6_ENDPOINT_INDEX                   0x00e1a8  0x00000000
  AZF0ENDPOINT6_ENDPOINT_DATA                    0x00e1ac  0x00000000
  AZF0ENDPOINT7_ENDPOINT_INDEX                   0x00e1c0  0x00000000
  AZF0ENDPOINT7_ENDPOINT_DATA                    0x00e1c4  0x00000000

== Azalia indexed ordinals (INDEX written, DATA read) ==
  -- endpoint 0 (INDEX@0x00e118 DATA@0x00e11c, saved INDEX=0x00000055)
  AZ0.CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES    ix0x0001  0x00000221
  AZ0.CONVERTER_CONTROL_CONVERTER_FORMAT               ix0x0002  0x00000000
  AZ0.CONVERTER_CONTROL_CHANNEL_STREAM_ID              ix0x0003  0x00000000
  AZ0.CONVERTER_CONTROL_DIGITAL_CONVERTER              ix0x0004  0x00000000
  AZ0.CONVERTER_PARAMETER_STREAM_FORMATS               ix0x0005  0x00000001
  AZ0.CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES         ix0x0006  0x00020070
  AZ0.PIN_PARAMETER_CAPABILITIES                       ix0x0021  0x00000094
  AZ0.PIN_CONTROL_UNSOLICITED_RESPONSE                 ix0x0022  0x00000000
  AZ0.PIN_CONTROL_RESPONSE_PIN_SENSE                   ix0x0023  0x7fffffff
  AZ0.PIN_CONTROL_WIDGET_CONTROL                       ix0x0024  0x00000040
  AZ0.PIN_CONTROL_CHANNEL_SPEAKER                      ix0x0025  0x00001300
  AZ0.PIN_CONTROL_AUDIO_DESCRIPTOR0                    ix0x0028  0x07010701
  AZ0.PIN_CONTROL_AUDIO_DESCRIPTOR1                    ix0x0029  0x00000000
  AZ0.PIN_CONTROL_AUDIO_DESCRIPTOR2                    ix0x002a  0x00000000
  AZ0.PIN_CONTROL_MULTICHANNEL_ENABLE                  ix0x0036  0x21615101
  AZ0.PIN_CONTROL_RESPONSE_LIPSYNC                     ix0x0037  0x00000000
  AZ0.PIN_CONTROL_RESPONSE_HBR                         ix0x0038  0x00000001
  AZ0.PIN_CONTROL_SINK_INFO0                           ix0x003a  0x00000000
  AZ0.PIN_CONTROL_SINK_INFO1                           ix0x003b  0x00000000
  AZ0.PIN_CONTROL_SINK_INFO2                           ix0x003c  0x00000000
  AZ0.PIN_CONTROL_SINK_INFO3                           ix0x003d  0x00000000
  AZ0.PIN_CONTROL_SINK_INFO4                           ix0x003e  0x00000000
  AZ0.PIN_CONTROL_SINK_INFO5                           ix0x003f  0x00000000
  AZ0.PIN_CONTROL_SINK_INFO6                           ix0x0040  0x00000000
  AZ0.PIN_CONTROL_SINK_INFO7                           ix0x0041  0x00000000
  AZ0.PIN_CONTROL_SINK_INFO8                           ix0x0042  0x00000000
  AZ0.PIN_CONTROL_HOT_PLUG_CONTROL                     ix0x0054  0x00000000
  AZ0.PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT       ix0x0056  0x185600f0
  AZ0.PIN_CONTROL_MULTICHANNEL_MODE                    ix0x0058  0x00000001
  AZ0.PIN_CONTROL_DIGITAL_OUTPUT_STATUS                ix0x0063  0x00000000
  AZ0.PIN_CONTROL_LPIB                                 ix0x0065  0x00000000
  AZ0.PIN_CONTROL_CODING_TYPE                          ix0x0067  0x00000000
  AZ0.PIN_CONTROL_FORMAT_CHANGED                       ix0x0068  0x00000000
  AZ0.AUDIO_ENABLE_STATUS                              ix0x006b  0x00000000

  -- endpoint 1 (INDEX@0x00e130 DATA@0x00e134, saved INDEX=0x00000054)
  AZ1.CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES    ix0x0001  0x00000221
  AZ1.CONVERTER_CONTROL_CONVERTER_FORMAT               ix0x0002  0x00000031
  AZ1.CONVERTER_CONTROL_CHANNEL_STREAM_ID              ix0x0003  0x00000030
  AZ1.CONVERTER_CONTROL_DIGITAL_CONVERTER              ix0x0004  0x00000001
  AZ1.CONVERTER_PARAMETER_STREAM_FORMATS               ix0x0005  0x00000001
  AZ1.CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES         ix0x0006  0x00020070
  AZ1.PIN_PARAMETER_CAPABILITIES                       ix0x0021  0x00000094
  AZ1.PIN_CONTROL_UNSOLICITED_RESPONSE                 ix0x0022  0x00000000
  AZ1.PIN_CONTROL_RESPONSE_PIN_SENSE                   ix0x0023  0x7fffffff
  AZ1.PIN_CONTROL_WIDGET_CONTROL                       ix0x0024  0x00000040
  AZ1.PIN_CONTROL_CHANNEL_SPEAKER                      ix0x0025  0x00010001
  AZ1.PIN_CONTROL_AUDIO_DESCRIPTOR0                    ix0x0028  0x07070701
  AZ1.PIN_CONTROL_AUDIO_DESCRIPTOR1                    ix0x0029  0x00000000
  AZ1.PIN_CONTROL_AUDIO_DESCRIPTOR2                    ix0x002a  0x00000000
  AZ1.PIN_CONTROL_MULTICHANNEL_ENABLE                  ix0x0036  0x00000001
  AZ1.PIN_CONTROL_RESPONSE_LIPSYNC                     ix0x0037  0x00000000
  AZ1.PIN_CONTROL_RESPONSE_HBR                         ix0x0038  0x00000001
  AZ1.PIN_CONTROL_SINK_INFO0                           ix0x003a  0x07757204
  AZ1.PIN_CONTROL_SINK_INFO1                           ix0x003b  0x00000007
  AZ1.PIN_CONTROL_SINK_INFO2                           ix0x003c  0x5558859e
  AZ1.PIN_CONTROL_SINK_INFO3                           ix0x003d  0x0d989449
  AZ1.PIN_CONTROL_SINK_INFO4                           ix0x003e  0x32334258
  AZ1.PIN_CONTROL_SINK_INFO5                           ix0x003f  0x00005533
  AZ1.PIN_CONTROL_SINK_INFO6                           ix0x0040  0x00000000
  AZ1.PIN_CONTROL_SINK_INFO7                           ix0x0041  0x00000000
  AZ1.PIN_CONTROL_SINK_INFO8                           ix0x0042  0x00000000
  AZ1.PIN_CONTROL_HOT_PLUG_CONTROL                     ix0x0054  0x80000000
  AZ1.PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT       ix0x0056  0x185600f0
  AZ1.PIN_CONTROL_MULTICHANNEL_MODE                    ix0x0058  0x00000001
  AZ1.PIN_CONTROL_DIGITAL_OUTPUT_STATUS                ix0x0063  0x00000001
  AZ1.PIN_CONTROL_LPIB                                 ix0x0065  0x00019128
  AZ1.PIN_CONTROL_CODING_TYPE                          ix0x0067  0x00000000
  AZ1.PIN_CONTROL_FORMAT_CHANGED                       ix0x0068  0x00000000
  AZ1.AUDIO_ENABLE_STATUS                              ix0x006b  0x00000001

  -- endpoint 2 (INDEX@0x00e148 DATA@0x00e14c, saved INDEX=0x00000056)
  AZ2.CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES    ix0x0001  0x00000221
  AZ2.CONVERTER_CONTROL_CONVERTER_FORMAT               ix0x0002  0x00000000
  AZ2.CONVERTER_CONTROL_CHANNEL_STREAM_ID              ix0x0003  0x00000000
  AZ2.CONVERTER_CONTROL_DIGITAL_CONVERTER              ix0x0004  0x00000000
  AZ2.CONVERTER_PARAMETER_STREAM_FORMATS               ix0x0005  0x00000001
  AZ2.CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES         ix0x0006  0x00020070
  AZ2.PIN_PARAMETER_CAPABILITIES                       ix0x0021  0x00000094
  AZ2.PIN_CONTROL_UNSOLICITED_RESPONSE                 ix0x0022  0x00000000
  AZ2.PIN_CONTROL_RESPONSE_PIN_SENSE                   ix0x0023  0x7fffffff
  AZ2.PIN_CONTROL_WIDGET_CONTROL                       ix0x0024  0x00000040
  AZ2.PIN_CONTROL_CHANNEL_SPEAKER                      ix0x0025  0x00001300
  AZ2.PIN_CONTROL_AUDIO_DESCRIPTOR0                    ix0x0028  0x07010701
  AZ2.PIN_CONTROL_AUDIO_DESCRIPTOR1                    ix0x0029  0x00000000
  AZ2.PIN_CONTROL_AUDIO_DESCRIPTOR2                    ix0x002a  0x00000000
  AZ2.PIN_CONTROL_MULTICHANNEL_ENABLE                  ix0x0036  0x21615101
  AZ2.PIN_CONTROL_RESPONSE_LIPSYNC                     ix0x0037  0x00000000
  AZ2.PIN_CONTROL_RESPONSE_HBR                         ix0x0038  0x00000001
  AZ2.PIN_CONTROL_SINK_INFO0                           ix0x003a  0x00000000
  AZ2.PIN_CONTROL_SINK_INFO1                           ix0x003b  0x00000000
  AZ2.PIN_CONTROL_SINK_INFO2                           ix0x003c  0x00000000
  AZ2.PIN_CONTROL_SINK_INFO3                           ix0x003d  0x00000000
  AZ2.PIN_CONTROL_SINK_INFO4                           ix0x003e  0x00000000
  AZ2.PIN_CONTROL_SINK_INFO5                           ix0x003f  0x00000000
  AZ2.PIN_CONTROL_SINK_INFO6                           ix0x0040  0x00000000
  AZ2.PIN_CONTROL_SINK_INFO7                           ix0x0041  0x00000000
  AZ2.PIN_CONTROL_SINK_INFO8                           ix0x0042  0x00000000
  AZ2.PIN_CONTROL_HOT_PLUG_CONTROL                     ix0x0054  0x00000000
  AZ2.PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT       ix0x0056  0x185600f0
  AZ2.PIN_CONTROL_MULTICHANNEL_MODE                    ix0x0058  0x00000001
  AZ2.PIN_CONTROL_DIGITAL_OUTPUT_STATUS                ix0x0063  0x00000000
  AZ2.PIN_CONTROL_LPIB                                 ix0x0065  0x00000000
  AZ2.PIN_CONTROL_CODING_TYPE                          ix0x0067  0x00000000
  AZ2.PIN_CONTROL_FORMAT_CHANGED                       ix0x0068  0x00000000
  AZ2.AUDIO_ENABLE_STATUS                              ix0x006b  0x00000000

  -- endpoint 3 (INDEX@0x00e160 DATA@0x00e164, saved INDEX=0x00000056)
  AZ3.CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES    ix0x0001  0x00000221
  AZ3.CONVERTER_CONTROL_CONVERTER_FORMAT               ix0x0002  0x00000000
  AZ3.CONVERTER_CONTROL_CHANNEL_STREAM_ID              ix0x0003  0x00000000
  AZ3.CONVERTER_CONTROL_DIGITAL_CONVERTER              ix0x0004  0x00000000
  AZ3.CONVERTER_PARAMETER_STREAM_FORMATS               ix0x0005  0x00000001
  AZ3.CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES         ix0x0006  0x00020070
  AZ3.PIN_PARAMETER_CAPABILITIES                       ix0x0021  0x00000094
  AZ3.PIN_CONTROL_UNSOLICITED_RESPONSE                 ix0x0022  0x00000000
  AZ3.PIN_CONTROL_RESPONSE_PIN_SENSE                   ix0x0023  0x7fffffff
  AZ3.PIN_CONTROL_WIDGET_CONTROL                       ix0x0024  0x00000040
  AZ3.PIN_CONTROL_CHANNEL_SPEAKER                      ix0x0025  0x00001300
  AZ3.PIN_CONTROL_AUDIO_DESCRIPTOR0                    ix0x0028  0x07010701
  AZ3.PIN_CONTROL_AUDIO_DESCRIPTOR1                    ix0x0029  0x00000000
  AZ3.PIN_CONTROL_AUDIO_DESCRIPTOR2                    ix0x002a  0x00000000
  AZ3.PIN_CONTROL_MULTICHANNEL_ENABLE                  ix0x0036  0x21615101
  AZ3.PIN_CONTROL_RESPONSE_LIPSYNC                     ix0x0037  0x00000000
  AZ3.PIN_CONTROL_RESPONSE_HBR                         ix0x0038  0x00000001
  AZ3.PIN_CONTROL_SINK_INFO0                           ix0x003a  0x00000000
  AZ3.PIN_CONTROL_SINK_INFO1                           ix0x003b  0x00000000
  AZ3.PIN_CONTROL_SINK_INFO2                           ix0x003c  0x00000000
  AZ3.PIN_CONTROL_SINK_INFO3                           ix0x003d  0x00000000
  AZ3.PIN_CONTROL_SINK_INFO4                           ix0x003e  0x00000000
  AZ3.PIN_CONTROL_SINK_INFO5                           ix0x003f  0x00000000
  AZ3.PIN_CONTROL_SINK_INFO6                           ix0x0040  0x00000000
  AZ3.PIN_CONTROL_SINK_INFO7                           ix0x0041  0x00000000
  AZ3.PIN_CONTROL_SINK_INFO8                           ix0x0042  0x00000000
  AZ3.PIN_CONTROL_HOT_PLUG_CONTROL                     ix0x0054  0x00000000
  AZ3.PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT       ix0x0056  0x185600f0
  AZ3.PIN_CONTROL_MULTICHANNEL_MODE                    ix0x0058  0x00000001
  AZ3.PIN_CONTROL_DIGITAL_OUTPUT_STATUS                ix0x0063  0x00000000
  AZ3.PIN_CONTROL_LPIB                                 ix0x0065  0x00000000
  AZ3.PIN_CONTROL_CODING_TYPE                          ix0x0067  0x00000000
  AZ3.PIN_CONTROL_FORMAT_CHANGED                       ix0x0068  0x00000000
  AZ3.AUDIO_ENABLE_STATUS                              ix0x006b  0x00000000

  -- endpoint 4 (INDEX@0x00e178 DATA@0x00e17c, saved INDEX=0x00000000)
  AZ4.CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES    ix0x0001  0x00000221
  AZ4.CONVERTER_CONTROL_CONVERTER_FORMAT               ix0x0002  0x00000000
  AZ4.CONVERTER_CONTROL_CHANNEL_STREAM_ID              ix0x0003  0x00000000
  AZ4.CONVERTER_CONTROL_DIGITAL_CONVERTER              ix0x0004  0x00000000
  AZ4.CONVERTER_PARAMETER_STREAM_FORMATS               ix0x0005  0x00000001
  AZ4.CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES         ix0x0006  0x00020070
  AZ4.PIN_PARAMETER_CAPABILITIES                       ix0x0021  0x00000094
  AZ4.PIN_CONTROL_UNSOLICITED_RESPONSE                 ix0x0022  0x00000000
  AZ4.PIN_CONTROL_RESPONSE_PIN_SENSE                   ix0x0023  0x7fffffff
  AZ4.PIN_CONTROL_WIDGET_CONTROL                       ix0x0024  0x00000040
  AZ4.PIN_CONTROL_CHANNEL_SPEAKER                      ix0x0025  0x00000000
  AZ4.PIN_CONTROL_AUDIO_DESCRIPTOR0                    ix0x0028  0x07010701
  AZ4.PIN_CONTROL_AUDIO_DESCRIPTOR1                    ix0x0029  0x00000000
  AZ4.PIN_CONTROL_AUDIO_DESCRIPTOR2                    ix0x002a  0x00000000
  AZ4.PIN_CONTROL_MULTICHANNEL_ENABLE                  ix0x0036  0x00000000
  AZ4.PIN_CONTROL_RESPONSE_LIPSYNC                     ix0x0037  0x00000000
  AZ4.PIN_CONTROL_RESPONSE_HBR                         ix0x0038  0x00000001
  AZ4.PIN_CONTROL_SINK_INFO0                           ix0x003a  0x00000000
  AZ4.PIN_CONTROL_SINK_INFO1                           ix0x003b  0x00000000
  AZ4.PIN_CONTROL_SINK_INFO2                           ix0x003c  0x00000000
  AZ4.PIN_CONTROL_SINK_INFO3                           ix0x003d  0x00000000
  AZ4.PIN_CONTROL_SINK_INFO4                           ix0x003e  0x00000000
  AZ4.PIN_CONTROL_SINK_INFO5                           ix0x003f  0x00000000
  AZ4.PIN_CONTROL_SINK_INFO6                           ix0x0040  0x00000000
  AZ4.PIN_CONTROL_SINK_INFO7                           ix0x0041  0x00000000
  AZ4.PIN_CONTROL_SINK_INFO8                           ix0x0042  0x00000000
  AZ4.PIN_CONTROL_HOT_PLUG_CONTROL                     ix0x0054  0x00000000
  AZ4.PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT       ix0x0056  0x585600f0
  AZ4.PIN_CONTROL_MULTICHANNEL_MODE                    ix0x0058  0x00000000
  AZ4.PIN_CONTROL_DIGITAL_OUTPUT_STATUS                ix0x0063  0x00000000
  AZ4.PIN_CONTROL_LPIB                                 ix0x0065  0x00000000
  AZ4.PIN_CONTROL_CODING_TYPE                          ix0x0067  0x00000000
  AZ4.PIN_CONTROL_FORMAT_CHANGED                       ix0x0068  0x00000000
  AZ4.AUDIO_ENABLE_STATUS                              ix0x006b  0x00000000

  -- endpoint 5 (INDEX@0x00e190 DATA@0x00e194, saved INDEX=0x00000000)
  AZ5.CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES    ix0x0001  0x00000221
  AZ5.CONVERTER_CONTROL_CONVERTER_FORMAT               ix0x0002  0x00000000
  AZ5.CONVERTER_CONTROL_CHANNEL_STREAM_ID              ix0x0003  0x00000000
  AZ5.CONVERTER_CONTROL_DIGITAL_CONVERTER              ix0x0004  0x00000000
  AZ5.CONVERTER_PARAMETER_STREAM_FORMATS               ix0x0005  0x00000001
  AZ5.CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES         ix0x0006  0x00020070
  AZ5.PIN_PARAMETER_CAPABILITIES                       ix0x0021  0x00000094
  AZ5.PIN_CONTROL_UNSOLICITED_RESPONSE                 ix0x0022  0x00000000
  AZ5.PIN_CONTROL_RESPONSE_PIN_SENSE                   ix0x0023  0x7fffffff
  AZ5.PIN_CONTROL_WIDGET_CONTROL                       ix0x0024  0x00000040
  AZ5.PIN_CONTROL_CHANNEL_SPEAKER                      ix0x0025  0x00000000
  AZ5.PIN_CONTROL_AUDIO_DESCRIPTOR0                    ix0x0028  0x07010701
  AZ5.PIN_CONTROL_AUDIO_DESCRIPTOR1                    ix0x0029  0x00000000
  AZ5.PIN_CONTROL_AUDIO_DESCRIPTOR2                    ix0x002a  0x00000000
  AZ5.PIN_CONTROL_MULTICHANNEL_ENABLE                  ix0x0036  0x00000000
  AZ5.PIN_CONTROL_RESPONSE_LIPSYNC                     ix0x0037  0x00000000
  AZ5.PIN_CONTROL_RESPONSE_HBR                         ix0x0038  0x00000001
  AZ5.PIN_CONTROL_SINK_INFO0                           ix0x003a  0x00000000
  AZ5.PIN_CONTROL_SINK_INFO1                           ix0x003b  0x00000000
  AZ5.PIN_CONTROL_SINK_INFO2                           ix0x003c  0x00000000
  AZ5.PIN_CONTROL_SINK_INFO3                           ix0x003d  0x00000000
  AZ5.PIN_CONTROL_SINK_INFO4                           ix0x003e  0x00000000
  AZ5.PIN_CONTROL_SINK_INFO5                           ix0x003f  0x00000000
  AZ5.PIN_CONTROL_SINK_INFO6                           ix0x0040  0x00000000
  AZ5.PIN_CONTROL_SINK_INFO7                           ix0x0041  0x00000000
  AZ5.PIN_CONTROL_SINK_INFO8                           ix0x0042  0x00000000
  AZ5.PIN_CONTROL_HOT_PLUG_CONTROL                     ix0x0054  0x00000000
  AZ5.PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT       ix0x0056  0x585600f0
  AZ5.PIN_CONTROL_MULTICHANNEL_MODE                    ix0x0058  0x00000000
  AZ5.PIN_CONTROL_DIGITAL_OUTPUT_STATUS                ix0x0063  0x00000000
  AZ5.PIN_CONTROL_LPIB                                 ix0x0065  0x00000000
  AZ5.PIN_CONTROL_CODING_TYPE                          ix0x0067  0x00000000
  AZ5.PIN_CONTROL_FORMAT_CHANGED                       ix0x0068  0x00000000
  AZ5.AUDIO_ENABLE_STATUS                              ix0x006b  0x00000000

  -- endpoint 6 (INDEX@0x00e1a8 DATA@0x00e1ac, saved INDEX=0x00000000)
  AZ6.CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES    ix0x0001  0x00000000
  AZ6.CONVERTER_CONTROL_CONVERTER_FORMAT               ix0x0002  0x00000000
  AZ6.CONVERTER_CONTROL_CHANNEL_STREAM_ID              ix0x0003  0x00000000
  AZ6.CONVERTER_CONTROL_DIGITAL_CONVERTER              ix0x0004  0x00000000
  AZ6.CONVERTER_PARAMETER_STREAM_FORMATS               ix0x0005  0x00000000
  AZ6.CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES         ix0x0006  0x00000000
  AZ6.PIN_PARAMETER_CAPABILITIES                       ix0x0021  0x00000000
  AZ6.PIN_CONTROL_UNSOLICITED_RESPONSE                 ix0x0022  0x00000000
  AZ6.PIN_CONTROL_RESPONSE_PIN_SENSE                   ix0x0023  0x00000000
  AZ6.PIN_CONTROL_WIDGET_CONTROL                       ix0x0024  0x00000000
  AZ6.PIN_CONTROL_CHANNEL_SPEAKER                      ix0x0025  0x00000000
  AZ6.PIN_CONTROL_AUDIO_DESCRIPTOR0                    ix0x0028  0x00000000
  AZ6.PIN_CONTROL_AUDIO_DESCRIPTOR1                    ix0x0029  0x00000000
  AZ6.PIN_CONTROL_AUDIO_DESCRIPTOR2                    ix0x002a  0x00000000
  AZ6.PIN_CONTROL_MULTICHANNEL_ENABLE                  ix0x0036  0x00000000
  AZ6.PIN_CONTROL_RESPONSE_LIPSYNC                     ix0x0037  0x00000000
  AZ6.PIN_CONTROL_RESPONSE_HBR                         ix0x0038  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO0                           ix0x003a  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO1                           ix0x003b  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO2                           ix0x003c  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO3                           ix0x003d  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO4                           ix0x003e  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO5                           ix0x003f  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO6                           ix0x0040  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO7                           ix0x0041  0x00000000
  AZ6.PIN_CONTROL_SINK_INFO8                           ix0x0042  0x00000000
  AZ6.PIN_CONTROL_HOT_PLUG_CONTROL                     ix0x0054  0x00000000
  AZ6.PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT       ix0x0056  0x00000000
  AZ6.PIN_CONTROL_MULTICHANNEL_MODE                    ix0x0058  0x00000000
  AZ6.PIN_CONTROL_DIGITAL_OUTPUT_STATUS                ix0x0063  0x00000000
  AZ6.PIN_CONTROL_LPIB                                 ix0x0065  0x00000000
  AZ6.PIN_CONTROL_CODING_TYPE                          ix0x0067  0x00000000
  AZ6.PIN_CONTROL_FORMAT_CHANGED                       ix0x0068  0x00000000
  AZ6.AUDIO_ENABLE_STATUS                              ix0x006b  0x00000000

  -- endpoint 7 (INDEX@0x00e1c0 DATA@0x00e1c4, saved INDEX=0x00000000)
  AZ7.CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES    ix0x0001  0x00000000
  AZ7.CONVERTER_CONTROL_CONVERTER_FORMAT               ix0x0002  0x00000000
  AZ7.CONVERTER_CONTROL_CHANNEL_STREAM_ID              ix0x0003  0x00000000
  AZ7.CONVERTER_CONTROL_DIGITAL_CONVERTER              ix0x0004  0x00000000
  AZ7.CONVERTER_PARAMETER_STREAM_FORMATS               ix0x0005  0x00000000
  AZ7.CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES         ix0x0006  0x00000000
  AZ7.PIN_PARAMETER_CAPABILITIES                       ix0x0021  0x00000000
  AZ7.PIN_CONTROL_UNSOLICITED_RESPONSE                 ix0x0022  0x00000000
  AZ7.PIN_CONTROL_RESPONSE_PIN_SENSE                   ix0x0023  0x00000000
  AZ7.PIN_CONTROL_WIDGET_CONTROL                       ix0x0024  0x00000000
  AZ7.PIN_CONTROL_CHANNEL_SPEAKER                      ix0x0025  0x00000000
  AZ7.PIN_CONTROL_AUDIO_DESCRIPTOR0                    ix0x0028  0x00000000
  AZ7.PIN_CONTROL_AUDIO_DESCRIPTOR1                    ix0x0029  0x00000000
  AZ7.PIN_CONTROL_AUDIO_DESCRIPTOR2                    ix0x002a  0x00000000
  AZ7.PIN_CONTROL_MULTICHANNEL_ENABLE                  ix0x0036  0x00000000
  AZ7.PIN_CONTROL_RESPONSE_LIPSYNC                     ix0x0037  0x00000000
  AZ7.PIN_CONTROL_RESPONSE_HBR                         ix0x0038  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO0                           ix0x003a  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO1                           ix0x003b  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO2                           ix0x003c  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO3                           ix0x003d  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO4                           ix0x003e  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO5                           ix0x003f  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO6                           ix0x0040  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO7                           ix0x0041  0x00000000
  AZ7.PIN_CONTROL_SINK_INFO8                           ix0x0042  0x00000000
  AZ7.PIN_CONTROL_HOT_PLUG_CONTROL                     ix0x0054  0x00000000
  AZ7.PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT       ix0x0056  0x00000000
  AZ7.PIN_CONTROL_MULTICHANNEL_MODE                    ix0x0058  0x00000000
  AZ7.PIN_CONTROL_DIGITAL_OUTPUT_STATUS                ix0x0063  0x00000000
  AZ7.PIN_CONTROL_LPIB                                 ix0x0065  0x00000000
  AZ7.PIN_CONTROL_CODING_TYPE                          ix0x0067  0x00000000
  AZ7.PIN_CONTROL_FORMAT_CHANGED                       ix0x0068  0x00000000
  AZ7.AUDIO_ENABLE_STATUS                              ix0x006b  0x00000000

```
