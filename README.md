# Kepler Exoplanet Classifier

A machine learning project to classify NASA Kepler transit signals as
confirmed planets or false positives, and to rank unconfirmed candidates
by their probability of being real planets.

## Problem

The Kepler telescope observed thousands of transit signals in front of
distant stars. For each signal, NASA later determined one of three outcomes:

- **CONFIRMED** — a real planet was confirmed through follow-up observations
- **FALSE POSITIVE** — the signal was not a planet
- **CANDIDATE** — the outcome is not known yet

This project trains a model on CONFIRMED and FALSE POSITIVE signals, then
uses it to rank CANDIDATE signals by planet probability. CANDIDATE rows are
never used as training labels, because their true outcome is unknown.

## Data

- **Source:** NASA Exoplanet Archive, Kepler Objects of Interest (KOI) table
- **Size:** 9,564 signals, 153 columns
- **Target distribution:** FALSE POSITIVE 4,839 | CONFIRMED 2,748 | CANDIDATE 1,977
- The notebook downloads the data directly from NASA; no account is required
- The data is public and free for research and education (DOI: 10.26133/NEA4)

## Current progress

**Day 1 — Data understanding** (`notebooks/01_data_understanding.ipynb`)

- Loaded the data from the NASA Exoplanet Archive
- Verified the shape: 9,564 rows and 153 columns
- Checked the target class distribution
- Reviewed missing values across all columns
- Explored key signal features and their distributions

No model has been trained yet, so no performance metrics are claimed.

## Roadmap

1. Identify and remove target-leakage columns
2. Build a majority-class baseline, then Logistic Regression and Random Forest models
3. Train and compare a PyTorch MLP
4. Error analysis and CANDIDATE ranking
5. Streamlit demo for signal checking and candidate ranking

## How to run

Open the notebook and run the cells in order. The data downloads
automatically from the NASA link inside the notebook.

Libraries: pandas, matplotlib, seaborn
