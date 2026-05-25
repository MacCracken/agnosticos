---
name: AGNOS Documentation Health
description: Living state of doc currency in the agnosticos repo — fresh / stale / archived / open-question, refreshed as docs are touched
type: state
---

# Documentation Health — agnosticos

> **Last refresh**: 2026-05-25 (root-version staleness sweep — README kernel badge + roadmap Cyrius-version drift; four touchpoints):
>
> **T1** `README.md` kernel badge `1.31.4 → 1.32.5` (agnos VERSION single-source-of-truth).
>
> **T2** `README.md:102` self-hosting status cell — was "Primary closed-beta blocker — gated on Cyrius **v5.12.x** bare-metal"; reframed to **public-beta scope / not a closed-beta gate** per roadmap §MVP + [[project_agnos_mvp_boot_to_shell]] (self-hosting = public beta) with the never-opened v5.12.x → **v6.0.x** correction.
>
> **T3** `docs/development/roadmap.md` body — ~7 `Cyrius v5.12.x` → `v6.0.x` refs (RISC-V rv64 + bare-metal target are in the **active v6.0.x** cycle; v5.12.x never opened, folded into v6.0.x per [[project_cyrius_5x_6x_boundary]]). Touched lines 120 (+ `5.10.44 pin → 6.0.1` in that one sentence), 205 (v5.11.x `Active → Done`, closed at 5.11.69), 206, 207, 293, 431, 432, 448. **Deliberately left frozen**: the self-disclaimed top-matter snapshot (lines 24/27, "kernel 1.29.0 / Cyrius v5.11.24") — the header already says to ignore it and defer to `state.md`.
>
> **Noted, not fixed this pass** (out of stated scope — staged for a later version-currency pass): the roadmap body's other scattered historical per-cycle pins/quotes were not chased; the doc explicitly defers live state to `state.md`.
>
> **T4** breakthrough doc-roll (separate, same session): agnos `CHANGELOG.md` + `state.md` + `iron-nuc-zen-log.md` captured the bite-7 broadcast-RX-proven iron result + honest L2 RX self-test; all 5 burn pcaps moved top-level → `docs/development/iron-nuc-zen-photos/`.
>
> Prior refresh entry (kept for traceability):
>
> **Prior**: 2026-05-22 (Stage 20 batch — article-tier + vidya field_notes sweep, post-1.32.x networking + storage-trio + MVP-gate iron-validation; seven touchpoints + two new field_notes entries):
> 
> **T1** held-outline mechanical drift on `articles/entity-vs-skynet-doom.md` — "Last verified" date 2026-05-06 → 2026-05-22; § 7 body version-cell pinning note added pointing at state.md; line 192 v5.10.x bare-metal reference → v6.x platform-expansion (project_cyrius_5x_6x_boundary). Body figures kept intact (held-outline status — promotes only when SY/WAD demo lands).
>
> **T2** held-outline mechanical drift on `articles/why-gigacenters.md` — "Last verified" date 2026-05-06 → 2026-05-22; status-line extended with body-figures-pinned + state.md pointer + iron-validation summary (storage trio + networking) + thesis-survives-larger-kernel note. Body left alone (held outline; receipts still pending murti+seema demo).
>
> **T3** structural extension on `articles/doom-in-cyrius.md` — added "Extension — 2026-05-22" subsection after the 2026-05-09 footer covering Cyrius v6.0.x landing (cyrc → cybs / cc5 → cycc rename ceremony), AGNOS MVP gate at Attempt 68 (cyrius gvar-init lesson w/ pointer to kernel.cyml/the_mvp_gate_at_attempt_68), storage-trio iron debuts (NVMe/AHCI/USB-MS), networking arc in flight (Attempt 92/93 DHCP gate fix verified). **Mid-edit correction per user feedback** — cyrius-doom is NOT at 5.7.48 anymore: pin graduated to 6.0.1 at v0.27.3 (2026-05-21), with Result<T,E> adoption at WAD IO/parse boundary + first use of v5.8.x sum types in doom's own code. Sprint 3 (Black Book v1.0 audit) still gated, but on typed-error rollout + optimization arc, NOT pin graduation.
>
> **T4** structural extension on `articles/sovereign-compiler-vs-brute-force.md` — added "Extension 2026-05-22 — v6.x landed, kernel iron-validated, MVP gate carries forward" subsection after the 2026-05-15 footer. Closes the "young kernel" framing line in the body — kernel now mounts real Linux ext4 partitions on real silicon, MVP gate green across 25 iron burns. Multi-source convergent audit pattern from feedback_redesign_dont_reinvent codified as shippable artifact (audits land BEFORE iron burns).
>
> **T5** structural extension on `articles/the-2-dollar-sd-card.md` — added "Extension 2026-05-22 — kernel on iron, storage + networking with the receipts" subsection. Three iron-validated milestones (MVP gate Attempt 68, storage trio cycle Attempts 80-91, networking cycle Attempts 92-93 in flight) + Cyrius v6.0.x landing. The Dandelion Core claim from the original article ("fits on a $2 SD card") no longer hypothetical — every layer between the SD card and the typed shell prompt has receipts.
>
> **T6** + **T7** — **two new vidya field_notes entries** in `/home/macro/Repos/vidya/content/cyrius/field_notes/kernel.cyml` (file grew 667 → ~960 lines):
>
> - **`the_mvp_gate_at_attempt_68`** (~210 lines) — bridges from `shell_on_iron`'s Attempt 29 cutoff through the xHCI silent-absorb phantom arc (Attempts 30-67, repair letters F-N) to the cyrius gvar-init-order discovery in Repair (O) cleanup pass and the function-wrapped banner pattern that fixed it. Codifies `feedback_stop_letter_laddering` (write the escape plan BEFORE the next falsification at ~5-letter depth, not after) + `feedback_cyrius_hands_off` (workaround in consumer, file upstream issue, never block on producer cadence) + the MVP-gate-stays-green discipline (25 consecutive iron burns without regression).
>
> - **`the_storage_trio_iron_debut`** (~280 lines) — covers Attempts 80-91 (1.31.x cycle): NVMe iron debut (one-shot clean), AHCI/SATA carry-forward triplet (Attempts 81 PARTIAL → 82 PASS), USB MS five-attempt arc (83-86 falsified → 87 PASS via Phase 2.8 eight-bug repair stack), no-regression burns 88+89, ext4 victory laps 90+91 (first end-to-end real-filesystem read on iron via mkfs.ext4-written NVMe partition). Codifies the multi-source convergent audit pattern per `feedback_redesign_dont_reinvent` (Linux + FreeBSD + OpenBSD + NetBSD + Haiku + spec — audit lands BEFORE iron burn as shippable artifact) + the AGNOS kernel-growth rule per `project_agnos_kernel_growth_rules` (kernel grows per native workload, never to chase Linux ABIs).
>
> **Deliberately deferred this stage**:
> - **`r8169_and_the_dhcp_gate`** field_notes entry — premature; networking arc is in flight at Attempt 94+ PENDING IRON. The lesson ("the next layer down is always there waiting; gate predicate bugs hide driver-level questions") is fully present but the arc hasn't closed. Lands at 1.32.1 cycle close.
> - **Most articles' "Since This Was Written" footers** — only the kernel-most-affected three articles got structural extensions (doom-in-cyrius, sovereign-compiler-vs-brute-force, the-2-dollar-sd-card). Other articles (methodology-is-the-trap, what-justifies-a-stdlib-foldin, the-price-of-porting-early, port-ledger-volume-2, etc.) have moving parts but the cyrius v6.x + AGNOS iron arc is the dominant new material — folded into the three kernel-thesis articles where it lands cleanest. Deferred articles get refreshed when their specific arc moves (e.g., what-justifies-a-stdlib-foldin updates with the next foldin landing).
>
> Prior refresh entry (kept for traceability):

> **Prior**: 2026-05-21 PM (post-kernel-week sweep, eight touchpoints — covers the 1.31.1→1.31.4 delta after a week of kernel-focused work): **T1** `README.md` — kernel badge `1.30.7 → 1.31.4`, Cyrius badge `5.11.59 → 6.0.1`, Path-C labelling retired from milestone row (sovereign UEFI is the only UEFI path now; nothing to disambiguate). **T2** `docs/AGNOS.md` — full version-cell sweep: kernel `1.30.5 (~365KB) → 1.31.4 (~510KB, open cycle)`, compiler `cc5 5.11.55 → cycc 6.0.1` (v6.0.0 cycle-open rename cybs/cycc 2026-05-19), bootstrap chain shortened (`seed → cyrc → bridge → cc5` retired; bridge step eliminated at cyrius v5.11.66, current chain `seed → cybs → cycc`), kernel subsystem table extended with NVMe / AHCI/SATA / USB-MS / GPT / VirtIO-modern / RAM-disk + iron debuts (Attempts 68/80/81/87), Technical Statistics dated 2026-05-21, Last-Updated footer refreshed. **T3** `docs/applications/gnoboot.md` — version `0.1.0 (2026-05-13) → 0.4.2`, Cyrius pin `5.11.53 → 6.0.1`, Iron Attempt 5 pending → MVP gate cleared at Attempt 68 + storage debuts 80/81/87, status section restructured (MVP done, FB-handoff observability done, Quiet-Boot scanout parked), Path C plan reference relabelled to "Sovereign UEFI plan" (file literal preserved). **T4** `docs/architecture.md` — Last Updated `2026-05-18 → 2026-05-21`; stripped redundant Version stamp. **T5** `docs/development/README.md` — Last Updated `2026-05-09 → 2026-05-21`; index extended with two new sections — *Iron Boot Bring-up* (iron-bring-up-process.md, iron-nuc-zen-log.md, iron-nuc-zen-log-mvp.md, iron-nuc-zen-photos/) and *Prior-Art Audits + Kernel Plans* (9 docs: path-c-sovereign-uefi, uefi-boot-prior-art, xhci-prior-art-audit, true-font-swap-plan, ahci-iron-burn-audit, usb-ms-iron-burn-audit, msc-reset-recovery-prior-art, ramdisk-virtio-modern-prior-art, path-a-elf64-multiboot2-archived). **T6** `docs/philosophy.md` — bootstrap chain at line 76 updated `seed → cyrc → bridge → cc5 (self-hosting)` → `seed → cybs → cycc (self-hosting)` per cyrius v5.11.66 chain shortening + v6.0.0 rename. **T7** Archive — `docs/development/planning/usb-hid-keyboard-driver.md → docs/archive/usb-hid-keyboard-driver-shipped.md` (git mv, archive notice prepended). All 5 phases shipped + MVP gate cleared on iron at Attempt 68 (2026-05-18, agnos 1.30.9); planning doc was fossil. `planning/README.md` Kernel-scope row repointed to archive + note about prior-art-audit pattern superseding the explicit kernel-plan table. **T8** scripts/build.sh — `Path-C` labelling retired from comments and `Boot:` echo (sovereign UEFI is just "the UEFI path" now). **Tier 3 (articles)** deliberately skipped this sweep per user. Earlier 2026-05-20 sweep (post-1.31.1 code-complete, T1-T4 there): preserved below for audit history.

Prior refresh entry (kept for traceability):

> 2026-05-20 sweep — post-1.31.1-code-complete, four touchpoints: **T1** agnos `state.md` full body sync (v1.30.7 → v1.31.1 era — Open Investigation rewritten with MVP-gate-cleared / NVMe-iron-debut framing + parked AMD Zen scanout pin + AHCI iron-burn-audit pointer, Build artifacts table extended through 1.31.1 with bookmark cuts only, Subsystem status expanded 35 → 40+ rows incl. NVMe / AHCI / GPT / block-layer dispatch, Source rollup 49 → 66 .cyr files + 6,306 → 15,048 lines, Ecosystem block updated for cyrius 6.0.1 / kernel-pin 5.11.x bedrock, In-flight table rebuilt with AHCI iron debut #1 / AMD Zen scanout #2 / SMP AP wakeup #3 / Process derive #4, Recently closed catalogs 1.30.8 → 1.31.1 inclusive, closing "What changed" rewritten); **T2** agnos `roadmap.md` body sync (Current header subsystem count + gnoboot version + iron-validation framing refreshed; Shipped arc table adds rows for v1.30.8 / .9 (MVP GATE HIT) / .10-12 / 1.31.0 / 1.31.1; 1.30.x Arc Recap reframed "iron-validated except CCE gate" → "MVP gate hit at Attempt 68 via cyrius gvar-init-order fix"; Next-cycle table replaces xHCI #1 with AHCI iron debut audit + adds USB MS / ext2 as planned-1.31.2/3; 1.31.0-KASLR-Option-A section reframed as "slot TBD on cyrius v6.1.x PIE track" with second slot-move documented; Security Hardening note aligned); **T3** agnosticos `CLAUDE.md` Standalone Repos table — added bannermanor / hapi / darshana rows (Native, 2026-05-20 v6.0.x leading-edge cluster); trimmed mabda version-specific note per intentionally-version-free convention; **T4** new doc `ahci-iron-burn-audit.md` drafted (11 sections covering Phase 1-4 risk surface, LBA-5 sentinel write danger byte-for-byte, AHCI_RW_DEMO compile-gate mitigation proposal matching KTEST/XHCI_VERBOSE pattern, expected iron output, CMOS checkpoint trail 0x4B → 0x50). Cross-linked from agnos CHANGELOG [Unreleased] § AHCI Phase 4 + agnosticos `state.md` 1.31.1 closing handoff. Earlier 2026-05-18 sweep (xHCI Enable Slot CCE framing): preserved below for audit history. | **Refresh cadence**: when docs are touched, update the affected row.
> **Scope**: This repo only (`agnosticos`) — the entire `docs/` tree plus root-level files (README, CHANGELOG, CLAUDE.md, etc.). Per-subsystem docs live in their own repos and are not audited here. State of cross-repo Cyrius pin/version drift lives in [`development/state.md`](development/state.md), not here.
>
> **Relocated 2026-05-09**: previously at `docs/development/doc-health.md`. Moved to `docs/doc-health.md` so the location reflects the actual scope (the whole genesis-repo doc tree, not just `docs/development/`).

This is a **ledger**, not a one-time audit. Rewrite-in-place as docs change. Per [*Docs Go Stale Before the Commit*](articles/docs-go-stale-before-the-commit.md) and [*Your Docs Are About to Rot*](articles/your-docs-are-about-to-rot.md), a doc-set this size needs an explicit health surface or it rots silently.

---

## At a glance — 2026-05-09 inventory

**~265 markdown files** across the repo (count post-re-org: −2 from `docs/architecture/kernel-layers.md` + `docs/os/README.md` deletions). Bucket counts (after 2026-05-06 audit pass — Stages 1–15):

| Bucket | Count | What it means |
|---|---|---|
| ✅ **Fresh / refreshed in this audit** | ~165 | Includes 2026-05-06 audit (~135 items) + 2026-05-09 sweep (+~30 items: doc-health relocation, 3 re-org actions, README/AGNOS/CHANGELOG version refresh, state.md cycle refresh, first-party-standards Cyrius-first rewrite, shared-crates 12-version bump + 2 new repos, libs/README.md, history/timeline cycle extension, SECURITY.md CVE callout, sprint-history Cyrius-era summaries, iso-pipeline blockers, summer-2026-arc cycle re-cast, 4 articles cycle-bump, planning/{joshua,murti,pdf-suite,hadara,tanur,roadmap,README,shared-crates,first-party-{standards,documentation},example_claude}). |
| 🟡 **Stale — refresh in place** | 0 | Cleared. |
| 🟠 **Read-through outstanding** | ~25 | Light skim remaining on guides/* (fossil-noticed), infrastructure/* (fossil-noticed), dev/os/* (Stage 8 batch), creative/, vision/* (long-range planning), .github templates. None known to be wrong. |
| ⏸️ **Deferred** | 2 | `planning/agnostic-integration.md` + `planning/bullshift-split.md` — both deferred per user direction until desktop is shipping. |
| 🔵 **Probably evergreen** | ~25 | Philosophy, thesis, code-of-conduct, .github templates — re-read pass annually, not weekly. |
| 📦 **Archive — frozen by design** | ~36 | `docs/archive/`. Verified — nothing misclassified. |
| ❓ **Open strategic question** | 0 | All 4 strategic questions (lib doc pattern, app doc inventory, ADR posture, entry-point refresh) resolved in this audit. Q4 (release-vision compass) closed in Stage 5. |

Numbers approximate; rolls up from the per-tier tables below.

**Structural changes (2026-05-09)**:
- ✅ `docs/development/doc-health.md` → `docs/doc-health.md` (relocated; whole-tree scope reflected in location).
- ✅ `docs/architecture/kernel-layers.md` → inlined into `docs/architecture.md` § Kernel Layers (singleton subdir deleted).
- ✅ `docs/os/README.md` → deleted (10-line stub redundant with `docs/architecture.md` § Named Subsystems).
- ✅ `docs/development/applications/` → `docs/development/planning/` (rename — name better reflects pre-v1 forward-looking content; sibling dir collision with `docs/applications/` resolved). 73 files / 108 cross-refs updated.
- ✅ `docs/development/first-party/first-party-documentation.md` — codified the doc-health.md convention (location, header pattern, when to scaffold) so smaller repos can adopt it cleanly.

**Stages complete (2026-05-06)**:
- ✅ Stage 1 — Entry-point doc refresh (README, AGNOS, architecture, installation/README → 🟡 to ✅).
- ✅ Stage 2 — ADR-008 (Cyrius pivot) drafted; ADR-001 marked partially superseded; ADR README index updated.
- ✅ Stage 3 — App README refresh (added Status column, fixed Vidhana drift, corrected Ifran display name).
- ✅ Stage 4 — Lib doc cleanup (deleted version lines from 56 files; registry tables now sole source of truth for versions).
- ✅ Stage 5 — release-vision.md fossil notice updated to point at roadmap.md as the compass (closes the unfulfilled-promise gap).
- ✅ Stage 6 — CLAUDE.md inline kernel sizes removed (was "260KB"; deferred to state.md per its own "no volatile state" principle).
- ✅ Stage 7 — CHANGELOG.md new entry [2026.5.6] covering Cyrius v5.7→5.9 cycle progression, beta rescope, doc audit work.
- ✅ Stage 8 — `docs/development/os/` batch (11 files): bulk-deleted version lines from 9 bulleted-pattern files (aegis, aethersafha, agnova, ark, mela, nous, samay, seema, takumi); refreshed phylax (Rust → Cyrius-native v1.0.0; 5 crates → 5 modules); refreshed zugot (recipe-DB framing, no versioned-crate semantics).
- ✅ Stage 9 — `docs/development/guides/` batch (5 files): 3 had accurate fossil notices (agent-development, kernel-guide, testing); refreshed kernel-guide fossil notice (1.22.0/260KB → state.md pointer); added drift notice to mcp-tools-reference (71 → ~144 tools); added fossil notice to science-crate-specs (Rust-era scaffolding).
- ✅ Stage 10 — `docs/development/infrastructure/` batch (4 files): all 4 had accurate fossil notices; refreshed rpi4-runner-setup fossil notice to reflect Cyrius cross-compilation now partly shipped (v5.5.x multi-platform), RISC-V + bare-metal still queued (v5.10.x).
- ✅ Stage 11 — `docs/development/planning/` batch (~12 planning docs): hadara updated (was "Scaffolded 0.1.0"; now "Released — Cyrius-native v1.0.0" per state.md); applications/roadmap.md drift removed (crate count "76 total / 55 at v1.0+" pulled in favor of shared-crates.md as source). Other planning docs verified — Status: Scaffolded framing on tanur/joshua/murti is accurate; first-party-standards/-documentation are current; bullshift-split, pdf-suite, agnostic-integration are accurate planning artifacts.
- ✅ Stage 12 — `docs/development/vision/` batch (12 files): all correctly labeled Vision/Theoretical/Future-consideration; one factual drift fixed (space-infrastructure.md "AGNOS at 204KB" → "~248KB at v1.26.1" with state.md pointer); release-vision.md fossil pointer was already updated in Stage 5.
- ✅ Stage 13 — history.md, timeline.md, sprint-history.md: history.md and timeline.md got post-Beltane milestone entries (Cyrius v5.5.x multi-platform → v5.6.x optimization arc → v5.7.0 sandhi-fold → kernel 1.26.1 → v5.8.x 66-patch arc → v5.9.0 niyama-fold → beta rescope), footer dates refreshed to 2026-05-06; sprint-history.md fine as-is (already pairs with CHANGELOG per its footer).
- ✅ Stage 14 — `docs/security/` batch (5 files): 4 already had accurate fossil notices; security-guide.md got CVE-2026-31431 structural-immunity note pointing to state.md.
- ✅ Stage 15 — CONTRIBUTING.md (`cc3` → `cc5` reference fix), SECURITY.md verified (mostly evergreen), iso-pipeline.md status note refreshed (Stage 0 implemented + Stage-4-only first cut planned + CHANGELOG 2026.4.27 26/26 components ready).
- ✅ Stage 19 — spring-cleaning batch (8 items):
  - **CLAUDE.md Standalone Repos table** — embedded counts/sizes in Role column ("kybernet | PID 1 binary (486KB, 140 tests, 46 benchmarks)") cleaned to pure role descriptions; added mela/seema/samay rows; added pointer note that the table is intentionally version-free with state.md / shared-crates.md as live source.
  - **Verified clean (no audit needed)**: `Makefile`, `.github/workflows/{ci,release}.yml` — all post-Cyrius-pivot, no Rust references. `scripts/cyrius.cyml` is an active engineering pin (5.8.0); not touched.
  - **Planning docs spot-check**: tanur/joshua/murti still at "Scaffolded (0.1.0)" — accurate, no drift.
  - **first-party-documentation.md** — codified two new conventions: "Since This Was Written" footer pattern (with template) + "Last Updated" header convention (per doc type).
  - **Vidya field-notes link sweep** — 1 stale URL fixed in `docs/AGNOS.md` (was pointing at `field_notes.toml` single-file path; now directory). Other vidya links in articles already had corrective parentheticals.
  - **Forward doc-policy commitments section** added to `doc-health.md` — captures the Rust-era archive purge plan ("after a few tagged GA releases past Beta") so the compressed beta timeline doesn't leave it forgotten.
  - **Memory saved**: `feedback_doc_audit_discipline.md` captures the ledger pattern, lib-doc precedent, "Since This Was Written" footer, tier bucketing, stage-based execution, what-to-leave-alone — so future audit sessions don't re-derive the discipline.

- ✅ Stage 18 — heavy ecosystem-wide sweep (10+ files): refreshed `philosophy.md` (kernel size, Cyrius cycle paragraph, "as of" date), `thesis.md` (kernel + compiler versions, shipped/in-flight ledger including foldin pattern + closed/public beta), `design-patterns.md` (4 instances of "260 KB" → "248 KB"), `AGNOS.md` (repo-structure section, core subsystems table mabda 2.1.2 → 2.4.1 / abaco 2.0.0 → 2.2.x, pending-port table reframed with bhava added and phylax/shakti/hisab moved to "recently shipped", compiler section cc3 → cc5 / 373KB → ~741KB / stdlib reflects three foldins, kernel section 260KB → 248KB, shared-crates count → defer-to-registry pointer), `architecture.md` (diagram), `installation/system-requirements.md` (kernel row), `iso-pipeline.md` (cc3 → cc5 across 4 instances, kernel size in artifact table), `roadmap.md` (4 lines: kernel-shipped header callout, ports-table kernel row, blocker-cleared chain, named-subsystems table agnos row), `installation/troubleshooting.md` (2 cc3 references → cc5 with historical note), `architecture/kernel-layers.md` (kernel-size comparison table). Article body refreshes per user "heavy sweep" directive: `the-2-dollar-sd-card.md` "What We Know" section refreshed (kernel v1.22.0 → v1.26.1 + CVE-2026-31431 immunity note), `memory-should-be-sovereign-too.md` body table refreshed inline (kernel/compiler/sigil/sankoch versions; pointer to state.md added).

- ✅ Stage 17 — article review pass (19 files in `docs/articles/`, ~38K words total):
  - **Batch A — mechanical 248 KB drift fix**: `the-2-dollar-sd-card.md`, `python-in-the-bootstrap.md`, `sovereign-compiler-vs-brute-force.md` — kernel size in "Since This Was Written" footers corrected from 260 KB to 248 KB.
  - **Batch B — light tech refresh**: `why-gpu-belongs-in-the-stdlib.md` got a "Since This Was Written" footer noting the v5.6.x → v5.9.0 progression and the three stdlib fold-ins. `the-price-of-porting-early.md` Cyrius timeline block (Case Study section) refreshed from "v5.7.0 (queued)" tail through to v5.9.0 + v5.10.x reservation. `memory-should-be-sovereign-too.md` got a "Since This Was Written" footer with body-table currency notes (sigil 2.9.1→2.9.4, Cyrius v5.6.17→v5.9.0, sankoch 2.0.1→2.2.4, kernel 1.22.0/260KB→1.26.1/248KB).
  - **Batch C — structural tightening**: `micro-work-and-agent-deferment.md` "How to cite" section reduced from 9-bullet anchor enumeration to a 1-paragraph note pointing at the most-cited section. ~10% length reduction; intent preserved.
  - **Held outlines (deliberately untouched)**: `entity-vs-skynet-doom.md`, `why-gigacenters.md` — explicitly held until trigger events fire.
  - **Working file untouched**: `_outlines.md`.

- ✅ Stage 16 — index/registry refresh + broken-link sweep:
  - `docs/architecture/kernel-layers.md` status line: v1.22.0/260KB → v1.26.1/248KB with state.md pointer.
  - `docs/development/README.md` index refreshed: added state.md, doc-health.md, summer-2026-arc.md, iso-pipeline.md, iso-stage4-plan.md, first-party-documentation.md to active lists; removed "78-crate registry" stale; updated os/ description.
  - `docs/development/os/README.md` restructured: removed Version column from all 11 subsystem tables (defer to state.md/shared-crates.md per lib-doc precedent); refreshed port-status summary (22+ → 30+); phylax noted as Cyrius-native (no longer Rust); sankoch/agnova/zugot/takumi statuses corrected.
  - `docs/applications/libs/LICENSE-FIXES.md` archived to `docs/archive/license-fixes-rust-era.md` with banner explaining all items moot post-Cyrius pivot. archive README index updated.
  - **Broken-link fixes**: SUPPORT.md (referenced non-existent `docs/agent-runtime.md` and `docs/troubleshooting.md`); CONTRIBUTING.md "Documentation Locations" section confused per-repo conventions with genesis-repo paths (rewritten to enumerate genesis tree honestly + pointer to first-party-documentation.md for per-repo conventions); mcp-tools-reference.md (referenced non-existent `docs/api/explorer.html`); joshua.md (stale `userland/agent-runtime/src/` path → current `/home/macro/Repos/daimon/`).

**Open** (very small surface remaining):
- ~10 truly evergreen items (philosophy, thesis, code-of-conduct, .github templates, creative/, articles in dated-artifact bucket) — sample-check, no urgent edits expected.
- CHANGELOG historical entries reference long-dead paths (docs/agent-runtime.md, docs/api/) — leave alone, they're historical.

---

## Tier 1 — Structural docs (root + /docs root)

| File | Last touched | Status | Action |
|---|---|---|---|
| `README.md` | 2026-05-18 | ✅ Fresh | **Refreshed 2026-05-18 (doc-staleness audit S4 — lib-doc precedent sweep)**: Stack-table Version column dropped (defer to state.md + shared-crates.md), Architecture ASCII diagram version cells stripped, badges bumped (Kernel 1.30.5 → 1.30.7, Cyrius 5.11.55 → 5.11.59), Security section version cells removed (defer to state.md), Milestone table reflows (sovereign boot pipeline → Path-C UEFI handoff via gnoboot; security stack → kavach/sigil/libro/aegis at v1.0+). Previous refresh 2026-05-06: badges, architecture diagram, stack table, security versions, beta target. |
| `CHANGELOG.md` | 2026-05-11 | ✅ Fresh | **New [2026.5.11] entry 2026-05-11** covering v5.10.x cycle close (50 patches, three arcs) + v5.11.x open (stdlib annotation arc + kavach P1 sandbox wrappers at .0); state.md refresh; typed-simd ABI substrate framing; new article slots (v5.10.x three-arc retro + typed SIMD codec-substrate piece); outline #6 added to `_outlines.md`. Earlier `[2026.5.9]` entry retained. |
| `CLAUDE.md` | 2026-05-11 | ✅ Fresh | **Touched 2026-05-11**: Cyrius release line refreshed (was "v5.8.x active — optimization, math, language fixes cycle"; now "v5.11.x active — stdlib annotation arc + consumer-issue closeout" with v5.10.x three-arc retro callout). State-table version cell still intentionally points to state.md per established pattern. |
| `CONTRIBUTING.md` | 2026-05-09 | ✅ Fresh | **Touched 2026-05-09**: doc-health row separated from Developer-docs row to surface the convention; doc-health pointed at new `docs/doc-health.md` location. |
| `SECURITY.md` | 2026-05-09 | ✅ Fresh | **Refreshed 2026-05-09**: CVE-2026-31431 structural-immunity section added (Notable Hardening callout + 6th defense-in-depth layer + canonical absence-by-design pattern). Last Updated bumped + Next Review pushed to 2026-08-09. |
| `SUPPORT.md` | 2026-03-11 | 🔵 Evergreen | Operational pointers. Re-check links. |
| `CODE_OF_CONDUCT.md` | (unverified) | 🔵 Evergreen | Standard. |
| `docs/AGNOS.md` | 2026-05-06 | ✅ Fresh | Refreshed 2026-05-06: lead paragraph (cc5, 248KB), header table (kernel/compiler versions, status), dependency comparison rows, history table (added 5 milestones since Beltane through 2026-05-06), bootstrap chain, core subsystems table, kernel size discussion ("248KB is the honest size at v1.26.1"), statistics block (rounded values + pointer to state.md), Last Updated. |
| `docs/architecture.md` | 2026-05-18 | ✅ Fresh | **Refreshed 2026-05-18 (doc-staleness audit S4 — lib-doc precedent sweep)**: header bumped to 2026-05-18 / 2026.5.18; ASCII kernel-block dropped version+size cells; Named Subsystems section heading-versions stripped (`### ark — Unified Package Manager (v0.8.0, Cyrius)` → `### ark — Unified Package Manager`); Technology Stack table Kernel + Compiler rows defer to state.md for version + size; Pending Cyrius Ports table version column removed; Boot Flow updated for Path-C / gnoboot; Design Decisions section version cells stripped; aegis status bumped (scaffold → Cyrius-native 1.0+, May 2026). Previous refresh 2026-05-09: kernel-layers content inlined; 2026-05-06: initial. |
| `docs/design-patterns.md` | 2026-05-09 | ✅ Fresh | All flagged patterns already present from Stage 19 (sibling-distfile fold covers sandhi/vani/niyama; Om-cyclone covers starship-prompt convention). Absence-by-design pattern from CVE-2026-31431 still gated on host-defconfig pinning per state.md. Date bump only. |
| `docs/philosophy.md` | 2026-04-22 | 🔵 Evergreen | Ideology, not status. Re-read pass annually. |
| `docs/thesis.md` | 2026-04-22 | 🔵 Evergreen | Same. |
| `docs/history.md` | 2026-05-09 | ✅ Fresh | **Refreshed 2026-05-09**: Key Milestones table extended with v5.9.x close (44 patches) + v5.10.x REAL TYPE SYSTEM arc opener; Development Pace paragraph updated; "~76 crates" drift replaced with 80+ pointer to registry. |
| `docs/timeline.md` | 2026-05-09 | ✅ Fresh | **Refreshed 2026-05-09**: Stdlib Foldin Cycle table extended through 2026-05-09 (v5.9.x close, v5.10.x REAL TYPE SYSTEM arc, v5.11/v5.12 reservation slip, doc tree re-org); Pace section adds week-5 Cyrius era entry. |
| ~~`docs/os/README.md`~~ | — | 🗑️ Deleted | **2026-05-09**: deleted (10-line stub redundant with `docs/architecture.md` § Named Subsystems). The one inbound link from `docs/development/os/README.md` repointed at the architecture-section anchor. Subdir removed. |

---

## Tier 2 — Operational docs (`docs/development/`)

> **Important framing (per user 2026-05-06)**: Files under `docs/development/planning/` are **pre-v1 / forward-looking planning docs** — apps that may ship later, not vapor or candidates for archival. Treat 🟠 read-through here as "verify the planning is still the intent," not "candidate to delete." Subjects in `docs/applications/` (no `development/`) are the consumer-facing app surface; that's where shipped vs. scaffolded distinctions matter.

| File | Last touched | Status | Action |
|---|---|---|---|
| `roadmap.md` | 2026-05-17 | ✅ Fresh | **Touched 2026-05-17**: Phase 1-5 status table refreshed from stale "Attempt 30 burn pending" baseline to actual state (Phases 1-3 landed + iron-validated, Phase 3 iron-blocked by silent-absorb arc / 12 hypotheses falsified, Phases 4-5 landed in 1.30.5 + QEMU-validation-surface, Phase 5 closes the typeable gate). Stale "1.30.1 ships when" gate replaced with iron-cadence framing pointing at `iron-nuc-zen-log-mvp.md` § Attempt 54 prep. 1.30.x section header retained as cycle-arc framing. |
| `state.md` | 2026-05-18 | ✅ Fresh | **Refreshed 2026-05-18 (FF→QQ arc + audit-result framing)**: header rewritten three times across the day (NN+OO bundle falsification → vendor-cap dry well → MSI-X audit divergence found → QQ candidate staged). Cycle slot 8 updated for Attempts 56-62 cmd-path arc; QQ + QQ'' MSI-X table programming staged but not yet burned; PP heavy-hammer DMA UC remap as bottoming-out path. Cyrius 5.11.59 active. Previous refresh 2026-05-17: agnos 1.30.4 H1-H4 + 1.30.5 Phase 4/5 + Attempt 54 prep. |
| `summer-2026-arc.md` | 2026-05-09 | ✅ Fresh | **Refreshed 2026-05-09**: TLS-arc framing retired (TLS shipped via sandhi-fold v5.7.0); B10 superseded; Critical-path graph updated to v5.10.x → v5.11.x → v5.12.x; Alignment table re-cast for current cycle reality; biggest-risk and derail sections updated; May 1 Beltane target replaced with closed-beta-cut framing. |
| `sprint-history.md` | 2026-05-09 | ✅ Fresh | **Refreshed 2026-05-09**: Cyrius Era cycle summaries appended (v1.0 → v5.0 + ecosystem boot; v5.5.x multi-platform; v5.6.x optimization arc; v5.7.x sandhi-fold + 51 patches; v5.8.x 66-in-4-days; v5.9.x catchup + niyama; v5.10.x REAL TYPE SYSTEM arc in flight). |
| `monolith-extraction.md` | 2026-04-17 | 🗄 Archived | **Moved to `docs/archive/` on 2026-05-12** — historical milestone, extraction completed 2026-04-01. Live work tracked in `state.md` + `iron-nuc-zen-log-mvp.md` (the iron log was renamed to `-mvp.md` at MVP gate; `iron-nuc-zen-log.md` is now the active post-MVP log). |
| `iso-pipeline.md` | 2026-05-09 | ✅ Fresh | Refreshed 2026-05-09: cc5 size + version bump (v5.9.0/741KB → v5.10.24/783KB), blockers table updated (phylax/shakti/sankoch shipped; aegis graduated; multi-platform codegen shipped at v5.5.x), bare-metal reservation slipped to v5.12.x, May 1 boot target superseded by two-stage beta rescope. |
| `iso-stage4-plan.md` | 2026-04-28 | 🔴 In-flight | D1–D4 decisions pending user input per roadmap callout. **Not stale — blocked.** |
| `iron-bring-up-process.md` | 2026-05-15 | ✅ Fresh | **NEW 2026-05-15** — generic process example for bringing AGNOS up on a new hardware target. Distilled from the NUC AMD Zen arc (Attempts 1–29) post-cycle-close. Patterns: diagnostic-channel ladder, repair-letter convention, premise-audit gate, MVP-to-X gap re-audit, walls common to UEFI x86_64 targets, Cyrius-side gotchas. Companion to `iron-nuc-zen-log-mvp.md` (the canonical example arc). Read alongside `uefi-boot-prior-art.md`. |
| `iron-nuc-zen-log-mvp.md` | 2026-05-19 (cap) | 🗄 Capped | NUC AMD (Beelink SER / archaemenid) target — MVP-era log, **Attempts 1–68, ~7,375 lines**. Frozen historical record from project start through closed-beta MVP gate (Attempt 68 / agnos 1.30.9 / typeable shell on iron, 2026-05-18). Successor: `iron-nuc-zen-log.md`. Capped 2026-05-19. Photo dir: `iron-nuc-zen-photos/` (cataloged at `iron-nuc-zen-photos/README.md`). |
| `iron-nuc-zen-log.md` | 2026-05-19 (open) | 🆕 Active | Post-MVP iron bring-up log. Picks up where `-mvp.md` left off. First attempt (#69) lands when a 1.30.10 framebuffer-refresh burn is proposed. Open carry-forward from MVP era: fb refresh quality (1.30.10), VGA-vs-HDMI handoff (1.30.11 hardening), glyph-to-font extraction (post-1.30.11), aarch64 boot test (Pi SSH blocked), cyrius user-binary ELF cleanup. |
| `path-c-sovereign-uefi.md` | 2026-05-15 | ✅ Fresh | Path C design doc — the AGNOS sovereign UEFI handoff (gnoboot PE32+ → kernel via 80-byte boot-info struct in RDI). Current production path. Updated 2026-05-13 with Diagnosis 2 closure (Path A→C pivot rationale). Read first when starting any UEFI x86_64 bring-up. |
| `path-a-elf64-multiboot2.md` | 2026-05-13 | 🗄 Archived in place | Path A (GRUB MB2-EFI + ELF64 + EFI64 entry tag). **Dead-end approach** — strict-W^X UEFI faults inside `grub_relocator64_efi_boot`. Retained as prior art: explains why Path C exists. Header carries "DO NOT use to start a new bring-up" notice. |
| `uefi-boot-prior-art.md` | 2026-05-14 | ✅ Fresh | Industry comparison: Linux EFI stub, FreeBSD `loader.efi`, OpenBSD `BOOTX64.EFI`, Windows `winload.efi`, Limine. AGNOS converged on the same architectural shape via Path C. Read first when starting any UEFI x86_64 bring-up. |
| `xhci-prior-art-audit.md` | 2026-05-18 | ✅ Fresh | **NEW 2026-05-18** — convergent-prior-art audit doc for the xHCI cmd-path silent-absorb arc on AMD FCH 1022:1639 (archaemenid). Four-source diff (Linux v6.13 + FreeBSD HEAD + Haiku master + EDK2 master) of register-write ordering between reset-complete and R/S=1. Surfaced two convergent divergences (ERDP-before-ERSTBA per 3-of-4; CRCR-after-IMOD per 2-of-4) staged as Repair (NN) for Attempt 62 (falsified). Closed by cyrius v5.11.64 gvar-init-order fix → MVP gate hit at Attempt 68; the prior-art-audit pattern (diff against ≥2 independent impls; bundle only convergent divergences) is the durable framework, distinct from the specific-bug closeout. |
| `ahci-iron-burn-audit.md` | 2026-05-20 | ✅ Fresh — **NEW** | **NEW 2026-05-20** — pre-burn safety audit for the first AHCI/SATA iron exercise on archaemenid's `sda` 1.8 TB SSD. 11 sections: Phase 1-4 code surface table, LBA-5 sentinel write danger byte-for-byte (lands at GPT partition entries 12-15 under standard layout → corrupts array CRC32), `AHCI_RW_DEMO` compile-gate mitigation matching KTEST/XHCI_VERBOSE pattern, expected iron output, CMOS checkpoint trail (0x4B → 0x50), success/partial/failure rubrics, explicit exclusions. Awaits §4-patch decision before burn scheduling. Companion to `iron-nuc-zen-log.md` § Attempt 80 (NVMe iron debut precedent). |
| `planning/usb-hid-keyboard-driver.md` | 2026-05-17 | 🟠 Plan complete | **All 5 phases landed** across agnos 1.30.0–1.30.5: Phase 1 (PCIe discovery) → Phase 5 (HID-usage→PS/2 translation + `kb_buf` feed). Iron-side blocker remains: archaemenid USB2 silent-absorb gates Phase 3 enumeration completion, so Phases 4/5 dormant on this hardware (compile-verified; QEMU xhci-pci is the active validation surface). Iron-progress tracking moves to `iron-nuc-zen-log-mvp.md` (the MVP arc captured the silent-absorb work) and continues in `iron-nuc-zen-log.md` for post-MVP; this doc keeps the architectural-decision record. Status header refreshed 2026-05-17. |
| `README.md` | 2026-05-09 | ✅ Fresh | Index doc; "78-crate registry" drift removed in earlier pass; verified clean 2026-05-09 with planning/ rename reflected. |
| `planning/shared-crates.md` | 2026-05-17 | 🟡 Stale | **Last full refresh 2026-05-09** (12 version bumps + darshana / cyim-lsp added). Touched 2026-05-17 for agnos 1.30.5 row only. Larger pin-cluster drift still pending per `state.md` 2026-05-11 eve snapshot: agnostik 1.2.0→1.2.2, agnosys 1.2.1→1.2.6, sigil 3.1.0→3.1.1, sankoch 2.0.0→2.2.5, libro 2.0.5→2.6.3, sandhi 1.3.0→1.3.4, niyama 1.0.1→1.0.2, aegis 0.8.2→**1.0.0**, cyim 1.6.7→1.7.0, chakshu 0.2.0→0.3.0, darshana 0.2.0→0.3.0, **+ argonaut 1.7.0 + kybernet 1.2.1**. Schedule full sweep next time this doc is touched. |
| `first-party/first-party-standards.md` | 2026-05-09 | ✅ Fresh | **Full Cyrius-first rewrite 2026-05-09**: 1109 lines (mid-transition, ~70% Rust) → 972 lines (Cyrius-only). Rust archive at `docs/archive/first-party-standards-rust-era.md`. Replaced Cargo.toml/cargo/criterion/thiserror/anyhow/tracing with cyrius.cyml/cyrius commands/.bcyr/sakshi. |
| `first-party/first-party-documentation.md` | 2026-05-09 | ✅ Fresh | **Refreshed 2026-05-09**: doc-health.md convention codified — table row + body section + FAQ-lookup-table entry (location at `docs/` root, header pattern, when-to-scaffold guidance for smaller repos). |
| `first-party/example_claude.md` | 2026-05-09 | ✅ Fresh | Verified 2026-05-09: fully Cyrius-current (cyrius.cyml format, sakshi, .tcyr, no Rust-era tokens). Template by design — no Last Updated footer needed. |
| `planning/agnostic-integration.md` | 2026-03-08 | ⏸️ Deferred | Per user 2026-05-09: "same as agnostic" — defer until desktop is working. References `llm-gateway` daemon (now hoosh) and `userland/` paths (extracted 2026-04-01); rewrite scheduled for after desktop ships. |
| `planning/hadara.md` | 2026-05-09 | ✅ Fresh | Verified 2026-05-09: fossil notice (2026-05-06) remains the right framing — design rationale that drove v1.0 ship; for shipped capabilities, see hadara repo. |
| `planning/joshua.md` | 2026-05-09 | ✅ Fresh | Verified 2026-05-09: design intent unchanged; **kiran shipped 1.0.0** noted in footer (engine dependency no longer a forward-looking gate); joshua itself still at 0.1.0 scaffold. |
| `planning/murti.md` | 2026-05-09 | ✅ Fresh | Verified 2026-05-09: design intent unchanged; consumer deps all at v1.0+ noted in footer. |
| `planning/pdf-suite.md` | 2026-05-09 | ✅ Fresh | Verified 2026-05-09: design intent unchanged; P0 status retained; design-phase footer note added. |
| `planning/agent-injection-defense.md` | 2026-05-10 | ✅ Fresh | **NEW 2026-05-10**: full design spec for encoded-prompt-injection defense (six-layer plan across phylax / hoosh / t-ron / kavach / libro / agnostik). Triggered by 2026-05 incident (third-party AI agent drained $200K via Morse code in tweet). Roadmap entry at Phase 15A. |
| `planning/tanur.md` | 2026-05-09 | ✅ Fresh | **Refreshed 2026-05-09**: 39 occurrences of `Irfan/IrfanConnection/irfan.sock/irfan.local` → `Ifran/IfranConnection/ifran.sock/ifran.local` (canonical name from registry). |
| `planning/bullshift-split.md` | 2026-03-30 | ⏸️ Deferred | Per user 2026-05-09: "we will but its later when desktop is working" — defer until desktop is shipping. Rust-era split plan; needs Cyrius-port reframing whenever bullshift's port window opens. |
| `planning/roadmap.md` | 2026-05-09 | ✅ Fresh | **Refreshed 2026-05-09**: footer `2026-04-01 → 2026-05-09`; header bumped to match; stale "77 crates (56 stable)" count stripped (defer to shared-crates.md). |
| `planning/README.md` | 2026-05-09 | ✅ Fresh | **Full rewrite 2026-05-09**: pre-1.0 only; v1.0+ entries link to `docs/applications/libs/` (lib-doc precedent — version columns dropped); shared-crates.md cited for live state. |
| `guides/agent-development.md` | 2026-04-14 | 🟠 Read-through | Verify against current daimon (1.1.1) + bote (2.5.1) APIs. |
| `guides/kernel-guide.md` | 2026-04-14 | 🟠 Read-through | Verify against kernel 1.26.1. |
| `guides/mcp-tools-reference.md` | 2026-04-07 | 🟠 Read-through | Verify against current 144-tool MCP set. |
| `guides/science-crate-specs.md` | 2026-04-05 | 🟠 Read-through | Long. Spot-check 2-3 crate specs. |
| `guides/testing.md` | 2026-04-14 | 🟠 Read-through | |
| `infrastructure/ci-cd-guide.md` | 2026-04-14 | 🟠 Read-through | |
| `infrastructure/dependency-watch.md` | 2026-04-21 | 🟠 Read-through | |
| `infrastructure/performance-benchmarks.md` | 2026-04-14 | 🟡 Stale | New benchmarks since (sigil 2.9.4, kernel 1.26.1, etc.). |
| `infrastructure/rpi4-runner-setup.md` | 2026-04-14 | 🟠 Read-through | |
| `os/README.md` | 2026-04-14 | 🟠 Read-through | |
| `os/aegis.md`, `os/aethersafha.md`, `os/agnova.md`, `os/ark.md`, `os/mela.md`, `os/nous.md`, `os/phylax.md`, `os/samay.md`, `os/seema.md`, `os/takumi.md`, `os/zugot.md` | 2026-04-02 to 2026-04-13 | 🟠 Read-through | 11 files. Most ~5 weeks old. Some subsystems shipped major versions since (ark 0.8.0, nous 1.1.1, phylax 1.0.0). Refresh in batch. |

---

## Tier 3 — Vision / Research / Speculative (`docs/development/vision/`)

12 files, all touched 2026-04-07 to 2026-04-22.

| File | Status | Notes |
|---|---|---|
| `vision/release-vision.md` | 📦 **Fossil** | Explicitly marked fossil 2026-04-11. Successor "forward-looking compass document" promised but never written. **Open question**: write it, or close the gap by treating roadmap.md as the compass? |
| `vision/creator-economy.md` | 🟠 Read-through | |
| `vision/maat-42.md` | 🟠 Read-through | |
| `vision/applications/holodeck.md` | 🔵 Evergreen | Speculative by design. Re-read for assumption drift only. |
| `vision/applications/personality-architecture.md` | 🔵 Evergreen | |
| `vision/applications/semantic-audio.md` | 🔵 Evergreen | |
| `vision/applications/time-machine.md` | 🔵 Evergreen | |
| `vision/architecture/k8s-roadmap.md` | 🟠 Read-through | K8s posture may have shifted with kernel becoming primary surface. |
| `vision/architecture/network-evolution.md` | 🟠 Read-through | |
| `vision/research/paper-unified-consciousness-model.md` | 🔵 Evergreen | Research artifact. |
| `vision/research/space-infrastructure.md` | 🔵 Evergreen | |
| `vision/research/theoretical.md` | 🔵 Evergreen | |

---

## Tier 4 — Articles (`docs/articles/`)

19 files. 11 touched today, balance in April. Articles are **time-stamped artifacts** — they don't go "stale" the way operational docs do; they go *dated*. Don't refresh in place; supersede with a follow-up if the position changes.

| File | Last touched | Status |
|---|---|---|
| `_outlines.md` | 2026-05-11 | ✅ Fresh — working file. **2026-05-11**: TWO new outlines added — #6 *Structuring Major Work During Release Cycles* (REAL TYPE SYSTEM as canonical infrastructure-first example; locname-staleness three-surfacing tailing-bug pattern; ports-as-compass deviation framing) [outline only]; #7 *Methodology is the Trap — direct reply to Lars Faye* [**outline → draft same day**; full draft shipped to `methodology-is-the-trap.md`]. Both pair-ship intended (internal-methodology + public-argument surfaces of the same thesis). |
| `methodology-is-the-trap.md` | 2026-05-11 | ✅ Fresh — **NEW 2026-05-11**: full draft taken from outline #7 same day. ~270 lines / ~3,500 words. Direct reply to Lars Faye's *Agentic Coding is a Trap*. Locks the chisel aphorism, TL;DR, four-methodology-variables core (sequential/reference-staged/single-focus/five-layer), Faye-prescription-examined section with Tuszynski cross-link, receipt stack with v5.11.0 cycle close + locname-staleness three-catch + $400-vs-$20K, "same chisel cuts both ways" Anthropic comparison, and aphorism-restated close. Related-articles map covers all four anti-drift companion pieces + design-patterns §8. Anchors: Faye article + HN #48002442 + Tuszynski reply + Anthropic C-compiler post. Ready for review/polish; not yet linked from articles/README or external surfaces. |
| `cyrius-vs-rust-benchmarks.md` | 2026-05-09 | ✅ Fresh — Since-This-Was-Written footer added (v5.9.x close + v5.10.x REAL TYPE SYSTEM arc + v5.11/v5.12 reservation slip + cc5 size 783,408 B); Pure-compute-gap and inlining-gap notes refreshed |
| `doom-in-cyrius.md` | 2026-05-09 | ✅ Fresh — Since-This-Was-Written refreshed: cc5 783KB / v5.10.24; v5.9.x close + v5.10.x type-system arc; cyrius-doom still on 5.7.48 (held cluster thinned but DOOM didn't roll); next benchmark window noted |
| `entity-vs-skynet-doom.md` | 2026-05-06 | ✅ Fresh |
| `port-ledger-volume-1.md` | 2026-05-15 | ✅ Fresh — Locked to Cyrius v5.5.4 baseline; accreted in-place body updates stripped; *What Comes Next* expanded to 5-volume narrative arc (V1 baseline → V2 mid-arc state → V3 end-of-5.x/v6.0 re-measurement → V4 post-v6.x platform expansion → V5 synthesis); Where-Rust-Still-Wins markers point at Volume 2 / Volume 3 scope instead of describing in-place arc status. |
| `port-ledger-volume-2.md` | 2026-05-15 | ✅ Fresh (NEW) — Mid-arc state-of-things snapshot: agnos 1.30.1 iron-validated (the headline V2 receipt), kernel size/walk summary, four new native subsystems inventoried (aegis 1.0.0 graduated, gnoboot 0.2.0, commandress 0.1.0, kriya 0.1.0), pin-cluster review across 7 bands (5.11.55 leading edge → deep-lag tail), Volume 1's "Where Rust Still Wins" categories reviewed for *direction of motion* without claiming closure. Explicit "what shipped is recorded; what hasn't measured stays un-asserted." Comprehensive re-measurement deferred to Volume 3 (end-of-5.x / v6.0). |
| `python-in-the-bootstrap.md` | 2026-05-06 | ✅ Fresh |
| `sovereign-compiler-vs-brute-force.md` | 2026-05-11 | ✅ Fresh — **2026-05-11**: added "Update 2026-05-11 — direct reply to *Agentic Coding is a Trap*" section as new dated subsection (didn't rewrite the 2026-05-09 snapshot per article-as-dated-artifact convention). Names the four methodology variables ($400 vs $20K), the v5.10.x cycle close (50 patches, three arcs), the locname-staleness three-surfacings catch as institutional-artifact receipt. Carries the "Tools don't make the craftsman; method does" aphorism + points at outline #7 for the standalone reply article. |
| `the-2-dollar-sd-card.md` | 2026-05-06 | ✅ Fresh |
| `what-justifies-a-stdlib-foldin.md` | 2026-05-06 | ✅ Fresh — shipped 2026-05-06 per state.md |
| `why-gigacenters.md` | 2026-05-06 | ✅ Fresh |
| `your-docs-are-about-to-rot.md` | 2026-05-11 | ✅ Fresh — **2026-05-11** (multi-touch same day): (1) added doc-health ledger as 6th mechanism in *What Sovereign Stacks Get That Most Teams Don't* section (was 5); (2) updated "What to Do Now" item 4 to point at the ledger pattern as concrete institutionalization of audit-pass discipline; (3) appended recursive-irony paragraph to *For the Receipts* — doc-health pattern emerged after the article shipped, article had to drift to acknowledge the tool it prescribed; (4) updated Cyrius version refs (5.6.0 → 5.11.0) + tempo example (v5.5.x close → v5.10.x .50-in-five-days three-arc); (5) **NEW section** *File Types and Lifecycles — Concretely* added after *Scope: Three Different Doc Problems* — 9-row per-file taxonomy table (CLAUDE.md / state.md / CHANGELOG / history+timeline+retros / ADRs / articles / design-patterns / doc-health) with lifecycle + holds + doesn't-hold columns; three conflation-closing rules; doc-health framed as audit-surface for the taxonomy itself. |
| `your-claude-md-isnt-lying.md` | 2026-04-25 | 🔵 Dated artifact |
| `why-gpu-belongs-in-the-stdlib.md` | 2026-04-24 | 🔵 Dated artifact |
| `what-5.5.x-taught-5.6.x.md` | 2026-04-24 | 🔵 Dated artifact |
| `micro-work-and-agent-deferment.md` | 2026-04-24 | 🔵 Dated artifact |
| `memory-should-be-sovereign-too.md` | 2026-04-24 | 🔵 Dated artifact |
| `docs-go-stale-before-the-commit.md` | 2026-04-24 | 🔵 Dated artifact |
| `the-price-of-porting-early.md` | 2026-04-23 | 🔵 Dated artifact |
| `end-of-4x-independent-audit.md` | 2026-04-15 | 🗄 Archived | **Moved to `docs/archive/` on 2026-05-12** — Kernel-Boot finding was QEMU-only, contradicted on real iron 2026-05-12 (`grub_elf32_get_shnum` rejection; repair in Cyrius v5.11.29/.30/.31). Bootstrap-Chain finding still holds. |

---

## Tier 5 — Per-subject docs (apps + libs)

❓ **The big strategic question lives here. See [Open questions](#open-strategic-questions).**

### Lib docs (`docs/applications/libs/`) — ~83 files (excluding README + LICENSE-FIXES)

Pattern: **pointer + role description + repo link + license + status + registry pointer**. As of 2026-05-06, all version lines have been removed (Stage 4 cleanup) — registry tables ([`shared-crates.md`](development/planning/shared-crates.md), [`libs/README.md`](applications/libs/README.md)) are now the single source of truth for versions.

**Stage 4 result (2026-05-06)**:
- Before: 56 of ~83 lib docs had `- **Version**: X.Y.Z` lines (drift surface).
- After: 0. Bulk-deleted via `sed -i '/^- \*\*Version\*\*/d' *.md`. Remaining list items (Repository, License, Status) and body paragraphs preserved.
- Verified clean on `abaco.md` and `sandhi.md` (the only file with an annotated version-line variant; its body paragraph already carries the fold-into-stdlib context, no info loss).

The `~25` lib docs that never had version lines were unchanged (they were already pattern-clean: badal, bhava, bijli, dravya, garjan, ghurni, goonj, hisab, ifran, impetus, khanij, kimiya, nidhi, pavan, prakash, pramana, prani, pravash, shabdakosh, shabda, tanmatra, tarang, ushma, varna).

### App docs (`docs/applications/`) — 19 files (+ README)

All 19 touched 2026-04-07 — single-batch artifact from a previous planning session.

**Status (per per-doc headers, verified 2026-05-06):** 18 of 19 marked Released; 1 marked Planned (Dhara — media streaming server, Port 8078). Earlier audit claim that "8 apps have files but aren't in the index" was wrong — the README does list all 19; my initial sample read was truncated.

**README refresh (2026-05-06)**: added Status column, fixed Vidhana description (was "File manager" → "System settings" per per-doc header), corrected "Irfan" display name to "Ifran" (filename `irfan.md` predates the Synapse → Irfan → Ifran rename), enriched a few descriptions. Status legend added to clarify the index reflects per-doc headers.

---

## Tier 6 — ADRs (`docs/adr/`)

9 files (8 ADRs + README). ADR-008 added 2026-05-06 to record the Cyrius pivot. ADR-001 marked partially superseded. ADR README index refreshed.

This is fine *if* no architecturally significant decisions have been made since. They have:

**Decisions made since last ADR that arguably warrant ADRs:**
- **Cyrius pivot** (2026-04-04) — language shift from Rust to sovereign Cyrius. ADR-001 still says "Language (Rust)". This is the biggest unrecorded decision in the project.
- **Kernel extraction to `agnos` repo** (2026-04-05) — separation of kernel from genesis repo
- **Monolith dismantle complete** (2026-04-01) — Cargo workspace removed, 130+ standalone repos
- **Sandhi-fold pattern** (v5.7.0) → vani-fold (v5.8.0) → niyama-fold (v5.9.0) — stdlib absorption pattern
- **Two-stage beta rescope** (2026-05-06, today) — closed beta + public beta split
- **AGNOS-native kernel structurally immune to CVE-2026-31431** — design decision worth recording

**Open strategic question**: catch up the ADR series, or close it (declaring `design-patterns.md` + `state.md` + commit history as the system of record going forward)?

---

## Tier 7 — Reference (security, installation, .github)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `docs/installation/README.md` | 2026-05-06 | ✅ Fresh | Refreshed 2026-05-06: header (date + closed/public beta status line), what-works-today (kernel 1.26.1/248KB, boot.cyr ~67KB), Beltane target → closed-beta target, `.cyrius-toolchain` → `cyrius.cyml` per current pin convention, cc3 → cc5 troubleshooting, Phase 13B framing → current. |
| `docs/installation/system-requirements.md` | 2026-05-09 | ✅ Fresh | RISC-V + bare-metal target rows updated to **v5.12.x** (was v5.7 / v5.8); date bumped. |
| `docs/installation/troubleshooting.md` | 2026-05-09 | ✅ Fresh | kybernet expected-version 1.0.1 → 1.0.2; date bumped. |
| `docs/security/security-guide.md` | 2026-05-06 (CVE pointer) | ✅ Fresh | CVE-2026-31431 structural-immunity callout already added in Stage 14 (2026-05-06); body content still applicable; verified 2026-05-09. |
| `docs/security/cis-benchmarks.md` | 2026-04-14 | 🟠 Read-through | |
| `docs/security/penetration-testing.md` | 2026-04-14 | 🟠 Read-through | |
| `docs/security/security-checklist.md` | 2026-04-14 | 🟠 Read-through | |
| `docs/security/vulnerability-management.md` | 2026-04-14 | 🟠 Read-through | |
| `.github/SUPPORT.md` | 2026-02-26 | 🔵 Evergreen | |
| `.github/pull_request_template.md` | 2026-02-11 | 🔵 Evergreen | |
| `.github/ISSUE_TEMPLATE/*` | 2026-03-05 to 2026-03-11 | 🔵 Evergreen | |
| `scripts/README.md` | 2026-04-21 | 🟠 Read-through | Verify Cyrius build commands match current toolchain. |

---

## Tier 8 — Archive (`docs/archive/`)

36 files. Frozen by design. Pattern: `*-rust-era.md`, `*-pre-cyrius/`, `*-pre-extraction/` naming.

✅ **Verified**: archive contents are correctly classified (sample: `agnostik-roadmap-pre-cyrius.md`, `cyrius-lang-migration.md`, `desktop-environment-rust-era.md`). Leave alone.

---

## Tier 9 — Private (`docs/private/`)

Gitignored. 2 files, both created today.

| File | Status |
|---|---|
[removed]
[removed]

---

## Tier 10 — Creative (`docs/creative/`)

5 files, dates 2026-04-05 to 2026-04-17. Narrative / brand artifacts. Treat as dated artifacts, not operational docs. Re-read for accuracy of any embedded technical claims.

---

## Open strategic questions

These are the calls that need user input before per-file action. Mass-editing without answering these wastes work.

### Q1 — Lib doc pattern (105 files)

The lib docs are minimal pointers (3 lines + version + repo link). The drift surface is the version line. Three honest options:

- **(A) Keep as-is, mass-refresh version lines.** Quick win. Drift returns within weeks.
- **(B) Delete the version line, rely on the registry table.** Less drift surface, registry is the source. Lib docs become pure pointers + role description.
- **(C) Delete the lib docs entirely, expand the registry table to carry the role.** One source of truth. Loses per-lib URL slugs (links to `docs/applications/libs/abaco.md` would break).

**Recommendation**: B. Cheapest sustainable fix. Preserves URLs.

### Q2 — App doc inventory (19 files + README mismatch)

App docs were a planning batch from one date. Some apps shipped; many didn't. README only lists 11 of 19. Options:

- **(A) Refresh README to list all 19, mark scaffolds vs. shipped honestly.**
- **(B) Refresh README to list only what's real; archive the speculative ones to `docs/archive/apps-speculative/`.**
- **(C) Per-app audit: keep, update, or archive each individually.**

**Recommendation**: A first (cheap, immediate honesty), then C as part of normal work.

### Q3 — ADR catch-up vs. closure

ADRs haven't been touched since 2026-03-08. Several major decisions have happened since. Options:

- **(A) Catch up: write ADRs 008–013 covering Cyrius pivot, kernel extraction, monolith dismantle, fold pattern, beta rescope, kernel structural immunity.**
- **(B) Close the ADR series: declare design-patterns.md + state.md + commit history the canonical decision record going forward.** Add a closing ADR-008 explaining the close.
- **(C) Hybrid: write ADR-008 only for the Cyrius pivot (the biggest gap), then evaluate.**

**Recommendation**: C. Cyrius pivot deserves its own ADR; subsequent decisions are downstream and can ride design-patterns.md.

### Q4 — release-vision.md fossil + missing compass

The fossil notice promises a successor "forward-looking compass document." It was never written. Options:

- **(A) Write the compass doc** as `docs/development/vision/compass.md` (or similar). Future-looking, post-Cyrius-pivot reset.
- **(B) Declare roadmap.md the compass.** Update fossil notice on release-vision.md to point at roadmap.md instead of the unwritten doc.
- **(C) Leave the gap.** Live with the fossil pointing at nothing.

**Recommendation**: B. roadmap.md already serves the compass function; explicit pointer closes the gap with no new doc to maintain.

### Q5 — Mass-refresh stale version refs

README, AGNOS.md, architecture.md, installation/README.md all have stale version refs. Refresh now or batch later? They don't get re-checked otherwise.

**Recommendation**: Refresh now. They are entry-point docs read by newcomers; old version numbers in those is the worst stale.

---

## In-flight (blocked, not stale)

- `iso-stage4-plan.md` — D1–D4 decisions pending user input.
- Vani-fold + niyama-fold pattern docs — flagged as pending in `state.md`.
- `cyrius-vs-rust-benchmarks.md` v5.8.x / v5.9.x rows — pending per state.md.
- Niyama-fold-in article slot — pending per state.md.

---

## Forward doc-policy commitments

Items that are *scheduled* doc decisions, not stale state. Surfaced here so they aren't forgotten when the trigger date arrives.

| # | Commitment | Trigger | Source | Notes |
|---|---|---|---|---|
| 1 | **Rust-era archive purge** — delete the entire `docs/archive/` Rust-era + monolith-pre-extraction content in a single commit; tag the prior commit as `archive-final-v<N>` so historical refs use `git show <tag>:docs/archive/<file>` or a permalink to that tag's tree on GitHub. | "after a few tagged GA releases past Beta" | [`docs/archive/README.md:96-98`](archive/README.md) | The 2026-05-06 beta rescope (closed beta early June 2026 + public beta Q4 2026) compresses the runway. Re-evaluate at v1.0 cut whether the archive is still being actively referenced; if not, execute. |
| 2 | **CHANGELOG.md historical purge** — same shape as #1 if the historical entries (most pre-Cyrius-pivot entries before 2026-04-04) become noise. | TBD — keep as-is unless the file becomes unwieldy | none yet | Lower priority; CHANGELOG entries are dated and clearly historical. |

When the trigger fires, the purge is a single commit, not a per-file decision.

---

## Refresh procedure

When docs are touched:

1. Find the affected row in the relevant tier table.
2. Update **Last touched** column to the new date.
3. Update **Status** column if the bucket changed.
4. Update **Action** column if the next step changed.
5. If a doc moved or was archived, update its row to reflect the new home.
6. Re-anchor "Last refresh" date in the header.

When the bucket counts at the top drift by more than ~5 in any cell, refresh the at-a-glance table.

This file's refresh cadence is **opportunistic** (touched when other docs are touched), not periodic.

---

## What this file is NOT

- Not a substitute for state.md (which holds cross-repo Cyrius cycle/pin/sweep state).
- Not a CHANGELOG (which records what shipped, not what's stale).
- Not a TODO list (open work for the project lives in roadmap.md and per-repo backlogs).
- Not a per-doc review log (we record the result of an audit pass, not the per-doc reasoning).

---

*Last refresh: 2026-05-06 (initial audit). Refresh in place when docs are touched.*
