# Agent Notes For WC 2026 Prediction Tracker

This repo backs the `wc-2026` Google Sheet tracker:

https://docs.google.com/spreadsheets/d/1LqH8MOAQXEUPkeFDz-S2HHTH2no3YuaQN-MgNb__-Ok/edit

The intended GitHub repo is `sidmohan0/wc-2026`.

## Project Shape

- `notebooks/wc2026_model_v2_colab.ipynb` is the current model notebook.
- `outputs/wc2026_group_stage_predictions_v2.csv` is the current V2 model output.
- `exports/wc-2026.xlsx` is a snapshot export of the live Google Sheet tracker.
- `data/archive.zip` contains the historical international football data from `martj42/international_results`.

The model is a regularized win-draw-loss logistic model trained on historical international matches. It is driven mainly by Elo strength, venue/home edge, and recent form. The notebooks are currently Colab-oriented; there is no local scheduled model runner in this repo.

## Google Sheet Structure

The live workbook has these important tabs:

- `match_tracker`: dashboard-facing tracker. This is the main human-facing view.
- `wc2026_group_stage_predictions`: active source table used by `match_tracker`.
- `wc2026_group_stage_predictions_v2`: V2 prediction snapshot/provenance table.
- `score_feed_worldcup26`: live score feed cache written by Apps Script.

Data lineage:

1. The notebook produces prediction probabilities.
2. `wc2026_group_stage_predictions` stores the active fixtures, scores, probabilities, model picks, actual result, actual probability, and evaluation.
3. `match_tracker` is formula-driven from `wc2026_group_stage_predictions`.
4. `score_feed_worldcup26` is only a feed/cache tab. The tracker does not read it directly.

Important consequence: if `score_feed_worldcup26` updates but `wc2026_group_stage_predictions!D:E` does not, the dashboard will still show stale or missing scores.

## Apps Script Automation

The sheet has a bound Apps Script project:

- Script ID: `1iEsXvTpLpdu0VaJRa3o0QMJQXFodVD-DPWkk0CWC9XLiF-GBsqwp_9y_`
- Custom menu: `WC2026 Feed`
- Menu actions:
  - `Refresh scores now`
  - `Install hourly refresh`
  - `Remove hourly refresh`
- Score API: `https://worldcup26.ir/get/games`
- Trigger function: `refreshWorldCupScores`
- Trigger cadence: hourly, if `Install hourly refresh` has been run and authorized.

The script fetches the API, writes a normalized copy into `score_feed_worldcup26`, then writes finished group-stage scores into `wc2026_group_stage_predictions!D:E`. Unplayed matches are intentionally left blank.

## Current Script Gotcha

Do not rebuild match keys from raw Google Sheets `Date` objects using `Session.getScriptTimeZone()`.

The spreadsheet timezone has been observed as `Etc/GMT`, while the Apps Script project timezone is Pacific Time. Formatting date-only sheet values in the script timezone can shift a fixture date backward and cause API match-key misses.

The safer pattern is:

- Read the active source range with both `getValues()` and `getDisplayValues()`.
- Use displayed values for the match key date/home/away fields.
- Use raw values only when preserving or writing score cells.

Expected matching flow in `refreshWorldCupScores()`:

```js
const mainRange = mainSheet.getRange(MAIN_FIRST_DATA_ROW, 1, rowCount, 5);
const mainValues = mainRange.getValues();
const mainDisplayValues = mainRange.getDisplayValues();

const scoreValues = mainValues.map((row, index) => {
  const displayRow = mainDisplayValues[index];
  const key = matchKey_(
    sheetDate_(displayRow[0]),
    normalizeTeam_(displayRow[1]),
    normalizeTeam_(displayRow[2])
  );
  const apiMatch = apiByKey.get(key);
  if (!apiMatch) return [row[3], row[4]];
  if (!apiMatch.finished) return ['', ''];
  return [toScore_(apiMatch.homeScore), toScore_(apiMatch.awayScore)];
});
```

## Refresh Expectations

Hourly refresh means score refresh, not model retraining.

The Apps Script can update completed match scores and re-evaluate `actual_result`, `actual_prob`, and `evaluation` formulas. It does not rerun `notebooks/wc2026_model_v2_colab.ipynb` or recompute probabilities. If probabilities need refreshing after new matches, rerun the model notebook/export flow separately.

## Verification Checklist

After changing Apps Script or sheet formulas:

1. Run `WC2026 Feed > Refresh scores now`.
2. Confirm the toast reports finished group matches written.
3. Check `score_feed_worldcup26` for the latest `last_refreshed_utc`.
4. Check `wc2026_group_stage_predictions!D:E` for completed scores.
5. Check `match_tracker` for `Done`, score, actual result, actual probability, and evaluation.
6. Inspect Apps Script `Executions` if the feed tab updates but the active source table does not.

For the June 13, 2026 debug session, the fixed end-to-end state was:

- Canada vs Bosnia and Herzegovina: `1-1`, actual `Draw`, evaluation `Plausible miss`.
- United States vs Paraguay: `4-1`, actual `Home`, evaluation `Hit`.
- The refresh toast reported: `WC2026 scores refreshed: 4 finished group matches written.`

## Agent Working Notes

- Prefer narrow Google Sheets reads against exact tab names and ranges.
- Do not assume `score_feed_worldcup26` drives the dashboard directly.
- Treat `wc2026_group_stage_predictions` as the active source for `match_tracker`.
- Preserve formulas in `match_tracker`; it is meant to be formula-driven.
- Be careful with team normalization. The script strips accents and maps `Democratic Republic of the Congo` to `DR Congo`.
- Keep notebook/model changes separate from sheet automation changes unless the user explicitly asks for both.
