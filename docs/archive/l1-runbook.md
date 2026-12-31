# L1 SESSION RUNBOOK

> ⚠ **Status 2026-09-27 — run, and closed.** The L1 sessions ran 2026-07-24/25 (`prior-art/l1-20260724-*`,
> `prior-art/l1-bisect-*`), and the verdict was **VOID**: the positive control did not sound
> ([`prior-art/l1-verdict-0724.md`](../development/prior-art/l1-verdict-0724.md)). The HDMI-audio leg this served was shelved
> 2026-08-11. Kept as the record of the method, not as a pending session.

Print this or keep it on your phone. **During the session you will not have Claude** — the box is
booted without amdgpu and the assistant is not in the loop. Everything you need is here.

---

## What L1 is asking

> Does agnos's HDMI audio sound **only** when the unmute lands on the far side of the transmitter
> edge?

It answers that **without burning an agnos kernel to iron**. If the answer is "the reference
doesn't sound either", that is a real and useful outcome — it means M9-as-scoped is the wrong
bite and the iron burn should not be booked at all.

---

## Before you reboot (normal desktop, ~2 min)

```bash
python3 /home/macro/Repos/agnosticos/scripts/l1-selftest.py
python3 /home/macro/Repos/agnosticos/scripts/l1.py --plan-diff
```

Both must end green. Neither makes any sound — they are logic checks only.

Install the boot entry (**additive**; your default entry is not modified):

```bash
sudo python3 /home/macro/Repos/agnosticos/scripts/l1.py --install-boot-entry
```

It prints the entry and asks you to type `yes`. Say no if you would rather write
`/boot/loader/entries/l1.conf` by hand — `--boot-entry` prints exactly what it would contain.

**Do not change the monitor, the amp, the volume or the cable after this point.** The whole
battery is a within-session comparison; moving the sink mid-experiment invalidates it.

---

## Reboot

**Cold power cycle**, not a warm reboot — this matters. A cold power-off lets UEFI/GOP program the
DCN pipe from a genuine cold state, which is exactly the pipe agnos inherits on its own cold boot.
A warm reboot risks leaving residual DCN state behind, so "the GOP-DVI pipe" would not quite be
the thing under test.

**Best way — no menu race, nothing persistent changed:**

```bash
sudo bootctl set-oneshot l1.conf && sudo systemctl poweroff
```

Then power back on. It boots straight into L1. `LoaderEntryOneShot` is an EFI NVRAM variable, so
it survives the power-off, and the loader **deletes it as it uses it** — the boot after that
returns to your normal default with nothing to undo.

⛔ Do **not** use `systemctl reboot --boot-loader-entry=`: that is a warm reboot.

**Fallback:** plain cold power cycle and pick **`L1 (amdgpu blacklisted)`** at the menu. Note
`loader.conf` has `timeout 3`, so you get three seconds — miss it and you power-cycle again.

You land at a text login, no desktop. The console is `simpledrm` on the UEFI framebuffer — that
*is* the GOP-DVI pipe agnos inherits, which is the entire point.

---

## The session (~30 min)

SSH in from your phone or another machine and sit **within earshot of the speakers**. SSH replaces
the keyboard, not your ears.

```bash
echo 1 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
systemctl --user stop wireplumber pipewire pipewire-pulse pipewire.socket pipewire-pulse.socket
sudo python3 /home/macro/Repos/agnosticos/scripts/l1.py
```

That last line is the whole experiment. It gates, derives, snapshots, commits the key, and starts
presenting numbered windows.

### For each window, two lines

**Line 1 — what you heard, in your own words.** If nothing, type the word `nothing`. Blank is
rejected.

**Line 2 — a 6-character code**, no spaces:

| char | meaning | values |
|---|---|---|
| 1 | grade | `0` nothing · `1` noise floor only · `2` something, wrong or weak · `3` clear programme |
| 2 | bursts | `2`–`5` or `-` |
| 3 | pitch | `A` low · `B` · `C` · `D` high, or `-` |
| 4 | sweep | `U` up · `D` down · `-` |
| 5 | channels | `L` left first · `R` right first · `B` both, or `-` |
| 6 | level vs the loudest window so far | `<` `=` `>` `-` |

**`0` alone is accepted for "nothing".** It will be your most common answer and it is one
keystroke, typeable without looking.

### What you are not told

Which arm is running, what the pattern is, or how many windows are supposed to sound.
**Some, all, or none of them may make sound.** That is what makes your report evidence.

### The screen

**The panel blanks and relights in every window, including the silent ones.** That is by design —
it removes the visual side channel that would otherwise tell you which windows are "real". It is
not a fault. Ignore the screen entirely; that is why you are on SSH.

### The scrollock LED speaks

| LED | meaning |
|---|---|
| solid on | window playing — listen |
| off | silent gap |
| slow blink | waiting for your two lines |
| 2 fast blinks | accepted |
| 3 fast blinks | rejected — retype |

---

## If something goes wrong

**Screen dark and stays dark:** keep going over SSH, it costs nothing. To bail out:

```bash
sudo python3 /home/macro/Repos/agnosticos/scripts/l1.py --restore
```

Safe to run repeatedly. Safe when nothing is broken. Short enough to type blind.

If that does not bring the screen back: **reboot and pick the top/default entry.** Everything is
already fsync'd to disk — a wedge loses at most the window you were in.

**SSH drops:** reconnect and resume; nothing is lost.

**You want to stop early:** Ctrl-C. Windows you completed are kept and revealed; the rest are
recorded `ABANDONED`. Stopping early is a legitimate choice, not a failure.

---

## Afterwards

Reboot into the normal default entry. The session lives in
`docs/development/prior-art/l1-<date>/` and is owned by you.

```bash
python3 /home/macro/Repos/agnosticos/scripts/l1.py --verify docs/development/prior-art/l1-<date>
```

That re-derives the key, re-verifies the hash chain, recomputes the match table, and computes the
preceding-arm correlation. It needs no root and no hardware, so Claude can read it next session.

---

## Two honest limits, so a result is not over-read

**ATOM's live path has never been exercised.** If the pre-flight refuses it, the edge degrades to
`EDGE=SOFT` — stamped into every artifact — and **the silence branch stops being decisive.** A
`SOFT` session can still show sequencing, but it cannot rule it out.

**MMIO ordering from userspace is not agnos's ring-0 ordering.** Every ordering-critical store is
readback-flushed, but this is an experiment about ordering run through a path whose ordering
differs. It is common-mode across arms, so the within-session comparison survives; the transfer
claim to agnos is weaker than the comparison.

Neither of these is a reason not to run it. Both are reasons to write the result down carefully.
