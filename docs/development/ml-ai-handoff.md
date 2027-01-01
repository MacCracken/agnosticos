# ML/AI Arc — Handoff

> Where the sovereign machine-learning family actually stands, and what the next
> agent should pick up. This is the **entry point** for ML/AI work: read it first,
> then the per-lane planning doc it points at.

| Field | Value |
|-------|-------|
| Status | **Active, no open cycle.** Between 2026-11-04 and 2026-11-12 every ML-family repo except prajna had a P(-1) audit and moved to **Cyrius 6.7.18**, with the dep tags that were current then; prajna followed in its 1.0.3 patch (2026-12-10). Refreshed 2026-12-10. **Reviewed against the field 2026-12-12** → [`planning/ml-landscape-review.md`](ml-landscape-review.md) (built vs open, the gaps the inventory found, what is new since the June scout, a recommended order; its §8, added 2026-12-15, maps six directions beyond the plan around reliability per step). **2026-12-15:** rupantara 0.7.x is complete (0.7.1); attn11 1.18.2 re-folds the modern block onto it and anukūlana 1.7.0 moves onto it; anukūlana 1.8.0 to 1.8.2 then import the llama architecture, with text through akshara 1.3.3. **2026-12-21:** all twelve transformer-path and reference repos are released on **cyrius 6.7.24**, rupantara as 0.8.0 (below). **2026-12-22:** the whole arc was read again and researched, and 25 projects got an updated roadmap, pushed the same day → [Start here, per project](#start-here-per-project-2026-12-22). |
| Owns | orientation + next-step routing for the ML/AI arc. Per-lane design lives in the linked docs, not here. |
| Created | 2026-08-18 |
| Refresh | on any ML/AI release or when a next-step below is taken |

---

## Where the arc stands (paused 2026-12-30)

The maintainer paused the arc here. Nothing is half done: every project changed in it is released with green CI,
and its tree is clean.

- **Next in the order of [`ml-landscape-review.md`](ml-landscape-review.md) §10:** rupantara's head dimension
  (its roadmap's first item; needs an ADR), which lets anukūlana import MiniCPM5 and Qwen3. Then mneme's semantic
  search against hoosh's `/v1/embeddings`. svara's step waits for the maintainer.
- **Independent of that order:** anukūlana's BF16 in GGUF, tyche's logarithm, akshara's long encode, and rosnet's
  packed kernel (it first needs the maintainer's choice between assembly in rosnet and a request to cyrius).
- **Taken up with each repo's next release:** rosnet 1.5.0 in akshara, prajna, tarka and tentib. No bit moves, so
  nothing waits on it.
- **kiran** takes shabdakosh 3.5.0, shabda 3.6.0 and dhvani 2.12.7 together, and can then drop
  `_kiran_speech_begin`.
- **New from kiran (filed 2026-12-30, not yet committed there):** three issues in svara, one each in garjan and naad.
  Two of svara's need the maintainer: the vibrato stands still, which leaves every voice about 4 % too low, and what
  kiran found on the timing and the consonants. The third is speed: a diphthong takes ten times as long as other sounds.
- **Not checked by anyone yet:** the 12,368 new words have not been heard ("She heard nothing and closed her eyes"
  is a good test), and nothing from this stretch has run on AGNOS hardware. That is what the
  [hardware review](#the-hardware-review-wanted-by-the-maintainer) below is for.
- **Cyrius pins stay on 6.7.24 until 6.8.9 is released;** then every project probably moves in one sweep, so that what it turns
  up is repaired before 6.8.x closes, because 6.9 will take little repair work (the maintainer, 2027-01-01). When they move, `cyrius build` takes dead code out by default (6.8.6), and the fault that made 6.7.24 refuse jalwa with
  `CYRIUS_DCE=1` is repaired (6.8.1). So don't work around either one now. jalwa gains most: 6.8 MB of its
  9.4 MB AGNOS program is dead code.
- **How releases went:** the maintainer pre-approved them for this arc once CI is green. API breaks and changes that
  move output bits are asked about first. agnos, zugot and agnosticos are committed by the maintainer.

## The hardware review (wanted by the maintainer)

The maintainer wants a real review on hardware of all the work: the kernel, the desktop, the voice and the ML
programs, not this arc alone (2026-12-30). Everything below has passed its tests on Linux or in QEMU. The last
kernel that ran on archaemenid is agnos 1.57.1 (2026-09-08), and the desktop was last seen there on 2026-08-22.

**When.** After kiran's port to Cyrius and the projects begun beside it (katachi, hada, ayatsuri, tawami), and
**before any cyrius pin moves**, so that a fault it finds cannot come from a new compiler (the maintainer,
2026-12-30). There is no date. On 2026-12-30 kiran had 33 of its 44 phases done.

**Before it**
- agnos, zugot and agnosticos have edits that only the maintainer commits.
- Write the card first, in [`iron-nuc-zen-log.md`](iron-nuc-zen-log.md): for each check, what is expected and what
  would show it wrong. A run stops the agent's session, so the card has to stand alone.
- The agent builds, stages and checks everything on the image: `PUKA_TERMINAL=1 scripts/burn/stage-tools.sh --build`,
  then `scripts/burn/burn-prep.sh`, both in agnos. Without `PUKA_TERMINAL=1` a test program sits where the terminal
  belongs. The maintainer only flashes.
- Stage the newest releases and write their versions on the card. A stale program on the image does not fail, it
  gives an old answer.

**What to run, in this order**

| Part | What to check | Where the steps are |
|---|---|---|
| Kernel | The boot, a warm restart, the GPU lock, waits and threads, the drivers, ZFS, FAT and exFAT, the trial boot, the mouse | agnos `docs/development/roadmap.md`, "Owed on hardware" |
| Desktop, measured | `/bin/gpucopy` first, then where a frame's time goes: 150 ms a frame on 2026-08-22, and far fewer GPU waits since | aethersafha `docs/development/burn-card-next.md` |
| Desktop, by eye | The new look and everything it added: the window list, clock and gauges in the panel, the Leave panel (restart and power off), settle and its themes, what is remembered after a restart, the logo, the launcher with jalwa and Doom, abacus. Watch jalwa: an older note says the desktop could not start a program of 2.5 MB, and jalwa is 9.4 MB. In QEMU it starts on agnos 1.59.1 | No card yet: write one |
| Packages | ark installs the desktop's programs from packages for AGNOS, and the launcher opens them | agnos `scripts/harness/desktop-packages-test.py` does it in QEMU |
| Sound and voice | jalwa plays through the machine's own sound driver. Whether vansh can speak there is open: it has only run under the emulator (mirshi), and AGNOS has no microphone call yet | No card yet: write one |
| ML | A short training run of attn11, tentib, prajna and tarka, and hoosh answering a request. The same run on Linux on this machine should print the same numbers. anukūlana with GPT-2 if the image has room for the model | No card yet: write one |

vansh, anukūlana, attn11, hoosh, jalwa, tentib, prajna and tarka all build for AGNOS (tried 2026-12-30), jalwa
without `CYRIUS_DCE` while the pin is 6.7.24. `stage-tools.sh` puts none of the programs themselves on the image today,
only small GPU tests from tentib and attn11 (`gputern`, `gpuattn`), so they need rows there first, or ark packages.

**On Linux, any day before it:** listen to the new words, and to svara with kiran's finding about the vibrato in mind.

**After it.** Read the whole capture, not only the checks that were asked for: earlier runs found real faults in the
parts nobody asked about. Each fault becomes an issue in the project it belongs to. The result goes into the iron
log, and "not run on hardware" comes out of the documents only for what did run.

## Start here, per project (2026-12-22)

Each line is the first item of that project's own `docs/development/roadmap.md`, which has the approach,
a first step, a test for "done" and the sources. An agent can start from that file alone. What crosses
projects is in [`ml-landscape-review.md`](ml-landscape-review.md) §10.

| Project | First | Then |
|---|---|---|
| hisab | ~~`num_fft`: exchange the inner loops~~ (3.6.1, 2026-12-30: 2.5–2.9×, same bits; 3.6.2 makes exact dot products up to 72× faster) | the DCT / DST crossover, which moves bits (*decision*) |
| rosnet | ~~strided convolution across channels~~ (1.4.3, 2026-12-30: 3–6×, same bits; the backward pass 1.4–5× at stride 1 too) | ~~`linear_bwd`'s dx through a transposed tile~~ (1.4.4: the call 1.5×, same bits); then a packed kernel for `linear_fwd` |
| tyche | a faster logarithm in `rng_normal`, same stream | say what the generator is weak at |
| akshara | encode long texts in safe pieces (about 4×, same ids) | — |
| tula | correct the signing speeds in the texts | shard sets as the normal form for a big model |
| rupantara | ~~logits for the last prompt token only~~ (1.1.0, 2026-12-30: a 128-token prompt at GPT-2-small's sizes 10.6 → 5.0 s, same bits): a head dimension of its own | the output head on several threads |
| anukūlana | ~~prompts without unread logits~~ (1.10.4, 2026-12-30: 69 → 34 ms per GPT-2 prompt token). BF16 in GGUF | SmolLM2-360M and MiniCPM5-2B, then Qwen2.5 / Qwen3 |
| tentib | unpack the 2-bit weights in vector registers | repair the benchmark record |
| amuzesh | a k-means fit from given centers, in a bundle without tyche | — |
| prajna | a hardening audit | how many old examples replay needs |
| vansh | ~~USB microphones~~ (work, 2026-12-30): a repeatable test of the ear | two sung notes |
| shabda | ~~the pronunciation measurement~~ (3.4.0, 2026-12-30: `programs/pronounce.cyr`): regular inflections, worth at most 0.5 % of running words since shabdakosh 3.4.0. ~~An error when the memory runs out~~ (3.5.0, 2026-12-30; kiran can drop its stand-in). ~~No dictionary in memory~~ (3.6.0, 2026-12-30) | an error in place of a crash when svara renders without memory |
| shabdakosh | ~~10,000 more words~~ (3.4.0, 2026-12-30: 12,368 words; 78.5 → 96.0 % of the running words in 31 texts it was not chosen from). ~~A dictionary that needs no loading~~ (3.5.0, 2026-12-30). Nothing is waiting | both are in shabda 3.6.0, dhvani 2.12.7, hoosh 3.0.6 and vansh 0.3.1; kiran has to take them |
| svara | keep the time crossfades take away (*decision*) | turn the hissing consonants down (*decision*) |
| vani | ~~three-byte samples (`S24_3LE`)~~, ~~mixer controls that share a name~~ (both 1.3.6, 2026-12-30): a better default for period and buffer | hardware runs |
| naad | per-sample filter and noise as cheap as the block loops | retire `rust-old/` (*decision*) |
| daimon | cyrius pin, then the vector pass on `iv_dp8` (9 → 1 ms) | the power source on AGNOS |
| mneme | make semantic search work end to end | HTML export through bayan |
| agnosai | delete what cyrius 6.7.24 made unnecessary | — |
| ai-hwaccel | check four toolchain reports again | do not wake a powered-off GPU |
| mabda | check the bundle's formatting in CI | the `trait Backend` (*decision*) |
| avatara | sources for the 38 figures without one | — |
| hadara | show each relation once | refuse a stale lock in CI |
| attn11 | its own roadmap, plus cross-attention as an open item | not researched, see below |
| ifran | its own roadmap, plus: refuse or open signed shard manifests | not researched, see below |

- **attn11, tarka and ifran were not researched.** The safeguards of the model doing the review stopped that part.
  attn11 and ifran each got one entry; tarka's roadmap is as it was.
- **hoosh** has another session's changes in its tree, its roadmap included. What was found for it is
  [at the end of this file](#hoosh--findings-for-its-own-roadmap).

**Waiting for the maintainer**
1. Is hoosh the home of a local embedding model? (Recommended. mneme and daimon would call its `/v1/embeddings`.)
2. svara's timing and consonant levels: both change every spoken sentence, and hoosh carries its own copy of the timing code.
3. garjan and tyche both define `rng_seed`. tyche's name is frozen, so garjan's would have to change. Until then no
   program can link dhvani and tyche together.
4. mneme: `CLAUDE.md` says GPL-3.0-only; `LICENSE`, `README.md` and `cyrius.cyml` say AGPL-3.0.
5. SecureYeoman calls daimon routes that do not exist (`/v1/vector/*`, `/v1/memory/*`, `/v1/screen/*`) and reads a
   field daimon does not send (`chunks`).
6. ~~The CMU dictionary's notice~~: every program that ships its words has it, and so do the zugot recipes of jalwa and hoosh
   (checked 2026-12-30).

---

## The 6.7.24 move (2026-12-21) — released

cyrius 6.7.24 closes the 6.7.x line. Each repo's own CI steps ran in scratch copies at 6.7.18 and at
6.7.24, side by side, before anything was accepted.

- **Released, each tagged on green CI:** tyche 1.2.3, rosnet 1.4.2, akshara 1.3.4, amuzesh 0.3.1,
  prajna 1.0.4, tentib 1.5.2, tarka 1.6.1, attn11 1.19.0, tula 1.13.1, anukūlana 1.10.1, ifran 2.5.2 and
  rupantara 0.8.0. The dep tags moved with the pins: akshara 1.3.3, hisab 3.6.0,
  ganita 1.5.1, sigil 3.14.10, patra 1.17.3, cmdit 1.5.1, and tula 1.13.0 in ifran.
- **x86_64 results do not change:** golden gates, model-file digests, demo output and attn11's
  training checkpoints are identical. So are attn11's hearing features, on hisab 3.6.0's FFT.
- **ifran changes for its user**, from its deps: a new `ifran.db` is `0600`, and `dataset validate`
  fails JSONL lines that break after their first pair (bayan passed them).
- ⚠ **aarch64 results move in their last bits.** cyrius 6.7.21 made aarch64's `f64_exp` more accurate,
  and softmax calls it. It is the only cause: with 6.7.20's `f64_exp` put back, rupantara's and tarka's
  golden gates pass on the old values.
  - **tarka** re-recorded its aarch64 digests, as its ADR 0002 provides for a toolchain bump.
  - **rupantara 0.8.0** is this move: its ADR 0009 makes a pin move that moves bits a **minor release
    with a re-bless**, which the operator approved on 2026-12-21. 2,302 of 14,514 aarch64 golden
    values move, by at most 1.1e-14; x86_64 moves none. Consumers are
    unaffected: they compile rupantara at their own pin.
- **Consumers move with their own next release.** attn11 1.19.2, rupantara 1.1.0 and anukūlana 1.10.4 are on
  rosnet 1.5.0, and attn11 and anukūlana on akshara 1.3.4. The others still declare the earlier tags (akshara 1.3.3,
  rosnet 1.4.1, tyche 1.2.2, tula 1.13.0). attn11 stays on rupantara 1.0.0: it calls neither of 1.1.0's new entries. No library's code changed, so nothing waits on the new ones.
  akshara's `dist/akshara-gpt2.cyr` is regenerated and needs a pin of 6.7.23 or later.
- **Closed in rosnet 1.5.0 (2026-12-30):** rosnet takes `f64_is_finite` from the stdlib's `math`, so the duplicate warning
  is gone and `--strict` builds. It needs cyrius 6.7.21 (the maintainer's decision). attn11 1.19.2 is the first on it;
  the other seven take it with their next release.

## Live state (released versions, 2026-12-22)

Versions are each repo's `VERSION` file, all tagged. Released pins are `6.7.24`, except mabda
(`6.8.0`, out since 2026-12-21) and ai-hwaccel, daimon, avatara and hadara (`6.7.18`). Suite counts are in each repo's
`docs/development/state.md`; they are not copied here because they move every release.

| Repo | Version | Kind | Role |
|------|---------|------|------|
| [attn11](https://github.com/MacCracken/attn11) | **1.19.2** | binary | Transformer reference — trained; sight + hearing lanes; training-science lane since 1.16.0; the modern block since 1.18.0, measured at 1.18.1; its forward re-folded onto rupantara at 1.18.2 (2026-12-15), on its 1.0.0 since 1.19.1 |
| [tarka](https://github.com/MacCracken/tarka) | **1.6.1** | binary | Reasoning / RL reference — DPO·IPO·KTO, ifran ingestion, MCTS + expert iteration (1.6.0) |
| [tentib](https://github.com/MacCracken/tentib) | **1.5.2** | binary + library | Integer-native / ternary (1.58-bit) reference; a library since 1.3.0, served in-process by hoosh since 2.11.0 |
| [prajna](https://github.com/MacCracken/prajna) | **1.0.4** | binary | Meta-learning reference — 2nd-order meta-gradients |
| [anukūlana](https://github.com/MacCracken/anukulana) | **1.10.4** | binary | Type-3 'Pre-Trained' — imports real GPT-2 (safetensors, GGUF incl. quantized), adapts it; text in, text out (`gpt2-text`, since 1.6.2); the llama architecture through both doors (1.8.0), with quantized GGUF, LoRA/QLoRA and persistence (1.8.1), and text for llama through SmolLM2's tokenizer (`llama-text`, 1.8.2); packed 4-bit `convert` (1.9.0) and quantization drift on text (`qgguf --text`, 1.10.0); on rupantara 1.0.0 since 1.10.2; hostile and mis-declared model files refused, and a faster adapter step (1.10.3); prompts read in half the time on rupantara 1.1.0 (1.10.4) |
| [amuzesh](https://github.com/MacCracken/amuzesh) | **0.3.1** | binary + library | Classical / shallow ML — k-means, k-means++, nearest-centroid; `dist/amuzesh.cyr` since 0.3.0 |
| [rosnet](https://github.com/MacCracken/rosnet) | **1.5.0** | library | Dense f64 tensor algebra — the BLAS substrate, plus a mabda GPU profile |
| [tyche](https://github.com/MacCracken/tyche) | **1.2.3** | library | Deterministic statistical PRNG (NOT a CSPRNG) |
| [akshara](https://github.com/MacCracken/akshara) | **1.3.4** | library | Tokenizer — byte vocab + opt-in BPE; a pretrained GPT-2 vocabulary since 1.3.2 (`dist/akshara-gpt2.cyr`), and SmolLM2-style tokenizers since 1.3.3 (2026-12-15) |
| [tula](https://github.com/MacCracken/tula) | **1.13.1** | library | ML weight-file format, sigil-signed header |
| [rupantara](https://github.com/MacCracken/rupantara) | **1.1.0** | library | Transformer FORWARD lib — surface frozen 2026-12-21 (`STABILITY.md`), the llama-class block included; since 1.1.0 (2026-12-30) a prompt computes only its last token's logits |
| [ifran](https://github.com/MacCracken/ifran) | **2.5.2** | binary | Training control plane (CLI) — jobs, store, datasets, sweeps, evals |
| [hoosh](https://github.com/MacCracken/hoosh) | **3.0.6** | service | LLM inference gateway; serves tentib models and speech (svara) in-process; prompt caching on request (2.13.0) |
| [ai-hwaccel](https://github.com/MacCracken/ai-hwaccel) | **2.5.6** | service | GPU detection |
| [mabda](https://github.com/MacCracken/mabda) | **4.5.5** | library | GPU foundation (wgpu-native, native AMD, native NVIDIA) |
| [daimon](https://github.com/MacCracken/daimon) | **2.5.6** | service | Agent orchestrator, MCP tools |
| [avatara](https://github.com/MacCracken/avatara) | **2.17.0** | service | Divine archetype overlay |
| [hadara](https://github.com/MacCracken/hadara) | **1.2.1** | service | Culture modeling |
| [agnosai](https://github.com/MacCracken/agnosai) | **2.8.7** | service | AI-native OS layer |
| [vansh](https://github.com/MacCracken/vansh) | **0.3.1** | binary | Voice shell: hears whistles and hums through a microphone, answers in speech; its ear trains at startup |

**Substrate**: `rosnet` (tensors) + `tyche` (PRNG) + `akshara` (tokenizer) — all
1.0-frozen. Every reference binary sits on those three. `rupantara` (the forward) is frozen
since 1.0.0 too; `amuzesh` still ships a pre-1.0 library bundle.

**Dep tags** moved with the 2026-12-21 releases (above). Checked against published tags. Record of the last catch-up: **anukūlana caught up
in 1.8.3 (2026-12-15)** — and 1.9.0's packed 4-bit `convert` (Q4_0 / Q4_1 on tula's INT4 /
UINT4) uses the new tula: tula 1.13.0 and sigil 3.14.6 on 6.7.18, every output unchanged, and
signed writes and verified loads 2.6–3.8× faster on sigil's SHA-512.

⛔ **Do not re-derive the dependency graph by hand.** Release order is
`tyche → rosnet → akshara → rupantara → {attn11, tentib, prajna, tarka} → anukūlana`.
Several edges carry `path` overrides. Since cyrius 6.7.6 a `path` is opt-in
(`CYRIUS_LOCAL=1` / `--local`), so a default local build compiles the declared tags, the same
graph CI builds; the build's hint line says which it did
([[reference_path_override_disables_the_tag_as_a_test]]).

## What landed — the 2026-11 wave

All of it is in each repo's CHANGELOG; the headlines:

- **A P(-1) audit per repo** (`docs/audit/2026-11-04-audit.md` for tyche and tula,
  `2026-11-09-audit.md` for the other eight ML-family repos), each with the move to 6.7.18.
- **attn11 1.16.0–1.17.1 — training science.** Muon beats default Adam by 4.59 % held-out
  (X046); `--init-std 0.08` is −2.07 % with Adam (X049); the curriculum is a null result
  (X044); Lion (+6.9 %) and schedule-free AdamW (+2.6 %) lose. 1.15.2 fixed a ~1.5 MiB/step
  leak in `--vision` / `--hearing`.
- **tarka 1.4.0–1.6.0** — MCTS with chance nodes and expert iteration (greedy 32.10 → 49.50;
  the distilled prior with MCTS reaches the 54.89 optimum, ADR 0005), and a `--gpu` backend
  that is bit-exact and slower (ADR 0004).
- **tentib 1.2.0–1.5.1** — model files (1.2.0), a library bundle (1.3.0), hoosh 2.11.0 as
  its first consumer (1.3.1), incremental decode (1.4.0), a serving-only load and the
  Raspberry Pi 4 measurement (1.5.0), an internal 2-bit weight store (1.5.1).
- **anukūlana 1.2.0–1.6.1** — `convert` to signed tula at source precision (1.5.0), and
  quantized GGUF import: the legacy block types (1.6.0) and the K-quants (1.6.1), matching
  ggml's own dequantization with 0 of 124,439,808 params differing.
- **tula 1.1.2–1.13.0** — F32/F16/BF16, FP8, INT4/UINT4, a names table, signed metadata,
  streaming atomic signed writes, sharded checkpoints. Still format v1.
- **rupantara 0.5.2–0.6.1** — a golden gate on x86_64 and aarch64, the variable-length
  forward `ru_model_fwd_n`, a long-context scratch without `nh·T·T` probabilities.
- **amuzesh 0.3.0** — `dist/amuzesh.cyr`, a consumable library (123 assertions).
- **ifran 2.5.0–2.5.1** — `[sweep.eval]`, the experiment auto-loop that evaluates each
  sweep combo; aarch64 release binaries.
- **hoosh 2.11.0–2.12.3** — tentib models served in-process (ADR 014); `POST /v1/audio/speech`
  through shabda + svara (2.12.2, ADR 016).

## The 2026-08-18 realign (record)

An ecosystem-wide toolchain + dependency realign. Pins spanned **6.2.11 → 6.5.21**
and moved to **6.5.27**; the 1.0 substrate freeze (tyche / rosnet / akshara, cut in
early July) had **never propagated** — every consumer was still on pre-1.0 tags.
Both axes were brought current that day. Per-repo detail is in each CHANGELOG; the durable
process rules are in [[feedback_dep_tags_are_a_separate_axis_from_pins]].

Five real defects surfaced, all pre-existing and all found because a **baseline ran
before anything changed**:

- **tula** and **anukūlana** were *un-buildable* — 0/5 and 0/9 suites, every file a
  compile error, from a vendored stdlib predating `thread_local_alloc` (cyrius v6.4.65).
- **daimon** was one reachable undefined symbol from bayan's `bayan_json_v_parse_str`
  → `_buf` rename; fixed via bote 3.3.1, which also carries two auth-bypass fixes.
- **ai-hwaccel** asserted 17 backends when `BACKEND_AGNOS_GPU` had made it 18.
- **prajna's suite had never executed.** `cyrius test` runs auto-discovered
  `tests/*.tcyr` and **not** `[build].test`, so 34 FD gates sat dark behind the
  2-assertion `cyrius init` placeholder while CI reported green
  (true then; since cyrius 6.6.17 a bare `cyrius test` runs the `[build].test` entry too). Behind it: an entry that did
  not compile, a reserved-keyword collision (`f64_sin` is now a Cyrius intrinsic), and
  an assertion that was **false at its own schedule**.

## Ready to pick up

Ranked by readiness, not importance. Each says what it needs.

**1 — ~~attn11's hearing lane is x86-only~~ — lifted in 1.19.0 (2026-12-21).** The `[deps.hisab]`
target gate and the guards are gone. On aarch64 (under qemu, not on hardware) the suite, the gradient
check (23/23) and `--hearing` (held-out 1000/1000) pass. cyrius has had the aarch64 sine and cosine since 6.4.16.

**2 — cross-attention: the modality axis's last opener.** Both proofs are green
(sight 1.13.0, hearing 1.14.0) and the substrate is complete — decode (chitra), FFT
(hisab), transformer (rupantara), tokenizer (akshara), conv (rosnet 1.1).
Cross-attention (ASR / fusion) is what remains; neither attn11's nor rupantara's `src/`
has any (checked 2026-12-10). → [`multimodal-substrate.md`](planning/multimodal-substrate.md).
Blocker: none. **Open and still on the plan** (the user, 2026-12-22): attn11's roadmap has it as an item of its own.

**2b — speech recognition: open, not started.** Nothing in the family turns speech into words. It is
the missing half of the talk loop: vansh hears whistles and hums, and its roadmap holds "Words" as a later item that
waits for this. What the review recorded: small recognizers are an encoder with CTC or a transducer, and CTC would sit
on the hearing lane's STFT + mel front end; an end-of-turn model belongs beside it. The talk-loop plan (its M2) opens it in attn11, on top of
cross-attention, item 2. attn11 is a program, so where vansh would take a finished recognizer from is not decided.
Not researched further on 2026-12-22. **Still on the plan** (the user, the same day).
→ [`talk-loop.md`](planning/talk-loop.md). Blocker: item 2, on that route.

**3 — the talk loop: built, and it listens to a microphone (2026-12-22).** It lives in
[`vansh`](https://github.com/MacCracken/vansh), the voice shell the roadmap had already named (the user's call). A
generated sound goes in, a network trained at startup names it, and shabda + svara speak the reply; it was heard on
archaemenid the same day, and 0.1.0 is released. 0.2.0, also 2026-12-22, adds the live microphone: `--listen` holds a
whistled conversation through a headset in an analog socket, and the ear has an answer for "none of these". The user
tried the new ear live: "much better". Open, in order:
- ~~USB microphones~~: the user tried one, and it worked without issue (2026-12-30); a hum, which the headset hardly
  passes on, and a plug pulled while it listens are still untried;
- vansh's own convolution stays where it is. rosnet gets a different kernel, across channels (its first item), because
  vansh's layout is 3 to 15 times slower on one picture at a time. hisab's first item shortens vansh's lesson with no
  change in vansh but the tag;
- the shared code: attn11 and vansh now both carry STFT + mel, a loss and an optimizer, which is the trigger for moving
  the STFT + mel part to a library;
- "heard" is in shabdakosh since 3.4.0 (2026-12-30). vansh 0.3.0, hoosh 3.0.5 and dhvani 2.12.6 have it:
  1.2 % of running words have a wrong sound, 7.4 % before (shabda's `docs/pronunciation.md`).

→ [`talk-loop.md`](planning/talk-loop.md). Blocker: none.

**4 — rupantara to 1.0 (done), and its consumers onto it.** rupantara **0.7.x is complete** (0.7.1,
2026-12-15). It decided everything its freeze will lock:
- the extensible descriptor (ADR 0005);
- public layout names, with the underscore helpers kept as aliases (ADR 0006);
- the allocating entries kept (ADR 0007);
- the GPU path experimental (ADR 0008);
- the reproducibility promise (ADR 0009).

It also runs the llama-class block (RMSNorm, RoPE at any base, SwiGLU, an untied head, QK-norm and
the gate) from its model entries, **ahead of the post-1.0 "architecture breadth" its roadmap had
scheduled.** attn11 re-folded onto 0.7.1 (1.18.2).

**rupantara 1.0.0 is released (2026-12-21).** There were no release candidates, by the maintainer's decision: repairs ship as patches. It froze the surface (`STABILITY.md`, `docs/api.md`) and shipped the re-audit (`rupantara/docs/audit/2026-12-21-audit.md`), whose one MEDIUM was a 64-byte descriptor read past its end. **Both consumers are on it (2026-12-22):** attn11 1.19.1 and anukūlana 1.10.2, every x86_64 output byte-identical to the release before. anukūlana 1.10.2 also closes two older faults a signed file's `cfg` could reach in `gpt2-load`: a bias of 0 crashed it, and `nkv != nh` loaded wrong weights. **Item 4 is complete.** anukūlana's own unblocked 1.x.x work **shipped in 1.10.3** (2026-12-22): hostile and mis-declared model files refused, outputs that would replace an input refused, `convert` says why it failed, and the head-adapter step at about 17.5 ms from 20.5, same bits. What its roadmap still lists waits on another repo, a consumer or a decision. **Unblocked now:**
- **anukūlana 1.7.x** — the move onto 0.7.1 and its public layout names **shipped in 1.7.0**
  (2026-12-15; all 14 real-checkpoint commands identical to 1.6.2). It was rupantara's 1.0
  consumer gate, and 1.10.2 takes 1.0.0: this line is done;
- **anukūlana 1.8.x** — llama import; **its planned bites are done** (1.8.0 to 1.8.2). **1.8.0** (2026-12-15) shipped the HF
  safetensors and GGUF doors (`llama`, `llama-oracle`, `llama-gguf`, `llama-cross`), proven on
  SmolLM2-135M and TinyLlama-1.1B (its untied head, 1.1 B params, 13 GB at peak). Argmax is exact
  at all fixture positions; the forward equals HF's to 6.1e-14 / 1.9e-13 when HF computes in
  float64 throughout; and the two doors give bit-identical params, with the GGUF from llama.cpp's
  own converter. **1.8.1** (2026-12-15) added quantized llama GGUF (`llama-qgguf`), every file
  equal to ggml's own dequantization; LoRA / QLoRA over a llama import (`llama-lora`,
  `llama-qlora`), 8/8 on SmolLM2 and TinyLlama; and persistence (`convert` to a signed tula
  file from either door, `llama-load`), every reload bit-identical. **1.8.2** (2026-12-15)
  added text (1.8.h), closing the planned 1.8.x bites: `llama-text` reads SmolLM2's `tokenizer.json` and reproduces HF's greedy
  continuations of six prompts id for id through both doors. It needs **akshara 1.3.3**
  (`gpt2_tok_encode_digits`, `gpt2_tok_load_partial`, released 2026-12-15). On
  the way: transformers 5.27.1's `AutoTokenizer` drops SmolLM2's `Digits` pre-tokenizer step,
  so both oracles take their ids from HF tokenizers on `tokenizer.json`. The bite plan is in
  anukūlana's `roadmap.md`.

**5 — the murti model-load seam and speculative decoding.** murti is designed Cyrius-native
but has **no repo**: the Rust-era one was deleted 2026-11-10, and the seam is prototyped inside
hoosh — tentib models since 2.11.0, the svara speech provider since 2.12.2. Its first milestone
(load a signed tula file) is not built; hoosh does not depend on tula
→ [`murti.md`](planning/murti.md). Speculative decoding is mapped, not built. attn11 has
reopened, but for training science; self-speculative decoding sits among its parked MTP
follow-ups → [`speculative-decoding.md`](planning/speculative-decoding.md).

**6 — amuzesh's further mechanisms** (logistic-IRLS, GLM / ridge / PCA, GBDT,
Kalman / HMM, naive-Bayes) stay forward-mapped and **second-consumer-triggered** —
do not build them speculatively. amuzesh's own 1.0 also waits on a downstream consumer.
→ [`classical-shallow-ml.md`](planning/classical-shallow-ml.md).

**7 — tentib post-1.0 levers**, user-driven only. Taken so far: hoosh serving
(hoosh 2.11.0, ADR-014); the AGNOS GPU seam (1.0.1, iron); ARM via cyrius's base-NEON
`iv_dp8` (since cyrius 6.4.30) — measured on a Raspberry Pi 4 at 1.5.0, 1,241 tok/s packed
serving at the bench config. Open: sizing a b1.58-shaped model for the Pi 4 (its 1.6.x),
GPU through mabda (its 1.7.x), rotation-PTQ. → [`integer-native-ml.md`](planning/integer-native-ml.md).

**8 — geometric reasoning: to look into, not started** (the user, 2026-12-22). A geometry proof engine: known facts
about a figure go in, and what follows comes out step by step, so that a separate checker can confirm it. It needs no
trained model. The published evidence favours that: rules, algebra and extra points picked by rules of thumb solved 28
of 30 olympiad problems on CPUs, where AlphaGeometry with its trained model solved 25. The checker comes first, because
AlphaGeometry's published proofs contain a step that does not follow. Nothing in the family does this today; hisab only
calculates. Blocker: none, but no consumer either, so do not scaffold or name it yet.
→ [`geometric-reasoning.md`](planning/geometric-reasoning.md).

**Added by the 2026-12-12 review** ([`ml-landscape-review.md`](ml-landscape-review.md) §4, §7 —
the gaps no roadmap holds, each checked in source):

- ~~**akshara cannot load a pretrained vocabulary**~~ — **shipped in akshara 1.3.2** (cut
  2026-12-12, ADR 0002): `src/gpt2.cyr` loads GPT-2's 50,257 tokens and 50,000 merges into its own
  bundle, `dist/akshara-gpt2.cyr`. Its ids equal HF tokenizers, tiktoken and `encoder.py` on a
  2,059-case fixture, on x86_64 and aarch64, and the default bundle is byte-identical. **Wired the same day:**
  anukūlana 1.6.2's `gpt2-text` takes a text prompt and continues it greedily. Its
  `make text-gate` reproduces HF transformers' greedy continuations of four prompts id for id,
  through both doors. ⚠ The staged
  `~/models/gpt2/*.gguf` files carry no `tokenizer.*` metadata, so that wiring needs the HF
  `vocab.json` + `merges.txt` (or a GGUF converted with its tokenizer).
- **The modern block — all five pieces in attn11, measured (1.18.0 + 1.18.1, 2026-12-12).**
  `--norm rms`, `--qk-norm`, `--attn-gate`, `--mlp swiglu` and `--untied-head` are opt-in on
  dense MHA/GQA blocks. Measured at 52 K parameters (attn11 X050–X052): the gate −1.1 % and the
  untied head −2.7 % held-out alone; all five −6.8 % under Adam and −3.4 % under Muon; RMSNorm a
  tie, QK-norm +0.3 %, SwiGLU only with the untied head. The extraction request is filed in both
  repos (`rupantara/docs/development/issues/2026-12-12-attn11-modern-block-forward-leaves.md`).
  Reserving the fields in rupantara's 0.7.x descriptor is what takes llama import off the
  post-1.0 critical path. **Done 2026-12-15:** rupantara 0.6.2 ported the leaves, 0.7.0 added the
  descriptor and model entries, and attn11 re-folded onto 0.7.1. Its `test_rupantara_parity` holds
  rupantara's forward to attn11's `model_forward` in 8 modern configurations, bit for bit, and
  every attn11 output is byte-identical to 1.18.1.
- **Embeddings have three waiting consumers**: mneme has the parts of semantic search and runs none of them; daimon
  scans bag-of-words vectors; hoosh's `/v1/embeddings` only forwards. No approximate index is needed: an exact byte
  scan answers in about 5 ms at 100,000 vectors. First step: mneme against any server with that route. The home of a
  local model is undecided (recommended: hoosh).
- **Speech recognition**: now an entry of its own, 2b above.
- **Decoding is greedy or temperature-only, with no grammar-constrained output** — hoosh 2.14.x
  already holds tentib sampling.
- **tarka's policy is a bigram**, so the 2025–26 RL results (GRPO successors, on-policy
  distillation) have no language-model policy to run on. The seam is unplanned.

## Carry-forward debt — the honest negatives

- ⚠ **prajna's `main.cyr` demo is the proof-of-record for M1–M5, not its test suite.**
  The in-test M2.c.2 copy ran a materially weaker schedule than the demo that proved
  the milestone and its assertion was simply false at that budget; it is now realigned
  to the demo verbatim, with a comment requiring the two to stay in lockstep. A control
  build with the original `f64_sin` polyfill fails it identically, so the pin bump is
  exonerated — but **any future divergence between those two schedules re-opens this**.
- ⚠ **agnosai's thin-sigil selection is written up but not applied**, deliberately left
  for that repo's own agent. Its `[deps.sigil]` still takes `dist/sigil.cyr` (its
  `cyrius.cyml` at 2.6.1), so the tag stays coupled to the toolchain fold. The 2026-08-18
  write-up's eight modules are one short — `sha256_hex` lives in `src/hex.cyr`, so the
  working set is nine.
- **Closed since 2026-08-18:** `rosnet`'s GPU bundle self-validates again — `cyrius distlib gpu`
  succeeds since rosnet 1.1.3 (the gpu sidecar pulls in `mabda`, `math` and `ganita`); `samay`
  calls `bayan_json_v_parse_buf` since 1.0.2 (2026-08-29). The note that agnosai's cleanliness
  gate could not be reproduced locally (patra 1.13.0 vs 1.13.1) is dropped: libro now declares
  patra 1.16.6, and the mismatch has not been re-checked.

## Traps this arc has already paid for

- **A green `cyrius test` proves nothing until you check the assertion COUNT** against
  what the repo's own docs claim. prajna reported `2 passed` for months.
- **Bare `cyrius build` does not read `[build].entry`** — it prints usage and exits 0.
  Build each entry explicitly after any pin or dep bump.
- **Verify a dep bump by the vendored `# Version:` header moving**, plus the
  `cyrius.lock` content hash matching the file on disk — never by a green build
  ([[reference_stale_vendored_lib_masks_stdlib_fix]]).
- **Take a baseline before touching anything.** Three repos were already red at their
  old pins; attributing those to a bump would have been wrong in both directions.

## hoosh — findings for its own roadmap

Move these into hoosh's roadmap when its tree is free, then delete this section.

Read against hoosh 2.14.1 (cyrius 6.7.24) on 2026-12-22. Another session is changing hoosh, so this names functions, not lines, and nothing in its repo was touched.

**Do next: carry a JSON schema (`response_format`) to each provider.** A chat request that asks for JSON is answered as if it had not: hoosh writes each provider's body field by field and reads `response_format` only for speech. agnosai is waiting: it puts a task's schema in the prompt and pays up to two more calls when the answer does not fit.
- *Approach.* The path `tool_choice` took: a pointer and a length in the generation options (`gen_set_tool_choice`, `types.cyr`), read from the top level of the body. Read it outside the test for tools in `handlers.cyr`, because `tool_choice` is only read when there are tools. Then per provider:

| Provider | Where it goes |
|---|---|
| OpenAI and servers shaped like it, chat completions | `response_format`, unchanged |
| OpenAI `/v1/responses` (`_build_responses_body_a`) | `text.format`, with `type`, `name`, `strict`, `schema` side by side |
| Ollama | `format`: the schema, or `"json"` |
| Anthropic | `output_config.format`, in the same `output_config` object `catalog.cyr` writes for the effort level |
| Gemini | `generationConfig.responseFormat.text`, with the MIME type and the schema |
| tentib; and Anthropic for plain "any JSON" | 400 that names the field, since neither can do it |

- *What to watch.* The semantic cache scopes an entry by caller and model only (`_sem_scope`), so two requests that differ in their schema could share an answer: add the format, or skip that cache when one is given. The exact cache keys on the whole body and is safe. Anthropic refuses an object schema without `additionalProperties: false`, and its rare stop reason `schema_enforcement_failed` needs a row in `outcome.cyr`; a changed schema also empties its prompt cache. The `anthropic` provider kind also serves other vendors' servers, which may not know the field. A 400 where a 200 came before is visible to clients: say so in the CHANGELOG, as 2.13.2 did for images.
- *First step.* OpenAI chat completions and Ollama, buffered and streamed, with the 400 for tentib.
- *Done when* a test compares the exact upstream body for every row above, plain and streamed; one Anthropic request with an effort level and a schema has exactly one `output_config`; and two requests that differ only in their schema never share an answer.
- *Sources.* [Anthropic](https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md), [Ollama](https://docs.ollama.com/capabilities/structured-outputs), [Gemini](https://aistudio.google.com/docs/structured-output?generate-content=true).

**Waiting: hoosh as the home of a local embedding model.** `/v1/embeddings` only forwards today. A small sentence model would be hoosh's third local provider, after tentib (text) and svara (speech). It waits for four things, in this order: mneme's semantic search working against a remote server (its roadmap's first item), the WordPiece tokenizer in akshara, an encoder that attends in both directions in rupantara, and the import in anukulana.
- *Who asks.* mneme; daimon would use it when hoosh is running; SecureYeoman already calls the route.
- *Model.* mdbr-leaf-ir (Apache-2.0, 22.6 million parameters, 90 MB, 6 layers, 384 numbers inside and 768 out). It scores 53.55 nDCG@10 on the BEIR search sets, against 41.95 for all-MiniLM-L6-v2 and 41.14 for BM25 ([card](https://huggingface.co/MongoDB/mdbr-leaf-ir), [paper](https://arxiv.org/html/2509.12539v1)). It wants a fixed sentence before a question and none before a passage. OpenAI's request cannot say which one a text is, so the caller adds it.
- *Cost, worked out and not measured.* At 3 billion multiply-adds a second in f64: about 1 s for a passage of 256 tokens, about 30 ms for a question of 8. Fine for questions; slow for indexing a large vault.
- *rupantara lacks* whole-sequence attention with padding, normalisation after the layer, the embedding norm and token types, exact GELU, mean pooling and the last linear layer.
- *A smaller first stop.* MinishLab's blink-8M is a table lookup with no forward pass: MIT, 30,000 rows of 256, 30.7 MB, WordPiece. MTEB retrieval 38.86, against 42.92 for MiniLM and 31.22 for potion-base-8M, which it replaces ([table](https://raw.githubusercontent.com/MinishLab/model2vec/main/results/README.md)). It needs only akshara's part.
- *Done when* 100 fixed texts agree with the reference to a cosine of 0.9999, prefix included, and mneme's recall at 10 equals what it gets from Ollama with the same weights.
- *Not this:* a separate embeddings repo, or Qwen3-Embedding-0.6B, whose 28 layers are too slow in f64 to index with.

**Waiting: hold tentib's own output to a grammar.** For each token, set to nothing the choices that would break the JSON, before `tnt_pick` and before the greedy path, which does not go through it (`tentib_local.cyr`); at most 256 choices, so it is cheap ([XGrammar](https://arxiv.org/abs/2411.15100) shows how it is done at full size). It waits for a tentib model with a token table, a window of several hundred tokens, and answers worth constraining. Until then a schema on that route is a 400.

**Waiting: reuse the work done on a shared prompt prefix for local models** ([RadixAttention](https://arxiv.org/abs/2312.07104)). It waits for tentib to offer a handle per model and for longer windows; at today's window there is nothing to save.

**Corrections to hoosh's own roadmap and state file.**
- The 2-bit store waits "until cyrius has a vector byte shuffle". It has one since 6.7.22 (`iv_tbl8`, needs SSSE3). It now waits only for tentib to write the fast kernel and a public way to load it.
- "Fields hoosh does not carry" leaves out `response_format`. `stop`, `seed`, `logprobs` and `logit_bias` are not read on chat either.
- "Layout-dependent string costs" waits on nothing any more: the version string is fixed in cyrius 6.7.20 and `strlen` in 6.7.21. Run its three benchmark rows again, then delete it.
- "Drop the copied crossfade and plan" (`spk_plan_events_a` and the `spk_xf_*` functions in `svara_local.cyr`) should name svara's timing fix. hoosh does not get svara's fixes through the copy, and its tests pin the two equal.
- `state.md` still carries the 2.6.5 section and "Active cycle: v2.5.x arc: COMPLETE". Both are history.
- Say in one line that hoosh is the home of embeddings, so that daimon and mneme have something to point at.

## Pointers

Per-lane design → [`multimodal-substrate.md`](planning/multimodal-substrate.md) ·
[`type3-weight-import.md`](planning/type3-weight-import.md) ·
[`integer-native-ml.md`](planning/integer-native-ml.md) ·
[`classical-shallow-ml.md`](planning/classical-shallow-ml.md) ·
[`self-improvement-lane.md`](planning/self-improvement-lane.md) ·
[`talk-loop.md`](planning/talk-loop.md) · [`murti.md`](planning/murti.md) ·
[`speculative-decoding.md`](planning/speculative-decoding.md) ·
[`generative-paradigms.md`](planning/generative-paradigms.md) ·
[`tarka-preference-rlhf-extensions.md`](planning/tarka-preference-rlhf-extensions.md) ·
[`ml-product-mining.md`](planning/ml-product-mining.md) (the 2026-06-25 review) ·
[`ml-landscape-review.md`](ml-landscape-review.md) (the 2026-12-12 review).
Registries → [libs](../applications/libs/README.md) ·
[binaries](../applications/binaries.md) · [shared-crates](planning/shared-crates.md).
Per-repo truth → that repo's `docs/development/state.md` + `CHANGELOG.md`.
