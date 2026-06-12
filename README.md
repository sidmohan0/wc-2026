# WC 2026 Prediction Tracker

This repo contains the working artifacts for a World Cup 2026 win-draw-loss prediction tracker.

The current model direction is a regularized W-D-L logistic model trained on historical international matches, driven mainly by Elo strength, venue/home edge, and recent form. The live Google Sheet is used as the match tracker and visualization surface.

## Contents

- `notebooks/wc2026_eda.ipynb` - exploratory data audit and baseline Elo sanity checks.
- `notebooks/wc2026_model_sim.ipynb` - original model and tournament simulation notebook.
- `notebooks/wc2026_model_v2_colab.ipynb` - current V2 Colab-ready model notebook.
- `data/archive.zip` - source historical international football data used by the notebooks.
- `exports/wc-2026.xlsx` - snapshot export of the Google Sheet tracker.
- `outputs/wc2026_group_stage_predictions_v2.csv` - current V2 group-stage prediction output.

## Links

- Google Sheet tracker: https://docs.google.com/spreadsheets/d/1LqH8MOAQXEUPkeFDz-S2HHTH2no3YuaQN-MgNb__-Ok/edit
- Source data project: https://github.com/martj42/international_results

## Reproducibility

The notebooks are currently optimized for Google Colab. Upload or place `data/archive.zip` where the notebook expects it, then run the notebook cells top to bottom.

Before publishing widely, this repo should get a cleaner run script, a documented environment, and a license decision for code and written content.
