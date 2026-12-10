# 2. Observation error and model discrepancy

!!! abstract "In short"
    - Felicien's per-observation sds are used directly (the **sd column**). MOSS-Wave's older
      heteroscedastic formula gave almost the same history-matching result, so it is not needed.
    - With Felicien's sds alone, **no model run fits all channels at once**. A
      [model discrepancy](glossary.md#errors) is needed.
    - The discrepancy is set per channel from the **10 runs that fit all channels best**: for each,
      the discrepancy that makes it fit, then the median.

## 2.1 Should the sd column replace the heteroscedastic formula?

**Issue.** MOSS-Wave used to describe errors only with the
[heteroscedastic formula](glossary.md#errors): an error that grows with the observed value. Felicien
gives an sd for every observation instead. The formula can only roughly follow his sds.

**What we did.**

1. Fitted the formula to his sds, channel by channel (`analyses/heteroscedastic_sd/`). The formula's
   sd differs from his by a typical factor of 1.2–2.2 per observation, up to 4 in the worst case.
2. Built the **sd column** into MOSS-Wave, so each observation can carry its own sd (see
   [05_moss_wave_changes.md](05_moss_wave_changes.md)).
3. Ran a trial with a known answer (`tests/test_heteroscedasticity/`): took LHS run 909 as the
   "truth", added noise with Felicien's sds to make synthetic observations (3 noise draws), and
   calibrated with each error model. Because the truth is known, we can check whether it is recovered.

**Results.** "Inside" counts how often the true value of a parameter lies inside the calibrated 90%
interval (15 parameters × 3 draws = 45). "Shift" is how far the result moves compared with using
Felicien's exact sds, as a fraction of the prior range.

| error model | MCMC: inside | MCMC: median shift | history matching: median shift |
|---|---|---|---|
| sd column (Felicien's sds, the reference) | 33 / 45 | — | — |
| heteroscedastic formula, fitted | 33 / 45 | 6% | 1% |
| heteroscedastic formula, $h$ capped at 0.7 | 32 / 45 | 8% | 1% |
| formula + estimated discrepancy | 36 / 45 | 9% (wider intervals) | 1% |

**Conclusion.** For history matching the error model barely matters (about 1% shift). For MCMC some
parameters shift by up to 40%. The sd column is the faithful choice and is now used everywhere.

## 2.2 With Felicien's sds alone, nothing fits

**Issue.** The first history match on the real data ruled out the *entire* prior: 0 of 1,000,000
candidate parameter sets survived.

**Cause 1: a size factor fitted to the luckiest run.** That run estimated a
[size factor](glossary.md#errors) $k$ for each channel from the channel's best run:

$$k^2 = \frac{S_{\min}}{n}$$

where $S_{\min}$ is the smallest misfit of the channel over the 932 runs (with $k = 1$) and $n = 5$ is
its number of observations. The best of 932 runs on only 5 points fits unusually well by chance, so
$k$ came out *below* 1 on 7 of 9 channels (down to 0.24): the errors were shrunk below Felicien's.
Lesson: **treat Felicien's sds as a minimum, never shrink them.**

**Cause 2: the channels disagree.** Even with $k = 1$, checking the runs directly (no emulator):

| channel | runs within 3 sd on this channel alone (of 932) |
|---|---|
| `pft_agc_npld` | 658 |
| `pft_stems_ge10_npld` | 598 |
| `npp_fine_root_npp` | 523 |
| `npp_stem_growth_npp` | 313 |
| `npp_canopy_npp` | 85 |
| `pft_agc_pio` | 81 |
| `pft_stems_ge10_sb` | 26 |
| `pft_agc_sb` | 9 |
| `pft_stems_ge10_pio` | 7 |
| **all channels at once** | **0** |

Each channel's best run is a different run. The run that comes closest on all channels together is
still 2.7–5.4 sd away on every one. So either the model cannot reproduce all the data with any
parameter set we have, or Felicien's sds leave out model error. Either way, a
[model discrepancy](glossary.md#errors) $\delta$ is needed.

## 2.3 Choosing the discrepancy

The idea: find runs that fit everything reasonably well, and set each channel's discrepancy so those
runs fit. For one reference run, the discrepancy $\delta$ of a channel is the value that makes its
misfit equal to the expected value $n$:

$$\sum_{i=1}^{n} \frac{(y_i - \hat y_i)^2}{s_i^2 + \delta^2} = n$$

(symbols as in the [misfit](glossary.md#fit-and-history-matching)). If the run already fits
($S \le n$ with $\delta = 0$), $\delta = 0$.

**Which reference runs.** Each option below was checked on the 932 runs without an emulator
("survive" = implausibility below 3 on every channel).

| discrepancy taken from | runs surviving | remark |
|---|---|---|
| each channel's own best run | 0 | best runs differ between channels; most channels get $\delta = 0$ |
| the best joint run | 89 (10%) | depends on one run's luck |
| median over the 5 best joint runs | 57 (6%) | |
| **median over the 10 best joint runs** | **151 (16%)** | chosen |
| largest over the 10 best joint runs | 517 (55%) | too generous |

The [best joint runs](glossary.md#fit-and-history-matching) are ranked by the sum of $I^2$ over
channels. (Ranking by the *worst* channel was tried first, but it is dominated by pioneer stems,
where half the runs have the same misfit, so the ranking is decided by noise.)

**Why the median of 10.** With one reference run, the discrepancy of a channel can jump by a factor
of 5 depending on which run happens to be best (e.g. npld agc 0.3 vs 1.5 times its sd). The median
over 10 is steadier.

**The discrepancies are large.** Divided by the channel's median observation sd: 1–4 for most
channels, but about 10 for pioneer stems and 7 for sb agc. The model is far from these data on
those channels.

!!! warning "Caveats"
    - The discrepancy is fitted to the same data it is then judged against, which is optimistic.
    - It should be **re-estimated every wave** from the new best runs: as better runs are found, it
      shrinks and the cut tightens. MOSS-Wave does not do this automatically with an sd column, so for
      now it is recomputed by hand between waves.
    - Estimating the discrepancy properly, together with the parameters in MCMC, needs a MOSS-Wave
      feature that is designed but not built (the *constant discrepancy*, see
      [05_moss_wave_changes.md](05_moss_wave_changes.md)).

**Scripts:** `tests/test_fraction_channels/make_fraction_channels.py` (computes and writes the
discrepancies), `tests/test_coexistence_gp/nroy_agreement.py`.
