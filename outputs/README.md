# Outputs

`wc2026_group_stage_predictions_v2.csv` is the current model output used by the tracker.

Important columns:

- `model_version` - model/run identifier.
- `generated_at_utc` - UTC timestamp for the generated prediction set.
- `date`, `home_team`, `away_team`, `city`, `country`, `neutral` - match metadata.
- `p_home`, `p_draw`, `p_away` - predicted W-D-L probabilities.
- `model_pick` - highest-probability outcome.

The CSV is intended to be reproducible from `notebooks/wc2026_model_v2_colab.ipynb`.
