# Glossary

Terms used in these notes, each defined once. The other pages link here.

## The calibration set-up

**Parameter set.** One value for each of the 15 model parameters being calibrated (e.g.
`growth_limit_pio`, `vcmax25_scale`). One model run uses one parameter set.

**Prior.** The range each parameter may take before calibration (a uniform or log-uniform
distribution between a lower and an upper bound, in `inputs/priors.csv`). Positions in the prior
are often given as **prior percentiles**: 0 is the lower bound, 1 the upper bound.

**LHS runs.** The 932 model runs Felicien made, with parameter sets spread over the prior by a Latin
hypercube (an even spread in every parameter). Run 0 uses the default parameters. These are all the
model runs we have.

**Channel.** One observed quantity, as a time series over stand age, e.g. `pft_agc_pio` (pioneer
above-ground carbon) or `npp_canopy_npp`. Each channel has 5 observations, at stand ages 5, 12, 20,
60 and 300 years (old growth).

**Plant types (PFTs).** The three plant functional types in the model: **pio** (pioneers), **npld**
(non-pioneer light demanders), **sb** (slow broadleaf, shade tolerant). **Per-type channels** are the
channels split by plant type (`pft_agc_<type>`, `pft_stems_ge10_<type>`).

**Competitive exclusion.** In many runs one or two plant types outcompete the others, which then
have values near 0. This is the main reason the emulators struggle (see
[03_emulators.md](03_emulators.md)).

## Errors

**Observation sd.** Felicien's measurement error for each observation, a standard deviation, stored
in the `sd` column of `inputs/observations.csv` (the **sd column**). It differs between ages.

**Model discrepancy** $\delta$. Extra error allowed because the model is imperfect: even the best
parameter set cannot reproduce the data exactly. In these notes it is one value per channel, the same
at every age, added to the observation sd in quadrature (see the misfit formula below).

**Size factor** $k$. A number that multiplies every observation sd of a channel (`sigma_obs_<channel>_scaler`
in the priors). $k = 1$ uses Felicien's sds as they are.

**Heteroscedastic formula.** MOSS-Wave's older way to let the error grow with the observed value,
used when there is no sd column:

$$\sigma_i = \sigma_{\mathrm{ref}} w_i, \qquad w_i = (1-h) + h \frac{|y_i|}{m}$$

where

- $\sigma_i$ is the error sd of observation $i$;
- $\sigma_{\mathrm{ref}}$ is the error sd at the channel's typical magnitude;
- $w_i$ is the observation's weight;
- $h$ (between 0 and 1) says how strongly the error grows with the value: 0 = constant error;
- $y_i$ is the observation;
- $m$ is the mean of $|y|$ over the channel.

## Fit and history matching

**Misfit** $S$. How far one run is from one channel's observations:

$$S = \sum_{i=1}^{n} \frac{(y_i - \hat y_i)^2}{s_i^2 + \delta^2}$$

where

- $n$ is the number of observations in the channel (5 here);
- $y_i$ is observation $i$;
- $\hat y_i$ is the run's value at the same age;
- $s_i$ is the observation's sd (times $k$ if a size factor is used);
- $\delta$ is the channel's model discrepancy.

If the model were right and only the stated errors remained, $S$ would be about $n$ on average.

**Implausibility** $I$. How many standard deviations a run's misfit is above what is expected:

$$I = \frac{\max\bigl(0, \log(S/n)\bigr)}{\sqrt{2/n}}$$

where $\log(S/n)$ is 0 when the misfit is as expected, and $\sqrt{2/n}$ is how much $\log S$ varies by
chance with $n$ observations (0.63 for $n = 5$). A misfit smaller than expected is never implausible.
A run is ruled out when $I$ is above the **cut-off**, 3.

**History matching.** Ruling out the parts of the prior where the model cannot fit the data. The
emulator predicts $I$ for a million parameter sets; those above the cut-off are ruled out.

**NROY** ("not ruled out yet", the **surviving region**). The parameter sets history matching keeps.
The next **wave** places new model runs inside it, retrains the emulators on them and history-matches
again, so the region shrinks wave by wave.

**Multivariate implausibility.** History matching's way of combining channels: one implausibility
over all channels together, which accounts for channels whose errors move together (**estimated
channel covariance**). With **independent covariance** the channels are treated as unrelated.

**Best joint run.** The run that fits all channels best at once. Ranked here by the sum over channels
of $I^2$, computed with Felicien's sds only.

## Emulators

**Emulator (GP).** A fast statistical stand-in for the model: a Gaussian process trained on the LHS
runs that predicts, for any parameter set, what the model would give, with an uncertainty. History
matching and MCMC use the emulator because the model is too slow to run a million times.

**Misfit emulator** (`target = "misfit"`). One GP per channel that predicts $\log S$ directly.

**PCA emulator** (`target = "pca_compressed_output"`). Predicts the run's *values* at every age
(compressed into a few principal components, one GP each) and computes the misfit from them.

**Per-channel target.** Choosing the misfit or the PCA emulator separately for each channel
(`[gaussian_process.target_channels]`, see [05_moss_wave_changes.md](05_moss_wave_changes.md)).

**R² (leave-one-out).** How well an emulator predicts runs it was not trained on: each run is left
out in turn and predicted from the others. 1 is perfect, 0 is no better than always predicting the
average, below 0 is worse than that. MOSS-Wave's quality check asks for 0.9.

**Coverage.** The share of left-out runs that fall inside the emulator's 95% interval. Close to 0.95
means its uncertainty is honest.

**Kernel** (`matern52`, `matern32`). The GP's assumption about how smoothly the output changes with
the parameters; matern32 allows rougher changes.

## Three different "fractions" (easy to confuse)

All three use the **fraction** of a plant type in a total:

$$f_c = \frac{y_c}{y_{\mathrm{npld}} + y_{\mathrm{pio}} + y_{\mathrm{sb}}}$$

where $f_c$ is the fraction of plant type $c$ and $y_c$ its amount (carbon or stems) at one age.

1. **Share-of-total emulator.** An *emulator setting*: inside the PCA emulator, the total and the
   fractions are emulated and then multiplied back into per-type amounts. The channels stay the
   per-type channels.
2. **Composition summaries.** *One number per run*, e.g. the pioneer fraction of agc averaged over
   5–20 years. Used only in a quick test of whether a GP can predict coexistence.
3. **Fraction channels.** *New observation channels*: the pioneer and sb fraction of agc (and of
   stems) at every age, e.g. `agc_frac_pio`. Emulated and history-matched like any channel.
