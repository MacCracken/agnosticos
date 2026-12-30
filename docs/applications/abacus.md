# Abacus

> **Abacus** — Desktop calculator and unit converter

| Field | Value |
|-------|-------|
| Status | Released |
| Version | See [`VERSION`](https://github.com/MacCracken/abacus/blob/main/VERSION) |
| Repository | `MacCracken/abacus` |
| Runtime | native-binary (Cyrius, GUI) |
| Recipe | `zugot/marketplace/abacus.cyml` |
| Port | Done: Cyrius since 1.0.0 (2026-12-28) |

---

## Why First-Party

Abacus is the desktop calculator application for AGNOS, providing a native GUI for mathematical expressions and unit conversions. It is written in Cyrius over [abaco](https://github.com/MacCracken/abaco)'s exact numbers, with a grammar and a unit table of its own, and opens its window through [cylander](https://github.com/MacCracken/cylander) on aethersafha and on Wayland. The Rust version ended at 2026.12.26.

## What It Does

- Desktop GUI calculator with full expression support
- Unit conversions: 103 units in 18 categories. Currency is recognised and has no source of rates yet
- Questions in plain words ("what's 15% of 847?"), by a small parser of its own: nothing leaves the machine
- Graphs of a function, and copy and paste
- The theme of the desktop, or another one chosen in its window (1.2.0)
- Session history and variable persistence

## AGNOS Integration

- **Desktop**: in aethersafha's launcher when `/bin/abacus` is on the disk; it follows the desktop's theme from aethersafha 0.19.1 on
- **Marketplace**: Category: desktop-utility. Desktop seccomp mode, no network access, data dir `~/.abacus/`

## Architecture

- One static binary: abaco for the numbers, dhancha for the widgets, cylander for the window, rupa for the colours
- Desktop entry: `abacus.desktop` (Category: Utility/Calculator)
