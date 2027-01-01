# AGNOS Software-Side Port Path (Rust → Cyrius)

> **The software side of the sovereignty path** — the Rust→Cyrius port surface across the whole ecosystem, and the order to walk it. Companion to the kernel/iron side (handled separately). Reference snapshot; refresh via the procedure at the end.
>
> **Status:** snapshot **2026-07-01**, refreshes **2026-07-04** (svara + nidhi §2→§1) + **2026-07-05** (**ifran PORTED + SHIPPED 2.0.0** — the Tier-A headline moves §2→§1) · **Refreshed 2026-11-10** against the org listing (223 repos) and every local manifest. §1 gained 37 repos — ports since 2026-07-05 (among them **tanmatra** 2.0.0 on 2026-11-08 and **impetus** 2.0.0 on 2026-11-10) and repos that were Cyrius from birth. §2 lost the ported ones, **kimiya**'s port is in progress, and murti's repo was deleted 2026-11-10. The tier prose keeps its 2026-07-05 reasoning · **Refreshed 2026-12-10** against every local manifest (the org listing was **not** re-enumerated — the counts carry 2026-11-10's 223 repos forward). §1 gained 14 ports, mostly the life-science and physical-science tiers (bijli, bodh, jantu, jivanu, kimiya, mastishk, pramana, pravash, rasayan, sangha, sharira, ushma) plus soorat and selah; **bhava** was then the port in progress · **Refreshed 2026-12-21** against every local manifest, with the GitHub listing re-read (223 repos, none created since 2026-11-01): §1 gained **bhava, tara, falak, kana and jyotish** · **Refreshed 2026-12-24** against every local manifest and the GitHub listing (224 repos: **vansh** is new): §1 gained the last seven of the science tiers and vansh, and **raasta** and **muharrir** are in progress · **2026-12-27**: §1 gained **raasta** · **Scope:** every AGNOS subsystem repo, port status + tier · **Source:** GitHub org inventory (`api.github.com/users/MacCracken/repos`, 200 repos) cross-referenced against local `cyrius.cyml`/`Cargo.toml`.

---

## 0. Classification method (read first — the counts depend on it)

- **The reliable signal is local, not GitHub.** GitHub's linguist does **not** recognize Cyrius (`.cyr`), so a ported repo often still reads `language: Rust` on GitHub. **Truth = a local `cyrius.cyml` (Cyrius/done) vs `Cargo.toml` (Rust/to-port).** Evidence: 13 repos read "Rust" on GitHub but are Cyrius locally (agnova, ark, goonj, hoosh, itihas, kybernet, mela, naad, shakti, szal, t-ron, takumi, varna).
- **Heuristic for repos not cloned locally: not-local ⇒ probably Rust ⇒ port target** (user rule, 2026-07-01). The local clone set (109) is a subset of the org (200); ~91 repos aren't on disk and are treated as Rust until a clone proves otherwise.
- **Do not port-plan from `ls ~/Repos`** — it undercounts by ~half the port surface (e.g. the entire bhava affect/simulation family is GitHub-only).
- **How a port is done** (since the 2026-11 science wave): [`port-method.md`](port-method.md) — the steps, the files each port carries, and the repos to copy them from. Receipts for the wave: [Port Ledger Volume 4](../../articles/port-ledger-volume-4.md).

**Counts (2026-12-31):** the GitHub listing of 2026-12-30 (232 repos; eight are new since 2026-12-24, all of them Cyrius) and voyager, which is new since, plus `gpumm`, local only →
- **167 Cyrius (done)**, and **1 in progress**: kiran.
- **24 Rust**: 6 local clones (aethersafta, salai, seema, shruti, tanur, tarang) and 18 GitHub-only. `keystory` (created 2026-09-11) is not tiered yet.
- **8 unported `cyrius-*` games** (separate lane, tracked in [`shared-crates.md`](shared-crates.md)).
- **34 others**: websites, learning repos and forks, SecureYeoman, meta (agnosticos, zugot, dotfiles, cyrius-plugins), and three AGNOS repos GitHub reports with no language (jnana, leela, nyaya; treated as port targets by the heuristic above).

2026-12-30, for comparison: 166 Cyrius. 2026-12-27: 156 Cyrius (plus muharrir in progress) · 26 Rust. 2026-12-24: 155 Cyrius · 28 Rust. 2026-12-21: 147 Cyrius · 35 Rust (15 local, 20 GitHub-only). 2026-12-10: 142 Cyrius (plus bhava in progress) · 39 Rust (13 local, 26 GitHub-only). 2026-11-10: 128 Cyrius (plus kimiya in progress) · 53 Rust (13 local, 40 GitHub-only). Snapshot 2026-07-05: 200 repos → 91 Cyrius · ~71 Rust targets · 9 games · ~29 excluded.

---

## 1. DONE — Cyrius-native (167, `cyrius.cyml` present locally; re-derived 2026-12-30, voyager added 2026-12-31)

abaco, abacus, aegis, aethersafha, agnodrm, agnos, agnosai, agnoshi, agnostic, agnostik, agnova, agora, ai-hwaccel, akshara, amuzesh, anuenue, anukulana, argonaut, ark, attn11, avatara, ayatsuri, badal, bannermanor, bayan, bazaar, bhava, bhumi, bijli, bodh, bote, brahmanda, bsp, chakshu, chitra, cmdit, commandress, crab, cyim, cyim-lsp, cylander, cyrius, cyrius-bb, cyrius-doom, cyrius-mine-cart, cyrius-polyomino, cyrius-yeomans-descent, daimon, darshana, darshini, dhancha, dhvani, dig, dravya, drishti, encom-hits, falak, ganita, garjan, ghurni, gnoboot, goonj, gpumm, hada, hadara, hapi, hisab, hisab-mimamsa, hoosh, iam, ifran, impetus, itihas, jalwa, jantu, jivanu, jyotish, kana, kashi, katachi, kavach, khanij, kii, kimiya, klug, kriya, kybernet, libro, mabda, majra, mastishk, mehman, mela, mihi, mirshi, mishran, mneme, muharrir, naad, nein, nidhi, niyama, nous, owl, patra, pavan, phylax, prajna, prakash, pramana, prani, pravash, puka, raasta, ranga, rasayan, rekha, rosnet, rupa, rupantara, sadish, sakshi, samay, samvada, sandhi, sangha, sankhya, sankoch, selah, setu, settle, shabda, shabdakosh, shakti, sharira, shravan, sigil, sit, soorat, stiva, svara, szal, t-ron, taar, takhti, takumi, tanmatra, tara, tarka, tawami, tentib, thoth, tula, tyche, ushma, vanaspati, vani, vansh, varna, vidya, vinyasa, voyager, vyakarana, whirl, yantra, yo, yukti

**Added 2026-12-31 (1), Cyrius from birth:** voyager (the web browser).

**Added 2026-12-30 (10):**
- **Ported from Rust:** muharrir (0.24.1, 2026-12-27) · abacus (1.0.0, 2026-12-28).
- **Cyrius from birth:** katachi, hada, ayatsuri, tawami (beside kiran's port) · cylander, takhti, vinyasa, settle (the desktop).

**Added 2026-12-27 (1), ported from Rust:** raasta (2.0.0, 2026-12-27; frozen in `rust-old/`; the conversions for impetus, jantu and pavan follow in 2.1.0).

**Added 2026-12-24 (8):**
- **Ported from Rust** (each frozen in `rust-old/`): brahmanda, dravya, pavan, vanaspati (2.0.0, 2026-12-22) · badal, khanij (2.0.0, 2026-12-23) · hisab-mimamsa (2.0.0, 2026-12-24).
- **Cyrius from birth:** vansh (0.1.0, 2026-12-22).

**Added 2026-12-21 (5), all ported from Rust:** bhava (3.0.0, 2026-12-11; the f64 tier at 3.1.0, 2026-12-12) · tara (2.0.0, 2026-12-18) · falak (2.0.0, 2026-12-19; no `rust-old/` since 2.1.0) · kana (2.0.0, 2026-12-20) · jyotish (2.0.0, 2026-12-21).

**Added 2026-12-10 (14), all ported from Rust** (date = the Cyrius release; the Rust crate it ports is frozen in `rust-old/` unless noted):
- **Physical science:** ushma (2.0.0, 2026-11-12) · kimiya (2.0.0, 2026-11-13) · pravash (2.0.0, 2026-11-13; no `rust-old/`) · bijli (2.0.0, 2026-11-18; its Rust tree is retired).
- **Life science / cognition:** pramana (2.0.0, 2026-11-17) · rasayan (2.0.0, 2026-11-18) · bodh, sangha, jantu, jivanu (2.0.0, 2026-12-03; jivanu has no `rust-old/`) · mastishk (2.0.0, 2026-12-04) · sharira (2.0.0, 2026-12-05).
- **Media / apps:** selah (1.0.0, 2026-11-14 — the port is also its v1.0 graduation) · soorat (2.0.0, 2026-12-04).

**Added 2026-11-10 (37):**
- **Ported from Rust:** aethersafha, agnosai, dhvani, garjan, ghurni, impetus (2.0.0, 2026-11-10), jalwa, mneme, prakash, prani, ranga, samay, sankhya, shabda, shabdakosh, stiva, tanmatra (2.0.0, 2026-11-08), vidya, yukti. Some were Cyrius before 2026-07-05 (yukti since April) but missing from this list, which was built from the local clone set.
- **Ported from Python:** agnostic (the Python/CrewAI line is its parity oracle).
- **Already Cyrius, missing from the list:** vyakarana, yantra.
- **Cyrius from birth:** anukulana, crab, cyrius-mine-cart, dhancha, drishti, gpumm, mishran, rekha, rupa, rupantara, sadish, setu, tula, whirl, yo.

**In progress (2026-12-30):** **kiran** (the game engine, as 2.0.0; begun 2026-12-29, 44 phases, the last Rust release is 1.1.0).

*(This is the sovereign core: the kernel, compiler, the whole ML reference family + substrate, the serving/agent layer, security stack, coreutils/tools, most libs.)*

---

## 2. PORT BACKLOG — still Rust (tiered)

`[L]` = local Rust clone (confirmed) · `[·]` = not-local (⇒ Rust by heuristic). Tiers are a best-effort domain grouping from repo descriptions — refine as clones land.

### Tier A — ML/AI + serving (the current focus)
| Repo | | Responsibility | Note |
|---|---|---|---|
| seema | `[L]` | Edge **fleet** management | edge-stage |
| jnana | `[·]` | Human-knowledge DB | RAG corpus / knowledge substrate |
| tanur | `[L]` | Desktop LLM studio | **re-derived → puka app, deferred** ([`tanur.md`](tanur.md)); the local clone (2026-11-10) is the untouched Rust 0.1.0 scaffold |

*Left Tier A by 2026-12-10:* **pramana** (Cyrius 2.0.0, 2026-11-17) is in §1. *Left by 2026-11-10:* **agnosai** (Cyrius 2.0.0, 2026-08-14 — ported whole, overtaking the 2026-07-05 decompose-and-fold triage) and **mneme** (Cyrius) are in §1. **murti** is gone: its repo was deleted 2026-11-10, and its model-load seam lives in hoosh ([`murti.md`](murti.md)).

### Tier B — affect / life-science / simulation (feeds AI personas, agents, hadara, games)
**Empty since 2026-12-22.** *(Ported → §1: bhava 3.0.0 on 2026-12-11; prani 2.0.0; then rasayan 2026-11-18, bodh / sangha / jantu / jivanu 2026-12-03, mastishk 2026-12-04, sharira 2026-12-05, vanaspati 2026-12-22 — each 2.0.0)*

### Tier C — physical-science stack (sovereign science)
**Empty since 2026-12-24.** *(Ported → §1, each 2.0.0: tanmatra, impetus, prakash, sankhya; then ushma, kimiya, pravash, bijli, 2026-11-12 → 11-18; tara, falak, kana, jyotish, 2026-12-18 → 12-21; brahmanda, dravya, pavan, badal, khanij, hisab-mimamsa, 2026-12-22 → 12-24)*

> **2026-12-10:** the wave the 2026-11-10 refresh recorded has landed.
> - **Ported → §1:** tanmatra (2.0.0, 2026-11-08), impetus (2.0.0, 2026-11-10), prakash and sankhya; then ushma (2026-11-12), kimiya (2026-11-13), pravash (2026-11-13) and bijli (2026-11-18), each 2.0.0. bijli, pravash and ushma were the three the operator scheduled on 2026-11-10.
> - **2026-12-21:** the astronomy and quantum group landed (tara, falak, kana, jyotish).
> - **2026-12-24:** the last six landed, brahmanda first and hisab-mimamsa last. No science library is in Rust any more.

### Tier D — audio / media

> **2026-07-05 status (supersedes the `[L]`/`[·]` markers in this tier):**
> **Cyrius-ported → §1:** dhvani (2.1.2 — full parity gated on the shabda + bhava
> ports), garjan (2.0), ghurni (2.0) [svara + nidhi already noted below].
> **Still Rust (local port targets):** shabda (2.0 — a dhvani-parity gate),
> shruti, ranga (1.0). **soorat (1.0) is Rust but re-homed to the games lane** —
> a *game* render engine, not the desktop path (desktop renders via mabda +
> sadish/rekha). **Still Rust, deferred to later (user, 2026-07-05):** tarang,
> jalwa, tazama. (aethersafta — media scene graph, Tier E — IS a Rust→Cyrius
> port target, correcting the state.md "not a port target" misnote; bhava, the
> other dhvani-parity gate, is in Tier B.)
> ⚠ **2026-09-27:** shabda, ranga and jalwa are Cyrius now (local `cyrius.cyml`); shruti, tarang and soorat are still Rust.
> ⚠ **2026-12-10:** soorat is Cyrius too — 2.0.0 (2026-12-04) draws through mabda's GPU layer with the Rust 1.2.0 WGSL shaders, the Rust crate frozen in `rust-old/`. shruti and tarang are still Rust.

shruti `[L]` (music DAW) · tarang `[L]` (media codec) · tazama `[·]` (video editor) — *(ported → §1: dhvani, garjan, ghurni, shabda, jalwa, ranga, svara + nidhi on 2026-07-03, and soorat 2.0.0 on 2026-12-04)*

### Tier E — apps / desktop / tools
aequi `[·]` · rasa `[·]` (image editor) · taswir `[·]` · nazar `[·]` (sysmon/task mgr) · rahd `[·]` (calendar/contacts) · vidhana `[·]` (system settings) · salai `[L]` (game editor) · kiran `[L]` (game engine; port in progress) · joshua `[·]` (game AI runtime) · mudra `[·]` (token/asset) · leela `[·]` (sports) · natya `[·]` (drama/narrative) · nyaya `[·]` (law/logic) · taal `[·]` (music theory) · kshetra `[·]` (geography) · aethersafta `[L]` (media compositing) · BullShift `[·]` (trading — see [`bullshift-split.md`](bullshift-split.md)) · delta `[·]` (code hosting) — *(ported → §1: aethersafha, shabdakosh, selah 1.0.0 on 2026-11-14, and raasta 2.0.0 on 2026-12-27)*

### Tier F — infra
sutra `[·]` (orchestrator) · sutra-community `[·]` — *(ported → §1: stiva, samay)*

---

## 3. Tier-A port plan (the ML/AI + serving path)

The rest of the ML/AI layer is already Cyrius (§1). Tier A is what's left, and it's the focus.

### ifran → training control plane — ✅ PORTED + SHIPPED 2.0.0 (2026-07-05)
- **Was:** Rust 1.3.0, AGPL; shelled all training math to Python; ~21 REST groups; owned zero math. **Is now:** ~1.9k lines of Cyrius (GPL-3.0-only; the Rust line was held at `rust-old/` and removed at 2.2.1, 2026-09-11) — jobs/store/datasets/sweeps/evals/prefs, proven by attn11+tarka+anukūlana running entirely as ifran jobs. Detail: [`ifran-port.md`](ifran-port.md) + ifran's port-ledger.
- **Becomes:** a Cyrius control plane — *thin over existing homes*, driving the sovereign siblings as jobs: lineage→**itihas**, serving→**hoosh**, marketplace→**mela**, fleet→**seema**, hashing→**sigil**, GPU→**mabda/ai-hwaccel**, checkpoint store→the model store.
- **✅ Decomposition decision (RESOLVED 2026-07-04, user):** **decompose at the port — the Rust monolith boundary does NOT carry across.** Every responsibility an existing home already owns leaves ifran at the port boundary (the itihas/hoosh/mela/seema/sigil/mabda mapping above; weight codec = **tula**). The remainder — the control-plane core (job manager/scheduler · checkpoint store over tula · dataset load/validate/curate · sweep runner · eval runner · preference/annotation store) — ports as **one repo**, with internal module boundaries drawn on those candidate seams, and **stays internal unless/until real second consumers produce themselves** (the standard second-consumer extraction trigger — the attn11→rosnet/rupantara, kii→chitra pattern). First expected extraction candidate when it triggers: the **checkpoint/model store** (named would-be consumers: the murti load-seam + hoosh).
- **Feeds SY:** SY currently HTTP-proxies external ifran (`routes/ifran_proxy.rs`); the port re-sovereignizes that seam.

### seema → edge fleet
- **Is:** Rust 0.1.0 (early). **Becomes:** Cyrius fleet mgmt — node registry, health, VRAM-aware placement, edge push; consumes **daimon** edge; the tentib-on-Pi distribution endgame (1.5x+ hardware). Depends on a model store + edge hardware → lags ifran.

### Supporting Tier-A ports
- **pramana** (statistics/probability) — the cognition-cluster stats sibling; an ML substrate the reasoning/eval work leans on. ⚠ Ported — Cyrius 2.0.0 on 2026-11-17.
- **agnosai** — **triaged 2026-07-05: deferred** (see the Tier-A row) — likely decompose-and-fold with the crew/DAG nugget as a daimon lane; not a standalone port by default. ⚠ Overtaken — ported whole, Cyrius 2.0.0 on 2026-08-14.
- **mneme / jnana** (RAG knowledge base / knowledge DB) — the retrieval gap; research-watch (ANN index over patra) — port when the retrieval lane opens. ⚠ mneme is Cyrius now; jnana is still a GitHub-only repo (last pushed 2026-03-30).
- **murti / tanur** — **not straight ports**: re-derived onto Cyrius as [`murti.md`](murti.md) (seam in hoosh; the Rust repo was deleted 2026-11-10) and [`tanur.md`](tanur.md) (puka app, deferred).

### Sequencing
```
ifran decomposition decision                        ← ✅ RESOLVED 2026-07-04
  (decompose to existing homes; control-plane
   core = one repo, internals second-consumer-gated)
        │
   [GAP #1: Type-3 weight-file format + importer]   ← ✅ M1 shipped 2026-07-02
        │                                              (tula = the weight codec the
        │                                               checkpoint store builds on)
        ├── ifran port  ← **OPENED 2026-07-04** ([`ifran-port.md`](ifran-port.md); M0 next)
        ├── pramana / agnosai(verify) / mneme(when retrieval opens)
        └── seema port  (edge-stage; lags; needs model-store + HW lines)
```
Both former blockers are now clear — the Tier-A path is open; the ifran port itself remains a user-triggered open (it is the biggest port on the board).

---

## 4. Cross-cutting gates (pace everything above)

- **Type-3 weight importer** — greenfield; #1 value; unblocks "run real models sovereignly" + the model store. **✅ CHARTER BUILT 2026-07-04:** chain shipped (tula 1.0.0 / rupantara 0.4.0 / anukūlana **1.0.0 STABLE**) — a real GPT-2-small imports, runs, **matches HF exactly** (fixture gate), **adapts** (FD-gated LoRA 8/8 + QLoRA over the NF4 4-bit base), **and persists** (signed NF4 ckpt + adapter via tula, bit-identical). The charter is FULLY built + frozen; post-1.0 headline = GGUF import (✅ shipped at anukūlana 1.1.0, 2026-07-05). Detail: [`type3-weight-import.md`](type3-weight-import.md).
- **tentib int-SIMD** — external cyrius-toolchain gate (integer SIMD); blocks tentib throughput, not correctness. ✅ Cleared 2026-07-06: cyrius 6.4.6/6.4.7 shipped `iv_dp8`, and tentib 0.4.1's ternary kernel beats the f64-SIMD matmul.
- **mabda GPU speedup** — needs matrix-core f64 / the NVIDIA-native arc (mabda 4.x); gates diffusion + scale.
- **dhancha + setu/aethersafha** — gates any desktop GUI (tanur, and desktop-tier apps in Tier E).

---

## 5. Explicitly NOT port targets

- **Games** (`cyrius-*`, 9): brynns-tale, chellys-beach-adventure, chellys-beach-dash, grapevine, nba-jam, stellar-swarm, sunset-drive, super-plumber-twins — separate games lane, tracked in [`shared-crates.md`](shared-crates.md). *(Several games are ALREADY Cyrius — bb, doom, polyomino, yeomans-descent, encom-hits — in §1.)*
- **SecureYeoman** (`secureyeoman`, `secureyeoman-community-repo`) — **stays Rust** (the progenitor/pinnacle product + integration/probe harness; not a port target).
- **Websites / personal / learning / forks** — agnosticos-org, cyriusb, lightoceanstudios, personal_site, pitw_ebook_site, npc_generator, offline_kb, PhotisNadi, plus the DevOps/Selenium/Go-learning forks. Out of scope.

---

## 6. Caveats & refresh

- **GitHub language is unreliable** for Rust-vs-Cyrius (linguist has no Cyrius); always confirm with a local `cyrius.cyml`. The `[·]` not-local rows are *probable* Rust — verify on clone.
- **Tiers are best-effort** from one-line descriptions; several repos could move (nidhi/sample, jnana/RAG, sankhya/math).
- This is a **snapshot** (2026-07-01), not live state — live per-repo versions/roles live in [`shared-crates.md`](shared-crates.md) + [`state.md`](../state.md).
- **Refresh:** re-run the org enumeration (`api.github.com/users/MacCracken/repos`, curl — never gh CLI), re-cross-reference against local `cyrius.cyml`, and move ported repos from §2 → §1.

---

*Software-side companion to the kernel/iron sovereignty path. The endgame is the whole backlog on Cyrius — the ecosystem being SecureYeoman decomposed and re-sovereignized from the metal up; see [[project_secureyeoman_progenitor_pinnacle]]. Tier A is the near-term focus; gap #1 (Type-3 importer) is the first build.*
