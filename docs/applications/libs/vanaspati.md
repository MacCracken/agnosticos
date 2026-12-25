# vanaspati

> **Sanskrit**: वनस्पति (lord of the forest, plant/tree)

**Botany and plant behavior engine** — growth simulation, photosynthesis, root systems, seasonal cycles, pollination, and ecosystem dynamics.

- **Type**: Shared library
- **License**: GPL-3.0-only
- **Language**: Cyrius since 2.0.0 (2026-12-22); a Rust crate through 1.0.1, on [crates.io](https://crates.io/crates/vanaspati)
- **Bundles**: `dist/vanaspati.cyr`; since 2.1.0 also `dist/vanaspati-weather.cyr`, on [badal](badal.md), `dist/vanaspati-thermo.cyr`, on [ushma](ushma.md), and `dist/vanaspati-fluids.cyr`, on [pravash](pravash.md)
- **Repository**: [MacCracken/vanaspati](https://github.com/MacCracken/vanaspati)

## Relationship to Other Crates

| | vanaspati | kimiya | badal |
|---|-----------|--------|-------|
| **Domain** | Plant biology — growth, photosynthesis, ecology | Chemistry — reactions, kinetics | Weather — atmosphere, precipitation |
| **Model** | L-systems, resource transport, seasonal phenology | Thermochemistry, molecular interactions | Atmospheric dynamics, water cycle |
| **Consumers** | Ecosystem simulation, procedural vegetation | Soil chemistry, nutrient cycles | Climate effects on growth |

## Consumers

- **kiran** / **joshua** — procedural vegetation, ecosystem simulation, seasonal world changes
- **kimiya** — soil chemistry and nutrient cycling for root systems
- **badal** — weather effects on plant growth (rainfall, temperature, sunlight)
