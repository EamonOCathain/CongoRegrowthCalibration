# 3. Emulators

!!! abstract "In short"
    - The per-type stems channels and sb agc emulate poorly (leave-one-out R² about 0.3–0.6).
    - The only change that clearly helped was to emulate each channel's **misfit** instead of its
      values (the misfit emulator). With the PCA emulator on NPP, this is the set-up now used.
    - Nothing else tried (another kernel, log transform, totals, fractions, screening the runs)
      lifted the poor channels further.

## 3.1 The problem

An [emulator](glossary.md#emulators) must predict, for any parameter set, how well the model fits.
It learns this from the 932 LHS runs. Its quality is measured by the
[leave-one-out R²](glossary.md#emulators).

Two things make the per-type channels hard:

1. **Competitive exclusion.** In 40–99% of runs (depending on the channel) a plant type is near 0.
   The values are mostly near zero with a long tail of large ones: a surface with flat plains and
   sharp cliffs, which a GP smooths badly.
2. **Misfits fold the surface.** The misfit adds up squared differences from the observations. Each
   difference is 0 where the model crosses the observed value and grows on both sides, so the misfit
   is more jagged than the values themselves.

## 3.2 Everything we tried

R² is the leave-one-out R² of each channel's misfit; higher is better, 0.9 passes MOSS-Wave's check.

### On the synthetic trial

Median over 3 noise draws, truth = run 909 (`tests/test_heteroscedasticity/`).

| channel | PCA (default) | misfit | share-of-total | matern32 kernel |
|---|---|---|---|---|
| agc npld | 0.74 | **0.85** | 0.72 | no change |
| agc pio | 0.47 | **0.80** | 0.56 | no change |
| agc sb | 0.48 | **0.58** | 0.50 | no change |
| stems npld | 0.52 | **0.68** | 0.43 | no change |
| stems pio | 0.38 | **0.63** | −0.46 | no change |
| stems sb | 0.12 | **0.32** | 0.30 | no change |
| NPP (3) | 0.86–0.87 | 0.72–0.87 | 0.86–0.87 | no change |

| what was tried | idea | result |
|---|---|---|
| **misfit emulator** | predict the misfit directly, not the values | **best on every per-type channel**, by 0.1–0.33 |
| log transform | emulate $\log(y + c)$ to tame the long tails | no gain in R² (it did recover more true parameters in MCMC, mostly through wider intervals) |
| matern32 kernel | allow rougher surfaces | identical to two decimals |
| totals across types | emulate total agc and total stems | total agc good (0.83), total stems bad (−0.34 PCA, 0.26 misfit) |
| [share-of-total emulator](glossary.md#three-different-fractions-easy-to-confuse) | emulate total × fraction, rebuild the per-type amounts | slightly better than PCA on agc, much worse on pioneer stems (the bad stem total spreads its error); MCMC became overconfident (21/45 inside vs 33) |

### On the real observations

932 runs, Felicien's sds + the discrepancy from [section 2.3](02_observation_error.md#23-choosing-the-discrepancy).

| channel | misfit | PCA |
|---|---|---|
| agc npld | **0.64** | 0.40 |
| agc pio | 0.67 | **0.73** |
| agc sb | 0.55 | 0.54 |
| stems npld | **0.59** | 0.52 |
| stems pio | **0.47** | −1.12 |
| stems sb | **0.49** | −0.12 |
| NPP canopy | 0.81 | 0.82 |
| NPP fine root | 0.82 | 0.84 |
| NPP stem growth | 0.79 | **0.90** |

### Ideas around coexistence

**Screen first, then retrain.** Train a GP on a coexistence measure, rule out the runs without
coexistence, and train the channel emulators only on the rest (358 of 932 runs).
*Result:* no gain. On the same 358 runs, R² was the same whether the GP was trained on them or on all
runs (stems sb 0.23 both ways). The misfits of the remaining runs spread as widely as before.

**Composition summaries.** One number per run (see the
[glossary](glossary.md#three-different-fractions-easy-to-confuse)):

| summary | R² |
|---|---|
| pioneer fraction of agc, mean over 5–20 yr (logit scale) | 0.82 |
| sb fraction of agc, mean over 60–300 yr (logit scale) | 0.84 |
| distance of the stems mix from the observed mix | 0.83 |
| strict "every type present at every age" scores | 0.54–0.65 |

These emulate well, but they are *values*, not misfits (except the stems distance).

**Fraction channels.** Replace the per-type agc channels by total agc plus the pioneer and sb
fractions at every age, as observation channels:

| channel | misfit | PCA |
|---|---|---|
| total agc | 0.68 | **0.83** |
| agc fraction pio | **0.56** | 0.41 |
| agc fraction sb | **0.54** | 0.39 |
| stems fraction pio | **0.29** | −1.52 |
| stems fraction sb | **0.44** | 0.07 |

*Result:* no better than the per-type channels. The summaries above emulated well because they were
averaged over several ages and put on a logit scale; at single ages, on the plain 0–1 scale, with the
sharp drop of pioneers between 20 and 60 years, fractions are as hard as amounts.

## 3.3 Where this leaves the emulators

- **Use:** the misfit emulator on the per-type and fraction channels, the PCA emulator on NPP (the
  [per-channel target](glossary.md#emulators), now in MOSS-Wave's `main`).
- **Exhausted:** emulator settings and channel forms.
- **Still open:** emulators usually improve when later waves put new runs inside the surviving
  region (denser sampling where it matters), and fixing parameters that barely matter makes the same
  number of runs cover the space more densely.

!!! tip "Lesson"
    A good R² for a *value* does not promise a good R² for its *misfit*. Check the misfit (what
    history matching uses) before building a calibration on a quantity.

**Scripts and results:** `tests/test_heteroscedasticity/` (trial, `analyse_trial.py`, `add_sprints.py`),
`tests/test_coexistence_gp/` (summaries, screening), `tests/test_fraction_channels/` (fraction
channels).
