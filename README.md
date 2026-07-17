# Fiber Photometry Data Analysis Pipelines

Custom Python preprocessing and analysis pipelines for processing dual-color in vivo fiber photometry datasets. This repository supports the data analysis workflow detailed in our manuscript.

## Overview

This repository contains Jupyter Notebooks (`.ipynb`) structured to handle raw fluorescence signals, perform artifact/motion correction, calculate calcium peak tranients, directional relationship dynamics between distinct fluorescent targets.

### Key Features
**Dual-Color Preprocessing:** Automated alignment of the control (isosbestic) channel to the functional signal to calculate motion-corrected $\Delta F/F$.
**Signal Downsampling:** Standardized downsampling arrays to clean noise and optimize data handling.
- **Directionality Analysis:** Cross-correlation time-lag analysis to compute temporal dynamics and signal directionality between parallel recording channels (e.g., neuron-astroglia interactions).

## Project Structure

```text
fiber-photometry-pipelines/
├── Tailpinch_analysis/                   # script for analyzing tail-pinch evoked changes in calcium activity and their functional coupling
├── IS_challenge_analysis_pipeline        # script for measuring immobilization induced changes in calcium activity in twoand their functional coupling
├── Directionality_test                   # script for directionality test between two cell population
├── LMM_analysis              # script for analyzing change in functional coupling across time between two cell population
├── analysis/                             # Notebooks for directionality and cross-correlation
└── README.md                             # Repository documentation