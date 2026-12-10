# 5. Changes to MOSS-Wave

Features built in MOSS-Wave while working on this calibration. MOSS-Wave is meant for many models
and data sets, so each feature works across its configuration options, not only for Regrowth.

## Merged into `main` (commit `baf9b21`, not yet pushed)

### Per-row sd column

Observations can carry their own error sd in an `sd` column of `observations.csv`. The channel's
total error per observation is then

$$V_i = k^2 s_i^2 + \delta^2$$

where

- $V_i$ is the error variance of observation $i$;
- $s_i$ is its sd from the column;
- $k$ is the channel's [size factor](glossary.md#errors) (`sigma_obs_<channel>_scaler`, 1 if absent);
- $\delta$ is the channel's [model discrepancy](glossary.md#errors) (`sigma_disc_<channel>`).

Two set-ups are allowed: **`sd_fixed`** ($k$ and $\delta$ fixed) and **`sd_scaled`** ($k$ estimated,
$\delta = 0$). Estimating $\delta$ is refused for now, because each observation's weight would then
depend on an estimated value. Commit `6692951`.

### Per-channel emulator target

Choose the [misfit or PCA emulator](glossary.md#emulators) per channel:

```toml
[gaussian_process]
target = "misfit"                          # default for every channel

[gaussian_process.target_channels]         # optional overrides
npp_canopy_npp = "pca_compressed_output"
```

Without the table, results are unchanged. `moss gp` prints each channel's target next to its R².
Commit `24e422d`.

## Built, kept on branches (not merged)

| branch | feature | why not merged |
|---|---|---|
| `pca-output-transform` (`2bfdf68`) | log transform of the outputs before PCA, $\log(y + c)$ | did not improve R² |
| `pca-share-emulator` (`cf6770b`) | [share-of-total emulator](glossary.md#three-different-fractions-easy-to-confuse) | no better than the misfit emulator, worse on pioneer stems |

Both are fully tested and committed; the code is kept in case it is useful later. Merging both would
conflict in two documentation files.

## Designed, not built

- **Constant discrepancy estimated in MCMC** (`discrepancy_shape = "scaled" | "constant"`): would let
  MCMC estimate the discrepancy together with the parameters when an sd column is used, instead of
  fixing it by hand as in [section 2.3](02_observation_error.md#23-choosing-the-discrepancy).
- **PCA emulator as the default** target.
- **A `target` column in the GP performance log**, so it records which emulator each R² belongs to.
