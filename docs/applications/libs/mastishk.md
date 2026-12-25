# Mastishk

> **Mastishk** (Sanskrit: मस्तिष्क — brain) — Computational neuroscience

- **Repository**: [github.com/MacCracken/mastishk](https://github.com/MacCracken/mastishk)
- **License**: GPL-3.0-only
- **Status**: Stable - See Repo
- **Language**: Cyrius since 2.0.0 (2026-12-04); a Rust crate through 1.3.0

See the [libs registry](README.md) for the full catalog and dependency context.

---

## What It Does

- **Neurotransmitter**: Monoamine dynamics (serotonin, dopamine, norepinephrine), GABA/glutamate balance, neuropeptides (oxytocin, endorphins), acetylcholine, BDNF neuroplasticity
- **Circuit**: Neural population rate models — excitatory/inhibitory firing rates, synaptic weights, Hebbian learning
- **Sleep**: NREM/REM cycling, adenosine buildup (Process S), sleep debt, ultradian 90-min cycles, memory consolidation
- **HPA**: Hypothalamic-pituitary-adrenal stress cascade — CRH → ACTH → cortisol, negative feedback, allostatic load
- **DMN**: Default mode network — self-referential processing, mind-wandering, meditation suppression, rumination
- **Chronobiology**: Melatonin synthesis from light input, cortisol awakening response (CAR), core body temperature, SCN pacemaker

## Relationship to Bhava

Bhava models *what an entity feels*. Mastishk models *why* — the neurochemistry driving those feelings. Serotonin level feeds mood baseline, dopamine feeds preference/reward, cortisol feeds stress, melatonin feeds circadian rhythm. Mastishk is the brain pressing on emotion.

## Relationship to Rasayan

Neurotransmitter synthesis depends on metabolic precursors (tryptophan → serotonin, tyrosine → dopamine). Rasayan provides the enzyme kinetics and metabolic pathway models that feed mastishk's neurotransmitter dynamics.

## Consumers

- **bhava** — neuroscience bridge (serotonin→mood, dopamine→preference, cortisol→stress, BDNF→plasticity)
- **bodh** — cognitive performance models informed by neurotransmitter state
- **kiran/joshua** — NPC brain chemistry for procedural personality
- **agnosai** — agent cognitive modeling
