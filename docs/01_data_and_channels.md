# 1. Data and channels

!!! abstract "In short"
    - Felicien's 932 model runs and the Yoko observations, converted so that stand age is time.
    - 9 channels are calibrated: carbon and stems per plant type, and three NPP components.
    - The data show a clear succession (pioneers early, slow broadleaf late) that most model runs
      do not reproduce.

## Where the data come from

Felicien ran ELM-FATES for 932 parameter sets (the [LHS runs](glossary.md#the-calibration-set-up))
at the Yoko chronosequence: forest stands of different ages since clearing. His export is in
`from_felicien/wave_1_lhs_from_felicien/`.

## Conversion: space for time

MOSS-Wave expects a time series per location. Yoko has one stand per age, so the stands are turned
into one location, `yoko`, where **stand age becomes time** (space-for-time substitution):

- stand age $A$ years becomes 1 January of year $1700 + A$, stored as days since 1700-01-01;
- the old-growth stand becomes year 2000, i.e. treated as 300 years old.

So the five observation times (1826, 4382, 7304, 21914 and 109572 days) are stand ages 5, 12, 20,
60 and 300 years.

Channels lose their age tag: `pft_agc_age5_pio`, `pft_agc_age12_pio`, … become one channel
`pft_agc_pio` with 5 times.

**Script:** `scripts/preprocessing/felicien_wave1_to_space_for_time.py`. It rewrites `inputs/`
(observations, locations, priors, initial runs) and `outputs/wave_001/csvs/raw_model_predictions/`
every time it runs.

## Which channels are calibrated

| channel | what it is | units |
|---|---|---|
| `pft_agc_npld`, `pft_agc_pio`, `pft_agc_sb` | above-ground carbon per plant type | Mg C ha⁻¹ |
| `pft_stems_ge10_npld`, `_pio`, `_sb` | stems ≥ 10 cm diameter per plant type | stems ha⁻¹ |
| `npp_canopy_npp`, `npp_fine_root_npp`, `npp_stem_growth_npp` | net primary production by component | Mg C ha⁻¹ yr⁻¹ |

**Rule for dropping channels:** drop an aggregate only if the same quantity is also given split by
plant type. So total `agc` is dropped (the per-type agc channels contain it: in the data and in the
model, total agc equals the sum of the three per-type values exactly). The NPP channels exist only as
totals, so they are kept.

**Why drop it at all:** using total agc *and* its three parts counts the same observations twice,
which makes the calibration overconfident.

## Errors in the inputs

- **Observation sd:** each observation row carries Felicien's age-specific measurement sd in the
  [sd column](glossary.md#errors).
- **Priors:** 15 calibrated model parameters, plus one `sigma_disc_<channel>` row per channel for the
  [model discrepancy](glossary.md#errors) (0 in Felicien's export; see
  [02_observation_error.md](02_observation_error.md) for what we use instead).

## What the observations show: succession

Fraction of above-ground carbon in each plant type (observed):

| stand age | npld | pio | sb |
|---|---|---|---|
| 5 yr | 0.02 | 0.84 | 0.14 |
| 12 yr | 0.05 | 0.84 | 0.11 |
| 20 yr | 0.07 | 0.67 | 0.26 |
| 60 yr | 0.21 | 0.05 | 0.73 |
| 300 yr | 0.15 | 0.00 | 0.85 |

Pioneers dominate the young stands, slow broadleaf takes over from about 60 years, and npld stays a
small part throughout. Stems ≥ 10 cm follow the same pattern.

## What the model runs show

Most LHS runs do not reproduce this succession:

- by 20 years, half the runs (468 of 932) have pioneers below 1% of agc, although the data show 67%;
- about two thirds of the runs have pioneers below 10% of agc through the first 20 years;
- at 5 years many runs have almost no carbon at all (39% have less than 0.1 Mg C ha⁻¹ of pioneers);
- almost no run has any stems ≥ 10 cm at 5 years (trees have not grown that big yet);
- in most runs the late forest has *too much* sb: 62% of runs exceed the observed late sb fraction.

This is [competitive exclusion](glossary.md#the-calibration-set-up), and it drives most of what
follows.
