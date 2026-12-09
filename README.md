# Fiber photometry analysis pipelines

Custom Python pipelines for processing and analysing dual-colour *in vivo* fiber photometry recordings, supporting the analysis workflow in our manuscript.

## Overview

Jupyter notebooks that take raw fluorescence traces through motion correction and $\Delta F/F$, detect $\text{Ca}^{2+}$ transients, and quantify the functional coupling and its direction between two sensors recorded in the same animal. Here the two sensors are a neuronal one (`AAV-syn1-RCaMP`) and an astroglial one (`AAV-GFAP-GCaMP`) in mouse prefrontal cortex, recorded across acute stress and five weeks of unpredictable chronic mild stress (UCMS), each week before (`Pre`), during (`IS`) and after (`Post`) an immobilisation challenge. The code is written to run on any dual-colour dataset in the documented file layout.

## Key features

- **Dual-colour preprocessing:** The isosbestic control channel is regressed onto the functional signal (non-negative Lasso) for motion-corrected $\Delta F/F$, after airPLS photobleaching correction, median filtering, and a low-pass filter.
- **Downsampling:** Downsampling to a common rate, staged automatically for large decimation factors.
- **$\text{Ca}^{2+}$ event detection:** MAD-based thresholds set separately for each sensor, giving event frequency, amplitude, AUC, and FWHM per minute.
- **Coupling:** Linear mixed models of astroglial on neuronal activity, the slope ($\beta$) being the coupling measure, and repeated-measures correlation (`rmcorr`) of per-minute event counts. Group differences across weeks use constrained longitudinal data analysis (cLDA) with a shared week-0 baseline.
- **Autocorrelation handling:** Samples are thinned to the lag where autocorrelation falls below 0.1, and the remaining inflation of significance is corrected through a Bartlett variance inflation factor ($p_{\text{VIF}}$) rather than left in the $p$ value.
- **Directionality:** Cross-correlation time lags, Granger causality across lag orders, and transfer entropy with surrogate correction and a full sensitivity grid over history length and bin count.
- **Association with behaviour:** Evaluated at the group level (weekly effect-size time courses compared by exact permutation) and at the individual level (standardised slopes at week 5), with the sample sizes each would need for 80% power.

## Project structure

```text
fiber-photometry-pipelines/
├── Tailpinch_analysis.ipynb                # tail-pinch evoked Ca²⁺ changes and their coupling
├── IS_challenge_analysis.ipynb             # immobilisation stress: Ca²⁺ changes, event detection,
│                                           #   rmcorr per phase and across weeks
├── Directionality_test.ipynb               # cross-correlation, Granger causality, transfer entropy
├── LMM_analysis.ipynb                      # change in coupling across weeks (cLDA)
├── Behaviour_association_and_power.ipynb   # Ca²⁺ measures vs behaviour, and power analyses
├── requirements.txt
└── README.md
```

Each notebook is self-contained apart from two hand-offs: `LMM_analysis.ipynb` writes `session_ols_slopes.csv`, which the behaviour notebook reads as its coupling measure, and the per-run bin tables from `IS_challenge_analysis.ipynb` are the input to its own across-weeks `rmcorr` sections.

## Statistics

- $p$ values are two-sided and reported uncorrected; where several comparisons are summarised, Benjamini–Hochberg FDR is given alongside.
- Mixed models carry random effects per animal only: intercept, coupling slope, a shift in coupling at stress onset, and a linear weekly drift. Week is a fixed effect.
- Standard errors are corrected for residual autocorrelation ($p_{\text{VIF}}$) wherever the unit of analysis is a sample or a bin rather than an animal.
- Permutation tests are exact, over all 924 ways of splitting 12 animals into two groups of six.

## Requirements

Python 3.13.9 with `statsmodels` 0.14.5 (mixed models, Granger causality), `pingouin` 0.6.1 (repeated-measures correlation), `NumPy` 2.3.5, `SciPy` 1.16.3, `pandas` 2.3.3, `scikit-learn`, `Matplotlib` 3.10.6, and `seaborn` 0.13.2. Transfer entropy, the autocorrelation correction, and the power analyses are implemented directly in the notebooks.