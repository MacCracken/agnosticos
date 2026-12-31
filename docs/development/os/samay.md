# Samay — Task Scheduler

- **Repo**: [MacCracken/samay](https://github.com/MacCracken/samay)
- **License**: GPL-3.0-only
- **Tests**: live counts in the repo's CHANGELOG (the 53 here was the Rust-era monolith count). Cyrius port complete; v1.0+ since 1.0.0 (2026-07-21) — registry row in [`libs/README.md`](../../applications/libs/README.md)
- **Role**: Resource-aware task scheduler (renamed from "scheduler")

Task submission, cron scheduling, resource requirements (CPU/memory/GPU via ai-hwaccel), node capacity matching, priority queues, cancellation.

**Consumers**: daimon, kavach, stiva (optional — via stiva's default-on `accel` feature)
