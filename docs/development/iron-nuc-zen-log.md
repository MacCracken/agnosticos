# Hardware test log — archaemenid

What AGNOS did on the one real machine it runs on: a Beelink SER with an AMD Zen processor. One line for each run,
what is known, what is ruled out, what is still open, and the latest runs in full. New runs are added here.

> **2026-12-30:** this page replaced five logs of 2.7 MB. They are kept, unshortened, with the raw photos in the
> maintainer's private folder (`ignore/test-logs/`). The text captures that audits and code refer to are in
> [`prior-art/`](prior-art/README.md). How a machine is brought up at all: [`iron-bring-up-process.md`](iron-bring-up-process.md).

- [How a run is done](#how-a-run-is-done)
- [What is open](#what-is-open)
- [Every run since 28 May 2026](#every-run-since-28-may-2026) · [the 104 attempts before that](#the-104-attempts-before-that)
- [What is known about the machine](#what-is-known-about-the-machine)
- [Ruled out](#ruled-out)
- [The latest runs](#the-latest-runs)

---

## How a run is done

A run stops the machine that everything else is developed on. So it is prepared to the end, and written up the same day.

**Before it**

- Write a card at the end of this page: for each check, what is expected, and what would show it wrong. Write it before
  the run and don't change it afterwards.
- `scripts/burn/stage-tools.sh --build`, then `scripts/burn/burn-prep.sh`, both in agnos. Then run nothing in agnos:
  its test scripts rebuild the kernel without the flags of the run.
- Flash with `scripts/install-media.sh --update-all` when a program on the disk is what gives the answer. `--update`
  renews the kernel alone, and **an old program does not fail, it agrees**.

**On the machine**

- The first line of every start is `rm /.modeset-armed`. That mark stays over a restart on purpose, so that a picture
  that went dark isn't tried again. Left there, it makes every graphics test of the boot refuse to run.
- A dark screen damages nothing. Wait ten seconds for the kernel's own watchdog, then switch off and on.
- The evidence is text: `run /bin/klug > /x.txt`, read from Linux afterwards. Printing the log on the screen pushes the
  log out of its own buffer. A photo is for a hang before the shell.

**What the exit codes of the test programs mean**

| Code | Meaning |
|---|---|
| **95** | what was claimed is true, not only that nothing failed |
| 98 | the mark was still there: nothing was tried |
| 96 | no picture or no GPU memory to work with (QEMU's answer) |
| 94, 93, 92 | a ratio is off · a step of the card's own program failed · the wrong rate |
| 91 | the watchdog fired, or a shape differs from the reference |
| 90 | the clock read 0: void, not instant |
| 89, 88 | the picture did not stop, or a call failed · a reconnection did not read back |
| 87 | an old kernel is on the disk, or a part of the test failed |
| 86, 85 | the control failed · pixels differ |
| 84, 83 | the program did not get its option |

**Rules that cost a run each**

- **Suspect the test first.** Most red runs were faults of the test: a control that compared the reference with itself,
  a timer around half a second of disk writes, a sample that could not reach the pixels in question.
- **Every run needs a control in the same boot** that must come out the other way.
- **Say what is played or drawn.** Two sound tests of July compared silence with silence and looked healthy.
- **For the ear:** two tones an octave and a half apart, and the question "low or high?", never "did you hear it?". The
  listener isn't told which is which. All of it in one boot.
- **A program that says 95 has done its work. It does not say that a sound came out.**
- **The operator's command is not the fault.** `modeset --x` and `run /bin/modeset --x` are proven to be the same.
- **A run that is not written down did not happen.** One finished piece of work was built a second time that way.

---

## What is open

Kernel checks that wait for the next run are in agnos's roadmap,
[Owed on hardware](https://github.com/MacCracken/agnos/blob/main/docs/development/roadmap.md#owed-on-hardware). That run is
to be a review of all the work: [the plan](ml-ai-handoff.md#the-hardware-review-wanted-by-the-maintainer). From earlier
runs these are left:

- **exFAT on a real stick, and FAT after a power cut.** FAT32 writes ran in May. What is owed: writing exFAT, both after
  a power cycle, and then `fsck.fat -n` and `fsck.exfat -n` from Linux. Use a data stick, never the one it starts from. The
  kernels for it are built with `FATFS_WRITE_SELFTEST=1` and `EXFAT_WRITE_SELFTEST=1`.
- **Renaming and links on the real disk** (`mv`, `ln`, `ln -s`), a power cycle, then `e2fsck -fn`. Written in May, never run.
- **Two USB controllers, and agnos drives one.** What hangs on the other is invisible. A stick for a test goes into a port of
  the keyboard's controller.
- **A stalled USB endpoint has never been repaired on the machine.** Nothing can provoke it from software: pull the
  keyboard's cable while typing, then `poweroff`, and read the tally. A tally of 0 means void.
- **SDMA, the GPU's second copy engine,** is parked after six runs, for a fault in how agnos sets it up. Where it stood:
  `rptr 0 wptr 44 cnt 266269 base 4102029824 halt 0 cap 0 cntl 262146`.
- **HDMI audio is shelved** (2026-08-11) after about 25 runs. Every register agrees with a working driver, and it is
  silent. Two explanations are left: a write that does not take, and something that only a running Linux has set up.
- **A GPU that hangs can't be brought back** without a restart. agnos then refuses GPU calls and draws with the processor.
  Whether a failed recovery harms the GPU's memory was never tested.
- **The first 84 lines of the boot log** stay in bands with Quiet Boot. Accepted.
- **The Attempt-81 sector.** A test wrote to sector 5 of the maintainer's data disk in May, inside the partition table's
  spare entries. No repair is on record.
- **AGNOS on ARM** has never started on a real board.

---

## Every run since 28 May 2026

Newest first.

| Date | agnos | What was asked | What came out |
|---|---|---|---|
| <a id="tracker-iron-v4"></a>2026-09-08 | 1.57.1 | the 1.57.1 cut, and a stalled USB endpoint | passed, no fault on 4 cores; the fixed telemetry (`tlm`, `mlist`) ran for the first time. The stall was not provoked: void |
| <a id="tracker-iron-v3"></a>2026-09-07 | 1.57.0 | does a kernel built by cyrius 6.6.0 run here | passed, no fault |
| <a id="tracker-iron-v2"></a>2026-09-03 | 1.56.60 | clean shutdown, `mountlist` #104, `proclist` #99 | passed; the telemetry repairs of that evening were not in it |
| <a id="tracker-iron-v1"></a>2026-08-30 | 1.56.53 | seven kernel cuts and eleven of agnoshi at once | passed: boot, DHCP, DNS, an HTTPS fetch |
| 2026-08-22 | 1.56.46 | where a desktop frame's time goes | 63.8, then 150.4 ms a frame; both windows cleared the background too, so the clear is not settled. Next: aethersafha `burn-card-next.md` |
| <a id="tracker-desktop-b9-result"></a>2026-08-19 | 1.56.46 | desktop, burns 3 to 9: resize, theme change, background flicker | closed at the ninth: the background was cleared in a band on a path that flips two buffers |
| 2026-08-18 | 1.56.46 | launcher, lists, clipping, puka's widgets | they work; found: `ls` empty in puka, a theme change that repaints only the title bar |
| 2026-08-16 | 1.56.44 | a see-through window, shader op 0x06 | passed on the GPU |
| <a id="tracker-15643-hid"></a><a id="tracker-15643-backlog"></a>2026-08-11 | 1.56.43 | the deferred USB keyboard event, and the open backlog | passed; Backspace works, file times reach the real disk |
| <a id="tracker-15643-dto"></a>2026-08-11 | 1.56.43 | HDMI audio: the clock literal put back | not the cause. HDMI audio was shelved after this run |
| <a id="tracker-15643-quiet"></a><a id="tracker-15643-quiet2"></a>2026-08-10 | 1.56.43 | HDMI audio: link up once, then untouched, twice | clean link, still silent; "the TV needs a long lock" is ruled out |
| <a id="tracker-15643-sweep"></a>2026-08-10 | 1.56.43 | HDMI audio: 16 candidate fixes in one boot | a faint sound, but the test bounced the link 34 times and proves nothing |
| <a id="tracker-15643-asp"></a>2026-08-10 | 1.56.43 | HDMI audio: the packet block, read while it is on | every register agrees with a working driver |
| <a id="tracker-15642-relaunch"></a>2026-08-10 | 1.56.42 | the desktop started four times in one boot | passed; the log reaches the disk each time |
| <a id="tracker-15642-drag"></a>2026-08-09 | 1.56.42 | dragging a window with the mouse | passed |
| <a id="tracker-15642-audit"></a>2026-08-09 | 1.56.42 | the pointer after an audit | passed; the GPU cursor drew at its first execution anywhere |
| <a id="tracker-15642-cleared"></a>2026-08-09 | 1.56.42 | what the audit left open | the second start came up empty; cause found in QEMU the same day |
| <a id="tracker-15642-puka-keys"></a>2026-08-08 | 1.56.42 | keys in puka's terminal | passed: a shell that answers |
| <a id="tracker-15642-pointer"></a>2026-08-08 | 1.56.42 | a USB mouse, and no PS/2 code | both passed; the cursor exposed a drawing fault |
| <a id="tracker-15641-close"></a>2026-08-08 | 1.56.41 | closing a window with F4 | passed: no flash, nothing left behind |
| <a id="tracker-15641-ae0a-moving"></a>2026-08-08 | 1.56.41 | the GPU clear under a moving window | correct |
| <a id="tracker-15641-caps-move"></a>2026-08-08 | 1.56.41 | many GPU calls in one batch; a moving window | the batch passed, the mover did not report |
| <a id="tracker-15641-ae9"></a>2026-08-08 | 1.56.41 | a desktop the processor no longer draws | passed, and a second start in one boot is clean |
| <a id="tracker-15641-ae6-ae8"></a>2026-08-07 | 1.56.41 | window surfaces and text on the shader | passed |
| <a id="tracker-15641-desktop-band"></a>2026-08-07 | 1.56.41 | the desktop's channels, and a terminal with a live shell | passed, 19 of 19 keys; found: line feeds without a return, fixed the same day |
| <a id="tracker-15638-native-boot"></a>2026-08-04 | 1.56.38 | booting straight into the panel's resolution | works |
| <a id="tracker-15637-deferred-paint"></a><a id="tracker-15637-initial-scanout"></a>2026-08-04 | 1.56.37 | the boot log on the right geometry | clean at the second attempt: draw nothing before the geometry is known |
| <a id="tracker-15636-pan-ownership"></a><a id="tracker-15636-exit-code"></a>2026-08-03 | 1.56.36 | who owns the screen after a scroll | passed, after a regression that the desktop test caught |
| <a id="tracker-15636-console-pan"></a>2026-08-03 | 1.56.36 | scrolling by moving the picture's start | passed, visibly faster |
| <a id="tracker-15636-native-write"></a><a id="tracker-15636-scanout-readonly"></a>2026-08-03 | 1.56.36 | the first write to the picture's geometry | passed: 2560 × 1440 |
| <a id="tracker-15636-native-res"></a>2026-08-03 | 1.56.36 | asking the firmware for the panel's resolution | refused; it moves the surface and leaves the picture behind |
| <a id="tracker-15635-desktop-smp"></a><a id="tracker-15634-desktop"></a>2026-08-03 | 1.56.35 | two programs on the desktop, all 4 CPUs | passed: the first desktop on this machine |
| <a id="tracker-15634-crccal"></a>2026-07-31 | 1.56.34 | HDMI audio: calibrating the checksum, three runs | void: a build flag was missing each time. The scheduler fix in that kernel passed |
| <a id="tracker-15633-pllblk"></a><a id="tracker-15633-pixclk"></a>2026-07-30 | 1.56.33 | which clock drives the picture, four runs | answered; one dump was too wide and spoiled the register window |
| <a id="tracker-15632-mine-cart"></a>2026-07-30 | 1.56.32 | cyrius-mine-cart on the GPU, two runs | closed: no pixel differs from the reference |
| 2026-07-29 | 1.56.31 | textures in perspective, four runs | closed; the first three were faults of the test itself |
| <a id="tracker-15630-rt-audit-depth"></a>2026-07-28 – 29 | 1.56.30 | depth clear and depth test, four runs | closed; three of four predictions were wrong |
| <a id="tracker-15629-bilinear"></a>2026-07-28 | 1.56.29 | smooth textures, two runs | closed; the first was green and hid a fault |
| <a id="tracker-15628-texprep-store64"></a><a id="tracker-15627-texprep-uc"></a><a id="tracker-15626-decompose-f"></a>2026-07-28 | 1.56.26 – 28 | what a triangle costs | 7.35 µs each, in preparing it; two repairs, each as predicted |
| <a id="tracker-15623-colmajor"></a><a id="tracker-15623-texlist"></a>2026-07-27 | 1.56.23 | a batch of textured triangles, two runs | byte-identical; starting work on the GPU is free, doing it costs |
| <a id="tracker-15622-wrap-done"></a><a id="tracker-15622-fullcov-done"></a>2026-07-27 | 1.56.22 | repeating textures, fully covered tiles, bandwidth | all exact, 17 of 17 cases |
| <a id="tracker-15621-tex-closed"></a>2026-07-27 | 1.56.21 | flat textures, three runs | closed; the first fix was worse than the fault |
| <a id="tracker-15621-closed"></a><a id="tracker-15619-tri-rgba"></a>2026-07-26 – 27 | 1.56.19 – 21 | coloured triangles, alone and in batches, eleven runs | closed: a signed multiplication in the shader |
| <a id="tracker-15619-edge-cap-probe"></a>2026-07-26 | 1.56.19 | how many edges fit into one call | the time grows in line with them; the limit was raised |
| <a id="tracker-15618-cover-crossover"></a>2026-07-25 | 1.56.18 | from which size the GPU wins, five runs | from 1,751 pixels |
| <a id="tracker-15617-edge-cov"></a><a id="tracker-15617-arena-audit"></a>2026-07-25 | 1.56.17 | drawing edges, two runs; who owns the GPU's memory | 20 of 20; nobody else uses that memory |
| <a id="tracker-15616-gpu-recover"></a>2026-07-25 | 1.56.16 | a GPU that hangs | the console survives it; this GPU can't be brought back without a restart |
| 2026-07-24 – 25 | no kernel | HDMI audio replayed from Linux | void: the control made no sound either |
| <a id="tracker-15614-modeset-m9"></a>2026-07-24 | 1.56.14 | HDMI audio before and after the link comes up | void: both halves played silence |
| <a id="tracker-15614-modeset-m8e"></a><a id="tracker-15611-modeset-m1"></a>2026-07-24 | 1.56.11 – 14 | the first change of the picture's timing, in seven steps | all passed: agnos turned the link off and on, and the picture came back |
| <a id="tracker-156x-ml-crown-attn11"></a>2026-07-23 | 1.56.x | the machine-learning kernels of rupantara, tentib and attn11 on the GPU | all three bit-identical to the processor |
| 2026-07-23 | 1.56.8 | reading the GPU's memory back, copying to the screen | closed at the fifth run; one fault in the cache handling |
| <a id="tracker-156x-slane-complete"></a><a id="tracker-156x-dlane"></a>2026-07-22 | 1.56.4 – 5 | the first shader programs; the second picture plane | all steps proven; four of the plane's five runs were lost to the test itself |
| 2026-07-21 – 22 | 1.55.28 – 31 | copying with the GPU's own engines | one works (CP-DMA); the other (SDMA) is parked after six runs |
| 2026-07-14 – 20 | 1.55.14 – 26 | HDMI audio, about twelve runs | every register right, still silent; seven ideas ruled out (below) |
| 2026-07-20 | 1.55.28 | the garbled picture with Quiet Boot | closed after nine runs: the firmware scales a small surface to the panel |
| 2026-07-19 | 1.55.25 – 26 | restart and power off | both work |
| 2026-07-18 | 1.55.23 | the graphics card's own start-up program, run by agnos | bit-correct |
| 2026-07-14 | 1.55.2 – 6 | the picture: reading it, flipping it, keeping time with it | five passes, most at the first try |
| 2026-07-11 – 13 | 1.54.0 – 33 | the GPU from first contact to a matrix product | every step passed |
| 2026-07-10 | 1.53.14 | a keyboard that interrupts instead of being asked | passed, after a repair for this chipset |
| 2026-07-06 | 1.53.4 | f64 arithmetic in programs | passed |
| 2026-07-03 – 05 | 1.52.5 – 8 | sound from the front jack | the first sound; DOOM with sound |
| 2026-07-02 | 1.51.7 | network card interrupts | passed |
| 2026-06-29 | 1.50.1 – 9 | all 64 GB of memory | closed |
| 2026-06-28 | 1.49.12 | more than 256 MB of memory | passed at the second run |
| 2026-06-26 | 1.46.8 | programs on several processor cores | passed |
| 2026-06-23 | 1.45.14 – 17 | network tools with TLS | all three goals passed |
| 2026-06-13 – 14 | 1.44.x | switching between programs by force; a keyboard that died | closed at the sixth run |
| <a id="tracker-141x-cycle"></a><a id="tracker-1436-cycle"></a><a id="tracker-143x-cycle"></a>2026-06-06 – 09 | 1.41.15, 1.43.x | the shell as a program of its own; DOOM | both closed |
| <a id="tracker-14010-cycle"></a>2026-05-31 | 1.40.9 – 13 | programs started from the disk; FAT32 writes | passed |
| <a id="tracker-140-cycle"></a><a id="tracker-139-cycle"></a>2026-05-30 | 1.39.x, 1.40.8 | writing files on three file systems, starting programs | partly: three of four. exFAT is still owed |
| <a id="tracker-138-cycle"></a>2026-05-28 | 1.38.9 – 10 | the journal of ext4 | passed: 100 of 100 under stress, and a power cut in the middle |
| <a id="tracker-1373-cycle"></a>2026-05-28 | 1.37.3 | large files on ext4 | passed |

## The 104 attempts before that

From nothing to a shell with a keyboard (attempts 1 to 68), then disks, USB and the network. Newest first. Runs without a
number were taken after the counting stopped. The last column is the line or the value that decided it.

| # | Date | Version | Result | What decided it |
|---|---|---|---|---|
| <a id="tracker-1335-cycle"></a><a id="tracker-1340-cycle"></a><a id="tracker-1341-cycle"></a>— | 2026-05-26 | 1.33.5 · 1.34.0–1.34.6 | NO IRON BURN | closed on QEMU with `e2fsck -fn`, `fsck.fat -n` and `fsck.exfat -n` as the oracles |
| — | 2026-05-26 | 1.33.4 | REPRODUCED OFF-IRON (first time) | shell froze mid-word at `agnos> u` (tick ~600–630) in two independent QEMU runs while QMP `query-status` reported `running: True` |
| — | 2026-05-26 | 1.33.3 (photo `1333_issue_shown`) | PARTIAL | multi-file write + persist works on the real partition; `update` verb missing; then after `uptime`/`sync`/`ln`/`mv`/`ls` with ticks climbing 336 → … |
| — | 2026-05-25 | 1.33.2 | no dedicated iron burn | three bench/serial hardening fixes (bounded `serial_putc` poll, `pmm_alloc()==0` guard, memfile fd guard) |
| <a id="tracker-1331-cycle"></a>— | 2026-05-25 | 1.33.1 W5 | PASS — demo→base exit | `ext2: probe matched backend=2 partition_lba=524280` → `ext2: mounted (blocksize=4096, inode_size=256, inodes_per_group=8192)` with `write_ok=1` … |
| — | 2026-05-25 | 1.33.0 W5 | GATE CONFIRMED (by design) | `ext2w: grp0 free_blk=23507` → `ext2w: bitmap free-bits=23507` → `ext2w: read-only FS -- write checks skipped` … |
| <a id="tracker-1329-cycle"></a>— | 2026-05-25 | 1.32.9 | PASS | `dhcp: DISCOVER` → `dhcp: OFFER ip=192.168.1.142` → `dhcp: REQUEST` → `dhcp: ACK ip=192.168.1.142 gw=192.168.1.1 mask=255.255.255.0` → `arp: REPLY` … |
| <a id="tracker-1327-cycle"></a>— | 2026-05-25 | 1.32.7 bite-5 | THE FIX | `r8169: tx_ok=21 rx_ok=103 tx_err=0 rx_err=0 missed=0 align=0 rx_uc=10 rx_bc=47 rx_mc=46` + `net: LAN-TCP OK` + `net: L3+TCP OK` |
| — | 2026-05-25 | 1.32.7 bite-4 | FALSIFIED | `tx_ok=9 rx_ok=144 missed=176 rx_uc=5 rx_bc=74 rx_mc=65` — missed went UP, 158 → 176 |
| — | 2026-05-25 | 1.32.7 bite-3 | DISPOSITIVE | `r8169: tx_ok=5 rx_ok=140 tx_err=0 rx_err=0 missed=158 align=0 rx_uc=2 rx_bc=82 rx_mc=64` |
| <a id="tracker-1326-cycle"></a>— | 2026-05-25 | 1.32.6 bite-6 | FALSIFIED | FB byte-identical to the previous burn; still `net: L3+TCP FAIL` |
| — | 2026-05-25 | 1.32.6 bite-4 | PASS | `arp: REPLY gw_mac=d4:6a:91:xx:xx:xx` → `net: L2 OK -- gateway MAC cached` |
| — | 2026-05-25 | 1.32.6 bite-2 | FALSIFIED | FB shape unchanged |
| — | 2026-05-25 | 1.32.6 bite-1 | FALSIFIED (transient branch) | `net: L2 RX ALIVE rx=15 arp_in=11 arp_ans=2 -- gateway unicast reply pending` |
| <a id="tracker-1325-cycle"></a>— | 2026-05-25 | 1.32.5 self-test | RX ALIVE ON THE FB | `net: L2 RX ALIVE rx=10 arp_in=7 arp_ans=1 -- gateway unicast reply pending` |
| — | 2026-05-25 | 1.32.5 bite-7 | BREAKTHROUGH | `1325_pcap_attempt_4.pcapng`: AGNOS receives a broadcast ARP and egresses a correct unicast reply |
| — | 2026-05-25 | 1.32.5 bite-6 | FALSIFIED | `1325_pcap_attempt_3.pcapng`: the on-segment host `.121` / `42:c2:df:xx:xx:xx` probed AGNOS directly with 1 unicast ICMP echo + 63 broadcast `who-has` … |
| 104 | 2026-05-24 | 1.32.5 | FALSIFIED | promiscuous accept-all delivers nothing |
| 103 | 2026-05-24 | 1.32.4 | FALSIFIED | ARP still times out with the EEPROM `b0` MAC |
| 102 | 2026-05-24 | 1.32.4 | FALSIFIED | `r8169: MAC=178:65:111:xx:xxx:xx` (LAA `b2:…`), ARP still times out |
| 101 | 2026-05-23 | 1.32.4 | PARTIAL FALSIFIED | `arp: TIMEOUT -- gateway did not reply within ~5s` / `net: L1/L2/L3 FAILED -- bug is BELOW DHCP (NIC/eth/IP/UDP)` |
| 100 | 2026-05-23 | 1.32.3 | PARTIAL | `attempt-100-cmos-readback.txt`: `0x5A=0x03`, `0x5D=0x72` (EOR+FS+LS+BAR), `0x5E=0xff` |
| 99 | 2026-05-23 | 1.32.3 | FALSIFIED | CMOS byte-identical to 97/98; no photo captured |
| 98 | 2026-05-23 | 1.32.3 | FALSIFIED | CMOS byte-identical to Attempt 97 |
| 97 | 2026-05-23 | 1.32.3 | PARTIAL | `CMOS 0x5A = 0x02` (DISCOVER + retransmit, no REQUEST); `0x58:0x01 0x59:0x01 0x5B:0x30 0x5C:0x10 0x5D:0x78 0x5E:0x01` |
| <a id="tracker-1322-cycle"></a>96 | 2026-05-23 | 1.32.2 | PARTIAL PASS | both branches of FIX #10 print (autoneg kicked and link up); `dhcp: DISCOVER → dhcp: OFFER timeout` |
| 95 | 2026-05-22 | 1.32.1 | PARTIAL PASS (regression) | CMOS `0x5B = 0xb0` (TX OWN STUCK), `0x5E = 0x00` (no RX DMA at all) — worse than Attempt 94 |
| 94 | 2026-05-22 | 1.32.1 | PARTIAL PASS | CMOS `0x59:0x02 0x5A:0x02 0x5B:0x30 0x5C:0xFF 0x5D:0x80 0x5E:0x01` |
| 93 | 2026-05-22 | 1.32.0 | PARTIAL PASS | one-line predicate swap → `dhcp: DISCOVER` egresses; new failure `dhcp: OFFER timeout` |
| 92 | 2026-05-22 | 1.32.0 | PARTIAL PASS | six `r8169:` lines print verbatim; the whole `dhcp:` block is absent |
| 91 | 2026-05-22 | 1.31.7 | PASS | mounted a default `mkfs.ext4` carve (user dropped `-O ^64bit`); `hello.txt` read `agnos 1.31.7 iron Attempt 91 ext4 64BIT validated 2026-05-22` |
| 90 | 2026-05-22 | 1.31.6 | PASS | `ext2: probe matched backend=2 partition_lba=3898638336`; `ext2: mounted (blocksize=4096, inode_size=256, inodes_per_group=8192)` … |
| 89 | 2026-05-21 | 1.31.5 | PASS | `gpt: present, first=34 last=3907029134 parts=3/128 hdr-CRC-OK arr-CRC-OK`; `[2] (unknown type) agnos-fs LBA 3898638336-3907026943 (4096 MiB)` … |
| 88 | 2026-05-21 | 1.31.4 | PASS | all three storage backends register; AHCI LBA0 first 8 bytes `146 20 0 0 0 111 111 116` (real protective MBR) … |
| 87 | 2026-05-21 | 1.31.3 | PASS | `INQUIRY: vendor='General' product='USB Flash Disk' rev='1100' type=block` · `TEST UNIT READY -> ready` … |
| 86 | 2026-05-21 | Phase 2.7 | FALSIFIED | `Reset Recovery OK` ×3, no `Reset Endpoint failed` line (EP-state gating works), 100 ms stall held … |
| 85 | 2026-05-21 | Phase 2.6 | FALSIFIED | `msc: Reset Endpoint(bulk-IN) failed` ×2, chain aborts before Set TR Dequeue |
| 84 | 2026-05-21 | Phase 2.5 | PARTIAL | `msc: slot 2 Reset Recovery OK` ×3 and the next bulk transfer wedged each time; CSW tag mismatch … |
| 83 | 2026-05-21 | 1.31.2 | PARTIAL | `msc: slot 2 BBB intf=0 bulk-IN=130 bulk-OUT=1 MPS(in/out)=512/512 MaxLUN=0`; then `TEST UNIT READY -> not ready / failed (CSW status != 0)` |
| 82 | 2026-05-20 | 1.31.2, cyrius 6.0.1 | PASS | all three carry-forward patches landed clean first try; heap base 6,025,184 → 13,578,208, free pages 3545 → 3543 |
| 81 | 2026-05-20 | 1.31.1 | PASS-WITH-CAVEAT | AHCI PHY handshake, IDENTIFY decode and full bidirectional DMA all worked first iron try; `LBA5 write-then-read round-trip PASS` … |
| 80 | 2026-05-20 | 1.31.0 | PASS (first try) | `nvme found at 4241489920`, version 1.4.0, `MQES=65535 DSTRD=0 TO=255x500ms`, `model CT2000P3SSD8`, `NSZE=3907029168 LBAS=512B` |
| 79 | 2026-05-20 | Intel cross-check | INCONCLUSIVE (structural) | ASRock z890 would not recognize the AGNOS USB as bootable; archintel has no BGRT table, a hybrid GPU where the NVIDIA dGPU takes fbcon primary … |
| 78 | 2026-05-20 | gnoboot 0.4.2 | FALSIFIED | `SetMode(other_mode)` → `SetMode(cur_mode)` bounce produced no flicker on VGA or HDMI |
| 77 | 2026-05-20 | 1.30.12 | PARTIAL | VGA path legible and slightly faster; Quiet Boot still illegible with a different signature … |
| 76 | 2026-05-20 | — | PASS (functional) | MVP gate functional; MTRR call sites removed |
| 75 | 2026-05-20 | — | NOT BURNED — closed / BYPASSED | R4 Linux-efifb-under-Quiet-Boot observation was never run |
| 74 | 2026-05-20 | gnoboot 0.4.1 + agnos | FAIL (both repairs) | Quiet Boot ON unchanged. `[0x88] MTRR eff = 0x18`, `[0x89] MTRR def = 0xF0` — invalid memory-type encodings; `[0x8F] PCI match = 0x00` |
| 73 | 2026-05-19 | gnoboot 0.4.0 | NO IRON BURN — QEMU baseline only | `fb: mode=0/30 phys=0x80000000 pf=1 w=1920 h=1080 pitch=7680 size=0x7e9000`; `fb_audit: mtrr_eff=0 def=6 covered=1` … |
| 72 | 2026-05-19 | 1.30.11 + geometry channel, gnoboot 0.3.0 | PARTIAL | sentinel `[0x9F]=0xfb`; mode# `[0x9D/0x9E]=0x00/0x0d`; pf `[0x9C]=0x01` (BGRX); w=2560 h=1440 pitch=10240 |
| 71 | 2026-05-19 | 1.30.11 | PARTIAL | QuickBoot + VGA-spec PASS (`AGNOS shell v1.30.11`); Quiet Boot ON FAIL with the Attempt-33 garble, same binary |
| 70 | 2026-05-19 | 1.30.10 + u64 block-copy | PASS | user: "old-school CRT 80's-ish speeds, smoother, not perfect" |
| 69 | 2026-05-19 | 1.30.10 | PARTIAL | WC map + pitch-aware clears: cache-eviction artifacts gone, scroll still heavy |
| 68 | 2026-05-18 | 1.30.9 | MVP GATE HIT | `agnos> echo "Assembly Up!"` → `Assembly Up!` echoed on an iron Logitech keyboard, VID=1452 PID=591 |
| 67 | 2026-05-18 | — | PHASE 4 CLEARED | `hid: keyboard configured, boot protocol on, EP=129, polling 8-byte reports` — and no echo on keystroke |
| 66 | 2026-05-18 | 1.30.8 | FALSIFIED | GCD-9 still times out |
| 65 | 2026-05-18 | — | PHASE 3 CLEARED ON IRON | Enable Slot CCE posted, slot 1, Address Device passed, `VID=1452 PID=591 class=0`; then `xhci: transfer event timeout` / `hid: get config descriptor` … |
| 64 | 2026-05-18 | QEMU, not iron | ROOT CAUSE | monitor `xp /4wx <erstba_phys>` → `0026a000: 0x00269000 0x00000000 0x00000000 0x00000000` — Ring Segment Size = 0 |
| 63 | 2026-05-18 | 1.30.7 | FALSIFIED + visual boot-to-shell on iron | `xhci: cmd_completion timeout. final_idx=1 cycle=1 events_seen=0` / `xhci: ABORT failed`; FB renders `agnoshi shell v1.30.7 (type 'help')` … |
| 62 | 2026-05-18 | Repairs NN + OO bundled | ALL FALSIFIED | `events_seen=0` survives Tier-1 + Tier-2 four-source prior-art convergence |
| 61 | 2026-05-18 | Repair MM | FALSIFIED | function-mask = 0, Enable = 1, identical `events_seen=0` |
| 60 | 2026-05-17 | Repairs HH+JJ+KK+LL | ALL FALSIFIED | no `CNR never cleared` line; `CRCR.CRR=0/IMAN=2/ERDP_lo=5316616`; `dw3=9217`; still zero events |
| 59 | 2026-05-17 | Edit B reworked | LOCALIZED | `cmd_submit#1 trb_phys=<X> dw3=9217` |
| 58 | 2026-05-17 | Repair GG + read-only Edit A | FALSIFIED (15th) | `amdvi: cap@64 mmio=4247781376 en=1` → `amdvi: disabled, ctrl_rb=0`; `CRCR.CRR=0 ERSTSZ=1 IMAN=2 ERDP_lo=5672968` |
| 57 | 2026-05-17 | Repair FF | FALSIFIED (14th) | `IMAN = 0x3` and `events_seen=0` survives |
| 56 | 2026-05-17 | 1.30.6 | INSTRUMENTATION | `events_seen=0` attributed to `xhci.cyr:541` writing `IMAN = 0x1` (IE=0) |
| 55 | 2026-05-17 | Repair EE | UNBLOCK | port 3 reset succeeded for the first time in the entire 13-hypothesis arc |
| 54 | 2026-05-17 | 1.30.5 | ROW 1 | binary ships iron-clean; Phase 4/5 dormant by design |
| 52 | 2026-05-17 | Repairs CC + DD | ROW 2/4 | `xhci: drained 1 events` rendered; absorb persists |
| 51 | 2026-05-17 | 1.30.4 | ROW 2 | FB: `dev_notifications enabled` → `port 1 reset failed (proto=2)` |
| 50 | 2026-05-17 | Repair AA | ROW 2 | AA install confirmed on the FB; absorb persists |
| 49 | 2026-05-17 | Repair Z + SMI disable + MSI-X enable | ROW 2 | `[0x7F] = 0xAA` (Z's ~10 ms delay ran), `[0x64] = 0x00` |
| 48 | 2026-05-17 | — | ROW 2 variant | `[0x7B/0x7C] = 0x31/0x05`, `[0x7D/0x7E] = 0x31/0x06` |
| 47 | 2026-05-17 | — | ROW 1 + 7 | `[0x77] USBSTS b0 = 0x10` (PCD only), `[0x78] USBSTS b1 = 0x00` (no CNR / HCE / SRE), `[0x79] USBCMD = 0x05` (R/S\|INTE) |
| 46 | 2026-05-16 | — | ROW 1 | `[0x74]/[0x75]/[0x76] = 0x07 / 0x03 / 0x9B` (PML4E \| PDPTE PS=0 \| PDE UC) |
| 45 | 2026-05-16 | Repair X′ | ROW 1 | `[0x73] BAR PDE low byte = 0x9B` (PCD\|PWT\|PS = PA3 = UC) |
| 44 | 2026-05-16 | — | ROW 2 | boots clean to `agnos>`; absorb pattern identical line-for-line to 41/42/43 |
| 43 | 2026-05-16 | Repair V | ROW 1 | `[0x71] MTRR_DEF_TYPE = 0x00` (MTRRs globally disabled), `[0x72] PAT[0] = 0x06` (WB) |
| 42 | 2026-05-16 | Repair T | ROW 4 | `[0x70] PR retry = 0x03` — all three writes absorbed |
| 41 | 2026-05-16 | Repair S′ | ROW 2 | PP restored to `0x3F`; absorb persists |
| 40 | 2026-05-16 | Repair S | REGRESSION | PP bitmap `0x3F → 0x00`, CCS `0x04 → 0x00` |
| 39 | 2026-05-16 | Repair R10 | PARTIAL | `[0x6D] PLS pre-PR = 0x07` (Polling) |
| 38 | 2026-05-16 | — | PARTIAL | `[0x6C] PSC change byte = 0x00` |
| 37 | 2026-05-16 | — | PARTIAL | `xhci: PP=1 asserted, bitmap=63`; `[0x6B]=0x3F`; `[0x63]=0x04` |
| 36 | 2026-05-16 | — | ROOT CAUSE | `[0x63] CCS bitmap = 0x00` across all 6 ports with devices physically attached to every socket |
| 35 | 2026-05-16 | — | PARTIAL | `USBLEGSUP already OS-owned` |
| 34 | 2026-05-16 | Phase 2.5 disabled | INCONCLUSIVE | Quiet Boot ON → still garbled; Quiet Boot OFF → clean at legacy VGA res |
| 33 | 2026-05-16 | + Phase 2.5 | REGRESSION | every glyph row scrambled, grid intact; CMOS identical to 31/32 (kcp `0x15`) |
| 32 | 2026-05-15 | Phase 3 | PARTIAL | `xhci: port 3 reset failed` |
| 31 | 2026-05-15 | xHCI Phase 2 | PASS (first shot) | `xhci: controller running, HCH=0, ERDP=10256384` |
| 30 | 2026-05-15 | xHCI Phase 1 | PASS (first try) | `xhci: found at 4237295616, ver=272, 64 slots, 6 ports` · `caplen=32 csz=1 ac64=1 intrs=8` · `dboff=1440 rtsoff=1152 xecp=616` · `halted, reset clean` |
| 29 | 2026-05-15 | — | PASS + NEW BLOCKER | kcp `0x15`; user: "no prompt — only the top canaries disappear leaving the 3 yellow"; after Repair P the `agnos>` prompt renders |
| 28 | 2026-05-15 | — | MVP BOOT SPINE ALIVE | cells `0x12` / `0x14` / `0x15` MAGENTA, then halt at `main.cyr:415` |
| 27 | 2026-05-15 | — | ROOT CAUSE | `CMOS[0x69]/[0x6A] = 0x00 / 0x00` → fb_phys = 0x00000000 |
| 26 | 2026-05-15 | — | PEGGED | kcp pegged `0x19`; none of stamps 0xE1–0xE4 fired |
| 25 | 2026-05-15 | — | CONFIRMED | PML4[0] = `0x07` ×7; kcp `0x19` |
| 24 | 2026-05-15 | — | ROOT CAUSE | `CMOS[0x62..0x68] PML4[0] byte 0 = 0x04` ×7, including the pre-mem-iso stamp |
| 23 | 2026-05-15 | — | RULED OUT | all 12 PMM stamps `0xaf` (phys ≈ 0xaf0000, ~11 MB) |
| 22 | 2026-05-15 | — | LOCALIZED | kcp `0x68`; `[0x54]/[0x55] = 0x30/0x30` |
| 21 | 2026-05-15 | — | PROGRESS | kcp `0x18` → `0x1D` |
| 20 | 2026-05-15 | Repair G | CONFIRMED | kcp = `0x18`, not `0x60` |
| 19 | 2026-05-15 | — | PARTIAL | `[0x54]=0x30` (SMEP\|SMAP on), `[0x55]=0x00` |
| 18 | 2026-05-14 | — | DIAGNOSED | `CMOS[0x54] CR4 byte 2 = 0x00` |
| 17 | 2026-05-14 | — | STALL | kcp `0x18` but zero new painted cells |
| 16 | 2026-05-14 | — | MAJOR PROGRESS | kcp `0x12` with cells `0x11` and `0x12` MAGENTA |
| 15 | 2026-05-14 | — | STALL 0x23 | kcp `0x23` byte-identical to Attempt 14; ladder WHITE + 4 YELLOW + 7 GREEN + 3 CYAN then dark |
| 14 | 2026-05-14 | — | MAJOR PROGRESS | CP `0x23` — scheduler rotated `test_proc_a` → `test_proc_b` |
| 13 | 2026-05-14 | — | PARTIAL | no triple-fault; stall in the CP 0x10 → 0x12 gap |
| 12 | 2026-05-14 | — | FAIL | CP `0x10` |
| 11 | 2026-05-14 | — | PARTIAL PASS | gnoboot CP 0x05 + magic 0xAB + canary stripe painted; kernel reached `Activating scheduler...` |
| 10 | 2026-05-14 | — | FAIL (regression) | firmware fell through to the EDK II UEFI Interactive Shell |
| 9 | 2026-05-14 | — | FAIL | kcp `0x07`, did not reach `0x08` |
| 8 | 2026-05-14 | + CMOS bisector | FAIL (bisecting) | magic `0xAB`, kcp `0x81`, did not reach `0x82` |
| 7 | 2026-05-13 | + visual canary | FAIL | no white stripe |
| 6 | 2026-05-13 | — | FAIL | no visible change |
| 5 | 2026-05-13 | Path C / gnoboot 0.1.0 | FAIL | gnoboot delivered the kernel; kernel triple-faulted on its first BSS read or NX'd page |
| — | 2026-05-13 | QEMU OVMF gate | FAIL | `X64 Exception 0E #PF, ErrorCode 0x3 P=1 W=1` inside GRUB |
| 4 | 2026-05-13 | 1.29.0 | FAIL | bare retry; matched the pre-run "no-op on Zen" prediction |
| 3 | 2026-05-13 | 1.29.0 | FAIL | new failure class at/after handoff |
| 2 | 2026-05-13 | 1.29.0 | FAIL | GRUB video error at handoff |
| 1 | 2026-05-12 | 1.29.0 / cyrius 5.10.44 | FAIL | `error: kern/elfxx.c:grub_elf32_get_shnum:227: invalid section header table offset in e_shoff.` |

---

## What is known about the machine

| | |
|---|---|
| Machine | Beelink SER, AMD Zen with SMEP and SMAP, 8 cores (agnos runs 4), 64 GB. It is also the development machine |
| No serial port | What survives a crash is the clock chip's spare memory, slots 0x50 to 0x7F. `scripts/src/read-boot-log.cyr` reads and explains it |
| Keyboard | USB only. There is no PS/2 port, and the firmware does not pretend one after the start |
| USB | two AMD controllers, `04:00.3` and `04:00.4`; ports 1–4 are USB 2, 5–6 USB 3 |
| Screen | 2560 × 1440 in an arcade cabinet. Its frame hides the edge in photos |
| With Quiet Boot | the firmware leaves an 800 × 600 surface that the card scales up, and reports the larger size |
| NVMe | Crucial P3, 2 TB, 512-byte sectors |
| SATA | WD Blue SA510, 2 TB |
| Network | Realtek `10ec:8168`, revision 0x15 (RTL8168h). A switch delivers a direct reply to one port only, so another computer can't see it |
| GPU | `gfx90c` (Cezanne), driven without amdgpu. Its shader is faster than the processor from 1,751 pixels on |
| Audio | the front jack works; HDMI does not |

## Ruled out

Don't try these again. Each was tested, not argued.

**Starting**
- GRUB with a 64-bit kernel: it writes to its own code, which this firmware forbids.
- Asking the firmware for another resolution: it ignores the same mode, and for another one it moves the surface alone.
- Pixel format, line length, memory type, tiling and compression as causes of the Quiet Boot picture. It was the scaling.

**USB**
- Thirteen explanations for a port that ignored its reset. The write never left the program: a mask was applied twice.
- Ten explanations for a silent controller. The size of an event ring was compiled as 0.
- "Reset Endpoint" after a timeout. It is only allowed on an endpoint that has halted.

**Network**
- Every filter setting of the card, promiscuous mode, another address, and the DHCP code. The receive ring had 16 places and
  needed 64.
- Linux's long start-up code for the chip. Four other drivers do without it.

**Disk**
- "This disk's journal has no checksums." It has the newest kind.

**HDMI audio**
- The volume of the samples, the fade-in, the order of filling and draining, the encoder's start-up alone, the symbol clock,
  a wrongly named register, the display controller's own processor, the audio clock, and a long quiet link.

**GPU**
- "The clear is what makes the desktop slow" was never shown: both measured windows cleared more than usual.

---

## The latest runs

### THE SEVEN-CUT VALIDATION BURN: kernel, kybernet, agnoshi

**Staged** 2026-08-30 · **Kernel** AGNOS **1.56.53**, **1 979 424 B**, sha `8f172f9b…`, built 10:37:23 ·
**bare** (no selftests) · `burn-prep` **OK** · sweep **24/24** · every staged tool matches its build.
**Userland** `/bin/agnsh` **335 600 B** (**agnoshi 1.9.10** — was **1.8.9**, eleven cuts) ·
`/bin/kriya` **1 125 920 B** (**1.6.9**) · `/bin/crab` **406 992 B** (**0.7.0**, was 0.4.14) ·
`/bin/whirl` **2 011 448 B** (**0.6.13**) · everything else unchanged since 2026-08-22..27.
**Flash** `sudo ./scripts/install-media.sh --update-all`.

⛔ **`--update-all`, NOT `--update`.** `/bin/agnsh` changed and it IS the oracle. An ESP-only refresh
would pair the new kernel with the **2026-08-07** agnsh (1.8.9) and the boot would look like a pass.

#### Why this burn exists

This is not defect-driven — `tracker-desktop-b9` closed the desktop list empty. It is a **validation**
burn for a span that has accumulated without iron.

⚠ **The baseline was wrong in `state.md` until today, and it matters for any bisect.** That row said
"1.56.44 … nothing from 1.56.45-1.56.51 has been on iron". The iron log says otherwise: **1.56.46
`6c557484…` was flashed 2026-08-19** (`#tracker-desktop-b3`) and b4–b9 all say "kernel unchanged" —
which is exactly how the rollup drifted, since those burns were tool-side only. **The machine has been
running 1.56.46 for eleven days.** Corrected. ⇒ The genuinely unburned span is **1.56.47 → 1.56.53,
seven cuts**, plus **agnoshi 1.8.9 → 1.9.10, eleven cuts**.

| cut | what landed |
|---|---|
| 1.56.47 | `#99 proclist` — AGNOS can enumerate its own processes |
| 1.56.48 | `icmp_echo_ex#100`, ICMP counters, id+seq reply matching, klug-ring header |
| 1.56.49 | mouse wheel byte [3] read; `#98 ptrscan` grows to 20 bytes |
| 1.56.50 | `#101 readdir_at` — a directory listing that can resume |
| 1.56.51 | P-1 audit sweep: the size-multiply overflow class; four gates that could not fail |
| 1.56.52 | both audit P0s; the TSS I/O-map escalation; the user-pointer window P0; `#DF` IST; RX checksums; IPv4 fragment reject; HID stolen-event reclaim; four ring-0 stack overflows |
| 1.56.53 | the scanout-extent refusal is now **printed** (this burn's one new diagnostic) |

#### The dispositive test — 60 seconds, and it is the whole baseline

Power on. **PASS** is: reaches `[ASSIST] >`, the banner reads **`agnoshi 1.9.10`**, the keyboard types,
and there is no hang / reset / canary bar.

⭐ **`agnoshi 1.9.10` in the banner is doing real work** — it is what proves `--update-all` actually
replaced the agnos-fs. A `1.8.9` banner means the flash was ESP-only and **the burn tested nothing on
the userland side**, however clean the boot looked.

The chain, in the order it prints. Each line is a different one of the three subjects:

```
AGNOS kernel v1.56.53                                  <- kernel
tss: I/O map base at 0x66 OK - no ring-3 port access   <- kernel (1.56.52, first iron run)
tss: #DF has IST1 on the direct map OK                 <- kernel (1.56.52, first iron run)
Memory isolation: PASS
kybernet: starting init                                <- kybernet (PID 1, in-kernel)
kybernet: N processes
kybernet: exec /bin/agnsh
agnoshi 1.9.10                                         <- agnoshi, in ring 3
[ASSIST] >
```

⛔ **`kybernet: emergency shell` instead of the agnoshi banner is a FAILURE, not a variant.** It means
`/bin/agnsh` did not exec and the kernel fell back to its own in-kernel shell. That is the single most
likely way this burn fails, because agnsh moved eleven cuts including a toolchain bump.

⚠ **"kybernet" here is `kernel/user/init.cyr` — agnos's in-kernel PID 1 — not the `../kybernet`
sibling repo.** The bridge that would run the standalone kybernet on AGNOS is a plan, not a
deployment; nothing stages a `/bin/kybernet`. Verifying kybernet on iron means those three
`kybernet:` lines and the successful hand-off to ring 3.

#### Falsification branches, ordered by what is most likely and least testable in QEMU

**1 ⛔ The screen bands, or the console renders at the wrong geometry.**
Look for **`fb: scanout match REFUSED`** in the boot log — new at 1.56.53 precisely so this is not
ambiguous. 1.56.52 bounded `gpu_scanout_matchgeom` by the real framebuffer extent, and this box's
quiet-boot path (a 2560x1440 `boot_info` surface against the firmware's true 800x600) is the exact
path that bound sits on. If the line is **present**, the bound is wrong for this firmware and the
override was declined. If it is **absent** and the screen still bands, the cause is elsewhere and the
bound is exonerated.

**2 ⛔ The keyboard works at the prompt and then dies** — especially during USB or disk activity.
1.56.52 rewrote the HID event path: the three synchronous xHCI waiters now hand stolen Transfer Events
back to the owning interrupt-IN ring, and `hid_recover_halted` now reads the *real* producer index
instead of a decoy that always read 0/1. ⭐ **`hid_recover_halted`'s Reset-Endpoint / Set-TR-Dequeue
pair has never executed anywhere** — QEMU's controller never actually halts. This machine's Keychron
on real xHCI is the only place it can run.

**3 ⛔ A ring-3 tool `#GP`s where it did not before.**
1.56.52 moved the TSS I/O-map base from offset 100 to **102**, which for the first time actually
denies ring-3 port I/O — ports `0x000-0x33F` were open before, including `0x64` (CPU reset) and
`0x70/0x71` (CMOS). Verified by grep that nothing in agnoshi/kriya/agnova/ark/tests executes `IN`/`OUT`,
but that is a static argument and this is the proof.

**4 ⛔ Network: the box stops answering ping, or a large DNS record fails.**
Three changes at 1.56.52, and **one of them is an intended behaviour change that will look like a
regression**: (a) **IPv4 fragments are now REJECTED** — there is no reassembly, and a fragment's body
was previously parsed as an L4 header, so a fragmented DNS reply that used to be mis-parsed is now
cleanly dropped. ⚠ Expected, not a defect. (b) ICMP echo replies only to unicast-addressed-to-us —
`ping` the box from another machine to confirm it still answers. (c) TCP accepts only
unicast-to-us. ⇒ `run /bin/dig <name>` and a ping *from* another host are the two checks.

**5 ⛔ No DHCP lease.** The option parser now refuses an option shorter than the width its reader
takes. A conforming server is unaffected; this box's real DHCP server has never been exercised against
that rule. A lease failure shows as no IP in the boot log.

**6 ⚠ USB mass storage**, only if a stick is attached: the bulk-ring Link TRB cycle polarity changed
(both at allocation and in reset recovery). Not required for this burn.

#### Capture

`run /bin/klug > /klog.txt`, then read it back. ⛔ **Redirect, do not print** — the console path feeds
the same ring, so printing the log destroys the log (`klug.cyr`).

#### What this burn deliberately does NOT test

The `#92` shader ops and the aethersafha desktop. They are burnable here (`gpu_present` is real, unlike
QEMU) but they are not the subject, and b9 closed their defect list. `/bin/puka` is staged as setu's
`present_probe`, **not** the terminal — an AE-T2 burn would need `PUKA_TERMINAL=1 stage-tools.sh`.

#### Standing non-findings — do not re-report

Fullscreen puka is slow by arithmetic (~28.8 MB/frame at 2560x1408). crab has no fullscreen view. The
shell is not told a resize. The gauges have no producer. `--clients` exits 92.

---

### RESULT: the 1.56.60 shutdown/telemetry burn

**Burned** 2026-09-03 · **Kernel** AGNOS **1.56.60** · cyrius **6.5.45** · capture [`prior-art/kernel-1.56.60-burn-iron-0903.txt`](prior-art/kernel-1.56.60-burn-iron-0903.txt) (was root `60run.txt`).

⚠ **RECORDED LATE, 2026-09-07.** This burn happened, was read, and was called a success in-session —
and never reached this log. The evidence sat in a loose `60run.txt` at the repo root for four days
with no tracker row, which is exactly the state that makes a later bisect guess. Logging a burn is
part of burning it.

#### Result — PASS

```
[    0.000000] AGNOS kernel v1.56.60
[    7.356380] modeset: no latch -- proceeding
[   15.962287] kybernet: exec /bin/agnsh
agnoshi 1.9.10
[ASSIST] > mlist
run: exit 95
[ASSIST] > tlm
proclist: first call from ring 3
run: exit 95
```

- **`mlist` exit 95** — `mountlist`#104 enumerates on real hardware.
- **`tlm` exit 95** — the telemetry bands are live and monotonic under real load, and
  `proclist: first call from ring 3` is the first-ever ring-3 `#99` on iron.
- **`modeset: no latch -- proceeding`** — the latch was released by the previous session's clean
  shutdown rather than surviving into this boot.
- Operator also confirmed the **emergency shell returned** after the `/bin/agnsh` loss that produced
  the 1.56.60 investigation.

#### ⛔ WHAT THESE EXIT-95s DO **NOT** COVER — read this before citing them

`60run.txt` was captured at **11:17**. The chakshu repairs and the new telemetry assertions landed at
**21:31** the same day (`c29e3e6`), **ten hours later**. So this burn ran the **pre-repair** exerciser
against the **pre-repair** kernel. It is not evidence for any of:

- per-process ticks excluding halted time (`cpu_in_halt`, the `sleep_ms` 100%-while-asleep defect);
- the block band counting the multi-sector path (`blk_read_sectors_on` / `*_sectors_direct`);
- `blk_info`#79 reporting the queried handle's `lba_bytes`;
- `tlm` §3b / §4b / §4c, which did not exist when this binary was compiled.

⇒ **The chakshu repairs have never been on iron.**

---

### RESULT: the 1.57.0 toolchain burn (cyrius 6.6.0)

**Burned** 2026-09-07 · **Kernel** AGNOS **1.57.0**, 1 996 960 B, **bare** · cyrius **6.6.0** (first
burn off the 6.6 line) · capture [`prior-art/kernel-1.57.0-burn-iron-0907.txt`](prior-art/kernel-1.57.0-burn-iron-0907.txt) (was root `1570run.txt`).

⚠ **`burn-prep` was NOT green for this one.** `scripts/sweep.sh` ran **26 passed / 1 failed** and
burn-prep aborted by design; the burn was taken past it deliberately. The red gate is `naad-ring3`,
and it is **not** a 6.6.0 regression — naad fails to build under **6.5.35 (its own pin), 6.5.41,
6.5.45 and 6.6.0** alike, with a pristine vendored `lib/` and freshly-resolved deps. `cyrius distlib`
refuses to regenerate the bundle, reporting *"the generated bundle does not compile … a REAL defect in
the bundle"* (`dist/naad.cyr:1165`, `#derive(accessors)` over `struct NoiseGenerator`; the same
directive compiles in isolation). ⚠ `distlib --check` calls the bundle **"current"** — it checks
freshness, not compilability.

#### Result — PASS, and the subject is the toolchain

The subject of this burn is narrow: **does a kernel compiled by cyrius 6.6.0 run on this box.** It does.

- `AGNOS kernel v1.57.0` · **zero faults** — no #PF/#GP/#UD/#DF, no panic, no canary trip.
- Full bring-up: xHCI (HID kb+mouse), r8169 (**DHCP lease 192.168.1.131**, ARP, `RX MSI LIVE`), NVMe
  (Crucial P3, ns1 **LBAS=512B**), AHCI (WD Blue 2TB), HDA, ext2 + FAT + `jbd2: clean journal seq=1802`.
- GPU gfx90c: PSP-validated RLC + CP/MEC firmware, **native 2560x1440 modeset, scaler in BYPASS**,
  hardware pan, compute engines online, **f64 matmul bit-correct vs CPU**, refresh 59 951 mHz / 7 ppm.
- `smp: cpus online: 4` · `kybernet: exec /bin/agnsh` → `agnoshi 1.9.10` → `[ASSIST] >`, keyboard live.
- `klug` works — **it captured this log itself** (`klug > 1570run.txt`).
- `klog: log timebase OK -- 3194 cycles/us, agrees with tsc within 12%`.
- `modeset: no latch -- proceeding` — again a clean latch release from the prior session.
- `acpi: power control pm1a 804 pm1b 0 width 2` — confirms the 1.56.60 `PM1_CNT_LEN != 2` refusal gate
  **cannot fire on this box**, which is the precondition it was measured against before shipping.

#### Still unproven on iron after this burn

- **`tlm` and `mlist` were not run this session** — so the chakshu repairs remain iron-unverified
  (see tracker-iron-v2's ⛔ block; the v2 exit-95s predate them).
  ⚠ A `tlm` run is only meaningful if the flash was **`--update-all`**: an ESP-only `--update` leaves
  the 09-03 exerciser on disk, and the `agnoshi 1.9.10` banner cannot tell the two apart.
- **No shutdown or reboot verb was used** — the 1.56.60 power work (`reboot`/`poweroff`/`halt` in the
  recovery shell, `power_stop_final`) is still QEMU-only on iron.
- **`blk_info`#79's per-tag `lba_bytes` fix is not demonstrable here**: both drives report **512 B**
  LBAs, and the 8x byte-rate error it corrects needs a 4096-LBA device.

---

### RESULT: 1.57.1, and the HID stall that did not come

**Burned** 2026-09-08 · **Kernel** AGNOS **1.57.1**, 1 998 304 B, **bare** · cyrius **6.6.1** ·
userland `agnsh` **agnoshi 1.9.11** · capture [`prior-art/kernel-1.57.1-burn-iron-0908.txt`](prior-art/kernel-1.57.1-burn-iron-0908.txt) (was root `1571run.txt`).

⚠ **`burn-prep` was RED and taken past deliberately**, same as v3: `naad-ring3`, which is a **cyrius
parser bug** (`#inline` on a function poisons a *later* `#derive` on a struct — 7-line repro, present
in 6.5.35/6.5.45/6.6.0/6.6.1), not an agnos defect. A second red, `FP-ring3`, appeared in that sweep
and was **a dwell flake**: it passes on two consecutive standalone runs.

#### Result — PASS on everything it actually exercised

- `AGNOS kernel v1.57.1`, `smp: cpus online: 4`, `agnoshi 1.9.11`, `[ASSIST] >` live, keyboard typing.
- **Zero faults.** The only hit for a fault grep is `tss: #DF has IST1 on the direct map OK` — a PASS
  marker, not a fault.
- ⭐ **`run /bin/tlm` → exit 95** and **`run /bin/mlist` → exit 95**. **THIS IS THE HEADLINE:** it is
  the first time the chakshu telemetry repairs have been on iron. `#tracker-iron-v2`'s exit-95s were
  captured 2026-09-03 11:17, **ten hours before those repairs landed at 21:31** — they proved the
  pre-repair exerciser against the pre-repair kernel. This run proves the fixed ones, and `tlm` now
  also carries §4d, so the **AP idle-park fix is confirmed on four real cores**.

#### ⛔ The HID stall was NOT provoked — VOID, not a failure

No `hid: an endpoint halted…` line, and no tally was printed (the tally only existed on the declined
branch at the time of this burn — see below). **Two reasons, both procedural, both now understood:**

1. **The operator's instructions were wrong.** They said to "type while a USB disk does bulk I/O".
   ⛔ **There is no way to drive bulk I/O from the shell** — MSC is enumerate-only. That test could
   not be performed as written.
2. **The USB mass-storage device was never enumerated.** The log shows exactly ONE device:
   `xhci: port 2 connected, FS, slot=1, VID=1452 PID=591, class=0` — the keyboard. ⭐ **agnos binds
   only ONE xHCI controller** (first PCI match, 6 ports) and **archaemenid has two** (`04:00.3`,
   `04:00.4`). A device on the other controller is invisible to agnos. ⇒ For any MSC-adjacent test the
   stick must go in a port belonging to the **same controller as the keyboard**.

#### What changed as a result, so the next attempt is falsifiable

⛔ **`hid_halt_flagged` was printed ONLY from the declined branch**, so a missed provocation produced
silence — indistinguishable from "a stall happened and something swallowed it". Every stop path
(`poweroff` / `reboot` / `halt` / agnsh `exit`) now prints:

```
power: hid halt tally (flagged/confirmed/declined) N/N/N
power: hid stolen-event reclaims N
```

⚠ **`flagged 0` means the PROVOCATION failed — record VOID, not a broken driver.**

#### Procedure for the next HID attempt

There is **no software trigger.** The flag is set only by a Transfer Event carrying cc **4**
(Transaction Error), **6** (Stall) or **8** (Babble); `XHCI_TRB_PORT_STATUS_CHG` is defined and
**never consumed**, so there is no hot-plug handling to lean on.

⇒ Provoke it **physically on the keyboard link**: yank it mid-typing, use a marginal/long cable, or a
flaky unpowered hub. Then `poweroff` and read the tally. Assert **input RESUMES** after the reset —
that is the point of the 16-deep re-arm, and a printed line is not the result.

---

## The next run

No card yet. Its plan is [in the handoff](ml-ai-handoff.md#the-hardware-review-wanted-by-the-maintainer), and its card goes here.
