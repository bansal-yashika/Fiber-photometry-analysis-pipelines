# Fiber Photometry Data Analysis Pipelines

Custom Python preprocessing and analysis pipelines for processing dual-color *in vivo* fiber photometry datasets. This repository supports the data analysis workflow detailed in our manuscript.

## Overview

This repository contains Jupyter Notebooks (`.ipynb`) structured to handle raw fluorescence signals, perform artifact/motion correction, calculate calcium peak transients, and determine directional relationship dynamics between distinct fluorescent targets.

### Key Features
- **Dual-Color Preprocessing:** Automated alignment of the control (isosbestic) channel to the functional signal to calculate motion-corrected $\Delta F/F$.
- **Signal Downsampling:** Standardized downsampling arrays to clean noise and optimize data handling.
- **Directionality Analysis:** Cross-correlation time-lag analysis to compute temporal dynamics and signal directionality between parallel recording channels (e.g., neuron-astroglia interactions).
- **Statistical Modeling:** Implementation of Linear Mixed Models (LMM) to track predictive changes in functional coupling across chronological time blocks.

## Project Structure

```text
fiber-photometry-pipelines/
├── Tailpinch_analysis/              # Scripts for analyzing tail-pinch evoked changes in calcium activity and functional coupling
├── IS_challenge_analysis_pipeline/  # Scripts for measuring immobilization stress-induced changes in calcium activity across two cell populations
├── Directionality_test/             # Scripts computing time-lag cross-correlations and directionality between cell populations
├── LMM_predictive_modelling/        # Statistical scripts evaluating changes in functional coupling over time
└── README.md                        # Repository documentation