# Voyager

> **Voyager** — Web browser

| Field | Value |
|-------|-------|
| Status | In development, begun 2026-12-31 |
| Version | See [`VERSION`](https://github.com/MacCracken/voyager/blob/main/VERSION) |
| Repository | `MacCracken/voyager` |
| Runtime | native-binary (Cyrius, GUI and command line) |
| Recipe | none yet |
| License | AGPL-3.0-only |

---

## Why First-Party

A browser is the largest program that most people run, and nearly all of them are one of three engines in another coat. Voyager has an engine of its own, in Cyrius. It was begun to see what a browser needs that AGNOS, Cyrius and the libraries do not have, so it says of every page what it asked for in vain.

It was planned as *Navigator* from 2026-07-13 on.

## What It Does

- Pages over HTTP and HTTPS: text, tables, floats and flex boxes, pictures, links, back and forward
- `--text`, `--shot`, and `--needs`: a page as text, as a picture, or as the list of what is missing for it
- No scripts, forms, cookies, SVG or grid yet

## What It Found

Kept in [`needs.md`](https://github.com/MacCracken/voyager/blob/main/docs/development/needs.md). On the first day, for AGNOS:

- No program finds a host by its name through the stdlib or sandhi: both need AGNOS's own UDP calls, and its nameserver out of the kernel. Filed in both; taar does it right
- One font, without bold, italic or mono, and without Arabic, Indic or CJK letters
- 2 MB for a window without the memory of a graphics card, about 865 x 605
- The desktop kept keys with Ctrl, and showed neither a program's title nor its cursor. Closed the same day, in aethersafha 0.20.0 and voyager 0.0.2
- Nothing hands an address from one program to the browser

## AGNOS Integration

- **Desktop**: in aethersafha's launcher, by `voyager.desktop` in `/usr/share/applications`; it follows the desktop's theme
- **Network**: sandhi for HTTP and TLS. It keeps nothing on the disk
- **Sandbox**: none yet. A process for each site, in a sandbox of kavach's, is its 0.10.0

## Architecture

- One static binary: sandhi (HTTP), sankoch (gzip, deflate, brotli), chitra (pictures), rekha and sadish (letters and shapes), dhancha and cylander (the window)
- Video and sound will come through tarang, once that is ported, over drishti's decoders
- Checked against Chromium's own numbers, and on the AGNOS kernel in QEMU

## Roadmap

0.1.0 moves to cyrius 6.8.9 when that is released, with the gaps above that it repairs. All milestones to 1.0.0 are in [Voyager's roadmap](https://github.com/MacCracken/voyager/blob/main/docs/development/roadmap.md).
