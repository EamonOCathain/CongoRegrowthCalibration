# 4. History matching on the real data

!!! abstract "In short"
    - Without a discrepancy no parameter set survives (see
      [section 2.2](02_observation_error.md#22-with-feliciens-sds-alone-nothing-fits)).
    - The model cannot get the **succession** and **stem-growth NPP** right at the same time: runs
      with the right mix of plant types fit stem-growth NPP worse.
    - Screening out runs without coexistence before history matching would remove most runs that fit
      the original data, so coexistence is added as **observation channels** instead, with its own
      error.
    - Wave 1 uses the 9 channels + 2 agc fraction channels, discrepancy 0.2 on the fractions.

## 4.1 What history matching settings were learnt from the trial

On the synthetic trial (truth known), history matching kept the truth inside the surviving region
for almost every parameter:

| set-up | truth inside (of 45) | prior kept |
|---|---|---|
| misfit emulator, estimated channel covariance | 45 | 18–38% |
| log-transform PCA, estimated covariance | 45 | about 18% |
| misfit emulator, independent covariance | 42 | 6–16% |

**Chosen:** [multivariate implausibility](glossary.md#fit-and-history-matching) with *estimated*
channel covariance and the emulator's uncertainty included. It is the safe choice with emulators this
weak; independent covariance cuts harder but sometimes cuts the truth.

## 4.2 Coexistence as a pre-screen?

**Idea.** Rule out the parameter sets where the plant types do not coexist as observed, then
history-match on the original channels inside what is left.

**Test.** Using the runs' own outputs (no emulator):

- **group A**, right succession: runs in the best 40% on both the early pioneer fraction and the stems
  mix (190 runs);
- **group B**, fit the original channels: implausibility below 3 on all 9 channels, with the
  discrepancy from [section 2.3](02_observation_error.md#23-choosing-the-discrepancy) (151 runs).

| | runs |
|---|---|
| group A | 190 |
| group B | 151 |
| in both | 49 |

The pre-screen would remove **102 of the 151 runs that fit the data** (68%).

**Why, channel by channel** (share of runs with $I < 3$):

| channel | in group A | outside A |
|---|---|---|
| sb agc | 88% | 54% |
| sb stems | 96% | 76% |
| npld stems | 86% | 69% |
| pioneer agc | 88% | 97% |
| **stem-growth NPP** | **44%** | **75%** |

The right succession helps the sb and npld channels but hurts stem-growth NPP. Pioneer agc does not
gain because the screen checks the pioneer *fraction*, while the channel is the pioneer *amount*.

**Conclusion.** A hard pre-screen silently decides that succession matters more than stem-growth NPP.
Better to put succession in as observation channels with an error, so history matching weighs the
two against each other.

## 4.3 Adding fraction channels

**Set-up.** The 9 channels plus two [fraction channels](glossary.md#three-different-fractions-easy-to-confuse),
`agc_frac_pio` and `agc_frac_sb` (fraction of agc at each of the 5 ages). Stems fractions were left
out: they emulate too badly (section [3.2](03_emulators.md#32-everything-we-tried)).

**Observation sd of a fraction.** Simulated from Felicien's per-type sds: 10,000 draws of each type's
amount (normal, cut at 0, types independent), the fraction computed for each draw, the sd of the
results. About 0.004–0.18 on the 0–1 scale.

**Caveats.**

- The fractions are computed from the same observations as the per-type agc channels, so that
  information counts twice. The estimated channel covariance partly offsets this.
- A channel with a single observation constrains very weakly in MOSS-Wave (a run can be about 8 sd off
  before it is ruled out), which is why fractions at every age are used rather than one summary
  number.

**The discrepancy on the fractions decides everything.** Taken from the 10 best runs like the other
channels, it would be 0.38 on the pioneer fraction: almost no constraint. Those runs fit the amounts
and NPP but have the wrong succession. So the fraction discrepancy is chosen by judgement. Survival on
the 932 runs (no emulator):

| fraction discrepancy | runs surviving (of 932) | of the 10 best joint runs |
|---|---|---|
| fractions left out | 151 | 9 |
| 0.1 | 11 | 1 |
| 0.15 | 53 | 3 |
| **0.2 (chosen)** | **102** | **4** |
| 0.3 | 151 | 9 |

0.2 removes the runs with clearly wrong succession and keeps enough runs to define where wave 2
should sample. It can be tightened in later waves.

## 4.4 Wave 1

**Configuration** (`tests/test_hm_real_obs/sprints/hm_real_frac_wave1/`, made by
`tests/test_hm_real_obs/make_wave1_fractions.py`):

| setting | value |
|---|---|
| channels | 6 per-type + 3 NPP + `agc_frac_pio`, `agc_frac_sb` |
| errors | sd column (Felicien's sds) + fixed discrepancy: median of the 10 best runs; 0.2 on the fractions |
| emulators | misfit on per-type and fraction channels, PCA on NPP |
| history matching | multivariate, estimated channel covariance, cut-off 3, emulator uncertainty included |
| runs | the 932 LHS runs; proposes 200 parameter sets for wave 2 |

**Result.** History matching kept **75.6% of the prior** (75,639 of 100,000 candidates). No
parameter is narrowed on its own: every parameter's 90% range still spans 0.88–0.91 of its prior.
MOSS-Wave proposed 200 parameter sets for wave 2
(`wave_002/csvs/sample_parameters/parameters_to_run.csv`).

| channel | emulator | R² |
|---|---|---|
| agc fraction pio | misfit | 0.52 |
| agc fraction sb | misfit | 0.54 |
| agc npld / pio / sb | misfit | 0.64 / 0.67 / 0.55 |
| stems npld / pio / sb | misfit | 0.59 / 0.47 / 0.49 |
| NPP canopy / fine root / stem growth | PCA | 0.82 / 0.84 / 0.90 |

**Why so much survives.** Without emulators, the same settings keep only 11% of the 932 runs. The
gap comes from the emulators, checked by applying the same rule to the runs' leave-one-out emulator
predictions:

| implausibility computed from | runs surviving |
|---|---|
| the runs' own misfits (no emulator) | 11–13% |
| emulator mean, its uncertainty ignored | 21–26% |
| emulator mean + its uncertainty (what history matching does) | 53–58% |

1. **The emulator's uncertainty is as large as the signal.** For most channels its sd is 0.5–2 times
   the spread $\sqrt{2/n}$ of the misfit itself, so the implausibility is divided by a much larger
   number and few runs cross the cut-off.
2. **The emulator smooths away the sharp edges.** Even its best guess, uncertainty ignored, keeps
   twice as many runs as the truth, because the cliffs from competitive exclusion are rounded off.

With emulators at R² about 0.5, this first wave cannot rule out much. That is honest behaviour (it
does not cut good runs), but the 200 wave-2 runs would be spread over three quarters of the prior,
so the emulators would improve only slowly.
