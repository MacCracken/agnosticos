# ML/AI Landscape Review — what is built, what is open, what the field did since June

> Record of the **2026-12-12** review of the sovereign-ML arc: one inventory read across the ML
> repos, plus five web-research tracks covering mid-2025 → December 2026 (sequence architectures ·
> training and post-training · efficiency, quantization and inference · generative, multimodal and
> speech · trust, retrieval, agents and classical ML). It refreshes the **Further Horizons** scout in
> [`generative-paradigms.md`](planning/generative-paradigms.md) (2026-06-15) and reads against
> [`ml-ai-handoff.md`](ml-ai-handoff.md), which stays the live entry point.

| Field | Value |
|-------|-------|
| Updated | 2026-12-22: §10, a second look per project; it overrules five lines above it, each marked. 2026-12-15: §8, directions beyond the plan (the reliability-per-step thesis). |
| Status | **Review record + forward map.** Nothing here is scheduled or scaffolded; the lane docs and each repo's roadmap own the work. Names for anything new stay deferred ([[feedback_naming_lanes]]); extraction stays second-consumer-triggered. |
| Created | 2026-12-12 |
| Method | Inventory: CHANGELOG + roadmap + state of 20 ML-family repos, with `src/` greps where a doc was ambiguous. Research: five parallel tracks, primary sources first (arXiv abstract pages, lab reports, model cards, llama.cpp merged PRs). |
| Source quality | Every research track ran out of search budget partway. Items marked **(secondary)** rest on one secondary source and were not checked against a model card — this covers most **H2-2026 model releases** named below. Items marked **(self-reported)** are a lab's own numbers. arXiv IDs are given so each claim can be re-checked. |

---

## 1. The short version

1. **The family is broader than its planning map says.** tarka has had PPO, GRPO, GAE, a
   Bradley-Terry reward model and a process reward model since 0.3.0–0.4.0; attn11 has GQA/MQA,
   MLA with a latent cache, RoPE, a top-2 MoE, gated linear attention, a selective SSM, any-mixer
   hybrids, MTP heads and a masked-diffusion objective. `generative-paradigms.md` still lists GRPO
   as research-watch.
2. **Interoperability stops at GPT-2, and at its weights only.** anukūlana imports GPT-2 through
   safetensors and GGUF bit-exactly, but akshara cannot load a pretrained vocabulary, so **no
   imported model can read or write text**. The transformer path (attn11, rupantara) has no
   RMSNorm, SwiGLU, QK-norm or gated attention — the block every 2025–26 model is built from. Only
   tentib has RMSNorm, inside its ternary model.
3. **The second-consumer trigger has fired for embeddings + a vector index.** mneme's local
   embedder is a stub (`mneme_search_embedder_open` always returns 0) and its roadmap's item #1 is an
   HNSW index; daimon runs a brute-force cosine scan over bag-of-words vectors; hoosh's
   `/v1/embeddings` only proxies. Three consumers, no sovereign encoder, no ANN index.
4. **Speech is half-built.** Synthesis exists (shabda G2P + svara formant synthesis, served by
   hoosh); recognition does not exist anywhere. The field now has tiny CPU-class neural models for
   every stage of a voice loop (§5.H).
5. **The field moved on five fronts the June map does not cover:** sparse attention + fine-grained
   MoE as the frontier default; a new residual-stream axis (mHC, Attention Residuals); one-step
   generators (MeanFlow, Drifting Models); GRPO's successors plus on-policy distillation; and new
   low-bit formats (MXFP4, NVFP4, FP8, 1- and 2-bit GGUF types) with lookup-table CPU kernels.

---

## 2. What is built — by capability

Versions are where the capability landed; live versions are in the handoff table.

| Capability | Where | Notes |
|---|---|---|
| Attention variants | attn11 0.7.0–1.4.4 | MHA/GQA/MQA (`--kv-heads`), MLA + latent-cache decode (1.2.0–1.2.1), gated linear attention with a fixed per-head decay (1.4.0), per-layer and any-mixer hybrids (1.4.3–1.4.4) |
| State-space block | attn11 1.4.2 | Diagonal selective SSM ("Mamba-lite"), BPTT hand-derived and FD-gated; not S4, not full Mamba |
| MoE | attn11 1.3.0 | Top-2 router + Switch load-balance aux loss (X009) |
| Positions | attn11 1.2.2–1.2.3 | Learned, coupled RoPE, decoupled RoPE for MLA |
| Norm / activation | attn11, rupantara; tentib | attn11 and rupantara: **LayerNorm + GELU only**. tentib: `rmsnorm_fwd` / `rmsnorm_bwd` (`src/layers.cyr`) + GELU |
| Multi-token prediction | attn11 1.10.1 | Parallel heads; **X043: hurts at 52 K params** (+2.5 % / +1.9 %) |
| Diffusion LM objective | attn11 1.5.0 | Masked char diffusion; **X015: AR wins decisively at toy scale** |
| Optimizers | attn11 1.17.x | Adam (no weight decay), Muon (X046: −4.59 %), Lion and schedule-free AdamW (both lose), init-std (−2.07 %) |
| RL / preference | tarka 0.2.0–1.6.0 | REINFORCE, PPO, GRPO, GAE, BT reward model, PRM, self-consistency, best-of-N, PRM beam search, DPO/IPO/KTO, KL-to-reference, MCTS (PUCT, chance nodes), expert iteration |
| Meta / continual | prajna 1.0.x | 2nd-order MAML (R-operator), learned optimizers (BPTT), text few-shot, replay (works), EWC (honest negative) |
| Ternary / integer | tentib 1.5.1 | b1.58 via STE, int8 activations, matmul-free inference bit-identical to f64, `iv_dp8` SIMD, 2-bit internal store, Pi 4 measured |
| Weight format | tula 1.13.0 | F64…BOOL, FP8 E4M3/E5M2, INT4/UINT4, NF4, ternary; signed header and metadata; sharded; streaming atomic writes |
| Foreign import | anukūlana 1.6.1 | GPT-2-small via safetensors + GGUF (F32/F16, Q4_0–Q8_0, Q2_K–Q6_K, 0 of 124,439,808 params differing from ggml); LoRA head adapter; QLoRA/NF4 |
| Transformer forward lib | rupantara 0.6.1 | GPT-2-shaped; variable-length forward; KV-cache decode; rejects RoPE |
| Tokenizer | akshara 1.3.1 | Own byte-level BPE (≤ 512 merges); **cannot load a pretrained vocabulary** |
| Vision / hearing | attn11 1.13.0 / 1.14.0 | Small CNN on rosnet conv2d; Hann STFT + mel → the same CNN; hearing is x86-only by attn11's own gate |
| Speech synthesis | shabda 3.2.0 + svara 3.14.0 | Rule/dictionary G2P + formant synthesis; hoosh `POST /v1/audio/speech` |
| Classical | amuzesh 0.3.0 | k-means, k-means++, nearest-centroid |
| Control plane | ifran 2.5.1 | Jobs, signed model store, content-addressed datasets, sweeps with `[sweep.eval]`, preference export |
| Serving | hoosh 2.12.3 | In-process: tentib models + svara speech only; everything else proxied (19 provider types); MCP tool calls through bote |
| GPU | rosnet, tarka, tentib, rupantara | **Bit-exact oracle, not a speedup**: every measured GPU path is slower than the CPU (X032, X039, X042; tarka 5–20×) |

**Not built anywhere** (checked by grep, 2026-12-12): SwiGLU, QK-norm,
gated attention, sliding-window or sparse attention, cross-attention, speculative decoding, a
sampler beyond temperature, grammar-constrained decoding, a transformer policy in tarka, an
encoder/embedding model, an ANN index, speech recognition, i-quant or FP4 GGUF import, a GPU path
that is faster than the CPU.

---

## 3. What is open on existing roadmaps

The handoff's ranked list stands — the hearing lane's aarch64 gate, cross-attention, the talk loop
(blocked on an operator homing decision), rupantara 0.7.x → 1.0, the murti seam + speculative
decoding, amuzesh's further mechanisms, tentib's post-1.0 levers. Named next milestones per repo:

| Repo | Next |
|---|---|
| attn11 | Training dynamics #1 (WSD/trapezoid schedule, batch size, Muon follow-ups) → #2 architecture variants (sliding window, SwiGLU, untied head, depth vs width) → #4 VAR. Parked MTP follow-ups include self-speculative decoding. |
| rupantara | 0.7.x API shape (descriptor, helper names, `_s` entries, GPU placement, reproducibility) → 0.8.x freeze candidate → 1.0.0. RoPE / RMSNorm / SwiGLU / untied head are **post-1.0**. 0.7.x has not started. |
| anukūlana | 1.7.x onto rupantara 1.0; 1.8.x llama-architecture import (waits on rupantara's post-1.0 breadth); text in/out waits on akshara. |
| tentib | 1.6.x a b1.58-sized model for the Pi 4; 1.7.x GPU kernels through mabda. |
| tarka | Two-player MCTS, a GPU path that pays, an aggregated reward-model backward. |
| ifran | 2.6.x bote-MCP interface + a structured benchmark harness (blocked on a serving path). |
| hoosh | 2.13.x accounting; 2.14.x sampling on tentib routes, the Responses API, multimodal content parts. |
| amuzesh | 1.0 needs a frozen API and one green downstream consumer; none depends on it yet. |

⚠ **The critical path to a usable imported model is serial and long:** rupantara 0.7.x → 0.8.x → 1.0
→ post-1.0 breadth → anukūlana 1.8.x llama import, with akshara's pretrained vocabulary off to the
side. §4 and §7 propose moving the block-level work earlier.

---

## 4. Gaps the inventory found — on no roadmap, or under-weighted

**4.1 Pretrained tokenizer loading.** akshara's 512-merge, process-global BPE cannot load GPT-2's
`vocab.json` + `merges.txt` (50,000 merges), let alone SentencePiece or tiktoken vocabularies for
llama-class models. anukūlana's roadmap records "text in, text out — gated on akshara" and lists it as
an akshara 1.x item, but it is not scheduled. **Every import result so far is logits-only.** This
is the cheapest high-value item on the arc: no new math, a format reader plus larger caps.

**4.2 The modern block.** RMSNorm, SwiGLU, QK-norm, gated attention (a per-head sigmoid on the
attention output — NeurIPS 2025 best paper, now near-universal) and an untied head. None exists in
attn11 or rupantara; RMSNorm alone exists in tentib (`src/layers.cyr`, forward + backward), so it
is a port, not new math. attn11 parks them under #2; rupantara schedules them after its 1.0; anukūlana's
llama import waits on that. Each is a few lines and FD-gateable. **Landing them in attn11 #2 first
(proven) and carrying them into rupantara's 0.7.x descriptor decision** would take them off the
post-1.0 critical path without loosening rupantara's freeze discipline.

**4.3 Embeddings + a vector index — the trigger has fired.**
- mneme: embedder stub, `EMBEDDING_DIM = 384` reserved for all-MiniLM-L6-v2, brute-force cosine
  store, **HNSW is roadmap item #1** (`mneme/docs/development/roadmap.md`).
- daimon: brute-force cosine `vindex`, bag-of-words RAG embedding, a word-vector file index.
- hoosh: `/v1/embeddings` proxies to providers; an opt-in semantic cache keyed on embeddings.

What a sovereign answer needs: a bidirectional encoder forward + mean pooling (rupantara-shaped),
import of a small open embedder (**EmbeddingGemma 308 M**, Sep 2025, [2509.20354](https://arxiv.org/abs/2509.20354);
**Qwen3-Embedding 0.6 B**, Jun 2025, [2506.05176](https://arxiv.org/abs/2506.05176); Microsoft's
ternary **BitNet-embedding 0.6 B / 270 M**, Jul 2026 (secondary) — the import is anukūlana's, then rupantara's
and akshara's, not tentib's: §10),
int8 / binary embedding quantization with rescoring, and an HNSW index. The 2026 evidence for a
single-box stack: BM25 or inference-free learned-sparse retrieval as a first stage, a small int8
dense embedder, a small reranker, and **routing between retrievers rather than fusing their scores**
(fusing SPLADE with dense scores hurt 14–41 % of queries). The **LIMIT** result ([2508.21038](https://arxiv.org/abs/2508.21038))
bounds what single-vector embeddings can retrieve, so keep a sparse or multi-vector leg. ⚠ **Home is
open** — `generative-paradigms.md` calls the ANN index "the missing piece atop patra's B+tree" and
`software-port-path.md` defers a retrieval lane behind it; this review does not decide the home.

**4.4 Speech recognition.** No ASR engine exists (talk-loop.md, hoosh roadmap, and a Whisper provider
type with no `/v1/audio/transcriptions` route). The multimodal map routes ASR through cross-attention
(seq2seq), but the 2026 edge models are **encoder + CTC or transducer**, not seq2seq: Moonshine v2
(Feb 2026, 34 M "Tiny", sliding-window encoder with no positional embedding,
[2602.12241](https://arxiv.org/abs/2602.12241)); Parakeet TDT (transducer). **CTC is the smallest
new gradient that gives a real ASR** — a forward-backward pass over the alignment lattice, FD-gateable
— and it sits directly on the hearing lane's STFT + mel frontend. Cross-attention stays needed for
fusion.

**4.5 Sampling and constrained decoding.** attn11 has greedy + temperature, rupantara `ru_argmax`
only, and hoosh's tentib route is greedy. hoosh 2.14.x already plans sampling for tentib routes.
Grammar-constrained decoding (a grammar compiled to a pushdown automaton, precomputed token masks;
XGrammar is the default backend in vLLM, SGLang and TensorRT-LLM) is absent and is expected of any
OpenAI-compatible gateway that offers JSON output or tool calls. No ML math.

**4.6 RL on a language-model policy.** tarka's policy is a deliberately minimal neural bigram. Every
2025–26 RL result worth reproducing (§5.C) — and the self-improvement lane's flywheel — needs a
transformer policy. The seam (tarka consuming rupantara's forward, or attn11's) is unplanned.

**4.7 LoRA scope.** anukūlana's LoRA is a head adapter by operator decision (2026-07-04, "M3's
adaptation proof"). For when per-layer adapters reopen: *LoRA Without Regret* (Thinking Machines,
Sep 2025) finds LoRA matches full fine-tuning only when it covers the **MLP** layers, with ~10× the
full-fine-tune learning rate, and that it works for policy-gradient RL even at rank 1. Information,
not a reversal.

**4.8 GPU as a speedup.** Out of this arc's scope (mabda / rosnet own it), but every GPU-gated item
below — diffusion at any size, Type 3 at scale, the GPU half of tentib — inherits it.

---

## 5. What the field did — new and unmapped, by lane

Priority: **Candidate** = worth a reference cut when its lane next moves · **Watch** = record,
re-check at the next review · **Skip** = recorded so it is not re-researched.

### 5.A Transformer core (attn11 → rupantara)

| Item | When / source | What it adds | Evidence | Priority |
|---|---|---|---|---|
| **Gated attention + QK-norm** | May 2025, [2505.06708](https://arxiv.org/abs/2505.06708) | Elementwise sigmoid gate on each head's output; removes attention sinks and massive activations, fewer loss spikes | 30+ variants on 3.5 T tokens; Qwen3-Next / 3.5 | **Candidate** (with §4.2) |
| **Fine-grained MoE, aux-loss-free balancing** | DeepSeek-V3 line; LatentMoE Jan 2026, [2601.18089](https://arxiv.org/abs/2601.18089) | Sigmoid router; per-expert bias updated outside the gradient; shared experts; routing in a ~d/4 latent | Every 2026 frontier open MoE | **Candidate** — successor to attn11's Switch MoE |
| **DSA indexer sparse attention** | Sep–Dec 2025, [2512.02556](https://arxiv.org/abs/2512.02556) | A small "lightning indexer" scores past tokens, top-k gather, indexer trained by KL to dense attention | DeepSeek-V3.2/V4, GLM-5 ([2602.15763](https://arxiv.org/abs/2602.15763)); NSA/MoBA superseded | **Candidate** — the 2026 convergence point |
| **mHC** | Dec 2025, [2512.24880](https://arxiv.org/abs/2512.24880) | n residual streams; mixing matrix projected doubly-stochastic by unrolled Sinkhorn | DeepSeek-V4 | **Candidate** — backprop through Sinkhorn is a genuinely new FD-gate subject |
| **Attention Residuals** | Mar 2026, [2603.15031](https://arxiv.org/abs/2603.15031) | Each layer's input is a softmax over earlier layer outputs | Modest gains, ~4 % cost; Kimi K3 (secondary) | Watch |
| **Gated DeltaNet / KDA** | Qwen3-Next Sep 2025; Kimi Linear Oct 2025, [2510.26692](https://arxiv.org/abs/2510.26692) | Delta-rule recurrence `S ← αS(I−βkkᵀ) + βvkᵀ`; KDA makes α per-channel | The dominant linear mixer in production hybrids (Qwen3.5 small models: 3 GDN : 1 gated attention) | **Candidate** — promotes the mapped DeltaNet family; attn11's linear attention is fixed-decay, not delta-rule |
| **Mamba-3** | Mar 2026, [2603.15569](https://arxiv.org/abs/2603.15569) | Trapezoidal discretization, complex (rotary) state that solves parity, MIMO | ICLR'26 oral; little adoption | Watch — cheap upgrade of attn11's SSM |
| **TRM** | Oct 2025, [2510.04871](https://arxiv.org/abs/2510.04871) | 7 M 2-layer net recursed on latent + answer; gradient through the last recursion only; deep supervision; learned halting | ARC-AGI-1 45 %; critique [2512.11847](https://arxiv.org/abs/2512.11847): most accuracy at step 1, collapses without the puzzle ID | **Candidate** — toy-native, with a published negative to replicate |
| **Engram n-gram memory** | Jan 2026, DeepSeek | Hashed n-gram IDs index an O(1) embedding table, gated into the hidden state | Engram-27B beats MoE at equal params (self-reported) | Watch |
| **TransMLA** | NeurIPS 2025, [2502.07864](https://arxiv.org/abs/2502.07864) | GQA is a special case of MLA; convert trained models | 93 % KV cut on Llama-2-7B after ~6 B tokens | Watch — attn11 has both, so the equivalence is an exact test |
| **Block diffusion LMs** | [2503.09573](https://arxiv.org/abs/2503.09573); LLaDA2.0 [2512.15745](https://arxiv.org/abs/2512.15745); Mercury 2 Feb 2026 | AR across blocks, diffusion within | In production (Mercury 2 paid API); X015's tiny-scale negative is a scale result, not a refutation | Watch |
| **H-Net dynamic chunking** | Jul 2025, [2507.07955](https://arxiv.org/abs/2507.07955) | Learned byte-chunk boundaries (STE through the router) | Matches a 2× BPE transformer; no frontier adoption | Watch |
| xLSTM, DyT, differential attention, energy-based transformers, continuous thought machines | — | — | No adoption or no replication | Skip |

⚠ **Negative evidence on linear hybrids:** MiniMax went from a 7:1 lightning-attention hybrid (M1,
Jun 2025) back to full attention (M2, Oct 2025) because hybrids lost on multi-hop reasoning at scale.
The 2026 field splits four ways — delta-rule hybrids, Mamba-2-heavy (Nemotron 3,
[2512.20856](https://arxiv.org/abs/2512.20856)), all-softmax-but-sparse (DeepSeek V4, GLM-5), dense
local:global windows (Gemma 4) — with no matched ablation isolating the hybrid layout. **No
production model uses TTT-style test-time memory**; MIRAS ([2504.13173](https://arxiv.org/abs/2504.13173))
and ATLAS ([2505.23735](https://arxiv.org/abs/2505.23735), Newton–Schulz in the inner loop) are the
Titans successors; Nested Learning / "Hope" ([2512.24695](https://arxiv.org/abs/2512.24695)) has no
official code and only reduced-scale community reproductions — hype risk.

### 5.B Training science (attn11 training dynamics)

- **Muon — the 2026 critique is mostly answered by X046's own controls.** Several 2026 papers find
  Muon's edge shrinks against tuned AdamW (*Fantastic Pretraining Optimizers*,
  [2509.02046](https://arxiv.org/abs/2509.02046): 1.4× → 1.1× from 0.1 B to 1.2 B), loses on wall-clock
  for language at 17–34 M ([2610.21555](https://arxiv.org/abs/2610.21555)), and vanishes in agentic RL
  against an update-RMS-matched AdamW ([2607.16169](https://arxiv.org/abs/2607.16169)). X046 already
  uses the RMS-matched scaling (Liu et al.), wins against the best Adam LR X045 found, wins at matched
  wall time (−3.26 %), and its keep-everything-but-orthogonalization ablation is 11–15 % worse. **The
  one missing arm is AdamW with decoupled weight decay** — attn11's Adam has none. Drop-ins worth
  noting: Polar Express minimax Newton–Schulz coefficients ([2505.16932](https://arxiv.org/abs/2505.16932)),
  QK-Clip from MuonClip ([2507.20534](https://arxiv.org/abs/2507.20534)). Muon is now in production
  at frontier scale (Kimi K2, DeepSeek-V4).
- **SOAP** works at multi-billion scale with a QR every step ([2607.20548](https://arxiv.org/abs/2607.20548)) — Watch.
- **Emulated FP4 training** — NVFP4 pretraining ([2509.25149](https://arxiv.org/abs/2509.25149): 16-value
  blocks with E4M3 scales, random Hadamard on weight-gradient inputs, stochastic rounding) and
  Quartet II's unbiased block quantizer ([2601.22813](https://arxiv.org/abs/2601.22813)). Extends
  tentib's STE work from weights to the training pipeline — **Candidate** for the integer-native lane.
- A mixed-precision scaling law now predicts optimal precision **rises** with compute
  ([2610.17637](https://arxiv.org/abs/2610.17637), self-reported) — Watch.

### 5.C Post-training and RL (tarka)

| Item | When / source | What it adds | Priority |
|---|---|---|---|
| **GRPO's successors** | Dr.GRPO [2503.20783](https://arxiv.org/abs/2503.20783) · DAPO [2503.14476](https://arxiv.org/abs/2503.14476) · CISPO [2506.13585](https://arxiv.org/abs/2506.13585) · GSPO [2507.18071](https://arxiv.org/abs/2507.18071) · DeepSeek-V3.2 corrected KL + off-policy masking [2512.02556](https://arxiv.org/abs/2512.02556) | Drop length/std normalization; clip-higher + zero-variance filtering; stop-gradient clipped IS weight; sequence-level ratio; unbiased K3 KL. Each a few lines over tarka's GRPO, each FD-gateable | **Candidate** — what 2026 recipes run |
| **ScaleRL compute fit** | Oct 2025, [2510.13786](https://arxiv.org/abs/2510.13786) | Reward vs RL compute as a 3-parameter sigmoid; picks recipes by asymptote, not early slope | Candidate — as tarka's evaluation harness |
| **RLVR falsification kit** | Yue et al. [2504.13837](https://arxiv.org/abs/2504.13837); power sampling [2510.14901](https://arxiv.org/abs/2510.14901); divergent-token swap [2610.24663](https://arxiv.org/abs/2610.24663); spurious rewards [2507.10532](https://arxiv.org/abs/2507.10532) | Unbiased pass@k; base-model power sampling as a baseline; swapping RL tokens only where greedy choices diverge (~4 % of positions) recovers 90.5 % of the gain | **Candidate** — the self-improvement lane's "science & limits" core, and synthetic tasks are immune to the contamination that faked random-reward gains |
| **On-policy distillation** | Thinking Machines, Oct 2025; multi-teacher [2601.02780](https://arxiv.org/abs/2601.02780) | Per-token advantage = −(log π_student − log π_teacher) under the policy-gradient loss | Standing up for mapped GKD — now the default cheap post-training path |
| Entropy-collapse control | [2505.22617](https://arxiv.org/abs/2505.22617) | Entropy change tracks cov(log π, advantage); Clip-Cov / KL-Cov | Watch |
| RLP (RL as a pretraining objective) | [2510.01265](https://arxiv.org/abs/2510.01265) | Reward = how much a sampled "thought" raises the next token's likelihood; no verifier | Watch |
| Turn-level credit assignment | [2505.11821](https://arxiv.org/abs/2505.11821) | GAE over tool-call turns | Watch — agentic |
| Model merging | [2511.21437](https://arxiv.org/abs/2511.21437) | Only plain task arithmetic reliably helps; TIES/DARE often hurt | Watch |
| GEPA, AlphaEvolve-class search | [2507.19457](https://arxiv.org/abs/2507.19457), [2509.19349](https://arxiv.org/abs/2509.19349) | Reflective prompt mutation; LLM-proposed code diffs scored by an evaluator | Watch — fits the verifiable-reward thesis, needs a local LLM |

⚠ **Internal-feedback rewards did not hold up.** INTUITOR / self-certainty / TTRL-style signals
reduce to entropy minimization: they help base models early and do almost nothing for tuned ones
([2506.17219](https://arxiv.org/abs/2506.17219)); continued self-certainty optimization degrades
accuracy ([2610.21392](https://arxiv.org/abs/2610.21392)). This narrows the "self-rewarding" bullet
of the self-improvement lane.

### 5.D Continual learning and meta-learning (prajna, self-improvement lane)

- **Self-Distillation Fine-Tuning** (Jan 2026, [2601.19897](https://arxiv.org/abs/2601.19897)):
  teacher = the same model with the demonstration in context, student = without; on-policy reverse KL.
  Sequential skills without regression — the best-evidenced 2026 continual-learning method, and it
  agrees with prajna's own finding that replay works and EWC does not at toy scale. **Candidate.**
- **Sparse memory finetuning** ([2510.15103](https://arxiv.org/abs/2510.15103), replicated 2026):
  update only memory-layer slots ranked by TF-IDF of access; forgetting −11 % vs −89 % full FT,
  −71 % LoRA. Pair with **RL's Razor** ([2509.04259](https://arxiv.org/abs/2509.04259)): forgetting is
  predicted by KL from the base policy on the new task. Watch.

### 5.E Integer-native, quantization and import (tentib, tula, anukūlana)

| Item | When / source | What it adds | Priority |
|---|---|---|---|
| **New GGUF types** | MXFP4 type 39 (llama.cpp PR #15091, 2025-08-05; gpt-oss [2508.10925](https://arxiv.org/abs/2508.10925)) · NVFP4 type 40 (PR #19769, 2026-03-11; per-tensor scales 2026-11-27) · F8_E4M3 type 43 (2026-10-29) · Q1_0 (2026-04-06) · Q2_0 (2026-07-07) | One 16-entry int8 E2M1 table decodes both FP4 types; Q1_0 is signs + an fp16 scale (add/subtract only). Unlocks gpt-oss, 1-bit Bonsai, NVFP4 and DeepSeek-class files | **Candidate** — anukūlana import, integer-native |
| **i-quants + importance matrix** | 2024, unmapped | IQ2_XXS…IQ4_XS lattice/non-uniform codebooks; imatrix weights rounding error by activation energy | Candidate — most sub-4-bit community GGUFs use them |
| **LUT kernels (NEON `tbl`)** — *overruled 2026-12-22, §10* | T-MAC [2407.00088](https://arxiv.org/abs/2407.00088); bitnet.cpp TL1/TL2 [2502.11880](https://arxiv.org/abs/2502.11880) | Precompute 16-entry activation-sum tables, index them with packed low-bit weights | **Candidate for tentib 1.6.x** — the Pi 4's Cortex-A72 has **no SDOT**; `vqtbl1q_u8` is base ARMv8.0 |
| **Fast Walsh–Hadamard + W1.58A4** | BitNet v2, [2504.18415](https://arxiv.org/abs/2504.18415) | Online Hadamard before 4-bit activation quantization; the transform is add/subtract only | Candidate — one primitive also serves rotation PTQ, TurboQuant, NVFP4 training |
| **ParetoQ** | NeurIPS 2025, [2502.02631](https://arxiv.org/abs/2502.02631) | 2- and 3-bit beat 4-bit on size vs accuracy; a ternary 600 M beat the prior ternary 3 B | Input to tentib 1.6.x sizing |
| **BitNet b1.58 2B4T** | Apr 2025, [2504.12285](https://arxiv.org/abs/2504.12285) | A real 2 B ternary model in I2_S GGUF, ~0.4 GB | Candidate — the import target that makes tentib serve a model it did not train |
| GPTQ / MR-GPTQ / YAQA | [2509.23202](https://arxiv.org/abs/2509.23202), [2505.22988](https://arxiv.org/abs/2505.22988) | Hessian-aware PTQ; block-Hadamard aligned to FP4 groups | Watch — GPTQ itself was never mapped |

**Adoption reality:** ternary is real but niche (Falcon-Edge May 2025; PrismML 1-bit and Ternary
Bonsai, Mar–Apr 2026, company-reported); the mainstream is **low-bit QAT** — Apple's on-device 3 B
uses 2-bit QAT ([2507.13575](https://arxiv.org/abs/2507.13575)), Gemma 3 shipped Q4_0 QAT
checkpoints. No frontier lab ships a ternary flagship. **Pi 4 numbers:** no trustworthy 2026
llama.cpp figure exists; [2511.07425](https://arxiv.org/abs/2511.07425) puts ≥ 1 B models under
5 tok/s on a Pi 4 at q4_k_m. tentib's 1,241 tok/s is at its own bench config, not a 1 B model.

### 5.F Decode and serving (hoosh, speculative-decoding lane)

- **Grammar-constrained decoding** — see §4.5. **Candidate** (hoosh).
- **MTP-head speculative decoding shipped** in llama.cpp (2026-05-16, ~1.7–2× decode on a 27 B
  model) alongside EAGLE-3 (2026-06-12) and an n-gram drafter. This strengthens the mapped
  self-speculative-from-MTP-heads item; note the tension with X043 (MTP as a training aux loss hurts
  at 52 K params) — the draft heads can be trained after the fact.
- **TurboQuant KV** ([2504.19874](https://arxiv.org/abs/2504.19874)): rotation + optimal scalar
  quantizer + 1-bit residual sign keeps inner products unbiased; unchanged quality at ~3.5 bits —
  Watch. Prefix-KV reuse for a fixed system prompt is the practical single-box win.
- **Edge model design** (import-side): per-layer embeddings kept on flash, cross-layer KV sharing,
  4:1 local:global windows (Gemma 3n Jun 2025; Gemma 4 E2B/E4B Apr 2026,
  [2607.02770](https://arxiv.org/abs/2607.02770)); gated short convolutions + a few GQA layers
  (LFM2, [2511.23404](https://arxiv.org/abs/2511.23404)); learned attention-sink logits + 128-token
  windows (gpt-oss). Watch — each is required to import its model family.

### 5.G Generative (Type 4)

- **One-step generators supersede the mapped consistency-model item.** MeanFlow
  ([2505.13447](https://arxiv.org/abs/2505.13447)) learns the average velocity over an interval;
  improved MeanFlow ([2512.02012](https://arxiv.org/abs/2512.02012)) reaches FID 1.72 at one step.
  The new primitive is a **Jacobian-vector product inside a stop-gradient target** — and **hisab
  already ships forward-mode dual-number autodiff** (`src/autodiff.cyr`), unused by the ML family.
  Shortcut models ([2410.12557](https://arxiv.org/abs/2410.12557)) are the JVP-free entry (two steps
  of size d must equal one of 2d). **Drifting Models** ([2602.04770](https://arxiv.org/abs/2602.04770),
  NeurIPS'26 oral): a batch-kernel drift field and a stop-gradient target, no ODE, no time variable;
  FID 1.54 one-step (ImageNet needed a pretrained self-supervised feature encoder; raw values work on
  2-D toys). **Candidate** — Type 4's first cut can be flow matching → shortcut/MeanFlow on 2-D toys,
  CPU-only, before any DDPM-scale work.
- **x-prediction changes the DDPM default.** JiT ([2511.13720](https://arxiv.org/abs/2511.13720)):
  a plain ViT on pixel patches works predicting x (FID 8.6) and fails predicting ε (372) once patch
  dimension exceeds network width. The mapped DDPM lead should not assume ε-prediction.
- **Continuous-latent AR + a per-frame generative head** — one primitive behind NextStep-1 images
  ([2508.10711](https://arxiv.org/abs/2508.10711)), VibeVoice ([2508.19205](https://arxiv.org/abs/2508.19205))
  and CALM / Pocket TTS (§5.H). **Candidate** — it joins Type 4 to the speech lane.
- **FSQ** ([2309.15505](https://arxiv.org/abs/2309.15505)): round to L levels with the STE tentib
  already proves; no codebook, no collapse — the tokenizer floor for VAR and speech codecs. Candidate.
- **LeJEPA / SIGReg** ([2511.08544](https://arxiv.org/abs/2511.08544)): one provable regularizer
  (random 1-D projections tested against an isotropic Gaussian) replaces the EMA teacher and
  stop-gradient heuristics — **changes the standing of the mapped JEPA item**. V-JEPA 2
  ([2506.09985](https://arxiv.org/abs/2506.09985)) adds latent-space CEM planning. Watch.
- Watch: RAE (frozen DINOv2/SigLIP encoder as the "VAE", [2510.11690](https://arxiv.org/abs/2510.11690)),
  DINOv3 Gram anchoring ([2508.10104](https://arxiv.org/abs/2508.10104)), unified understand+generate
  models (BAGEL [2505.14683](https://arxiv.org/abs/2505.14683) — consensus: text by next token, images
  by flow matching in one backbone), Dreamer 4 shortcut forcing ([2509.24527](https://arxiv.org/abs/2509.24527)),
  Self Forcing ([2506.08009](https://arxiv.org/abs/2506.08009)), flow-matching action heads for robotics
  (π0 line; no robotics consumer here). Video generation: Skip.

### 5.H Speech — the talk loop's missing half

| Item | When / source | What it adds | Priority |
|---|---|---|---|
| **Streaming edge ASR** | Moonshine v2 Feb 2026 [2602.12241](https://arxiv.org/abs/2602.12241); Parakeet TDT | Sliding-window encoder with no positional embedding; CTC or transducer loss | **Candidate** — closes §4.4 |
| **End-of-turn model** | Meta, Mar 2026, [2603.13379](https://arxiv.org/abs/2603.13379) | 1.14 M params on 32 MFCCs, distilled from wav2vec2; frame-level states incl. backchannels; 36 ms median; 87.7 % vs 58.9 % recall for Smart Turn v3 | **Candidate** — reuses the STFT/mel stack; weights' release status unknown |
| **Tiny CPU neural TTS** | CALM [2509.06926](https://arxiv.org/abs/2509.06926); Kyutai Pocket TTS (Jan 2026: 100 M, ~6× real time on 2 CPU cores; Oct 2026: English 18 M / 7 M / 1.9 M including decoder) | Causal backbone + small per-frame generative head over ~12.5 Hz codec latents; RL against an ASR reward | Candidate — a *neural* TTS reference is now single-digit-M; this sits beside svara's formant thesis, it does not replace it |
| **Delayed Streams Modeling** | Kyutai, Sep 2025, [2509.08753](https://arxiv.org/abs/2509.08753); Voxtral Realtime [2602.11298](https://arxiv.org/abs/2602.11298) | One decoder over time-aligned text + audio streams: delay the text → ASR, delay the audio → TTS | Watch — the single-model talk loop |
| **12.5 Hz speech codecs** | Mimi [2410.00037](https://arxiv.org/abs/2410.00037); Qwen3-TTS-Tokenizer [2601.15621](https://arxiv.org/abs/2601.15621) | RVQ or FSQ with the first stream distilled toward self-supervised features | Watch — substrate under neural TTS and DSM |
| Full-duplex speech LMs | Moshi; PersonaPlex [2602.06053](https://arxiv.org/abs/2602.06053) | Multi-stream interleaving with per-stream delays | Watch — 7 B class |

### 5.I The trust / verification spine

- **Architectural prompt-injection defence.** CaMeL ([2503.18813](https://arxiv.org/abs/2503.18813)):
  a privileged planner writes a program from the trusted query only; a quarantined, tool-less model
  turns untrusted data into labelled values; the interpreter propagates labels; policy is checked at
  every tool call. FIDES ([2505.23643](https://arxiv.org/abs/2505.23643)) shipped experimentally in
  Microsoft Agent Framework (May 2026); Meta's "Rule of Two" (Oct 2025): never combine untrusted
  input, sensitive access and state change in one session. ⚠ **"The Attacker Moves Second"**
  ([2510.09023](https://arxiv.org/abs/2510.09023)) broke 12 published classifier/finetune defences at
  > 90 % with adaptive attacks. **Against [`agent-injection-defense.md`](planning/agent-injection-defense.md):**
  its L3 provenance policy and L6 `UntrustedInput<T>` taint typing are already information-flow
  control; what it lacks is the **planner / quarantine split** and **value-level label propagation**,
  and this evidence **demotes L1–L2 (input scanning, gateway pre-flight) to defence-in-depth**. It
  also records that guarantees do not compose across agent-to-agent calls (multi-agent CaMeL).
  **Candidate** — no ML math, OS-native.
- **SAE standing down, transcoders up.** SAE probes lose to logistic regression across 113 datasets
  ([2502.16681](https://arxiv.org/abs/2502.16681)); random or frozen baselines match trained SAEs
  ([2602.14111](https://arxiv.org/abs/2602.14111)). The circuit tool is now **transcoders /
  cross-layer transcoders + attribution graphs** (Anthropic open-sourced circuit-tracer, May 2025;
  Gemma Scope 2, Dec 2025). Any SAE reference must carry a **random-baseline control**.
- **Persona vectors + activation capping** ([2507.21509](https://arxiv.org/abs/2507.21509),
  [2601.10387](https://arxiv.org/abs/2601.10387)): a mean-difference direction monitors a trait;
  clamping its projection to the normal range cut harmful responses ~50 % (self-reported).
  Candidate — a mean, a projection and a clamp.
- **Token-level hallucination probes** ([2509.03531](https://arxiv.org/abs/2509.03531)): a streaming
  linear probe, 0.87 AUC vs 0.71 for semantic entropy; trained on semantic-entropy labels it gives a
  live abstention signal that feeds the mapped split-conformal gate. Candidate. Deception probes are
  fragile (system-prompt sensitivity, false positives on fiction) — Watch.
- **Model signing — OpenSSF OMS v1.0** (Apr 2025): hash manifest + Sigstore/PKI/self-signed bundle,
  format-agnostic. tula's signed header should be **mappable to it** for interop. Candidate (tula + sigil).
- Watch: weight-sparse transformers ([2511.13653](https://arxiv.org/abs/2511.13653), interpretable by
  construction, small-model regime); model diffing with BatchTopK crosscoders
  ([2504.02922](https://arxiv.org/abs/2504.02922)) to audit what a model update changed. Skip:
  text watermarking (paraphrase strips it).

### 5.J Retrieval and agents

- The single-box RAG evidence is folded into §4.3. Also: small late-interaction rerankers
  (mxbai-edge-colbert 17 M, [2510.14880](https://arxiv.org/abs/2510.14880)); for code and config,
  agentic grep is a mandatory baseline against vector RAG.
- **Agent memory** (Mem0 [2504.19413](https://arxiv.org/abs/2504.19413), Zep, A-MEM): fact store with
  ADD/UPDATE/DELETE, bi-temporal edges. Benchmarks are weak (vendor-run, disputed gold answers).
  Watch — daimon's `memory.cyr` is the home if it moves.
- **Context engineering**: ACE incremental playbooks ([2510.04618](https://arxiv.org/abs/2510.04618)),
  Recursive Language Models ([2512.24601](https://arxiv.org/abs/2512.24601)). Watch.
- **Agent Skills** became an open standard (Dec 2025) and moved to the Linux Foundation's Agentic AI
  Foundation with MCP and A2A (Oct 2026, secondary). Pointer for daimon / agnosai, not an ML item.
- **Agent evaluation**: Terminal-Bench 2.0 ([2601.11868](https://arxiv.org/abs/2601.11868)) —
  container tasks with an oracle solution and an end-state test; report pass^k across repeated runs.
  Candidate shape for an agnoshi benchmark.

### 5.K Classical and specialist (amuzesh)

- **Telemetry and log anomaly detection — simple beats deep.** Across 40 detectors on TSB-AD,
  statistical methods often beat deep and foundation models; Drain template parsing + logistic
  regression reaches 93.2 F1 on HDFS ([2604.12218](https://arxiv.org/abs/2604.12218)). The primitives
  are matrix profile (STOMP), Drain's fixed-depth parse tree and isolation forest. **Candidate.**
  *Corrected 2026-12-22:* phylax, aegis and chakshu have no stream to run it on, so they are not the
  consumer amuzesh's 1.0 waits for (§10).
- **Tabular foundation models** (TabPFN-2.5 [2511.08667](https://arxiv.org/abs/2511.08667), TabICLv2
  [2602.11139](https://arxiv.org/abs/2602.11139)): win on small data in one forward pass; tuned GBDTs
  still win on large data and cost. Watch — keeps the mapped GBDT relevant.
- **Time-series foundation models**: Toto (Datadog, observability-trained, Apache-2.0,
  [2505.14766](https://arxiv.org/abs/2505.14766)), Chronos-2 (Apache-2.0,
  [2510.15821](https://arxiv.org/abs/2510.15821)); TimesFM-3's weights are non-commercial. Watch —
  import-only; alert on forecast residuals.
- Watch: causal prior-fitted networks; symbolic regression. Skip: **KANs did not hold up** as an MLP
  replacement; liquid/CfC networks (LFM2 kept the gated short convolution, not CfC); modern Hopfield.

---

## 6. Standing changes to items already mapped

| Mapped item | Lane doc | Change |
|---|---|---|
| GRPO | generative-paradigms | **Built** in tarka 0.3.0 — not research-watch |
| DeltaNet family | generative-paradigms | Gated DeltaNet / KDA is now the production linear mixer — promote toward Candidate |
| Mamba-2 / SSD | generative-paradigms | Mamba-3 is the successor; NVIDIA's hybrids stay Mamba-2 |
| Titans / TTT | generative-paradigms, self-improvement | No production adoption; MIRAS / ATLAS successors; Nested Learning is hype-risk |
| Recurrent depth / Coconut | generative-paradigms | TRM and looped LMs (Ouro, [2510.25741](https://arxiv.org/abs/2510.25741)) are the live line |
| Diffusion LMs | (attn11 X015) | In production; the toy-scale negative stands as a scale result |
| DDPM | generative-paradigms | Do not default to ε-prediction (JiT) |
| Consistency models | generative-paradigms | Superseded for one-step generation by MeanFlow / flow maps / Drifting |
| JEPA | generative-paradigms | LeJEPA's SIGReg replaces the heuristics |
| GKD | generative-paradigms | On-policy distillation is the field default |
| Self-rewarding | self-improvement | Internal-feedback rewards reduce to entropy minimization |
| Speculative decoding | speculative-decoding | MTP-head drafting shipped in llama.cpp; supports the parked attn11 item |
| BitNet b1.58 | integer-native-ml | Real but niche adoption; low-bit QAT is mainstream; ParetoQ favours 2–3 bits |
| Rotation PTQ | integer-native-ml | Block-size-matched Hadamard is now a default component everywhere |
| SAEs | generative-paradigms | Discovery tool only; transcoders for circuits; random-baseline control required |
| Conformal | generative-paradigms | Claim-level conformal factuality successors; standing unchanged |
| Muon | attn11 | X046's controls answer most of the 2026 critique; AdamW-with-decay arm missing |
| EWC | prajna | Consistent with 2026 results — SDFT and sparse memory FT are the methods that work |
| ASR via cross-attention | multimodal-substrate | Edge ASR is encoder + CTC/transducer; cross-attention stays for fusion |

---

## 7. Recommended order

Ordered by: **unblocks a waiting consumer** → **closes an interop gap** → **a new differentiable
primitive provable at toy scale** → watch. Each item names its existing home; none needs a new repo
except where §4.3's home is decided.

**First — consumers and interop:**
1. **akshara loads a pretrained vocabulary** (GPT-2 BPE, then SentencePiece) → anukūlana text in/out. (§4.1)
   *Update 2026-12-12: the GPT-2 half shipped in akshara 1.3.2 (ADR 0002), and anukūlana
   1.6.2's `gpt2-text` now continues text prompts, matching HF transformers' greedy output id
   for id. SentencePiece waits on llama import.*
2. **The modern block in attn11 #2** — RMSNorm, SwiGLU, QK-norm, gated attention, untied head,
   FD-gated — carried into rupantara's 0.7.x descriptor so llama import is not post-1.0. (§4.2)
   *Update 2026-12-12: attn11 1.18.0 and 1.18.1 ship all five and measure them (X050–X052): at
   52 K parameters the gate and the untied head win alone, and all five give −6.8 % under Adam,
   −3.4 % under Muon. The rupantara extraction issue is filed in both repos.*
   *Update 2026-12-15: rupantara 0.6.2 ported the leaves and 0.7.0 runs the llama-class block
   from an extended descriptor, so llama import is no longer post-1.0. attn11 re-folded onto
   0.7.1 (1.18.2), byte-identical, and anukūlana 1.7.0 moved onto it. anukūlana 1.8.0 imports
   llama through both doors: SmolLM2-135M and TinyLlama-1.1B match HF to f64 round-off.*
3. **Embeddings + ANN** for mneme / daimon / hoosh — encoder forward, small-embedder import, int8
   quantization, HNSW. Home to decide. (§4.3)
4. **New GGUF types + BitNet 2B4T import** in anukūlana / tula (MXFP4, NVFP4, F8_E4M3, Q1_0, Q2_0,
   then i-quants). (§5.E)
5. **Sampling + grammar-constrained decoding** in hoosh (2.14.x already holds sampling). (§4.5)
6. **ASR (CTC on the hearing frontend) + an end-of-turn model** — the talk loop's other half; the
   loop itself still waits on the homing decision. (§4.4, §5.H)

**Then — new primitives, each a toy-scale FD-gated proof in its existing reference:**
- tarka: GRPO successors + the RLVR falsification kit; the transformer-policy seam (§4.6).
- attn11: mHC, DSA, aux-loss-free fine-grained MoE, Gated DeltaNet/KDA, TRM; the AdamW-with-decay arm for X046.
- tentib: ~~NEON-`tbl` LUT kernel for the Pi 4 (1.6.x)~~ (overruled 2026-12-22, §10), fast Walsh–Hadamard + W1.58A4, ParetoQ-informed sizing, emulated FP4 training.
- ~~prajna~~ anukūlana / self-improvement: SDFT, sparse memory finetuning (prajna's text model has nothing to distil from; 2026-12-22, §10).
- Type 4: flow matching → shortcut / MeanFlow (~~JVP via hisab's dual numbers~~: they cannot carry tensors, §10) → Drifting, on 2-D toys.
- amuzesh: matrix profile + Drain + isolation forest, once a repo has a stream to test them on (none has; 2026-12-22, §10).
- Trust spine: the planner / quarantine split in agent-injection-defense; persona vectors; a hallucination probe feeding split-conformal.

**Watch** — everything marked Watch above; re-check at the next review.

---

## 8. Directions beyond the plan — reliability per step (added 2026-12-15)

> From a conversation with the operator on 2026-12-15, three days after the review. Nothing here is
> scheduled; each direction names its home and the §5 items it builds on. What this section adds is
> a framing and a choice of experiments, not new papers.

**The thesis.** The last two axes the field moved along were tool use and the length of agentic work
a model can sustain. Length is downstream of **reliability per step**: at 99 % per step, a 100-step
task succeeds 37 % of the time. The next gains are likely to come from **cheap, trustworthy
checking** (a wrong step caught at step 3, not discovered at step 80) and from recovering when a
check fails, more than from larger generators.

This arc already works that way: finite-difference gradient checks, oracles that test an external
invariant, mutation runs that prove a gate can fail, and the rule that an uncalibrated instrument
proves nothing. On 2026-12-15 alone, two gates looked green until a mutant showed they could not see
the bug:
- `llama-text` skipping SmolLM2's digit split;
- block-scale indexing in anukūlana's row packers, which the fixed-scale round trips could not see.

**Knowledge as checked code (the operator's observation).** A library such as hisab is knowledge in
checked form. A model that calls it gets the right answer every time, instead of approximating the
physics from memory. That is the same move as building an oracle to get the correct value, or a
reference implementation to port code from one language to another: hand the computation to a
tested artifact instead of recalling it.

The ecosystem already holds a curated body of such knowledge in [`applications/libs/`](../applications/libs/README.md):
- hisab (higher math) and abaco (number theory);
- impetus (2-D / 3-D physics);
- the science ports: bijli, kimiya, rasayan, ushma and the rest.

Seen this way, the reliability thesis applies to facts and computation as well as to steps.

| Direction | Home | Builds on | First experiment | What it measures |
|---|---|---|---|---|
| **1. Learning from checkable rewards** | tarka | §5.C: the RLVR falsification kit, GRPO's successors | The environment is small Cyrius tasks with their own test suites, and the reward is the tests passing | **Error compounding**: success per step against horizon, and whether the policy learns to check its intermediate steps |
| **2. Learning that persists, with provenance** | prajna; anukūlana + tula + libro | §5.D: SDFT, sparse memory finetuning; prajna's result that replay works and EWC does not at toy scale | Per-task LoRA adapters as episodic memory. Each is a signed tula file, and libro records what was learned, when and from what; consolidation follows | Forgetting (RL's Razor: KL from the base on the new task), and an audit trail of learning |
| **3. Knowing when it does not know** | hoosh, rupantara, anukūlana | §5.I: the hallucination probe feeding split-conformal; the top-2 margins anukūlana's text fixtures already record (as low as 0.018 on SmolLM2) | Decoding that abstains or spends more compute below a margin; quantization drift measured on text prompts (anukūlana's next roadmap item) | Calibration: is the margin a predictor of being wrong? |
| **4. Spending compute where it is needed** | tentib, the speculative-decoding lane, murti | §5.F; tentib's integer path | Early exit, or extra steps, keyed to uncertainty; self-speculative decoding (attn11's parked MTP follow-ups) | Quality per joule on owned hardware |
| **5. An interpretability lab** | attn11 | §5.I: transcoders and attribution graphs, each with its random baseline | Probing and activation patching on bit-reproducible runs: exact replay makes each experiment repeatable bit for bit | A mechanism that explains a measured effect, such as X050–X052's gated-attention win |
| **6. Libraries as checked knowledge** | daimon and bote (MCP), hoosh; the domain libraries | §5.J: Agent Skills, Terminal-Bench's pass^k | Expose a few domain libraries as MCP tools (hisab first), and compare an agent answering math and physics tasks from memory against one using the tools. Later, agents that write Cyrius tools with tests and keep only those that survive a mutation gate | Reliability per step with and without verified tools; pass^k over repeated runs |

**First result (2026-12-16), for direction 3.**
- **The tool:** anukūlana 1.10.0's `gpt2-qgguf` / `llama-qgguf --text` measure each quantized file
  against its model on real prompts, teacher-forced.
- **The finding:** a token flips almost only where the unquantized model was already unsure.
  Agreement by the reference's top-2 margin, over ten files each:
  - **GPT-2:** 45 % under 0.5, 77 % from 0.5 to 2, 94 % at 2 or more;
  - **SmolLM2:** 69 %, 92 % and 100 % (628 / 630).
- **What it suggests:** the margin is a usable predictor of where a model is fragile.
- **What it does not show:** whether the margin predicts a *wrong* answer, not just a
  quantization flip. That needs a task with checkable answers.

**If two are started first:**
- **1, because it tests the thesis directly.**
- **2, because it plays to what is distinctive here.** Signed, provenanced learning is something
  few others are positioned to build.

**6 is the cheapest to try**, because the libraries and the MCP host exist already.

---

## 9. Doc drift found in other repos (reported, not fixed here)

- ~~`prajna/docs/development/state.md` says 1.0.0; `VERSION` is 1.0.3.~~ It reads 1.0.4 since 2026-12-21.
- `shabda/README.md` badge says 3.1.3; `VERSION` is 3.2.0.
- hoosh's README says 18 providers; `PROV_COUNT` is 19.
- ~~anukūlana's roadmap treats tula INT4 as unshipped; tula 1.8.0 shipped it (2026-11-12).~~ Fixed
  2026-12-15: anukūlana 1.8.3 declares tula 1.13.0, and 1.9.0 writes Q4_0 / Q4_1 on INT4 / UINT4.
- `tula/docs/development/state.md` is headed "1.0.0 — API frozen" while its body says 1.13.0.
- attn11's `state.md` "Next" section dates from around 1.5.

---

## 10. A second look, per project (added 2026-12-22)

> Five groups of projects were read again in source, researched, and checked by a second reader. The
> results are in **each repo's `docs/development/roadmap.md`**: a first step, a test for "done" and the
> sources. This section holds only what crosses repos or changes a line above. attn11, tarka and ifran
> were not covered: the safeguards of the model doing the review stopped that part.

**What it overrules above**
- **Table-lookup kernels for tentib (§5.E, §7).** Built from today's Cyrius verbs, one is 3.6–3.9×
  slower than the int8 kernel at 768 square. On the Pi 4's core a tuned one gains only 9–14 % over
  multiply-add. What pays is an in-register unpack of the 2-bit store, and cyrius has had the byte
  lookup it needs since 6.7.22.
- **amuzesh's consumer (§5.K, §7).** phylax, aegis and chakshu have nowhere to call it. jalwa and
  mneme do.
- **Self-distillation and sparse memory fine-tuning under prajna (§5.D, §7, §8).** prajna's text model
  is an embedding and a linear head, 72 parameters. They need a real transformer, which is anukūlana's.
- **An HNSW index (§4.3).** One PC does not need one. An exact int8 scan takes 5.3 ms for 100,000
  vectors of 384 and 54 ms for a million (one thread, Ryzen 7 5800H, busy machine).
- **hisab's dual numbers (§5, §7).** They allocate on every operation and hold one number, so they
  cannot carry tensors. No plan here can rest on them.
- **The home for embeddings (§4.3): hoosh**, behind the `/v1/embeddings` it already serves. The first
  step is in **mneme**: make semantic search work end to end against that route. It needs no new model
  code, and it creates the first real consumer. *A recommendation: the maintainer has not decided it.*

**Rules worth sharing**
- **Vectorize, block or thread across outputs, never inside one output's sum.** Work of the first kind
  keeps every bit and can ship as a patch. rosnet's roadmap had it wrong.
- **A fast path with the old path as its fallback, and a test that they agree,** turns some changes
  filed as breaking into patches (tyche's logarithm, akshara's long encode).

**Order across repos**
1. *(Done: hisab 3.6.1.)* hisab: in `num_fft`, exchange the two inner loops and read the points through raw pointers (2.5–3×,
   same bits). Both are needed: the exchange alone gains about a tenth.
2. *(Done: rosnet 1.4.3 and 1.4.4.)* rosnet: the strided-convolution kernel, then the backward pass of the linear layer.
3. svara: stop losing the time that crossfades take away. Everything that speaks inherits it, except
   hoosh, which has its own copy of that code.
4. *(Done: shabdakosh 3.4.0.)* shabdakosh: the CMU dictionary's copyright notice, then 10,000 more words.
5. *(The first half is done: rupantara 1.1.0.)* rupantara: logits for the last prompt token only, then an explicit head dimension; anukūlana's
   newer models follow.
6. mneme: semantic search against a live embeddings server.

**Clashes and traps**
- A program cannot link **dhvani** and **tyche** together (so neither rosnet nor amuzesh): garjan and
  tyche both define `rng_seed`, with different arities.
- **vani** reaches a program only through a cyrius release, because it is a bundled stdlib leaf.
- **ifran** would mark a signed shard manifest "verified" though no shard was checked. Fix that before
  shard sets become the normal way to store a big model.
- **SecureYeoman** calls daimon's `/v1/rag/*` and vector routes and hoosh's `/v1/embeddings`. Check it
  before changing any of them; searches of `.cyr` files miss it.

---

## Cross-references

[`ml-ai-handoff.md`](ml-ai-handoff.md) (live state + routing) ·
[`generative-paradigms.md`](planning/generative-paradigms.md) · [`multimodal-substrate.md`](planning/multimodal-substrate.md) ·
[`integer-native-ml.md`](planning/integer-native-ml.md) · [`speculative-decoding.md`](planning/speculative-decoding.md) ·
[`self-improvement-lane.md`](planning/self-improvement-lane.md) · [`classical-shallow-ml.md`](planning/classical-shallow-ml.md) ·
[`talk-loop.md`](planning/talk-loop.md) · [`geometric-reasoning.md`](planning/geometric-reasoning.md) · [`murti.md`](planning/murti.md) · [`type3-weight-import.md`](planning/type3-weight-import.md) ·
[`agent-injection-defense.md`](planning/agent-injection-defense.md) · [`ml-product-mining.md`](planning/ml-product-mining.md) (the 2026-06-25 review).
