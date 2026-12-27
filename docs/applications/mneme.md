# Mneme

> **Mneme** (Greek: memory) — AI-native knowledge base, in Cyrius (a port of the original Rust workspace, frozen at `rust-old/` as its parity oracle)

| Field | Value |
|-------|-------|
| Status | Released |
| Version | See [`VERSION`](https://github.com/MacCracken/mneme/blob/main/VERSION) |
| Repository | `MacCracken/mneme` |
| Runtime | native-binary (Cyrius) — terminal UI, plus `mneme serve` |
| Recipe | `zugot/marketplace/mneme.cyml` |
| MCP Tools | `mneme_*`, served by `mneme serve` |
| Agnoshi Intents | None (the current agnoshi has no per-app intents) |
| Port | 8100 — `mneme serve [port]`'s default (MCP endpoint, 1.1.0); the TUI needs none |

---

## Why First-Party

Notes are Markdown files in a folder on the user's own machine, with an index beside them, and an agent can read and write them through the MCP tools. The aim is search by meaning and questions answered from the notes, both with local models. Neither works yet: see below.

## What It Does

- Notes in Markdown, in a terminal interface or through eight MCP tools (`mneme serve`)
- Full-text search in any script, tags, and links between notes with their backlinks

Written and tested, and reached by no command yet (as of 1.4.0):
- Import from Obsidian, Notion and Markdown folders; export to HTML and PDF
- The HTTP routes, and the AI modules (concepts, tag suggestions, summaries, clusters). Nothing calls a model: summaries, completion and translation fall back to local text handling.
- Search by meaning. Its parts are there and not joined, so every search is full text (first on mneme's own roadmap).

## AGNOS Integration

- **Daimon**: with `MNEME_DAIMON_URL` set, `mneme serve` registers its MCP tools. The calls for daimon's health and RAG routes are ported and nothing uses them; daimon serves no `/v1/vectors`.
- **Hoosh**: the intended source of embeddings (`/v1/embeddings`) and of generated text; not used yet
- **MCP Tools**: `mneme_create_note`, `mneme_get_note`, `mneme_update_note`, `mneme_search`, `mneme_search_feedback`, `mneme_query_graph`, `mneme_list_vaults`, `mneme_switch_vault`
- **Agnoshi Intents** (the Rust era's planned set — not in the current agnoshi): `mneme search <query>`, `mneme ask <question>`, `mneme note <action>`, `mneme tag <action>`, `mneme export <format>`, `mneme import <file>`, `mneme link <action>`
- **Marketplace**: Productivity/Knowledge category; sandbox profile allows read-write document directories, network for sync

## Architecture

- **Modules** (pure Cyrius, `src/`, ported one-for-one from the Rust crates): `core_*` (note model, links, tags, graph), `store_*` (patra-backed metadata — was SQLite — plus file storage and the multi-vault registry), `search_*` (full-text + semantic, retrieval optimizer), `ai_*` (Q&A bridge, tagging, summarization, linking, clustering), `api_server` (HTTP router), `ui_*` (terminal UI, ported from the Rust `mneme-ui`'s ratatui app), `mcp_*` (MCP server), `io_*` (markdown, HTML, PDF, Obsidian/Notion import)
- **Dependencies**: patra (storage), bayan (JSON/TOML, Markdown, PDF), sandhi (HTTP), sigil — see the repo's `cyrius.cyml`
- The original Rust workspace (`mneme-core` / `-store` / `-search` / `-ai` / `-api` / `-ui` / `-mcp` / `-io`; SQLite, Tantivy) is frozen at `rust-old/`

## Roadmap

- Real-time collaboration via federation
- Spaced repetition system for review
- Handwriting/OCR ingestion via selah integration
- Knowledge graph visualization improvements
