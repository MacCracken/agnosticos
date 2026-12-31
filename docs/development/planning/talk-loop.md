# The Talk Loop — hear → decide → speak

> Forward design for the interactive voice loop the hearing proof opened
> ("actual talking back and forth" — user, 2026-07-07). Companion to
> [`multimodal-substrate.md`](multimodal-substrate.md) (which owns the modality
> *substrate*; this doc owns the *loop* that consumes it).

| Field | Value |
|-------|-------|
| Status | **The loop without a microphone is built (2026-12-22), in [`vansh`](https://github.com/MacCracken/vansh)** (0.1.0, released the same day). It makes one of four sounds, recognises it with a network it trains in about 3.5 s at startup, and answers in words through shabda + svara. Its check exits non-zero when a reply does not match the sound. Heard by ear on archaemenid the same day, over HDMI. **The live microphone followed (0.2.0, released 2026-12-22):** `vansh --listen` holds a whistled conversation through a headset in archaemenid's front socket, and has a fifth answer, "none of these". USB microphones are a separate, later job (the user's call), and hums are too faint through that headset to be noticed. Opened 2026-07-07, the day the hearing proof shipped as attn11 1.14.0. |
| Owns | the end-to-end voice interaction loop: capture → hear → decide → synthesize → play |
| Trigger | the hearing proof (attn11 1.14.0) — both modality proofs green |
| Roadmap | feeds Post-Beta Phase 18 (immersive communication); demo-gated, not on the beta critical paths |
| Created | 2026-07-07 |

---

## The reframe — more of this exists than it appears

Every stage of the loop already ships; the loop itself is *wiring*, not new
substrate:

| Stage | Owner | State (verified 2026-07-07; versions refreshed 2026-12-10) |
|-------|-------|------------------------------|
| **Capture** (mic → PCM) | **vani 1.3.1** | `src/capture.cyr` — a real capture path (`vani_open_capture`, XRUN recovery). **Linux only** — the agnos `snd_*` band (#64–69) is output-only today; mic input on agnos = a future kernel syscall item (file with agnos when M-agnos triggers). |
| **Hear** (PCM → keyword) | **attn11** (lane shipped 1.14.0; 1.17.1 as of 2026-11-09) | the hearing lane: Hann STFT (hisab `num_fft`) → 16-band mel → CNN, held-out 1000/1000 on 4 synthetic classes. 5,348 params — trains in seconds, so M0 can retrain at startup (persistence is an optimization, not a gate). |
| **Decide** (keyword → response) | the demo (M0–M2), an LM later (M3) | M0 = a table (class → reply). M3 = attn11's LM / a hoosh-served model. |
| **Speak** (tones) (response → PCM) | **naad 2.3.5 / goonj 2.3.2** | DSP synthesis (naad's sine oscillator is *iron-validated on agnos* — `naadex`→88, kernel FP arc). Distinct tones/jingles/patterns per reply are the M0–M2 voice. |
| **Speak** (words) (text → PCM) | **shabda 3.2.0 + svara 3.14.0**, served by **hoosh** | shabda is grapheme→phoneme (dictionary through shabdakosh, letter-to-sound rules as fallback, prosody); svara is formant synthesis. hoosh 2.12.2 renders `POST /v1/audio/speech` in its own process through them (hoosh ADR-016; hoosh pins shabda 3.1.1 / svara 3.6.3). Written 2026-07-07 as out of scope until much later — it now exists, a candidate mouth for M3. |
| **Play** (PCM → speaker) | **vani 1.3.1** | playback proven on Linux AND agnos (the 1.52.x audio arc — DOOM with sound on iron; vanitone/play_tone QEMU-proven). |

The sibling discipline holds: attn11 stays the *reference* (ear); vani/naad stay
libs; **the loop is a consumer app** — which is exactly why it does not live in
any of them (§ Homing).

## Milestones

- **M0 — the closed loop, no mic** (**built 2026-12-22 in vansh**, with words from shabda + svara where this says naad tones): synthesize or load a
  keyword waveform in-process → attn11-pattern classifier (retrained at startup,
  seconds) → reply table → naad-synthesized response → vani playback. Proves the
  full chain end-to-end on Linux; the demo's self-check is "the reply matches
  the keyword class" (exit non-zero otherwise — the quickstart pattern).
- **M1 — live mic** (= *actually talking to it*; **working 2026-12-22 in vansh 0.2.0**, for a microphone in
  an analog socket; USB is still to do): vani capture → a gate that compares each pitch with the room's own → the whole
  sound, whatever its length → classify, or "none of these" → reply. A gate on loudness alone was tried first and missed
  many whistles.
- **M2 — cross-attention / ASR** (the attn11 architectural gate, per
  multimodal-substrate.md): K/V from the audio encoder, Q from the text decoder —
  real speech-to-text at reference scale, replacing the keyword table's ear.
  Opens in attn11 (no homing question); also buys multimodal *fusion*.
- **M3 — an LM in the loop + agnos**: attn11's LM (or hoosh serving a model —
  incl. tentib's ternary via `tx_fwd_packed`) between ear and mouth, with spoken
  replies available through hoosh's speech endpoint (shabda + svara, 2.12.2); the agnos
  port gated on a kernel **mic-capture** syscall band (the input mirror of
  `snd_*` #64–69 — file as an agnos issue when this triggers).

## Homing (decided: vansh)

**Decided by the user 2026-12-22: `vansh`**, the voice assistant shell the roadmap already named
([`roadmap.md`](roadmap.md) § Voice Assistant Shell). It is a program of its own that joins the libraries:
rosnet + tyche + hisab to hear, shabda + svara to speak, vani to play.

The classifier seam: vansh follows the recipe published in attn11's source and trains at startup on rosnet, so attn11
did not change and there is no weight file. A `--hearing-save/--load` pair, or a tula file, stays an option if startup
time matters. The standing extraction trigger (a second consumer of STFT+mel) has fired: the STFT+mel glue is now in
attn11 and in vansh, and moves toward hisab/abaco per multimodal-substrate.md. That is open.

**Rejected homes:** inside attn11 (drags vani/naad deps into the ML reference's
manifest); inside hoosh (it's the LLM gateway — right home for M3's serving leg,
wrong one for a modality demo); inside vani/naad (libs stay libs).

## References

- multimodal-substrate.md § Hearing (the frontend + ASR shape; Whisper/AST refs)
- attn11 `src/hearing.cyr` (the ear), vani `src/capture.cyr` + `src/playback.cyr`
  (the mouth's I/O), naad (the voice)
- agnos CHANGELOG [1.52.x] (audio output on iron) + [1.53.x] (ring-3 FP — the
  on-agnos inference gate, already landed)
