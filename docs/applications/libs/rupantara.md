# rupantara

Sovereign transformer-forward library (रूपान्तर — *transformation*) — attention, MLP, norms, the block stack, the LM head and KV-cache decode on f64 CPU, for GPT-2-shaped and llama-class models; extracted from attn11.

- **Repository**: [github.com/MacCracken/rupantara](https://github.com/MacCracken/rupantara)
- **License**: GPL-3.0-only
- **Status**: Stable — v1.0+ (the surface is frozen in its `STABILITY.md`)
- **Language**: Cyrius

Forward only: training stays in attn11, tensors in [rosnet](rosnet.md), and the weight format in [tula](tula.md).

Consumers declaring `[deps.rupantara]` (local checkouts, 2026-12-21): anukūlana, attn11.

See the [libs registry](README.md) for the full catalog and dependency context.
