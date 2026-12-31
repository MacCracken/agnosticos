# Port Method — Rust → Cyrius (the science-wave form)

> **Status**: Reference | **Created**: 2026-12-10 | **Scope**: how a Rust crate is ported to Cyrius as of the November–December 2026 science wave — the steps, the files each port carries, and the repos to copy them from.
>
> This is the meta-repo index of a method that lives in the ported repos' own ADRs and port plans. It does not override them: where a repo's docs and this file disagree, the repo is right and this file is stale. The argument for the method is [*Rust Is the Floor*](../../articles/rust-is-the-floor.md); the receipts are [Port Ledger Volume 4](../../articles/port-ledger-volume-4.md); the backlog of what is left to port is [`software-port-path.md`](software-port-path.md).

---

## The one-paragraph version

Audit and repair the Rust crate, release it, and freeze that release as the **spec**. The spec defines *functionality*: which functions exist, their `Err` codes, check order, branches and operation order. *Correctness* comes from mathematics: Python models with MPFR write a golden corpus, and the port replays it bit for bit on x86_64 ELF, Windows PE and aarch64. Transcendentals are correctly rounded. Every change to the API is a numbered row in a divergence ADR. Every Rust test, public item, benchmark and example is accounted for in a parity ledger. Speed is measured against Rust, never gated. Ship a major version, then a multi-reviewer P(-1) audit release. No Rust runs in the port's tooling — the rule since mid-November 2026; the five ports before it (tanmatra, impetus, ushma, kimiya, selah) still run a cargo oracle against `rust-old/`.

---

## Steps

| # | Step | What it produces | Copy from |
|---|------|------------------|-----------|
| 0 | **Repair the spec in Rust.** A toolchain refresh plus a correctness / math audit, every fix under a regression test; release and tag it. This is the last Rust release. | A tagged Rust release that is the frozen spec | tanmatra 1.3.0 (the 2026-09-16 audit: 36 formulas, ~100 table values), impetus 1.4.0, bhava 2.1.0; ranga `docs/decisions/007-final-rust-release.md` |
| 1 | **Port plan.** Decisions (D1…), milestones (M0…), the spec's size, an upstream ledger. | `docs/development/<name>-port-plan.md` | sharira, jivanu, bhava (largest plan, M0–M12) |
| 2 | **Three ADRs.** (a) the port with Rust as functional spec and accuracy as the reference; (b) port API divergences, append-only, one row per change with its reason; (c) correct rounding is the accuracy target. | `docs/adr/` | bodh 0001–0003, jantu 001–003, mastishk 001–003; kimiya 0002 + 0006 are the originals |
| 3 | **Oracle.** Python models (standard library + libmpfr via ctypes), ideally two independent ones; golden rows in classes (A–D for function rows; S single-step and R reference for simulations; F measured-against-Rust's-bits; G pixel ground truth). Generate and publish digests, or commit under a size budget. | `scripts/golden/`, `tests/parity.tcyr` | bodh (two models from day one); pramana (generated, sha256 digests, refuses non-FMA hosts); sangha (committed, 20 MB budget); soorat (class G) |
| 4 | **Parity ledger.** Rust-test ledger (ported / partial / n/a / deferred / retired, with counts), surface map (public items, 0 missing), benchmark twins, examples byte for byte. | `docs/development/port-parity.md` | rasayan, sangha, mastishk |
| 5 | **Correctly rounded primitives.** Use ganita's opt-in `_cr` tier (`ganita_f64_<f>_cr` / `ganita_f32_<f>_cr`, ganita ≥ 1.3.0) instead of vendoring a sibling's copy. cyrius bundles a ganita with the tier since 6.7.24 at the latest (1.5.1 there, 1.5.2 in 6.8.2). The 6.7.18 toolchain's 1.2.15 lacks it: a port on that pin takes the standalone ganita. | — | ganita `docs/adr/0006-correctly-rounded-tier-is-opt-in.md` |
| 6 | **Benchmarks.** Every Rust criterion bench gets a `cyrius bench` twin with the same inputs; state host, dates, load and pinning; summarize as Cyrius ÷ Rust. Measured, never gated. | `docs/benchmarks-rust-v-cyrius.md` | rasayan (causes named), pramana (pinned runs), impetus (regenerating script with `--check`) |
| 7 | **Release a major version.** 2.0.0 (or 1.0.0 from a 0.x crate). The Rust 1.x line stays on crates.io; there is no Rust 2.0. | Bundles in `dist/` | every port in Volume 4 |
| 8 | **P(-1) audit release.** Several independent reviews of the shipped port, findings fixed or recorded; usually 2.0.1. | An audit doc + CHANGELOG entry | jivanu `audit-2.0.1.md`, mastishk (33 findings), sharira (six reviewers + OOM sweep) |
| 9 | **Retire the Rust tree.** `rust-old/` is read as text, never built; delete it once the ledger closes and the spec facts it carries are recorded. | — | jivanu (126 recorded spec facts), bijli ADR 0003, pravash 2.0.1 |

Precision: if the Rust crate computes in f32, port the f32 tier first in Rust's precision and order (widening to f64 is *wrong* for parity — ranga `docs/development/port-mechanics.md`), then generate an f64 tier as a minor release (sharira 2.1.0, jantu 2.1.0, bhava 3.1.0). mastishk is the exception: it went f64 everywhere because the Rust f32 state was itself the defect.

---

## Rules the wave converged on

- **No Rust in the tooling.** Not in the oracle, the gates or CI — "not even a dev one" (bodh ADR 0001). A Rust-run oracle makes the port unverifiable without the language it is leaving (pramana ADR 010, rasayan ADR 0005). The cost: a transcription error shared by the Python model and the port goes unseen (bijli ADR 0003), so use two independent models (bodh, jivanu).
- **Functional parity is not negotiable; bit parity with glibc is not a goal.** Keep the spec's results, `Err` codes, check order and branches (kimiya ADR 0006).
- **Algorithm defects stay in 2.0.** Reproduce them, measure them against the exact answer, file them for 2.1 (sangha `accuracy-report.md`; bodh and pramana roadmaps).
- **Cite the spec by tag.** `git show <tag>:rust-old/…` (prani ADR 0004), so citations survive the tree's deletion.
- **File the gap; don't work around it privately.** A stand-in is marked `UPSTREAM(Ln)` and converted when the library lands (pravash ADR 0003; impetus ADR 0007).

---

## Known traps (cyrius 6.7.18)

Recorded by the ports themselves. Re-check each against the current toolchain before relying on it — several are open filings and may be fixed.

- A small struct inside a `Result` payload miscompiles (pramana ADR 007, bodh ADR 0002, tanmatra).
- No `f32` return type or `const K: f32`; generics refuse `f32` as a type argument (jantu ADR 002, sharira L5/L6). Return f32 bits in an `i64`.
- `&p.f` is refused; structs cannot hold array fields (sharira L7/L9, rasayan ADR 0002 row 14; bhava ADR 015 generates field-address helpers).
- One global namespace and **last-definition-wins**: two bundles defining the same name silently swap implementations (tanmatra 2.1.0 — kimiya's `decay_constant` replaced tanmatra's). Prefix every public name (`ry_`, `us_`, `TM_`…).
- **A reusable output buffer must count its capacity in bytes.** Where it counts elements, a buffer that held a text and is then given to a function that fills it with records is written past its end. falak 2.1.1, tara 2.1.2 and jyotish 2.0.1 repaired it (tara 2.1.1 wrote 256 bytes into a 32-byte block). kana is safe because each function fills a new buffer and moves it in. Take falak's `src/owned.cyr` and `tests/buffers.tcyr` for the next port.
- A typed pointer's `p + n` steps `n·sizeof(T)` (ushma, a SIGSEGV).
- A Cyrius stack array is not zeroed (jivanu `port-parity.md`).
- `f64_min` / `f64_max` handle a NaN only as the first operand (bodh ADR 0003).
- Closures must rebind captured floats as typed locals (bijli ADR 0001).
- `cyrius port` overwrites existing project docs (filed by tanmatra, sangha, jivanu).
- Under `bash -e`, a `grep` pipeline that matches nothing exits 1 and fails CI (mastishk, jivanu).

---

## Ports to read, by question

| Question | Read |
|---|---|
| What does a finished port look like end to end? | kimiya (plan, ADRs 0001/0002/0006, parity, benchmarks) |
| How is a corpus generated without Rust? | bodh, jivanu (two independent Python models) |
| How do you replace a Rust oracle mid-port? | pramana ADR 010, rasayan ADR 0005, soorat ADR 0003, bijli ADR 0003 |
| f32 and f64 tiers? | sharira (both shipped), jantu (f32 shipped, f64 planned) |
| Images and GPU output? | selah ADR 0003 (pixels and format specs), soorat ADR 0003 (class G, WGSL accuracy) |
| Bounding error in ill-conditioned code? | impetus ADR 0011 (K_F rule), tanmatra `port-parity.md` |
| The newest ports? | falak and jyotish (plan, ADRs, accuracy gates that need no Rust) |
