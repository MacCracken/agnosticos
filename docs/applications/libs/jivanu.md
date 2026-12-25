# Jivanu

> **Jivanu** (Hindi: जीवाणु — microbe, bacterium) — Microbiology and microbial sciences

- **Repository**: [github.com/MacCracken/jivanu](https://github.com/MacCracken/jivanu)
- **License**: GPL-3.0-only
- **Status**: Stable - See Repo
- **Language**: Cyrius since 2.0.0 (2026-12-03); a Rust crate through 1.1.0

See the [libs registry](README.md) for the full catalog and dependency context.

---

## What It Does

- **Microbial growth**: Exponential/logistic curves, Monod kinetics, doubling time, growth phases, chemostat models
- **Metabolism**: Michaelis-Menten enzyme kinetics, Lineweaver-Burk plots, metabolic pathways, ATP yield, fermentation
- **Genetics**: Mutation rates, horizontal gene transfer, selection coefficients, Hardy-Weinberg equilibrium, codon table, GC content
- **Epidemiology**: SIR/SEIR compartmental models, R₀ calculation, herd immunity thresholds, epidemic trajectories
- **Biofilm**: Attachment/dispersal stages, quorum sensing, nutrient diffusion (Fick's law), biofilm growth models
- **Antibiotic resistance**: MIC lookup, kill curves, resistance transfer rates, antibiotic classes
- **Taxonomy**: Domain/Gram stain/cell shape/oxygen requirement classification

## Consumers

- **sangha** — epidemiological models feed social dynamics simulation
- **kimiya** — biochemistry overlap (enzyme kinetics, metabolic reactions)
- **kiran/joshua** — ecosystem simulation, disease mechanics in game worlds
