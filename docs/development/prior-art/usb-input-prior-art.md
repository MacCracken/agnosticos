# USB Prior Art — xHCI bring-up, HID keyboard, Mass Storage

Consolidates `xhci-prior-art-audit.md`, `usb-ms-iron-burn-audit.md`, `msc-reset-recovery-prior-art.md` and iron Attempts 32–87 + the 1.44.x / 1.53.7 keyboard arcs. Platform: archaemenid, AMD FCH `1022:1639` (Renoir), USB-keyboard-only (no PS/2). The USB arc predates the `.txt` capture convention — its evidence is `iron-nuc-zen-log.md` and `iron-nuc-zen-photos/attempt-<N>-*.jpg`.

---

## TRUE — ABI, registers, measured values

**PORTSC masks** (`xhci_regs.cyr:249-254`): RO `0x40003C09` (CCS|OCA|Speed|DR, bits 0,3,10-13,30) · RWS `0x0E00C3E0` (PLS|PP|PIC|WCE/WDE/WOE, bits 5-9,14-15,25-27) · NEUTRAL `0x4E00FFE9` (RO|RWS) · W1C `0x00FE0002` (PED bit 1 + change bits 17-23). PR is bit 4, WPR bit 31 — both RW1S, both deliberately OUTSIDE NEUTRAL.

**xHCI EP state machine** (1.2 §4.10.2.1, §4.6.8-10, §6.2.3): on a Stall PID the EP goes Halted, the xHC stops fetching TRBs, posts a Transfer Event with CC = STALL_ERROR (6), and updates the EP Context TR Dequeue Pointer to the halting TRB; the doorbell for that DCI becomes a no-op. Reset Endpoint (TRB type 14) is **legal only from Halted** and moves Halted→Stopped; it MUST be followed by Set TR Dequeue Pointer (type 16) before the EP goes Stopped→Running on the next doorbell. Stop Endpoint (type 15) forces Running→Stopped. EP State = Output EP Context dword 0 bits 0-2. `XHCI_CC_CONTEXT_STATE_ERROR` = 19.

**Command TRB layouts**: Reset Endpoint dw0-2 = 0, dw3 = `(slot<<24)|(ep_index<<16)|(TSP<<9)|(14<<10)|cycle`, TSP (bit 9) = 0 for full state clear. Set TR Dequeue dw0 = `(deq_lo & ~0xF) | DCS`, dw1 = deq_hi, dw2 = `stream_id<<16` (0 for non-stream), dw3 = `(slot<<24)|(ep_index<<16)|(16<<10)|cycle`.

**DCI formula**: bulk/interrupt-IN at endpoint N → `2N+1`; OUT at N → `2N`; control EP0 → 1. AGNOS precomputes per-slot at `row+40` (in) / `row+41` (out).

**Timeout constants** (enum, never `var` — see gvar-init below): `XHCI_CMD_TIMEOUT_SPINS` = 10000000 (~25-50 ms Zen, `xhci_cmd.cyr:70`) · `XHCI_BULK_TIMEOUT_SPINS` = 200000000 (~0.8-1.2 s, `xhci_cmd.cyr:86`) · `XHCI_EVT_RING_SEGMENT_SIZE` = 256 (`xhci_ring.cyr:64`).

**USB Mass Storage**: class triple interface `0x08` / subclass `0x06` (SCSI transparent) / protocol `0x50` (BBB); `bDeviceClass` is `0x00` so the walker must descend to the Interface Descriptor. GET_MAX_LUN = `bmRequestType 0xA1, bRequest 0xFE, wValue 0, wIndex intf, wLength 1` — many vendors STALL it, which per spec means single-LUN; `msc_get_max_lun` returns 0 on any control-in failure. CBW = 31 bytes: `dCBWSignature 0x43425355` ('USBC' LE) @0, host tag @4 (echoed in CSW), `dCBWDataTransferLength` @8, `bmCBWFlags` direction bit 7 @12, `bCBWLUN` low nibble @13, `bCBWCBLength` 5-bit @14, CDB from @15. CSW signature is `0x53425355` ('USBS'). Reset Recovery control requests: BOT Reset `0x21/0xFF/0/intf/0`; CLEAR_FEATURE(ENDPOINT_HALT) `0x02/0x01/0/ep_addr/0` on each bulk EP.

**CMOS checkpoint slots.** The archaemenid BIOS clobbers 0x42/0x43/0x44 every cold POST, so AGNOS signal slots live in 0x50-0x7F. xHCI owns **0x60-0x87** (0x62 xECP outcome, 0x63 CCS bitmap, 0x64 reset mask, 0x65-0x67 per-port PP, 0x68-0x6A/0x7A-0x7E SupProto caps, 0x6B PP set mask, 0x6C/0x6D PLS, 0x6E/0x6F HCCPARAMS, 0x71/0x72 PAT+MTRR MSRs, 0x73-0x76 page-table entries, 0x80 MaxScratchpadBufs, 0x84/0x86/0x87 sentinels). USB-MS owns **0x52-0x57**: 0x52 class-triple match + bulk EP enumeration · 0x53 Configure Endpoint OK · 0x54 TUR pass · 0x55 INQUIRY decoded · 0x56 READ CAPACITY decoded · 0x57 registered as `blk_active=BLK_USB_MS` (fires only when no NVMe/AHCI — on archaemenid, correctly never). HID stamps 0x50 = 0x33. `xhci_cmos_stamp(slot,val)` (`xhci_port.cyr:61-70`) is generic: 0x70/0x71 for slot < 0x80, extended 0x72/0x73 above. **`/dev/nvram` does not work on archaemenid** — read CMOS via `iopl(3)` + raw port IO (`scripts/src/read-boot-log.cyr`).

---

## TRUE — THE PORTSC DOUBLE-MASK BUG (Repair EE, 2026-05-17)

One line, five days, 19 iron attempts, 13 falsified hypotheses. `xhci_portsc_write` (`xhci_port.cyr:467`) did:

```
store32(addr, (value & XHCI_PORTSC_NEUTRAL) | (w1c_clear & XHCI_PORTSC_W1C));
```

Callers already pass a pre-neutralized value; the helper re-applied the neutral mask to an already-neutralized-and-OR'd value and stripped PR (bit 4, RW1S) straight back out.

**Arithmetic**, call site `xhci_port.cyr:590` — `xhci_portsc_write(port, (psc1 & NEUTRAL) | 0x10, 0)`:
`((psc1 & NEUTRAL) | 0x10) & 0x4E00FFE9` = `(psc1 & NEUTRAL) | (0x10 & 0x4E00FFE9)` = `(psc1 & NEUTRAL) | 0x00`.
**Every PORTSC.PR write across Attempts 32-54 wrote PR=0**, and the controller correctly absorbed each one — a valid neutral PORTSC update requesting no change.

Every observation is explained by that one line: USBSTS `0x00` (no CNR/HCH/HSE/HCE — the write was accepted) · PSCchg `0x00` (no reset transition, so no PRC/PEC) · PLS stuck at Polling `0x07` (the port state machine never left Polling) · PR retry = `0x03` (3 silent absorbs, deterministic) · CMOS `[0x6D]` PLS pre-PR = `0x07` (precondition met — the bug is in the write itself) · CCS bitmap `0x04` (port 3 connected; connection detection worked, only reset was broken). All 13 hypotheses (F5 / X / V'' / b / W / b' / c / Z / AA / BB / CC / DD / H1-H4) were falsified **because none of them touched `xhci_portsc_write`** — every "fix" was downstream of a register write that never happened.

**Why convergent prior art surfaced it**: EDK2 `MdeModulePkg/Bus/Pci/XhciDxe/Xhci.c` and Linux `drivers/usb/host/xhci-hub.c` both compute `neutralized = (read & RO) | (read & RWS)` then `write = neutralized | NEW_RW1S`, and **neither re-applies the neutral mask**. Neutralization is a ONE-SHOT operation; the OR-in of RW1S bits is final. The helper was correct only for RWS callers (`xhci_ports_power_on` OR-ing PP `0x200`, which IS in NEUTRAL) and broke every RW1S write (PR `0x10`, WPR `0x80000000`).

---

## TRUE — THE `events_seen=0` ARC WAS A CYRIUS COMPILE-TIME BUG

13 repair letters (FF through QQ'') across Attempts 56-63 on the same symptom, **all falsified**, because the root cause was not silicon. A top-level `var X = INT_LITERAL;` read as 0 before module-init ran: in agnos's `kmode==1` boot the kernel body lives in `PARSE_PROG` and never returns, so the `EMIT_GVAR_INITS` block that stores the literals never executed.

Two load-bearing zero-reads:
- `XHCI_CMD_TIMEOUT_SPINS = 10000000` read as 0 → `while (wait < 0)` exited immediately → `events_seen=0` every time.
- `XHCI_EVT_RING_SEGMENT_SIZE = 256` read as 0 → `xhci_rings_init`'s `store32(erst + 8, ...)` planted ERST entry 0 with Ring Segment Size = 0, so the controller had **no slot to write Command Completion Events into**. Verified via QEMU monitor `xp /4wx <erst_phys>`: bytes 8-11 read `0x00000000` instead of `0x00000100`.

Fixed at the **language level** in cyrius v5.11.64 (image-static init for literal-RHS gvars across every backend; regression `tests/tcyr/gvar_static_init.tcyr`; issue `2026-05-18-gvar-init-order-zero-reads.md`). Both constants are now `enum` — enum constants compile to literals, so there is no init order to get wrong.

**THE QEMU LANE WAS THE UNLOCK.** The identical symptom reproduced on a completely different controller — `qemu-xhci`: CSZ=0, no USBLEGSUP, no scratchpad bufs, BAR at 768 GB — which proved silicon could not be the cause. **Lesson: when symptom + spec + a four-source prior-art diff all conflict, compiler-class bugs belong on the suspect list EARLY.**

⛔ A pre-existing comment at `xhci_cmd.cyr:107-115` had **already named the gvar-init hypothesis at Attempt 58** (suspecting it for `XHCI_DIAG_SUBMIT_MAX`) — but the workaround applied there was consumer-side, which masked the load-bearing register-write case for another five attempts.

---

## FALSIFIED — the repair-letter ledger (each left `events_seen=0` intact)

| Letter | What it did | Result |
|---|---|---|
| FF (A57) | `xhci_start` writes IMAN = `0x3` (IP W1C-clear + IE=1) instead of `0x1` (`xhci.cyr:541`) | Read-only Edit A confirmed IMAN=2 (IE=1, IP cleared) — FF stuck, symptom unchanged |
| GG (A58) | AMD-Vi global IOMMU disable for Renoir: walk PCI 0:0.2 cap list for ID `0x0F`, confirm type bits [18:16]==0x3, map MMIO UC, write IOMMU Control Reg at MMIO+0x18 = 0 | FB: `amdvi: cap@64 mmio=4247781376 en=1` → `amdvi: disabled, ctrl_rb=0`. AMD-Vi **was** firmware-enabled and the write succeeded — **eliminated the strongest platform-side DMA-gating candidate** |
| HH (A60) | Post-doorbell `load32` readback flush in `xhci_cmd_submit` | Unchanged |
| JJ (A60) | Universal `load32` readback flush on EVERY operational + runtime register write (CRCR/DCBAAP/ERSTBA/ERSTSZ/ERDP/IMAN/USBCMD/CONFIG) | Unchanged — **closes the whole posted-write class** |
| KK (A60) | CNR (USBSTS bit 11) poll before any operational write | No `CNR never cleared` line ever printed — CNR was already clear at the first poll |
| LL | Link TRB initial cycle fix (`xhci_ring.cyr:179-192`, dropped `\| 0x1`) | Defensive only — the first Enable Slot never traverses the Link TRB |
| MM (A61) | PCI MSI-X Function Mask cleared with Enable=1 (`pci_enable_msix_unmasked`) | Unchanged |
| NN (A62) | The two convergent write-order divergences (below) | Unchanged |
| OO (A62) | Four sub-repairs: (A) USBSTS RW1C-clear at `xhci_start` entry · (B) IMAN.IE moved AFTER R/S=1, reversing FF · (C) explicit `mfence` before the doorbell · (D) cmd-ring TRB readback flush | Unchanged |
| QQ / QQ'' (A63) | **The MSI-X Table had NEVER been written** — every vector at reset (Address=0, Data=0, Vector Control=1). Three-phase fix: Enable+FuncMask=1 → write vector 0 Address Lo `0xFEE00000`, Hi 0, Data `0x40`, Vector Control 1 → clear FuncMask. Must run AFTER `vmm_remap_uc_2mb`. +400 B | Unchanged |

**The four-source register-write-order audit** (Linux v6.13 `xhci-mem.c`, FreeBSD HEAD `xhci.c`, Haiku `xhci.cpp`, EDK2 `XhciSched.c`) found two convergent divergences: **ERDP before ERSTBA** (3 of 4 — FreeBSD 1505-6, Haiku 1744-5, EDK2 2651-9; Linux the outlier at 2871) and **CRCR after interrupter setup** (2 of 4 — FreeBSD 1517-23, Haiku 1756-7). A third, an explicit mem-flush before ERSTBA, was 1-of-4 (FreeBSD only, PR 237666, for weakly-ordered archs) and was skipped as a no-op on x86 TSO. Both landed as Repair NN, both burned, symptom persisted. **They remain in the code as spec-correct convergent alignment — proof that ZERO-RISK CONVERGENT HYGIENE IS NOT THE SAME THING AS A FIX.** The audit rated its own confidence **medium-low** and said so: a Port Status Change event *did* drain while Command Completion Events did not, which is not the shape of "the interrupter was never armed."

**Three agnos bugs surfaced ONLY by the QEMU lane, all invisible on iron**: (1) xHCI BAR above 4 GB unmappable — `vmm_remap_uc_2mb` handled only PML4[0] while `qemu-xhci`'s BAR lands at 0xC000000000 (768 GB); (2) **CSZ=1 hardcoded** — `xhci_alloc_input_ctx` wrote Slot Context at 0x40 and EP0 at 0x80 (64-byte layout), but `qemu-xhci` is CSZ=0 (32-byte), so the controller read Slot Context at 0x20 (zeros) and Address Device returned ccode=5; (3) **Add Flags carry-forward** — `xhci_input_ctx_add_interrupt_in` OR'd new Add bits onto the stale A1 (EP0) flag left by `xhci_alloc_input_ctx`, so Configure Endpoint reloaded EP0 from a stale Input Context whose TR Dequeue Pointer had not moved since Address Device → ccode=5. Linux's `xhci_init_input_control_ctx` sets Add Flags = A0 | A_new only.

---

## TRUE — THE IMAN.IP EDGE BUG (fixed 1.53.7, iron-validated 2026-07-10)

The interrupt-driven USB-HID keyboard fired **exactly one MSI-X then died**: `xhci: RX MSI LIVE (first USB-HID IRQ serviced, vector 0x51)` printed, then hang. `xhci_rx_handler` (`pic.cyr`) called `hid_poll()`, set `xhci_rx_irq_seen`, and `apic_eoi()`d the LAPIC — it updated ERDP.EHB inside `hid_poll` but **never W1C-cleared IMAN.IP**. Per xHCI 1.2 §5.5.2.1 an MSI-X message fires on the IP **0→1 EDGE**; init sets IMAN=0x3 at `xhci.cyr:622` and nothing re-cleared IP, so the second event found IP already 1 → no edge → no message → the `hlt`-blocked shell waited forever.

Fix (`hid.cyr:429`): `xhci_rt_write32(ir0 + XHCI_IR_IMAN, 0x3)` at the **TOP** of `hid_poll`, after the `hid_kbd_slot_id != 0` guard (so `xhci_rt_base` is valid) — W1C-clear IP, keep IE, done EARLY so an event arriving mid-drain re-sets IP and queues the next message. QEMU regenerates the message regardless (lenient); **real AMD FCH enforces the edge**. r8169's MSI (vector 0x50) on the SAME box DOES clear its interrupt status — xHCI was the outlier.

---

## TRUE — THE HID RING-EXHAUSTION EP STALL (1.44.x)

The keyboard transfer ring was armed only **1 TRB deep**. Ring 3 runs IF=0 between syscalls and `hid_poll` only runs from the read spin, so during the command-execution gap between two prompt reads the lone TRB is consumed by a key release, the controller hits the empty ring at the next service interval and **STALLS the interrupt-IN endpoint** — and a bare re-arm plus doorbell does NOT reliably restart a stalled interrupt EP on real xHCI. Keyboard wedged after command 1 (frozen, not rebooted — CPU alive on the timer).

**Endpoint-specific, not a global ring or SMM desync**: MSC storage on the SAME shared event ring kept working throughout. Same class as the 1.33.4 run-off-the-end lockup the Link TRB fixed (different trigger: gap-depletion vs page-end wrap; identical cure: keep the ring from emptying).

Fix (`hid.cyr:251-275`): arm a batch of **depth 16**, top up in `hid_poll` (`hid_arm_xfer_trb`, `hid.cyr:359`), plus a read-entry doorbell kick `hid_kbd_kick()` (`hid.cyr:393`). All 16 TRBs point at the shared `report_buf` — only one IN completes per interval so reports never overlap; a gap coalescing >1 report keeps the LAST (the resting key state). Link TRB at slot 255, initial C=0, TC=1. **QEMU cannot model the stall** — only no-regression validation is possible there.

---

## TRUE — USB Mass Storage iron ladder (Attempts 83-87, 2026-05-21)

Every burn stayed boot-to-shell clean on NVMe primary because `msc_probe_slot` returns 1 regardless of post-Configure-EP failure — the MVP gate was never at risk.

**Attempt 83 PARTIAL.** Enumeration on iron: port 3, HS, slot=2, VID=2358 (`0x0936`), PID=5096 (`0x13E8`), `bDeviceClass`=0x00, BBB intf=0, bulk-IN `0x82`, bulk-OUT `0x01`, MPS 512/512, MaxLUN=0. Every field differs from QEMU's `usb-storage` (VID `0x46F4` PID `0x0001`, SuperSpeed, EPs `0x81`/`0x02`, MPS 1024) — which is what made the burn informative. ⚠ The print `TEST UNIT READY -> not ready / failed (CSW status != 0)` was **MISLEADING generic else-branch prose. NO CSW WAS EVER DECODED.** The real trace was `xhci: transfer event timeout` (`xhci.cyr:810`) → `msc: CSW transfer timeout` (`msc.cyr:660`) → sticky `transport_failed` at `row+69`. The audit's NOT_READY hypothesis was **UNVERIFIED, not confirmed**. Second finding: the TUR-pass gate at `msc.cyr:317-381` stopped INQUIRY *and* RC10 *and* registration — the audit had asserted INQUIRY continues regardless, which is spec-correct (SPC-4 §6.6 works regardless of Ready; SBC-3 §5.10 RC10 does require it) but the code did not match.

**Attempt 84 PARTIAL.** Reset Recovery printed `Reset Recovery OK` 3× and the next bulk transfer wedged each time at a different step (INQUIRY data phase, then TUR retry 1 CSW receive, then TUR retries 2 and 3 CBW issue). A **CSW tag mismatch immediately before** the first recovery — signature `0x53425355` validated but the tag echo did not match the CBW just issued — proved a leftover CSW from the aborted INQUIRY sat in the device's bulk-IN buffer. Stick re-identified as Silicon Motion VID `0x090C` PID `0x1000`. Photo `attempt-84-usb-ms-phase-2-5-reset-recovery-still-wedged.jpg`.

**Attempt 85 FALSIFIED.** `msc: Reset Endpoint(bulk-IN) failed` ×2 aborted the chain before Set TR Dequeue could fire. Root cause: the wedge was a transfer-event **timeout, not a device STALL**, so the EP never entered Halted; Stop Endpoint had already moved it to Stopped; Reset Endpoint on Stopped returns Context State Error (CC=19), which the helper treated as hard failure. Photo `attempt-85-usb-ms-phase-2-6-endpoint-reset-failed.jpg`.

**Attempt 86 FALSIFIED.** The Phase 2.7 stack executed exactly as designed (`Reset Recovery OK` ×3, no Reset Endpoint failure — the Attempt-85 path is dead, the 100 ms stall held) and every post-recovery TUR retry still returned **CSW signature mismatch**.

**Four-source Reset Recovery convergence** (Linux deliberately NOT load-bearing, per "LINUX ISN'T THE ONLY RESOURCE OF PRIOR ART" 2026-05-21): FreeBSD `xhci.c` `xhci_get_endpoint_state` + `xhci_configure_reset_endpoint` (state-aware dispatch: HALTED→Reset, STOPPED→skip, default→Stop) · FreeBSD `umass.c` (~50 ms implicit via the state-machine `.interval` between RESET1→2→3) · OpenBSD `umass.c` `umass_bbb_reset` (unconditional CLEAR_FEATURE on both EPs, no Reset Endpoint at all) · EDK2 `UsbMassBot.c` `UsbBotResetDevice` (**explicit 100 ms `gBS->Stall`** after BOT Reset, spec rationale quoted inline: *"The device shall NAK the host's request until the reset is complete"*) · Linux `usb_stor_Bulk_reset` `msleep(100)`. **Convergent**: device-side reset FIRST; CLEAR_FEATURE unconditional on both EPs; Reset Endpoint gated on Halted; TSP=0; Stream ID 0. **Divergent**: the post-BOT-Reset delay — convergent minimum 100 ms. AGNOS Phase 2.6 had ZERO delay. Final Phase 2.7 ordering: (1) BOT Reset → (2) 100 ms stall (50M-iteration busy-wait, calibrated against the 5M ≈ 5-10 ms loop at `msc.cyr:369`) → (3-4) CLEAR_FEATURE ×2 → (5) drain stale events → (6) Stop Endpoint ×2 → (7) Reset Endpoint ×2 gated on Halted → (8) ring rewind → (9) Set TR Dequeue ×2 → (10) clear sticky.

**The stale-Transfer-Event mechanism** (load-bearing): `xhci_wait_transfer_event` spins for the timeout waiting for an event whose `slot_id` matches, returns 0 on timeout, and **does not flush the event ring**. The device then DMAs its late INQUIRY response, the xHC posts a Transfer Event, and the next call picks that up as the new CBW's completion — so the subsequent CSW read grabs the wrong CSW. Linux avoids this implicitly because Stop Endpoint generates a "Stopped" Transfer Event that flushes the in-flight TD. Fix: `xhci_drain_transfer_events(slot_id)`, and it must run **AFTER** Stop Endpoint (Stop Endpoint itself posts events for pinned TRBs, xHCI 1.2 §4.6.9.1).

**The Phase 2.8 eight-bug stack that made Attempt 87 pass**: (1) **PRIMARY** — the 10M command-ring timeout was being applied to BULK transfers, abandoning the INQUIRY data phase mid-flight; fixed with `XHCI_BULK_TIMEOUT_SPINS` = 200M (~1 s). (2) Stale events attributed to the wrong TRB → `xhci_wait_transfer_for_trb(slot_id, expected_trb_phys, expected_len)` for strict matching. (3) **Direct cause of the repeating signature mismatch** — no SHORT_PACKET residue check; the device's ZLP-then-real-CSW pattern after recovery left `csw_phys[0..3]` = 0. Fixed by reading Transfer Event dw2 bits 23:0 and rejecting `residue >= expected`. (4) No entry guard on `msc_bbb_exec` → `msc_scsi_exec(retries)` runs Reset Recovery before the first retry when the sticky is set. (5) Drain mis-positioned before Stop Endpoint. (6) Hand-rolled TUR retry loop duplicated the wrapper shape → INQUIRY/TUR/RC10/REQUEST SENSE/READ/WRITE all migrated onto the wrapper. (7) Missing Stop Endpoint on transfer-event timeout, collapsed into the entry guard. (8) `xhci_cmd_set_tr_dequeue` had `param_hi = 0` hardcoded — harmless while PMM stays below 4 GB, malformed for future high-memory placement; now full 64-bit.

**Two latent `msc.cyr` ring bugs found while the file was open**, neither firing in steady state (64-TRB rings, ~3 TRBs per CBW round-trip ⇒ ~21 round-trips per wrap, and Reset Recovery rewinds `idx` to 0 first): `msc_bulk_enqueue` (`msc.cyr:526-532`) toggled `cycle` on wraparound but never wrote it back to `row+cycle_off`, so the second pass reloaded a wrong cycle; and `msc_alloc_bulk_ring` (`msc.cyr:484-487`) wrote the Link TRB with cycle=1 at allocation and never updated it, violating xHCI 1.2 §4.9.2. Both folded in — current source writes `cycle` back at `msc.cyr:533` and rewrites the Link TRB with the outgoing producer cycle at `msc.cyr:515`.

### ATTEMPT 87 — PASS (agnos 1.31.3, same iron, same Silicon Motion stick)

```
msc: slot 2 BBB intf=0 bulk-IN=130 bulk-OUT=1 MPS(in/out)=512/512 MaxLUN=0
msc: slot 2 INQUIRY: vendor='General' product='USB Flash Disk' rev='1100' type=block
msc: slot 2 TEST UNIT READY -> ready (Pass)
msc: slot 2 READ CAPACITY: last_lba=252051455 blk=512B -> 123072 MiB
msc: 1 mass-storage device(s) detected
```

252,051,456 LBAs × 512 B ≈ 120 GiB, matching the nameplate. **`xhci: bulk transfer event timeout` was ABSENT.** Third storage-class iron debut closed (NVMe @80, SATA @81, USB-MS @87). `MSC_RW_DEMO=1` LBA-100 sentinel round-trip iron-validated here — that is what makes `msc_blk_write` a proven primitive. Builds: default 492,992 B / with demo 493,688 B.

---

## FALSIFIED — do not re-chase

- ⛔ **`pic_mask_pit()` is REFUTED THREE WAYS and is a no-op, not the fix.** It predicts a permanent wedge but `ls` survives; it would kill `help` mid-line; and legacy i8042 emulation is already torn down by the xHCI claim. It stays in the code as harmless.
- ⛔ **The 1.44.18 SMP AP wake is FALSIFIED as the keyboard-death cause** (burn 4, 2026-06-13): the boot FB read `smp: AP wake gated (MVP single-core)` on a HEAD build, proving the gate took effect, and the shell still died after one command. Do not re-burn.
- ⛔ **The firmware USB-legacy i8042-emulation SMM-stall theory and its `hlt`-park fix** were burned and falsified (burns 5/6, no improvement).
- ⛔ **Burns 3, 4 and 5 all chased a DEAD PATH**: archaemenid has no PS/2, so IRQ1 / `kb_isr` / the PIC are dead code on that box. Keystrokes arrive only via xHCI `hid_poll`. (`agnos/scripts/agnsh-irq1-repro.py` boots with no `usb-kbd` so HMP `sendkey` drives q35's i8042 → IRQ1 → `kb_isr`; that is a QEMU test stand-in for the IRQ1 code path, **not** a PS/2-on-iron suggestion.)
- ⛔ TSP=1 soft-reset (Linux's `xhci_endpoint_reset(ep, true)`) — held for Phase 2.8, never needed; bulk-only MSC EPs are not stream-capable.
- ⛔ A Silicon Motion `0x090C` vendor quirk — Linux's `unusual_devs.h` carries ~200 commodity entries and `0x090C` appears for several PIDs (`US_FL_NO_WP_DETECT`, `US_FL_NEEDS_CAP16`), but **PID `0x1000` has NO entry**: Linux handles it with the default flow. No quirk-table investment is justified.

**USB-MS pre-burn hypotheses vs what happened**: (1) GET_MAX_LUN STALL — already handled, no behavioral difference. (2) TUR NOT_READY on cold insertion — SHAPE matched, but the real fault was one layer deeper (transport, not SCSI semantics); see the Attempt-83 misleading print above. (3) INQUIRY < 36 bytes (`AdditionalLength` at byte 4) — never fired; decoded fields at offsets 0-35 are always populated on a compliant device. (4) ≥2 TiB devices saturate READ CAPACITY(10) at `last_lba = 0xFFFFFFFF` and need RC16 (SBC-3 §5.11, service action 0x10, still unimplemented) — avoided by device choice. (6) SuperSpeed bulk MPS / Max Burst — `add_bulk_pair` sets Max Burst 0 (single-burst), correct at every speed grade, perf-only. (7) PortSC reset timing on real silicon — carry-over from xHCI bring-up, not MSC-specific.

---

## OPEN

- **USB-HID MOUSE GAP** — verified against 1.56.23 source, not inferred. `xhci.cyr:1235` matches exactly `bInterfaceClass == 0x03 && bInterfaceSubClass == 0x01 && bInterfaceProtocol == 0x01`; protocol `0x02` (boot mouse) falls to the else branch, sets `in_kbd_intf = 0`, and the interface is dropped. `hid.cyr:17` is single-keyboard, first-wins, boot protocol only — there is no report-descriptor parser. **What it needs**: accept protocol `0x02`, a second interrupt-IN endpoint, and `SETU_INPUT_POINTER` delivery. No isochronous, no hub, no hot-plug — a boot mouse is an interrupt-IN device exactly like the keyboard, and `xhci_input_ctx_add_interrupt_in` already configures that endpoint type. ⛔ **Correction 2026-08-03: the claim that "the compositor-side input plumbing (press+release, `SETU_INPUT_*`) is already proven" is RETRACTED** — its only evidence was `aethersafha-doom-input-smoke.sh`, a FALSE GREEN that ran on the `AETHERSAFHA_SETU_SELFTEST` kernel (`net_ip = 0x7F000001`, without which — **before the kernel's `net_src_for`, agnos 1.56.34** — no setu client could connect on agnos); that smoke is deleted. The plumbing exists as *code* and is proven on **Linux**; ⚠ note the transport was later shown connecting un-rigged post-`net_src_for` (2 clients, QEMU `-smp 1`, 2026-08-02) — what has never been shown on agnos is *input delivery* to a client, and that waits on the `anu` transport (agnos `planning/ipc.md` §9), TCP-on-loopback being retired as the wrong primitive rather than as broken. The **kernel half described here — the xHCI/HID gap — is unaffected and accurately stated.**
- **USB-MS hypothesis 5 — STILL TRUE, still deferred.** SCSI MMC optical drives report `block_size` 2048. `msc_register_block_dev` passes the real `lba_bytes` through to `blk_register_usb_ms`, which sets `blk_lba_bytes = 2048` correctly — but **GPT and fatfs consumers hardcode `* 512`**, so an optical iron burn WILL misinterpret the partition table. `msc_read_demo` skips non-512-B sectors silently. Optical iron is its own audit.
- READ CAPACITY(16) for ≥2 TiB USB HDDs — unimplemented.
- Multi-device USB topology (hub + multiple sticks) — the code supports multiple slots but has only ever been validated against one device.
