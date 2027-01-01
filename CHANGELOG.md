# Changelog

All notable changes to AGNOS will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added — icons (2027-01-01)

- **Folders, files and programs have icons.** In **crab 0.15.0** a folder, a link and a file by what it is (text, source, font, picture, sound, video, archive, program) stand before each name of a list, large in the gallery, and in the sidebar with a home and disks; and the button that opens its menu is the crab. On the desktop (**aethersafha 0.22.0**) each program has its icon in the launcher and in the list of windows, and quit, restart and power off have theirs. A package brings its own as an SVG that `Icon=` in its `.desktop` file names; a program of AGNOS that brings none gets one from the set.
- **AGNOS reads SVG:** **rekhachitra 0.1.1** is new, and draws it smooth at any size, in the theme's colour where asked. On 438 files it is closer to Chromium than librsvg is. The set of 36 icons is in its `icons/` until there are so many that they need a repository of their own. voyager is to draw the SVG of web pages with it at 0.3.0.
- **AGNOS reads and writes icon files:** **chitra 1.6.0** decodes ICO and CUR, **selah 1.2.0** writes ICO, and crab shows a thumbnail of both. The mark of AGNOS as `docs/brand/agnos-icon.ico`, for the website, is the first one written that way.
- **dhancha 0.17.0:** a tree can have a picture before each name.
- In QEMU, on Linux and on agnos 1.59.2. No graphics card has drawn an icon yet, and nothing of it ran on hardware. ⚠ The SVG reader makes programs larger: crab from 672 to 920 KB and the desktop from 3.3 to 3.7 MB on AGNOS.

### Added — demiurge, pygmalion and nomi (2027-01-01)

- **demiurge is begun:** the top-level runtime of the game engine, all its components together in one application: kiran, soorat and the rest, with salai as the GUI. It is a scaffold so far, and the registry has its row.
- **pygmalion is begun too:** the 3D modelling, texturing, rendering and film studio, over katachi, hada, ayatsuri, tawami and soorat. demiurge makes the world, Pygmalion the figures in it. Also a scaffold.
- **nomi,** the library for sculpting and CAD, is begun to support pygmalion.

### Changed — the desktop arc is paused (2027-01-01)

- **After aethersafha 0.22.1 and rekhachitra 0.1.2,** which bring the icons of demiurge and pygmalion. Everything that was begun is released. It goes on with the next hardware run, which most of what is open waits for; aethersafha's roadmap has the order.

### Changed — the package recipes (2027-01-01)

- **zugot's recipes are at the newest releases again:** 46 of them moved, the desktop's programs, the kernel and cyrius 6.8.8 among them. kiran and muharrir are Cyrius there too now. zugot's own CHANGELOG has the list.
- **shravan 2.12.11 has the notices of the code it is ported from:** libopus, libFLAC, FFmpeg, mpg123 and others. They were missing, in the releases of what is built with it too. No code changed. **nidhi 2.3.2, dhvani 2.12.10 and jalwa 1.6.4** hold that code and ship the notices now.

### Changed — when the projects move to cyrius 6.8 (2027-01-01)

- **Once cyrius 6.8.9 is released,** probably, and all in one sweep. Until now it was to be at the end of 6.8 and after the next hardware run. So there is time to repair what the sweep turns up before 6.8.x closes; 6.9 will take little repair work.

### Changed — a new pointer on the desktop (2027-01-01)

- **The mouse pointer is drawn anew** (aethersafha 0.21.0): smooth edges, in the colours of the theme, and a double arrow over a window's edge that says which way it can be dragged. There are two arrows to choose from, the second drawn after the mark of AGNOS: `pointer = "arrow"` or `"mark"` in the desktop's settings (vinyasa 0.2.0), or a click in **settle 0.2.0**. ⚠ An older desktop calls that line wrong, so the two go together.
- **The desktop no longer stops for a moment each time a gauge moves.** Drawing the mark in the corner of the panel took 76 ms, about once a second, and takes less than one now.
- In QEMU, on Linux and on agnos 1.59.2. No graphics card has drawn the pointer yet.

### Changed — the desktop (2026-12-31)

- **A window goes when its program ends** (aethersafha 0.19.9). One that breaks stays, marked, with a notice that says how it ended, and a ninth program in one session starts.
- **The Super key does what Ctrl does, and a tap of it opens the launcher** (aethersafha 0.20.0, bhumi 1.5.3). On AGNOS it needs agnos 1.59.2.
- **A program that asks gets the keys with Ctrl, a title and a pointer of its own** (setu 0.13.0, cylander 0.4.0). The name that the desktop gives a program stands in front of its title and is never cut for it.
- **puka 0.8.0:** keys with Ctrl reach the program in it, and on AGNOS Ctrl+U and Ctrl+W edit the line. ⛔ 0.7.5 and 0.7.6 hang for good when a window is made lower with the cursor near its end. Ctrl+C, D, Z and L still do nothing on AGNOS: the kernel has no signal from a key and no end of input.
- **voyager 0.0.2** has the page's title and a hand over links there, and Ctrl+L and Ctrl+R. **thoth 0.63.5** leaves without a last frame.
- **crab 0.14.1, abacus 1.2.1, settle 0.1.1, jalwa 1.6.3 and cyrius-doom 0.37.5** are on the same libraries: on AGNOS their windows keep their content while they are resized, and abacus has a text cursor over its line.
- All of it ran in QEMU, on Linux and on **agnos 1.59.2**, which was released the same day, and nothing on hardware.

### Added — a web browser (2026-12-31)

- **Voyager is begun:** a browser with an engine of its own, HTML, CSS, layout and painting in Cyrius. Version 0.0.1 reads pages (Wikipedia, Hacker News, GitHub) on Linux and on agnos 1.59.1 in QEMU, where the
  desktop's launcher opens it. Released the day it was begun. No scripts, forms, SVG or grid yet, and not on hardware. It was planned as *Navigator*; the registry has its row, the planning roadmap a section, and `docs/applications/voyager.md` is new.
- **What it found on the way.** No program over the stdlib or sandhi finds a host by its name on AGNOS: both ask over a UDP socket that AGNOS does not have, and look for the nameserver in a file where AGNOS has it in the kernel. Filed in cyrius and sandhi, with two more for sandhi: where a redirect ended, and TLS 1.2 with the reason for a failure. The whole list is `docs/development/needs.md` in voyager.
- **Its roadmap goes from 0.1.0 to 1.0.0.** 0.1.0 is the move to cyrius 6.8.9 when that is released, with those gaps repaired.
- The port count is 167 Cyrius projects.

### Changed — the development docs are public again (2026-12-30)

- **`docs/development/` and `CLAUDE.md` are tracked,** as they were until July. One folder in it stays private, `docs/development/ignore/`: photos and network captures from the hardware, raw working data, and plans that name people or money.
- **The hardware test log is one short page** (`docs/development/iron-nuc-zen-log.md`, 51 KB): how a run is done, one line for each of about 200 runs, what is known, ruled out and open, and the latest four in full. The five logs it replaces had 2.7 MB; they are kept in the private folder with the photos. Seven finished plans and cards went to `docs/archive/`.
- Addresses and serial numbers of devices are masked in the hardware logs, with every line as long as before. Links into the private folder work only where it exists.

### Changed — a sweep of what has moved (2026-12-30)

- **Every version in the registries is the published one again:** 18 libraries, and drishti, cyrius-doom, cyrius-mine-cart and muharrir among the pre-1.0 projects. drishti went from 0.9.6 to 0.11.3: it decodes H.264, H.265, VP8 and VP9 now, each held to the published test streams.
- **Four new projects have their rows:** katachi (3D models as programs), hada (textures), ayatsuri (bones and movement) and tawami (cloth, soft solids, sand and snow). They began beside **kiran**'s port to Cyrius, which has 33 of its 44 phases done and is not released.
- **The port count is 166 Cyrius projects**, from 156: muharrir and abacus were ported, eight are new. 24 are left in Rust, with kiran in progress.
- **The heads** in `README.md`, `CLAUDE.md`, `docs/AGNOS.md`, `docs/architecture.md` and `state.md`: agnos 1.59.1, Cyrius 6.8.7, aethersafha 0.19.8. `docs/timeline.md` has the last days of the year.
- **The next hardware run is a review of all the work.** It comes after kiran's port and before any cyrius pin moves; the plan is in `docs/development/ml-ai-handoff.md`.

### Changed — the docs on the ML / AI arc (2026-12-30)

- **hisab 3.6.1** is the head: its FFT takes under half its time with every output bit unchanged, and attn11's hearing run takes 14 % less processor time. It is the first item of the arc's order.
- **rosnet 1.5.0** is the head. Strided convolutions take a third of their time (1.4.3) and the matrix product's backward pass two thirds (1.4.4), again with every output bit unchanged. 1.5.0 takes `f64_is_finite` from the stdlib and needs cyrius 6.7.21.
- **attn11 1.19.2** is on both: vision training takes 55 % of its processor time and hearing 60 %, with byte-identical output in 22 runs.
- **The voice says the common words right.** shabdakosh 3.4.0 has 22,985 words, 10,617 before. In 31 texts that had no part in choosing them, 1.2 % of the running words have a wrong sound, from 7.4 %. Released with it: shabda 3.4.0, dhvani 2.12.6, hoosh 3.0.5 and vansh 0.3.0, whose USB microphone works as well. shabda has a program that measures this now.
- **shabda 3.5.0:** a conversion that runs out of memory returns an error, where it ended the program. kiran asked for it, so that a line of dialogue cannot end a game. No sound changes.
- **No dictionary in memory:** shabdakosh 3.5.0 looks a word up in the program's own data, and shabda 3.6.0 uses it. A program that speaks English takes 5.7 MB, from 20.0 (the larger word list had taken it there from about 10), and its engine is ready at once. The hoosh gateway starts with 4 MB, from 21. No sound changes. In dhvani 2.12.7, hoosh 3.0.6 and vansh 0.3.1.
- **A prompt is read in half the time.** rupantara 1.1.0 computes a prediction for a prompt's last token alone, and anukūlana 1.10.4 uses it: 69 → 34 ms per prompt token for GPT-2 small and 69 → 44 for SmolLM2-135M, with the same output.
- **The ML / AI arc pauses here.** `docs/development/ml-ai-handoff.md` opens with where it stands and what comes next.

### Added — a package says which system it is for (2026-12-30)

- **Packages can carry the program for AGNOS.** In zugot a recipe has `[source]` for Linux and `[source.agnos]` for AGNOS, takumi builds either with `--system`, the package says which it is, and ark
  refuses the wrong one. Fourteen recipes have a source for AGNOS, all of the desktop's among them. On agnos 1.59.1 in QEMU ark installed the desktop's seven programs from such packages, and the desktop's launcher opened each of them.
  Released for it: takumi 1.2.0, ark 1.6.0, puka 0.7.6, thoth 0.63.4, jalwa 1.6.2, cyrius-doom 0.37.3 and aethersafha 0.19.8. The last five publish their AGNOS program from now on.

### Changed — the docs on the desktop stack (2026-12-29)

- **Seventeen releases for one look:** rupa 0.2.3, setu 0.11.0 and 0.12.0, cylander 0.3.0, dhancha 0.15.0, aethersafha 0.19.0 to 0.19.7, abacus 1.2.0, crab 0.12.2, and the first ones of vinyasa and settle (0.1.0). The
  desktop's panel lists every open window and has a clock and named gauges, its Leave panel restarts the machine or turns it off, it remembers its theme, wallpaper and where windows were, its title-bar buttons are shapes, its launcher finds programs, windows and actions by typing and lists what is installed, the mark of AGNOS is in its corner, and abacus and crab follow its theme. settle is its settings in a window. The accent marks what has the keyboard
  and nothing else, on the desktop, in the widget toolkit and in crab, where a marked file has a bar at its left instead.
- The pre-1.0 registry has these versions, and rows for **cylander**, **takhti**, **vinyasa** and **settle**. `docs/applications/` has abacus as the Cyrius program it is since 1.0.0.

### Changed — the docs on agnos 1.59.0 (2026-12-28)

- The kernel head is agnos **1.59.0**, released 2026-12-28: it loads FAE, AGNOS's own executable format, beside ELF. Changed in `README.md`, `docs/AGNOS.md`,
  `docs/architecture.md`, `docs/applications/binaries.md`, `docs/doc-health.md`, `roadmap.md` and `state.md`. The hardware run waits until other projects have finished their work.

### Changed — ecosystem sweep: every project on cyrius 6.7.24 (2026-12-27)

- **106 projects moved** from older cyrius versions to 6.7.24, each with its open issues repaired where the language or a dependency had cleared them,
  an independent review, and a green CI run before its tag. 100 are released. The six scaffold games are pushed and wait for their first version.
- **Four further releases came out of the reviews:** szal 2.4.1 and hoosh 3.0.4 (no single tool call ends the process that serves it, or stops its
  tools), kybernet 1.13.1 (an edge board goes on only when its data volume's cipher is accepted) and argonaut 1.21.1 (no service's exit is lost).
- **These projects' versions** in `applications/` and `development/state.md` are the published ones. bazaar stays on 6.7.18 until zugot has a new tag.

### Changed — the docs on agnos 1.58.4 and cyrius 6.8.4 (2026-12-27)

- **agnos 1.58.4 is the kernel head**, with gnoboot 0.10.1 and aethersafha 0.18.5. Nothing after agnos 1.57.1 has run on hardware: that is 24 releases now.
- **raasta 2.0.0 is a Cyrius library.** The port inventory counts 156 Cyrius repos and 27 Rust, with muharrir in progress.
- **Versions** of eight more libraries in the registries are the published ones, and `binaries.md` puts the Intel platform at 1.59.x.
- **6.8.4 is the newest cyrius release** (2026-12-25), and the README badge, `CLAUDE.md`, `AGNOS.md`, `thesis.md` and `state.md` say so.
  `AGNOS.md` and `philosophy.md` still called 6.6.x the active minor; it is 6.8.x.
- **RISC-V:** a riscv64 Linux machine installs cyrius from a release of its own since 6.8.4. The installation pages, `roadmap.md` and older
  planning pages said that this was still to come. No AGNOS kernel runs on RISC-V yet. `history.md` and `timeline.md` have the date.

### Changed — the boot pipeline on cyrius 6.7.24, and CI that can pass (2026-12-25)

- **`scripts/` moves from cyrius 6.7.18 to 6.7.24.** `boot` goes from 144,328 to 137,944 bytes. The 43 image
  assertions and the boot tests pass as before.
- **CI could not pass, and that is repaired.** 35 lines in `src/iso.cyr`, `src/read-boot-log.cyr` and
  `tests/iso.tcyr` were over the lint limit; `src/boot.cyr` was not in the canonical format; the format step expected `cyrius fmt --check` to print the source, which it
  no longer does; and the documentation job asked for `CLAUDE.md` and `docs/development/roadmap.md`, which git ignores.
- A toolchain download that fails now stops CI and the release at that step.

### Changed — ecosystem sweep: agnos 1.58.2, cyrius 6.8.2, the last science ports (2026-12-24)

- **Versions** synced to the published releases, where earlier sweeps read local `VERSION` files: 30 cells in
  `applications/libs/README.md`, 3 in `applications/binaries.md`, 4 in `planning/shared-crates.md`. The local checkouts of
  bayan, ganita, mabda, niyama, patra, sakshi, sandhi, sankoch, sigil, vani, yantra, yukti and cyrius are behind: those are developed on another machine.
- **Seven more libraries are in Cyrius:** brahmanda, dravya, pavan, vanaspati, badal, khanij and hisab-mimamsa. No science
  library is in Rust any more. The port inventory counts 155 Cyrius repos and 28 Rust, with raasta and muharrir in progress.
- **22 library pages** still described a Rust crate for a library that is ported. Their language lines now come from the registry's rows, and
  selah's page says Cyrius too.
- **`state.md`:** agnos 1.58.2 is released and waits for the burn, and nothing after 1.57.1 has run on hardware. The pins:
  98 repos on 6.7.18, 45 on 6.7.24, 12 on 6.8.x, and tara on 6.7.21.
- **RISC-V:** `CLAUDE.md`, `thesis.md`, `roadmap.md` and the installation pages said that cyrius's rv64 compiler had not
  shipped. It has, at 6.8.2, as a cross target. A native riscv64 release has not.
- `AGNOS.md`, `architecture.md`, `README.md`, `timeline.md` and `history.md` cover October to December. Those and the
  installation pages no longer say that the ARM64 kernel does not compile: it does since agnos 1.57.13, and has never booted.
- **Closed in `state.md`:** a channel end kept until its process died. agnos 1.58.0 fixed it.
- **Security pages:** hoosh 3.0 does not start on an address that other machines reach unless its config says who may use
  it, bote's bridge has refused unlisted origins since 3.4.15, and the released daimon, hoosh and bote are built on a cyrius
  that keeps a loopback bind on AGNOS. `SECURITY.md` and four pages in `docs/security/` said otherwise. They also say that
  since agnos 1.58.0 a fault in a ring-3 program ends that program, where a stack or SSE fault used to halt the machine.
- **New pages:** `libs/rekha.md` and `libs/selah.md`. `architecture.md` lists the system calls up to `#120`.
- **zugot** follows the same releases; its own CHANGELOG has the list.

### Added — vansh 0.2.0, a live microphone (2026-12-22)

- **[vansh](https://github.com/MacCracken/vansh) listens.** `vansh --listen` notices a sound through the microphone,
  answers it in words, and stays quiet when it hears something else. It still understands no speech.
- On 600 test sounds it had not met, it is right about 92 % and speaks a wrong answer to 4 %; 0.1.0 was right about
  30 % and wrong aloud on 69 %. Learning at startup takes about 7 s, up from about 3.5 s.
- Whistled to on archaemenid through a headset in the front socket. USB microphones have not been tried, and hums
  through that headset are too faint to be noticed.

### Added — vansh 0.1.0, the talk loop (2026-12-22)

- **[vansh](https://github.com/MacCracken/vansh), the voice shell, has its first release.** It makes one of four
  sounds, recognises it with a small network it trains in about 3.5 s at startup, and answers in words through shabda
  and svara. There is no microphone yet, and it understands no speech.
- Heard on archaemenid over HDMI. It chooses an output somebody can hear and says which, after a first try that played
  to a muted analog card.

### Changed — rupantara 1.0.0 and its consumers (2026-12-22)

- **The transformer-forward library is frozen at 1.0.0.** It moves from the planning registry to
  `docs/applications/libs/` (31 → 32 in Science & Knowledge, 97 libraries at v1.0+), with a page of its own.
- Its release proof ran on the exact 1.0.0 bundle: attn11's and anukūlana's suites, and GPT-2, SmolLM2-135M
  and TinyLlama-1.1B matching Hugging Face's argmax.
- **attn11 1.19.1 and anukūlana 1.10.2** are on it, with every x86_64 output byte-identical to the release
  before. anukūlana 1.10.2 is also a security release: a signed model file's config could make `gpt2-load`
  read past a buffer, crash, or load wrong weights, and it now refuses all three.
- **anukūlana 1.10.3** closes the unblocked items on its own roadmap. It refuses GGUF files with nested arrays
  (which crashed it) or duplicate names, and model files that hold more blocks than they declare. No command
  replaces its own input or the operator key any more. A head-adapter training step takes about 17.5 ms instead
  of 20.5, with the same bits.

### Changed — the ML family released on cyrius 6.7.24 (2026-12-21)

- **Twelve releases:** tyche 1.2.3, rosnet 1.4.2, akshara 1.3.4, amuzesh 0.3.1, prajna 1.0.4, tentib 1.5.2,
  tarka 1.6.1, attn11 1.19.0, tula 1.13.1, anukūlana 1.10.1, ifran 2.5.2 and rupantara 0.8.0. The registries
  carry the new versions, and 115 repos remain on 6.7.18.
- **aarch64 results move in their last bits**, because cyrius 6.7.21 made `f64_exp` more accurate there. x86_64
  results do not change. rupantara re-blessed its aarch64 golden values, and tarka re-recorded its digests.

### Fixed — license notices say version 3 only (2026-12-21)

- **`LICENSE` said "or (at your option) any later version"** in this repo and 42 others whose license
  is GPL-3.0-only. One sentence in each now reads "version 3 of the License only". No license
  changed. This closes the notice mismatch noted in the 2026-09-27 sweep entry.
- `stiva` is untouched: it is GPL-3.0-or-later, the one documented exception
  (`docs/development/first-party/first-party-standards.md`), still to be reviewed.

### Changed — ecosystem sweep: cyrius 6.7.x closed, agnos 1.57.20 tagged, five more ports (2026-12-21)

- **Versions** synced to the local `VERSION` files: 29 cells in `applications/libs/README.md`, 2 in
  `applications/binaries.md`, 3 in `planning/shared-crates.md`. No membership change.
- **Ports.** bhava 3.0.0, tara, falak, kana and jyotish 2.0.0 are Cyrius libraries. The port path
  counts 147 Cyrius and 35 Rust repos (142 and 39 on 2026-12-10), with no port in progress.
- **The self-build loop** no longer waits on a release: cyrius 6.7.20 fixed the native compiler's
  memory request, 6.7.22 and 6.7.23 added `chdir`#112 and `boot_kernel`#116, and agnos 1.57.20 is
  tagged. `ark`'s kernel install and the native build program are what is left before a QEMU run.
- **`state.md`** has the pin spread (127 repos on 6.7.18, 10 on 6.7.24) and agnos 1.58.0, cut
  2026-12-21 for the burn, which closes the four kernel issues filed that day.
- **`port-method.md`** records the output-buffer overflow that falak, jyotish and tara repaired:
  falak 2.1.1, tara 2.1.2, and jyotish's next release.

### Changed — tara is a Cyrius library (2026-12-18)

- **tara 2.0.0** is the port of the Rust crate 1.1.0, its last Rust release. Its page and its row in
  `applications/libs/README.md` say so.

### Changed — the ML arc: rupantara 0.7.x reaches attn11 and anukūlana, and anukūlana runs llama (2026-12-15)

- **rupantara 0.7.1** completes its 0.7.x. It runs the llama-class block (RMSNorm, RoPE at any base,
  SwiGLU, an untied head, QK-norm, the gate) from an extended config descriptor, ahead of the post-1.0
  slot its roadmap had given it.
- **attn11 1.18.2** re-folds its modern-block forward onto rupantara's leaves.
  - Every output is byte-identical to 1.18.1: a 72-artifact golden comparison, with four mutants
    each caught.
  - `test_rupantara_parity` now holds rupantara's whole forward to attn11's in 8 modern
    configurations.
- **anukūlana 1.7.0** moves onto rupantara 0.7.1 and its public layout names.
  - All 14 real-checkpoint commands match 1.6.2 on GPT-2.
  - The tula files it writes differ only in the version they record.
- **anukūlana 1.8.0** imports the llama architecture through both doors (`llama`, `llama-gguf`,
  `llama-cross`, `llama-oracle`).
  - On SmolLM2-135M and TinyLlama-1.1B the forward matches HF's to f64 round-off when HF computes
    in float64 throughout (6.1e-14 / 1.9e-13), and argmax is exact against HF in float32.
  - The safetensors and GGUF imports are bit-identical, with the GGUF from llama.cpp's own
    converter, so anukūlana's RoPE permutation is checked against llama.cpp's.
- **anukūlana 1.8.1** adds quantized llama GGUF, LoRA / QLoRA over llama, and persistence.
  - Every quantized llama GGUF imports with 0 params differing from ggml's own dequantization.
  - The head adapter adapts over SmolLM2 and TinyLlama, frozen and NF4.
  - Every converted llama file reloads bit-identical to its direct import.
- **akshara 1.3.3** runs SmolLM2's tokenizer. It adds
  `gpt2_tok_encode_digits` (HF's individual-digit split) and `gpt2_tok_load_partial` (a
  vocabulary missing some byte tokens). HF tokenizers matches it on a 2,077-case fixture, and
  nothing GPT-2 does changes.
- **anukūlana 1.8.2** adds `llama-text` on akshara 1.3.3, reproducing HF's greedy SmolLM2
  continuations id for id through both doors. It closes anukūlana's planned 1.8.x bites; GPT-2's
  14 real-checkpoint outputs are unchanged.
  - **transformers 5.27.1's `AutoTokenizer` drops SmolLM2's `Digits` step**, so both oracles
    take their ids from HF tokenizers on `tokenizer.json`.
- **anukūlana 1.8.3, the dependency catch-up:** tula 1.6.1 → 1.13.0 and sigil 3.13.15 →
  3.14.6, the newest sigil on cyrius 6.7.18 (3.14.7 needs 6.7.21).
  - **Nothing changes in what it produces:** outputs and written files are byte-identical.
  - **Signed writes and verified loads are 2.6–3.8× faster** on sigil's SHA-512: GPT-2's
    `convert` 78.1 → 20.5 s.
- **anukūlana 1.10.0, quantization drift on text.** `gpt2-qgguf` / `llama-qgguf` gain
  `--text`, which measures a quantized file on real prompts.
  - **The quantizer matters as much as the bit width:** GPT-2's single-type gguf-py Q4_0 drifts
    2.15 nats against Q4_K_M's 0.079.
  - **The reference's own margin predicts the flips:** agreement at margins of 2 or more is 94 %
    for GPT-2 and 100 % for SmolLM2. That is the first result for the landscape review's §8
    direction 3.
- **anukūlana 1.9.0, packed 4-bit `convert`:** Q4_0 and Q4_1 are kept packed on tula's
  INT4 and UINT4, with F16 scales and Q4_1's minimums, as Q8_0 has been since 1.6.1.
  - **About 6× smaller:** a Q4_0 GPT-2 converts to a 73.1 MB signed file instead of 497.8 MB.
  - **Still exact:** every reload is bit-identical to the GGUF import, for GPT-2 and SmolLM2.
- **Docs:**
  - `ml-ai-handoff.md`, `ml-landscape-review.md` and the `shared-crates.md` rows for rupantara,
    attn11 and anukūlana are updated (anukūlana to 1.10.0), and akshara's rows in the handoff
    and `applications/libs/README.md` to 1.3.3.
  - The handoff's note on `path` overrides is corrected: since cyrius 6.7.6 a `path` is used only
    under `CYRIUS_LOCAL=1`, so a default local build compiles the declared tags.

### Added — directions beyond the ML plan (2026-12-15)

- **`ml-landscape-review.md` §8** maps six research directions around one thesis.
  - **The thesis:** after tool use and agentic horizon length, the next lever is **reliability per
    step** — cheap, trustworthy checking and recovery.
  - **The operator's observation:** libraries such as hisab are knowledge in checked form, the
    same move as an oracle.
  - **The six:**
    - learning from checkable rewards (tarka);
    - signed, provenanced learning as memory (prajna, anukūlana, tula, libro);
    - calibration from logit margins (hoosh, rupantara);
    - compute spent where it is needed (tentib, speculative decoding);
    - a bit-reproducible interpretability lab (attn11);
    - the domain libraries exposed to agents as checked tools (daimon, bote).
  - **Each names its home**, the §5 items it builds on, a first experiment and what it measures.
    Nothing is scheduled.
- **The review's doc-drift list moves to §9**, and its anukūlana INT4 item is marked fixed.

### Added — an ML/AI field review (2026-12-12)

- **`docs/development/ml-landscape-review.md`**: what the ML family has built, set against what is open on each repo's roadmap and what the field did from mid-2025 to December 2026, mapped onto the existing lanes with a recommended order. It comes from reading 20 ML-family repos (claims checked with source greps) and five web-research tracks: architectures; training and post-training; efficiency and quantization; generative and speech; trust, retrieval and classical ML. Items resting on one secondary source are marked.
- **Six gaps no roadmap held:**
  - akshara cannot load a pretrained vocabulary, so anukūlana's imports produce logits but no text;
  - attn11 and rupantara lack RMSNorm, SwiGLU, QK-norm and gated attention;
  - mneme, daimon and hoosh all wait on a sovereign embedder and an ANN index;
  - no speech recognition exists anywhere;
  - decoding is greedy or temperature-only, with no grammar-constrained output;
  - tarka's policy is a bigram.
- **The review's second item landed the same day: attn11 1.18.0 and 1.18.1** ship all five of the modern block's pieces (RMSNorm, QK-norm, gated attention, SwiGLU, the untied head) and measure them (attn11 X050–X052): all five −6.8 % held-out under Adam and −3.4 % under Muon at 52 K parameters. `ml-ai-handoff.md` and `planning/shared-crates.md` carry 1.18.1. The rupantara extraction issue is filed in both repos; it asks for the descriptor fields in rupantara's 0.7.x.
- **The review's first item shipped the same day: akshara 1.3.2** loads GPT-2's pretrained vocabulary, and anukūlana 1.6.2's `gpt2-text` uses it for text in, text out, matching HF transformers' greedy output id for id. `ml-ai-handoff.md`, `applications/libs/README.md` and `planning/shared-crates.md` carry akshara 1.3.2 and anukūlana 1.6.2. The handoff also records that the staged GPT-2 GGUFs carry no tokenizer metadata, which anukūlana's text-in/out wiring has to work around.
- **Corrections:** `generative-paradigms.md` listed GRPO as research-watch, but tarka has had it since 0.3.0. `ml-ai-handoff.md` points at the review, adds the six gaps to its pick-up list, and records prajna at 1.0.3. The planning ledger's ML/AI row carries the pointer.

### Added — `iso.cyr`: the disk image builds, and boots under OVMF to `agnsh` (2026-12-10)

- **`scripts/src/iso.cyr`** builds `agnos-x86_64.img` (GPT, FAT32 ESP with gnoboot 0.9.0 and agnos 1.57.19, writable ext4 rootfs), its SHA256 and a contents list, without root or a mount. Every tool in `/bin` is compiled for agnos during the run, at its own repo's pin. `--boot` boots the result under OVMF and checks that the shell started. Build and boot take 27 s.
- **What was checked.** Beyond the automated boot check, commands were typed into the booted image: each of the 16 tools answered a command (for most, only `--version` or `--help`), and a file written there survived `poweroff` and a second boot. An image with `/bin/agnsh` removed fails the check, and a tool that does not compile stops the build with the compiler's errors. **Not checked: real hardware.**
- **`scripts/src/iso_plan.cyr`** holds the manifest, the layout and the input checks; **`scripts/tests/iso.tcyr`** (43 assertions) covers them and fails if `install-media.sh` and the image layout drift apart. CI builds `iso.cyr` and runs the suite.
- **`Makefile`**: new `make iso`; `make boot-iso` builds and boots the image instead of failing with "not yet implemented"; `make iso-check` runs the image's own resolver instead of `boot --iso-check`.
- **Manifest changes, from what the programs do:** `klug` added; `nous` dropped (ark compiles it in, and its own program is a self-check); `phylax` enters at 1.3.4, the first version that builds for agnos (1.4.0 is the first that detects the EICAR test file). `aegis` and `kavach` ship (operator decision), but their programs are placeholders. These and the missing CA bundle are in `distribution.md`'s open list.
- **Rebuilt from published releases** the same day, after the fixes the first image led to were tagged: phylax 1.4.0, nous 1.7.5 and ark 1.5.4 (also takumi 1.1.6, sankoch 2.10.1 and agnova 0.7.3, whose programs are not in the image). Each tool's source was compared with its published tag and matches. The image passes the same boot check, and in it `ark status` reports real counts and `phylax` detects the EICAR file and reports an unreadable file as an error. **Found in the same run:** the kernel cannot write a file over 4,243,456 bytes, and deleting a file the image shipped loses its space until `e2fsck` (`distribution.md`). The registries carry the new versions.
- **The boot check makes one attempt** (2026-12-11). It used to retry up to three times because the loader sometimes stopped at `fail @ EBS`. That was a gnoboot bug, fixed in 0.10.0; with it, 20 of 20 single attempts pass.
- `distribution.md`, `roadmap.md`, `docs/installation/README.md`, `scripts/README.md`, `docker/README.md`, `README.md` and `CLAUDE.md` updated to match.

### Added — the self-build loop on the roadmap (2026-12-10)

- **`roadmap.md`: "fix AGNOS on AGNOS" is the milestone after the image base** (operator decision): edit the kernel, build it, install it with `ark` and reboot into it, all on AGNOS. It is the kernel-only version of the ark v2 path's self-host goal, which now follows it. The section lists each step, what is missing and who owns it. It is rung 3 of the ship ladder; the rungs after it move down one.
- **Measured for it: agnos compiled its own kernel.** On agnos 1.57.19 in QEMU (KVM, 4 GB), from a scratch copy of the image, a patched `cycc` 6.7.18 built the whole 1.57.19 kernel in 3.9 s (1.1 s on the host), byte-identical to the published `agnos-x86_64` (2,733,632 bytes). Unpatched, `cycc` stops at `cannot map the 246 MiB compiler arena`. The patch is two small blocks and was made on a scratch copy only.
- **Filed, one issue each:** cyrius (the compiler's memory request on agnos, with the tested patch), agnos (the boot partition is read-only, so `ark` cannot install a kernel) and gnoboot (one kernel path and no way back, with a proposal for a trial boot).
- **Two of the steps are built (2026-12-11).** gnoboot 0.10.0, released, starts a new kernel once and goes back to the old one; agnos 1.57.20, not released yet, can install one (`boot_kernel`#116) and confirms it when it comes up. Checked on the disk image under OVMF with both: a good new kernel became the default, one that hung was set aside and the next boot was the previous kernel, and files over 4 MiB copy and delete cleanly. Nothing has run on hardware.
- `planning/ark-v2-sovereignty-path.md`: a dated note on the new order and on the kernel gaps that have closed since June.

### Changed — repo cleanup, the last 6.6.2 pins, and the roadmap / ISO / AI-ML / desktop plans brought current (2026-12-10)

- **Repo root cleaned, nothing deleted.** The 17 root captures were promoted into `docs/development/prior-art/` under dated names: the 1.56.53, 1.56.60, 1.57.0 and 1.57.1 burn captures (`kernel-*-iron-*.txt`), the eleven 2026-08-14 → 08-22 desktop-burn captures (`desktop-*-iron-08xx.txt`, formerly `ae*.txt`, `opacity.txt`, `klug.txt`) and the Linux-side HDMI-audio playback reference (`hdmi-audio-linux-*`). Citations in `iron-nuc-zen-log.md` and `state.md` now link the new paths (agnos's `state.md` and CHANGELOG still cite `agnosticos/basictests.txt`). Five uncatalogued burn photos moved from a root `iron-nuc-zen-photos/` into `docs/development/iron-nuc-zen-photos/`. The root keeps only `vbios.rom` (docs cite it at that path), the scratch `shift.cyr` and the generated `ifran.db`, all gitignored.
- **The boot pipeline moved from cyrius 6.4.17 to 6.7.18.** 6.4.17 was no longer installed locally, so `scripts/` could not build here. `boot.cyr` and `read-boot-log.cyr` build, the suite passes, and `boot.cyr` is warning-free after its duplicate `file_exists` was removed (since cyrius 6.6.20 a redefined fn binds every call, the stdlib's own included, to the last definition; the two were equivalent). `--status` reads `cycc` instead of the retired `cc5` and lists `agnodrm` in place of `agnosys`. `CLAUDE.md`, `scripts/README.md` and `state.md` updated to match.
- **The last eight repos on cyrius 6.6.2 moved to 6.7.18** (each baselined at 6.6.2 first; every check compared by count; dep tags moved to the newest published tags in the same edit). Patch releases, dated 2026-12-10 and published (checked against the GitHub tags; gpumm is a local testing item with no repo, so it is not released): **agnova 0.7.2**, **bazaar 1.0.7** (lockstep with zugot 1.0.7, as its release workflow requires), **cyim-lsp 1.5.5**, **gpumm 0.2.1**, **mishran 0.5.8**, **prajna 1.0.3**, **shakti 0.7.3**, **takumi 1.1.3**. takumi's baseline-red build is fixed (879 tests pass; its integration script's only failure is an optional sweep of the local zugot checkout, 538 recipes against a floor of 539, which an older takumi binary reproduces). Downstream, **cyim** moved to cyim-lsp 1.5.5 and **jalwa** to mishran 0.5.8, every check matching its baseline: **cyim 1.13.2** and **jalwa 1.5.2**, both published. **shakti 0.7.4** (published) follows 0.7.3 with security repairs: `-p` is root-only (any user could point the setuid binary at another root-owned policy file and run commands as root), `include_dir` must be absolute, and a policy with an unknown key or section or a wrongly typed value is refused instead of partly read — breaking, so keep a root shell open when upgrading. Findings carried in those repos' CHANGELOGs: shakti 0.7.3 picks up two stdlib PAM fixes that change real login behaviour (CYRIUS-2026-0029, -0050 — re-test on a host with `unix_chkpwd`); prajna's demo M5 losses moved in the fourth significant figure from the stdlib's more accurate `tanh` (cyrius 6.6.13), proven by control builds; takumi had a real off-by-one in an error write. Registries synced; every local repo now pins 6.7.18.
- **Roadmap reviewed against the live repos.** The dated ship ladder is replaced by an undated, rung-gated one (a distributable image → the owed iron burn → founder daily use → closed beta → public beta → GA). The ISO item carries its current status and open decisions; the disk-image assembler is marked prototyped (agnova's `native-file` backend); ark v2's nous half is partial (nous 1.7.2/1.7.3); R2 is dropped (no live script references `recipes/`); the GPU pointer says 1.56.x is closed; the desktop's dangling "channel band" pointer is fixed; public-face dates are unset.
- **`distribution.md` is the single ISO doc.** New: PID 1 is the kernel's own init exec'ing a hard-coded `/bin/agnsh` (agnos `kernel/user/init.cyr`) — so the kybernet binary and argonaut leave the T0 manifest; `cyim-lsp` is compiled into cyim, not a rootfs file; `shakti` is not applicable on agnos today (no uid model); owl and sit still need `--agnos` builds; `--iso-check`'s READY is a host-artifact inventory, not ISO readiness; the initrd location re-verified at agnos 1.57.19. Open: ext4 through host `mkfs.ext4` vs agnova's in-process ext2 writer. `iso-pipeline.md`, `iso-stage4-plan.md` and `summer-2026-arc.md` carry HISTORICAL banners, and their links in `scripts/README.md`, `docker/README.md` and the installation docs point at `distribution.md`.
- **`README.md`**: badges (agnos 1.57.19, Cyrius 6.7.18), the unburned span to 1.57.19, GA undated, and the quick start no longer advertises `--status` / `make boot-test` as ways to boot (agnos boots through gnoboot + OVMF; see agnos's `scripts/smoke/`). `docs/installation/README.md`: RISC-V slotted for cyrius v6.8.x/v6.9.x.
- **AI/ML plans** (`ml-ai-handoff.md` and twelve `planning/` docs) rewritten against the live repos after the 2026-11 release wave: current versions; shipped plans marked historical (ml-product-mining, type3-weight-import, ifran-port); multimodal's contradictions removed (conv, the sight proof and STFT have shipped; cross-attention is the one unopened item); murti's int-SIMD gate removed; tanur's substrate is dhancha → setu → aethersafha; the talk loop gains speech synthesis (hoosh 2.12.2); an unsourced Pi 5 throughput figure withdrawn; dep-tag drift after the wave noted. `planning/README.md` and `shared-crates.md` rows updated.
- **Desktop plans**: this repo's `planning/desktop-arc-handoff.md` is now a pointer stub to aethersafha's live docs (keeping its instrument lesson and gotchas verbatim); `native-display-protocol.md` and `shared-buffer-present.md` carry dated status banners (`anu` was the dropped working name for the `#97` channel band); `os/aethersafha.md` status rewritten. `state.md`'s desktop lines and `CLAUDE.md`'s aethersafha row corrected (the `#86` ceiling was re-measured at 16 on 2026-08-22; cyrius-doom vendors setu since 0.36.1 but has never run as a window over setu; client surfaces GPU-composited from 2026-08-07, every layer from 08-08). Staleness in aethersafha's own docs is reported, not edited — that arc owns them.
- `planning/parallel-pki.md`: the DEF CON beat re-dated to August 2027.
- **Operator rulings, recorded where each is decided:**
  - **The image's rootfs is ext4**, built through host `mkfs.ext4` (N3 re-confirmed over agnova's in-process ext2 writer, which stays the server-stage assembler prototype) — `distribution.md`, `roadmap.md`, `docs/installation/README.md`, `doc-health.md`.
  - **shakti is an agnos target**, on a privilege model where **users and agents have separate ids**. This supersedes the 2026-08-31 conclusion (agnos `issues/archived/2026-06-16-shakti-privilege-model-kernel-gap.md`) that shakti should be "Linux + aarch64 only; AGNOS N/A by architecture". Recorded at the top of `planning/identity-and-authorization-model.md` (with its Layer 3 "not via uid" line and open question 8 marked under review), in `distribution.md`'s T3 manifest, and in shakti's own `docs/development/roadmap.md` § 0.8.x and 0.7.3 notes. **Decided the same day: the ids are userland identities, sigil-rooted and enforced by kavach** — the agnos kernel gets no uid/gid model, `getuid` stays 0, and the identity plan's "multi-user via avatara overlay, not via uid" stands. The work is therefore shakti's: an agnos backend that elevates by kavach capability under the caller's user or agent id.

### Changed — article cleanup: six retired, the rest corrected and de-boasted (2026-12-10)

The operator asked for an audit of the ledger articles and a review of the rest, with unnecessary and boastful articles removed, since the projects are no longer aiming at a speedy release. Four parallel reviewers read all 23 files in `docs/articles/` (about 70,000 words); their findings were spot-checked against the source files before anything changed (one claimed misattribution — the impetus quote — was wrong and discarded). Decisions were the operator's: delete six, keep the rest and edit them in place with a dated note, and lift the freeze on Port Ledger Volumes 1 and 2 for wording only. Three editors then worked on disjoint files; every edit was reviewed as a diff against a snapshot taken before the pass.

- **Deleted** (git history keeps them): `_outlines.md` (every outline shipped, dead or stale), `methodology-is-the-trap.md` (a duplicate of sovereign-compiler's update, combative toward a named author, with wrong dates), `why-gigacenters.md` (a held outline whose murti demo no longer exists), `entity-vs-skynet-doom.md` (an outline for an unbuilt demo), `what-5.5.x-taught-5.6.x.md` (its two lessons moved into `design-patterns.md` §8), `draw-the-line-after.md` (a stale copy of yantra's article that missed yantra's own correction, ~3× → ~1.35×). Their few inbound links were removed or re-pointed (micro-work → design-patterns §8; summer-2026-arc → plain text).
- **Port Ledger Volumes 1 and 2** (frozen; wording only, measurements unchanged, banners record the edit): velocity boasts and superlatives cut; O-phase labels made to match Vol 1's own table; caveats added for kavach's 500× (a tokio runtime built per iteration) and abaco's Miller-Rabin (12× against its first port — Rust is still faster, 3,159 vs 4,000 ns); a dead link re-pointed to the archive; three repo counts fixed to match their lists.
- **Port Ledger Volume 3:** the hisab entry is rewritten because hisab withdrew the v2.2.0 column it cited (a ~240 ns clock pair per row); current ratios 9×–85×, and the binary- and source-size wins no longer hold as built. Version labels and counts fixed, boasts cut, the scattered "6.0.x head-to-head" promises consolidated into *Receipts Owed — as of 2026-12-10*, the held cluster marked resolved, and the audit block made runnable.
- **Port Ledger Volume 4 and *Rust Is the Floor*** (written earlier the same day) were audited too: pravash's test cell (391 of 405), five ports that still run a cargo oracle (tanmatra, impetus, ushma, kimiya, selah — so selah is not "the outlier", and the no-Rust-tooling rule dates from mid-November), ganita's correctly rounded tier not yet in the bundled stdlib (cyrius 6.7.18 bundles ganita 1.2.15), PE/aarch64 replays being under wine/qemu, and boastful phrasing. `port-method.md` and design-patterns take the same corrections.
- **kybernet's 1,583×** was never a Rust comparison: it is kybernet's own mount cache (145 µs → 92 ns, its CHANGELOG). Corrected in Vol 1, the benchmarks article, `thesis.md`, `design-patterns.md` and `applications/libs/kybernet.md`.
- **The other twelve articles** were edited in place, each with an `Edited 2026-12-10` note: the claims later shown wrong are corrected (among them "the OS shipped", "now beating Rust", the security table calling buffer overflows "eliminated", "shipped RISC-V", the sit-is-a-scaffold status, mabda's fold date and the still-open wgpu bridge, the stdlib fold count) and the velocity boasts, superlatives and contest framing are cut. *The Price of Porting Early* now concedes that its first-impression argument did not hold, and design-patterns §3 says the same. Private business context was removed from `your-claude-md-isnt-lying.md`.
- **`doc-health.md`:** the flagged-articles table is replaced by a resolved note, and the Tier 4 table lists the 17 remaining files with their current status.

### Added — the science-stack port articles and the port method (2026-12-10)

The sixteen Rust→Cyrius ports of 2026-11-08 → 12-05 (tanmatra, impetus, ushma, kimiya, pravash, bijli; pramana, rasayan, bodh, sangha, jantu, jivanu, mastishk, sharira; selah, soorat) had no article. Their plans, parity ledgers, ADRs, CHANGELOGs and Rust-vs-Cyrius benchmark docs were read in full (four parallel readers, every figure cited to a file and line), and every number and quotation used below was re-checked against its source before it was written.

- **`docs/articles/port-ledger-volume-4.md` (new) — Port Ledger Volume 4: The Science Stack.** Open and accreting. One row per port (Rust spec, Cyrius release, golden rows, Rust-test ledger, public surface, Cyrius ÷ Rust speed), per-port entries, what the ports found in Rust and glibc, what they sent upstream, and audit instructions. **The ledger arc grew to six volumes** (operator decision, 2026-12-10): the compute wave takes Volume 4, the post-v6.x platform expansion moves to Volume 5, the full-ecosystem synthesis to Volume 6. Volumes 1 and 2 are frozen and keep their five-volume roadmap text; Volumes 3 and 4 record the change.
  - Its "Where Rust Still Wins" section is the largest yet: on per-operation benchmarks the ports run a median of **4.38× (pravash) to 14× (jantu) slower** than Rust. The causes are the repos' own: correctly rounded transcendentals (a `pow` at about 140 ns against glibc's 12), a real call per measured operation where criterion inlines, and no cross-module inlining or vectorization yet.
- **`docs/articles/rust-is-the-floor.md` (new) — Rust Is the Floor.** The method and how it was reached: Rust as scrap (April–June), Rust as the bar (June–October), Rust as the floor (November–December). Why correct rounding rather than glibc's bits, what that costs, and the general rule for any port off a language.
- **`docs/development/planning/port-method.md` (new).** The working checklist: ten steps from the pre-port Rust audit release to retiring `rust-old/`, the files each port carries and the repos to copy them from, the rules the wave converged on, and the Cyrius 6.7.18 traps the ports recorded (each to be re-checked before relying on it). Linked from the planning index, the port-path ledger row and `software-port-path.md` §0.
- **Existing articles, dated additions only:**
  - `port-ledger-volume-3.md`: a 2026-12-10 note in *Receipts Pending* points at Volume 4 and the six-volume arc (its cross-architecture item moves to Volume 5); the Related footer links Volume 4.
  - `the-price-of-porting-early.md`: a *Since This Was Written* section — the deferred compute wave shipped, still slower on micro-benchmarks, with the method it arrived with; the re-vendoring churn after kimiya 2.0.2; ganita 1.3.0's correctly rounded tier as the stdlib payoff.
  - `cyrius-vs-rust-benchmarks.md`: a dated "compute ports" note leads *Since This Was Written*.
- **`design-patterns.md`.** §3 (port-first sequencing) records that the first compute wave landed; a new *Patterns Yet to Add* stub, "The source is the floor, not the definition of correct".
- **`doc-health.md`.** Tier 4 rows for the two new articles and the three updated ones (the merged memory-should-be-sovereign / price-of-porting-early row is split back into two).

### Changed — registry sweep: versions, the science-crate ports and selah (2026-12-10)

A month since the last sweep. Every local repo's `VERSION` and `cyrius.cyml` was read (163 directories). The kernel head (agnos 1.57.19), the newest cyrius tag (6.7.18) and the desktop (aethersafha 0.18.2) have not moved since 2026-11-10, and there is still no iron burn after 1.57.1.

- **Registries.** 57 Version cells synced: 48 in `applications/libs/README.md`, 6 in `applications/binaries.md`, 2 in `planning/shared-crates.md`, plus selah's move. Every row with a local clone now matches its repo; the rows with no local clone were not checked.
  - **selah graduated:** 1.0.0 (2026-11-14) is its Cyrius port of the Rust crate 0.30.0, now at 1.0.2. Its row moved from shared-crates (pre-1.0 count 22 → 21) to libs Graphics & Rendering (9 → 10; total v1.0+ libraries 95 → 96).
  - **Ports recorded in the libs Domain cells.** Cyrius 2.x libraries now: bijli, kimiya, pramana, pravash, rasayan and ushma (2026-11-12 → 11-18), then bodh, jantu, jivanu, mastishk, sangha, sharira and soorat (2026-12-03 → 12-05). The four rows that said "still Rust, port scheduled" or "port under way" (bijli, kimiya, pravash, ushma) are corrected. **bhava** shipped its final Rust release (2.1.0, 2026-12-04) and is porting toward 3.0.0.
  - **drishti's AV1 arc closed at 0.8.11** (2026-12-07). AV1 took two minors, so the later arcs each moved one (H.264 0.9.x → freeze 0.13.x); the drishti row and the *Video Codec Projects* intro now say so.
- **`development/state.md`.** The cyrius pin table is rewritten: 134 repos pin 6.7.18 (agnos and 133 others), every older 6.7 pin has caught up, and eight repos remain on 6.6.2 (agnova, bazaar, cyim-lsp, gpumm, mishran, prajna, shakti, takumi). The refresh line records that the kernel, cyrius and desktop heads did not move.
- **`CLAUDE.md`.** The bhava row says **Porting** (it said Pending).
- **`planning/software-port-path.md`.** Re-derived from local manifests; the GitHub org listing was **not** re-enumerated, so the 2026-11-10 total (223 repos) is carried forward and a repo created since is not counted.
  - The Done list is 128 → **142**. The 14 additions are the ports above, each listed with its release date. bhava replaces kimiya as the port in progress.
  - The Rust tiers lost the ported repos: pramana leaves Tier A, Tier B is down to bhava and vanaspati, Tier C lost bijli, pravash and ushma, and soorat (Tier D) and selah (Tier E) are gone. The six physical-science repos that now have local Rust clones (brahmanda, falak, hisab-mimamsa, jyotish, kana, tara) are marked `[L]`. The 2026-11-10 "scheduled next: bijli, pravash and ushma" note is replaced with the record that all three shipped; no next port is recorded.
  - Counts: 142 Cyrius · 39 Rust (13 local, 26 GitHub-only) · 8 unported games · 34 other, plus bhava in progress — 224 in all, as before.
- **`planning/README.md`.** The software-port-path ledger row and section carry the same counts and the landed wave.

### Changed — doc sweep: versions, ports and toolchain caught up (2026-11-10)

The docs were six weeks behind (last refreshed 2026-09-28). Every local repo's `VERSION`, `cyrius.cyml` and `Cargo.toml` was read (149 directories), and the GitHub org listing (223 repos) was used for the repos with no local clone.

- **Registries.** 114 Version cells synced: 67 in `applications/libs/README.md`, 19 in `applications/binaries.md`, 28 in `planning/shared-crates.md`. Every row with a local clone now matches its repo.
  - The 39 GitHub-only rows were left alone. None of those repos has been pushed since the last sweep.
  - **rekha graduated:** 1.0.0 was tagged 2026-10-13. Its row moved from shared-crates (pre-1.0 count 23 → 22) to libs Graphics & Rendering (8 → 9; total v1.0+ libraries 94 → 95).
  - Row descriptions were updated only for rekha, kashi, the agnos row, and the port-status cells listed below. The rest were not re-verified.
- **Ports.** In libs/README.md and `planning/software-port-path.md`:
  - **tanmatra** 2.0.0 (2026-11-08) and **impetus** 2.0.0 (2026-11-10) are Cyrius now.
  - **kimiya**'s port is in progress: Rust 1.2.0 is frozen in `rust-old/`, heading for 2.0.0.
  - **bijli, pravash and ushma** are still Rust. Each shipped a toolchain + correctness-audit release on 2026-11-09, the step that preceded the impetus and kimiya ports. They are **scheduled as the next ports** (operator, 2026-11-10), with port plans still to be written. That is recorded in their libs rows, in software-port-path's physical-science tier, and in the planning ledger's port-path row and section, where the 2026-07-05 counts are also replaced.
- **software-port-path.md.**
  - The Done list is re-derived from local manifests: 91 → 128, plus kimiya in progress. The 37 additions are ported repos and repos that were Cyrius from birth, listed separately.
  - The Rust tiers lost the ported repos, and the local-clone markers were updated.
  - The counts were re-run against the org: 128 Cyrius · 53 Rust (13 local, 40 GitHub-only) · 8 unported games · 34 other.
- **`development/state.md`.**
  - agnos 1.57.10 → **1.57.19** (2026-11-09). There is still no iron burn after 1.57.1, so the unburned span now runs 1.57.2–1.57.19 (ZFS read/write, VT-d queued invalidation, `#109`–`#115`, aarch64 compiling and linking, the cyrius 6.7.18 move). Next free syscall: `#116`.
  - The cyrius pin table is rewritten. 102 repos pin 6.7.18; the older 6.7 pins and the 15 repos still on 6.6 are named. The newest tag is **6.7.18** (2026-10-23), and 6.6.x closed at 6.6.20 (2026-10-07).
  - VT-d queued invalidation is removed from the open list, and the aarch64 line now says it compiles but has never booted.
  - The desktop note records aethersafha 0.17.x / 0.18.2 (none of it on iron).
- **`CLAUDE.md`.**
  - The Cyrius paragraph now describes v6.7.x, the language minor (6.7.0 → 6.7.18), adds v6.6.x to the closed minors, and dates RISC-V's re-homing to v6.8.x/v6.9.x.
  - The aethersafha row says cyrius-doom vendors setu 0.9.1 (it said 0.7.0), and its "NOT Wayland" note is scoped to the compositor: Wayland stays a frontend for cross-platform clients.
- **`planning/README.md`.** The ML/AI ledger row's pins are updated: all but prajna and mabda are on 6.7.18, and attn11's dep tags have caught up.

### Changed — murti recorded as having no repo (2026-11-10)

The pre-pivot Rust `murti` crate (0.1.0, a broker over 15 external inference backends) was deleted from GitHub and from the local clone. Several docs still described it as a live crate or a port in waiting, which contradicted the 2026-07-01 decision in `docs/development/planning/murti.md`: there is no port, and the model-load seam is prototyped inside hoosh. Corrected:

- `planning/shared-crates.md` — the murti row is removed from *In Progress* (pre-1.0 count 24 → 23, re-counted).
- `planning/roadmap.md` — the *Murti* entry no longer says "Scaffolded 0.1.0 … Ollama replacement". It now says there is no repo and the work is deferred until demand appears.
- `roadmap.md` — the forward tracks for local-inference optimization and computational architecture no longer name murti as an owning repo.
- `planning/README.md` — the IDEA-ONLY and DEAD entries record the deletion. The 2026-08-01 "none cloned locally" is now scoped to that check, since tanur, selah and muharrir are cloned locally.
- `planning/murti.md` — the header records the deletion. A new status note says the Type-3 importer condition holds, the second-consumer condition is not recorded as met, and hoosh 2.11.0 (ADR-014) already serves tentib in-process.
- `ml-ai-handoff.md`, `planning/integer-native-ml.md`, `planning/multimodal-substrate.md` — murti is no longer listed as a serving consumer. hoosh is.
- `vision/architecture/k8s-roadmap.md` — a header note marks its murti items as the dead Rust-era design.
- `doc-health.md` — the `planning/murti.md` row is re-dated.

### Changed — the AGNOS accounts have fixed ids (2026-11-02)

`config/init/agnos-init.sh` made agnos and agnos-llm with `useradd -r`, which takes whatever system uid
is free. argonaut 1.20.0's default services now drop root to fixed numbers, and kybernet 1.12.0's
agnos-init owns their runtime paths and grants their devices by the same numbers, so the accounts have
to match:

| Account | uid:gid | Who runs as it |
|---|---|---|
| agnos | 900:900 | daimon, aethersafha |
| agnos-llm | 901:901 | llm-gateway (hoosh) |
| user | 1000:1000 | agnoshi, the interactive user |
| group video | 44 | aethersafha, for `/dev/fb0` |
| group input | 104 | aethersafha, for `/dev/input/event*` |

These are the numbers the pre-Cyrius installer already used (`scripts/archive-pre-cyrius/build-installer.sh`).
An account that already exists at another number is not renumbered, since its files would need to
follow it; the script logs a warning naming the account and the number the services expect. Checked in
a fresh `ubuntu:26.04` container, run twice: the ids came out as listed, and the second run changed
nothing and warned about nothing. That image ships its own `ubuntu` account at 1000, which had to be
removed first. With it in place, `user` could not be created, and the new warning said so.

### Changed — `install-media.sh` full provision builds a complete drive in one pass (2026-10-16)

Prepared for swapping archaemenid's 1 TB AGNOS NVMe for a 512 GB one. The full-provision mode (`sudo ./scripts/install-media.sh /dev/nvme0n1`) is the new-drive path, and it now produces the same drive the update modes maintain:

- **Seeds the whole staged rootfs.** Provision used to copy `/bin/agnsh` and nothing else from `agnos/build/rootfs`, so a fresh drive had no desktop tools, no `/fw` GPU microcode, no `/etc/ssl` and no wallpapers until a second `--update-fs` pass. Provision and `--update-fs` now share one `stage_rootfs` function.
- **Requires the staged rootfs before the wipe.** A missing `build/rootfs/bin/agnsh` now stops the run before anything is destroyed. Previously it made a drive with no shell.
- **Refuses a disk whose logical sectors are not 512 bytes.** agnos's ext4 and FAT probes (`ext2_probe_backend`, `fatfs_probe_backend`) refuse any other size. On a 4Kn drive gnoboot and the kernel would load and then find no agnos-fs. On NVMe, the refusal prints the `nvme format --lbaf` fix.
- **Waits for the partition nodes** (`udevadm settle` plus a bounded poll) instead of a fixed `sleep 1` after `partprobe`.
- **Fixed: a stale `/bin/tonegen` replaced the staged one.** `stage_doom` copied `agnos/tests/audio/build/tonegen` after the rootfs copy. That file was a 2026-07-04 leftover (114,080 B), and it overwrote the `tonegen_agnos` that `stage-tools.sh` builds and stages (165,224 B today). This affected every `--update-fs` and `--update-all`, as well as provision. The staged copy now wins, and the old path is only a fallback.
- **Formats agnos-fs with `lazy_itable_init=0,lazy_journal_init=0`**, so inode tables are zeroed at mkfs time. They no longer depend on what the drive returns for never-written blocks.

The partition layout is unchanged: 256 MiB ESP, 25 GiB agnos-fs and 512 MiB fstest at fixed offsets, with the rest of the disk left unallocated, so drive capacity does not matter. Verified without root: the pre-wipe guards were run against the live 1 TB drive (stopped at the confirmation), against the system disk (refused) and against a partition (refused). `stage_rootfs` was run into a scratch directory and diffed against the stage. The 4096-byte refusal was exercised in isolation. **A real provision has not run yet**; the 512 GB drive will be its first.

### Changed — ecosystem doc-currency sweep, agnos 1.56.4x → 1.57.10 · Cyrius 6.5.x → 6.6.8 (2026-09-27 → 09-28)

The genesis docs were anchored at agnos **1.56.40–1.56.46** and Cyrius **6.5.x**. Those anchors came from the 2026-08-05 genesis sweep, a 2026-08-17 `state.md` refresh and a 2026-08-23 registry pass, so the docs were seven weeks behind. This sweep brings them up to:

- agnos **1.57.10**: tagged 2026-09-26, built and gated, **not burned**. The last iron burn was **1.57.1 on 2026-09-08**.
- Cyrius **6.6.8**, the latest release: 6.6.7 shipped 2026-09-27 and 6.6.8 on 2026-09-28, and 6.6.9 is in progress. v6.6.x is active, and v6.5.x closed at 6.5.73. (The sweep began against 6.6.6; the two releases landed while it ran.)
- gnoboot **0.7.2**.
- aethersafha **0.16.27**.

Every version was read from the repo's `VERSION` file. Those files were spot-checked against the published GitHub tags first. The exceptions are puka 0.6.25 and cyrius 6.6.9, cycles opened during the sweep and not yet tagged. Where a volatile figure (a size, test count or recipe count) had drifted, it was replaced with a pointer, not re-pinned.

**What the anchor had missed.**

*Kernel, 1.56.45 → 1.56.60:*
- console line preservation
- `#99 proclist`, `#100 icmp_echo_ex`, `#101 readdir_at`, `#102 lstat`, `#103 statfs` and `#104 mountlist`
- `#96 fork`, shipped at 1.56.54 and corrected at 1.56.55
- the size-multiply overflow class, plus a toolchain pin that `build.sh` now enforces (1.56.51)
- the ring-3 TSS I/O-map hole, closed (1.56.52)
- kernel-log timestamps
- a recovery shell that can power off
- `#105 blkstats`, minted and then withdrawn

*Kernel, 1.57.x — the arising-issue-repairs minor:*
- the move onto the Cyrius 6.6 line
- a kernel-embedded TrueType face
- per-process kernel stacks
- the blocking model, including a `kill` that acts and sockets with owners
- blocking pipe and channel I/O
- VT-d translation, turned on for the first time and in QEMU only

*Iron:*
- The channel band ran the desktop on 2026-08-07.
- PS/2 was deleted, and the pointer, drag and GPU-composited frames followed on 2026-08-08/09.
- HDMI audio was shelved on 2026-08-11.
- Per-window opacity, via `#92` op 0x06, ran on 2026-08-16.
- The desktop's iron defect list was empty by 2026-08-19. On 2026-08-22 the first frame-cost measurement put it at **~7–15 fps**.
- Four validation burns passed: 1.56.53 (2026-08-30), 1.56.60 (2026-09-03), 1.57.0 (2026-09-07) and 1.57.1 (2026-09-08).

Touchpoints:

- **`docs/development/state.md`**: re-anchored to 1.57.10 and kept under the 80-line cap. It now carries:
  - the unburned span
  - the four burns
  - a pin table that reflects the 6.6.2–6.6.7 spread
  - "no cycle open" in place of the stale "1.56.45 open"

  The open list gained VT-d queued invalidation, aarch64 not compiling and IPv6 being absent. `cyim` left the list, because its agnos build was restored at cyim 1.8.1.

  The ledger no longer implies that every 1.56.45–1.56.60 feature ran on iron. The two kernels burned PASS, but `#96 fork` and the recovery shell's power verbs have only run in QEMU.
- **`CLAUDE.md`**:
  - status line
  - aethersafha row: first iron desktop 08-03, then the GPU path, the fps figure and the live handoff location. DOOM's `PM_SETU` re-proof is still owed: setu cut over at 0.8.0, but cyrius-doom still vendors setu 0.7.0.
  - agora row: "agnos has no fork" is scoped to before 1.56.54.
  - Cyrius paragraph: v6.6.x active, 6.6.7 and 6.6.8 out, 6.6.9 in progress; v6.5.x closed at 6.5.73. Its "current release" pointer now names the newest tag, because `cyrius/VERSION` names the open cycle.
  - Build block: the boot-path caveat below.

  Two Cyrius rules had gone stale:
  - The **reason given for the bare `_entry();` call** was fixed upstream at cyrius **6.1.32** (2026-06-11). The init rsp has been parked in `r15` at the entry landing since then, so both shapes see argv on agnos. The bare call stays the house form, and `args_init` is still required on the host.
  - The **`var X[N]` rule.** On 2026-09-27 this sweep rewrote it to say a module-scope array is N×8 bytes only before the file's first bare top-level statement and N bytes after it — taken from an agnos source comment and a memory note. **That was the behaviour before cyrius 6.4.10**, which made module-scope arrays uniformly N×8 on 2026-07-05. Measured on 2026-09-28: a module-scope `var X[4]` spans 32 bytes before and after that statement, and a sentinel declared after it survives four 8-byte writes; a function-local `var X[4]` spans 8. `CLAUDE.md` and `first-party/example_claude.md` now state the current rule and date the old one.
- **Crate registries**: the Version column of `libs/README.md`, `binaries.md` and `shared-crates.md` was synced to live `VERSION` files. All 108 of those cells had drifted, and six more (mabda, sigil, yukti, ganita, vani, thoth) were re-synced on 2026-09-28 after overnight releases.

  Graduations:
  - **samvada 1.0.1** and **chitra 1.0.3** graduated to `libs/`.
  - **kashi 1.0.10** (v1.0 since 2026-05-28, never catalogued) was added.
  - **agnosai 2.1.0** was re-catalogued. It has been Cyrius since 2.0.0 (2026-08-14); this registry dropped it on 2026-07-05 as unported Rust.
  - soorat moved to Graphics & Rendering.

  New pre-1.0 rows: setu, rekha, mishran, sadish, dhancha, rupa, crab, klug and gpumm. sadish and rekha had been listed as "not yet scaffolded"; both have existed since 2026-07-05.

  Other corrections:
  - `cyrius-mine-cart` became a real Games row.
  - The `cyrius-chellys-beach-dash` link was fixed.
  - The mishran row had repeated `anu`, a codename the channel band never adopted. It now says `chan_*` on `#97`.
  - 30 Rust-era per-lib stubs were collapsed to the thin pointer pattern: the 24 with a Version table, plus six whose bodies were now false. Several said Rust for repos that are Cyrius today. `samvada.md`, `chitra.md` and `kashi.md` are new.
  - Consumer lists that named repos which do not consume the crate now read "intended, not wired".
  - The `cyim-lsp` row described a server; it is a client.
  - The `iam` row claimed a darshana colour path; it was never built.
  - The `argonaut` row said "rewire pending"; that dep left at 1.8.4.
- **`README.md`, `docs/AGNOS.md`, `docs/architecture.md`**:
  - Badges and anchors moved to 1.57.10 / 6.6.6 (the Cyrius badge to 6.6.8 on 2026-09-28).
  - New capability rows, each scoped iron vs QEMU.
  - The syscall section now covers 0–108 (`#105` withdrawn) by band, pointing to agnos's ABI doc.
  - The kernel-hardening line no longer claims controls that do not run as named: KPTI collapsed at 1.40.3; the KASLR allocator half went at 1.41.12, and the image slide needs a build flag nothing sets; IBRS is CPUID-gated; VT-d runs only in QEMU, and AMD-Vi is disabled on the iron box.
  - kavach's Landlock/seccomp is scoped to Linux targets.
  - takumi's recipes are CYML, which closes the 2026-08-05 carry-forward.
  - Port-time figures in AGNOS.md are labelled as port receipts.
- **Roadmap, history, timeline, philosophy, thesis**:
  - The late-August closed-beta target and the Black Hat/DEF CON 2026 dates are marked as **passed with no recorded outcome**; no new dates were invented.
  - The shipped channel-band item left the roadmap.
  - New timeline and history rows cover 2026-08-07 → 2026-09-26.
  - The cyrius-symlink drop is corrected: it happened at v6.1.1, not v6.1.0.
  - The iron target's APU is Cezanne, not Renoir.
- **`SECURITY.md` + `docs/security/`**: re-verified against 1.57.10 / 6.6.6 / 0.7.2, and nothing past 1.57.1 is called iron-verified.

  *Controls the docs listed as live that are not:*
  - **KASLR is not active.** This was already wrong on 2026-08-05. The kernel ships `ET_EXEC`, the slide needs a `CYRIUS_PIE=1` build that nothing sets, and the pmm seed is dead.
  - **The host-config `CRYPTO_USER_API` pin was never applied.** No config file carries the line.

  *Holes that are now time-scoped:*
  - user-pointer validation: a VA-window check through 1.56.51, a page-table walk since 1.56.52
  - ring-3 port I/O: open through 1.56.51
  - W^X: ELF text was RWX through 1.56.50. An RWX segment is refused since 1.57.2. The kernel identity map is still RWX.
  - ring-3 `#GP`: froze the box until 1.57.7
  - socket hijack: any process could use any connection until ownership arrived at 1.57.7
  - `kill`: only set a pending bit until 1.57.7
  - `mmap`: now has opt-in per-child caps (`#107`)
  - fork exists (`#96`). VT-d runs in QEMU only, and AMD-Vi is disabled on the AMD iron box.

  The identity section now follows the 2026-05-12 ruling: there is no per-process uid, by design, and shakti is N/A on agnos.

  ⚠ **New finding:** on AGNOS a loopback bind is not honoured. Through cyrius 6.6.6 the stdlib's agnos `sock_bind` drops the address, and `#56` goes out with the port alone (class ANY). A service that asks for 127.0.0.1 — daimon's `serve`, for one — therefore listens on the NIC. cyrius **6.6.7** (2026-09-27) fixed the stdlib half: the address now selects the listen class, and 127/8 gets agnos 1.57.7's loopback-only class. A server carries the fix only once rebuilt on it, and daimon, hoosh and bote still pin 6.6.6, so the five passages that describe the bug now say both things.

  *Userland facts corrected:*
  - daimon has asked for 127.0.0.1 by default since 2.3.0 (it bound `0.0.0.0` through 2.2.x), and it still has no auth.
  - hoosh auth still fails open.
  - shm allows cross-owner writes as well as reads.
  - ark's `require_signed` defaults to 0 outside the marketplace path.
  - Untagged cyrius deps are content-verified since 6.6.5.
  - The MUD does have a passphrase login.
- **Development docs**:
  - The planning ledger (`planning/README.md`) was re-dated row by row and gained an index of every file on disk.
  - The ISO docs now say `iso.cyr` is still unwritten, and that gnoboot has loaded an initramfs since 0.5.0 (the kernel does not read it).
  - `summer-2026-arc.md` now says every window passed with no record.
  - The `os/` pages, `software-port-path.md` (eleven Rust repos are now Cyrius), the guides and the infrastructure pages were updated.
  - A resolved agnos issue stub was closed.
- **Applications, installation, contributor docs**:
  - The app docs lost their 2026-04 fat-table volatiles and false technical claims. jalwa, mneme, agnostic and ifran are Cyrius; recipes are `.cyml`; the current agnoshi has no per-app intents.
  - `gnoboot.md` now describes the 128-byte version-2 `boot_info` (since gnoboot 0.7.1), with the full 80 → 112 → 120 → 128 history.
  - `CONTRIBUTING.md` / `SUPPORT.md`: pointed to `agnostos/agnos` (an unrelated account) → `MacCracken/agnosticos`, and nonexistent setup scripts were removed. The Cyrius examples used `//` comments, which do not compile. The rules "no deref / no mixed `&&`/`||` / no negative literals" are gone; all three work on 6.6.6, verified by compiling. The same repo fix applies to `.github/ISSUE_TEMPLATE/config.yml`.
- **Outside `docs/`**:
  - `scripts/README.md`: `cc5` → `cycc`, the retired GRUB/xorriso/squashfs ISO plan replaced, `read-boot-log.cyr` added.
  - `docker/README.md`: stiva is Cyrius-native; `iso.cyr` is not yet written.
  - `docker/mirshi-fanout/README.md`: dead `net-sweep`/`sched-sweep` links; agora serves agnos by poll multiplex, not serial accept.
  - `first-party-standards.md` and its example `CLAUDE.md` taught a trailing comment on the `cyrius =` pin line (CI reads it as the tag name), a live `path` beside a `tag`, an `agnosys` dep that no longer exists, and `syscall(60, …)`. That exit is a no-op on agnos.

**Completing the verification (2026-09-28).** The third verifier — registries, app docs, installation, contributor and development docs — died on a rate limit on 2026-09-27 without reporting. Its trail held about fifteen leads. Each was re-checked against the owning repo, and these were real:

- `gnoboot.md` said the KASLR / `ET_DYN` load path had never run. It ran at 0.6.0 (agnos's `kaslr-smoke.sh`: two boots, two distinct bases); what has not run is the 0.7.0 rewrite of it, which gnoboot's own `state.md` records as owed.
- `mneme.md` said the RAG client paths were deferred. mneme's `state.md` shows the daimon REST client (`/health`, `/v1/rag/query|ingest`) wired over sandhi, with only local ONNX inference still bridged out.
- `secureyeoman.md` described Node ≥ 22 in the runtime and a backend "migrating" to Rust. SY 0.5.0 (2026-04-18) took Node.js out of the server runtime. SY's own sources disagree about the release binary — its CHANGELOG and README name the Rust `sy-core`, while `release-binary.yml` still runs a Bun compile script — and the doc now says so instead of picking a side.
- `shared-crates.md`: the puka row said its agnos-desktop claim "must be re-proven" — it was, on 2026-08-07 over the channel band, and it took keys on iron from 2026-08-08. The attn11 row blamed a missing cyrius aarch64 trig polyfill that shipped in cyrius 6.4.16 the same day. The anuenue row's "agnos has no pipes" is scoped to before agnoshi's 1.8.0 pipelines (2026-06-27).
- `libs/mela.md` listed daimon and nous as consumers; only ark declares `[deps.mela]`. `libs/ifran.md` dated the Rust line's removal to 2.2.0; it was 2.2.1. The kashi row now notes thoth's vendored copy of the freestanding core.
- `CONTRIBUTING.md`'s release checklist ticked "Kernel boots under QEMU + OVMF" off `gnoboot/tests/ovmf_smoke.sh`, which asserts only gnoboot's hand-off banner. The checklist and the installation README now say what it proves.
- `system-requirements.md` put the NVIDIA floor at Kepler / GTX 600 beside a 595-series driver pin. NVIDIA's 470 branch was the last for Kepler and its 580 branch the last for Maxwell, Pascal and Volta, so the floor is Turing (GTX 16 / RTX 20).
- `scripts/README.md` said `boot --status` reports `cc5` missing. Where an old `cc5` build survives, it prints that stale binary's size beside the current `VERSION` (observed: `cyrius v6.6.9 (874232 bytes)`), and it still lists `agnosys`.
- `history.md` / `timeline.md` said setu 0.8.0 removed its agnos TCP arm; 0.8.0 removed the client's dial, and the listen/accept side kept TCP until 0.8.4 (setu's own 0.8.4 entry says so).
- `architecture.md`'s `.cyml` sentence now says both true things: CYML allows a markdown body after `---`, and zugot's recipes use the TOML part only. A `planning/README.md` pointer to ark's smoke script now follows its move into `scripts/smoke/`.

Three fresh verifiers then audited what the dead one had not reached — the development docs, the app / installation / contributor docs, and the registries with their lib stubs — and confirmed 25 more problems, all fixed:

- *Development docs.* `iso-pipeline.md` said `make boot-test` "works today"; it cannot load agnos since 1.30.0, and its "decisions pending" line now says they were locked in 2026-07. `exec-iron-manual-tests.md` said both halves passed on iron: part B's FAT32 half did (the 1.40.13 burn), but exFAT writes, power-cycle persistence and the dispositive host `fsck` never burned — and `state.md`'s ledger now carries the same exception for 1.34.x. The planning ledger's two-proc row kept a "zero kernel change" the same file retracts, and its 2026-08-02 "client pixels" were aethersafha's `--selftest` surface (the real two-client run was 08-03). `first-party-standards.md`'s test-runner snippet was Rust-shaped (`println!`, a ternary, `syscall(60, …)`); it is now the `assert_summary()` + `SYS_EXIT` form, compiled and run. Smaller: `cc5_aarch64` → `cycc_aarch64`, the buffer rule scoped by declaration scope in both first-party docs, stiva added to samay's consumers, gnoboot's version pointer, the photo catalog's naming convention.
- *Apps, installation, contributor docs.* The `cyim-lsp` row said every spawn failed from 0.2.0 — an over-retraction: the argv bug was latent until cyrius 6.3.15 put array locals on the stack, and cyim 1.4.1's smoke completed the handshake on 2026-05-07. `CONTRIBUTING.md` dated mixed `&&`/`||` precedence to 6.0.62; it arrived in 6.3.36. Also: agnostic's port is 8000; `Ctrl-a x` does not exit QEMU under plain `-serial stdio` (`Ctrl-C` does); cyim's agent-drive CLI dates to 1.0.0; ark declares sigil, nous, mela, agnostik and sandhi, and its stub's "does not directly execute" predated `--apply` and the native `.ark` installer; yazi and GTK3 are zugot recipes, not bazaar's; the aarch64 probe went silent at cyrius 6.1.1.
- *Registries and stubs.* samay's, vani's and yantra's "graduated" dates were catalogue dates; their 1.0.0 tag dates now stand beside them. The MUD row's "naturally consumes taar / kii / anuenue / bnrmr" is design intent — it declares only libro. mishran's single-process proof is QEMU-only, and the two-process retraction's reason is the rigged `net_ip`, not the hook. 97 stubs linked "libs registry" to the Applications index: 81 now reach the libs registry and 16 binary stubs the binaries registry. Nine collapsed stubs regained their consumer edges from the manifests. mabda's consumers are attn11 and ranga (puka dropped it at 0.6.8), dig depends on taar and cmdit, aegis's README-named consumers declare nothing, ranga's stub gained the no-LICENSE caveat, and taar's extraction date follows its CHANGELOG.

Also on 2026-09-28:
- **Cyrius 6.6.7 and 6.6.8 shipped mid-sweep.** `state.md`'s pin table, `CLAUDE.md`, the README badge and `AGNOS.md` now name 6.6.8 as the latest release and 6.6.9 as in progress. `AGNOS.md`'s "three stdlib folds" became a pointer to cyrius's fold table (twelve libraries as of cyrius 6.6.3).
- **Docs the sweep never touched.** Two issue templates offered an `agnosys` component (decomposed 2026-06-19). `path-c-sovereign-uefi.md` still opened with "NEXT AGENT — START HERE" for a plan that completed on 2026-05-13; it now says it is historical. `CLAUDE.md` linked a memory file at a GitHub path that 404s on both branches; it now uses the `[[memory]]` form the rest of the file uses. Six broken relative links in five files were fixed (`gnoboot.md`, `first-party-documentation.md`, `first-party-standards.md`, `shared-crates.md`, `guides/testing.md`). A malformed 2026-04-13 continuation row in `timeline.md` had put its event in the Source column.

**Operator decisions, applied 2026-09-28.**

- **`iron-nuc-zen-log.md` is the canonical log for NUC work.** `state.md` (the cap note and the pointers), the development index and `iron-log.md`'s own header now say so. `iron-log.md` is marked closed at its 2026-08-11 entry and kept as the record it is.
- **The closed beta is undated.** It slipped past early June and then late August 2026, and there is still a great deal to do before AGNOS is usable even for the operator's own daily work. The roadmap's status note now says the whole ladder is undated, because its first rung — living on the system daily — is not reachable yet. Its "slips by week, not by month" is marked as not having held. `CLAUDE.md`, `README.md`, `AGNOS.md`, `thesis.md`, the installation README, the planning ledger and `iso-pipeline.md` follow it. The public-beta and GA windows are kept as the 2026-06-29 plan, downstream of the closed beta, and not re-dated. The timeline gains a 2026-09-28 row.
- **The nine v1.0+ libraries without a stub now have one** — akshara, bhumi, cmdit, darshana, mehman, rosnet, samay, tyche, vani. Each follows the thin pattern and lists its consumers from the manifests.
- **Crypto boundary.** A Cyrius-era equivalent of the Rust-era note committed at `.claude/.../project_crypto_boundary.md` already exists: `planning/roadmap.md` § *Crypto/Trust Architecture* (sigil owns all AGNOS crypto and trust; SecureYeoman keeps agent-side session crypto), and the timeline marks the boundary resolved on 2026-04-01. No revisit note was needed. That section now carries a dated note on the two facts that moved since: sigil shipped ML-DSA-65 post-quantum signing, on by default since 3.7.6, and SecureYeoman 0.5.0 folded `sy-crypto` into `sy-core`.
- **Root burn captures: none removed.** All fifteen (`1570run`, `1571run`, `60run`, `basictests`, `klug`, `opacity` and nine `ae*` desktop captures) are unique. None has a byte-identical copy in any local repo. The `ae*` captures share 78–88% of their lines with a `prior-art/` capture only because every klug dump repeats the boot log; the rest is each burn's own evidence. The burn cards cite the three `*run.txt` captures by name. They stay for the later cleanup review, as do the other root scratch files: `vbios.rom`, `ifran.db`, `agnos-hdmi-linux.log`, `shift.cyr` and `result`.

**A finding, not just drift: the boot pipeline cannot boot the current kernel.** The interactive and `--test` modes of `scripts/src/boot.cyr`, and so `make boot-test`, hand the kernel to QEMU `-kernel`. QEMU has refused agnos since 1.30.0 (ELF64, no PVH note), and agnos boots through gnoboot + OVMF instead. The docs now say so. The code is unchanged. `--status` also still looks for the retired `cc5` binary (`boot.cyr:465`, `:534`).

**Flagged, not fixed:**
- **Handoff docs**, which belong to their arcs: `planning/desktop-arc-handoff.md` is a self-marked-stale copy, since the live one moved to aethersafha; `ml-ai-handoff.md` still says "17 repos on 6.5.27".
- **Arc-owned planning docs** whose bodies lag. The ledger now carries their current status.
- **Other repos' docs:**
  - agnos `state.md` still says boot_info is 120 bytes and gnoboot is 0.7.1.
  - agnos's ABI row for `#98` misses the 20-byte opt-in.
  - aethersafha `state.md` still lists 1.56.46 as open.
  - mishran's README says `anu`.
  - ifran's README says `rust-old/` was removed at 2.2.0; its CHANGELOG says 2.2.1.
  - szal's and ranga's READMEs still say Rust.
  - garjan, ghurni and nidhi ship no LICENSE file.
  - zugot's agnostic recipe still packages the Python line.
  - agnos `kernel/core/main.cyr:7779-7783` still describes the pre-6.4.10 `var X[N]` rule as current (its over-sized buffer is harmless).
  - attn11 still gates its hearing lane x86-only, with a manifest comment waiting on a polyfill cyrius 6.4.16 shipped.
  - agnos's ABI row for `#96` names agora as fork's consumer; agora's agnos arm maps even `AGORA_SERVE=fork` to poll and never calls it, under a comment that still says "agnos has no fork" (`agora/src/main.cyr:2219-2240`).
  - SecureYeoman's `release-binary.yml` (Bun compile) disagrees with its CHANGELOG and README (Rust `sy-core`).
  - cyim-lsp's CHANGELOG repeats the "every consumer since v0.2.0" overstatement; cyim's `state.md` dates its agent-drive CLI to 1.2.0 against its own CHANGELOG's 1.0.0.
  - cyrius's FAQ still lists "no mixed `&&`/`||`", fixed at 6.3.36 (hands-off — reported only).
  - agnos `scripts/test.sh` dates the `cc5_aarch64` drop to cyrius 6.1.0 (it was 6.1.1).
- **In this repo, left for the operator:**
  - the iron log (a burn log, not edited by sweeps): `#tracker-139-cycle`'s header still reads PENDING beside its own "Track B ✓", and its log-chain line calls the FAT/exFAT burn pending — consistent with the scoping above, but worth one reconciling line.
  - `planning/shared-buffer-present.md` (arc-owned) calls pixels unproven in its shipped-record paragraph while the ledger row records them proven on iron on 2026-08-02/03.
  - The repo's committed `.claude/projects/-home-macro-Repos-agnosticos/memory/project_crypto_boundary.md` describes a Rust-era `pqc.rs` and `sy-crypto` that no longer exist; its idea is carried by `planning/roadmap.md` § *Crypto/Trust Architecture* (see the operator decisions above), so it can go in the later cleanup.
  - `scripts/src/boot.cyr` itself: `--status` names `cc5` and `agnosys`, and the `-kernel` path cannot load agnos ≥ 1.30.0. Code, not docs, so unchanged.
- **Operator calls:**
  - ✅ *decided 2026-09-28:* `iron-nuc-zen-log.md` is canonical for NUC work (it had been since 2026-08-11 in practice; `state.md` said `iron-log.md`)
  - public docs (the installation pages, `binaries.md`, the third-party page) link into `docs/development/`, which is marked internal-only for the 0.1.0 merge; they break for public readers if the untrack goes ahead
  - licence notice vs manifest: about 30 repos, this one included, pair a `GPL-3.0-only` manifest with an "or any later version" LICENSE notice
  - whether `bootstrap/bootstrap.sh` belongs in the "rebuild the toolchain" advice: it builds `cybs` and `asm` only (cyrius's own README documents it the same way)
  - ✅ *decided 2026-09-28:* the closed beta is undated — it keeps slipping because AGNOS first has to become usable for the operator's own daily work
  - the postponed Foundation/DCO track
  - the unlinked `planning/README.md.pre-categorization`
  - ✅ *decided 2026-09-28:* remove the root burn captures that are not unique, and review the rest later
  - ✅ *decided 2026-09-28:* write the nine missing per-lib stubs

### Changed — docs/security/ rewritten for the Cyrius era (2026-08-05)

Five documents dated **2026-03-07 / 03-16** described a system AGNOS is not. They documented a **Rust supply chain** — `cargo audit`, `cargo-deny`, `Cargo.toml` pinning, the RustSec advisory DB, crates.io ecosystem rules — and a **Linux confinement model** of Landlock, seccomp-BPF, namespaces and cgroups. Neither exists here: the monolith was dismantled 2026-04-01 and there is no `Cargo.toml` anywhere in the repo, and per [`docs/development/roadmap.md`](docs/development/roadmap.md) confinement "when it lands, is **capability-scoped and native** — never Landlock, seccomp or `unshare` ABI emulation." **That is not ordinary staleness. A security document describing a control that does not exist tells an operator they are protected when they are not** — it is worse than no document, because it converts a gap into false confidence. The rewrite's governing rule is therefore **under-claim**: every ✅ was read in live source at a cited `path:line`, and a control that is absent is marked ⛔ / 📋 / 🐧 rather than quietly dropped. Ground truth re-read live: agnos **1.56.40** (OPEN, **not burned**) / cyrius **6.5.7** / gnoboot **0.6.1**. ⛔ **The security posture did not improve — the documents got honest.** The posture is what it always was.

**Controls deleted because they do not exist.** Each had been presented as shipped: Landlock/seccomp/namespace sandboxing with a Rust code sample (kavach's backends are `#ifdef CYRIUS_TARGET_AGNOS`-gated to a structured "not supported" — `kavach/src/security.cyr:157-167`, `confine.cyr:116-118,340-350`); a six-row per-agent capability table (`file:read`, `network:outbound`, …) whose strings exist in **no repo**; a human-approval gate and an emergency kill switch (no `request_permission` / `emergency_kill_switch` anywhere in the ecosystem); **mutual TLS** with a local CA, per-agent client certificates and zero-downtime rotation (no mTLS implementation, no CA, no issuance — daimon, hoosh and bote all speak plain HTTP); **ML-KEM/Kyber post-quantum key exchange** and SPHINCS+ (only ML-DSA-65 *signing* is real, and every signature in the supply chain today is still Ed25519); aegis as a running daemon doing real-time behavioural monitoring and kernel-LSM coordination (`aegis/src/main.cyr` prints `"aegis ready"` and returns — **no repo declares `[deps.aegis]`**); phylax's `.phylax-db` signature database and fanotify real-time mode; and **~55 CIS controls ticked ✅** against subsystems AGNOS does not have.

What each file now says:

- **`security-guide.md`** — rebuilt as a source-cited architecture record with a status legend (✅ verified / 🐧 Linux-target-only / 📋 intended / ⛔ absent). Its one-sentence honest model: *AGNOS runs one owner's trusted software on one machine; its security value is a radically small sovereign attack surface that structurally lacks whole classes of Linux vulnerability — **not** the enforcement of boundaries between processes, users, or code of differing trust.* The genuinely strong controls are stated as such — per-process CR3, ring-3 separation, SMEP/SMAP, IOPL 0, `is_user_range()` on **48 call sites**, SFMASK entry sanitization — alongside what they are not: **KPTI is collapsed** since 1.40.3 (the per-process "user" CR3 *is* the kernel CR3; no Meltdown mitigation, no retpoline), **kernel `.text` is RWX** and kernel stacks have **no guard pages**, and there is **no copy-in** — SMAP is open for the whole duration of every syscall, not per-copy. The attack-vector table's mitigation column was the sharpest fix: it had listed "sandboxing, seccomp, namespaces" and "no root for agents", and now says what actually stands in the way, which for agent escape is **⛔ nothing**.
- **`vulnerability-management.md`** — written against the *real* chain (`cyrius.cyml` + `cyrius deps` → zugot recipes → nous → takumi → ark) instead of a Rust one, and honest that there is **⛔ no advisory database or CVE feed of any kind** for first-party code. Names three integrity gaps it found: TOFU commit-pinning covers **tagged deps only** — the whole check sits behind `if (dep_tag != 0)`, and no-tag deps *"intentionally float (track a branch HEAD)"* (`cyrius/cbt/deps.cyr:1393-1394`); recipe hash-pinning is **519 of 564**, not universal; and this repo's own CI `curl -sLO`s the cyrius toolchain and **executes it with no checksum and no signature check** (`ci.yml:29-30`) while cyrius publishes a signed `SHA256SUMS` that nothing here consumes. Also corrected a *stale blocker*: `cyrius sign-efi` ships today (`cyrius/cbt/cyrius.cyr:315-329`), so the Secure Boot gap is the missing enrolment flow and the absent verification step inside gnoboot — not, as written, a compiler that cannot sign PE-COFF.
- **`security-checklist.md`** — every `- [ ]` is now checkable on AGNOS with a command that runs or a file that opens; everything else moved into two no-tickbox sections (⛔ *Not Applicable by Design* and the gaps). The Rust-toolchain row is explicit: `cargo audit` / `cargo-deny` / `Cargo.toml` pinning / RustSec / crates.io ⛔ **the toolchain is not Rust**.
- **`penetration-testing.md`** — rescoped from Rust-era targets (sandbox escape, `sudo -l`, SUID hunting, `/proc/self/ns`, mTLS, a Wayland compositor, loadable kernel modules — **none of which exist**) onto the surface that is actually reachable, including the userland binaries parsing untrusted bytes off a public socket: **agora** (telnet, `INADDR_ANY`, sigil challenge/response) and **cyrius-yeomans-descent** (telnet MUD, `INADDR_ANY`, ⛔ no cryptographic auth at all).
- **`cis-benchmarks.md`** — reframed as *a mapping, not an attestation*. Its finding is that most of the benchmark is **categorically inapplicable**, not merely unmet: CIS presupposes uid/gid separation, `/etc/passwd`, PAM, systemd, `/etc/fstab`, sysctl, auditd, rsyslog and nftables. The ~55 invented ✅ rows were **removed rather than updated**, host-bootstrap-only rows are marked 🐧, and the fictional `sudo agnos-cis-audit` command set is gone (no such binary; AGNOS has no `sudo`).

**Gaps the set now names openly** rather than leaving to inference: daimon `serve` binds **`0.0.0.0`:8090 with no auth** (`daimon/src/server.cyr:183` — its `config_listen_addr` default of `127.0.0.1` is never called); hoosh auth **fails open** when no tokens are configured, which is the default (`hoosh/src/lib/auth.cyr:6`); `shm_write`#72 / `shm_read`#73 are cross-owner **permitted**, warn-counted only; the 8-slot TCP conn table has **no owner field**; `sys_mmap` has **no per-process page budget**; the `blk_write` arm is **anti-accident, not anti-adversary** (the magic constant is published in source and never disarmed); gnoboot verifies **nothing but ELF magic**, and anyone who can write the ESP owns the machine; t-ron's injection detector is wired into nothing (neither bote nor daimon declares `[deps.tron]`); and `ark`'s `require_signed` **defaults to 0** with **no CLI flag and no config-file key** — the one path that forces it on is a marketplace install (`ark/src/marketplace.cyr:57-58`).

**Verifier catches, fixed before they shipped.** The adversarial pass found the rewrite committing the same class of error it was correcting. Two were material: `vulnerability-management.md` marked recipe hash-pinning ✅ on a count of **548 files containing the string** `sha256` when only **519 of 564** carry a populated 64-hex digest (25 of the 29 empties declare a live remote source) — restated ⚠️, with the consequence traced through both gates so it reads *un-pinned and unbuildable*, **not** *installs an unverified artifact*; and `security-checklist.md` claimed **segment W^X** as shipped when the non-`PF_X` arm **never fires** — cyrius/cyrld emits one RWE `PT_LOAD` per binary, so every real AGNOS binary's data and BSS share an **executable** 2 MB page with its code (`agnos/kernel/core/elf.cyr:314-317`). Also caught: an **over-correction that deleted a real control** (the guide asserted ark's trust gate "does not run on a default install" — marketplace installs force it on, fail-closed); a **fabricated verbatim quote** welding two different kavach comments together; five **tickable-but-uncheckable** instructions (`require_signed` has no operator lever; the `libro` binary is a 466-assert test harness, not a chain-head readout; `hardening-smoke.sh` needs a build flag it does not set; `phylax rules` needs its `list` subverb; `shm_xown_warns` has no ring-3 path); and **`cyrius vet` listed as a passing CI gate when it exits 1 here** (`cyaudit` resolves `include "lib/…"` CWD-relative and `scripts/lib/` is empty ⇒ `10 deps, 0 untrusted, 10 missing`).

**`SECURITY.md` touched at its two pointers into this tree and nowhere else** — it had been swept hours earlier the same day. The *Security Architecture* disclaimer calling the guide a Rust/Landlock **fossil** is retired, verified dead before softening: the five docs carry **zero Rust code fences** (only `cyrius`, `sh`, `json`), and every Landlock/seccomp/namespace mention is now 🐧 Linux-target-only or explicitly ruled out. The replacement deliberately does **not** re-assert that `SECURITY.md` wins a disagreement — it says the guide carries the `path:line` citation and is the thing to verify against. The CIS compliance row's *"scoped to the Linux host-bootstrap kernels … predates the Cyrius transition"* was corrected for the same reason.

⛔ **Flagged, not fixed — a call for the owner.** `SECURITY.md:32` still lists *"KASLR — the PIE kernel image is slid to an RDRAND-chosen 2 MB-aligned base each boot"* as a live kernel-level control. **The shipped kernel is not PIE**: `readelf -h agnos/build/agnos` reads `Type: EXEC`, gnoboot slides only `e_type == 3` (`gnoboot/src/main.cyr:441`), and `CYRIUS_PIE` appears nowhere in agnos outside `scripts/smoke/kaslr-smoke.sh` — no `build.sh` default, no CI job, no ISO step — while the smoke hard-errors *"build/agnos is ET_EXEC (non-PIE)"*. `security-guide.md` §5 records this correctly, so the two now disagree and the guide is right. Left unedited because this pass was fenced to the doc-pointers, but it is a **fifth false control** in the file the morning sweep cleared of four.

### Changed — genesis doc-set currency sweep, 1.53.5 → 1.56.40 (2026-08-05)

The genesis docs were anchored at agnos **1.53.5** / Cyrius **6.4.16** / gnoboot **0.6.0** and dated **2026-07-07** — an anchor that predated three whole kernel arcs. Swept current through agnos **1.56.40** / Cyrius **6.5.7** / gnoboot **0.6.1** / aethersafha **0.12.1** (all read from live `VERSION` files). Volatile figures were **deleted in favour of ledger pointers**, not re-pinned to numbers that immediately re-drift.

**What the anchor had missed:** **1.54.x GPU compute** — the AMD Cezanne iGPU brought up from nothing (PSP firmware, GFXHUB, a mapped compute queue, hand-assembled gfx90c shaders) with no amdgpu and no ROCm, f64 matmul on the shader cores bit-identical to the CPU reference including rounding. **1.55.x display/scanout** — a sovereign ATOM BIOS interpreter proven bit-correct against the vendor oracle on iron, the first hardware 2D via CP-DMA, and AGNOS powering itself off via ACPI S5 (iron-validated 2026-07-19). **1.56.x the shader arc** — a GPU triangle rasteriser (167 hand-authored gfx90c instructions, 20/20 cases byte-identical to the CPU reference) → barycentric RGBA interpolation → perspective-correct texturing → depth test → a kernel-side DCN modeset; **1.56.36 / 37 / 38 RELEASED and BURNED PASS** (native 2560x1440, scaler in DSCL bypass, hardware-panned boot console). ⭐ **And the headline: on 2026-08-03 the aethersafha desktop composited TWO REAL CLIENT WINDOWS on archaemenid** at `cpus online: 4` — `present_probe` + crab's dual-pane file manager, 278 frames, keys delivered, clean Esc quit. The blocker had been `EFER.NXE` never enabled on the APs. Separately, **TCP-on-loopback was retired as the *wrong primitive*** for local display IPC (operator ruling 2026-08-03); the replacement is a kernel `chan_*` band with no codename, sitting beside `pipe_*` / `shm_*` / `sock_*`. **agnos 1.56.40 is that band — OPEN and NOT burned.**

Touchpoints:

- **`docs/development/state.md`** — re-anchored to the 1.56.40 head, 80-line cap held. ⛔ A `check.sh` **23/23** / `sweep.sh` **15/15** line was attributed to 1.56.39; those numbers are a five-day-old result from **1.56.34** (HDMI-audio CRC null-case calibration), and both denominators are already dead — 1.56.40 wired `chan-semantics-check.sh` into `check.sh` and `syscall-harden-smoke.sh` into `sweep.sh`. Replaced with `exec-redirect-smoke` **4/4**, the only suite result the 1.56.39 entry actually records. The "⛔ all QEMU, never burned" scoping stayed.
- **`README.md`** — GPU-compute and 3D-raster/native-scanout capability rows added. The **iron-validated** label is scoped to **1.56.0–1.56.38**, never bare "1.56.x": that range would sweep in the released-but-never-burned 1.56.39 and the open 1.56.40.
- **`docs/AGNOS.md`** — Networking row corrected: the 1.45.x arc shipped the **kernel prerequisites** for TLS (`getrandom`#45 / `time_unix`#46 / `sock_*`#47-#50) — **TLS itself is userland (`tls_native`), not a kernel subsystem**. Status row rewritten from a finished-fact assertion back to the plan: the founder solo-dogfood month + the server-stage weak-point sweep are windowed **~July / early-Aug 2026** and the window is still open, and the sweep's harness is **TBD and explicitly not Docker** — the QEMU-in-a-Docker-container design was retired 2026-07-07 as the dead VM-in-container pattern. The comparison table's "sub-MB self-hosting compiler" claim deleted (`cycc` is past 1 MB) → cyrius `state.md` pointer, matching the three other size hardcodes this file lost in the same pass.
- **`docs/architecture.md`** — `#96` (`fork`) and `#97` (`chan_op`) recorded as operator-assigned 2026-08-05. `#96` stays reserved; `#97` **was minted in the OPEN, unburned 1.56.40 cut** (boot-reserved 2 MB region + a single `CH_CAPS` op; `CH_HANDOFF` / `CH_DIAL` reserved and reading 0). Documented as **in-flight, not shipped**: its kill criterion is *half* met (the selftest proves the kernel-CR3 half of region reachability, not the spawned-client half), and `check.sh` is red on it by design until the Cyrius stdlib lands `SYS_CHAN_OP = 97`. Syscall-count prose scoped to the released **0-95** range rather than chased to a figure the open cut re-drifts.
- **`docs/timeline.md`** + **`docs/history.md`** — new rows **appended** for the 1.54.x / 1.55.x / 1.56.x arcs, the 2026-08-03 desktop burn, the 1.56.36-38 native-scanout burn and the 1.56.40 open head; existing rows preserved name-at-the-time. Three claims tightened to what was measured: the modeset instrument (`Timer ticks before sched` **28** at 800x600 → **149** native with software scroll → **11** native + pan) shows native-*without*-pan is the regression, and says nothing about pan-alone — `mdo_pan` refuses unless the pipe is already native, so that arm is structurally unbuildable; the Cyrius version-chain span re-derived from the file's own anchors (**v1.0 on 2026-04-04 → 2026-08-05 = 123 days**) once the endpoint moved to 6.5.x; and "Days later" → "The next day" for the `#86`-`#89` GPU compositor seam (1.55.30 → 1.55.32 are one day apart).
- **`docs/philosophy.md`** — the ATOM interpreter and DCN 2.1 scanout are now two separately iron-validated coordinates, not one causal claim. ATOM's oracle-agreement run was a **DRY build — no MMIO, no amdgpu**; the code that actually produces scanout (`mdo_native`) is direct HUBP/OTG/DSCL register programming with no ATOM in the path, and ATOM `#12 SetPixelClock` is under a standing operator ruling not to fire at the live pipe. The desktop line reads "on archaemenid's panel" — the 2026-08-03 burn rendered at 800x600 at scale 2 into the 2560x1440 panel and **predates** native scanout.
- **`CLAUDE.md`** — agora row: the runtime-selectable `AGORA_SERVE={fork,poll}` serve model recorded (fork-per-connection on Linux, single-process poll multiplex on agnos, which has no fork), with the iron claim split from the host claim — iron-validation is scoped to the **base BBS cut** (telnet login round-trip + 8-user concurrent fanout); **the door tree and the agnos poll path are mirshi/host-verified, NOT iron**.

**Carry-forward closed in a second pass, same day.** The items the sweep's verifiers flagged but left were worked through, and two of them turned out to be more than staleness:

- **The security anchor was false as written.** Five docs claimed a syscall surface with "no socket/splice/AF_ALG layer". agnos **does** ship a socket band — `sock_connect`#47 / `sock_send`#48 / `sock_recv`#49 / `sock_close`#50 / `sock_listen`#56 / `sock_accept`#57. The *argument* survives intact (AF_ALG and splice have no implementation, and there is no BSD socket family), but the phrasing asserted something untrue in the repo's most-cited security line. Re-stated everywhere as **no generic BSD socket family, no `socket()` over arbitrary domains, no splice, no AF_ALG** — the wording `docs/architecture.md` already used correctly.
- **`SECURITY.md` was describing controls that do not exist.** Four claims removed or scoped: **KASLR's allocator half is dead** — `pmm_next_free` is RDRAND-seeded (`pmm.cyr:535`) but no allocator consumes it; the bottom-up first-fit that did was removed at 1.41.12 because it scattered a page into a random 2 MB region and *was* the flaky agnsh ring-3 `#PF` (the image-base slide is still live, the heap randomization is not). **Nothing verifies a signature at exec** — `elf.cyr` checks ELF magic and nothing else; verification happens at *install* (ark: SHA-256 root hash + Ed25519). **"Nothing else listens" is false** — bote defaults to 127.0.0.1:8390-8393 and agora serves telnet on 2323. **`shakti` is pre-1.0 (0.7.0)** with no kernel seam behind it — `syscall.cyr` records the aegis/shakti capability check as landing "when agnos grows per-proc caps". The Least Privilege bullets now carry 📋/⚠️ markers naming exactly where enforcement is absent, including that `getuid` returns 0 for every process. A fabricated replacement ("capability grants checked by daimon at load" — daimon has no capability code at all) was caught by the verifier before it shipped. Also retired: the **Landlock / seccomp-bpf / namespaces** kernel-level bullet, a Rust-era fossil naming the exact mechanisms `roadmap.md` records as a *permanent prohibited boundary*.
- Also closed: the `EFER.NXE` cite corrected **514 → 542** in `state.md` and `timeline.md` (514 is inside the 16-bit trampoline byte emitter; the dated burn log keeps its as-written value); **seema** added to the Pending Cyrius Ports table; the README census and the 1.42.x iron-flip walked back to what the receipts support; the desktop `2/2` green in `state.md` caveated against the `AE_CLIENTS_MODE=desktop` flake that agnos `[1.56.40]` records, scoped in time rather than as a standing "never"; and **`anuenue` 1.2.0 graduated** to [`binaries.md`](docs/applications/binaries.md) (22 → **23**), closing a half-done graduation the registry pass had correctly flagged but declined to write itself.

**Still open, deliberately** (each a new claim rather than a correction): `docs/philosophy.md`'s compiler-platform list omits the Intel-Mac x86_64 Mach-O revival; `architecture.md:313` still says takumi uses "TOML recipes" where zugot holds 564 `.cyml` and zero `.toml`; and `shared-crates.md` carries `sadish` / `rekha` under *Planned (not yet scaffolded)* when both are real repos on disk. Of the 33 pre-1.0 registry rows, **19 were verifiable against a local `VERSION`** and none has crossed v1.0 — the other 14 have no local clone, so the honest claim is *no locally-verifiable row has graduated*, not *none has*.

### Milestone — Type-3 fidelity gate closed + the ML-substrate freeze (2026-07-04)

Two cuts landed the same day, closing the review's live items:

- **anukūlana 0.3.0 — M2 COMPLETE.** The imported GPT-2 forward now **matches HF exactly**: `gpt2-oracle` gates against a **committed HF-logits fixture** (torch ran once in a disposable venv, its logits committed as test data — Python/torch is never a build/run/test dependency). Result on the real 124M checkpoint: argmax identical at all 48 positions (3 seqs × 16), last-row maxrel 1.05e-6 (fp32-rounding scale — HF computes fp32, the sovereign path computes f64 over the same widened weights), gate frozen at 1e-5. Suite 49/49; `make fidelity`. Next: M3 LoRA.
- **rosnet 1.0.0 — the substrate freeze.** No behavior change: froze the surface **six shipping consumers** (attn11/tarka/tentib/prajna/rupantara/anukūlana) exercised unchanged since 0.1.1 — CPU bundle **and** GPU profile (mabda 4.x churn is provider-level; 4.0 added basic NVIDIA). All six v1.0 criteria closed at the cut: `docs/api.md` freeze + `docs/benchmarks.md` capture (Ryzen 7 5800H) + audit PASS (the no-bounds-checks caller-guarantees contract audited as the deliberate substrate design). Graduated pre-1.0 → [`libs/README.md`](docs/applications/libs/README.md) Science & Knowledge (86→**87** v1.0+ libs).
- Cross-cutting decisions recorded: **ifran decomposition RESOLVED** (decompose at the port — existing homes take their pieces; the control-plane core ports as one repo, internals second-consumer-gated; `software-port-path.md` §3) and the **runs-on-agnos gate** (the agnos kernel FP/SIMD arc, 1.53.x) cross-linked into all five ML axis docs + state.md.

### Changed — ML/AI-arc planning-doc currency sweep (2026-07-04)

Review of the twelve ML/AI planning docs against live repo state (VERSION files, CHANGELOGs, source trees) found the plans lagging their own shipped results; five docs + state.md re-anchored:

- **`planning/tarka-preference-rlhf-extensions.md`** — status "Planning — NOT authorized" → **SHIPPED** with a *Since This Was Written* footer: tarka **1.1.0** landed DPO + the KL-to-reference penalty and **1.1.1** landed IPO + KTO (past the doc's own "DPO only" scope wall), all FD-gated. Doc retained as the historical spec.
- **`planning/ml-product-mining.md`** — harvest table's tarka DPO/KL rows ticked SHIPPED; the QLoRA new-lib bullet repointed at `type3-weight-import.md` + the shipped M1 chain. (Bandits/pass@k verified still absent from `tarka/src` — rows left open.)
- **`planning/generative-paradigms.md`** — paradigm table re-anchored: attn11 1.7.2→**1.12.0 (parked M20, forward extracted → rupantara)**; **Type-3 "planned" → OPENED, M1 shipped 2026-07-02** (tula 1.0.0 / rupantara 0.4.0 / anukūlana 0.2.0) with a promotion banner on the Type-3 section; the sequencing bullet now records that Type-3 moved first (the original Type-2-first suggestion was overtaken).
- **`planning/multimodal-substrate.md`** — the "two real lifts" (conv + sovereign FFT) reduced to **one**: sovereign FFTs have since landed (**hisab** FFT/DST/DCT/2D-FFT as a registered lib; shravan `fft.cyr`; naad `dsp_spectral.cyr`), and the attn11→libs transformer-blocks extraction completed as **rupantara** 0.4.0. **conv2d/conv1d fwd+bwd is now the single new learned primitive gating both sight and hearing** (and it's shared with Type-4 diffusion). Substrate table + sequencing + in-ecosystem refs updated; STFT framing + mel filterbank glue is what remains of the audio frontend.
- **`planning/software-port-path.md`** — partial refresh: **svara** (3.0.0) + **nidhi** (2.0.0) ported 2026-07-03, moved Tier D → §1; counts 88→**90** Cyrius done / ~74→**~72** port targets.
- **`docs/development/state.md`** — ML-arc sibling line: tarka 1.0.0 → **1.1.1** (the 1.1.x preference set *was* the change); tentib gate annotated as named-next in the cyrius v6.4.x opening sequence.

### Milestone — DOOM renders on AGNOS (2026-06-08)

The first real userland application runs on the AGNOS kernel: **cyrius-doom 0.28.2 `--agnos` boots to the DOOM title screen** at agnos **1.43.6**. The 584 KB ELF exec's from disk in ring 3, reads the 4.2 MB DOOM1.WAD off the ext2 root, parses it, and blits a 240-colour frame via the kernel's `fbinfo`#38/`blit`#39 syscalls. *"agnsh launches DOOM."*

Kernel-side enablers (detail in `agnos/CHANGELOG.md` `[1.43.6]` + `agnos/docs/development/planning/doom-on-agnos-render-blockers.md`): the 1.43.x graphics path (`fbinfo`/`blit` framebuffer, `uptime_ms`/`sleep_ms` ring-3 timing) plus two 1.43.6 fixes — PMM 2 MB pool 16 MB → 128 MB and `proc_create` mapping `PD[8..63]` 16–128 MB identity-supervisor (the WAD-alloc ring-0 #PF→#DF fix). Validated by `agnos/scripts/doom-smoke.sh` (PASS); QEMU sweep 7/7; cyrius pin held 6.0.56; production kernel (no DOOM_SELFTEST).

**Known bug (workaround-only):** the first `mmap` from a freshly-exec'd ring-3 process corrupts the ring-3 return state (fault at RIP=0); cyrius-doom carries a one-line warm-up-mmap workaround. agnsh unaffected.

**Provisioning:** `scripts/install-media.sh` now stages `/bin/doom` + `/DOOM1.WAD` onto agnos-fs via `--update-fs` (and full provision; `stage_doom`). The DOOM milestone is **NOT yet iron-burned on archaemenid** — the 128 MB PMM + `PD[8..63]` map meet the box's real UEFI memory map for the first time (primary risk: a reserved-region collision in 16–128 MB; PMM hardcodes `pmm_total`, reads no E820/UEFI map — the old 16 MB pool proved 4–16 MB clean).

### Changed — 0.1.0 clean+prep: doc currency + ecosystem release-readiness (2026-06-07)

Genesis docs swept current through agnos **1.43.2** (detail in `docs/doc-health.md`). Kept brief here on purpose — the 0.1.0 cycle is prep, and the point is an accurate **release-readiness** picture across the repos:

- **Iron-validated / shippable now:** agnos kernel **base maturity** — FS-crash-safe (extent → jbd2 → VFS) + exec-from-disk, iron-validated 2026-05-31; **1.41.x shell-separation iron-complete** (iron-validated 2026-06-06 — `agnsh` types/echoes/dispatches on archaemenid); cyrius pin **6.0.56** (toolchain latest 6.0.88); **94 crates at v1.0+** (registry reconciled); **agora 1.0.0** (telnet BBS, iron-validated on archaemenid); **gnoboot 0.5.0** (sovereign UEFI boot).
- **Landed since (QEMU-validated, rides the next burn):** agnos **1.42.x** perf+hardening + the **1.43.x** graphics/userland arc (execwait #37 → userland `run`; FB-console ANSI/SGR color; `fbinfo`#38/`blit`#39 framebuffer; `uptime_ms`#40/`sleep_ms`#41 timing) — culminating in **DOOM rendering on AGNOS (agnos 1.43.6 / cyrius-doom 0.28.2)**: the first real userland app, exec'd from disk in ring 3, blitting the 240-colour title screen (`doom-smoke.sh` PASS). First AGNOS-tic userland tools on `/bin` (`bnrmr`/`cmdrs`/`klug`/`anuenue`). agnoshi **1.4.6** (`verb_abspath` + envp `$HOME` walk). **NOT yet iron-burned** — the 128 MB PMM pool meets archaemenid's real UEFI map for the first time.
- **0.1.0 close still gates on:** the combined kernel **iron burn** + **ISO** assembly (`iso-stage4-plan.md`) + Docker images — the `monolith-extraction` → `main` merge waits on these, not on the doc work.

Docs touched: README / AGNOS / architecture / history / timeline / roadmap / SECURITY / state.md (anchor) + the crate registries (`shared-crates.md` / `libs/README.md`) + `port-ledger-volume-3.md` (7/10 Volume 1 ports now carry 6.0.x receipts).

### Changed — cross-cutting documentation sweep (2026-05-26)

Genesis-repo docs brought current after the agnos 1.33.x ext2/4-WRITE + 1.34.x FAT-family arcs landed (companion to the agnos-repo doc sweep at agnos `[1.35.0]`).

- **`README.md`** — kernel badge 1.32.7 → **1.34.6**; lead capability line rewritten (boots to typeable shell; storage / networking / read+write filesystems landed + iron-validation status); kernel subsystem count 35+ → **40+**.
- **`docs/development/roadmap.md`** — **restructured to forward-facing** (per user directive): removed the stale top-matter quote-block, the completed "Status" section (Cyrius milestone table + ports dependency chain + monolith-complete + KPIs), and the completed 1.30.x-keyboard / 1.31.x-storage / 1.32.x-networking cycle-tracking (history now lives in CHANGELOG + state.md). Retained the maturity arc (demo→base transition reflected), strategic vision, beta path, active 1.35.x, forward governance phases 13B–24, and the ecosystem inventory (Version column dropped from the Named Subsystems table — defers to state.md/shared-crates.md). 742 → 544 lines.
- **`docs/doc-health.md`** — ledger refreshed for the 2026-05-26 sweep. `state.md`, `architecture.md`, `philosophy.md`, `thesis.md`, and `installation/*` were already pointer-based/current from the 2026-05-25 pass; articles + prior-art docs left as dated artifacts.

### Added — `scripts/install-usb.sh` 2-partition + agnos-fs seed upgrade (2026-05-22)

Provision-mode upgrade from single-partition (256 MiB ESP + rest unallocated) to **two-partition layout**: ESP + 25 GiB ext4 `agnos-fs` partition pre-seeded for the upcoming **1.33.x ext4 WRITE** bring-up arc.

- **New partition** — GPT name + fs label `agnos-fs`, formatted via default `mkfs.ext4 -F -L agnos-fs $PART2` → 64BIT-enabled per the iron-validated profile.
- **Pre-seeded content** — `/hello.txt` (primary), `/welcome.txt` (secondary hello at root), `/agnos/notes.txt` (file inside subfolder, for `cd` + `cat` + `ls` validation). All three timestamped at provision time via `$(date -u +%Y-%m-%d)`.
- **`--update` mode unchanged** — still ESP-only (gnoboot + kernel + initramfs refresh). The data partition + seed are **deliberately untouched** on `--update` so writes that 1.33.x lands on `agnos-fs` survive every subsequent kernel-iteration cycle. Per [[feedback_prefer_mount_modify_over_reflash]] — for AGNOS-side seed changes, mount the partition from Linux and edit in place; reserve `--update` reflash for kernel/gnoboot binary changes.
- **Mount-priority note** — per `agnos/kernel/core/ext2.cyr:198-205` the probe order is **NVMe → AHCI → USB-MS → VirtIO → RAMDISK, first match wins**. On archaemenid the internal NVMe `agnos-fs` keeps winning, so the USB `agnos-fs` sits *dormant* (kernel mounts NVMe, USB seed invisible to `ls`/`cat`). That's the desired posture — keeps the sacred NVMe partition out of the path for 1.33.x WRITE bring-up while the **sacrificial USB partition** stays ready to swap into the probe priority once writes start landing.
- **Step count** — provision mode goes `[1/6]…[6/6]` → `[1/8]…[8/8]`; added `mkfs.ext4` to tool preflight.
- **Strategic role** — this is the **base-stage** persistence surface getting prepped ahead of 1.33.x landing. Per the maturity arc (roadmap.md § Maturity Arc / [[project_agnos_maturity_arc]]), the demo→base transition is what triggers archaemenid's dual-boot migration; `install-usb.sh` is the **base-stage** installer, with `agnova` (native AGNOS-side installer) taking over at **server-stage**.

## [0.1.0] — TBD (clean + prep cycle on `monolith-extraction` branch, on the way to merge into `main`)

### Versioning — scheme transition

- **VERSION file: `2026.5.13` → `0.1.0`** — switched from CalVer (`YYYY.M.D`) to SemVer (`MAJOR.MINOR.PATCH`). Reason: with the kernel + tooling in continuous-update mode (multiple cuts per day during active arcs like the 1.31.x storage cycle), CalVer's date stamp would need patch suffixes constantly and stops being useful as a work-tracking anchor. SemVer cycles absorb arbitrary work between cuts without re-stamping. CHANGELOG header already declared SemVer adherence — the file bump reconciles VERSION with the declared convention. **CalVer may return later** once cadence normalizes around named ship milestones (ISO cut, closed beta, public beta, GA). Per the no-unprompted-version-bumps policy: bump on cycle OPEN (this IS the OPEN of 0.1.0), user drives the close + tag. The 0.1.0 cycle will close when kernel items + ISO prep are ready for merge into `main`.
- **`CLAUDE.md` Project Identity** — versioning line updated to reflect SemVer + 0.1.0 active cycle + open-bump convention pointer.

### Changed — Documentation sweep (kernel-week catchup, 2026-05-21)

The 1.30.x → 1.31.x kernel-focused week left several root + tier-1 docs at older version cells. Tier 1 + Tier 2 + Tier 4 of the sweep landed in this session (Tier 3 articles deliberately skipped per user direction). Full ledger entry in `docs/doc-health.md` — eight touchpoints, summarized:

- **`README.md`** — kernel badge `1.30.7 → 1.31.4`; Cyrius badge `5.11.59 → 6.0.1`; "Path-C UEFI handoff" label retired from the Sovereign-boot-pipeline milestone (sovereign UEFI is the only UEFI path now — nothing left to disambiguate).
- **`docs/AGNOS.md`** — full version-cell sweep: kernel `1.30.5 (~365KB) → 1.31.4 (~510KB, open cycle)`, compiler `cc5 5.11.55 → cycc 6.0.1`, bootstrap chain shortened to `seed → cybs → cycc` (bridge step retired at cyrius v5.11.66), kernel subsystem table extended for NVMe / AHCI / USB-MS / GPT / VirtIO-modern / RAM-disk + iron debut Attempts 68 / 80 / 81 / 87, Technical Statistics dated 2026-05-21.
- **`docs/applications/gnoboot.md`** — `0.1.0 (2026-05-13) → 0.4.2`, Cyrius pin `5.11.53 → 6.0.1`, iron-validation note (MVP gate cleared on real hardware; storage iron debuts followed), Quiet-Boot scanout carry-forward parked at 0.4.2 closeout. "Path C plan" label relabeled "Sovereign UEFI plan" (file literal preserved).
- **`docs/architecture.md`** — Last Updated `2026-05-18 → 2026-05-21`; redundant Version stamp removed (CalVer→SemVer transition).
- **`docs/development/README.md`** — Last Updated `2026-05-09 → 2026-05-21`; index extended with two new sections — *Iron Boot Bring-up* (4 docs incl. iron-nuc-zen-log, MVP-era log, photos directory) and *Prior-Art Audits + Kernel Plans* (9 docs: the audit-first / port-from-multi-source pattern that landed NVMe, AHCI, USB-MS, RAM-disk + VirtIO-modern first-iron-try).
- **`docs/philosophy.md`** — bootstrap chain line updated `seed → cyrc → bridge → cc5` → `seed → cybs → cycc` per cyrius v5.11.66 bridge retirement + v6.0.0 binary rename.
- **`docs/development/planning/first-party-documentation.md`** — `completed-phases.md` pattern retired ecosystem-wide (relitigated `CHANGELOG.md` per-tag chronology; cyrius slowly phasing out too). Five live references stripped (Doc Layer Map row, optional-subtree listing, development-docs bullet, CLAUDE.md Current State pointer, quick-ref table); footer rationale appended. `docs/development/planning/example_claude.md` updated to match.
- **`docs/development/planning/usb-hid-keyboard-driver.md`** archived → `docs/archive/usb-hid-keyboard-driver-shipped.md` (`git mv` + archive notice prepended). All 5 phases shipped + MVP gate iron-validated; planning doc was fossil. `planning/README.md` Kernel-scope row repointed to archive + note about the prior-art-audit pattern superseding the explicit kernel-plan table.
- **`scripts/build.sh`** — Path-C labelling retired from comments + the visible `Boot:` echo (sovereign UEFI is just "the UEFI path" now). Boot banner now reads `Boot: gnoboot + OVMF (QEMU) or install-usb.sh (iron)` without the dangling `— Path-C` suffix.
- **`CLAUDE.md`** — five durable drifts: CalVer hardcoded `2026.4.25` → SemVer 0.1.0; subsystem count `35+` → `40+`; `cat file | cc5` rule → `cat file | cycc` (rename completed); `cc5 → cyc rename queued for v6.0` retired (rename happened at v6.0.0, names are `cycc` + `cybs`, both permanent); Current Cyrius release blurb refreshed (`v5.11.x active` → `v6.0.x active "what the language GAINS"`, v5.11.x retired at .69 / 2026-05-19); boot-pipeline size cell dropped (drift-prone — surrounding convention is pointer-to-state.md).
- **`docs/doc-health.md`** — refresh entry prepended summarizing all eight touchpoints with the cross-references above.

### Notes

- **Branch context**: this 0.1.0 cycle is opening on the `monolith-extraction` branch and is the prep cycle to get that branch to a clean state for merging into `main`. User drives the merge + git tag per CLAUDE.md.
- **Engineering work this cycle** lives in `[Unreleased]` above; gets folded into [0.1.0] as it lands (or rolls forward into [0.2.0] if scope expands). The existing 1.31.x storage / dual-iron-debut entries (which describe agnos-repo events from the genesis perspective) are accreting under the next section below.

### Changed — 1.31.x storage cycle + dual iron debut (Attempts 80 + 81)

- **`docs/development/iron-nuc-zen-log.md` — AHCI iron debut added.** AHCI/SATA iron debut on archaemenid: WD Blue SA510 2.5" 2 TB SATA SSD enumerated, IDENTIFY decoded (model `WD Blue SA510 2.5 2TB`, serial `24313QDxxxxx`, firmware `5304 00WD`, LBA48=3907029168 sectors), LBA-5 write-then-read round-trip PASSED on real silicon (first AGNOS-issued disk write to land on physical platter). PASS-WITH-CAVEAT: post-RW IDENTIFY in `ahci_register_block_dev` timed out (`PxCI stuck`), AHCI silently bailed → did NOT register as secondary block_dev. Boot continued cleanly through GPT (NVMe-primary, hdr-CRC-OK arr-CRC-OK, 2 partitions parsed) → VFS → `AGNOS shell v1.31.1`. Per-hypothesis ranking captured for the 1.31.2 IDENTIFY-fix bite; ATA-string trailing-space drag noted as cosmetic carry-forward; §4 `AHCI_RW_DEMO` mitigation deferred-then-acceptable framing recorded.
- **`docs/development/state.md` refreshed for 1.31.1 cut.** Header re-anchored to 2026-05-20 PM. AHCI iron debut footnote folded into the 1.31.x cycle block. Storage-target table updated: GPT parser + AHCI/SATA driver moved to ✅ DONE; new **AHCI iron carry-forward** sub-table (post-RW IDENTIFY hang / ATA-string trim / `AHCI_RW_DEMO` compile gate) captures the items rolling into 1.31.2. "Next storage targets after NVMe iron debut" heading retitled to "after NVMe + AHCI iron debuts"; hardware-catalog correction (sda is **2 TB**, not 1.8 TB) noted.
- **`docs/development/iron-nuc-zen-photos/attempt-81-ahci-iron-debut-wd-blue-sa510.jpg`** added (790 KB framebuffer photo). Captures the AHCI iron-debut boot log top-to-bottom: NVMe + AHCI side-by-side enumeration, IDENTIFY decode, LBA-5 round-trip PASS, post-RW IDENTIFY timeout line, GPT parsing the NVMe (arr-CRC-OK), VFS through to `agnos>` shell prompt at v1.31.1.
- **`docs/development/iron-nuc-zen-photos/README.md` catalog refreshed.** Post-MVP era table now includes both the NVMe iron debut (on Crucial P3) and the AHCI iron debut (on WD Blue SA510). Naming convention `attempt-NN-<short-handle>.jpg` continues unchanged.
- **`docs/development/prior-art/ahci-iron-burn-audit.md`** (added earlier in the session) — pre-burn audit covering Phase 1-4 risk surface, identifying the LBA-5 sentinel write in `ahci_rw_demo` as the only iron-write hazard, proposing the `AHCI_RW_DEMO` compile-gate mitigation. The audit's §7 partial-success-rubric matched the AHCI iron-debut outcome exactly.

### Changed — agnos 1.31.1 framing in state.md

- **agnos 1.31.1 cycle status: CUT 2026-05-20** (was "code-complete, pending rename + tag"). All planned engineering (GPT Phase 1-3 + AHCI/SATA Phase 1-4) plus both iron debuts (NVMe + AHCI) closed in a single session. Build trajectory captured (441,056 B → 475,096 B; total cycle delta +34,040 B / +7.7%). 1.31.2 opens with **USB Mass Storage** as primary scope + AHCI iron carry-forward as secondary.

### Notes

- Per `feedback_no_unprompted_version_bumps`: agnosticos VERSION (2026.5.13) NOT bumped — the storage cycle is an agnos kernel event, not an agnosticos scripts/docs cut. This `[Unreleased]` entry captures the genesis-repo ecosystem-context summary; per-cycle agnos receipts live in `/home/macro/Repos/agnos/CHANGELOG.md` § `[1.31.1]`.
- Per `feedback_bootloader_kernel_ownership`: Claude owns the agnos kernel and gnoboot bootloader end-to-end during iron-boot bring-up — agnos CHANGELOG edits + agnos kernel work are within scope. Git ops (merge / tag / push) remain user-driven per CLAUDE.md.

## [2026.5.13] - 2026-05-13

### Iron-boot Attempts 2 + 3 + repairs

- **`scripts/install-usb.sh` (commit `cdb67b2`, "fixing video")** — generated grub.cfg now preloads `all_video` / `efi_gop` / `efi_uga` and forces `gfxpayload=text` (global + per-menuentry). Resolves an early iron boot's `error: video/video.c:grub_video_set_mode:782: no suitable video mode found` on UEFI firmware that exposes only GOP/UGA (every modern board, the NUC AMD included). Multiboot1 negotiates a video mode at handoff that AGNOS doesn't need (kernel uses VGA text + serial, no framebuffer console); the insmod-then-skip pattern tells GRUB to bypass the mode switch. **Note:** `install-usb.sh --update` skips grub.cfg by design — verifying the fix requires a full re-provision (wipe + re-grub), not the iteration-refresh path.
- **`agnos` v1.29.0 → v1.29.1** (consumed via the v5.10.44 live-bedrock pin cluster — `docs/development/state.md` Pin-lag spectrum) — boot_shim CR4 step 5 now CPUID-gates SMEP (EBX bit 7) and SMAP (EBX bit 20). v1.29.0 ORed both unconditionally, which `#GP`→triple-faulted on silicon that doesn't advertise the feature. **Framing:** the current iron target (NUC AMD, Zen-class) *does* advertise both bits, so this patch is behaviorally equivalent to v1.29.0 on that host — it is **not** a confirmed causal fix for the early iron silent-reset. It is a real portability bug that future Intel hosts (queued post-AMD-proof) and older AMD silicon would have hit. QEMU-verified: clean boot to `=== done ===` on `-cpu max`; previously-triple-faulted `-cpu qemu64` now boots through the shim and reaches `AGNOS kernel v1.29.1` banner — direct regression proof. Full receipt in `agnos/CHANGELOG.md` § `[1.29.1]`. That silent-reset root cause remains open; serial-cable capture is the recommended next diagnostic.

### Changed — docs

- **`docs/development/iron-nuc-zen-log-mvp.md`** — the early iron boots logged (each with verbatim GRUB symptom, root cause, repair-step table); the next-boot placeholder updated to reflect v1.29.1 as the build under test, with an outcome-interpretation table for the no-serial-cable retry. Last-updated bumped to 2026-05-13.
- **`docs/development/state.md`** — Last refresh → 2026-05-13. Active table row 8 expanded to cover the first three iron boots → 3 repairs → next boot pending, summarizing all three failure classes and their fixes. Pin-lag spectrum: agnos bumped 1.29.0 → 1.29.1 in the live-bedrock cluster. CVE-2026-31431 immunity-anchor entry re-pinned to 1.29.1 (the syscall-table invariant is unchanged; doc-version-staleness avoidance only).

### Memory

- **`feedback_iron_boot_log_precision.md`** added — engineering-history logs (iron-boot, similar) use approximate timestamps; not scientific reconstruction. Don't pause work to ask the user for exact wall-clock times — pick a sensible approximate from available signals (commit timestamps, conversational context) and proceed. Established 2026-05-13 from explicit user feedback.

## [2026.5.11] - 2026-05-11

### Changed — v5.10.x cycle close + v5.11.x open (state.md refresh)

- **`docs/development/state.md` refreshed for cycle transition** — toolchain pin `5.10.24 → 5.11.0`; cycle banner re-cast from "v5.10.x REAL TYPE SYSTEM arc (active)" to "v5.11.x stdlib annotation arc + consumer-issue closeout (active)". v5.10.x demoted to retrospective: closed 2026-05-11 at .50, **50 patches in 5 days** (2026-05-06 → 2026-05-11), THREE completed arcs (typed-simd ABI 11 phases, REAL TYPE SYSTEM 5 phases, struct-byval ABI 3 phases) + compile-perf miniarc (.40 + .41, **2.7× total compile speedup**) + TLS contract pin (.42) + PE premise debunk (.49). cc5 size `783,408 B → 804,472 B`. api-surface 2,769 → 2,888 (+119 public fns across cycle).
- **v5.11.x slot list opened** — kavach P1 sandbox syscall wrappers ✅ landed at v5.11.0 (6 wrappers: `sys_fchmod`, `sys_setresuid/gid`, `sys_prctl`, `sys_seccomp`, `sys_execveat`; async-signal-safe; both x86_64 + aarch64 backends). Stdlib annotation arc Phase 1 (alloc/vec/fmt/freelist/fnptr/result/tagged/assert) queued for v5.11.1. P2 consumer wave (daimon aarch64 epoll_wait, bote net recv_timeout + getaddrinfo, bote arena fl_free, bote streaming) + infrastructure work (deps copy fix, regression port, TS test harness) queued through v5.11.x.
- **Typed-simd ABI substrate framing added to state.md** — the v5.10.x typed-simd ABI arc (11 phases, closeout v5.10.39) is now explicitly framed as "the substrate for Cyrius-native codec work long-term." `lib/simd.cyr` rewrite ships f64v2/f64v4 value-form + pointer-form sibling pairs with parser-side `&IDENT → _ptr` overload routing; ABI-aware register routing (XMM0/XMM1 SysV, V0/V1 aarch64, pair-quad return, PE-gated value-form via `CYRIUS_HAS_VAL_SIMD_PARAMS`). Tarang's current dav1d/openh264/libvpx C-FFI layer flagged as placeholder until codec-native arc opens (gated on v5.12.x bare-metal + future codec-native arc).
- **v5.12.x reservation re-anchored** — bare-metal AGNOS target + RISC-V rv64 backend remain at v5.12.x. Substrate prereq updated: now lists typed-simd ABI + REAL TYPE SYSTEM + struct-byval ABI from v5.10.x (was just type-system); v5.11.x stdlib annotation arc is the remaining prereq.
- **`CLAUDE.md` Cyrius release line refreshed** — was "v5.8.x active — optimization, math, language fixes cycle" (3 minors stale); now "v5.11.x active — stdlib annotation arc + consumer-issue closeout cycle" with v5.10.x three-arc retro callout.
- **Article slots added to state.md doc/article queue** — *v5.10.x: three arcs in five days* (retro candidate, draftable now; supersedes earlier "REAL TYPE SYSTEM in 24 patches" working title which under-represented the cycle); *Typed SIMD: the substrate for native codec ports* (companion piece, frames tarang ↔ dav1d/FFmpeg positioning as prereq-landed-but-codec-arc-is-future-work).
- **`docs/articles/_outlines.md`** — new outline #6 *Structuring Major Work During Release Cycles*. Thesis: REAL TYPE SYSTEM is the canonical "infrastructure-first unblocks downstream work" example (typed-simd ABI required type vocabulary to even describe f64v2/f64v4 at parse time). Companion themes: tailing-bug class (locname-staleness surfaced THREE times across v5.10.x) and port-driven deviation as feature-not-bug (sandhi 1.3.x drove TLS surface work; kavach 3.1.1 raw-syscall workaround drove v5.11.0 P1 wrappers; install.sh symlink discovery drove user-side workflow improvements).

### Notes

- Per-cycle Cyrius receipts live in the cyrius repo CHANGELOG (`/home/macro/Repos/cyrius/CHANGELOG.md`); this file consolidates the genesis-repo ecosystem-context summary.
- Pin-update sweep across consumer repos is **in progress** at refresh time — user is rolling kernel-adjacent repos before updating `scripts/cyrius.cyml` boot pin. Per-repo pin spectrum in state.md is stale-by-design until sweep completes.

## [2026.5.9] - 2026-05-09

### Changed — Doc audit sweep (3-day delta since 2026-05-06 audit)

- **`docs/development/doc-health.md` relocated to `docs/doc-health.md`** — the ledger sweeps the entire `docs/` tree plus root files, not just `docs/development/`. Location now reflects scope. Internal paths re-anchored; external refs updated in `README.md`, `CONTRIBUTING.md`, `docs/development/README.md`, ADR-008.
- **`docs/development/state.md` refreshed for v5.10.x mid-cycle** — toolchain pin `5.9.0 → 5.10.24`; cycle banner re-cast (was "v5.9.x — niyama-fold opener", now "v5.10.x REAL TYPE SYSTEM arc — active"). v5.9.x demoted to 1-paragraph closeout (44 patches, 2026-05-06 → 2026-05-08). v5.11.x reservation slot added (TS testing suite + bug sweep from agnosys-agent-surfaced items). v5.12.x reservation slot added (bare-metal + RISC-V rv64; slipped v5.8 → v5.10 → v5.11 → **v5.12**). cc5 size `741,048 B → 783,408 B`. Pin-lag spectrum fully re-sampled across ~46 local + remote tail: held-cluster 5 → 4 (agnosys exited at 5.10.19), deep-lag tail 7 → 6 (vyakarana exited at 5.10.5), **darshana** + **cyim-lsp** + **aegis** + **chakshu** added. **kiran shipped to 1.0.0** noted (pin field still missing).
- **`docs/development/planning/first-party-standards.md` full Cyrius-first rewrite** — 1109 lines (mid-transition, ~70% Rust still) → 972 lines (Cyrius-only). Rust-era standards already preserved at `docs/archive/first-party-standards-rust-era.md`. Replaced: Cargo.toml metadata → cyrius.cyml manifest section; Rust CI/release workflows → kybernet-pattern Cyrius CI (deps + fmt + lint + vet + build + test + bench, security pattern scan, docs job); criterion → `cyrius bench` + `bench-history.sh`; thiserror+anyhow+tracing → sakshi (canonical error/tracing/logging); cargo commands in P(-1) and Development Loop boxes → cyrius commands; Makefile cargo targets → cyrius targets. Removed: duplicated `.gitignore` block (Rust + Cyrius both present), `deny.toml` section, "Flat vs Workspace (Rust)" section.
- **`docs/development/planning/shared-crates.md`** — `trump_epstein` removed (entry + nyaya consumer-list ref); section header `82 entries → 83 entries` to match summary count; total `110 → 109` and non-library `10 → 9` after removal.
- **`docs/development/planning/README.md` rewrite** — pre-1.0 only; v1.0+ entries link to `docs/applications/libs/` (lib-doc precedent — version columns dropped to avoid drift); shared-crates.md cited for live state.
- **`docs/development/planning/roadmap.md`** — footer date `2026-04-01 → 2026-05-09` (matches header); stripped stale "77 crates (56 stable)" count.
- **`docs/development/planning/tanur.md`** — 39 occurrences of `Irfan/IrfanConnection/irfan.sock/irfan.local` → `Ifran/IfranConnection/ifran.sock/ifran.local` (canonical name from registry).
- **`README.md`** — Cyrius badge `5.9.0 → 5.10.24`; compiler size `~741KB → ~783KB`; stack-table version cells refreshed (Cyrius 5.10.24, kybernet 1.0.2, argonaut 1.5.0, sigil 3.1.0, daimon 1.1.4, nous 1.1.2); self-hosting blocker note updated to v5.12.x bare-metal target (slipped twice).
- **`docs/AGNOS.md`** — same version-cell sweep (cc5 `~783KB`, kybernet 1.0.2, argonaut 1.5.0, daimon 1.1.4, mabda 3.0.0-rc.2, phylax 1.1.0, shakti 0.3.0, hisab 2.2.2); compiler section reframed for v5.10.x REAL TYPE SYSTEM arc; recently-shipped list expanded with **aegis 0.8.2** (graduated from scaffold), **chakshu 0.2.0**, **darshana 0.2.0** (new TTY/terminal observability lane); history table appended with v5.9.x close + v5.10.x arc opener.

### Cyrius cycle progression (post-2026-05-06)

- **Cyrius v5.9.x close — 2026-05-08 at 5.9.43**. 44 patches over 3 days. Catchup + niyama-fold cycle. v5.9.0 shipped niyama fold-in (8th sibling distfile, 6,664 lines, 7 regex modules byte-identical from niyama 1.0.1). Remainder ran consumer-rollup + optimization-debt closeout. Pin-lag bands collapsed materially (agnosys, vyakarana, sandhi, agnostik, owl, cyim, vidya all rolled forward).
- **Cyrius v5.10.x open — 2026-05-08, REAL TYPE SYSTEM arc, active.** Cycle opened with v5.10.0 (per-phase compile-time profiling instrumentation as the optimization-arc opener) and pivoted at v5.10.5 into the type-vocabulary work that now defines the cycle: cstring / Result / Option / Tagged annotations on stdlib functions plus call-site type checking (Phase 2 closes 5.10.5's false-positive flood). **24 patches in 2 days** (5.10.0 → 5.10.24). cc5 at 783,408 B (+42 KB from instrumentation + type vocabulary + checking machinery). Self-host two-step byte-identical confirmed.
- **v5.11.x reservation** — type-system testing suite + bug sweeping (agnosys-agent-update sweep surfaced material debt list). Consolidation cycle.
- **v5.12.x reservation** — bare-metal AGNOS target + RISC-V rv64 backend. Reservation slipped v5.8 → v5.10 → v5.11 → v5.12.

### Notes

- Per-cycle Cyrius receipts live in the cyrius repo CHANGELOG; this file consolidates the genesis-repo doc cleanup + ecosystem-context summary.
- `doc-health.md` relocation chosen over rename because the ledger's scope was always the whole repo; the `development/` location was a misnomer.

## [2026.5.6] - 2026-05-06

### Changed — Beta scope rescoped to two-stage (closed + public)

- **Closed beta** target: **early June 2026** (~1 month). Gate: Phase 13A (OS Independence) complete + small private cohort of trusted testers (5–15 friends), no formal community-program enrollment, no marketing.
- **Public beta** target: Q4 2026 (preserved). Adds the third-party security audit + community testing program (formal enrollment) — items previously listed as mandatory beta gates that are now public-beta gates. Honest framing: "the OS rebuilds itself; broader testing comes next."
- **Gating dependency**: closed beta is gated on Cyrius v5.10.x landing the bare-metal target (queued; v5.9.0 cut today). Slips by week, not by month.
- Roadmap restructured (`docs/development/roadmap.md`): Beta — Q4 2026 → split into Closed Beta + Public Beta with explicit gate philosophies; Phase 13A target moved from "May 1, 2026 (Beltane)" → "early June 2026 (closed beta cut)".

### Added — Documentation health surface

- **New living doc**: `docs/development/doc-health.md` — ledger of doc currency across the 265-file corpus (fresh / stale / archive / open-question buckets, refreshed in place as docs are touched). Pattern parallels `state.md` (volatile-state ledger).
- **New ADR**: [ADR-008 — Cyrius as Sovereign Systems Language](docs/adr/adr-008-cyrius-as-sovereign-systems-language.md). Catches up the biggest unrecorded decision (the 2026-04-04 Cyrius pivot), records context (4 problems with Rust dep), 5 specific decisions, and explicit consequences. ADR-001 marked **partially superseded** (language only; daimon/hoosh/cross-project decisions remain in force).

### Changed — Documentation audit cleanup

- **Entry-point docs refreshed**: `README.md`, `docs/AGNOS.md`, `docs/architecture.md`, `docs/installation/README.md`. Kernel 1.22.0 → 1.26.1 (260KB → 248KB), Cyrius 4.8.5-1 → 5.9.0, sigil 2.1.2 → 2.9.4, libro 1.0.3 → 2.0.5, ark/nous version refresh, cc3 → cc5. Beltane target line replaced with closed-beta target. Pointers to `state.md` added so future drift goes against state.md, not these entry-points.
- **App index honesty**: `docs/applications/README.md` — added Status column (18 Released, 1 Planned per per-doc headers), fixed Vidhana drift ("File manager" → "System settings"), corrected Ifran display name (filename `irfan.md` predates Synapse → Irfan → Ifran rename).
- **Lib doc cleanup**: removed `- **Version**: X.Y.Z` lines from 56 of ~83 lib docs in `docs/applications/libs/`. Registry tables (`shared-crates.md`, `libs/README.md`) are now the single source of truth for versions; per-lib docs are pure pointers (role + repo + license + status + registry pointer). Cuts the per-lib drift surface to zero.
- **release-vision.md fossil pointer fix**: the 2026-04-11 fossil notice promised a separate "compass document" alongside the fossil; that promise is closed by declaring `roadmap.md` the canonical forward-looking compass and pointing the fossil notice at it.
- **CLAUDE.md drift fix**: removed inline kernel size (was "260KB"; current is 248KB per `state.md`). Per CLAUDE.md's own principle ("volatile state lives in state.md, never in CLAUDE.md"), inline sizes/versions removed in favor of state.md pointers.

### Cyrius cycle progression (post-2026-04-27)

- **Cyrius v5.7.x** — closed at 5.7.48. 51 patches in 36 days. Sandhi-fold (v5.7.0) + cyrius-ts P1–P10. Optimization work incidental.
- **Cyrius v5.8.x** — 3-phase, 66 patches in 4 days (2026-05-01 → 2026-05-05). Phase 1 closed v5.8.0 audit (lint/fmt cap, f64_log2 polyfill, sys_stat/fstat backfill, _SC_ARITY cross-arch gate, NI-class dupe, cc5_aarch64 packaging + cyrc_check orphan); Phase 2 language vocabulary (var X; diagnostic, fmt --check exit code, vidya audit at v5.8.40); Phase 3 stdlib foldin sweep (vani audio at slot 1).
- **Cyrius v5.9.0 cut 2026-05-06** — niyama fold-in (8th sibling distfile, 5 regex engines: bre/re2/pcre/fuzzy/vim, 6,664 lines vendored byte-identical from niyama 1.0.1). cc5 binary at 741,048 B (net unchanged from v5.8.65 — foldin is `lib/` content). v5.9.x scope = catchup + fixes; v5.10.x reservation holds AGNOS bare-metal target + RISC-V rv64 backend.

### Added — Articles

- **"What Justifies a Stdlib Foldin"** (2026-05-06) — meta-process article on the foldin gate framework, anti-criteria, mechanism, and three-instance pattern across sandhi/vani/niyama. Subsumes per-instance article slots; per-fold articles optional if a different angle wants its own piece.

### Notes

- This entry consolidates the Cyrius v5.7.x → v5.9.0 cycle progression and the post-Beltane doc-currency cleanup. Per-cycle Cyrius receipts live in the cyrius repo CHANGELOG; the cyrius repo state is the receipt for the Cyrius cycle, not this file.

## [2026.4.27] - 2026-04-27

### Changed — Boot pipeline brought current with the public Cyrius release

- **Boot pipeline toolchain pin**: `scripts/cyrius.cyml` bumped `cyrius = "5.5.27"` → `cyrius = "5.7.21"`. Boot pipeline rebuilt clean against 5.7.21 (`cyrius build src/boot.cyr build/boot` → 67KB binary, all options working). Skips the 5.6.x optimization arc and the 5.7.0 sandhi fold in one move; boot is stdlib-only (no `[deps]` section), so the toolchain bump is the only manifest change.
- **Genesis VERSION**: `2026.4.25` → `2026.4.27`.

### Fixed — ISO check unblocked (sigil 2.9.4 + agnostik VERSION revert)

- **sigil 2.9.4** — manifest `[build].output` renamed `build/sigil-smoke` → `build/sigil` to match the boot's `--iso-check` convention (it expects `build/<package>` for each component). Smoke-test program is otherwise unchanged (still entry-pointed at `programs/smoke.cyr` with `SIGIL_SMOKE` defined). `dist/sigil.cyr` regenerated. Roadmap captured in the manifest's `[build]` comment block: a future patch replaces smoke with a real library probe; later still, the boot looks at `dist/sigil.cyr` directly; eventual endgame is sigil folding into Cyrius stdlib (like sandhi at 5.7.0, mabda at 3.4.19).
- **agnostik** — local `VERSION` reverted `1.0.1` → `1.0.0` to match the canonical GitHub release. Local `1.0.1` was a docs-update attempt that didn't land; the WIP commits stay on main past the 1.0.0 mark for whenever that work resumes. Boot now reports the released version, not the local-only one.
- **Boot `--iso-check`** now PASS at **26 of 26 components ready, 0 missing** — ISO assembly unblocked.

### Ecosystem state (snapshot)

- **Cyrius 5.7.21** — current public release. The 5.7.x patch series picks up after the 5.7.0 sandhi fold (2026-04-25, sandhi folded into stdlib at `lib/sandhi.cyr`).
- **AGNOS kernel 1.26.1** — released 2026-04-28 (UTC). 1.26.0's CI/release hygiene workaround was replaced with a real fix in 1.26.1; the fix surfaced real formatting issues which were then resolved in the same patch. Boot's `--iso-check` now reports kernel v1.26.1 (247,816 bytes).
- **Sigil 2.9.4** — released alongside this genesis bump for the boot-output rename above.
- **Agnostik 1.0.0** — canonical (local now matches; 1.0.1 docs work is paused on main).
- **Boot pipeline** runs against the public toolchain (5.7.21), one minor version ahead of the kernel's pinned toolchain (5.7.19). No incompatibility — boot is a host-side validator, not a kernel build dependency.

### Achieved — Kernel 1.21.0 + Cyrius 4.0.0 + Sovereign Boot

- **AGNOS kernel v1.21.0** — 220KB honest binary. 33 subsystems, 26 syscalls, TCP/IP (full SYN/ACK/FIN), FAT16, VirtIO-Net/Blk, SMP, Pipes, signals, epoll, timerfd, ELF loader, 18-command shell, kybernet PID 1. Three hardening passes found 14 undersized buffer overflows ("The 143KB Lie" — the original 143KB binary was only that small because buffers were overwriting each other). 220KB is the honest size. See vidya field notes.
- **Cyrius 4.0.0** — 299KB self-hosting compiler from 29KB seed. 41 stdlib modules + 5 deps. Shipped 3.5.1 through 4.0.0 in one weekend. Key additions: `cyrius deps` (auto-resolve from cyrius.toml), auto-include on build, `cyrius init --ci`, `#derive(accessors)`, native multi-return, switch blocks, defer on all exit paths, compound assignment (`+=`/`-=`/`*=`), negative literals, undefined function diagnostic, verbose build mode, stage1f→cyrc rename. Roadmap reworked for 4.0→5.0 arc.
- **Sovereign boot pipeline** — `scripts/src/boot.cyr` (48KB compiled). Boots AGNOS kernel in QEMU, validates serial output, resolves sibling repos for kernel/toolchain/recipes. Written in Cyrius, compiled by cc3. `make boot-test` from genesis repo.
- **Critical path CLEARED**: libro ✅ → argonaut ✅ → kybernet 1.0.1 ✅ → kernel 1.21.0 ✅ → boot pipeline ✅. All blockers resolved in one session.

### Added — New Crates & Ports

- **hadara** (1.0.0) — Culture as first-class entity (Arabic: حضارة — civilization, presence). 50 cultures across every inhabited continent, 85 practices, 84 art forms, 25 figures, 21 inter-culture relations, BFS graph traversal, evolution tracking, consumer integration (bhava/joshua/natya/jnana), HTTP JSON API. Cyrius-native from day one. 329 assertions, 33 benchmarks. Academic citations throughout.
- **avatara** (2.3.0) — Ported from Rust, then expanded. 362 archetypes, 24 traditions (added Finnish/Sami + Vodou), affinity system with cross-tradition mapping/similarity/conflict detection. Cached access 2,761× faster than Rust. 195 tests, 39 benchmarks.
- **hoosh** (2.0.0) — Ported from Rust. 5.1MB → 474KB (10.8×). 22,956→1,361 lines (16.9×). 15s→216ms compile (70×). 40 crates→0 deps.
- **ai-hwaccel** (2.0.0) — Ported from Rust. 708KB → 217KB (3.3×). 131 crates→0 deps. 518 tests, 6 fuzz, 20 benchmarks. Added safetensors/GGUF detection (new features Rust version didn't have).
- **kybernet** (1.0.1) — Ported from Rust. 6.7MB → 486KB (14×). 140 tests (was 27), 46 benchmarks (was 3). Native seccomp BPF, Landlock sandboxing, capability dropping. is_mounted() optimized 1,583× via mount cache. klog() optimized to single-write batching.
- **libro, argonaut, itihas** — Cyrius ports completed, released.

### Changed — Genesis Repo Cleaned

- **CLAUDE.md** rewritten — removed MSRV 1.89, Rust references, old `cargo fmt`/`cargo clippy` workflow. Added Cyrius section with build rules, top-level main() pattern, working-programs reference.
- **Makefile** rewritten — removed all cargo/rustc/gcc references. Pure Cyrius + QEMU + sibling repos. Targets: `make boot`, `make boot-test`, `make scripts`, `make check`, `make status`, `make version`.
- **scripts/** — 34 bash scripts archived to `scripts/archive-pre-cyrius/`. New Cyrius project: `scripts/cyrius.toml`, `scripts/src/boot.cyr` (48KB sovereign boot pipeline).
- **AGNOS.md** rewritten for Cyrius era. Rust-era version archived at `docs/archive/AGNOS-rust-era-2026-04-03.md`.
- **release-vision.md** — fossil banner added acknowledging pre-April-4 content overtaken by Cyrius kernel.
- **Roadmap** — Phase 13A blocker status updated (critical path cleared), header updated with current state.

### Added — Articles

- **"The Python in the Bootstrap"** (`docs/articles/python-in-the-bootstrap.md`) — how a name-squatting incident exposed a recursive dependency problem, produced a 29KB seed, and built a sovereign OS in 48 hours.
- **"Why Do LLMs Need Gigacenters?"** (`docs/articles/why-gigacenters.md`) — outline for the distributed inference thesis (article milestone: when murti + seema demonstrate distributed inference on sovereign nodes).

### Added — Philosophy

- O'Shaughnessy quote added to philosophy.md epigraphs: *"We are the music-makers, and we are the dreamers of dreams"* — via Willy Wonka.

## [2026.4.4] - 2026-04-04

### Achieved — Cyrius 1.0 (Self-Hosting Compiler)

- **Cyrius 1.0** — Self-hosting compiler achieved in one day. 1,467 lines, 43KB binary, 9ms self-compile, 41ms full bootstrap. 29KB auditable seed binary — the smallest trusted binary in any self-hosting chain. Zero external dependencies (no C, no Rust, no Python in any path). 6,560 total lines across compiler + assembler + stages. Byte-exact reproducibility verified across all 11 bootstrap artifacts.
- **Bootstrap loop closed**: seed (Rust) → stage1f → asm.cyr → stage1f_v2 (byte-exact match). The Rust seed can be retired for forward progress.
- Comparison: Cyrius 1.0 matches c4 in self-hosting capability with a fundamentally different trust model. No other self-hosting compiler bootstraps from a 29KB binary with zero external deps in 41ms.
- Missing (honest): structs, typed pointers, multi-file compilation, optimization, stdlib, debug info. The sovereignty is achieved; the language features come next.

### Added — New Crates (6)

- **mudra** (0.1.0) — Token/value primitives (Sanskrit: मुद्रा — coin, seal, token). Asset identity, ownership, divisibility. Crate #78.
- **vinimaya** (0.1.0) — Transaction layer (Sanskrit: विनिमय — exchange, barter). Transfers, escrow, settlement, exchange. Feature-gated: lite (default), escrow, exchange, mint, full. Crate #79.
- **taal** (0.1.0) — Music theory (Sanskrit: ताल — rhythmic cycle). Scales, intervals, chords, rhythm, time signatures, key signatures. Feature-gated: western, hindustani, carnatic. Crate #80.
- **natya** (0.1.0) — Theater/drama/narrative (Sanskrit: नाट्य — drama, from the Natya Shastra). Rasa theory (9 emotional essences), dramatic arcs, character archetypes, dialogue. Crate #81.
- **kshetra** (0.1.0) — Temporal geography (Sanskrit: क्षेत्र — field, domain). Spatiotemporal database: (lat, lon, time) → state. Terrain, hydrology, climate, geology, vegetation, settlement, political, celestial layers. Confidence-tagged data. Crate #82.
- **zugot** — Recipe repository scaffolded (Hebrew: זוּגוֹת — pairs that enter the ark). Standalone repo for all takumi build recipes, consumed by ark/nous/takumi.

### Changed — Ecosystem CLAUDE.md Standardization

- **28 CLAUDE.md files updated** across all standalone repos to new template format
- **8 new CLAUDE.md files created** (ark, nous, takumi, aegis, agnova, mela, seema, samay)
- All repos now include: genesis/philosophy/standards/zugot references, P(-1) documentation audit step, expanded work loop with ADRs/source citations/zugot recipe verification, full documentation structure
- License corrected to `GPL-3.0-only` across all repos (was `GPL-3.0` or `AGPL-3.0-only` in several)

### Changed — Documentation Standards

- **example_claude.md** — major update: documentation standards section (ADRs, guides, examples, standards, compliance, source citations), zugot references, P(-1) doc audit step
- **first-party-standards.md** — licensing simplified to `GPL-3.0-only` everywhere, documentation requirements section added (ADRs, source citations for science/math crates), zugot recipe references, expanded P(-1) and development loop
- **philosophy.md** — added: The Builder (Persian/Scottish heritage), The Star and the Capstone (Sirrus→Cyrius), Layer 0 Substrate architecture
- **AGNOS.md** — full refresh: corrected versions, Cyrius section, boot profiles, zugot, genesis layer concept, 2026-04-03 timeline entry

### Added — Vision Documents

- **holodeck.md** — Immersive simulation architecture. 12+ existing crates covering NPCs, audio, rendering, physics, security. Key finding: NPC layer is complete (daimon + hoosh + bhava + natya). Software gaps: narrative director, unified physics runtime. Hardware gaps: volumetric display, haptics.
- **time-machine.md** — Temporal simulation engine. Reconstructs probable pasts and futures from layered data. Primary gap: kshetra (temporal geography engine, now scaffolded). Design principle: honesty over spectacle.
- **theoretical.md** — Future explorations: spatial transit (portal/teleportation/gate with adoption path), matter-energy teleportation, warp/FTL, digitization. All reduce to "transmit a pattern and reconstruct from it."
- **cyrius-lang-migration.md** — Six-phase migration roadmap from Rust to Cyrius, following dependency graph bottom-up.

### Changed — Recipe & Infrastructure

- All 109 marketplace recipe licenses fixed to `GPL-3.0-only` (stiva: `GPL-3.0-or-later`)
- 5 recipe version mismatches corrected (agnosys, daimon, hoosh, kybernet, bote)
- 29 stale header comments updated, 3 misplaced install blocks fixed, tazama gstreamer deps removed
- Edge recipes synced (openssl 3.5.5, glibc 2.42, bash 5.3, iproute2 6.19.0)
- SHA256 placeholders added to all 109 marketplace recipes
- Workspace Cargo.toml: 14 unused deps removed, agnosys tag fixed
- CLAUDE.md rewritten for meta-repo/genesis layer identity
- nous gaps document created for hardening agent
- ark, nous, takumi READMEs created
- vidya roadmap created, CLAUDE.md updated

## [2026.4.3] - 2026-04-03

### Added — Cyrius Language

**C.Y.R.I.U.S.** — *Consciousness Yields Righteous Intelligence Unveiling Self*

AGNOS's sovereign systems language. Supersedes the Rust++ vision with a ground-up approach: Assembly → Rust → Rust++ → Cyrius.

- **cyrius-seed** (0.1.0) — Diamond hardened. Zero-dependency assembler written in Rust, compiled by user-built rustc (1.96.0-dev). 5 modules (token, parse, encode, elf, error), 38 x86_64 instructions, 102 tests (83 unit + 19 integration executing real binaries), 9 example programs. Benchmarks: ~13 MB/s sustained pipeline, encoder at 12M ops/sec. No libc, no linker, no external tools.
- **stage1b** — Runtime codegen compiler. Emits x86_64 instructions that compute, compare, branch, and loop at execution time. Variables with fixup table, if/while with jump patching, all 6 comparison operators, nested control flow. 5051-byte binary, 32 tests. Computes factorial(5)=120, sum(1..10)=55.
- Bootstrap chain: `rustc 1.96.0-dev → cyrius-seed (102 tests) → stage1a (compile-time) → stage1b (runtime codegen) → generated programs`
- Roadmap v3.0 section rewritten to reflect Cyrius evolution and phased approach (viyda → Rust++ transitional → Cyrius self-hosting)

### Achieved — Pure AGNOS Desktop Boot (Zero External Dependencies)

- **Boot time: 3.2s** (kernel+init), **~80ms** from argonaut init to event loop
- **Pure AGNOS** — no busybox, no external libs, no training wheels
- **7 real binaries**: kybernet (PID 1, 2.2MB), daimon (11MB), hoosh (14MB), aethersafha (1.8MB), agnoshi (8.1MB), ifran (19MB) + argonaut library
- **21MB initramfs** (down from 23MB after removing busybox/libs), 512MB RAM QEMU VM
- Wave-parallel startup: Wave 0 (postgres, redis) → Wave 1 (daimon, aethersafha, hoosh, agnoshi, ifran)
- Clean shutdown after 10s trigger
- Progression: daimon-only (2.9s/120ms) → all 7 real (3.3s/80ms) → pure AGNOS (3.2s/80ms, 21MB)

### Achieved — Edge Boot Profile

- **Edge boot**: 7.9MB initramfs, 128MB RAM, kybernet + daimon + agnoshi
- Init → argonaut ready: **99ms**. Total with daimon startup: **1.15s** from init, **3.8s** total
- Three boot profiles validated:

| Mode | Initramfs | Init → Event Loop | Total (kernel+init) |
|------|-----------|-------------------|---------------------|
| Minimal | 2.4MB | 140ms | 2.98s |
| Desktop (all real) | 21MB | 80ms | 3.28s |
| Edge | 7.9MB | 99ms (+ 1s daimon) | 3.80s |

### Changed — Recipe Audit

- **8 recipes updated** to match actual Cargo.toml versions: agnostik (0.90.0), agnosys (0.50.0), bote (0.91.0), kavach (2.0.0), stiva (2.0.0), majra (1.0.4), libro (0.92.0), agnosai (1.1.0)
- **License corrections**: agnostik, agnosys, bote, kavach, agnosai aligned to actual repo licenses
- **15 missing OS core recipes created**: daimon, agnoshi, aethersafha, ark, nous, takumi, argonaut, kybernet, aegis, agnova, mela, seema, samay, shakti, cyrius-seed
- **1 dummy SHA256 flagged**: agnos-edge-agent (was all-zeros, cleared with TODO)
- Stale version comments fixed in kavach, stiva, majra install scripts

### Changed — Full Recipe Audit (109 marketplace recipes)

- **License audit**: all 109 marketplace recipes set to `GPL-3.0-only` (stiva: `GPL-3.0-or-later`). ~80 recipes had bare `GPL-3.0`/`AGPL-3.0` without SPDX `-only` suffix — all corrected.
- **Duplicate deleted**: `irfan.toml` removed (duplicate of `ifran.toml`, both set `name = "ifran"`)
- **5 version mismatches fixed** against actual standalone repos: agnosys (0.50.0 → 0.51.0), daimon (0.5.0 → 0.6.0), hoosh (1.1.0 → 1.2.0), kybernet (0.50.0 → 0.51.0), bote (0.91.0 → 0.92.0)
- **29 stale header comments** updated to match current recipe versions (scaffolding-era references like "v0.1.0" corrected)
- **3 misplaced install blocks** fixed (abacus, aequi, phylax — `install` was under `[security]` instead of `[build]`)
- **tazama**: removed stale gstreamer runtime/build deps (GStreamer was already dropped)
- **SHA256 placeholders**: `sha256 = ""` field added to all 109 marketplace recipes (TODO: populate from release tarballs)

### Changed — Edge Recipes Synced with Base

- **openssl** 3.4.1 → 3.5.5 (URL + SHA256 from base recipe)
- **glibc** 2.40 → 2.42 (URL + SHA256 from base recipe)
- **bash** 5.2.37 → 5.3 (URL + SHA256 from base recipe)
- **iproute2** 6.12.0 → 6.19.0 (URL + SHA256 from base recipe)

### Changed — Meta-Repo Cleanup

- **CLAUDE.md** rewritten — was describing agnostik (shared types crate), now correctly describes the AGNOS meta-repo (recipes, docs, scripts, kernel configs, CI/CD)
- **Workspace Cargo.toml** — removed 14 unused deps (tonic, prost, axum, tower, reqwest, sha2, base64, rumqttc, thiserror, clap, config, futures, libc, parking_lot, dashmap, tower-http). Fixed agnosys git dep tag 0.50.0 → 0.51.0.
- **shared-crates.md** — version corrections: hoosh 1.2.0, bote 0.92.0, kavach 2.0.0, stiva 2.0.0, majra 1.0.4, libro 0.92.0, agnostik 0.90.0

### Changed — Roadmap

- v3.0 Vision rewritten: Rust++ → Cyrius Lang with full bootstrap chain and evolution path
- Boot Time KPI updated from `<10s` target to **achieved at 3.2s** (desktop) / **2.98s** (minimal)
- Named Subsystems: `rustpp` → `cyrius-seed`
- Version corrections: agnoshi (0.90.0), bote (0.92.0), kybernet (0.51.0), phylax (0.5.0)
- P0 recipe audit section updated with completed items
- Post-extraction cleanup updated: workspace cleaned, repo identity decided (meta-repo)

## [2026.4.2] - 2026-04-02

### Changed — Monolith Dismantled

The userland monolith is fully dismantled. `agent-runtime/`, `ai-shell/`, `llm-gateway/`, and `desktop-environment/` have been removed from the workspace. All code lives in standalone repos.

**Workspace now**: examples only. All subsystem code extracted.

### Added — kybernet

- **kybernet** (0.1.0) — PID 1 binary for AGNOS (Greek: κυβερνήτης, "helmsman"). The helmsman of the Argo — uses the argonaut library for service management. Handles unsafe kernel interactions (console setup, signal handling, reaping) that argonaut's `forbid(unsafe_code)` cannot. Repo: `MacCracken/kybernet`, scaffolded by argonaut agent.

### Changed — shakti Extracted

- **shakti** (0.1.0) — Extracted `agnos-sudo` to standalone repo (`MacCracken/shakti`). Binary crate, no library deps on agnostik/agnosys. 44 tests, 1522 lines.

### Changed — agnostik Extracted

- **agnostik** (0.90.0) — Extracted `agnos-common` to standalone repo (`MacCracken/agnostik`). Feature-gated modules: agent, security, telemetry, audit, llm, secrets, config, classification, validation, hardware, logging. Consumed via git dep (tag `0.90.0`).
- Examples and fuzz targets updated to agnostik API

### Changed — agnosys Extracted

- **agnosys** (0.50.0) — Removed `agnos-sys` wrapper from workspace. Standalone repo (`MacCracken/agnosys`) is now the sole kernel interface crate, consumed via git dep (tag `0.50.0`).
- Legacy Agent SDK (AgentContext, AgentRuntime, Agent trait) moved to `examples/src/agent.rs` — only used by examples in this repo
- `agnos-sudo` no longer depends on agnos-sys (was unused)

### Added — Standalone Repo Extractions (12 new repos)

- **aethersafha** (0.1.0) — Wayland compositor, extracted from desktop-environment/ (785 tests)
- **agnoshi** (0.1.0) — AI shell, extracted from ai-shell/ (736 tests)
- **sigil** (1.0.0) — Trust verification & crypto, extracted from agent-runtime/sigil/ + integrity.rs + trust.rs (142 tests). Single crypto/trust boundary for AGNOS. PQC planned as future feature.
- **ark** (0.1.0) — Package manager, extracted from agent-runtime/ark/ (71 tests)
- **nous** (0.1.0) — Package resolver, extracted from agent-runtime/nous.rs (57 tests)
- **takumi** (0.1.0) — Build system, extracted from agent-runtime/takumi.rs (57 tests)
- **argonaut** (0.1.0) — Init system, extracted from agent-runtime/argonaut/ (148 tests)
- **aegis** (0.1.0) — Security daemon, extracted from agent-runtime/aegis.rs (55 tests)
- **agnova** (0.1.0) — OS installer, extracted from agent-runtime/agnova/ (104 tests)
- **mela** (0.1.0) — App marketplace, extracted from agent-runtime/marketplace/ (204 tests)
- **seema** (0.1.0) — Edge fleet management (renamed from "edge"), extracted from agent-runtime/edge/ (135 tests)
- **samay** (0.1.0) — Task scheduler (renamed from "scheduler"), extracted from agent-runtime/scheduler.rs (53 tests)

### Added — Crate Absorptions

- **bote** (0.90.0 → 0.91.0) — Absorbed MCP hosting types from agent-runtime/mcp_server/. New `host` module with McpHostRegistry, SSRF validation. MCP 2025-11-25 spec compliance: tool annotations, audio content, session management, origin validation, streamable HTTP transport, OAuth 2.1 auth module. 305 tests.
- **kavach** (1.0.1 → 2.0.0) — Absorbed sandbox_mod/ runtime modules (monitor, credential proxy, egress gate, v2, wasm runtime, backends, seccomp profiles). License fixed to GPL-3.0-only. 121 tests.
- **t-ron** (0.26.3 → 0.90.0) — Absorbed safety/ module (injection detection, circuit breaker, policy engine). License fixed to GPL-3.0-only. 195 tests.
- **libro** (0.25.3 → 0.90.0) — Added BLAKE3 hash support, extensible hash algorithm types.

### Added — Infrastructure

- **agnosticos.org** — Domain registered, static coming-soon site deployed via GitHub Pages (repo: agnosticos-org)
- **34 new marketplace recipes** for all stable v1.0+ crates that were missing them (95+ total marketplace recipes)
- **sigil marketplace recipe** — new (1.0.0)

### Changed — Shared Crates

- 77 total crates (56 at v1.0+ stable, 20 pre-1.0, 1 internal)
- Stable index reorganized: OS & Infrastructure (11), Science & Knowledge (25), Media & Audio (10), Language/Nav/Reference (5), Physics & Engineering (5)
- 6 version bumps synced from crates.io: bhava 2.0.0, pramana 1.2.0, shabda 1.1.0, shabdakosh 1.1.0, svara 1.1.1, tanmatra 1.2.1

### Changed — Documentation

- OS subsystem docs split: `docs/os/` (v1.0+ stable) and `docs/development/os/` (pre-1.0)
- Development roadmap cleaned: completed items removed, open items only
- Named subsystems: edge → **seema** (Hindi: boundary), scheduler → **samay** (Hindi: time)
- Crypto boundary resolved: sigil owns all AGNOS trust/crypto, no separate pqc crate
- "Self-hosting" renamed to "OS Independence" for clarity vs "Self-hosted CI runners"

### Changed — Dependencies

- Cargo.lock updated (25 compatible dep bumps: ICU 2.2.0, wasm-bindgen 0.2.117, libc 0.2.184, zerovec family)

## [2026.3.28] - 2026-03-28

### Changed — Core Crate 0.5.0 Migration

- **agnosys 0.5.0** — Removed `agent` and `llm` feature modules. These types now live in their proper homes: `agnosai` (agent types) and `hoosh` (LLM types). The `full` feature no longer pulls in `reqwest`, eliminating `openssl-sys` from the dependency tree and **fixing aarch64 cross-compilation** that had been failing in CI
- **daimon 0.5.0** — Leaned out and hardened. Available on GitHub (`MacCracken/agnosticos`)
- **Workspace `Cargo.toml`** — `agnosys = { features = ["full"] }` continues to work; the `full` feature now covers 22 system modules without any network/HTTP dependencies

### Added — Synthesis Crate Specifications

- **naad** (Sanskrit: primordial sound) — Audio synthesis primitives crate spec in `science-crate-specs.md`. Oscillators (PolyBLEP anti-aliased), filters (Audio EQ Cookbook biquads), ADSR envelopes, wavetable synthesis, FM/ring modulation, delay/chorus/flanger/phaser/distortion effects, noise generators (white/pink/brown), tuning systems. Scaffolded at `/home/macro/Repos/naad` (12 tests passing)
- **svara** (Sanskrit: voice/tone) — Formant and vocal synthesis crate spec in `science-crate-specs.md`. Rosenberg glottal pulse model, Peterson & Barney formant presets (F1-F5), vocal tract with nasal coupling, IPA phoneme set, prosody contours, voice profiles (male/female/child). Depends on naad. Scaffolded at `/home/macro/Repos/svara` (17 tests passing)
- Updated "Own the Stack" table in `first-party-standards.md` with naad and svara entries

### Fixed — CI/CD

- **aarch64 cross-compilation** — Root cause: `openssl-sys` was pulled in transitively via agnosys `agent`/`llm` features → `reqwest` → `native-tls`. Fixed upstream in agnosys 0.5.0 by removing those features entirely. No CI workflow changes needed

## [2026.3.22] - 2026-03-25

### Added — Shared Crate Ecosystem Expansion

- **37 new marketplace recipes** for shared crates and consumer projects — total marketplace recipes now 59. New recipes include: `agnosai.toml`, `ai-hwaccel.toml`, `aethersafta.toml`, `bhava.toml`, `bijli.toml`, `bote.toml`, `dhvani.toml`, `goonj.toml`, `hisab.toml`, `hoosh.toml`, `impetus.toml`, `kavach.toml`, `kimiya.toml`, `kiran.toml`, `libro.toml`, `majra.toml`, `muharrir.toml`, `murti.toml`, `nein.toml`, `pavan.toml`, `phylax.toml`, `prakash.toml`, `pravash.toml`, `raasta.toml`, `ranga.toml`, `salai.toml`, `soorat.toml`, `stiva.toml`, `szal.toml`, `t-ron.toml`, `tanur.toml`, `ushma.toml`, `yukti.toml`, `agnosys.toml`, `abacus.toml`
- **Abacus** — desktop calculator app recipe (`recipes/marketplace/abacus.toml`), built on abaco crate
- **Synapse → Irfan rename** — `recipes/marketplace/synapse.toml` renamed to `irfan.toml`, reflecting the subsystem rename

### Added — Documentation

- **`docs/AGNOS.md`** — Project overview document
- **`docs/applications/abacus.md`** — Abacus desktop calculator app doc
- **`docs/applications/sutra.md`** — Sutra infrastructure orchestrator app doc
- **`docs/development/planning/impetus.md`** — Impetus physics engine spec
- **`docs/development/planning/joshua.md`** — Joshua game manager spec
- **`docs/development/planning/muharrir.md`** — Muharrir text editor spec
- **`docs/development/planning/murti.md`** — Murti core model runtime spec
- **`docs/development/planning/stiva.md`** — Stiva container runtime spec
- **`docs/development/planning/t-ron.md`** — T-ron MCP security monitor spec
- **`docs/development/planning/tanur.md`** — Tanur desktop LLM studio spec
- **`docs/development/planning/shared-crates.md`** — Shared crate registry and version table
- **`docs/development/k8s-roadmap.md`** — Kubernetes-equivalent orchestration roadmap
- **`docs/development/monolith-extraction.md`** — Monolith extraction plan (agnosys)
- **`docs/development/network-evolution.md`** — Network evolution (TCP → QUIC → AAP)
- **`docs/development/science-crate-specs.md`** — Science crate specifications

### Changed — Build & Infrastructure

- **Rust MSRV**: Upgraded to 1.89 across workspace, Dockerfiles, CI
- **selfhost-build.yml**: Major restructure — improved stage orchestration, workspace cleanup, self-hosted runner fixes
- **build-installer.sh**: Multiple fixes for ISO build pipeline (mirror handling, chroot entry, userland build)
- **Dockerfile + Dockerfile.edge**: Rust version bump
- **llm-gateway `acceleration.rs`**: Refactored (1128 line reduction) — replaced with ai-hwaccel re-exports
- **First-party standards**: Expanded with shared crate integration guidelines, version tracking, crate registry format

### Changed — Recipe Updates

- Consumer app recipes version bumps: Jalwa, Shruti, Selah, PhotisNadi, Aequi, SecureYeoman variants
- Shared crate recipes: ai-hwaccel, ranga, kavach version updates
- All marketplace recipes now use `github_release` source format consistently

### Fixed — Build Pipeline

- **selfhost-build.yml**: Self-hosted runner cleanup (`sudo rm -rf`), `git safe.directory` config, stage reuse improvements
- **build-installer.sh**: Multiple ISO build fixes — mirror selection, chroot mounting, userland compilation, boot configuration (10+ iterative fixes across 2026-03-20 to 2026-03-21)
- **Linting errors**: Fixed clippy warnings in `fleet.rs`, `trust.rs`, `scheduling.rs`, `phylax.rs`, `pqc.rs`, `health.rs`, `service_manager/mod.rs`, `security.rs`
- **LLM gateway tests**: Fixed benchmark and test compilation after acceleration refactor

### Fixed — Recipe Corrections

- Fixed asset patterns and source URLs across 12+ consumer app recipes
- `sutra-community.toml`: Runtime type correction
- `abaco.toml`: Version and source alignment

### Removed

- `recipes/marketplace/synapse.toml` — renamed to `irfan.toml`
- `recipes/marketplace/nada.toml` — obsolete (dhvani is the replacement)

## [2026.3.18] - 2026-03-18

### Added — Documentation Restructure

- **First-party application standards** — `docs/development/planning/first-party-standards.md`: scaffolding, versioning (CalVer), CI/CD, MCP integration, daimon integration tiers, testing conventions, naming conventions, release checklist
- **Application development roadmap** — `docs/development/planning/roadmap.md`: future apps (Priority 1-6) extracted from os_long_term.md
- **18 individual app docs** — `docs/applications/*.md`: ADR-style docs for all released consumer projects (jalwa, tarang, shruti, rasa, tazama, mneme, synapse, bullshift, delta, aequi, agnostic, secureyeoman, photisnadi, nazar, selah, abaco, rahd, vidhana)
- **Third-party package docs** — `docs/applications/thirdparty/README.md`: packaged software strategy (OS vs Bazaar)
- **Sutra** (Sanskrit: सूत्र — thread, rule, formula) — AI-native infrastructure orchestrator. Spec: `docs/development/planning/sutra.md`. Scaffolded at `/home/macro/Repos/sutra` with 5 crates, 36 tests, 6 MCP tools, YAML canonical format with TOML/Markdown/NL input, dry-run-by-default, IaC user ownership

### Added — Claude Code Hooks

- PostToolUse hook: auto-runs `cargo fmt --all` + `cargo clippy -D warnings` on Write/Edit to userland Rust files (conditional via `jq` stdin parsing)

### Changed — Recipe Updates

- PhotisNadi: `2026.3.11` → `2026.3.18`
- Aequi: `2026.3.11` → `2026.3.18`
- Synapse: `2026.3.18-1` → `2026.3.18-2` (integration repairs)
- Vidhana: v1 `2026.3.18` confirmed
- Sutra: marketplace recipe created (`recipes/marketplace/sutra.toml`)
- VERSION + workspace Cargo.toml: `2026.3.17` → `2026.3.18`

### Changed — SHA256 Checksums (B3)

- Filled SHA256 checksums for 20 recipes (6 base + 17 desktop) from verified upstream sources
- Coverage: 241/264 → 261/264 (98.9%). Remaining 3 (`intel-ucode`, `amd-ucode`, `gvisor`) need upstream version corrections

### Fixed — Synapse Bridge Paths

- **All 7 Synapse MCP bridge paths were wrong** — every handler pointed to nonexistent `/api/v1/*` paths
- `synapse_models`: `/api/v1/models` → `/models`, `/models/{id}` (GET/DELETE), `/marketplace/pull` (download)
- `synapse_serve`: `/api/v1/serve` → `/system/status`, `/models`, `/bridge/connect`
- `synapse_finetune`: `/api/v1/finetune` → `/training/jobs` (POST/GET), `/training/jobs/{id}/cancel`
- `synapse_chat`: `/api/v1/chat` → `/v1/chat/completions` (OpenAI-compatible, `messages` format)
- `synapse_status`: `/api/v1/status` → `/system/status` + `/system/gpu/telemetry` (full detail)
- `synapse_benchmark`: `/api/v1/benchmark` → `/eval/runs`
- `synapse_quantize`: `/api/v1/quantize` → `/training/jobs` with `type: "quantize"`
- Added `HttpBridge::delete()` method for model deletion
- Added 21 handler tests (happy path + validation errors for all 7 tools)
- Fixed manifest comment: "5 tools" → "7 tools"

### Fixed

- **python_runtime test race condition** — `test_resolve_version_env` and `test_resolve_version_file` used process-global `AGNOS_PYTHON_VERSION` env var, causing intermittent CI failures when parallel tests raced on set/remove. Replaced with direct `PythonVersion::parse()` and `find_version_file()` calls — no env var manipulation
- **build-iso.yml permission denied** — All 6 `sudo` build jobs now `chown` output directory back to runner user before compress/upload steps. Fixed aarch64 edge, aarch64 minimal, aarch64 sdcard, x86_64 edge, x86_64 installer, x86_64 minimal

### Added — Infrastructure

- **Debian removal (B4)** — `build-installer.sh` and `build-sdcard.sh` no longer fall back to debootstrap. Require AGNOS base rootfs via `--base-rootfs`, local cache, or auto-download from GitHub releases. All Debian-specific code removed (packages, mirrors, keyrings)
- **ESP32 agent scaffold (E1)** — `recipes/edge/esp32-agent.toml`: dual-target (ESP32-S3 xtensa + ESP32-C3 riscv32), esp-rs/esp-hal no_std Rust, MQTT telemetry to daimon, WiFi provisioning (SoftAP/SmartConfig), sensor collection, deep sleep, OTA, flash helper script, reference config
- **sy-agnos sandbox Phase 1 (S3)** — Hardened OCI image for SecureYeoman sandbox (SY strength 80):
  - `recipes/sandbox/sy-agnos-rootfs.toml` — strip shells/debug/SSH, install Node.js + agent, bake seccomp BPF, squashfs
  - `recipes/sandbox/sy-agnos-init.toml` — 3-process argonaut init (init → sy-agent → health-check), no TTY/login
  - `recipes/sandbox/sy-agnos-nftables.toml` — default-deny egress, configurable allowlist, health-only listener (8099)
  - `scripts/build-sy-agnos.sh` — 9-stage OCI image builder
  - `docker/Dockerfile.sy-agnos` — Docker-based alternative build path
- **sy-agnos dm-verity Phase 2 (S4)** — `veritysetup format` in `build-sy-agnos.sh`, hash tree in OCI image, boot-time verification (exit 78 on failure), `verify-rootfs.sh` script, SY strength 85. Graceful skip if veritysetup not installed
- **gVisor/Firecracker runtime execution (S1)** — `run_task()` async methods on both `GVisorBackend` and `FirecrackerBackend`. `tokio::process::Command` spawning, timeout enforcement with kill, OCI bundle lifecycle (gVisor `runsc run`/`kill`/`delete`), config-file startup (Firecracker `--config-file`). `HttpBridge::delete()` added. 47 backend tests passing
- **MQTT bridge for ESP32 (E2)** — `edge/mqtt_bridge.rs`: `MqttBridge` with `rumqttc` client, subscribes to `agnos/+/heartbeat` and `agnos/+/telemetry`, translates to `EdgeNode` heartbeats in fleet registry. Auto-reconnect, TLS support, configurable broker
- **SHA256 checksums complete (B3)** — All 264 recipes now have verified SHA256 checksums (100%). Version bumps: intel-ucode `20250311`→`20260227`, amd-ucode `20250311`→`20260309` (URL fixed to CDN mirror), gVisor `20250310.0`→`latest` (rolling GCS release)
- **sy-agnos TPM Phase 3 (S5)** — Measured boot: PCR 8/9/10 extension for kernel/rootfs/agent via `tpm2_pcrextend`. Event log at `/var/log/agnos/tpm-event-log.json`. New `/v1/attestation` GET endpoint (12 tests) returns PCR values + event log + HMAC signature. SY strength 88. Graceful skip without TPM. All 3 sy-agnos phases complete
- **ESP32-CAM integration (E3)** — Camera MQTT topics (`agnos/+/camera/frame`, `agnos/+/camera/motion`). `McuCameraFrame` + `McuMotionEvent` payloads. Ring buffer capture storage (200 max), >1MB rejection, motion snapshot support. Recipe `[camera]` config section. 13 new tests
- **TinyML inference (E4)** — Inference MQTT topics (`agnos/+/inference/result`, `agnos/+/inference/status`). `McuInferenceResult` (KWS/gesture/anomaly) + `McuInferenceStatus` payloads. Auto-tags fleet nodes with `tinyml:{model}`. Recipe `[tinyml]` config with ESP32-S3 vector extension support. 10 new tests. 37 total mqtt_bridge tests

### Added — Sutra Integration (T1-T5)

- **Remote exec API (T1)** — `POST /v1/agents/:id/exec`: execute shell commands on fleet nodes via daimon. Shell metacharacter injection prevention, timeout enforcement (max 300s), audit trail. 10 tests
- **File transfer API (T2)** — `PUT/GET /v1/agents/:id/files/*path`: read/write files in agent data directory. Path traversal protection, symlink rejection, 10MB limit, audit logging. 13 tests
- **Playbook audit ingestion (T3)** — `POST /v1/audit/runs`: accept sutra RunRecord JSON for centralized audit trail. Appends to cryptographic audit chain. 5 tests
- **Hoosh playbook tuning (T4)** — `x-sutra-playbook: true` header activates playbook-aware system prompt with module reference + 3 few-shot TOML examples
- **sutra-community recipe (T5)** — `recipes/marketplace/sutra-community.toml`: installs 5 community modules (nftables, sysctl, aegis, daimon, edge) as ark package

### Removed

- `os_long_term.md` — content migrated to `docs/applications/` (released) and `docs/development/planning/roadmap.md` (planned). References in roadmap.md updated
- Debian debootstrap fallback from build scripts (B4)

## [2026.3.17] - 2026-03-18

### Added — GPU Awareness (G1–G4)

- **G1: Orchestrator GPU-aware scheduling** — `TaskRequirements` gains `gpu_required`, `min_gpu_memory`, `required_compute_capability`. `score_agent()` rebalances to 35/25/15/15/10 when GPU required. `score_gpu()` evaluates VRAM headroom + compute capability. GPU allocated on dispatch via `ResourceManager`, released on completion
- **G2: Hoosh GPU-aware inference routing** — `AcceleratorRegistry::detect_available()` at gateway startup. `select_providers_ordered()` prioritizes local GPU providers (Ollama, llama.cpp, LocalAI, LM Studio, Synapse) when model fits in VRAM. `suggest_quantization()` auto-selects FP16/Int8/Int4. Privacy routing: `x-privacy-local: true` header restricts to local providers only
- **G3: Edge fleet GPU routing** — `EdgeCapabilities` gains `gpu_memory_mb` + `gpu_compute_capability`. `route_task()` filters by VRAM threshold and compute capability. `EdgeNode.loaded_models` via heartbeat. `GET /v1/edge/models` fleet-wide model inventory. `GET /v1/edge/gpu` fleet GPU aggregation
- **G4: Consumer GPU integration** — `synapse_finetune` gains `gpu_required`/`min_gpu_memory_mb`. New `tarang_hw_accel` MCP tool (VA-API/NVDEC probe)

### Added — SecureYeoman Integration

- `agnos_gpu_status` MCP tool — probes NVIDIA/AMD/Intel GPUs, returns VRAM/compute capability
- `agnos_local_models` MCP tool — queries hoosh for locally available models
- Firecracker GPU passthrough — `BackendConfig.device_passthrough`, conditional PCI bus + VFIO entries
- Fleet GPU heartbeat — `gpu_utilization_pct`, `gpu_memory_used_mb`, `gpu_temperature_c` in heartbeats + dashboard
- New SY variant recipes: `secureyeoman-sqlite.toml`, `secureyeoman-agent.toml`, `secureyeoman-primary.toml`

### Added — Agnostic Integration (13 items)

- `agnostic_list_crews` + `agnostic_cancel_crew` MCP tools + agnoshi intents
- `agnostic_run_crew` gains `gpu_required`/`min_gpu_memory_mb` + agnoshi `--gpu` flag
- `agnostic_crew_gpu` MCP tool — GPU placement data for HUD cards
- `agnos_gpu_probe` MCP tool — writes `/var/lib/agnosys/gpu.json`
- `agnos_gpu_recommend` MCP tool — VRAM budget tiers (FP16/Q8/Q4/Q2) for crew presets
- Agnoshi GPU intents: `AgnosticGpuStatus`, `AgnosticGpuMemory`
- RPC auto-registration on crew run success
- GPU event forwarding via `gpu_event_tx` channel (`gpu.allocation`/`gpu.release`)

### Added — Sandbox & Security Wiring

- **S1**: `CredentialProxyManager` in `Agent::start()`/`stop()` — injects proxy env vars into sandboxed child
- **S2**: `ExternalizationGate` in `Sandbox` — `scan_egress()` with 11 patterns (API keys, PII, secrets)
- **S3**: `OffenderTracker` → `SigilVerifier` trust demotion when score drops below threshold

### Added — Aethersafha HUD Widgets

- `CrewStatusWidget` — crew list with status/progress from `agnostic_list_crews`
- `DomainFilterWidget` — agents grouped by domain, filter tabs
- `GpuStatusWidget` — per-device VRAM bars, utilization %, temperature with severity bands

### Added — Package Ecosystem

- **bazaar** (Persian: بازار — marketplace/gathering) — Community package repository (like AUR). Recipe: `recipes/base/bazaar.toml`. `Community` variant in `PackageSource`. `ark bazaar` subcommand. Git-based recipe index, local takumi builds, GPG-signed, restricted sandbox
- **ESP32 edge agent** — Planned recipe (`recipes/edge/esp32-agent.toml`). MQTT telemetry, ESP32-S3 TinyML, xtensa + riscv32

### Added — MCP Tools (136 → 144)

New tools: `agnos_gpu_status`, `agnos_local_models`, `agnos_gpu_probe`, `agnos_gpu_recommend`, `agnostic_list_crews`, `agnostic_cancel_crew`, `agnostic_crew_gpu`, `tarang_hw_accel`

### Changed — Module Refactoring (10 splits, ~25,000 lines)

- `orchestrator.rs` (3259) → `orchestrator/` (8 files, 127 tests)
- `argonaut.rs` (3873) → `argonaut/` (7 files, 148 tests)
- `agnova.rs` (3603) → `agnova/` (7 files, 104 tests)
- `network_tools.rs` (3398) → `network_tools/` (9 files, 128 tests)
- `ark.rs` (2873) → `ark/` (3 files, 49 tests)
- `service_manager.rs` (2630) → `service_manager/` (5 files)
- `federation.rs` (2565) → `federation/` (7 files, 73 tests)
- `sigil.rs` (2123) → `sigil/` (6 files, 46 tests)
- `edge.rs` (2075) → `edge/` (6 files, 210 tests)
- `safety.rs` (2062) → `safety/` (5 files, 78 tests)
- `sandbox_mod/core.rs` → `sandbox_core.rs` (rustfmt `core` crate conflict fix)

### Changed — Branding & Recipes

- "Agnostic Agentics Systems" → "Agnostic Agent System"
- API contract aligned with Agnostic v2026.3.17-1+
- Recipe updates: Agnostic `2026.3.17-2`, Nazar `2026.3.17`, SecureYeoman `2026.3.18`, SY Lite `2026.3.18`, SY Edge `2026.3.18`, Selah `2026.3.17` (MVP), Abaco `2026.3.18`, Rahd `2026.3.18`, Synapse `2026.3.18-1`, Tazama `2026.3.18`, Mneme `2026.3.18`
- Workspace Cargo.toml version: `2026.3.15` → `2026.3.17`

### Fixed — Security Audit (2 rounds, 0 remaining)

- **CRITICAL**: GPU `release_gpu()` used `store(total_memory)` — corrupted VRAM tracking under concurrent allocation. Fixed: tracks `(gpu_id, allocated_bytes)`, uses `fetch_add()` on release
- **CRITICAL**: Streaming `x-privacy-local` bypass — cloud providers received data during streaming. Fixed: pre-flight `check_local_providers()` validation before streaming
- **HIGH**: `select_providers_ordered()` Priority 2 only considered Ollama. Fixed: iterates all local providers
- **HIGH**: `Synapse` missing from `local_provider_types` array. Fixed: added
- **MEDIUM**: Heartbeat accepts NaN/Inf for GPU metrics. Fixed: `is_finite()` + range bounds
- **MEDIUM**: Heartbeat `loaded_models` unbounded (DoS vector). Fixed: cap 200 entries, 256 chars/name
- **MEDIUM**: GPU allocation `insert()` overwrites (memory leak on multi-allocation). Fixed: `entry().extend()`
- **MEDIUM**: Streaming privacy did double inference. Fixed: lightweight `check_local_providers()`
- Dead code in scoring, comment accuracy, serialization fallback — all fixed

## [2026.3.16-3] - 2026-03-17

### Added — Phase 16A Desktop Essentials & CI/CD Architecture

- **Phase 16A complete** — 9 desktop essential recipes (all new):
  - `foot.toml` (1.26.1) — Wayland-native terminal emulator, IME support, `.desktop` entry
  - `helix.toml` (25.07.1) — Rust modal text editor, ships default config + runtime grammars
  - `yazi.toml` (26.1.22) — Rust TUI file manager, optional rich preview deps
  - `fuzzel.toml` (1.14.1) — Wayland-native app launcher
  - `mako.toml` (1.10.0) — Notification daemon, systemd user service, Catppuccin-style config
  - `zathura.toml` (0.5.14) — Lightweight PDF/DJVU/PS viewer
  - `imv.toml` (5.0.1) — Wayland-native image viewer (HEIF/SVG/WebP)
  - `mpv.toml` (0.41.0) — Media player with Vulkan GPU-next, PipeWire audio, VA-API hwdec
  - `cliphist.toml` (0.7.0) — Go-based clipboard manager with systemd user service
- **kitty.toml** (0.46.1) — GPU-accelerated terminal emulator with kitten tools

### Changed — CI/CD Two-Tier Build Architecture

- **Two-tier release pipeline**: Slow base rootfs (Tier 1, cached) + fast userland releases (Tier 2)
  - Tier 1 (`selfhost-build.yml`): Builds toolchain + base rootfs from source, publishes `base-rootfs-latest` release asset. Runs rarely (manual or when base recipes change)
  - Tier 2 (`release.yml` → `build-iso.yml`): Pulls cached AGNOS base rootfs, overlays userland binaries, creates ISO. No Debian debootstrap needed for normal releases
- **`build-iso.sh`**: New `--base-rootfs PATH` option — accepts `.tar`, `.tar.zst`, `.tar.gz` AGNOS rootfs, bypasses Debian debootstrap entirely
- **`build-iso.yml`**: New `use_agnos_base` input — downloads `base-rootfs-latest` release, falls back to Debian debootstrap if unavailable
- **`selfhost-build.yml`**: Restructured into 3 stages (bootstrap toolchain → build base → build userland + ISO). Publishes base rootfs as persistent release asset. Reuses published toolchain if available. `force_rebuild` input to override cache
- **`publish-toolchain.yml`**: Added workspace cleanup + git safe.directory for self-hosted runners
- **Self-hosted runner fixes**: All self-hosted jobs now clean root-owned leftovers (`sudo rm -rf build/ output/`) and configure `git safe.directory` before checkout

### Changed — Toolchain & Recipes

- **Go toolchain**: 1.24.1 → 1.26.1 (`recipes/ai/go.toml`). Unblocks cliphist, Kitty, modern Go modules. Engineering backlog cleared
- Version bump: `2026.3.16-2` → `2026.3.16-3`
- Desktop recipes: 54 → 64. Total recipes: 270
- Roadmap: Phase 16A marked complete, beta criteria checkbox updated, engineering backlog cleared

## [2026.3.16-2] - 2026-03-16

### Added — Tarang & Jalwa MCP Tool Expansion

- **Tarang MCP tools expanded** (5 → 8): Added `tarang_fingerprint_index` (audio fingerprint indexing in vector store), `tarang_search_similar` (fingerprint-based similarity search), `tarang_describe` (AI content description via hoosh). MCP handlers with bridge to Tarang API + mock fallback
- **Jalwa MCP tools expanded** (5 → 8): Added `jalwa_queue` (list/enqueue/clear/shuffle play queue), `jalwa_library` (stats/scan/list media library), `jalwa_playlist` (list/create/add/remove/export playlists with M3U support). MCP handlers with bridge to Jalwa API + mock fallback
- **MCP tool manifest**: 106 → 122 built-in tools. Full schema definitions for all 16 new tools with input validation and required fields
- **Agnoshi intents** (6 new): `TarangFingerprintIndex`, `TarangSearchSimilar`, `TarangDescribe`, `JalwaQueue`, `JalwaLibrary`, `JalwaPlaylist` — NL commands like "fingerprint /path", "find similar to /path", "describe /path", "queue list", "library scan /dir", "playlist create MyList"
- **Agnoshi patterns** (6 new): Regex patterns for all new intents with full capture group support
- **Agnoshi translators**: Wired all new intents through `translate/tarang.rs` and `translate/jalwa.rs` with proper MCP call generation, permission levels, and descriptions

### Changed

- Version bump: `2026.3.15` → `2026.3.16-2`
- MCP test assertions updated: 106 → 122 tools
- Roadmap updated: MCP tool count, consumer app table (Tarang 8 tools, Jalwa 8 tools), recipe counts
- Code formatting: `cargo fmt` applied to all ai-shell interpreter files

## [2026.3.15] - 2026-03-16

### Added — Phase 15: Phylax Threat Detection Engine

- **phylax.rs** — New threat detection subsystem (`agent-runtime/src/phylax.rs`). Pure Rust scanning engine with no external AV dependencies
- **YARA-compatible rule engine** — Hex-pattern matching with `YaraRule` type, enable/disable per rule, multi-pattern support. 5 built-in rules: EICAR test, reverse shell, crypto miner, base64 dropper, /etc/shadow access
- **Shannon entropy analysis** — Detects ransomware patterns and encrypted payloads (configurable threshold, default 7.5)
- **File content inspection** — Magic byte detection (ELF, PE/Windows, suspicious shebangs), polyglot file detection (PDF-at-offset), embedded payload analysis
- **Scan modes** — On-demand, real-time (fanotify placeholder), scheduled, pre-install, pre-exec
- **Scan targets** — File, agent, package, and in-memory scanning
- **Aegis integration** — Configurable forwarding of findings to aegis for quarantine, with severity threshold filtering
- **Scan API endpoints** (5): `POST /v1/scan/file`, `POST /v1/scan/bytes`, `GET /v1/scan/status`, `GET /v1/scan/history`, `GET /v1/scan/rules`
- **MCP tools** (5): `phylax_scan`, `phylax_status`, `phylax_rules`, `phylax_findings`, `phylax_quarantine` — 106 total MCP tools
- **Agnoshi intents** (5): `phylax_scan`, `phylax_findings`, `phylax_history`, `phylax_status`, `phylax_rules` — NL commands like "scan /tmp/file for threats", "show threat findings"
- **65 tests** covering: YARA matching, entropy calculation, magic byte detection, rule management, scan history, stats, config, aegis integration, all built-in rules
- **Exports**: `PhylaxScanner`, `PhylaxConfig`, `PhylaxStats`, `YaraRule`, `ScanResult`, `ScanFinding`, `ScanTarget`, `ScanMode`, `FindingCategory`, `ThreatSeverity`

### Changed

- Version bump: `2026.3.14-1` → `2026.3.15`
- Roadmap updated: Phase 15A items 1-2 marked done
- README: Fixed subsystem count (17 → 18), added phylax and vansh to architecture tree, fixed Docker image and GitHub URLs

## [2026.3.14] - 2026-03-14

### Added — Consumer App Ecosystem Expansion

- **15 new MCP tool groups** (71 → 100 tools): Added tools for Synapse (7), BullShift (7), SecureYeoman (7), plus expanded all existing consumer projects from 5 to 7 tools each (Delta, Aequi, AGNOSTIC, Shruti, Tazama, Rasa, Mneme, Edge). Photis Nadi expanded to 8
- **Synapse MCP tools** (7): `synapse_models`, `synapse_serve`, `synapse_finetune`, `synapse_chat`, `synapse_status`, `synapse_benchmark`, `synapse_quantize`. Bridge: `SynapseBridge` → port 8080
- **BullShift MCP tools** (7): `bullshift_portfolio`, `bullshift_orders`, `bullshift_market`, `bullshift_alerts`, `bullshift_strategy`, `bullshift_accounts`, `bullshift_history`. Bridge: `BullShiftBridge` → port 8075
- **SecureYeoman MCP tools** (7): `yeoman_agents`, `yeoman_tasks`, `yeoman_tools`, `yeoman_integrations`, `yeoman_status`, `yeoman_logs`, `yeoman_workflows`. Bridge: `YeomanBridge` → port 18789
- **AGNOSTIC crew management** (5): `agnostic_run_crew`, `agnostic_crew_status`, `agnostic_list_presets`, `agnostic_list_definitions`, `agnostic_create_agent` — AAS (Agent-as-a-Service) crew orchestration
- **Expanded tools** for existing projects: `delta_branches`/`delta_review`, `aequi_invoices`/`aequi_reports`, `agnostic_coverage`/`agnostic_schedule`, `shruti_plugins`/`shruti_ai`, `tazama_media`/`tazama_subtitles`, `rasa_batch`/`rasa_templates`, `mneme_import`/`mneme_tags`, `photis_boards`/`photis_notes`, `edge_logs`/`edge_config`
- **Agnoshi intents**: All new tools have corresponding NL intent parsing (regex patterns + translators) in ai-shell
- **3 new consumer projects**: Tazama (AI video editor), Rasa (AI image editor), Mneme (AI knowledge base) — marketplace recipes, MCP tools, agnoshi intents all integrated. Awaiting first GitHub releases
- **Synapse recipe updated**: Status changed from stub to released (2026.3.14), asset pattern fixed to match actual naming
- **SecureYeoman Lite recipe**: `recipes/marketplace/secureyeoman-lite.toml` — standalone lightweight agent binary from same repo
- **aarch64 SD card image builder**: `scripts/build-iso-aarch64.sh` — full AGNOS system for Raspberry Pi 4/5 (Debian Trixie arm64, cross-compiled userland, RPi boot partition, 2 GB expandable image)
- **CI/CD ISO workflow**: `.github/workflows/build-iso.yml` — builds x86_64 ISO + aarch64 SD image, publishes as release assets
- **System requirements doc**: `docs/system-requirements.md` — minimum hardware for Server/Desktop/Edge profiles, "how far back" hardware floor guide
- **MCP tools reference**: `docs/development/mcp-tools-reference.md` — full reference for all 100 tools, intents, patterns, and integration guide
- **Hardware testing matrix**: Phase 13F in roadmap — QEMU x86_64 (done), RPi4 aarch64, Intel NUC, older desktop w/ touchscreen, QEMU aarch64
- **Consumer app validation matrix**: Phase 13G in roadmap — all 11 apps tracked with release/bundle test status

### Fixed — Engineering Backlog (H26-H29)

- **H26 (HIGH)**: Upgraded `reqwest` 0.11.27 → 0.12.28. Eliminates unmaintained `rustls-pemfile` 1.x (RUSTSEC-2025-0134). Zero breaking changes — all 6 crates compile clean. `cargo audit` now shows only 1 allowed warning (transitive `fxhash` via wasmtime)
- **H27/H28 (MEDIUM)**: Systemd units changed from `Type=notify` to `Type=simple` with `ExecStartPost` health check. `agent-runtime.service` polls `http://127.0.0.1:8090/v1/health`, `llm-gateway.service` polls `http://127.0.0.1:8088/v1/health` (5 retries, 1s apart). Fixes ISO boot failure where services failed to start without sd_notify
- **H29 (MEDIUM)**: SSRF protection in `HttpBridge::new()` — validates env var URLs reject `file://`, `ftp://`, cloud metadata IPs (`169.254.x.x`), and link-local addresses (`fe80:`, `fd00:`). Invalid URLs fall back to default localhost with warning log

### Fixed — Systemd Hardening & Build Profiles

- **Systemd**: `agnos-init.service` and `agnos-modules.service` now have security hardening (NoNewPrivileges, ProtectSystem=strict, ProtectHome, PrivateTmp, SystemCallFilter, etc.). Module loader retains CAP_SYS_MODULE. All 5 systemd units now consistently hardened
- **Build profile**: Added `release-edge` cargo profile (opt-level=s, fat LTO, strip, panic=abort) for size-optimized edge binaries. Build with `cargo build --profile release-edge`
- **H37**: Upgraded wasmtime 36 → 42 (WASI preview1→preview2 migration). Eliminates transitive `fxhash` unmaintained dep (RUSTSEC-2025-0057). `cargo audit` now reports 0 advisories, 0 warnings. Migrated `wasm_runtime.rs` to use `wasmtime_wasi::p1::WasiP1Ctx` and `build_p1()` builder
- **H36**: Feature-gated `desktop_environment` in agent-runtime behind `desktop` cargo feature (default on). Edge builds with `--no-default-features` exclude Wayland compositor, screen capture/recording handlers, and 19 screen tests. `ApiState` fields, handler module, route registration, and imports all conditionally compiled. Build edge binary: `cargo build --release --no-default-features -p agent_runtime`

### Changed

- Version bump: `2026.3.13` → `2026.3.14`
- Roadmap updated: 100 MCP tools, 252 recipes, 11 consumer apps, 13 handler modules
- Recipe count: 248 → 252 (tazama, rasa, mneme, secureyeoman-lite)

## [2026.3.13] - 2026-03-13

### Added — Bootable ISO & VM Testing

- **Bootable AGNOS ISO**: Rewrote `scripts/build-iso.sh` — debootstraps Debian Trixie base, installs AGNOS userland (musl static binaries), systemd units, init scripts, sysctl hardening, GRUB bootloader with 5 boot modes (normal, live, debug, serial console, recovery). Default credentials: `user`/`agnos`, `root`/`agnos`
- **Musl static linking**: ISO build now targets `x86_64-unknown-linux-musl` for fully static binaries — eliminates glibc version mismatches between build host and ISO rootfs
- **QEMU headless support**: Serial console boot mode, VNC mode, port forwarding for SSH (2222), daimon (18090), hoosh (18088). Works from SSH sessions without X/Wayland display
- **Incremental ISO rebuilds**: `--skip-build` (reuse binaries) and `--skip-debootstrap` (reuse rootfs) flags for faster iteration
- **SSH configuration**: sshd configured for TCP listening (Trixie defaults to socket-activated), password auth enabled

### Changed

- **Installation docs** (`docs/installation/README.md`): Added musl build requirements, full `build-iso.sh` usage, headless/serial/VNC QEMU modes, port forwarding table
- **Contributing docs** (`CONTRIBUTING.md`): Added ISO build + QEMU test to release checklist, new "Building the ISO" section with Arch Linux package list
- **Roadmap**: Marked "AGNOS boots from ISO" and "Enterprise features" as complete. Added H27/H28 (sd_notify for systemd services) to engineering backlog
- Added `output/` to `.gitignore`

### Known Issues

- `agent-runtime` and `llm-gateway` systemd services fail at boot — units use `Type=notify` but binaries don't implement `sd_notify`. Tracked as H27/H28 in engineering backlog

## [2026.3.12] - 2026-03-12

### Added — Shruti DAW Full AGNOS Integration

- **Argonaut service integration**: `shruti_service()` definition with PipeWire environment, optional auto-start (disabled by default). `enable_optional_service()` runtime method for user opt-in. `optional_services()` catalogue. Dependencies: `agent-runtime` + `aethersafha`. Health check: `ProcessAlive`. 5 tests
- **Aethersafha Wayland integration**: `ShrutiApp` struct with `ShrutiSurfaceConfig` (1400x900, PipeWire node routing, exclusive audio toggle). `launch()` sets Wayland env vars (`GDK_BACKEND`, `QT_QPA_PLATFORM`), PipeWire routing, window geometry hints, optional session file loading. Added to `DesktopApplications` with `open_shruti()` and `get_shruti()` methods. 5 tests
- **5 Shruti MCP tools**: `shruti_session`, `shruti_tracks`, `shruti_mixer`, `shruti_transport`, `shruti_export` — registered in MCP manifest (36 → 41 tools). `ShrutiBridge` proxies to Shruti API at `http://127.0.0.1:8091` with mock fallback. Input validation via `validate_enum_opt` on all action/format parameters. 17 tests (including HTTP dispatch)
- **Shruti agnoshi intents**: 5 `Intent` variants (`ShrutiSession`, `ShrutiTrack`, `ShrutiMixer`, `ShrutiTransport`, `ShrutiExport`). 5 NL regex patterns (`shruti session create`, `shruti add track`, `shruti mixer`, `shruti play/stop/seek`, `shruti export`). Wired translator dispatch to existing `translate/shruti.rs`. 14 tests (9 parse + 5 translate)

### Changed

- Version bump: `2026.3.11` → `2026.3.12`

## [2026.3.11] - 2026-03-11

### Added — Phase 14: Edge OS Profile (Complete)

- **Edge boot mode in argonaut** (14A-1): 4th boot mode (`Edge`) — skips compositor and shell, boots directly to daimon + edge agent. `SafeCommand` struct replaces shell string commands for dm-verity/LUKS operations. `validate_device_path()` enforces `/dev/` prefix and safe character set
- **Edge seccomp profile** (14D-2): Client-only networking — `bind`, `listen`, `accept4` removed from edge syscall allowlist. Edge agents connect to parent but cannot accept inbound connections. 7 new edge-specific tests
- **Edge fleet management in daimon** (14E-1): `EdgeFleetManager` with node registry, health tracking, task routing, peer discovery, OTA updates. `NodeNotOnline` error variant distinguishes offline from decommissioned nodes. Peer address validation (`host:port` format, 256 peer limit). Certificate pin validation (64 hex char SHA-256). 37 tests
- **Edge HTTP API**: `/v1/edge/*` endpoints — fleet CRUD, node registration, health, task deployment, OTA updates. Input length validation (255 chars fields, 2048 URLs). Sanitized error responses (no user-supplied IDs in "not found" messages)
- **5 Edge MCP tools** (14E-3): `edge_list`, `edge_deploy`, `edge_update`, `edge_health`, `edge_decommission` — registered in MCP manifest (31 → 36 tools). Read/write lock optimization for per-node vs fleet-wide health queries
- **Edge agnoshi intents** (14E-2): `list edge nodes`, `deploy to edge`, `update edge node`, `edge health`, `decommission edge node`. Updated regex prevents false matches (e.g. "update status" no longer parsed as edge update). 14 new tests
- **Edge Docker container** (14C-4): `docker/Dockerfile.edge` — multi-stage build with `rust:1.86-alpine3.21` builder + `alpine:3.21` runtime. Static musl binary, tini PID 1, UID/GID 900:900, 35.5 MB image. Health check on port 8090
- **SecureYeoman Edge IoT recipe**: `recipes/edge/secureyeoman-edge.toml` — Go static binary (~6.5 MB) for constrained hardware. Zero runtime deps, edge seccomp, sysvinit init script, OTA with rollback, conservative resource limits (32 MB RAM, 2 concurrent tasks)
- **29 edge recipes**: Minimal package set for edge rootfs (~49 MB target)

### Security — Phase 14 Audit Fixes

- **CRITICAL**: Shell command injection in argonaut dm-verity/LUKS — replaced `format!()` shell strings with `SafeCommand` struct (binary + args vector)
- **HIGH**: `verify_update_signature` stub logged at `info!` → `warn!`, rejects decommissioned nodes
- **HIGH**: `set_parent_cert_pin` now validates 64 hex character SHA-256 format
- **HIGH**: `discover_peers` validates `host:port` format, caps at 256 peers
- **HIGH**: Edge HTTP handlers sanitize error responses — no user-supplied data in error messages

### Fixed — Engineering Backlog (13 items)

- **Tarball symlink path traversal** (`local_registry.rs`): Reject symlink/hardlink entries in tarballs, verify resolved path stays within extraction directory
- **Agent ID authorization** (`handlers/memory.rs`): Memory endpoints now require agent to be registered — prevents unauthorized cross-agent access via path parameter manipulation
- **Memory store per-agent key limit** (`state.rs`): Cap at 1,000 keys per agent to prevent memory exhaustion attacks
- **Prompt injection Unicode bypass** (`safety.rs`): Strip zero-width characters (U+200B-U+200F, U+202A-U+202E, U+2060-U+2064, U+FEFF, variation selectors) before pattern matching
- **XWayland surface ID leakage** (`compositor.rs`, `screen_capture.rs`): Remove surface UUIDs from error Display strings
- **CGroup blocking I/O** (`supervisor.rs`): Wrap cgroup filesystem ops in `spawn_blocking` with 5-second timeout
- **Temperature/top_p clamping** (`llm-gateway/http.rs`): Clamp temperature to [0.0, 2.0] and top_p to [0.0, 1.0] at API boundary
- **Audit buffer pagination** (`handlers/audit.rs`): Replace unchecked slice indexing with iterator-based `skip().take()`, cap at 1000 per page
- **Vector search clone elimination** (`vector_store.rs`): Search results return id/metadata/content/created_at directly instead of cloning full VectorEntry (eliminates embedding vector copies)
- **Cache TTL per-request** (`llm-gateway/cache.rs`): Added `set_with_ttl()` for per-request cache duration alongside existing global TTL
- **Desktop SIGHUP handler** (`desktop-environment/main.rs`): Handle SIGHUP for config reload in main event loop
- **Audit chain persistence** (`agnos-common/audit.rs`): Added `save_to_file()`/`load_from_file()` with atomic writes and integrity verification on load
- **HTTP benchmarks** (`benches/runtime_benchmarks.rs`): Added criterion benchmarks for health check, agent list, memory set/get endpoints

### Refactored — H23: Split Monolithic Files

- **`mcp_server.rs`** (4,452 → 12 files): Split into `mcp_server/mod.rs` + `types.rs`, `helpers.rs`, `manifest.rs`, `handlers/{mod,agnos,agnostic,delta,edge,photis,aequi}.rs`, `tests.rs`
- **`supervisor.rs`** (3,609 → 10 files): Split into `supervisor/mod.rs` + `cgroup.rs`, `circuit_breaker.rs`, `health_check.rs`, `output_capture.rs`, `proc_utils.rs`, `recovery.rs`, `resource_monitor.rs`, `resource_quota.rs`, `tests.rs`
- **`wayland.rs`** (3,996 → 7 files): Split into `wayland/mod.rs` + `types.rs`, `protocol.rs`, `server.rs`, `popups.rs`, `stub.rs`, `tests.rs`
- **`main.rs`** (920 → 42 lines + 8 modules): Extracted `cli.rs`, `daemon_config.rs`, `health.rs`, `commands/{mod,daemon,service,package,agent}.rs`

### Refactored — H25: Replace String Matching with Enums

- **`resource_forecast.rs`**: `MetricKind` enum replaces `&str` in `trend()` method — eliminates unknown metric fallback, uses `stability_threshold()` method
- **`learning.rs`**: `BehaviorMetric` enum (5 variants) replaces string-based metric names — `metric_value()` returns `f64` (infallible), `mean()`/`stddev()`/`is_anomalous()` use enum parameter
- **`tool_analysis.rs`**: `FromStr` impl for `FindingSeverity` with aliases (MED→Medium, CRIT→Critical)
- **`takumi.rs`**: `FromStr` impl for `HardeningFlag` — `from_str_loose()` now delegates to standard trait
- **`handlers/screen_capture.rs`**: `parse_format()` and `parse_target_kind()` deduplicate inline string matching
- **`handlers/rag.rs`**: `parse_knowledge_source()` consolidates two duplicate match blocks

### Documentation Audit

- Renamed 5 ALL_CAPS doc files to lowercase kebab-case: `architecture.md`, `agent-runtime.md`, `desktop-environment.md`, `troubleshooting.md`, `agnostic-integration.md`
- Deleted 3 outdated files: `docs/DOCUMENTATION_CLEANUP.md`, `docs/development/phase67-guide.md`, `docs/development/security-testing.md`
- Merged `security-testing.md` content into `docs/development/testing.md` (fuzzing, manual testing, security tools, penetration checklist)
- Trimmed overlap between `SECURITY.md` (policy) and `docs/security/security-guide.md` (technical) — each now has a single responsibility with cross-links
- Updated `README.md`: pre-beta status, 8997+ tests, ~84% coverage, stripped emojis from headers
- Updated `docs/agent-runtime.md`: 3638 lib tests, 41 MCP tools, added 7 new modules, consumer integration table
- Fixed cross-references across 8 files (SUPPORT.md, agent-development.md, kernel-guide.md, architecture.md, desktop-environment.md, troubleshooting.md, agnostic-integration.md, README.md)

## [2026.3.10] - 2026-03-10

### Added — Consumer API Improvements (5 features, 13 new tests)

- **External MCP tool registration** (`POST /v1/mcp/tools`, `DELETE /v1/mcp/tools/:name`): Consumers can register external MCP tools with a callback URL for dispatch. Built-in tool names are protected from collision. External tools appear in `GET /v1/mcp/tools` manifest alongside built-in tools. Tool calls to external tools are proxied via HTTP POST to the callback URL (5 tests)
- **Sandbox profile CRUD** (`GET/PUT/DELETE /v1/sandbox/profiles/custom/:name`, `GET /v1/sandbox/profiles/custom`): Create, update, list, and delete custom sandbox profiles at runtime. Complements existing predefined preset profiles (2 tests)
- **Event publish sender resolution**: `POST /v1/events/publish` now resolves the `sender` field against the agent registry (matching by name). Previously the sender string was silently discarded and replaced with a random AgentId. Response now echoes `sender` and `sender_id` (2 tests)
- **Batch deregister** (`POST /v1/agents/deregister/batch`): Deregister multiple agents by `source` metadata field or explicit UUID list. Simplifies cleanup when a consumer service shuts down (3 tests)
- **Client-specified agent IDs**: `RegisterAgentRequest` now accepts an optional `id` field. If provided and not already taken, the UUID is preserved; otherwise a new one is generated. Works in both single register (`POST /v1/agents/register`) and batch register (`POST /v1/agents/register/batch`) (3 tests, includes conflict detection)
- **`AgentId::from_uuid()`**: New constructor on `agnos-common::AgentId` for wrapping existing UUIDs
- **Service discovery** (`GET /v1/discover`): Advertises new endpoints (`agents_deregister_batch`, `mcp_tools_register`, `sandbox_profiles_custom`)

### Added — Phase 13A: Self-Hosting Validation Infrastructure (4/4 infra items complete)

- **`scripts/qemu-boot-test.sh`**: QEMU boot validation — boots AGNOS ISO with UEFI/BIOS, runs smoke tests via serial console (kernel, init, filesystems, argonaut, daimon, hoosh, ark, agnsh, networking, security), detects kernel panics and mount failures, optional `--selfhost` flag for toolchain readiness
- **`scripts/selfhost-validate.sh`**: 4-phase self-hosting validation — toolchain (C/C++/Rust compile, static/shared libs, hardening flags), kernel (module compilation, AGNOS custom modules), userland (`cargo build --release` of all 6 crates), packages (ark-build.sh pipeline, recipe validation, tier-0 package builds). Supports `--quick` and `--phase` selection
- **`.github/workflows/selfhost-validation.yml`**: CI workflow — weekly scheduled + manual dispatch, 7 jobs (ISO build, QEMU boot, toolchain/kernel/userland/package validation, summary), artifact upload, GitHub step summary with pass/fail table
- **`agent-runtime/src/selfhost.rs`**: Rust validation module (38 tests) — `SelfHostValidator` with configurable `SelfHostConfig`, recipe discovery with lightweight TOML parsing, dependency closure checking (including virtual packages), system checks (binary lookup, pkg-config, disk space, memory), full serde JSON support for dashboard/API reporting
- **Makefile**: Added `selfhost-validate`, `selfhost-validate-quick`, `qemu-boot-test` targets

### Added — Code Audit: Installer Completion (agnova — 11 new tests, 99 total)

- **`plan_mount_ops()`**: Mount target partitions in correct order (root first, then by depth), swap activation via `swapon`, LUKS mapper support
- **`plan_install_base_ops()`**: Deploy AGNOS base system — creates FHS directory hierarchy, extracts base tarball (zstd), ark-install.sh fallback
- **`plan_install_packages_ops()`**: Install mode-specific packages via `ark install --root`, supports base/mode/extra package sets
- **`plan_security_ops()`**: Security hardening — nftables default-deny firewall, IMA measurement policy, sysctl kernel hardening (kptr_restrict, dmesg_restrict, rp_filter, etc.)
- **`plan_first_boot_ops()`**: Configure argonaut services per install mode — Server (daimon, hoosh, aegis), Desktop (+aethersafha), Minimal (networking only), first-boot marker file
- **`plan_cleanup_ops()`**: Post-install cleanup — sync, reverse-depth unmount, swap deactivation, LUKS close
- **Bootloader fixes**: UEFI/BIOS auto-detection (`is_uefi_system()`), GRUB BIOS support (`--target=i386-pc`), parameterized kernel version (no more hardcoded `6.6.72`), systemd-boot entry files (`loader.conf`, `agnos.conf`, `agnos-rescue.conf`)
- **`partition_device()` helper**: Deduplicated nvme/mmcblk partition path logic across 3 methods
- **`full_execution_plan()`**: Now covers all 13 phases (was 7)

### Changed — Code Audit: Performance & Quality Improvements

- **`ai-shell/interpreter/parse.rs`**: Eliminated per-call `to_lowercase().to_string()` allocation — now uses `&str` references throughout parse path
- **`agent-runtime/federation.rs`**: Single-pass node status counting in `stats()` (was 3× O(n)), reduced double-clone in `FederationCluster::new()`
- **`agent-runtime/http_api/types.rs`**: Added `error_response()`, `bad_request()`, `not_found()`, `conflict()`, `internal_error()` helpers — used in agents.rs handlers
- **`desktop-environment/plugin_host.rs`**: Expanded base seccomp syscall whitelist from 7 to 18 syscalls — added epoll, futex, clock_gettime, mprotect, sigaltstack, rt_sigaction, rt_sigprocmask (required for async Rust runtimes)
- **`agent-runtime/mcp_server.rs`**: Fixed Delta bridge response normalization (bare array → `{repositories:[...]}`) and DeltaBridge HTTP client now uses connect/read timeouts

### Added — Phase 13E: Python Runtime Management (36 tests)

- **`agent-runtime/src/python_runtime.rs`**: Python runtime manager — `PythonRuntimeManager` for version discovery (scans `/usr/bin/python3.*`), `.python-version` file resolution (walks directory tree, matching pyenv behavior), environment variable override (`AGNOS_PYTHON_VERSION`), virtual environment CRUD with per-agent isolation, `generate_shim_script()` for `/usr/bin/python3` routing, `generate_pip_wrapper()` with cache and index config
- **Pip proxy**: `PipProxyConfig` with package cache, audit trail (`PipInstallRecord`), blocked package list, hash verification requirements, custom index URL support
- **Free-threaded Python**: First-class support for Python 3.13t (`python3.13t` binary, `lib/python3.13t/` path, `--disable-gil` flag)
- **Known versions**: 3.12, 3.13, 3.13t (free-threaded), 3.14

### Added — Phase 13C: Community & Documentation (3/7 complete)

- **`docs/installation/README.md`**: Comprehensive installation guide — bare metal ISO install (agnova), QEMU/KVM virtual machine setup, Docker container quickstart, build from source, post-install configuration (LLM providers, marketplace, desktop, hardening), troubleshooting
- **`docs/development/kernel-guide.md`**: Kernel development guide — building the AGNOS kernel, writing custom kernel modules (template, standalone + integrated build), kernel configuration (agnos_defconfig), patching workflow, agnosys Rust wrappers for 16 kernel interfaces, security/coding standards, review checklist
- **`.github/ISSUE_TEMPLATE/security_vulnerability.md`**: Security vulnerability report template — severity levels, affected components, PoC section, private reporting guidance
- **`.github/ISSUE_TEMPLATE/config.yml`**: Issue template chooser config — disables blank issues, links to private security reporting and docs
- **`.github/ISSUE_TEMPLATE/feature_request.md`**: Updated — component list and phase references now reflect current project state (13A-13E, all named subsystems)

### Added — Phase 13E: AI-Integrated WebView (28 tests)

- **`agent-runtime/src/webview.rs`**: AI-integrated WebView module — `WebViewManager` for lifecycle management (create, navigate, close, list), hoosh LLM bridge (JavaScript injection for summarize/extract/ask/translate/form-fill/alt-text), `agnos://` custom protocol, per-agent permission model (domain allowlist, instance limits, feature grants, expiry), IPC message queue, navigation history, CSP enforcement, external navigation blocking (localhost-only by default)
- Security: sandboxed by default, no external navigation unless explicitly enabled, agent-scoped permissions with domain allowlists, JavaScript eval requires explicit grant

### Added — Phase 13E: AGNOS Base Docker Images

- **`docker/Dockerfile.agnos-base`**: Multi-stage AGNOS base container — Stage 1 bootstraps rootfs from .ark packages (with Debian fallback), Stage 2 creates scratch-based minimal image, Stage 3 adds daimon+hoosh runtime. Replaces `debian:bookworm-slim` as the base for all AGNOS containers
- **`scripts/ark-install.sh`**: Package installer for container/chroot environments — installs .ark packages into target rootfs, handles both wrapped (data.tar.gz inside) and flat .ark formats, maintains installed package database at `/var/lib/agnos/ark/installed/`

### Added — Phase 13B: Hardware Support (8/8 complete)

- **`recipes/desktop/nvidia-driver.toml`**: NVIDIA proprietary GPU driver (570.133.07) — kernel modules, userspace libs, Vulkan ICD, nvidia-smi, modprobe config with DRM modesetting for Wayland
- **`recipes/desktop/mesa.toml`**: Added `nouveau` to gallium-drivers and vulkan-drivers — NVIDIA open-source GPU support alongside existing AMD radeonsi and Intel iris
- **`recipes/desktop/bluez.toml`**: BlueZ Bluetooth stack (5.82) — bluetoothd daemon, BLE + mesh support, argonaut service unit, default config
- **`recipes/desktop/bolt.toml`**: Thunderbolt 3/4 device manager (0.9.8) — boltd daemon, polkit integration, udev rules, argonaut service unit
- **`recipes/desktop/cups.toml`**: CUPS printing system (2.4.12) — cupsd, localhost-only default, PAM auth, argonaut service unit (optional package)
- **`recipes/base/linux-firmware.toml`**: WiFi/GPU/Bluetooth firmware blobs (already existed)

### Added — Phase 13D: Consumer App Integration (6/6 complete)

#### Delta Code Hosting (5 MCP tools, 5 agnoshi intents, 28 tests)

- **MCP tools** (`mcp_server.rs`): `delta_create_repository`, `delta_list_repositories`, `delta_pull_request`, `delta_push`, `delta_ci_status` — with DeltaBridge (port 8070) and mock fallbacks (12 tests)
- **Agnoshi intents** (`ai-shell/`): `DeltaCreateRepo`, `DeltaListRepos`, `DeltaPr`, `DeltaPush`, `DeltaCiStatus` — regex patterns, parse logic, MCP bridge translations (16 tests)
- **`translate/delta.rs`**: New translation module for Delta shell commands

#### Aequi Accounting (5 MCP tools, 12 tests)

- **MCP tools** (`mcp_server.rs`): `aequi_estimate_quarterly_tax`, `aequi_schedule_c_preview`, `aequi_import_bank_statement`, `aequi_account_balances`, `aequi_list_receipts` — with AequiBridge (port 8060) and mock fallbacks
- Agnoshi intents for Aequi already existed; now connected end-to-end via MCP handlers

#### AGNOSTIC QA Platform (5 MCP tools, 5 agnoshi intents, 26 tests)

- **MCP tools** (`mcp_server.rs`): `agnostic_run_suite`, `agnostic_test_status`, `agnostic_test_report`, `agnostic_list_suites`, `agnostic_agent_status` — with AgnosticBridge (port 8000) and mock fallbacks (13 tests)
- **Agnoshi intents** (`ai-shell/`): `AgnosticRunSuite`, `AgnosticTestStatus`, `AgnosticTestReport`, `AgnosticListSuites`, `AgnosticAgentStatus` — regex patterns, parse logic, MCP bridge translations (13 tests)
- **`translate/agnostic.rs`**: New translation module for Agnostic shell commands
- **`recipes/marketplace/agnostic.toml`**: Updated status from "STUB" to "Ready"

### Added — CI Workflow Updates

- **`marketplace-publish.yml`**: Added Delta and Aequi to app choices and matrix (now 7 apps total)
- **`selfhost-validation.yml`**: New CI workflow for self-hosting validation (weekly + manual dispatch)

### Changed — Release Pipeline

- **`release.yml`**: Updated release naming from "Alpha" to "Pre-Beta", Docker tags from `alpha` to `pre-beta`

### Changed — MCP Tool Manifest

- MCP tools expanded from 16 to 31 (10 AGNOS core + 5 Aequi + 5 Agnostic + 5 Delta + 6 Photis)
- All consumer apps now have full MCP tool coverage with HTTP bridge + mock fallback pattern
- Test count: agent-runtime 3144+ (was 3027), ai-shell 1472 (was 1132)

### Fixed — Docker Entrypoint

- **`docker/entrypoint.sh`**: Increased default virtual memory ulimit from 2GB to 8GB — previous limit caused crashes with large LLM models and multi-agent workloads
- All three ulimits (virtual memory, file descriptors, max processes) are now configurable via environment variables: `AGNOS_ULIMIT_VMEM`, `AGNOS_ULIMIT_NOFILE`, `AGNOS_ULIMIT_NPROC`
- Set `AGNOS_ULIMIT_VMEM=unlimited` to disable the virtual memory cap entirely

### Fixed — CI Pipeline

- **`.github/workflows/base-system.yml`**: Replaced broken full-build CI (all 108 packages failed because LFS bootstrap requires ordered builds, not parallel) with recipe validation CI
- **`scripts/ark-validate-recipes.sh`**: New script validates recipe format, required fields, and dependency closure across all recipes. 0 errors on 108 recipes
- CI now validates recipes on every push, full LFS bootstrap is manual-trigger only (takes hours)
- Fixed flaky `test_llama_cpp_infer_stream_channel_sends_error` — added timeout + graceful channel-closed handling

### Added — Batch Heartbeat Endpoint

- **`POST /v1/agents/heartbeat/batch`**: New endpoint for sending heartbeats for multiple agents in a single request (max 100). Returns per-agent results with `ok`/`not_found` status. Designed for SecureYeoman to keep its agent fleet alive efficiently
- Updated `/v1/discover` to advertise the new endpoint
- 4 new tests: batch heartbeat, empty batch, not-found agents, mixed results
- Updated `docs/AGENT_RUNTIME.md` and `docs/api/README.md` with handshake/events endpoint tables

### Added — Phase 11: Desktop, Networking & AI/ML Stack (84 recipes)

- **11A — Graphics Stack** (17 recipes in `recipes/desktop/`): wayland, wayland-protocols, mesa, libdrm, libinput, libxkbcommon, vulkan-headers, vulkan-loader, libepoxy, pixman, cairo, pango, harfbuzz, fontconfig, xwayland, wlroots, fribidi
- **11B — Audio Stack** (5 recipes in `recipes/desktop/`): alsa-lib, alsa-utils, pipewire, wireplumber, libsndfile
- **11C — Networking** (9 recipes in `recipes/network/`): wget, openssh, dhcpcd, wpa-supplicant, iw, networkmanager, rsync, ca-certificates, libnl
- **11D — Desktop Support Libs** (16 recipes in `recipes/desktop/`): glib, gobject-introspection, gtk4, libnotify, json-glib, polkit, elogind, udisks, upower, gstreamer, graphene, gdk-pixbuf, dbus + helpers (pcre2, linux-pam, libjpeg-turbo, libtiff, eudev, libatasmart, libblockdev, duktape, lua)
- **11E — AI/ML Infrastructure** (20 recipes in `recipes/ai/`): nvidia-cuda-toolkit, rocm, openblas, lapack, llama-cpp, ollama, onnxruntime, vllm, python-numpy, python-scipy, python-pandas, python-pytorch, python-transformers, python-safetensors, nccl, podman, crun, jupyter-server, vulkan-compute-tools, huggingface-hub-cli
- **Leaf dependencies** (17 recipes): libevdev, mtdev, flac, libogg, libvorbis, yajl, go, conmon, cni-plugins, slirp4netns, llvm + others
- **`scripts/ark-validate-recipes.sh`**: Fixed to resolve dependencies across all recipe directories (not just the one being validated)

### Security — Audit Rounds 11-15 (Critical/High Focus)

#### Round 11: HTTP API Hardening
- **audit.rs**: Added pagination (offset/limit) with `AUDIT_LIST_MAX_LIMIT=1000` — prevents DoS via unbounded list requests
- **marketplace.rs**: Capped search results to 100 (`MARKETPLACE_SEARCH_MAX_RESULTS`) — prevents memory exhaustion
- **marketplace.rs** + **rag.rs**: Redacted filesystem error details in path validation — prevents information disclosure
- **dashboard.rs**: Added bounds on agents list (max 500) and metadata entries (max 50) — prevents memory exhaustion
- **system_update.rs**: Strengthened URL validation — proper host extraction rejects userinfo (`@`), ports, and subdomain tricks

#### Round 12: Crypto & Credential Security
- **accounting.rs**: Changed `+=` to `saturating_add()` for token counters — prevents u32 overflow that could reset rate-limiting
- **providers.rs**: Moved Google API key from URL query parameter to `x-goog-api-key` header (3 endpoints) — prevents credential leakage in logs/caches
- **luks.rs**: Removed args from error messages (3 functions) — prevents key material leakage in error logs
- **cache.rs**: Upgraded cache key from 64-bit to 128-bit (dual SipHash) — makes birthday collision attacks infeasible

#### Round 13: Injection Prevention
- **misc.rs**: Added shell metacharacter validation for pipeline stages — blocks command injection via `;`, `&`, `` ` ``, `$()`, etc.
- **remote_client.rs**: Added `validate_path_segment()` for package names/versions — blocks SSRF via path traversal (`../`, `\`, null bytes)
- **network.rs**: Added `validate_target()` for network tool targets — blocks shell injection via semicolons, pipes, backticks in scan targets

#### Round 14: Auth & Validation
- **federation.rs**: Added node_id format validation (alphanumeric + hyphens/underscores only) and name length validation — prevents malicious node registration
- **luks.rs**: Added minimum passphrase length (8 chars) — prevents weak passphrases

#### Round 15: Test Coverage for Security Fixes
- Added 28 new tests across 7 files covering all security fixes above:
  - Pipeline injection (4 tests), network target validation (11 tests)
  - Path traversal validation (1 test), token overflow saturation (1 test)
  - Audit pagination (1 test), dashboard bounds (1 test), SSRF URL rejection (1 test)
  - Federation node validation (3 tests), LUKS passphrase length (3 tests)

### Fixed — CI/CD Pipeline

- **`release.yml`**: Increased `runtime-images` timeout from 15→60 minutes — python3.13t compiles CPython from source and needs more time
- **`release.yml`**: Changed `create-release` artifact download from unfiltered (all artifacts) to `pattern: agnos-linux-*` — prevents download failures when unrelated jobs (fuzzing, CIS) have no artifacts
- **`marketplace-publish.yml`**: Same fix — filtered artifact download to `pattern: marketplace-*`
- **`browser-ark.yml`**: Same fix — filtered artifact download to `pattern: ark-*`
- **`Dockerfile.rust`**: Removed `cargo install cargo-watch` — slow to compile, unnecessary in base image
- **`Dockerfile.python3.13t`**: Removed — free-threaded Python 3.13 is experimental, no official Docker image, pydantic-core and other key packages lack pre-built wheels (require Rust/maturin to compile from source). Standard Python 3.13 covers all current use cases
- **Marketplace recipes**: Added missing `[security]` sections to 5 recipes (agnostic, bullshift, photisnadi, secureyeoman, synapse)
- **`ark-validate-recipes.sh`**: Skip `url`/`sha256` checks for `local = true` recipes (marketplace apps use local builds)

### Fixed — Docker Base Images

- **`Dockerfile.node`**: Added `unzip` to apt-get install — required by Bun installer script
- **`Dockerfile.python3.13t`**: Removed (see CI/CD section above)

### Added — Delta Consumer Integration

- **`recipes/marketplace/delta.toml`**: Marketplace recipe for Delta code hosting platform (Rust binary, port 8070, systemd service)
- Updated roadmap with Delta AGNOS-side integration items (mela listing, agnoshi intent, daimon health)

### Security — Audit Rounds 1-10

#### Rounds 6-10: API robustness, test coverage, cross-crate security

- **luks.rs**: Fixed partial `getrandom()` read — now loops until buffer is fully filled (prevents weak crypto keys on signal interruption)
- **rag.rs**: Added input size validation — max 1MB for ingest text, max 10KB for queries
- **vectors.rs**: Added bounds — max 1000 vectors per insert, max 100 for top_k search
- **memory.rs**: Added value size check — max 1MB serialized
- **history.rs**: Set 0600 permissions on shell history file to prevent credential leaks
- **remote_client.rs**: Added tests for `url_encode()` function
- **clippy**: Fixed 4 derivable Default impls (delegation, federation, service_mesh, vector_rest)

#### Rounds 1-5: Input validation, dependency completeness, consistency

- **agnova.rs**: Added input validation for partition labels (alphanumeric, hyphens, underscores only, max 36 chars)
- **agnova.rs**: Added validation that only the last partition may use fill-remaining (size_mb = None)
- **agnova.rs**: Added full_name validation (rejects shell metacharacters and passwd field separators)
- **agnova.rs**: Added group name validation (1-32 chars, lowercase alphanumeric plus _ and -)
- **agnova.rs**: Fixed empty-partitions panic in `plan_encryption_ops()` (was `len() - 1` underflow)
- **agnova.rs**: Fixed spurious quotes in parted label arg (was `format!("\"{}\"")`, now `part.label.clone()`)
- **ark.rs**: `TransactionLog::fail()` now checks state — only transitions from InProgress (prevents failing committed/rolled-back transactions)
- **remote_client.rs**: Added URL percent-encoding for marketplace search query/category parameters
- **state.rs**: Replaced `expect()` panics in marketplace registry init with graceful `in_memory()` fallback
- **local_registry.rs**: Added `LocalRegistry::in_memory()` constructor for fallback scenarios

### Added — Missing Dependency Recipes (20 packages)

- **`libcap-ng.toml`** (0.8.5), **`libmnl.toml`** (1.0.5), **`libnftnl.toml`** (1.2.8) — netfilter deps
- **`nettle.toml`** (3.10.1), **`libtasn1.toml`** (4.19.0), **`libunistring.toml`** (1.3) — GnuTLS deps
- **`libgcrypt.toml`** (1.11.0), **`libgpg-error.toml`** (1.51), **`libassuan.toml`** (3.0.2), **`libksba.toml`** (1.6.7), **`npth.toml`** (1.8) — GnuPG deps
- **`json-c.toml`** (0.18), **`libargon2.toml`** (20190702), **`lvm2.toml`** (2.03.28), **`libaio.toml`** (0.3.113) — cryptsetup deps
- **`libarchive.toml`** (3.7.7) — CMake dep
- **`curl.toml`** (8.12.1), **`libnghttp2.toml`** (1.64.0) — Rust/network deps
- **`freetype.toml`** (2.13.3), **`libpng.toml`** (1.6.44) — GRUB/desktop deps
- **`autoconf.toml`**, **`automake.toml`**: Added standard hardening flags (were empty)

### Added — Phase 12D: Build Reproducibility & CI

- **`Dockerfile.takumi`**: Clean-room builder container (Debian Bookworm), all LFS/BLFS build deps, non-root builder user, deterministic env (SOURCE_DATE_EPOCH, path stripping)
- **`.github/workflows/base-system.yml`**: Nightly CI pipeline — builds takumi container, builds all 88 base recipes (7 parallel groups), generates SBOM, boots ISO in QEMU with UEFI
- **`configs/ark-registry.toml`**: Package registry config — URL, mirrors, signing policy, package DB paths, transaction log, build defaults, source priorities
- **`scripts/ark-build.sh`**: Added SOURCE_DATE_EPOCH auto-detection from git, CFLAGS_DETERMINISTIC for reproducible debug info
- QEMU boot test: 60s timeout, checks for GRUB menu and login prompt, uploads boot log as artifact

### Added — Phase 12A: Argonaut Real Init (61 new tests, 117 total)

- **Runlevel system**: 5 runlevels (Emergency/Rescue/Console/Graphical/Container) with BootMode mapping and runtime switching
- **Service targets**: 4 default targets (basic/network/agnos-core/graphical) with runlevel-aware activation and requires/wants semantics
- **Shutdown orchestration**: `ShutdownPlan` with ordered steps (wall message → notify agents → stop services → sync → unmount → swap off → close LUKS → kernel action), supports Poweroff/Reboot/Halt/Kexec
- **Runlevel switching**: `RunlevelSwitchPlan` computes services to start/stop when transitioning between runlevels at runtime
- **Health tracking**: `HealthTracker` with consecutive failure counting, configurable thresholds, per-service reset
- **Process management**: `ProcessSpec` from service definitions, stdout/stderr log paths, uid/gid support
- **Emergency shell**: `EmergencyShellConfig` with agnoshi shell, banner message, auto-detection of required boot failures
- **Crash handling**: `CrashAction` with exponential backoff (1s→30s cap), restart limit (5), policy-aware (Always/OnFailure/Never)
- **Boot execution plan**: Ordered `(service, ProcessSpec)` pairs from dependency resolution
- **Service event audit**: `ServiceEvent` with 13 event types for lifecycle tracking

### Added — Phase 12B: Ark Package Manager Execution (25 new tests, 47 total)

- **Transaction log**: Begin/commit/rollback/fail lifecycle, per-operation status tracking, sequential IDs, user attribution, recent() query
- **Package database**: Register/unregister entries, file manifest tracking, owner-of lookup, integrity checking, source filtering, total size calculation
- **Dependency resolution**: Topological sort with circular dependency detection for install ordering
- **Execution result types**: `StepResult` and `PlanExecutionResult` for tracking plan execution outcomes

### Added — Phase 12C: Agnova Installer Execution (25 new tests, 80 total)

- **System operations**: 6 operation types (Command, WriteFile, MakeDir, Symlink, Mount, Unmount) as execution descriptors
- **Disk partitioning plan**: GPT/MBR creation via parted, partition creation with labels, ESP/boot/LVM/RAID flags
- **Filesystem formatting plan**: mkfs.ext4/btrfs/xfs/vfat/mkswap with labels, NVMe partition naming support
- **LUKS encryption plan**: cryptsetup luksFormat with LUKS2, AES-XTS-plain64, SHA-512, auto-open
- **Bootloader plan**: GRUB2 (grub-install + grub.cfg with rescue entry) and systemd-boot (bootctl install)
- **User creation plan**: useradd with groups, SSH authorized_keys, sudo/wheel group
- **Network config plan**: /etc/hostname, /etc/hosts, /etc/resolv.conf generation
- **Locale/timezone plan**: locale.conf, timezone symlink, machine-id, fstab generation
- **ISO generation**: `IsoConfig` with xorriso command builder, UEFI/BIOS boot, zstd squashfs
- **Full execution plan**: 7 ordered phases, `total_ops_count()` for progress estimation

### Added — Phase 10G: Kernel & Bootloader (`recipes/base/`, 5 packages)

- **`linux.toml`**: Linux 6.6.72 LTS — AGNOS kernel build, custom modules, agnos_defconfig
- **`grub.toml`**: GRUB 2.12 — UEFI bootloader, AGNOS defaults, EFI platform
- **`dracut.toml`**: Dracut 105 — initramfs generator, zstd compression, hostonly mode
- **`linux-firmware.toml`**: Linux firmware 20250311 — WiFi/GPU/Bluetooth firmware blobs
- **`cpio.toml`**: GNU Cpio 2.15 — archive utility (dracut dependency)
- Kernel signing (Secure Boot with AGNOS key) is a Phase 12 integration item

### Added — Phase 10F: Build Tools & Languages (`recipes/base/`, 16 packages)

- **`autoconf.toml`**: GNU Autoconf 2.72 — configure script generator
- **`automake.toml`**: GNU Automake 1.18.1 — Makefile generator
- **`pkgconf.toml`**: Pkgconf 2.5.1 — pkg-config replacement, compatibility symlink
- **`cmake.toml`**: CMake 4.1.0 — cross-platform build system (Mesa, LLVM dependency)
- **`ninja.toml`**: Ninja 1.13.1 — fast build system (meson backend)
- **`meson.toml`**: Meson 1.8.3 — high-level build system (Wayland, Mesa, PipeWire)
- **`perl.toml`**: Perl 5.42.0 — required by autotools, kernel build, texinfo
- **`python.toml`**: Python 3.13.7 — shared build, LTO, system libs, pip symlink
- **`rust.toml`**: Rust 1.89.0 — AGNOS userland compiler, cargo/clippy/rustfmt/rust-analyzer
- **`flex.toml`**: Flex 2.6.4 — lexical analyzer, lex compatibility symlink
- **`bison.toml`**: GNU Bison 3.8.2 — parser generator
- **`gettext.toml`**: GNU Gettext 0.26 — internationalization framework
- **`texinfo.toml`**: GNU Texinfo 7.2 — documentation system
- **`groff.toml`**: GNU Groff 1.23.0 — document formatting (man pages)
- **`man-db.toml`**: Man-db 2.13.1 — man page viewer and database
- **`man-pages.toml`**: Linux man-pages 6.15 — system call and library documentation

### Added — Phase 10E: System Services & Init (`recipes/base/`, 14 packages)

- **`util-linux.toml`**: Util-linux 2.41.1 — mount, fdisk, lsblk, ~50 system tools
- **`procps-ng.toml`**: Procps-ng 4.0.5 — ps, top, free, vmstat, pgrep
- **`psmisc.toml`**: Psmisc 23.7 — killall, fuser, pstree
- **`iproute2.toml`**: Iproute2 6.16.0 — ip, ss, tc, bridge (modern networking)
- **`kbd.toml`**: Kbd 2.8.0 — keyboard/console font utilities
- **`kmod.toml`**: Kmod 34.2 — modprobe, lsmod, insmod, depmod
- **`eudev.toml`**: Eudev 3.2.14 — device manager (udev fork, no systemd)
- **`dbus.toml`**: D-Bus 1.16.2 — interprocess communication message bus
- **`e2fsprogs.toml`**: E2fsprogs 1.47.3 — ext2/3/4 filesystem tools
- **`dosfstools.toml`**: Dosfstools 4.2 — FAT/EFI filesystem tools
- **`inetutils.toml`**: Inetutils 2.6 — hostname, ping, traceroute
- **`sysklogd.toml`**: Sysklogd 2.7.2 — system logging daemon, default syslog.conf
- **`sysvinit.toml`**: SysVinit 3.14 — fallback init (argonaut replaces)
- **`iana-etc.toml`**: IANA-Etc 20250807 — /etc/services, /etc/protocols

### Added — Phase 10D: Security & Crypto (`recipes/base/`, 12 packages)

- **`openssl.toml`**: OpenSSL 3.5.2 — TLS/SSL and crypto toolkit, shared-only, /etc/ssl
- **`shadow.toml`**: Shadow 4.18.0 — user/group management, yescrypt default, PAM integration
- **`linux-pam.toml`**: Linux-PAM 1.7.1 — pluggable auth modules, catch-all deny policy
- **`sudo.toml`**: Sudo 1.9.17p2 — privilege escalation, PAM+SSL, wheel group enabled
- **`gnupg.toml`**: GnuPG 2.4.8 — OpenPGP for package signing verification (sigil)
- **`gnutls.toml`**: GnuTLS 3.8.10 — TLS library (GnuPG, wget dependency)
- **`p11-kit.toml`**: p11-kit 0.25.5 — PKCS#11 module management, meson build
- **`openssh.toml`**: OpenSSH 10.0p1 — SSH client/server, PAM integration, privsep
- **`cryptsetup.toml`**: Cryptsetup 2.8.1 — LUKS disk encryption (integrates with luks.rs)
- **`nftables.toml`**: nftables 1.1.1 — packet filtering (replaces iptables)
- **`libseccomp.toml`**: Libseccomp 2.5.5 — seccomp BPF helper (sandbox subsystem)
- **`audit.toml`**: Linux Audit 4.0.2 — kernel audit framework (integrates with audit.rs)
- All recipes include security hardening flags and AGNOS subsystem integration notes

### Added — Phase 10C: System Libraries (`recipes/base/`, 14 packages)

- **`zlib.toml`**: Zlib 1.3.1 — universal compression library, shared-only (static removed)
- **`readline.toml`**: GNU Readline 8.3 — line editing, links ncursesw
- **`ncurses.toml`**: Ncurses 6.5 — terminal UI, wide-character build, non-wide compat symlinks
- **`libffi.toml`**: Libffi 3.5.2 — foreign function interface (Python, GLib dependency)
- **`expat.toml`**: Expat 2.7.1 — stream XML parser (dbus, Python, cmake dependency)
- **`gdbm.toml`**: GDBM 1.26 — key-value database, libgdbm-compat enabled
- **`attr.toml`**: Attr 2.5.2 — extended file attributes library
- **`acl.toml`**: ACL 2.3.2 — POSIX access control lists (depends on attr)
- **`libcap.toml`**: Libcap 2.76 — POSIX capabilities (sandbox/security subsystem)
- **`libxcrypt.toml`**: Libxcrypt 4.4.38 — modern password hashing (yescrypt, bcrypt, SHA-512)
- **`libtool.toml`**: GNU Libtool 2.5.4 — shared library build wrapper
- **`gperf.toml`**: GNU Gperf 3.3 — perfect hash generator (eudev build dependency)
- **`libpipeline.toml`**: Libpipeline 1.5.8 — pipeline manipulation (man-db dependency)
- **`elfutils.toml`**: Elfutils 0.193 — ELF/DWARF library and tools (kernel, perf dependency)
- All recipes include LFS-accurate configure flags, test steps, and security hardening

### Added — Phase 11E: AI/ML Infrastructure (Roadmap)

Added 20 AI/ML packages to roadmap as Phase 11E, making GPU compute, model
training, and inference first-class system capabilities:

- **GPU compute**: NVIDIA CUDA toolkit, AMD ROCm, NCCL (multi-GPU), Vulkan compute tools
- **Linear algebra**: OpenBLAS, LAPACK
- **Inference engines**: llama.cpp (system .ark), Ollama, ONNX Runtime, vLLM
- **Python ML ecosystem**: NumPy, SciPy, Pandas, PyTorch, HuggingFace Transformers, safetensors
- **Infrastructure**: Podman (rootless containers), crun (OCI runtime), Jupyter server, HuggingFace Hub CLI

Phase 11 recipe count: 42 → 62. Total distro recipes: ~150.

### Added — Phase 10A: LFS Cross-Toolchain

#### Base System Recipes (`recipes/base/`, 7 packages)
- **`linux-api-headers.toml`**: Linux 6.6.72 kernel API headers — `make headers` only, verifies critical headers exist
- **`glibc.toml`**: GNU C Library 2.42 — FHS patch, NSS config, `ld.so.conf`, LSB symlinks, kernel 5.4+ support
- **`binutils.toml`**: GNU Binutils 2.45 — linker, assembler, GNU hash style, 64-bit BFD, system zlib
- **`gcc.toml`**: GCC 15.2.0 — C/C++ compilers, PIE+SSP defaults, LTO plugin for binutils, lib64→lib fix, sanity check
- **`gmp.toml`**: GMP 6.3.0 — multiple precision arithmetic (GCC dependency), C++ bindings, ABI=64
- **`mpfr.toml`**: MPFR 4.2.2 — floating-point library (GCC dependency), thread-safe
- **`mpc.toml`**: MPC 1.3.1 — complex arithmetic library (GCC dependency)
- All recipes include LFS-accurate configure flags, test steps, and security hardening

#### Phase 10B: Core Utilities (`recipes/base/`, 20 packages)
- **coreutils** 9.7 — ls, cp, mv, cat, chmod + ~100 commands, single-binary symlinks mode
- **bash** 5.3 — default shell, /bin/bash + /bin/sh symlinks, readline support
- **findutils** 4.10.0 — find, xargs, locate
- **grep** 3.12 — pattern matching
- **sed** 4.9 — stream editor
- **gawk** 5.3.2 — AWK, awk→gawk symlink, MPFR support
- **tar** 1.35 — archive tool, ACL/attr support
- **gzip** 1.14, **bzip2** 1.0.8, **xz** 5.8.1, **zstd** 1.5.7, **lz4** 1.10.0 — 5 compression tools
- **diffutils** 3.12 — diff, cmp, sdiff
- **patch** 2.8 — apply diffs
- **make** 4.4.1 — build automation
- **file** 5.46 — file type detection via magic bytes
- **m4** 1.4.20 — macro processor (autoconf dependency)
- **bc** 7.0.3 — calculator (kernel build dependency)
- **less** 679 — terminal pager
- **which** 2.21 — command path lookup

#### Bootstrap Toolchain Script (`scripts/bootstrap-toolchain.sh`, 294 lines)
- Cross-compiles the AGNOS toolchain from any Linux host (LFS Ch. 5–6)
- 5-step build: Binutils Pass 1 → GCC Pass 1 → Linux Headers → Glibc → Libstdc++
- Target triple: `x86_64-agnos-linux-gnu`
- Toolchain sanity check: compiles test binary, verifies dynamic linker
- Uses `$LFS` sysroot pattern, compatible with chroot-based final system build

#### Roadmap Restructured for Independent Linux Distro
- New phases: 10 (LFS base, ~88 recipes), 11 (desktop/networking, ~42 recipes), 12 (system integration), 13 (beta polish)
- Previous alpha blockers moved to Phase 13 (beta polish)
- Beta target: Q4 2026, v1.0 target: Q2 2027
- LFS 12.4 + BLFS as reference for package selection and build order

### Added — Build Infrastructure & Database Integration

#### Sigil Package Signing
- **New script**: `scripts/ark-sign.sh` — Ed25519 package signing tool (sigil-compatible)
  - **Commands**: generate keypair, sign single file or directory, verify signatures, export keyring JSON
  - **Format**: `.ark.sig` sidecar files with signature, key ID, content hash, public key, timestamp
  - **Compatible with**: `sigil.rs` trust store, `marketplace/trust.rs` PublisherKeyring, `local_registry.rs` verification
- **`ark-build.sh`**: `--sign` flag and `ARK_SIGN=1` env var for automatic post-build signing
- **`ark-build-all.sh`**: `--sign` pass-through for batch signing
- **Makefile targets**: `ark-keygen`, `ark-sign`, `ark-sign-all`, `ark-verify`

#### Multi-Architecture Cross-Compilation
- **`ark-build.sh`**: `--target` flag for cross-compilation (aarch64, armv7l, riscv64)
  - Auto-configures `CC`, `CXX`, `AR`, `STRIP`, `HOST_TRIPLE`, `CARGO_TARGET`, `PKG_CONFIG_PATH`
  - `BUILD_ARCH` exported for recipe build steps
- **`ark-build-all.sh`**: `--target` pass-through for batch cross-builds
- **`Dockerfile.takumi-builder`**: Cross-compilation toolchains (aarch64, armhf, riscv64), qemu-user-static, Rust cross targets, signing support
- **Makefile**: `make ark-build RECIPE=... TARGET=aarch64 SIGN=1`

#### Database Services — Argonaut Integration (68 tests, +12)
- **New boot stage**: `BootStage::StartDatabaseServices` between `StartSecurity` and `StartAgentRuntime`
- **PostgreSQL 17 ServiceDefinition**: binary at `/usr/lib/postgresql/17/bin/postgres`, `PGDATA` env, TCP health check on port 5432, ready check with 15 retries
- **Redis 7 ServiceDefinition**: binary at `/usr/bin/redis-server`, TCP health check on port 6379, `RestartPolicy::Always`
- **Dependency ordering**: `agent-runtime` depends on `postgres` and `redis` in Server/Desktop modes
- **`database_services()` static method**: Returns PostgreSQL + Redis definitions
- **12 new tests**: service definitions, health checks, restart policies, mode filtering, dependency chains, boot stage ordering

#### Database Security — Aegis Integration (55 tests, +9)
- **New event types**: `SecurityEventType::DatabaseIntegrity`, `SecurityEventType::DatabaseAccessViolation`
- **`DatabaseSecurityPolicy`**: Configurable security policy for database services
  - Data directory integrity monitoring (PostgreSQL + Redis)
  - DDL audit logging, connection limits per agent, socket permission checks
- **`KernelTuningRecommendation`**: 4 default sysctl recommendations (`vm.overcommit_memory`, `vm.swappiness`, `net.core.somaxconn`, `kernel.shmmax`)
- **`check_database_integrity()`**: Scans data directories and sockets for unsafe permissions
- **`audit_ddl_operation()`**: Records DDL events with operation/object metadata
- **`report_database_access_violation()`**: Reports unauthorized cross-tenant database access (triggers High-threat quarantine)
- **9 new tests**: policy defaults, kernel recommendations, integrity checks, DDL audit, access violations, quarantine behavior

#### Marketplace Bundling (`ark-bundle.sh`)
- **New script**: `scripts/ark-bundle.sh` — builds `.agnos-agent` marketplace bundles from GitHub releases
  - **Always fetches latest release** from GitHub API (curl only, no `gh` CLI) — version comes from release tag, not recipe
  - **Runtime support**: `native-binary` (SecureYeoman/Bun, BullShift/Rust), `flutter` (Photis Nadi), `python-container` (Agnostic)
  - **Auto-generates**: `manifest.json` (agent metadata, publisher, source URL) and `sandbox.json` (Landlock, seccomp, network rules)
  - **Signing**: `--sign` flag for Ed25519 signing via `ark-sign.sh`
  - **Batch mode**: `ark-bundle.sh recipes/marketplace/` bundles all recipes
- **5 marketplace recipes**: SecureYeoman, BullShift, Photis Nadi, Agnostic, Synapse (pending first release)
- **BullShift recipe**: corrected from `flutter` to `native-binary` runtime (it's a Rust binary)
- **All recipes** have `github_release` and `release_asset` in `[source]` for GitHub release downloads
- **Successful bundles**: SecureYeoman (42MB), BullShift (2.8MB), Photis Nadi (20MB), Agnostic (472KB)

#### Database Integration — pgvector & Redis (36 tests, +20)
- **`PostgresVectorBackend`**: SQL generation for pgvector tables with ivfflat indexing
  - `create_table_sql()`: CREATE EXTENSION vector, CREATE TABLE with vector column, CREATE INDEX with vector_cosine_ops
  - `insert_sql()`, `search_sql()` (cosine similarity via `<=>` operator), `delete_sql()`, `drop_table_sql()`
  - `format_vector()`: converts `&[f64]` to pgvector string literal `[1.0,2.0,3.0]`
  - **8 new tests**
- **`RedisSessionStore`**: per-agent namespaced Redis command generation
  - SET/GET/DEL with TTL, HSET/HGET/HGETALL for hash maps
  - EXPIRE, PUBLISH for pub/sub, SCAN-based cleanup
  - `from_agent_id()` factory with 1-hour default TTL
  - **12 new tests**

#### Docker Base Images
- **`Dockerfile.node`**: rewritten — Node.js 22 + Bun runtime with tini, libseccomp2
- **`Dockerfile.python3.13`**: new Python 3.13 base image
- **`Dockerfile.python3.14`**: new Python 3.14 RC base image
- **`Dockerfile.rust`**: new Rust base image with libssl-dev, pkg-config
- **CI publishing**: All 4 runtime images built and pushed to `ghcr.io/maccracken/agnosticos:<tag>` on each release (multi-arch: amd64 + arm64)

#### Synapse AGNOS Integration (argonaut 78 tests, +10)
- **New boot stage**: `BootStage::StartModelServices` between `StartLlmGateway` and `StartCompositor`
- **Synapse ServiceDefinition**: binary at `/usr/lib/synapse/bin/synapse`, depends on agent-runtime + llm-gateway, HTTP health check on port 8080, Server/Desktop modes
- **Service discovery**: Synapse advertised as optional companion in `GET /v1/discover`
- **New capabilities**: `model-management`, `inference-backend`, `training` registered in daimon
- **System config**: `config/synapse/synapse.toml` (server, storage, backends, AGNOS integration)
- **Systemd unit**: `config/synapse/synapse.service` (hardened, GPU device access, proper ordering)
- **takumi recipe**: `recipes/synapse.toml` (build from source with sysusers.d + tmpfiles.d)
- **Marketplace recipe**: `recipes/marketplace/synapse.toml` (pending first GitHub release)

#### Synapse Deep Integration — hoosh, GPU, HuggingFace, Training (15 new tests)
- **hoosh routing**: `ProviderType::Synapse` — 15th provider via `new_synapse_provider()` factory, local service at `http://127.0.0.1:8080/v1`, configurable via `SYNAPSE_BASE_URL` env var (3 tests)
- **GPU sandbox profile**: `SandboxPreset::GpuCompute` — Landlock rules for NVIDIA devices (nvidia0/1/ctl/uvm), AMD ROCm (/dev/kfd), DRI, CUDA/ROCm libraries (read-only), 4096 MB memory, HuggingFace network access (2 tests)
- **HuggingFace model registry**: `ModelRegistry` — URL/path generation for model downloads (`hf_download_url`, `hf_api_url`, `local_model_path`, `local_repo_dir`, `model_manifest_entry`), default storage at `/var/lib/synapse/models/` (6 tests)
- **Training job scheduling**: `TrainingMethod` enum (LoRA, QLoRA, FullFineTune, DPO, RLHF, Distillation) + `TrainingJobTemplate` — creates priority-6 GPU-requiring `ScheduledTask` entries for daimon scheduler (4 tests)

#### Photis Nadi MCP Agent Bridge (mcp_server +6 tests)
- **`PhotisBridge`**: HTTP proxy that forwards MCP tool calls to the real Photis Nadi API at `localhost:8081`
  - Configurable via `PHOTISNADI_URL` and `PHOTISNADI_API_KEY` env vars
  - `get()`, `post()`, `patch()` methods with Bearer auth and 10s timeout
  - `health_check()` with 2s timeout for connectivity testing
  - Graceful fallback to mock data when Photis Nadi is offline (marked with `_source: "mock"`)
- **All 6 Photis tools bridged**: `photis_list_tasks` → `GET /api/v1/tasks`, `photis_create_task` → `POST /api/v1/tasks`, `photis_update_task` → `PATCH /api/v1/tasks/:id`, `photis_get_rituals` → `GET /api/v1/rituals`, `photis_analytics` → `GET /api/v1/analytics`, `photis_sync` → health check + status report

#### gRPC API (14 tests)
- **`grpc.rs`**: Proto-compatible Rust types and service definitions for gRPC alongside REST
  - 5 gRPC services: `AgentService` (5 RPCs), `HealthService` (2), `VectorService` (3), `EventService` (2), `McpService` (2) — 14 total RPCs
  - Package: `agnos.runtime.v1`, default port 8091
  - Streaming support: `Watch` (health), `StreamSearch` (vectors), `Subscribe` (events) use `ServerStreaming`
  - `GrpcConfig` with TOML parsing, TLS, reflection, max message size
  - All message types JSON-serializable for REST↔gRPC compatibility

#### Service Mesh Readiness (20 tests)
- **`service_mesh.rs`**: Envoy/Linkerd/Istio sidecar injection support
  - `MeshProvider` enum: `Envoy`, `Linkerd`, `None`
  - `MeshConfig`: provider, mTLS, sidecar injection, service ports, health probes
  - `sidecar_annotations()`: generates Istio/Linkerd-specific pod annotations
  - `HealthProbe`: liveness (10s interval), readiness (5s), startup (2s, 15 retries)
  - `MeshServiceDescriptor`: name, namespace, ports, labels, probes — for mesh registration
  - `all_service_descriptors()`: daimon (8090), hoosh (8088), synapse (8080)
  - Factory methods: `MeshConfig::for_envoy()`, `MeshConfig::for_linkerd()`

#### Federated Vector Store (federation 73 tests, +18)
- **`FederatedVectorStore`**: Shared vector store across federated nodes
  - Collection replica tracking: which nodes host which collections, vector counts, sync timestamps
  - Three replication strategies: `Full` (all nodes), `Partial` (configurable factor), `Sharded` (coordinator-assigned)
  - Insert/search sync message generation for inter-node communication
  - Collection announcements for peer discovery
  - Result merging: cross-node search results deduplicated by vector ID, re-ranked by cosine score
  - Replica node selection based on strategy and cluster health
  - Stats: collection count, replica count, vectors across replicas, active nodes
- **Wire protocol types**: `VectorSyncMessage` (Insert/Search/Delete/SyncManifest/AnnounceCollection), `VectorSyncEntry`, `RemoteSearchResult`, `CollectionReplica`
- **18 new tests**: replica registration, deduplication, remote filtering, node removal, sync messages, result merging, replication strategies, serialization

#### Full Convergence — SSO/OIDC, Agent Delegation, Vector REST, Marketplace Backend (102 tests)

**Unified SSO/OIDC Provider** (`oidc.rs`, 22 tests)
- `OidcProvider`: Token issuance, validation, revocation, and introspection (RFC 7662)
- `OidcConfig`: TOML-parseable, configurable issuer, scopes, token lifetimes, external IdP federation
- `AgnosClaims`: Standard + AGNOS-specific JWT claims (sub_type, agent_id, publisher_key_id, operations)
- `OidcDiscovery`: RFC 8414 discovery document generation (`.well-known/openid-configuration`)
- Client credentials grant (service-to-service), agent token issuance, scope-based authorization
- `ClientRegistration`: OAuth2 client management with scope restrictions
- Token revocation by JTI, constant-time validation, temporal claim checks
- 9 AGNOS scopes: openid, profile, email, agents:{read,write}, marketplace:{read,publish}, vectors:{read,write}
- External identity provider support: OIDC, SAML, LDAP with claim mapping

**Cross-Project Agent Delegation** (`delegation.rs`, 28 tests)
- `DelegationManager`: Full lifecycle — submit, route, execute, complete, fail, cancel
- `DelegationPolicy`: Orchestrator allowlisting, capability gating, sandbox enforcement, auth requirement, rate limits, payload size limits, concurrent task limits
- `A2AEnvelope`: Agent-to-Agent protocol for inter-service delegation (version, message types, correlation IDs)
- 4 sandbox levels: Minimal (Landlock), Standard (+seccomp), Strict (+network isolation), Maximum (+encrypted storage)
- Capability-based agent routing with priority and load balancing
- 7 delegation statuses: Accepted, Running, Completed, Failed, Rejected, TimedOut, Cancelled
- Audit trail: ring buffer of completed delegations (1000 records)

**Shared Vector Store REST API** (`vector_rest.rs`, 24 tests)
- `VectorRestService`: Collection CRUD, dimension validation, insert/delete tracking, federation awareness
- 8 REST endpoint definitions: collections (list/create/get/delete), vectors (insert/search/delete), stats
- 3 distance metrics: Cosine, Euclidean, DotProduct
- Federated search: `include_federated` flag, `source_node` in results, replica sync tracking
- Collection limits: 100 collections max, 1M vectors per collection
- Request types: `CreateCollectionRequest`, `InsertVectorsRequest`, `SearchVectorsRequest`, `DeleteVectorsRequest`
- Response types with latency tracking, candidate counts, node counts

**Unified Marketplace Backend** (`marketplace_backend.rs`, 28 tests)
- `MarketplaceBackend`: Publisher management, package lifecycle, ratings, search, featured packages
- Publisher workflow: register → verify → publish → suspend; status tracking (Active, Suspended, PendingVerification)
- Package versioning: multi-version publish, duplicate detection, yank (soft-delete), owner enforcement
- Search: text match (name, tags, description) + category filter, sorted by downloads
- Ratings: running average, 0.0–5.0 range validation
- Featured packages: curated list, ordered display
- Stats: publishers, packages, versions, downloads, verified publishers
- Per-publisher package limits (100 max)

#### Marketplace Publishing Infrastructure
- **New script**: `scripts/ark-publish.sh` — publishes `.agnos-agent` bundles to mela marketplace registry
  - Single bundle or directory batch mode, SHA-256 integrity verification
  - Dry run (`MELA_DRY_RUN=1`) for validation without upload
  - Signing integration (`MELA_SIGN=1`) via `ark-sign.sh`
  - Bearer token auth via `MELA_API_TOKEN`
- **`RegistryClient::publish()`**: Rust API for programmatic marketplace publishing
  - Reads bundle bytes, computes SHA-256, uploads with metadata headers
  - Attaches `.sig` sidecar if present, returns `PublishResponse` (name, version, download_url, replaced)
- **CI workflow**: `.github/workflows/marketplace-publish.yml` — publish 5 consumer apps to mela
  - Workflow dispatch with app selection (all or individual) and dry run flag
  - Matrix: secureyeoman, bullshift, photisnadi, agnostic, synapse
  - Bundle → sign → validate → publish pipeline
- **CI workflow**: `.github/workflows/browser-ark.yml` — build 8 browser `.ark` packages
  - Workflow dispatch with browser selection (all or individual)
  - Matrix: firefox, chromium, zen, brave, librewolf, vivaldi, falkon, midori
  - Source caching, build deps, optional signing, 180-minute timeout
  - Uploads `.ark` + `.ark.sig` artifacts

#### Browser Desktop Entries & MIME Types (all 8 recipes)
- **Full MIME type associations** on all 8 browser recipes: `text/html`, `text/xml`, `application/xhtml+xml`, `application/xml`, `application/vnd.mozilla.xul+xml`, `x-scheme-handler/http`, `x-scheme-handler/https`
- **Desktop entries**: Proper `WMClass`, `GenericName`, `Icon`, `Categories` for Zen, Brave, LibreWolf, Vivaldi, Falkon, Midori
- **Wayland launcher scripts**: Qt (`QT_QPA_PLATFORM=wayland`) for Falkon, Chromium flags for Brave/Vivaldi
- Firefox and Chromium desktop entries updated with complete MIME types

## [2026.3.8-2] - 2026-03-08

### Added — Screen Capture and Recording

#### Screen Capture (aethersafha)
- **New module**: `screen_capture.rs` — screenshot subsystem with security-first design
  - **Targets**: Full screen, per-window (by surface ID), arbitrary region (x, y, width, height)
  - **Formats**: PNG (self-contained encoder, no external crate), BMP (32-bit BGRA), raw ARGB8888
  - **Security**: Secure-mode global blocking, per-agent permission grants with target kind restrictions, time-based expiry, per-agent rate limiting (configurable captures/minute)
  - **History**: Ring buffer of last 100 capture metadata entries
  - **31 tests** covering capture targets, formats, encoding, secure mode, permissions, rate limits, history
- **New module**: `screen_recording.rs` — frame-by-frame recording with poll-based streaming
  - **Session lifecycle**: Idle → Recording → Paused → Stopped
  - **Streaming**: Agents poll frames via sequence numbers (`get_frames(since_sequence)`) or live view (`get_latest_frame()`)
  - **Limits**: Configurable `max_frames` (default 600), `max_duration_secs` (default 60s)
  - **Ring buffer**: Last 100 frames retained per session to bound memory
  - **Concurrency**: One active recording per agent enforced
  - **22+ tests** covering sessions, frame capture, streaming, pause/resume, limits, ring buffer

#### Screen Capture REST API (daimon)
- **`POST /v1/screen/capture`** — take a screenshot (returns base64-encoded image)
- **`POST /v1/screen/permissions`** — grant capture permission to an agent
- **`GET /v1/screen/permissions`** — list all capture permissions
- **`DELETE /v1/screen/permissions/:agent_id`** — revoke capture permission
- **`GET /v1/screen/history`** — recent capture history
- **`POST /v1/screen/recording/start`** — start a recording session
- **`POST /v1/screen/recording/:id/frame`** — capture next frame
- **`POST /v1/screen/recording/:id/pause`** — pause recording
- **`POST /v1/screen/recording/:id/resume`** — resume recording
- **`POST /v1/screen/recording/:id/stop`** — stop recording
- **`GET /v1/screen/recording/:id`** — get session metadata
- **`GET /v1/screen/recording/:id/frames`** — poll frames (streaming, `?since=N`)
- **`GET /v1/screen/recording/:id/latest`** — get most recent frame
- **`GET /v1/screen/recordings`** — list all recording sessions
- **New handler module**: `http_api/handlers/screen_capture.rs`
- **15 HTTP integration tests** covering all capture/permission/history endpoints
- **New dependencies**: `desktop_environment` (compositor access), `base64` (image encoding in API responses)

#### Documentation
- Updated ADR-005 (Desktop Environment) with screen capture architecture decision
- Updated ADR-003 (Security and Trust) with `screen:capture` permission category
- Updated API reference (`docs/api/README.md`) with all screen capture/recording endpoints
- Updated agent runtime docs (`docs/AGENT_RUNTIME.md`) with endpoint tables
- Updated desktop environment docs (`docs/DESKTOP_ENVIRONMENT.md`) with module descriptions and test counts
- Updated development roadmap with new test counts

## [2026.3.8] - 2026-03-08

### Added — Agnostic QA Integration: Reasoning Trace Ingest

#### Reasoning Trace Endpoint (daimon)
- **`POST /v1/agents/:id/reasoning`** — ingest structured reasoning traces from AI agents
  - Accepts `ReasoningTrace` payloads with ordered steps (observation, thought, action, reflection)
  - Per-step confidence scores, tool usage tracking, and duration metrics
  - Model and token usage metadata for cost attribution
  - Arbitrary metadata map (session ID, crew name, etc.)
  - Per-agent circular buffer storage (1,000 traces max per agent)
  - Validation: non-empty task, at least one step, confidence in [0.0, 1.0]
- **`GET /v1/agents/:id/reasoning`** — list reasoning traces for an agent
  - Optional `min_confidence` query parameter for filtering
  - Optional `limit` query parameter (default 100, max 1,000)
- **New handler module**: `http_api/handlers/reasoning.rs` with types `ReasoningStep`, `ReasoningTrace`, `StoredReasoningTrace`
- **13 new tests** covering submission, validation (empty steps, empty task, invalid confidence), listing, confidence filtering, serialization roundtrips
- Designed for integration with AGNOSTIC's `shared/agnos_reasoning.py`

#### Token Budget Endpoints (hoosh)
- **`POST /v1/tokens/check`** — check whether a project has enough budget remaining in a pool
- **`POST /v1/tokens/reserve`** — allocate tokens for a project in a named budget pool (auto-creates pool if needed with configurable total and period)
- **`POST /v1/tokens/report`** — report actual token consumption against a project's allocation; rejects if budget exceeded
- **`POST /v1/tokens/release`** — release a project's allocation from a budget pool
- Wired existing `BudgetPool`/`BudgetManager` infrastructure from `accounting.rs` to HTTP API
- Added `budget_manager` (RwLock<BudgetManager>) to `LlmGateway` struct
- Extracted `check_auth()` helper for DRY auth validation across handlers
- **11 new tests** covering request parsing, pool creation, reserve→check→report flow, budget exceeded, release, and no-allocation errors
- Designed for integration with AGNOSTIC's `config/agnos_token_budget.py`

#### Dashboard Sync Endpoint (daimon)
- **`POST /v1/dashboard/sync`** — accept dashboard sync snapshots from external consumers (agent statuses, session info, aggregate metrics, metadata)
- **`GET /v1/dashboard/latest`** — retrieve the most recent dashboard snapshot
- **New handler module**: `http_api/handlers/dashboard.rs` with types `AgentStatus`, `SessionInfo`, `DashboardMetrics`, `DashboardSyncRequest`, `StoredDashboardSnapshot`
- Circular buffer storage (500 snapshots max)
- **6 new tests** covering sync submission, validation, empty state, sync-then-latest flow, serialization
- Designed for integration with AGNOSTIC's `shared/agnos_dashboard_bridge.py`

#### Environment Profiles Endpoint (daimon)
- **`GET /v1/profiles`** — list all environment profiles
- **`GET /v1/profiles/:name`** — get env var overrides for a named profile
- **`PUT /v1/profiles/:name`** — create or update a custom environment profile
- Default profiles shipped: `dev` (permissive, debug logging), `staging` (standard security), `prod` (strict, full audit)
- **New handler module**: `http_api/handlers/profiles.rs` with types `EnvironmentProfile`, `UpsertProfileRequest`
- **9 new tests** covering get dev/staging/prod, not found, list, upsert create/update, serialization
- Designed for integration with AGNOSTIC's `config/agnos_environment.py`

#### Vector Search REST API (daimon)
- **`POST /v1/vectors/search`** — search vectors by embedding similarity (cosine), supports `min_score` threshold and `top_k` parameters
- **`POST /v1/vectors/insert`** — insert vectors into a named collection (auto-creates collection if it doesn't exist)
- **`GET /v1/vectors/collections`** — list all vector collections with vector counts and dimensions
- **`POST /v1/vectors/collections`** — create a new named vector collection with optional pre-set dimensionality
- **`DELETE /v1/vectors/collections/:name`** — delete a vector collection
- **New handler module**: `http_api/handlers/vectors.rs` — wraps existing `vector_store::VectorIndex` with REST API
- Per-collection named vector stores in `ApiState` (auto-created on insert, explicit creation/deletion)
- **12 new tests** covering collections CRUD, insert/search flow, empty embedding, min_score filtering, duplicate/not-found errors
- Designed for integration with AGNOSTIC's `shared/agnos_vector_client.py`

#### OTLP Collector Configuration (daimon)
- **`GET /v1/traces/otlp-config`** — returns OTLP collector configuration (endpoint, protocol, sampling rate, resource attributes, enabled flag)
- Reads from standard OpenTelemetry environment variables (`OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_BSP_SCHEDULE_DELAY`, `OTEL_TRACES_SAMPLER_ARG`) and AGNOS-specific `AGNOS_OTLP_ENABLED`
- **2 new tests** covering endpoint response and type serialization
- Documented full OTLP configuration guide in `docs/AGNOSTIC_INTEGRATION.md` for Agnostic's `shared/telemetry.py`

## [2026.3.8-1] - 2026-03-08

### Added — LLM Gateway Provider Expansion (hoosh)

#### 9 New Providers (5 → 14 total)
- **DeepSeek** — cloud inference via `api.deepseek.com/v1` (deepseek-chat, deepseek-coder, deepseek-reasoner)
- **Mistral AI** — cloud inference via `api.mistral.ai/v1` (mistral-large, mistral-medium, mistral-small, nemo, codestral)
- **Grok (x.ai)** — cloud inference via `api.x.ai/v1` (grok-3, grok-3-mini, grok-2, grok-2-vision)
- **Groq** — hosted inference via `api.groq.com/openai/v1` (llama-3.3-70b, llama-3.1-8b, mixtral-8x7b, gemma2-9b)
- **OpenRouter** — multi-provider router via `openrouter.ai/api/v1` (dynamic model list)
- **LM Studio** — local OpenAI-compatible server at `localhost:1234/v1` (no API key required)
- **LocalAI** — local OpenAI-compatible server at `localhost:8080/v1` (no API key required)
- **OpenCode** — cloud inference via `api.open-code.dev/v1` (gpt-5.2, claude-sonnet-4-5, gemini-3-flash, qwen3-coder)
- **Letta** — stateful agent platform at `app.letta.com/v1` or local at `localhost:8283/v1` (supports `LETTA_LOCAL=true`)

#### Architecture
- **`OpenAiCompatibleProvider`** — generic reusable provider for any OpenAI-compatible API, configured via `OpenAiCompatibleConfig` (provider name, default URL, known models, key requirements)
- **Factory functions**: `new_deepseek_provider()`, `new_mistral_provider()`, `new_grok_provider()`, `new_groq_provider()`, `new_openrouter_provider()`, `new_lmstudio_provider()`, `new_localai_provider()`, `new_opencode_provider()`, `new_letta_provider()`
- Smart model listing: tries `/models` endpoint first, falls back to hardcoded known models
- Google provider now auto-initialized from `GOOGLE_API_KEY` or `GOOGLE_GENERATIVE_AI_API_KEY` env vars

#### Environment Variables
| Variable | Provider |
|----------|----------|
| `DEEPSEEK_API_KEY`, `DEEPSEEK_BASE_URL` | DeepSeek |
| `MISTRAL_API_KEY`, `MISTRAL_BASE_URL` | Mistral |
| `XAI_API_KEY`, `XAI_BASE_URL` | Grok |
| `GROQ_API_KEY`, `GROQ_BASE_URL` | Groq |
| `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL` | OpenRouter |
| `LMSTUDIO_BASE_URL` | LM Studio |
| `LOCALAI_BASE_URL` | LocalAI |
| `OPENCODE_API_KEY`, `OPENCODE_BASE_URL` | OpenCode |
| `LETTA_API_KEY`, `LETTA_BASE_URL`, `LETTA_LOCAL` | Letta |
| `GOOGLE_API_KEY` / `GOOGLE_GENERATIVE_AI_API_KEY` | Google (new) |

#### Provider enum updates
- `ProviderType` in `llm-gateway`: 5 → 14 variants
- `Provider` in `agnos-common`: added `DeepSeek`, `Mistral`, `Grok`, `Groq`, `OpenRouter`, `LmStudio`, `LocalAi`, `OpenCode`, `Letta`

#### Tests
- **35 new tests** covering all 9 new providers: construction, custom URLs, known model fallback, API key requirements, load/unload behavior, stream receivers
- Total llm-gateway lib tests: 320 (was 285)

## [2026.3.7] - 2026-03-07

### Added — Web Browser Support

#### Browser Recipes (takumi) — 8 browsers
- **Firefox ESR 128.9.0** — `recipes/browser/firefox.toml`: Wayland-native build, system libraries, AGNOS hardened defaults (HTTPS-only, strict tracking protection, fingerprint resistance)
- **Chromium 134.0.6998.88** — `recipes/browser/chromium.toml`: Ozone/Wayland-native, no Google proprietary components, VaaPI hardware acceleration
- **Zen Browser 1.9.2** — `recipes/browser/zen.toml`: Firefox-based, minimalist, privacy-focused
- **Brave 1.76.80** — `recipes/browser/brave.toml`: Chromium-based, built-in ad blocking, privacy-first
- **LibreWolf 128.9.0-1** — `recipes/browser/librewolf.toml`: Firefox fork, no telemetry, privacy-hardened (clears cookies/cache on shutdown)
- **Vivaldi 7.2.3614.47** — `recipes/browser/vivaldi.toml`: Chromium-based, highly customizable, pre-built binary repackaging
- **Falkon 24.12.3** — `recipes/browser/falkon.toml`: Qt6/WebEngine, lightweight, CMake/Ninja build
- **Midori 11.5.1** — `recipes/browser/midori.toml`: Electron-based, fast & lightweight

#### Desktop Integration (aethersafha)
- **Generic `WebBrowserApp` struct** in `apps.rs` — 8 browser constructors (`firefox()`, `chromium()`, `zen()`, `brave()`, `librewolf()`, `vivaldi()`, `falkon()`, `midori()`)
- **`DesktopApplications`** manages `browsers: Vec<WebBrowserApp>` with `open_web_browser()`, `get_browser()`, `list_browsers()`
- **`AppCategory::Internet`** variant added to shell app registry
- **All 8 browsers registered** in `initialize_app_registry()` (14 total apps)
- 20+ new tests covering all browser constructors, launch, URL opening, error handling, list/get

#### Roadmap
- Phase 1 (Alpha): Firefox ESR + Chromium as `.ark` packages
- Phase 2 (Post-Beta): AI-Integrated WebView via `wry`/`tauri` with local LLM features
- Phase 3 (Post-v1.0): Custom browser shell (Servo/CEF) with per-tab agent sandboxing

### Changed — CI/CD Workflow Audit & Container Publishing

#### CI/CD Fixes
- **Tag pattern fix** — All workflows (`ci.yml`, `release.yml`, `sbom.yml`) changed from `v*` to `[0-9]*` tag pattern to match CalVer format (`2026.3.7`, no `v` prefix)
- **Removed duplicate CI trigger on tags** — Tags now only trigger `release.yml`, which calls `ci.yml` via `workflow_call`; eliminates concurrency group conflict that caused startup failures
- **Release permission fix** — Added `security-events: write` and `packages: write` to `release.yml` top-level permissions; passed required permissions to `ci-gate` `workflow_call` so Trivy SARIF upload works
- **SBOM permission fix** — Added `permissions: contents: write` to `generate-sbom` job (was causing 403 on release attachment)
- **SBOM cleanup** — Removed `sbom/*.xml` from release upload (CycloneDX JSON only)
- **release-automation.yml** — Removed dead `update-changelog` job (condition referenced `refs/tags/v` which never matched); added explicit `tag_name` for `workflow_dispatch`; fixed `github.ref_name` fallback (empty on `workflow_dispatch`)
- **YAML indentation fix** — Fixed `with:` block indentation under `taiki-e/install-action@v2` in all 3 release/CI workflows
- **Removed `libssl-dev`** — No longer needed in CI or Docker builds (rustls-tls)

#### Container Publishing (GHCR)
- **Multi-arch container image** — New `container` job in `release.yml` builds and pushes `linux/amd64` + `linux/arm64` images to `ghcr.io`
- **Tags**: `ghcr.io/maccracken/agnosticos:<version>`, `:latest`, `:alpha`
- **QEMU + Buildx** for arm64 cross-build, GHA layer caching for fast rebuilds
- **Runs in parallel** with binary release build (both gate on `ci-gate`)

#### Dockerfile Cleanup
- Removed `libssl-dev` from builder stage (rustls-tls, no OpenSSL)
- Removed `libssl3` from runtime stage
- Dynamic version label via `ARG AGNOS_VERSION` (was hardcoded `2026.3.6`)

#### Release UX
- Release title now includes `(Alpha)` suffix
- Release body includes alpha disclaimer banner
- Pre-release badge retained for alpha builds

### Changed — Code Audit, Refactoring & CI Hardening

#### Module Refactoring
- **agent-runtime/http_api.rs** (4874 lines) → **http_api/** module directory (18 files): mod.rs, types.rs, state.rs, middleware.rs, tests.rs + 13 domain handler files (agents, rpc, anomaly, rag, marketplace, ark, system_update, webhooks, audit, memory, traces, sandbox)
- **ai-shell/interpreter.rs** (4348 lines) → **interpreter/** module directory (17 files): mod.rs, intent.rs, patterns.rs, parse.rs, explain.rs, tests.rs + 11 translate handler files (filesystem, process, network, agnos, system, knowledge, package, marketplace, photis, misc)
- Public API unchanged for both modules — no downstream changes required

#### Security Fixes (Code Audit Round 2)
- **Timing-safe token comparison** in http_api.rs, llm-gateway/http.rs, and agnos-sys/certpin.rs — constant-time XOR comparison prevents timing side-channel attacks on Bearer tokens and certificate pins
- **Request body size limit** (10 MB) added to agent-runtime HTTP API — prevents DoS via oversized payloads
- **Path traversal protection** on `/v1/knowledge/index` endpoint — canonicalization + allowlist (`/var/agnos/`, `/usr/share/agnos/`, `/etc/agnos/`)
- **kernel/agent_main.c** — replaced `strncpy` with `strscpy` (kernel-safe, auto null-terminates)

#### Performance Improvements (Code Audit Round 2)
- **VecDeque** for bounded buffers in http_api (audit_buffer, traces), pubsub (message log), mcp_server — O(1) front eviction vs O(n) Vec::remove(0)
- **O(n+e) topological sort** in marketplace dependency resolver — replaced O(n²) naive scan with reverse dependency map
- **Incremental RAG vocabulary** — ingest_text() now incrementally expands vocab_cache instead of full rebuild on every ingest
- **Read lock for rate limiter** checks — check_request() no longer takes write lock when only reading token counts
- **Batch LRU eviction** in llm-gateway cache — sort-based batch eviction replaces repeated O(n) min_by_key scans
- **Removed --release from CI builds** — debug builds for verification (3-5x faster), release builds only in release workflows

#### Reliability Fixes (Code Audit Round 1 & 2)
- Replaced `.unwrap()` with proper error handling in scheduler.rs, argonaut.rs, marketplace/mod.rs
- Converted blocking I/O to async in rollback.rs (tokio::fs for create_dir_all, write, remove_file, try_exists; spawn_blocking for list_files_relative)
- Fixed capability cleanup leak in registry.rs (empty vecs now removed on agent unregister)
- Added `max_entries` bound (50,000) to AuditChain with auto-pruning
- Removed `tarpaulin-report.html` from git tracking, added to .gitignore

#### CI/CD Fixes
- **ci.yml** — Added `fail-fast: false` to matrix strategy, `timeout-minutes: 45`, `concurrency` group to cancel stale runs, debug builds for speed
- **ci.yml, release.yml, release-automation.yml** — Fixed aarch64 cross-compilation: replaced manual `gcc-aarch64-linux-gnu` + `cargo install cross` with `taiki-e/install-action@cross` (prebuilt binary, proper Docker-based cross-compilation)
- **fuzzing.yml** — `actions/cache@v3` → `v4`, added `--locked` to cargo install, `fail-fast: false`, fixed artifact paths, removed fragile `security-critical-fuzz` job that dynamically generated Rust source at CI time
- **sbom.yml** — Replaced unmaintained `cargo-bom` with `cargo-cyclonedx`, removed Python `cyclonedx-bom`, `softprops/action-gh-release@v1` → `v2`, `dependency-review-action@v3` → `v4`, removed placeholder Dependency-Track job
- **release.yml** — Replaced deprecated `actions/create-release@v1` with `softprops/action-gh-release@v2`, fixed binary packaging
- **Clippy** — 0 warnings (added `PatternMatcher` type alias in safety.rs)

### Added — Phase 7: Ecosystem — Federation & Scale (199 tests)

#### Phase 7A — Agent Ratings & Reviews (43 tests) — [ADR-002](docs/adr/adr-002-agent-runtime-and-lifecycle.md)
- **marketplace/ratings.rs** — Rating/review system: 1-5 star ratings, text reviews (max 2000 chars), RatingStore with per-agent deduplication, RatingStats with score distribution, RatingFilter (min_score, package, agent, date range), top_rated with min_ratings threshold, JSON persistence

#### Phase 7B — Multi-Node Federation (55 tests) — [ADR-007](docs/adr/adr-007-scale-collaboration-and-future.md)
- **agent-runtime/federation.rs** — Federation cluster: FederationNode with role/status/capabilities, simplified Raft coordinator election (term numbers, vote counting, split-brain prevention), node health tracking (online→suspect→dead), NodeScorer with weighted criteria (resource 40%, locality 30%, load 20%, affinity 10%), AgentPlacement, TOML config parsing, 3 scheduling strategies (Balanced/Packed/Spread)

#### Phase 7C — Agent Migration & Checkpointing (54 tests) — [ADR-002](docs/adr/adr-002-agent-runtime-and-lifecycle.md)
- **agent-runtime/migration.rs** — Checkpoint/restore: Checkpoint with memory snapshot, vector indices, IPC queue, sandbox config; 3 migration types (Warm <500ms, Cold <5s, Live); 8-state migration state machine with validated transitions; MigrationTracker for lifecycle management and history; compression (~60% size reduction); checkpoint validation

#### Phase 7D — Distributed Task Scheduling (47 tests) — [ADR-002](docs/adr/adr-002-agent-runtime-and-lifecycle.md)
- **agent-runtime/scheduler.rs** — Task scheduler: priority-based scheduling (Normal/High/Critical/Emergency), resource-aware node placement, preemption logic, NodeCapacity tracking with utilization, CronScheduler for recurring tasks, task status state machine, SchedulerStats

### Added — Phase 9: Cloud Services & Human-AI Collaboration (169 tests)

#### Phase 9A — Cloud Services (82 tests) — [ADR-007](docs/adr/adr-007-scale-collaboration-and-future.md)
- **agent-runtime/cloud.rs** — Optional cloud connectivity: CloudConnection with config validation and health checks, CloudDeploymentManager with 4 resource tiers (Free/Standard/Performance/Custom) and cost tracking, SyncEngine with SHA-256 checksummed items and conflict resolution (LocalWins/RemoteWins/Manual/Merge), WorkspaceManager with role-based access (Owner/Admin/Editor/Viewer), BillingTracker with per-workspace/agent usage attribution

#### Phase 9B — Human-AI Collaboration Research (87 tests) — [ADR-007](docs/adr/adr-007-scale-collaboration-and-future.md)
- **agent-runtime/collaboration.rs** — Collaboration framework: 5 CollaborationModes (FullAutonomy/Supervised/Paired/HumanLed/TeachingMode), SharedTask with ownership and status state machine, HandoffManager for human↔agent task transfers, TrustCalibrator with EMA-based metrics and calibration error tracking, CognitiveLoadManager (overload detection, break suggestions, adaptive batch sizing), FeedbackCollector (5 types with rating validation and application tracking), CollaborationAnalyzer with session analytics and mode effectiveness

### Added — Phase 8K-8M: Research — Verification, Sandboxing & RL (221 tests)

#### Phase 8K — Formal Verification Framework (76 tests) — [ADR-003](docs/adr/adr-003-security-and-trust.md)
- **agent-runtime/formal_verify.rs** — Property-based verification: 6 property types (Invariant/Precondition/Postcondition/Safety/Liveness/Refinement), PropertyChecker with invariant testing and counterexample detection, state machine verification (reachability, deadlock, determinism, unreachable states via BFS), trace refinement checking, InvariantMonitor for runtime verification, 15 built-in AGNOS security properties, VerificationReport with per-component coverage

#### Phase 8L — Novel Sandboxing Architectures (77 tests) — [ADR-003](docs/adr/adr-003-security-and-trust.md)
- **agent-runtime/sandbox_v2.rs** — Next-gen sandboxing: object-capability tokens (10 capability types, delegation chains, time-bounded, revocable), information flow control (5 security labels, no-downward-flow enforcement, data lineage tracking), TimeBoundedSandbox (wall-clock/CPU/operation budgets), PolicyLearner (derive sandbox profiles from observed behavior, tightening suggestions), ComposableSandbox (layered rules, most-restrictive-wins, merge), SandboxMetrics with security scoring

#### Phase 8M — Reinforcement Learning Optimization (68 tests) — [ADR-002](docs/adr/adr-002-agent-runtime-and-lifecycle.md)
- **agent-runtime/rl_optimizer.rs** — RL framework: State with feature vectors and Euclidean distance, Experience replay buffer (circular, prioritized sampling), QTable with Bellman updates, EpsilonGreedy exploration (decaying ε with floor), PolicyGradient (softmax + REINFORCE), RlOptimizer orchestrating train/select/episode lifecycle, RewardShaper with weighted components, OptimizerStats

### Added — Phase 8H-8J: Research — AI Explainability, Safety & Fine-Tuning (209 tests)

#### Phase 8H — Agent Explainability Framework (59 tests) — [ADR-002](docs/adr/adr-002-agent-runtime-and-lifecycle.md)
- **agent-runtime/explainability.rs** — Decision transparency: DecisionRecord with factors/alternatives/outcomes, ExplainabilityEngine with human-readable explanations (factor breakdown, confidence labels, review recommendations), DecisionFilter and AgentDecisionStats, DecisionTree builder with text rendering, AuditTrail linking decisions to audit events

#### Phase 8I — AI Safety Mechanisms (77 tests) — [ADR-003](docs/adr/adr-003-security-and-trust.md)
- **agent-runtime/safety.rs** — Safety enforcement: 8 rule types (ResourceLimit, ForbiddenAction, RequireApproval, RateLimit, ContentFilter, ScopeRestriction, EscalationRequired, OutputValidation), SafetyEngine with policy CRUD and action/output checking, PromptInjectionDetector (6 pattern categories), SafetyCircuitBreaker (Closed/Open/HalfOpen), default_policies() with sensible defaults, per-agent safety scoring

#### Phase 8J — Fine-Tuning Pipeline (73 tests) — [ADR-002](docs/adr/adr-002-agent-runtime-and-lifecycle.md)
- **agent-runtime/finetune.rs** — Model adaptation: TrainingDataset with quality-scored examples from 4 sources, FineTuneConfig with 4 methods (Full/LoRA/QLoRA/Prefix), FineTuneJob with validated state machine, JobProgress with percentage/ETA, FineTunePipeline for full lifecycle orchestration, ModelRegistry with best_model_for_agent selection, VRAM estimation per method

### Added — Phase 8G: Post-Quantum Cryptography (68 tests) — [ADR-003](docs/adr/adr-003-security-and-trust.md)
- **agent-runtime/pqc.rs** — Hybrid classical+PQC cryptography: ML-KEM-768/1024 (FIPS 203) key encapsulation + ML-DSA-44/65/87 (FIPS 204) digital signatures, hybrid KEM (X25519+ML-KEM with SHA-256 secret combination), hybrid signatures (Ed25519+ML-DSA with AND verification), PqcKeyStore with CRUD and JSON persistence, PqcConfig with 3 migration modes (Disabled/Hybrid/PqcOnly), PqcMigrationStatus tracking. Simulated PQC ops isolated in 6 swap-ready functions.

### Added — Phase 8B-8F: AGNOS Distribution Subsystems (205 tests)

#### Phase 8B — Sigil: System-Wide Trust Verification (35 tests) — [ADR-003](docs/adr/adr-003-security-and-trust.md)
- **agent-runtime/sigil.rs** — Unified trust module: TrustLevel hierarchy (SystemCore/Verified/Community/Unverified/Revoked), TrustPolicy with enforcement modes (Strict/Permissive/AuditOnly), SigilVerifier for artifact/agent/package/boot-chain verification, Ed25519 signing, RevocationList (revoke by key_id or content_hash), TrustStore cache

#### Phase 8C — Takumi: Package Build System (43 tests) — [ADR-004](docs/adr/adr-004-distribution-build-and-installation.md)
- **agent-runtime/takumi.rs** — TOML recipe build system: BuildRecipe parser, .ark package format (ArkManifest, ArkFileEntry, ArkPackage), security hardening flags (PIE/RELRO/Fortify/StackProtector/Bindnow), CFLAGS/LDFLAGS generation, build dependency topological sort with cycle detection, recursive file list with SHA-256 hashing, build pipeline stages

#### Phase 8D — Argonaut: Init System (46 tests) — [ADR-004](docs/adr/adr-004-distribution-build-and-installation.md)
- **agent-runtime/argonaut.rs** — Custom init system: 3 boot modes (Server/Desktop/Minimal), 9-stage boot sequence, service dependency resolution, service state machine, health checks (HTTP/TCP/Command/ProcessAlive), ready checks, restart policies (Always/OnFailure/Never), shutdown ordering, boot duration tracking

#### Phase 8E — Agnova: OS Installer (41 tests) — [ADR-004](docs/adr/adr-004-distribution-build-and-installation.md)
- **agent-runtime/agnova.rs** — OS installer: 4 install modes, GPT disk partitioning with LUKS2 encryption, bootloader config (systemd-boot/GRUB2), network/user/security configuration, package selection per mode, 14-phase install pipeline, config validation, fstab/hostname/machine-id generation, kernel cmdline construction

#### Phase 8F — Aegis: Security Daemon (40 tests) — [ADR-003](docs/adr/adr-003-security-and-trust.md)
- **agent-runtime/aegis.rs** — Unified security daemon: 5 threat levels with auto-response, 10 security event types, quarantine system (Suspend/Terminate/Isolate/RateLimit), agent/package scanning, auto-quarantine on Critical/High threats, auto-release timeouts, event filtering and resolution tracking

### Fixed — Code Audit: All 13 New Modules
- **federation.rs** — `.unwrap()` → safe match with rejection vote; NodeScorer uses actual load
- **scheduler.rs** — Added `total_disk_mb`/`available_disk_mb` fields, fixed `can_fit()` disk check
- **cloud.rs** — Tracked latency field, `#[serde(skip_serializing)]` on api_key, `mark_synced()`/`mark_pulled()`, Manual conflict now errors, workspace_stats trimmed
- **collaboration.rs** — Added `tasks_completed` and `mode` to SessionAnalytics, fixed `most_effective_mode`, clamped trust metrics to 0.0..=1.0
- **pqc.rs** — Fixed KEM encap/decap shared secret derivation, `#[serde(skip_serializing)]` on 4 secret key fields, added roundtrip tests
- **sandbox_v2.rs** — `SandboxCapability::matches()` with glob/subset matching, path traversal validation, cascade revocation, negative CPU clamping, taint propagation
- **rl_optimizer.rs** — Key-aligned state distance, epsilon_greedy parameter validation, episode_complete only increments for known episodes
- **safety.rs** — `s.chars().count()` for byte-vs-char ratio
- **explainability.rs** — NaN confidence rejection
- **finetune.rs** — `output_model_path` field, duplicate model_id check, batch_size/max_sequence_length validation
- **aegis.rs** — Quarantine escalation (no overwrite), scan config flags respected, metadata error reporting, empty agent_id warning
- **argonaut.rs** — State machine transition validation, dependency-state checks before Starting, register preserves runtime state, boot timestamps, missing deps error, shutdown_order returns Result
- **sigil.rs** — AuditOnly mode blocks revoked artifacts, policy flags enforced, sign_artifact trust level checks, RevocationEntry validation
- **takumi.rs** — Package name path traversal prevention, URL scheme validation, SHA-256 format validation, duplicate recipe warning, flag deduplication
- **agnova.rs** — Kernel param injection validation, device path validation, hostname/username validation, non-recoverable phase blocking, DHCP/static IP validation

### Fixed — Wayland Compositor
- **wayland.rs** — Restructured `WaylandState` into `WaylandState` + `WaylandInner` to fix `Display::dispatch_clients` borrow conflict; added 5 `GlobalDispatch` impls (WlCompositor, WlShm, WlSeat, WlOutput, XdgWmBase); moved `bind` from `Dispatch` to `GlobalDispatch`; replaced non-existent `ClientId::protocol_id()` with counter-based client ID tracking

### Fixed — CI/CD Workflows
- **ci.yml** — Added `working-directory: userland` to all cargo steps (test, security, benchmarks, quality); fixed cache paths (`target/` → `userland/target/`); fixed benchmark/coverage artifact paths; removed non-existent `TODO.md` from docs check; switched container job from broken `Dockerfile.dev` to production `Dockerfile`; added OpenSSL cross-compile env vars for aarch64 builds
- **fuzzing.yml** — Replaced YAML-breaking heredoc with `printf` one-liner; replaced deprecated `actions-rs/toolchain@v1` with `dtolnay/rust-toolchain@nightly`
- **sbom.yml** — Fixed `PROJECT_ROOT` path; replaced deprecated `actions-rs/toolchain@v1`; added `if-no-files-found: warn`; added result condition to dependency-track job
- **release-automation.yml** — Replaced deprecated `actions-rs/toolchain@v1` with `dtolnay/rust-toolchain@stable`
- **cis-validate.yml** — Fixed report path to absolute `$GITHUB_WORKSPACE/cis-report.json`; replaced `bc` with bash integer arithmetic

### Fixed — Docker
- **Dockerfile** — Bumped Rust 1.77 → 1.85 (edition2024 support); fixed binary name `ai_shell` → `agnsh`; added `curl` for healthcheck
- **Dockerfile.dev** — Replaced heredoc (Docker classic parser incompatible) with `printf` one-liner
- **docker/entrypoint.sh** — Added JSON logging default; fixed `llm_gateway` → `llm_gateway daemon`; added `0.0.0.0` bind defaults for container port forwarding
- **.dockerignore** — Created to exclude `target/`, `.git/`, `docs/` from build context

### Fixed — Scripts
- **scripts/cis-validate.sh** — Fixed `((PASS++))` killing script under `set -e`; replaced `bc` score calculation with pure bash; fixed integer comparison in `print_summary`
- **scripts/generate-sbom.sh** — Fixed `PROJECT_ROOT` (`../../` → `..`)

### Security
- **wasmtime** 27 → 36 — Fixes CVE-2026-27572, CVE-2026-27204 (MEDIUM), CVE-2025-53901, CVE-2025-64345 (LOW)
- **ratatui** — Removed unused dependency, eliminating vulnerable transitive dep `lru 0.12.5` (GHSA-rhfx-m35p-ff5j)

### Changed
- **Benchmarks** — Removed unused `AgentRegistry` import from agent-runtime bench; added missing `aliases` field to ai-shell bench `ShellConfig`

### Status Update
| Metric | Value |
|--------|-------|
| Total Tests | 9072+ (0 failures) |
| Compiler Warnings | 0 |
| CVEs Fixed | 5 |
| CI Workflows Fixed | 5 |

---

## [2026.3.6] - 2026-03-06

### Current Status
| Metric | Value |
|--------|-------|
| Phase 5 Completion | 99% |
| Phase 6 Completion | 100% |
| Phase 6.5 Completion | 100% |
| Phase 6.8 Completion | 100% |
| Test Coverage | ~82% (7200+ tests, 0 failures) |
| Compiler Warnings | 0 |
| Clippy Warnings | 0 |
| CIS Compliance | ~85% |
| Phase 6.7 Completion | 100% |
| Alpha Blocker | Third-party security audit (vendor selection) |

### Added — Phase 6.8: Beta Features (34 Items)

#### RAG & Knowledge (4 items)
- **agent-runtime/vector_store.rs** — Embedded vector store: cosine similarity search, VectorIndex with insert/search/remove, JSON persistence, dimension validation (24 tests)
- **agent-runtime/rag.rs** — RAG pipeline: text chunking with overlap, bag-of-words TF embeddings, retrieval-augmented context formatting for LLM injection (16 tests)
- **agent-runtime/knowledge_base.rs** — System knowledge base: recursive directory indexing, keyword search with TF scoring, source filtering (ManPage/AgentManifest/AuditLog/ConfigFile), stats (17 tests)
- **agent-runtime/file_watcher.rs** — Polling-based file watcher: mtime comparison, recursive watching, glob pattern filtering, WatchEvent stream (15 tests)

#### Advanced Agent Capabilities (5 items)
- **agent-runtime/ipc.rs** — Agent-to-agent RPC: typed RpcRequest/RpcResponse, RpcRegistry for method advertisement, RpcRouter with oneshot channels and timeout support (22 tests)
- **agent-runtime/package_manager.rs** — Agent templates & scaffolding: TemplateRegistry with built-in scanner/monitor templates, variable substitution ({{agent_name}}/{{timestamp}}), file generation (13 tests)
- **agent-runtime/capability.rs** — Capability negotiation: CapabilityRegistry for agent capability advertisement/discovery, schema-compatible matching, supports external agents (AGNOSTIC QA) (20 tests)
- **agent-runtime/supervisor.rs** — Circuit breaker: Closed/Open/HalfOpen states, configurable failure threshold, automatic recovery timeout, half-open probing (14 tests)
- **agent-runtime/service_manager.rs** — Scheduled/cron tasks: 5-field cron expression parser, TaskScheduler with due_tasks/mark_completed, next_run computation (18 tests)

#### Observability Stack (4 items)
- **agnos-common/telemetry.rs** — OpenTelemetry traces: TraceId/SpanId, W3C traceparent header injection/extraction, SpanCollector with OTLP-like JSON export, distributed tracing context propagation (32 tests)
- **agent-runtime/resource_forecast.rs** — Resource forecasting: linear regression on CPU/memory samples, trend detection (Rising/Stable/Falling), breach prediction alerts (22 tests)
- **agent-runtime/http_api.rs** — Prometheus `/v1/metrics/prometheus` endpoint with exposition format; webhook event sink (register/list/delete); audit log forwarding from external agents; agent memory bridge REST API (GET/PUT/DELETE); reasoning trace submission REST API (24 tests)

#### Desktop & Accessibility (5 items)
- **desktop-environment/accessibility.rs** — AT-SPI2 foundation: AccessibilityTree with 24 roles, keyboard navigation (next/prev), screen reader announcements, focus management, high-contrast themes (28 tests)
- **desktop-environment/compositor.rs** — Clipboard integration: ClipboardManager with text/HTML/image/files support, history ring buffer, MIME type detection (12 tests)
- **desktop-environment/security_ui.rs** — Window ownership badges: TrustLevel (System/Verified/Unverified/Untrusted/Sandboxed), SandboxStatus indicators, WindowBadgeManager (12 tests)
- **desktop-environment/wayland.rs** — XDG popup/positioner: PopupManager with create/dismiss/reposition, Edge enum, ConstraintAdjustment flags (14 tests)
- **desktop-environment/gestures.rs** — Multi-touch gestures: GestureRecognizer for tap/double-tap/long-press/swipe/pinch/rotate, configurable thresholds (17 tests)

#### Security Hardening (4 items)
- **agent-runtime/learning.rs** — Behavior anomaly detection: BehaviorBaseline with sliding window stats, sigma-based anomaly detection (Low/Medium/High/Critical severity), multi-agent AnomalyDetector (17 tests)
- **agent-runtime/mtls.rs** — Zero-trust agent networking: CertificateAuthority for issuing/verifying/revoking/rotating agent certificates, expiry detection, MtlsPolicy enforcement (20 tests)
- **agnos-common/secrets.rs** — Secrets rotation automation: RotationPolicy with interval/max_age/notify_before, SecretRotationManager with status checking and scheduling, RotationLog audit trail (20 tests)
- **agent-runtime/integrity.rs** — Runtime integrity attestation: SHA-256 file verification, IntegrityVerifier with baseline creation and tamper detection, IntegrityReport with clean/mismatch/error summary (18 tests)

#### Networking & Integration (3 items + 9 cross-project)
- **llm-gateway/accounting.rs** — LLM token budget sharing: BudgetPool with per-project allocation/consumption/rebalancing, period-based reset, BudgetManager for multi-pool management (22 tests)
- **llm-gateway/rate_limiter.rs** — Gateway Prometheus metrics: GatewayMetrics with per-model request/token/latency/cache tracking, Prometheus exposition format export (12 tests)
- **docker/Dockerfile.python** — Python 3.12 base image with AGNOS agent directories and OpenTelemetry
- **docker/Dockerfile.node** — Node.js 20 base image with AGNOS agent directories
- **docker/envoy-sidecar.yaml** — Envoy sidecar proxy config for service mesh readiness

### Roadmap — Cross-Project Integration (AGNOSTIC + AGNOS)

- Added **9 cross-project integration items** to Phase 6.8 roadmap: unified audit log forwarding, external agent memory bridge, shared OpenTelemetry pipeline, Python/Node.js base images, fleet config for external agents, cross-project reasoning traces, LLM token budget sharing, capability federation
- Added **integration status table** to Consumer Integration section tracking Phase 1-4 progress
- Updated AGNOSTIC roadmap (`/home/macro/Repos/agnostic/docs/development/roadmap.md`) with matching Phase 3 (deep integration, 7 items) and Phase 4 (Docker migration, 3 items) sections
- Both roadmaps now reference shared items with aligned priorities and component mappings

### Added — Phase 6.7: Alpha Polish (14 Items) — [ADR-002](docs/adr/adr-002-agent-runtime-and-lifecycle.md)

#### AI Shell & User Interaction
- **ai-shell/completion.rs** — Tab-completion engine: BTreeSet-based prefix matching for built-in commands, intent keywords, all 34 network tools, dynamic agent/service names; context-aware completions after `start`/`stop`/`agent`/`mode` (16 tests)
- **ai-shell/aliases.rs** — Shell alias manager: set/remove/expand/list/contains, persistent aliases via `ShellConfig.aliases` in `~/.agnsh_config.toml` (12 tests)
- **ai-shell/interpreter.rs** — Pipeline support: `Intent::Pipeline` variant for `cmd1 | cmd2` pipe chains and NL `then` keyword chaining; executed via `sh -c` at `SystemWrite` permission level
- **ai-shell/session.rs** — Question intent wired: `Intent::Question` now routes through `LlmClient::answer_question()` with graceful fallback when LLM Gateway is unreachable

#### Agent Intelligence & Memory
- **agent-runtime/memory_store.rs** — Per-agent persistent KV store: file-backed JSON under `/var/lib/agnos/agent-memory/<agent-id>/`, atomic writes via temp+rename, path traversal prevention (`..`/`/` rejected), 1 MB value limit, 256-byte key limit, tag-based listing, usage tracking (20 tests)
- **agent-runtime/learning.rs** — Conversation context window: `ConversationContext` sliding window of recent interactions per agent, `format_for_llm()` export for LLM injection, import/export for persistence (10 tests)
- **agent-runtime/tool_analysis.rs** — Structured reasoning traces: `TraceBuilder` + `ReasoningTrace` chain-of-thought logging with per-step rationale, tool calls, output, timing, and status; `format_trace()` for human-readable display (12 tests)

#### Observability & Debugging
- **ai-shell/dashboard.rs** — Agent activity dashboard: htop-style TUI view with agent ID, status, CPU%, memory, task count, errors, last action; `DashboardClient` fetches from Agent Runtime API `/v1/agents` (14 tests)
- **ai-shell/audit.rs** — Structured event log viewer: `AuditViewer` with `AuditFilter` (agent, action, approved, time range, limit); tabular output formatting (8 tests)
- **agent-runtime/supervisor.rs** — Agent output capture: `OutputCapture` ring buffer for stdout/stderr with `tail(n)`, `filter_stream()`, `format_display()` (10 tests)
- **agent-runtime/http_api.rs** — Enriched health endpoint: `/v1/health` now returns component status (LLM Gateway reachability, agent registry), system metrics (hostname, load average, memory, disk)

#### Configuration & Operations
- **agent-runtime/lifecycle.rs** — Agent hot-reload: `LifecycleEvent::ConfigReloaded` variant + `reload_config()` method with diff-based change detection; hooks notified of changed fields without agent restart (8 tests)
- **agent-runtime/service_manager.rs** — Declarative fleet config: `FleetConfig` TOML-defined desired state with `ReconciliationPlan` (start/stop/unchanged); `from_file()` async loader, `reconcile()` against running services (12 tests)
- **agnos-common/config.rs** — Environment profiles: `EnvironmentProfile` (dev/staging/prod) with bind address, log level, security mode, auto-approve, max agents, audit verbosity; `from_env()` reads `AGNOS_PROFILE` env var (16 tests)

### Added — Phase 6: Agent Intelligence & Multi-Modal (3 New Modules)

- **agent-runtime/swarm.rs** — Swarm intelligence protocols: consensus voting (Majority/SuperMajority/Unanimous/MinVotes/MinPercent quorum rules), task decomposition (DataParallel/Pipeline/FunctionalSplit/Redundant strategies), stigmergy signals with exponential decay, aggregation strategies (Merge/Vote/Concatenate/BestScore) (19 tests)
- **agent-runtime/learning.rs** — Agent learning and adaptation: performance profiling with action outcome tracking, UCB1 (Upper Confidence Bound) strategy selection for exploration/exploitation balance, capability scoring with exponential moving average, score trend detection (13 tests)
- **agent-runtime/multimodal.rs** — Multi-modal agent support: Modality enum (Text/Vision/Audio/ToolUse/StructuredData/Code), ModalityProfile with cost estimation, ContentBlock for mixed-content messages, ModalityRegistry with factory methods (text_only/vision_capable/full_multimodal), message validation against modality profiles (14 tests)

### Added — LLM Tool Output Analysis Pipeline

- **agent-runtime/tool_analysis.rs** — LLM-based network tool output analysis: tool-specific system prompts for port scan/DNS/vuln scan/trace/capture analysis, structured response parsing (SUMMARY/RISK/FINDINGS/RECOMMENDATIONS format), FindingSeverity levels (Critical/High/Medium/Low/Info), HTTP integration with LLM Gateway on port 8088 (15 tests)

### Added — Wayland Dispatch Traits (Wire Protocol Handlers)

- **desktop-environment/wayland.rs** — Full `wayland-server` `Dispatch` trait implementations behind `wayland` feature flag:
  - `wl_compositor` — creates wl_surface instances with per-surface SurfaceData
  - `wl_surface` — commit, destroy, attach, damage, frame callbacks
  - `wl_shm` / `wl_shm_pool` / `wl_buffer` — shared memory buffer pipeline
  - `wl_seat` — input device capability advertising
  - `wl_output` — screen geometry/mode/scale via bind() hook
  - `xdg_wm_base` — XDG Shell entry point, xdg_surface creation
  - `xdg_surface` — get_toplevel, ack_configure
  - `xdg_toplevel` — title, app_id, maximize/fullscreen/minimize, move/resize, size constraints
  - `init_globals()` for registering all protocol objects on the display
  - `dispatch()` now calls `display.dispatch_clients()` for real wire protocol

### Added — Network Tool Agent Wrappers (7 Wrapper Structs)

- **agent-runtime/network_tools.rs** — Dedicated agent wrapper structs with typed builder APIs:
  - `PortScanner` — wraps nmap/masscan with ScanProfile (Quick/Standard/Thorough/Stealth), custom ports, returns `Vec<DiscoveredHost>` (5 tests)
  - `DnsInvestigator` — wraps dig/dnsrecon with record type filtering, custom nameserver, enumeration mode, returns `Vec<DnsRecord>` (3 tests)
  - `NetworkProber` — wraps traceroute/mtr/nmap with max hops, ping count, ping sweep, returns `Vec<TraceHop>` or `Vec<DiscoveredHost>` (2 tests)
  - `VulnAssessor` — wraps nuclei/nikto with severity filter, tag filter (2 tests)
  - `TrafficAnalyzer` — wraps tcpdump/tshark/ngrep with interface, BPF filters, packet count (3 tests)
  - `WebFuzzer` — wraps gobuster/ffuf with wordlist, extensions, threads, status codes (2 tests)
  - `SocketInspector` — wraps ss with listening/TCP/UDP filters, returns `Vec<SocketEntry>` (3 tests)
  - Network tools tests: 60 → 81

### Added — Hardware Acceleration Module

- **llm-gateway/acceleration.rs** — GPU/NPU detection and inference optimization:
  - `AcceleratorType` enum: Cpu, CudaGpu, RocmGpu, MetalGpu, IntelNpu, AppleNpu with throughput multipliers
  - `QuantizationLevel` enum: FP32/FP16/BF16/Int8/Int4 with memory reduction factors
  - `ShardingStrategy` enum: None/PipelineParallel/TensorParallel/DataParallel with min device counts
  - `AcceleratorRegistry`: system probing (nvidia-smi, rocm-smi, /sys/class/misc/intel_npu, /proc/device-tree), best device selection, memory estimation, automatic sharding plan generation
  - `ShardingPlan` with memory fitting validation
  - `InferenceConfig` for per-request acceleration settings
  - 43 tests

### Added — Remaining Network Tools (9 New Variants)

- **agent-runtime/network_tools.rs** — Expanded from 23 to 32 tool variants:
  - `netdiscover` (ARP scanning, Medium risk), `termshark` (TUI packet inspection, Critical), `bettercap` (network MITM analysis, Critical, --caplet validation)
  - `dnsx` (fast DNS toolkit, Medium), `fierce` (DNS zone traversal, High)
  - `wfuzz` (web fuzzer, High), `sqlmap` (SQL injection, Critical, --os-shell/--os-cmd/--file-write validation)
  - `aircrack-ng` (802.11 analysis, Critical, NET_RAW+NET_ADMIN), `kismet` (wireless detector, Critical, NET_RAW+NET_ADMIN)
  - Network tools tests: 81 → 100

### Added — Interactive API Explorer

- **docs/api/explorer.html** — Self-contained HTML/CSS/JS interactive API documentation:
  - Dark theme, search/filter, color-coded method badges
  - 11 endpoints: LLM Gateway (port 8088, 4 endpoints) + Agent Runtime (port 8090, 7 endpoints)
  - Per-endpoint: request/response schemas, example JSON, "Try It" panel with editable URL/body and live fetch()
  - No external dependencies

### Added — Phase 6.5: OS-Level Features (12 New Modules)

- **agnos-sys/bootloader.rs** — systemd-boot + GRUB2 auto-detection, boot entry parsing, kernel cmdline validation, timeout management (27 tests)
- **agnos-sys/journald.rs** — systemd journal integration, JSON entry parsing, filtering by unit/priority/time/boot, vacuum, streaming follow (30 tests)
- **agnos-sys/udev.rs** — udev device management, `udevadm` output parsing, rule rendering/validation, device monitoring (26 tests)
- **agnos-sys/fuse.rs** — FUSE mount management, `/proc/mounts` parsing, overlayfs for agent sandboxing, option rendering (32 tests)
- **agnos-sys/pam.rs** — PAM authentication, user/session management, `/etc/passwd` parsing, PAM config parse/render roundtrip (40 tests)
- **agnos-sys/update.rs** — A/B system update slot management, CalVer version comparison, manifest verification, rollback logic (37 tests)
- **agnos-sys/certpin.rs** — TLS certificate pinning with SPKI SHA-256 pins, ASN.1 DER parsing, pin verification, HPKP header generation, default pins for OpenAI/Anthropic/Google (38 tests)
- **agnos-sys/ima.rs** — IMA/EVM file integrity, measurement parsing from sysfs, policy rule builder, xattr verification (31 tests)
- **agnos-sys/tpm.rs** — TPM 2.0 PCR read/extend, sealed secrets, measured boot verification, hardware RNG (23 tests)
- **agnos-sys/secureboot.rs** — UEFI secure boot state detection, key enrollment, kernel module signing verification (18 tests)
- **agent-runtime/network_tools.rs** — Network tool framework with 32 tool types, 7 typed agent wrappers (PortScanner, DnsInvestigator, NetworkProber, VulnAssessor, TrafficAnalyzer, WebFuzzer, SocketInspector), target validation, dangerous arg rejection, risk levels, sandboxed execution, output parsers (100 tests)
- **desktop-environment/wayland.rs** — Wayland protocol abstraction layer (feature-gated), SHM buffers, xdg_shell tracking, surface map, seat capabilities, input event mapping, full Dispatch trait implementations for wl_compositor/wl_surface/wl_shm/wl_seat/wl_output/xdg_wm_base/xdg_surface/xdg_toplevel (58 tests)

### Added — LLM Gateway Certificate Pinning Integration

- Wired `certpin` module into LLM Gateway provider health checks
- `CertPinSet` loaded at startup (default pins for cloud LLM providers)
- Pin verification runs during background health check loop
- Support for enforce mode (hard fail) and report-only mode (log warnings)
- Startup warning for pins expiring within 30 days (12 tests)

### Added — AI Shell: 5 New Natural Language Intents

- **JournalView** — "show journal logs", "view logs for llm-gateway", "show error logs since 1h"
- **DeviceInfo** — "list devices", "show usb devices", "device info for /dev/sda"
- **MountControl** — "list mounts", "unmount /mnt/agent-data", "show fuse mounts"
- **BootConfig** — "list boot entries", "show bootloader", "set default boot entry"
- **SystemUpdate** — "check for updates", "apply system update", "rollback update"
- Total AI Shell intents: 25+ (41 new tests)

### Added — Engineering Backlog (32 Items, All Complete)

- **6 P0 crash/security fixes**: unwrap panics, injection, path traversal, secret zeroing
- **12 P1 performance/correctness fixes**: atomic rate limiting, borrow-based inference API, lock snapshotting, rollback size bounds, TOCTOU elimination, overflow checks, audit chain verification
- **14 P2 polish items**: blit clipping, O(1) task lookup, O(n) result pruning, dead agent eviction, Debug derives, audit log rotation, crypto hash, TimedOut variant

### Security — Code Audit Cycle (March 6, 2026)

Comprehensive security, performance, and correctness audit across all 6 crates. 80+ findings identified, prioritized by severity, all Critical and High items fixed.

#### Critical Security Fixes
- **Shell injection in certpin.rs**: Replaced `sh -c` with direct process spawning + stdin pipes for openssl commands; SPKI hash now computed in Rust via `sha2::Sha256` instead of piping through sha256sum
- **nftables rule injection in netns.rs**: Validate `remote_addr` as IP/CIDR, reject shell metacharacters (`;|&\`$(){}` etc.), skip rules with invalid addresses
- **Seccomp per-agent rules not wired**: `apply_seccomp()` ignored `SandboxConfig.seccomp_rules`; now builds custom BPF filter from per-agent Allow/Deny/Trap rules via new `create_custom_seccomp_filter()` + `syscall_name_to_nr()` mapping (100+ syscalls)
- **Predictable temp files in netns.rs**: Replaced `/tmp/agnos-nft-{name}.conf` with UUID-based paths under `/run/agnos/`

#### High Security Fixes
- **LLM Gateway bound to 0.0.0.0**: Now defaults to `127.0.0.1` (configurable via `AGNOS_GATEWAY_BIND` env var)
- **Agent Runtime API bound to 0.0.0.0**: Now defaults to `127.0.0.1` (configurable via `AGNOS_RUNTIME_BIND` env var)
- **CORS allowed any origin**: Restricted to `http://localhost*` and `http://127.0.0.1*` origins
- **Bearer token unwrap panic**: Replaced `auth_str.strip_prefix("Bearer ").unwrap()` with safe `unwrap_or("")`
- **Production unwraps in HTTP API**: Replaced `serde_json::to_value().unwrap()` with proper error responses (500)
- **Edited commands bypassed risk re-assessment**: `approval.rs` now re-runs `analyze_command_permission()` when the command binary changes during editing
- **Exponential backoff unbounded**: Capped at 300 seconds (5 minutes) to prevent u64 overflow and unreasonable delays

#### Performance Fixes
- **Cache write lock contention**: `LlmCache::get()` now uses `read()` instead of `write()` lock
- **Small type Copy derives**: Added `Copy` to `WindowState` and `Rectangle` (4-8 bytes each)
- **O(n) voter membership**: `eligible_voters` changed from `Vec` to `HashSet` for O(1) contains
- **O(n²) dependency checks**: `get_ready_subtasks()` and `assign_subtask()` build `HashMap` for O(1) dependency lookup
- **Repeated syscall**: `sysconf(_SC_CLK_TCK)` cached in `OnceLock` (value never changes at runtime)
- **O(n) front removal**: `recent_outcomes` changed from `Vec` to `VecDeque` for O(1) pop_front

#### Correctness Fixes
- **Swallowed audit log errors**: All 6 `let _ = audit_log()` sites in supervisor.rs now log warnings on failure
- **LUKS key failure silently ignored**: `sandbox.rs` now returns `Err` instead of `Ok(())` when `LuksKey::generate()` fails
- **Vote percentage truncation bias**: `swarm.rs` now uses `.round()` before `as u8` cast to prevent systematic rounding-down
- **Unused variable warning**: Fixed `s1` in desktop-environment wayland test

#### New in agnos-sys/security.rs
- `pub fn syscall_name_to_nr(name: &str) -> Option<u32>` — maps 100+ common x86_64 syscall names to numbers
- `pub fn create_custom_seccomp_filter(base_allowed, extra_allowed, denied) -> Result<Vec<u8>>` — builds BPF filter with per-syscall Allow/Kill/Trap actions
- `pub const SECCOMP_RET_ALLOW/SECCOMP_RET_KILL_PROCESS/SECCOMP_RET_TRAP` — now public for use by agent-runtime

### Changed

- Phase 6 completion: 30% → 100% (agent intelligence, multi-modal, swarm, LLM analysis, tool wrappers, hardware acceleration, all networking tools)
- agent-runtime lib.rs: added module declarations and re-exports for swarm, learning, multimodal
- agent-runtime tests: 719 → 843 (lib, +2 ignored seccomp integration tests)
- agnos-sys tests: 825 → 831 (lib, +6 new custom seccomp/syscall mapping tests)
- llm-gateway lib.rs: added acceleration module and AcceleratorRegistry re-export
- llm-gateway tests: 206 → 249 (lib)
- desktop-environment tests: 576 → 593 (lib)
- NetworkToolRunner now derives Debug
- ALL_TOOLS expanded from 23 to 32 variants
- Roadmap fully updated to reflect Phase 6.5 completion and all new modules
- Clippy warnings: 82 → 0 (auto-fix + manual fixes)
- `DeviceSubsystem::from_str` / `DeviceEvent::from_str` renamed to `::parse` (clippy `should_implement_trait`)
- `SerialCounter::next` renamed to `::next_serial` (clippy `should_implement_trait`)
- `SeatCapabilities::to_bitmask` / `ModifierState::to_raw` now take `self` by value (Copy types)
- `&PathBuf` → `&Path` in agent-runtime CLI handlers

## [2026.3.5] - 2026-03-05

### Current Status
| Metric | Value |
|--------|-------|
| Phase 5 Completion | 98% |
| Test Coverage | ~80% (4581 tests, 0 failures, 7 ignored) |
| Compiler Warnings | 0 |
| CIS Compliance | ~85% |
| P0/P1 Stubs | 0 |
| Alpha Blocker | Third-party security audit (vendor selection) |

### Changed (Versioning)
- Adopted Calendar Versioning (CalVer) scheme: `YYYY.M.D` format, patches as `-N`
- Created `VERSION` file at repository root as single source of truth
- Shell scripts (`build-iso.sh`, `agnos-update.sh`, `agpkg`, `entrypoint.sh`) now read from `VERSION` file
- Makefile reads version from `VERSION` file
- Dockerfile copies `VERSION` to `/etc/agnos/VERSION` for runtime access
- Updated all hardcoded `0.1.0` references across Cargo.toml, kernel modules, package specs, CI workflows, and docs

### Added (March 5, 2026 — Final Coverage Push to ~80%)

- **Final test coverage push (+169 tests, 4412 → 4581)**:
  - agnos-sys: +30 (security 15, llm 15), agent-runtime: +14 (resource), ai-shell: +14 (llm)
  - agnos-common: +29 (error 14, lib 15), desktop-environment: +26 (compositor 13, ai_features 13)
  - Fixed flaky `test_next_handle_never_reuses` (global atomic race in parallel tests)
  - Estimated coverage: ~79% → ~80%

### Added (March 5, 2026 — System Tests & Load Tests)

- **End-to-end system tests** (`agent-runtime/tests/system_tests.rs`, 15 tests):
  - Full agent lifecycle via HTTP API (register → heartbeat → get → list → deregister)
  - Multi-agent registration (10 agents), concurrent registrations (50), health endpoint under load (100 calls)
  - Orchestrator + HTTP integration, task lifecycle, priority scheduling, overdue detection
  - Metrics aggregation validation, input validation (empty name, long name)

- **Load/stress tests** (`agent-runtime/tests/load_tests.rs`, 15 tests):
  - 100 concurrent agent registrations, 100 concurrent task submissions
  - Mixed priority flood (200 tasks), rapid heartbeats (1000 total)
  - Register-deregister churn (50 cycles), concurrent task cancellation
  - Queue stats consistency under concurrent ops, large payload handling (1MB JSON)
  - Overdue detection (100 tasks), agent metrics aggregation (100 agents)
  - Concurrent result storage (200 results), task dependency chains

- **Desktop E2E system tests** (expanded `desktop-environment/src/system_tests.rs`, +29 tests, 40 total):
  - Full desktop startup sequence, multi-window workspace management
  - Security alert escalation, permission request flows, override request flows
  - AI context with 5 agents, HUD lifecycle, screen lock interactions
  - Security level transitions, emergency kill switch, file manager navigation
  - Quick settings toggle, compositor window operations, full teardown sequence
  - Cross-component: context detection, smart placement, HUD overlay, security+AI combined

### Added (March 5, 2026 — P3 Completions, Test Coverage Push)

- **AgentControl trait implemented** (`agent-runtime/src/agent.rs`):
  - `check_health()`: process liveness via `kill(pid, 0)` signal check
  - `get_resource_usage()`: delegates to existing `resource_usage()` method
  - `stop(reason)`: delegates to `Agent::stop()`
  - `restart()`: stop + reset to Pending + start sequence

- **Prompt right-side confirmed complete** (`ai-shell/src/prompt.rs:351`):
  - `render_right()` displays execution time + HH:MM:SS clock
  - Already tested — no code changes needed

- **Test coverage push (+1187 tests, 3166 → 4353)** across two rounds:
  - Round 1 (+513): agnos-sys (+65), llm-gateway (+92), agent-runtime (+80), ai-shell (+51), desktop-environment (+44)
  - Round 2 (+674): agnos-common (+65: secrets 18, telemetry 22, audit 25), agnos-sys (+37: agent 16, security 21), agent-runtime (+85: supervisor 20, sandbox 25, orchestrator 20, resource 20), llm-gateway (+76: providers 25, main 20, cache 15, accounting 16), ai-shell (+61: interpreter 20, session 21, security 20), desktop-environment (+53: security_ui 18, apps 17, shell 18)
  - Estimated coverage: ~62% → ~78% (target: 80% for Alpha)
  - All 4,353 tests passing, 0 failures, 0 warnings, 7 ignored (require root)

### Added (March 5, 2026 — CIS Hardening, Security Cleanup, Roadmap Cleanup)

- **CIS benchmark compliance raised to ~85%** (from ~75%):
  - **Kernel config hardening** (all 3 defconfigs: 6.6-lts, 6.x-stable, config/):
    - `CONFIG_USB_STORAGE=n` — CIS 1.1.6 (attack vector reduction)
    - `CONFIG_FIREWIRE=n`, `CONFIG_FIREWIRE_OHCI=n` — CIS 1.1.7 (DMA attack prevention)
    - `CONFIG_THUNDERBOLT=n` — CIS 1.1.8 (DMA attack prevention)
    - `CONFIG_SCTP=n`, `CONFIG_RDS=n`, `CONFIG_TIPC=n`, `CONFIG_DCCP=n` — CIS 3.4.x
    - 7 unused filesystems disabled: CRAMFS, FREEVXFS, JFFS2, HFS, HFSPLUS, UDF, NFSD
    - `CONFIG_SECURITY_APPARMOR=y` added
    - Boot cmdline: `audit=1 audit_backlog_limit=8192` added
  - **New sysctl hardening config** (`config/sysctl/99-agnos-hardening.conf`):
    - CIS 3.1.x: source route rejection, ICMP broadcast ignore, SYN cookies, reverse path filter, martian logging
    - CIS 3.2.x: IPv6 source route, redirect, router advertisement controls
    - Kernel hardening: `dmesg_restrict=1`, `kptr_restrict=2`, `yama.ptrace_scope=2`, `unprivileged_bpf_disabled=1`, `perf_event_paranoid=3`
    - Filesystem: `suid_dumpable=0`, protected symlinks/hardlinks/fifos/regular
  - **Init script updated** (`config/init/agnos-init.sh`): loads sysctl config, sets /tmp sticky bit (CIS 1.1.10)
  - **CIS benchmarks doc updated** (`docs/security/cis-benchmarks.md`): added controls 1.1.6-1.1.10, 3.1.4-3.1.9, 3.2.3, sysctl hardening section

- **Redundant security wrapper removed** (`agnos-sys/src/security.rs`):
  - Removed `enter_network_namespace()` — specialized duplicate of `create_namespace(NamespaceFlags::NETWORK)`, called nowhere except its own `#[ignore]` test
  - Removed corresponding test (ignored tests: 8 → 7)

- **Roadmap P3 items resolved**:
  - GPU vendor detection: confirmed already implemented (NVIDIA/AMD/Intel via nvidia-smi, rocm-smi, sysfs)
  - Feature flags wiring: confirmed N/A (no feature flags exist in desktop-environment)
  - Redundant security wrappers: removed (see above)

### Added (March 5, 2026 — System Benchmarks, Metrics, Dead Code Cleanup)

- **System-level performance benchmarks**:
  - `llm-gateway/benches/system_bench.rs` (699 lines, 6 benchmark groups):
    cache throughput (10/100/500 entries), cache hit/miss ratio, token accounting
    throughput (1/10/50 agents), provider selection overhead, end-to-end inference
    pipeline (mock), cache expiry cleanup
  - `ai-shell/benches/system_bench.rs` (514 lines, 6 benchmark groups):
    session lifecycle, multi-command pipeline (10/50/100 commands), prompt rendering
    pipeline, intent classification throughput (10/50/100/500 inputs), history search
    (100/500/1000/5000 entries), explain pipeline
  - `llm-gateway/src/lib.rs`: New library target re-exporting `cache`, `accounting`,
    `providers` modules for benchmark access
  - Total benchmarks: 36 micro + 22 system-level = 58 across 7 bench executables

- **Performance benchmarks documentation** (`docs/development/performance-benchmarks.md`):
  - Running benchmarks (all, per-package, filtered, baselines, CI mode)
  - Micro-benchmark inventory (36 benchmarks across 4 packages)
  - System-level benchmark inventory (22 benchmarks across 3 packages)
  - Performance targets table (agent spawn, shell response, IPC, cache, memory, boot)
  - CI integration guidance (Criterion HTML reports, regression tracking)

- **Metric dashboard endpoints**:
  - LLM Gateway `GET /v1/metrics` (port 8088): cache stats (total/active/expired
    entries), token accounting (agents, prompt/completion/total tokens), provider
    health (name, available, healthy, consecutive failures)
  - Agent Runtime `GET /v1/metrics` (port 8090): total agents, agents by status,
    uptime, average CPU percent, total memory MB
  - `LlmGateway::cache_stats()` and `accounting_stats()` public methods
  - `AgentMetricsResponse` struct with serde support
  - 4 new tests for metrics endpoints (empty, with agents + heartbeats)

### Fixed (March 5, 2026 — Dead Code Cleanup)

- **Eliminated all 118 compiler warnings** (0 remaining):
  - Removed unused imports across all 6 crates:
    - agent-runtime: `debug`/`error`/`Uuid`/`AgentType`/`MessageType`/`HashMap`/`warn`/`PathBuf`/`Path`/`AgentEvent`/`Agent`
    - ai-shell: `anyhow`/`Style`/`Confirm`/`MultiSelect`/`FsAccess`/`NamespaceFlags`/`Write`/`PermissionLevel`/`Input`
    - desktop-environment: `error`/`warn` from tracing in 5 files
    - Added `#[cfg(test)]` imports for `Uuid`/`MessageType` in `agent-runtime/src/ipc.rs`
  - Removed unused `show_battery: bool` field from `PromptConfig` (ai-shell/src/prompt.rs)
  - Removed unused optional dependencies `git2` and `battery` from ai-shell/Cargo.toml
  - Removed unused `chrono` import from ai-shell/src/prompt.rs
  - Fixed unreachable pattern: `libc::EAGAIN | libc::EWOULDBLOCK` → `libc::EAGAIN` (same value on Linux) in agnos-sys/src/lib.rs
  - Fixed `let mut child` → `let child` in agent-runtime/src/agent.rs
  - Prefixed unused struct fields with underscore: `_config` (audit.rs), `_ipc`/`_message_rx` (agent.rs, ipc.rs), `_uid`/`_gid`/`_euid` (security.rs), `_config`/`_security`/`_output` (session.rs), `_theme` (ui.rs)
  - Added `#[allow(dead_code)]` for API surface items: `check_result`, `memory_max`/`pids`, `unload_model`, `GoogleProvider::new`, `clear`, `reset_all`/`list_agents`, `block_pattern`/`set_auto_approve_low_risk`/`batch_approve`, approval enum variants
  - Added `#![allow(dead_code, unused_mut, unused_imports)]` to desktop-environment (P3 Wayland compositor stub)
  - Prefixed unused variables with underscore: `_context`, `_app_id`, `_from`, `_p`, `_risk`, `_request`, `_config` (wasm_runtime)

- **Test count**: 3056 → 3166 (+110 tests), 0 failures, 8 ignored (require root)

### Added (March 5, 2026 — P2 Implementation Pass)

- **Google Gemini LLM provider** (`llm-gateway/src/providers.rs`):
  - Full HTTP API integration: `infer()`, `infer_stream()` (SSE), `list_models()` via Gemini REST API
  - Supports `generateContent` and `streamGenerateContent` endpoints
  - 14 new tests covering construction, inference, streaming, error paths, trait object usage

- **Cloud provider graceful degradation** (`llm-gateway/src/main.rs`):
  - `ProviderHealth` struct tracking per-provider health (consecutive failures, last check time)
  - `select_provider()` now skips unhealthy providers, tries healthy ones first
  - `infer()` retries up to 2 additional providers on failure with automatic health recording
  - Background health check loop (every 30s) pings providers via `list_models()`
  - 3 consecutive failures → mark unhealthy; 1 success → restore healthy
  - 20 new tests

- **Agent resource quota enforcement** (`agent-runtime/src/supervisor.rs`):
  - `ResourceQuota` struct with configurable thresholds: `memory_warn_pct` (80%), `memory_kill_pct` (95%), `cpu_throttle_pct` (90%)
  - `check_resource_limits()` now enforces quotas: warning + audit at warn threshold, SIGKILL + audit at kill threshold
  - CPU rate tracking between monitoring intervals for throttle detection
  - `set_quota()`/`get_quota()` for runtime tuning
  - Quota cleanup on agent unregister
  - 15 new tests

- **Structured logging** (all binaries):
  - Converted key log sites in llm-gateway to structured tracing fields (`model=`, `agent_id=`, `tokens=`, `error=`)
  - All 4 binaries support `AGNOS_LOG_FORMAT=json` for production JSON output

- **IPC connection backpressure** (`agent-runtime/src/ipc.rs`):
  - ACK/NACK wire protocol: server sends 1-byte response (0x01 ACK, 0x02 NACK_QUEUE_FULL, 0x03 NACK_INVALID)
  - Connection semaphore (max 64 concurrent connections per agent socket)
  - `try_send()` for non-blocking queue-full detection
  - 4 new tests (backpressure NACK, constants, connection limit)

- **Expanded fuzz targets** (`userland/fuzz/`):
  - `fuzz_ipc_framing.rs` — length-prefixed message framing with round-trip validation
  - `fuzz_provider_response.rs` — response parsing for all 5 LLM providers
  - `fuzz_secrets_parse.rs` — SecretValue JSON parsing round-trip
  - Fixed pre-existing compile error in `fuzz_llm_inference.rs`

- **Test count**: 2235 → 3056 (+821 tests), 0 failures, 8 ignored (require root)

### Fixed (March 4, 2026 — Test Suite & Compilation Fixes)

- **Fixed 4 compilation errors in test code**:
  - `agent-runtime/Cargo.toml`: Added missing `tempfile = "3"` dev-dependency
  - `desktop-environment/src/compositor.rs`: Added `Default` impl for `WindowState` enum (returns `Normal`)
  - `desktop-environment/src/compositor.rs`: Added `Window`, `Application`, `System`, `User` variants to `ContextType` enum
  - `desktop-environment/src/security_ui.rs`: Added `Info` variant to `ThreatLevel` enum (lowest severity)
  - `desktop-environment/src/main.rs`: Fixed `test_window_state_defaults` to test enum equality instead of nonexistent struct fields

### Added (March 4, 2026 — Test Coverage Push: 46% → 65%+)

- **1020 new tests** across all packages (1215 → 2235 total), 0 failures, 8 ignored (require root)
- **ai-shell** (185 → 319 tests):
  - `session.rs`: 67 tests covering Session creation, builtins (help/mode/history/clear/exit), mode switching (human/ai/auto/strict), shell command execution, cd handling, process spawning, build_prompt
  - `prompt.rs`: 32 tests covering all 7 PromptModule types (AiMode, Directory, GitBranch, ExecutionTime, ExitStatus, Character, Context), PromptRenderer, PromptConfig defaults, parse_format
  - `ui.rs`: 13 tests covering Ui construction, all show_* output methods
  - `approval.rs`: 21 tests covering RiskLevel, is_blocked for all request types, assess_risk for system paths and batch sizes, auto-approve/auto-deny async paths
  - `interpreter.rs`: 30 tests covering parse for all intent types, translate error paths, explain for mv/cp/top/du/grep/find
- **desktop-environment** (161 → 268 tests):
  - `main.rs`: 16 tests covering parse_cpu_line, read_memory_usage, read_disk_usage, read_cpu_usage, DesktopEnvironment new/initialize/shutdown
  - `apps.rs`: 55 tests covering AppWindow, TerminalApp, FileManagerApp, AgentManagerApp, AuditViewerApp, ModelManagerApp, DesktopApplications, all AppError/AppType variants
  - `ai_features.rs`: 30 tests covering detect_context_type, update_context events, proactive_suggestions filtering, dismiss_suggestion, context history cap, smart_window_placement, agent HUD
- **agent-runtime** (116 → 239 tests):
  - `agent.rs`: 17 tests covering AgentHandle, AgentStatus variants, /proc/self reads (VmRSS, CPU time, FDs, threads), Agent::new, message passing
  - `resource.rs`: 17 tests covering ResourceManager memory/CPU/GPU allocation and release, GpuDevice
  - `supervisor.rs`: 30 tests covering CgroupController (path generation, read/write with tempdir, destroy), HealthCheckConfig, Supervisor clone/register/health, process alive checks
  - `orchestrator.rs`: 27 tests covering TaskPriority ordering, TaskResult serialization, QueueStats, submit/cancel/status, score_agent
  - `registry.rs`: 20 tests covering extract_capabilities, Registry CRUD, RegistryStats, async register/unregister/update
- **agnos-common** (104 → 168 tests):
  - `secrets.rs`: 20 tests covering EnvBackend, FileBackend (encrypt/decrypt roundtrip, wrong key), VaultBackend URLs, SecretInjector
  - `telemetry.rs`: 24 tests covering TelemetryCollector, event/counter/gauge/timing recording, VecDeque eviction, crash reports, flush, system info helpers, serde roundtrips
  - `llm.rs`: 14 tests covering InferenceRequest validate() clamping, prompt truncation, InferenceResponse, ModelInfo, CloudProvider debug redaction, TokenUsage
- **llm-gateway** (47 → 145 tests):
  - `http.rs`: 37 tests including 14 axum integration tests (GET /v1/health, GET /v1/models, POST /v1/chat/completions with auth, 401/404/500 error paths)
  - `providers.rs`: 22 tests covering OllamaProvider/LlamaCppProvider (infer graceful failure, stream channels, trait objects, Arc usage)
  - `main.rs`: 46 tests covering LlmGateway methods, multi-agent token accounting, config edge cases, SharedSession

### Added (March 4, 2026 — Phase 6.5 P0 Kernel Security Features)

- **Audit subsystem bindings** (`agnos-sys/src/audit.rs`):
  - `AuditHandle` wrapping Linux netlink audit socket (AF_NETLINK, NETLINK_AUDIT)
  - `AuditConfig` with netlink and `/proc/agnos/audit` support
  - `AuditStatus` query via AUDIT_GET, enable/disable via AUDIT_SET
  - `AuditRule` add/delete (FileWatch, SyscallWatch types) with validation
  - `RawAuditEntry` parsing from AGNOS proc interface (JSON hash chain)
  - `agnos_audit_log_syscall()` — custom AGNOS syscall (nr 520) fast path
  - 15 tests (8 ignored requiring CAP_AUDIT_CONTROL)
- **MAC profiles (AppArmor/SELinux)** (`agnos-sys/src/mac.rs`):
  - `detect_mac_system()` — auto-detects active LSM from `/sys/kernel/security/lsm`
  - `MacSystem` enum: SELinux, AppArmor, None
  - `AgentMacProfile` with SELinux contexts (`system_u:system_r:agnos_agent_{type}_t:s0`) and AppArmor profiles
  - SELinux: get/set mode, get/set context (current + on_exec), load/remove modules (semodule)
  - AppArmor: load profiles (`.load` interface), change_profile (`/proc/self/attr/current`)
  - `apply_agent_mac_profile()` — one-call auto-detect + apply
  - 20 tests
- **Network segmentation** (`agnos-sys/src/netns.rs`):
  - Per-agent network namespaces with veth pairs and IP configuration
  - `NetNamespaceConfig` with auto-generated IPs (10.100.{hash%255}.{1,2}/30)
  - `FirewallPolicy` + `FirewallRule` with nftables integration
  - `generate_nftables_ruleset()` — pure function for fully testable nft rules
  - NAT support, DNS forwarding, established connection tracking
  - 18 tests (1 ignored requiring root)
- **dm-verity rootfs integrity** (`agnos-sys/src/dmverity.rs`):
  - `VerityConfig` with SHA-256/SHA-512 hash algorithms
  - `verity_format()`, `verity_open()`, `verity_close()`, `verity_status()`, `verity_verify()`
  - Root hash validation (hex-only, correct length for algorithm)
  - `verity_supported()` — checks kernel module + veritysetup availability
  - `read_stored_root_hash()` — reads from `/etc/agnos/verity-root-hash`
  - 12 tests (1 ignored requiring root)
- **LUKS encrypted volumes** (`agnos-sys/src/luks.rs`):
  - Per-agent LUKS2-encrypted loopback volumes (aes-xts-plain64, argon2id)
  - `LuksConfig`, `LuksCipher`, `LuksPbkdf`, `LuksFilesystem` (ext4/xfs/btrfs)
  - `LuksKey` — wraps `Vec<u8>` with zeroing on Drop, `generate()` via `getrandom`
  - `setup_agent_volume()` / `teardown_agent_volume()` — high-level lifecycle
  - Volume naming: `agnos-agent-{id}`, mount at `/var/lib/agnos/agents/{id}/data/`
  - 16 tests (1 ignored requiring root)
- **Sandbox integration** (`agent-runtime/src/sandbox.rs`):
  - `Sandbox` struct gains `netns_handle` and `luks_name` fields
  - New apply ordering: encrypted storage → MAC → Landlock → seccomp → network → audit
  - `apply_encrypted_storage()` — LUKS mount before Landlock locks filesystem
  - `apply_mac_profile()` — MAC context before seccomp blocks /proc/self/attr/ writes
  - `build_firewall_policy()` — translates `NetworkPolicy` to nftables `FirewallPolicy`
  - `emit_audit_event()` — logs sandbox lifecycle via AGNOS audit syscall
  - `teardown()` — cleans up netns + LUKS on agent unregistration
  - `NetworkAccess::Restricted` now creates full netns with nftables (replaces TODO)
  - 12 new integration tests (backward-compatible serialization verified)
- **Supervisor audit integration** (`agent-runtime/src/supervisor.rs`):
  - `unregister_agent()` now cleans up network namespaces and LUKS volumes
  - `handle_unhealthy_agent()` emits audit events
  - Audit events for agent_unregistered and agent_unhealthy
- **New types in `agnos-common/src/lib.rs`**:
  - `NetworkPolicy` — per-agent outbound/inbound port/host firewall rules
  - `EncryptedStorageConfig` — LUKS volume enable/size/filesystem
  - `SandboxConfig` gains: `network_policy`, `mac_profile`, `encrypted_storage` (all `#[serde(default)]`)

### Added (March 3, 2026 — Phase 6.6 Consumer Integration)

- **Secrets management** (`agnos-common/src/secrets.rs`):
  - `SecretBackend` trait with `get_secret()`, `set_secret()`, `delete_secret()`, `list_secrets()`
  - `EnvSecretBackend` — reads from environment variables (dev/simple use)
  - `FileSecretBackend` — AES-256-GCM encrypted file store with random nonces and path sanitization
  - `VaultSecretBackend` — HTTP client to HashiCorp Vault KV v2 API
  - `SecretInjector` — injects secrets into agent environments before spawn
- **Pre-compiled seccomp profiles** (`agent-runtime/src/seccomp_profiles.rs`):
  - `SeccompProfile` enum: Python (~76 syscalls), Node (~72), Shell (~52), Wasm (~44), Custom
  - Per-profile allowlists built on shared `base_syscalls()` foundation
  - `build_seccomp_filter()` → `BpfFilterSpec`, `validate_profile()` checks essential syscalls
  - Wired into `Sandbox::apply_with_profile()` for profile-based sandboxing
- **Agent Registration HTTP API** (`agent-runtime/src/http_api.rs`):
  - Axum HTTP server on port 8090 with REST endpoints
  - `POST /v1/agents/register`, `POST /v1/agents/:id/heartbeat`, `GET /v1/agents`, `GET /v1/agents/:id`, `DELETE /v1/agents/:id`, `GET /v1/health`
  - Input validation: empty name, name length, duplicate detection
- **Multi-agent resource scheduler** (`agent-runtime/src/orchestrator.rs`):
  - `TaskRequirements` struct: min_memory, min_cpu_shares, required_capabilities, preferred_agent
  - `score_agent()` with weighted scoring: memory headroom (40%), CPU headroom (30%), capability match (20%), affinity bonus (10%)
  - Fair-share scheduling with consumption penalty
- **Agent HUD visibility** (`desktop-environment/src/ai_features.rs`, `compositor.rs`):
  - `start_hud_polling(interval)` — periodic GET to agent registration API
  - `render_hud_overlay()` — text-based box-drawing overlay with status icons
- **Security UI enforcement** (`desktop-environment/src/security_ui.rs`):
  - `emergency_kill_agent()` — SIGKILL via libc, cgroup removal, API deregistration, audit log
  - `grant_permission_enforced()` — validates against definitions, blocks in Lockdown for confirmation-required perms
  - `revoke_permission_enforced()` — removes permission, sends SIGHUP
- **WASM runtime** (`agent-runtime/src/wasm_runtime.rs`):
  - `WasmAgent` with `load()` and `run()` using Wasmtime + WASI
  - Feature-gated behind `wasm` feature flag
  - Config: memory limit, fuel metering, preopened directories, env vars
- **Hardened Docker image** (`Dockerfile`, `docker/entrypoint.sh`):
  - Multi-stage build: `rust:1.77-bookworm` builder → `debian:bookworm-slim` runtime
  - Non-root user `agnos` (UID 1000), tini as PID 1
  - Optional gVisor via `--build-arg GVISOR=1`
  - Health check on LLM gateway port 8088, exposes ports 8088 + 8090
- **gVisor configuration** (`docker/gvisor-config.toml`):
  - Default config: platform=systrap, network=sandbox, rootless=true

### Fixed (March 3, 2026 — Phase 6.6)

- **Deadlock in `Compositor::set_window_state()`**: acquired read lock then write lock on same `RwLock<HashMap>` — fixed to single write lock
- **Deadlock in `Compositor::move_window_to_workspace()`**: same read-then-write lock pattern — fixed to single write lock
- **Deadlock in `AIDesktopFeatures::update_context()`**: held write lock on `current_context` while calling `detect_context_type()` which also acquires write lock — fixed with explicit scope drop
- **Duplicate syscall in Python seccomp profile**: `set_tid_address` appeared in both `base_syscalls()` and `python_syscalls()` — removed from profile-specific list
- **Axum route syntax**: HTTP API routes used `{id}` (axum 0.8 syntax) but project uses axum 0.7 which requires `:id` — fixed all parameterized routes
- **Missing tokio runtime for test**: `test_emergency_kill_agent_no_pid` used `#[test]` but calls `tokio::task::spawn` — changed to `#[tokio::test]`

### Added (March 3, 2026 — P0/P1 Implementation Pass #2)

- **Cgroups v2 resource enforcement** (`agent-runtime/src/supervisor.rs`):
  - New `CgroupController` manages per-agent cgroup at `/sys/fs/cgroup/agnos/{agent_id}/`
  - `setup_cgroup()` sets `memory.max`, `cpu.max`, and adds PID to `cgroup.procs`
  - `check_resource_limits()` reads real usage from cgroup counters (`memory.current`, `cpu.stat`)
  - Enforces limits: warns at 90% usage, sends SIGTERM when exceeded
  - Falls back to `/proc/{pid}/` reads when cgroups are unavailable
  - Cgroup cleanup on agent unregistration via `destroy()`
- **Real agent resource monitoring** (`agent-runtime/src/agent.rs`):
  - `resource_usage()` reads VmRSS from `/proc/{pid}/status` (memory in bytes)
  - Reads utime+stime from `/proc/{pid}/stat` (CPU time in ms, clock-tick adjusted)
  - Counts open FDs from `/proc/{pid}/fd/`
  - Counts threads from `/proc/{pid}/task/`
- **Agent pause/resume via signals** (`agent-runtime/src/agent.rs`):
  - `pause()` sends SIGSTOP to actually suspend the process
  - `resume()` sends SIGCONT to resume the process
- **Audit logging with hash chain** (`agnos-sys/src/agent.rs`):
  - `audit_log()` writes JSON lines to `/var/log/agnos/audit.log`
  - Each entry includes SHA-256 hash chaining (hash of previous_hash + timestamp + event + details)
  - File locking via `flock()` for concurrent writer safety
  - Auto-creates log directory if missing
  - `read_last_hash()` reads chain tail for integrity verification
- **Real resource checking** (`agnos-sys/src/agent.rs`):
  - `check_resources()` reads from `/proc/self/` for memory, CPU, FDs, threads
- **LLM syscall implementation via gateway** (`agnos-sys/src/llm.rs`):
  - `load_model()` registers model with LLM Gateway, returns unique handle
  - `unload_model()` deregisters model handle with validation
  - `inference()` sends prompt to `/v1/chat/completions`, writes UTF-8 response to output buffer
  - Thread-safe handle tracking via `RwLock<HashMap>` + `AtomicU64`
  - Input validation: empty model_id, invalid handles, non-UTF-8 input
  - Added 9 new tests (handles, load/unload, inference edge cases)
- **Desktop Agent Manager wired to IPC** (`desktop-environment/src/apps.rs`):
  - `list_agents()` scans `/run/agnos/agents/` for `.sock` files
  - Probes each socket with `UnixStream::connect()` to determine Running/Unresponsive status
  - Merges discovered agents with locally tracked state
- **Desktop Audit Viewer reads real log** (`desktop-environment/src/apps.rs`):
  - `get_logs()` parses JSON lines from `/var/log/agnos/audit.log`
  - Applies time range filters (LastHour, LastDay, LastWeek, Custom)
  - Applies category filters (agent, security, system)
  - `filter_cutoff()` computes time range boundaries
- **Desktop Model Manager queries gateway** (`desktop-environment/src/apps.rs`):
  - `list_models()` fetches from `/v1/models` and merges with local cache
  - `download_model()` uses Ollama-compatible `/api/pull` endpoint
  - `select_model()` validates model exists locally or in gateway before setting active

### Documentation (March 3, 2026 — Consumer Integration)
- **Phase 6.6 added to roadmap**: Consumer Project Integration section tracking AGNOSTIC (QA platform) and SecureYeoman (sovereign AI agent platform) dependencies on AGNOS
- **AGNOSTIC integration**: 6/10 requirements already met (LLM Gateway, caching, cgroups, sandbox, audit), 4 planned for Phase 6.6 (agent registration, HUD, security UI, scheduler)
- **SecureYeoman base image**: 5/17 requirements already met (Landlock, seccomp, cgroups, namespaces), 12 planned across Phase 6.5–6.6 (gVisor, WASM, auditd, dm-verity, LUKS, AppArmor/SELinux, secrets, netns, hardened image)
- **Priority promotions**: 5 Phase 6.5 items promoted to P0 based on consumer needs (auditd, network segmentation, AppArmor/SELinux, dm-verity, LUKS)

### Changed (March 3, 2026 — P0/P1 Pass #2)
- `sha2` crate added to workspace dependencies for audit hash chain
- `reqwest` blocking feature added to `agnos-sys` and `desktop-environment`
- Test count: 402+ → 420+ (9 new LLM tests, updated desktop tests)
- agnos-sys tests: 30 → 36
- P0 stubs remaining: 1 → 0 (cgroups enforcement completed)
- P1 stubs remaining: 6 → 0 (all implemented)
- Phase 5 completion: 82% → 91%

### Security
- **Sandbox enforcement wired to real syscalls** (`agent-runtime/src/sandbox.rs`, `ai-shell/src/sandbox.rs`):
  - `apply_landlock()` and `apply_seccomp()` now delegate to `agnos_sys::security` (previously returned `Ok(())`)
  - agent-runtime: converts `agnos_common::FilesystemRule` to `agnos_sys::security::FilesystemRule` for Landlock, applies seccomp filter, creates network namespaces based on `NetworkAccess` config
  - ai-shell: applies sensible shell defaults (read-only /usr, /lib, /bin, /sbin, /etc; read-write /tmp, /var/tmp)
  - Both degrade gracefully on unsupported kernels (warn but don't fail)
- **Fixed 6 panicking `.unwrap()`/`.expect()` calls in production code**:
  - `llm-gateway/src/http.rs`: `SystemTime::duration_since().unwrap()` → `.unwrap_or_default()` (2 occurrences)
  - `desktop-environment/src/shell.rs`: `partial_cmp().unwrap()` → `.unwrap_or(Ordering::Equal)` (NaN safety)
  - `desktop-environment/src/ai_features.rs`: same NaN fix
  - `agnos-sys/src/agent.rs`: `.expect("failed to build reqwest client")` → `.unwrap_or_else()` with fallback
  - `agnos-common/src/telemetry.rs`: `.expect()` → `.unwrap_or_else()` with fallback (shared reqwest client)
- **Input validation enforcement** (`agnos-common/src/llm.rs`, `llm-gateway/src/main.rs`):
  - Added `InferenceRequest::new()` constructor that auto-validates parameters
  - Added `request.validate()` call at entry point of `LlmGateway::infer()`

### Added
- **Agent health checks** (`agent-runtime/src/supervisor.rs`): Real health monitoring using process liveness check via `kill(pid, 0)` plus IPC socket connectivity probe with 5-second timeout (previously always returned `true`)
- **Agent restart with backoff** (`agent-runtime/src/supervisor.rs`): `handle_unhealthy_agent()` now implements exponential backoff restart (2^n seconds, max 5 attempts). Resets health counters on success, marks agent as permanently Failed after max attempts (previously only logged)
- **Agent-runtime CLI commands wired** (`agent-runtime/src/main.rs`):
  - `start_agent()`: Creates Agent, registers with AgentRegistry, prints status + PID
  - `stop_agent()`: Connects to IPC socket at `/run/agnos/agents/{id}.sock`, sends shutdown
  - `list_agents()`: Enumerates `.sock` files in `/run/agnos/agents/`
  - `get_status()`: Checks socket existence + connectivity with 5s timeout
  - `send_message()`: Validates JSON payload, sends length-prefixed message via Unix socket
- **LLM gateway CLI commands wired** (`llm-gateway/src/main.rs`):
  - `list_models()`: GET `/v1/models`, displays model IDs
  - `load_model()`: Checks model availability via `/v1/models`
  - `run_inference()`: POST `/v1/chat/completions` with messages format
  - `show_stats()`: GET `/v1/health`
- **ai-shell LLM integration** (`ai-shell/src/llm.rs`): Full rewrite connecting to LLM Gateway HTTP API on port 8088:
  - `suggest_command()`: System prompt for shell command generation
  - `explain_command()`: System prompt for command explanation
  - `answer_question()`: General Q&A with AGNOS context
  - All methods fall back gracefully when gateway unavailable
- **Task dependency checking** (`agent-runtime/src/orchestrator.rs`): Scheduler loop now checks `task.dependencies` against completed results before scheduling a task (previously the field was ignored)
- **Real telemetry system info** (`agnos-common/src/telemetry.rs`):
  - `read_os_version()`: Reads PRETTY_NAME from `/etc/os-release`
  - `read_memory_mb()`: Reads MemTotal from `/proc/meminfo`
  - `read_kernel_version()`: Reads kernel version from `/proc/version`
- **Desktop terminal real execution** (`desktop-environment/src/apps.rs`): `TerminalApp::execute_command()` now uses `tokio::process::Command` with stdout/stderr capture (previously returned `"Executed: {cmd}"`)
- **Desktop system status from /proc** (`desktop-environment/src/main.rs`): CPU, memory, and disk usage now read from `/proc/stat`, `/proc/meminfo`, and `libc::statvfs` (previously hardcoded 25%/40%/60%)
- **`pid` field on `AgentHandle`** (`agent-runtime/src/agent.rs`): Added `pid: Option<u32>` field extracted from child process
- **`libc` dependency** added to `desktop-environment/Cargo.toml` for `statvfs` calls

### Changed
- **Roadmap updated** (`docs/development/roadmap.md`): Phase 5.6 P0/P1 items marked complete, Phase 5 revised from 75% to 82%, test counts updated to 402+, Alpha confidence raised to Medium-High

### Metrics
| Metric | Before (March 3 AM) | After (March 3 PM) | Target |
|--------|---------------------|---------------------|--------|
| Phase 5 Completion | 75% | 82% | 100% |
| P0 Stubs Remaining | 7 | 3 | 0 |
| P1 Stubs Remaining | 13 | 6 | 0 |
| Total Tests | 350+ | 402+ | 400+ |
| Test Pass Rate | 100% | 100% | 100% |

### Added
- **Performance benchmarks** (`agent-runtime/benches/bench.rs`): Added 11 benchmarks covering agent ID generation, config creation, task creation/serialization, agent handle operations, task priority ordering, and resource usage
- **Performance benchmarks** (`ai-shell/benches/ai_shell.rs`): Added 7 benchmarks covering interpreter parsing, command translation, and explanation functions
- **Unit test coverage improvements**: Added tests to ai-shell interpreter and history modules, increased test count to 111
- **Integration tests: agent-orchestrator** (`agent-runtime/tests/integration.rs`): Added 16 integration tests covering:
  - Orchestrator initialization and task submission
  - Multi-agent task distribution
  - Task priority ordering
  - Task result storage and retrieval
  - Task failure handling
  - Task cancellation
  - Overdue task detection
  - Queue statistics computation
  - Agent stats tracking
  - Broadcast functionality
- **CIS benchmarks enhanced**: Added 20+ new CIS control checks:
  - Filesystem: USB storage, FireWire, Thunderbolt, /tmp sticky bit
  - Network: source packet routing, ICMP broadcast, SYN cookies, IPv6 source routing
  - Logging: audit rules, logrotate configuration
  - Authentication: password complexity, PAM configuration, shell timeout
  - System maintenance: SSH permissions, account locking
  - AGNOS-specific: kernel lockdown, IMA/EVM, Yama, SafeSetID, AppArmor, User namespaces

### Documentation
- **TODO.md removed**: Consolidated all remaining TODO items into `docs/development/roadmap.md`
- **Agent Development Guide**: `docs/development/agent-development.md` created

### Fixed
- **Critical: `Orchestrator` clone loses shared state** (`agent-runtime/src/orchestrator.rs`): `task_queues`, `running_tasks`, and `results` fields were plain `RwLock<...>` values. When the orchestrator was cloned for the scheduler background task, each clone got fresh empty maps, so the scheduler could never see tasks submitted to the original. Fixed by wrapping all shared interior state in `Arc<RwLock<...>>` and deriving `Clone` instead of a manual impl.
- **Deadlock risk in `cancel_task`** (`agent-runtime/src/orchestrator.rs`): The method held the `task_queues` write lock while attempting to acquire the `running_tasks` write lock, creating a potential deadlock with the scheduler loop. Fixed by dropping `queues` before acquiring `running_tasks`.
- **`get_queue_stats` wrong total** (`agent-runtime/src/orchestrator.rs`): `total_tasks` only summed queued tasks but then tried to subtract running tasks from it. Fixed to correctly compute `total = queued + running`.
- **`is_retriable()` too broad for IO errors** (`agnos-common/src/error.rs`): Not all `std::io::Error` variants are transient. Permanent errors like `PermissionDenied` and `NotFound` were incorrectly marked as retriable. Now only transient IO error kinds (e.g., `TimedOut`, `WouldBlock`, `Interrupted`, `ConnectionReset`) are retriable.
- **`RegistryStats` manual `Clone` impl** (`agent-runtime/src/registry.rs`): Replaced redundant manual `Clone` impl with `#[derive(Clone)]`.
- **CI: Deprecated `actions-rs/toolchain@v1`** (`.github/workflows/ci.yml`): Replaced with the maintained `dtolnay/rust-toolchain@stable`.
- **CI: Deprecated `codeql-action/upload-sarif@v2`** (`.github/workflows/ci.yml`): Updated to `@v3`.
- **CI: Deprecated `codecov-action@v3`** (`.github/workflows/ci.yml`): Updated to `@v4`.
- **CI: Deprecated `returntocorp/semgrep-action@v1`** (`.github/workflows/ci.yml`): Updated to `semgrep/semgrep-action@v1`.
- **CI: aarch64 cross-compilation not set up** (`.github/workflows/ci.yml`): Build matrix now installs `gcc-aarch64-linux-gnu` and `cross` for cross-compiled targets; native builds remain as-is.
- **CI: `actions/cache@v3`** (`.github/workflows/ci.yml`): Updated to `actions/cache@v4`.
- **CI: docs job checked for `TODO.md` existence only** (`.github/workflows/ci.yml`): Now also verifies `docs/development/roadmap.md` exists (the canonical roadmap location).
- **`Cargo.lock` in `.gitignore`** (`.gitignore`): `Cargo.lock` was incorrectly gitignored. For binary/OS crates it must be committed for reproducible builds. Removed from `.gitignore`.
- **README development status stale** (`README.md`): Status section still said "Current Phase: Foundation (Phase 0)". Updated to reflect Phase 5 (Production, 85% complete) and actual Alpha release timeline.
- **README security badge broken link** (`README.md`): Badge linked to `docs/security/security-model.md` which does not exist; corrected to `docs/security/security-guide.md`.

### Added
- Initial project scaffolding and documentation
- README.md, TODO.md, CONTRIBUTING.md, SECURITY.md
- ARCHITECTURE.md with system architecture
- LICENSE (GPL v3.0)
- CI/CD pipeline with GitHub Actions
- Security scanning and build automation
- IPC module (`agent-runtime/src/ipc.rs`): `AgentIpc` and `MessageBus` with full test coverage
- NL interpreter (`ai-shell/src/interpreter.rs`): intent parsing and command translation with full test coverage
- AI shell security, config, and permissions modules with tests
- Desktop environment modules: compositor, shell, apps, AI features, security UI with tests
- LLM gateway providers module with test coverage
- **Agent SDK message loop** (`agnos-sys/src/agent.rs`): Implemented `AgentRuntime::run` with message loop and LLM gateway helper functions
- **LLM Gateway HTTP server** (`llm-gateway/src/http.rs`): OpenAI-compatible API on port 8088 with `/v1/chat/completions`, `/v1/models`, and `/v1/health` endpoints
- **Landlock/seccomp sandbox** (`agnos-sys/src/security.rs`): Full implementation with `NamespaceFlags`, filesystem rules, and seccomp filter generation
- **IPC routing by agent name** (`agent-runtime/src/ipc.rs`): `MessageBus` now routes messages to agents by registered name

### Documentation
- **Architecture Decision Records**: ADR-001 documenting OpenAI-compatible HTTP API for LLM Gateway
- **Integration Guide**: `docs/AGNOSTIC_INTEGRATION.md` for Agnostic platform integration
- **Development Roadmap**: Moved and reorganized `TODO.md` → `docs/development/roadmap.md` with priority-based structure (P0/P1/P2/P3)
- **README Updates**: Updated all references to point to new roadmap location, added package security section
- **CIS Benchmarks**: Complete compliance documentation with validation scripts

### Security & Compliance
- **Fuzzing infrastructure** (`.github/workflows/fuzzing.yml`): Automated daily fuzz testing for critical components
- **SBOM generation** (`scripts/generate-sbom.sh`): SPDX and CycloneDX format support with CI integration
- **CIS benchmarks validation** (`docs/security/cis-benchmarks.md`, `scripts/cis-validate.sh`): Automated compliance checking
- **Dependency vulnerability scanning**: cargo-deny and cargo-outdated integration in CI

### Release Infrastructure
- **Package signing** (`scripts/sign-packages.sh`): GPG signing for all release packages with signature verification
- **Delta update system** (`scripts/agnos-update.sh`): Delta patches with xdelta3/bsdiff, rollback capability, and automatic backups
- **Telemetry system** (`agnos-common/src/telemetry.rs`): Opt-in crash reporting and metrics collection (disabled by default)
- **Release automation** (`.github/workflows/release-automation.yml`): Automated release creation, SBOM attachment, and CHANGELOG updates

### Testing (Early Phase 5)
- Initial test infrastructure setup with tokio async tests
- Early coverage push from ~45% to ~65%
- Foundation tests for agnos-common, ai-shell, agnos-sys

### Fixed
- `agnos-examples` crate: added missing workspace dependencies (`anyhow`, `async-trait`, `tracing`, `tracing-subscriber`) so `file_manager_agent` and `quick_start` examples compile cleanly
- Removed stray `use async_trait::async_trait` import placed after entry-point macro in `file-manager-agent.rs`
- Removed unused `use serde_json::json` import from `file-manager-agent.rs`
- Fixed compilation errors in `agnos-sys`, `agent-runtime`, and `llm-gateway`
- Fixed duplicate test in `agnos-sys/src/security.rs`
- Fixed quote escaping in ai-shell output tests

### Changed
- **Project Structure**: Reorganized roadmap from `TODO.md` to `docs/development/roadmap.md` with clear priority levels (P0-P3)
- **README**: Updated status badge and documentation links to reference new roadmap location
- **Dependency Management**: Upgraded nix crate from 0.27 to 0.31 across all packages to resolve version conflicts

## Release Planning

Versioning follows CalVer: `YYYY.M.D` (e.g., `2026.3.5`). Patch releases use `-N` suffix.

### Alpha - Target Q2 2026
- Phase 5 production hardening complete
- 80%+ test coverage, 4581 tests, 0 warnings
- Third-party security audit
- CIS compliance ~85%
- All P0/P1 stubs eliminated

### Beta - Target Q3 2026
- Community testing feedback incorporated
- Performance optimization based on benchmarks
- Video tutorials published
- Support channels operational

### Stable - Target Q4 2026
- Production ready
- Enterprise features (SSO, audit logging)
- Certifications complete
- Commercial support available

---

## Template

### [X.Y.Z] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes to existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Security improvements and fixes

---

*Note: This project is in pre-alpha development. All versions prior to 1.0.0 are considered unstable and should not be used in production environments.*
