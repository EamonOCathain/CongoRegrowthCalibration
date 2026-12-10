# Congo regrowth calibration

Calibrating the forest model **ELM-FATES** against the **Yoko chronosequence** (forest stands of
different ages since clearing, near Kisangani) with **MOSS-Wave**: Gaussian-process emulators,
history matching and MCMC. These notes record what was tested, what went wrong, what was tried and
what was learnt.

New to the terms? Start with the [glossary](glossary.md).

## Current status

*Last updated 10 December 2026.*

**Latest:** history-matching wave 1 on the real observations, with the agc fraction channels added,
kept **75.6% of the prior**: the emulators are too uncertain (R² about 0.5) to rule out much
([section 4.4](04_history_matching.md#44-wave-1)). 200 parameter sets for wave 2 are proposed but not
yet run.

**Decisions made:**

| what | decision | why |
|---|---|---|
| channels | 6 per-type + 3 NPP; total agc dropped; + pioneer and sb fractions of agc | [1](01_data_and_channels.md), [4.3](04_history_matching.md#43-adding-fraction-channels) |
| observation error | Felicien's per-observation sds (sd column), never shrunk | [2.1](02_observation_error.md#21-should-the-sd-column-replace-the-heteroscedastic-formula), [2.2](02_observation_error.md#22-with-feliciens-sds-alone-nothing-fits) |
| model discrepancy | per channel, median over the 10 best joint runs; 0.2 on the fraction channels | [2.3](02_observation_error.md#23-choosing-the-discrepancy), [4.3](04_history_matching.md#43-adding-fraction-channels) |
| emulators | misfit on per-type and fraction channels, PCA on NPP | [3](03_emulators.md) |
| history matching | multivariate, estimated channel covariance, cut-off 3 | [4.1](04_history_matching.md#41-what-history-matching-settings-were-learnt-from-the-trial) |

## Key lessons

!!! note "1. The model cannot fit all the data at once"
    With Felicien's sds alone, no run is within 3 sd on every channel. A model discrepancy is
    needed, and it is large on pioneer stems and sb agc.
    [More](02_observation_error.md#22-with-feliciens-sds-alone-nothing-fits)

!!! note "2. Succession and stem-growth NPP pull against each other"
    Runs with the right mix of plant types fit stem-growth NPP worse.
    [More](04_history_matching.md#42-coexistence-as-a-pre-screen)

!!! note "3. Competitive exclusion makes the per-type channels hard to emulate"
    Most runs lose one or more plant types. Of everything tried, only the misfit emulator helped;
    stems and sb agc stay at R² 0.3–0.6. [More](03_emulators.md)

!!! note "4. A good R² for a value does not mean a good R² for its misfit"
    Fractions averaged over ages emulate well (R² about 0.83); the same fractions as channels do not
    (0.3–0.56). [More](03_emulators.md#ideas-around-coexistence)

!!! note "5. Do not fit error sizes to the luckiest run"
    Estimating the error from the best of 932 runs shrank it below Felicien's sds and ruled out the
    whole prior. [More](02_observation_error.md#22-with-feliciens-sds-alone-nothing-fits)

!!! note "6. The error formula matters little for history matching"
    Replacing Felicien's sds by MOSS-Wave's heteroscedastic formula moved history-matching results by
    about 1%. [More](02_observation_error.md#21-should-the-sd-column-replace-the-heteroscedastic-formula)

## Next steps

- [x] Wave 1: 75.6% of the prior kept; limited by the emulators.
- [ ] Decide how to refocus wave 2 given the weak wave-1 cut.
- [ ] Make the implausibility threshold exact (chi-square), then redo the discrepancy choice ([plan](06_possible_next_steps.md#61-an-exact-threshold-for-the-implausibility-chi-square-instead-of-log-normal)).
- [ ] Run ELM-FATES for the 200 parameter sets wave 1 proposes, then retrain the emulators (wave 2).
- [ ] Re-estimate the discrepancy from the new best runs after each wave.
- [ ] Look for parameters that barely matter and fix them.
- [ ] Ask Felicien about basal area instead of stem counts (total stems emulates badly).

## Pages

| page | contents |
|---|---|
| [Glossary](glossary.md) | every term and formula, defined once |
| [1. Data and channels](01_data_and_channels.md) | Felicien's data, the conversion, which channels and why |
| [2. Observation error](02_observation_error.md) | sd column, why a discrepancy is needed, how it is chosen |
| [3. Emulators](03_emulators.md) | why they are poor and everything tried |
| [4. History matching](04_history_matching.md) | the real-data attempts, coexistence, wave 1 |
| [5. MOSS-Wave changes](05_moss_wave_changes.md) | features built, merged or kept on branches |
| [6. Possible next steps](06_possible_next_steps.md) | plans not yet carried out, e.g. an exact implausibility threshold |
