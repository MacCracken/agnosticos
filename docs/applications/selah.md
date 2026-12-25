# Selah

> **Selah** (Hebrew: pause/capture) — AI-native screenshot and annotation tool

| Field | Value |
|-------|-------|
| Status | Released |
| Version | See [`VERSION`](https://github.com/MacCracken/selah/blob/main/VERSION) |
| Repository | `MacCracken/selah` |
| Runtime | Cyrius library since 1.0.0 (2026-11-14); the Rust crate 0.30.0 is frozen in `rust-old/`. The GUI and CLI are [taswir](https://github.com/MacCracken/taswir) |
| Recipe | `zugot/marketplace/selah.cyml` |
| MCP Tools | `selah_*`, five tools on bote, in their own bundle (`dist/selah-mcp.cyr`) |
| Agnoshi Intents | None (the current agnoshi has no per-app intents) |
| Port | N/A |

---

## Why First-Party

No existing screenshot tool has AI-powered automatic redaction of sensitive content or content-aware annotation suggestions. Selah captures through daimon's screen capture API and uses hoosh for OCR text extraction, PII detection, and intelligent annotation placement. All processing stays local.

## What It Does

- Screen, region and monitor capture through daimon, and the clipboard
- AI-powered automatic redaction of sensitive content (passwords, keys, PII)
- OCR text extraction from captured screenshots
- SVG-based annotations (arrows, highlights, text boxes, blur regions)
- Export to PNG, clipboard, and file with metadata stripping

## AGNOS Integration

- **Daimon**: Uses `/v1/screen/capture` API; registers for per-agent capture permissions; leverages screen capture history
- **Hoosh**: LLM inference for OCR interpretation, PII detection, redaction suggestions, and content-aware annotation placement
- **MCP Tools**: `selah_capture`, `selah_annotate`, `selah_redact`, `selah_ocr`, `selah_history`
- **Agnoshi Intents** (the Rust era's planned set — not in the current agnoshi): `selah capture`, `selah annotate`, `selah redact`, `selah ocr`, `selah export`
- **Marketplace**: Category: utilities/capture. Sandboxed with screen capture permission and user pictures directory access

## Architecture

- **Bundles**: `dist/selah.cyr`, `dist/selah-core.cyr`, and `dist/selah-mcp.cyr` for the MCP tools
- **Dependencies**: [chitra](https://github.com/MacCracken/chitra) (PNG, JPEG and BMP in; the encoders are selah's own), [ranga](libs/ranga.md) (blending); [bote](https://github.com/MacCracken/bote) for the MCP bundle. daimon and hoosh are reached over HTTP

## Roadmap

Stable. What is next is in selah's own [roadmap](https://github.com/MacCracken/selah/blob/main/docs/development/roadmap.md).
