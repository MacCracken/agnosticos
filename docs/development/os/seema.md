# Seema — Edge Fleet Management

- **Repo**: [MacCracken/seema](https://github.com/MacCracken/seema)
- **License**: GPL-3.0-only
- **Tests**: 135 in the Rust-era monolith; the repo is still a Rust 0.1.0 scaffold (no `cyrius.cyml`)
- **Role**: Edge device fleet management (renamed from "edge")

Fleet registration, heartbeat, OTA updates, MQTT bridge, routing, telemetry, peer discovery, decommissioning.

**Consumers**: daimon (edge mode), sutra
