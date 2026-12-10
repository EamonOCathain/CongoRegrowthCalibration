# 6. Possible next steps

## 6.1 An exact threshold for the implausibility (chi-square instead of log-normal)

!!! abstract "In short"
    - MOSS-Wave decides whether a misfit is "too large" by assuming that the log of the misfit is
      normally distributed. With few observations per channel that assumption is poor, and the cut
      lets through misfits that are far too large: 1.7 times too large with 5 observations, 7 times
      with 1.
    - The fix is to use the exact distribution of the misfit (chi-square) for the threshold, while
      keeping the emulator's uncertainty as it is.
    - For Regrowth this tightens every channel, and makes one-number channels such as the
      [composition summaries](glossary.md#three-different-fractions-easy-to-confuse) usable.

### What the implausibility does now

For each channel, MOSS-Wave compares the emulator's prediction of the
[misfit](glossary.md#fit-and-history-matching) with the misfit expected if the model were right:

$$I = \frac{\max\bigl(0, \mu - \log n\bigr)}{\sqrt{\sigma_{\mathrm{em}}^2 + 2/n}}$$

where

- $\mu$ is the emulator's prediction of $\log S$, the log misfit, at a parameter set;
- $n$ is the channel's number of observations, so $\log n$ is the log of the expected misfit;
- $\sigma_{\mathrm{em}}^2$ is the emulator's uncertainty about $\log S$ (the **emulator error**);
- $2/n$ is how much $\log S$ varies by chance under the **observation and discrepancy errors**
  (their sizes are already inside $S$, which divides each difference by
  $\sqrt{s_i^2 + \delta^2}$; only their randomness is left).

A parameter set is ruled out when $I > 3$.

All three error sources are there. The problem is the *shape*: "variance $2/n$, cut at 3 standard
deviations" treats $\log S$ as normally distributed. It is not.

### Why this is wrong for few observations

If the model is right, each term of the misfit is a squared standard normal number, so the misfit
$S$ follows a **chi-square distribution** with $n$ degrees of freedom, written $\chi^2_n$. Its log is
strongly skewed when $n$ is small: a long tail to the left (misfits much smaller than expected) and a
short one to the right. A normal approximation with the same spread puts the right-hand cut much too
far out.

Largest misfit $S$ that still passes, for the same probability of wrongly ruling out a correct
parameter set (0.135%, the one-sided "3 sd"):

| observations $n$ | MOSS-Wave now | exact ($\chi^2_n$) | too loose by |
|---|---|---|---|
| 1 | 69.6 | 10.3 | 6.8× |
| 2 | 40.2 | 13.2 | 3.0× |
| 3 | 34.7 | 15.6 | 2.2× |
| **5 (every Regrowth channel)** | **33.3** | **19.8** | **1.7×** |
| 10 | 38.3 | 28.8 | 1.3× |
| 30 | 65.1 | 58.6 | 1.1× |
| 100 | 152.8 | 147.8 | 1.03× |

With one observation the misfit is $S = z^2$, where $z$ is the distance from the observation in sd.
MOSS-Wave now lets $z$ reach 8.3; the exact cut is 3.2.

### Why it matters for Regrowth

1. **Every channel is judged too loosely.** On the 932 runs' own misfits (no emulator), with the
   wave-1 channels and discrepancies, the current rule keeps 102 runs; the exact rule keeps **23**.
2. **The discrepancies were tuned under the loose rule.** The median-of-10 method and the 0.2 on the
   fraction channels were chosen by counting surviving runs with the current rule. Under the exact
   rule only 1 of the 10 best runs survives (4 now), so both choices need to be made again.
3. **One-number channels become possible.** The early pioneer fraction (R² 0.82) and late sb
   fraction (0.84) emulate much better than the fraction channels (0.52–0.56), but with one
   observation each they constrain almost nothing under the current rule (8.3 sd). With the exact
   rule they would constrain properly.

### The plan

**1. Use the exact distribution of the misfit under a correct model.**

- Gaussian likelihood (sum of squared residuals): $S \sim \frac{n}{n_{\mathrm{eff}}}\chi^2_{n_{\mathrm{eff}}}$.
- Laplace likelihood (sum of absolute residuals, in units of the Laplace scale):
  $S \sim \frac{n}{n_{\mathrm{eff}}}\,\mathrm{Gamma}(n_{\mathrm{eff}}, 1)$.

Here $n_{\mathrm{eff}}$ is the effective number of observations (smaller than $n$ when residuals are
autocorrelated). Non-integer values are fine. The mean is still $n$ and the variance on the log scale
is still about $2/n_{\mathrm{eff}}$, so for many observations nothing changes.

**2. Combine it with the emulator's uncertainty.** The current formula is the z-score of a
difference, $D = \log S - \log X$, where

- $\log S \sim \mathcal N(\mu, \sigma_{\mathrm{em}}^2)$ is the emulator's prediction of this parameter
  set's log misfit;
- $X$ is a misfit drawn from the correct-model distribution of step 1.

Keep that structure, and only replace the normal approximation of $\log X$ by its exact distribution.
The parameter set is implausible when it is very unlikely that its misfit is no worse than a chance
draw:

$$p = P(S \le X) = \int \Phi\!\left(\frac{\log x - \mu}{\sigma_{\mathrm{em}}}\right) f_X(x)\, dx,
\qquad I = \Phi^{-1}(1 - p)$$

where

- $p$ is the probability that a correct model would give a misfit at least as large as this one;
- $\Phi$ is the standard normal cumulative distribution, and $\Phi^{-1}$ its inverse;
- $f_X$ is the density of the correct-model misfit from step 1.

$I$ stays on the familiar scale, so the cut-off of 3 keeps its meaning. Checks built into the design:

- with no emulator uncertainty, $\sigma_{\mathrm{em}} \to 0$, it becomes the exact chi-square test;
- with many observations it becomes the current formula;
- a misfit smaller than expected is still never implausible.

The integral is one-dimensional. It can be done with a fixed set of about 64 quantiles of $X$,
vectorised over the million candidate parameter sets, so it stays fast.

**3. Multivariate implausibility.** Convert each channel's $p$ into its normal score
$z_c = \Phi^{-1}(1 - p_c)$, then combine the channels as now, using the estimated channel
correlation and the chi-square cut over channels. *Open question:* the channel correlation is now
estimated on the log-misfit scale; it should be estimated on the $z$ scale instead.

**4. Configuration** (advanced `[history_matching]`):

```toml
statistic_distribution = "exact"   # exact | lognormal (the current behaviour)
```

- It works with every existing option: Gaussian and Laplace likelihoods, the sd column, the
  heteroscedastic formula, given or computed $n_{\mathrm{eff}}$, estimated errors, and the `max`,
  `second_max` and `multivariate` rules.
- `log_statistic_spread = "residuals"` (an empirical spread) only makes sense with `lognormal`, so
  combining it with `exact` is refused, with a message.
- The choice is recorded in `history_matching.json`.
- Whether `exact` becomes the default needs deciding: it is the correct choice, but it changes results
  of existing projects.

**5. Tests.**

- **Unit tests:**
  - with $\sigma_{\mathrm{em}} = 0$, the cut equals the $\chi^2_n$ quantile;
  - for large $n$, the result matches the current formula;
  - the integral agrees with Monte Carlo, for both Gaussian and Laplace;
  - non-integer $n_{\mathrm{eff}}$ works.
- **Calibration test:** simulate data from a known truth many times, and check two things:
    - the truth is ruled out about 0.135% of the time per channel (the current rule rules it out
      less often than that for small $n$, because it is too loose);
    - the surviving region is smaller than under the current rule.
- **End-to-end:** history-matching campaigns with each rule.
- **Docs:** `maths.md` (chunk 10) and `configs.md`.

**6. Then, for Regrowth.**

1. Recount surviving runs under the exact rule, and redo the discrepancy choice: the median-of-10
   method, and the value for the fraction channels.
2. Test the composition summaries as one-observation channels (with the PCA emulator, which predicts
   the value itself), *instead of* the agc fraction channels, to avoid counting the data twice.
3. Repeat the wave-1 history match and compare the share of the prior kept with the 75.6% now.
