# BURN CARD — 1.56.34 HDMI audio, M9 re-run

> **Read this before you boot. There is no session while you are in agnos — this card is everything.**
> Nothing here needs a decision from me. If something is not on this card, it is my failure, not yours.

---

## 1 — Flash (from agnosticos, in Arch)

```
sudo ./scripts/install-media.sh --update-all
```

**What to check, and it is the KERNEL this time:**

| | expect | note |
|---|---|---|
| `build/agnos` | **1,985,728 B** | this is what changed |
| `/bin/modeset` | **41,800 B**, md5 `c16a0f3b…` | ⚠ **"unchanged" is CORRECT** — the tool did not change |

⛔ **Do not stop on "modeset unchanged" this time.** The last two fixes are entirely in the kernel; the
ring-3 tool is already current from your previous flash. An *unchanged* `/bin/modeset` at 41,800 B is the
expected, healthy result. (It was 41,720 B that was stale — that one is fixed and the gate now catches it.)

---

## 2 — Boot agnos, then type these, in this order

```
rm /.modeset-armed
```
**FIRST. ALWAYS. EVERY BOOT.** Harmless if the file isn't there. Expect either `verified good, latch
cleared -- arming re-enabled for THIS boot`, or nothing.

⭐ **This now actually works, and until 2026-07-31 it did not.** `modeset_disarm()` deleted the file,
verified it gone, printed *"verified good, latch cleared"* — and then left arming dead for the rest of the
boot, two separate ways: it never cleared the boot-lifetime `blocked` flag, and it zeroed the latch inode
without re-creating it. So the recovery this kernel prints at you three times per boot **bricked arming
whether the boot was blocked or clean.** Both fixed; the QEMU disarm lane now asserts *arming works after
the rm*, and that assertion was mutation-tested to fail without the fix.

**→ Now listen ~10 s with nothing running. This is the negative control. It must be SILENT.**

```
modeset --audio-pre
```
```
modeset --audio-post
```

⭐ **THE LISTENING WINDOW IS NOW INSIDE THE COMMAND — you do not time anything.** Each arm blanks the
panel for the transmitter cycle, then prints:

```
modeset: >>> LISTEN NOW -- HDMI live, feed running, 12 s <<<
```

Listen for those 12 s. Then it prints `listening window CLOSED` and restores the inherited signalling, so
**the picture comes back** and you can type the next command.

⚠ The screen may be dark for the whole 12 s — that is expected and is itself a result. Last run the panel
lost signal the moment the link went to HDMI and never recovered, which is why you ended up typing blind.
Now it recovers on its own when the window closes. **If the picture does NOT come back after
`listening window CLOSED`, say so — that is a new fact.**

```
modeset --crccal
```
No listening. Prints three phases × two taps.

```
klug > out2.txt
```

```
rm /.modeset-armed
```
Leaves the box clean for next boot.

**Reboot to Arch.** `out2.txt` is at the root of the agnos-fs partition.

---

## 3 — The one thing only you can answer

The two arms play **different sweeps**. Don't tell me "yes" or "no" — tell me **which**:

| | |
|---|---|
| **LOW sweep** | `--audio-pre` |
| **HIGH sweep** | `--audio-post` |

Roughly an octave and a half apart, non-overlapping. If you heard nothing at all, say that — a null
here is real data now, which is not true of the last five runs.

---

## 4 — If something goes wrong (you're alone; this is the whole list)

| What you see | Do this |
|---|---|
| **`exit 98`** on an arm | The latch. `rm /.modeset-armed`, re-run that arm. |
| **`exit 96`** on `--crccal` | An arm has to run first. Run `--audio-pre`, then `--crccal`. |
| **`exit 84` / usage text** | The tool didn't get the flag. Re-type it. Not a hardware result. |
| **Panel dark, doesn't relight** | Wait ~10 s for the watchdog. Still dark → power-cycle, boot, `rm /.modeset-armed`. Nothing is damaged. Tell me it happened. |
| **Box hangs / keyboard dead** | Power-cycle, boot, `rm /.modeset-armed`. Then `klug > out2.txt` if you can — the previous run's log was already spilled to `/klug.txt`. |
| **Anything unexpected** | `klug > out2.txt`, reboot, hand me the file. Don't improvise a second experiment. |

⚠ **No reflash is ever needed to recover.** Every failure mode above is fixed by a power-cycle and one
`rm`.

---

## 5 — Notes, so nothing here is a surprise

- `modeset --x` and `run /bin/modeset --x` are **iron-proven identical**. Type whichever is shorter.
- The panel going dark mid-arm is **by design** — the #76 transmitter cycle takes the PHY down and back.
- `rc 0` / `exit 95` means the writes went out. **It does not mean sound came out.** Your ear is the
  only oracle for that; the log cannot answer it.
- Every command writes its log to `/klug.txt` as it goes, so even a hang leaves evidence.
