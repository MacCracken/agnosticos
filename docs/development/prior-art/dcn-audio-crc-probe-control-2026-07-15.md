---
name: AFMT audio CRC probe on a working amdgpu path
description: Both CRC_SOURCE taps armed on an audibly-working HDMI path — the control that tells agnos whether its own CRC reading means anything
type: prior-art
---

# AFMT_AUDIO_CRC — the control run, on a path that works

agnos armed AFMT_AUDIO_CRC with SOURCE=0 on its own silent path, got CRC_DONE=1 + a non-zero CRC,
and concluded "samples physically traverse the AFMT". That rested on an unverified assumption:
**AFMT_AUDIO_CRC_SOURCE is a 1-bit field (shift 0x8) and no source says whether 0 taps the FIFO
input or the packetized output.** This is the control.

## Result: both taps complete on an audibly-working path, with DIFFERENT CRCs

```
== AFMT audio CRC probe on DIG1 (count=2048, source=0) ==
  CONTROL@0x015988  RESULT@0x0159a0
  amdgpu left CONTROL = 0x00000000 (expected 0x0 -- amdgpu's DCN path never arms it)
  RESULT = 0x7fe22801  ->  CRC_DONE=1  CRC=0x7fe228
  => 2048 samples traversed the tap selected by SOURCE=0 on a path that is AUDIBLY WORKING.


== AFMT audio CRC probe on DIG1 (count=2048, source=1) ==
  CONTROL@0x015988  RESULT@0x0159a0
  amdgpu left CONTROL = 0x00000000 (expected 0x0 -- amdgpu's DCN path never arms it)
  RESULT = 0x525ae001  ->  CRC_DONE=1  CRC=0x525ae0
  => 2048 samples traversed the tap selected by SOURCE=1 on a path that is AUDIBLY WORKING.

```

**What this establishes:** the CRC block is real, both taps are live when audio flows, and they are
genuinely different taps (0x7fe228 vs 0x525ae0). agnos's probe measures *something*.

**What it does NOT establish:** which tap is which. On a working path *both* input and output see
samples, so both completing is expected either way. **The discriminator is running BOTH sources on
agnos's broken path**: if SOURCE=0 completes and SOURCE=1 does not, the fault sits between the taps
and the bisection is proven. If both complete, "samples reach the encoder" stands but says nothing
about egress.
