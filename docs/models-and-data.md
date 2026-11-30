# Models and data

The live prediction is a random forest inside `handle_process_data` in `app.py`. Everything else is an experiment that never became that function.

## The table

`SOIL DATA GR.csv` is the only dataset in the repo. 781 rows, 17 columns, about 60 KB. Columns are an `ID`, three texture percentages, `pH`, `EC mS/cm`, `O.M. %`, `CACO3 %`, and ppm values for nitrate, phosphorus, potassium, magnesium, iron, zinc, manganese, copper, and boron. The potassium header is `K ppm ` with a trailing space. Code that compares column names has to keep that space or strip headers in one place and do it everywhere, including `src/lib/database.ts`.

The file is also the object `SOIL DATA GR.csv` in the bucket `aveva-csv-bucket`. The server only reads the bucket. The local file is the right fallback and the right fixture for tests.

Rows are ordered as they appear in the file. There is no timestamp column. Any split has to be by row order, with the earlier rows as the fit and the later rows as the score. Do not shuffle.

## What `process_data` does

For the requested target column:

1. Coerce to numeric and fill forward, then backward.
2. Build three features from that same column: first difference, rolling mean of 5, rolling standard deviation of 5. The window is centered on the current row in the sense that it includes the current value.
3. Scale features and target with `MinMaxScaler` fit on all rows, including the rows later treated as the "future" comparison. The scaler sees the whole series.
4. Fit `RandomForestRegressor(n_estimators=100, random_state=42)` on all rows.
5. Predict all rows. That prediction is what the chart calls `predicted` on the historical segment, and it is what `custom_percent_accuracy` scores.
6. Estimate average peak height and spacing with `scipy.signal.find_peaks`.
7. Draw 100 future points with `generate_synthetic_peaks` and predict them with the forest. Those points are the future segment of the chart.
8. For every other column, skip the forest and store another synthetic wave as the "prediction".
9. Ask the language model for weights, score sustainability, ask the language model for a yes-or-no mining paragraph, and emit both.

The accuracy function is:

```python
100 * (1 - mean(abs(y_true - y_pred) / max(y_true)))
```

It is not MAE and it is not MAPE. Dividing by the maximum value makes a series with a large peak look more accurate than the same absolute error on a smaller series. The UI label should match a held-out metric once one exists. Mean absolute error in the column's own units, plus this percent if it is still wanted, both on the held-out tail only.

Because the features include the current value of the target, a high score does not mean the model can see ahead. A honest baseline is: predict the last observed value, and predict the trailing mean. The forest has to beat those on the tail before it is worth keeping.

## Sustainability math

For each block of 4 future points, each column gets

```text
mineral_score = clamp(10 * (1 - abs(z) / 3), 1, 10)
```

where `z` is the block mean against the historical mean and standard deviation. Higher means "closer to history." The combined score is then

```text
final_score = 10 - weighted_average(mineral_score)
```

which flips the direction. A column that sits on its historical mean lowers the number the chart displays. The chart, the metadata (`averageScore`, `overallTrend`), and the prompt that asks "should we continue mining" all use this flipped number, and the prompt also receives the in-sample percent.

The non-target columns in that average are synthetic peaks, not forecasts. The weight vector is whatever the language model returned, executed with `eval`.

A replacement that is stable enough to show a user:

- Weights live in a file in the repo, one number per column, summing to 1. A model may propose a new file in a pull request. A request must not change the weights.
- The series being scored is the held-out forecast of the columns the user selected, or of a fixed set, computed the same way each time.
- The displayed score uses one direction and the prompt quotes the same direction.
- The yes/no sentence stays in the model output. The score does not depend on it.

## Offline scripts

`newAI1.py` and `singlePointPredict.py` train a Keras `SimpleRNN` of 50 units to predict the next `pH` from a lookback of 30, using the other columns as features. One is a CLI over CSV. One is a Tk dialog over Excel. They are the same model twice. Neither writes a file the server loads.

`batchPrediction.py` is the useful comparison harness: multivariate sequences, lookback 50, GRU versus XGBoost versus linear regression, ranked by `100 - MAPE`. It still downloads S3, still calls `input()` for the target column, and still imports `auto_arima` without using it. When the held-out split exists, this script should import that split instead of growing a third copy of the preprocessing.

`ARIMAmodelPrediction.py` expects two files shaped for daily mercury and zinc. Those series are not in this repo. Leave the script until someone has that data. Do not point it at the soil CSV.

`displayData.py` and `graph.py` are matplotlib viewers. They are not part of the web app.

## The tuner directory

`my_dir/time_series/oracle.json` is a Keras Tuner Hyperband run.

- Started `2024-12-23T15:20:26` as written in the file. No timezone is stored.
- `max_epochs` 100, `factor` 3, `hyperband_iterations` 1, seed 4187.
- Search space: `units` 64 to 512 step 64, `dropout` 0.2 to 0.5 step 0.1, `lr` in `{0.001, 0.0001}`.
- 44 trials, `trial_0000` through `trial_0043`. Every trial has status `COMPLETED`, and every trial has `tuner/epochs` equal to 2. The later rounds in `brackets` are empty. The search recorded the first round and stopped. Wall time in the stamps is about four minutes.
- `build_config.json` input shape is `[null, 30, 16]`: 30 steps, 16 features. That matches "all soil columns except `ID`" if the target is included, or "all except `ID` and one target" if a feature leaked into the window. The script that built the arrays is not in the repo, so this shape is a clue, not a contract.
- Lowest `val_loss` in the two-epoch round is trial `0042` at 0.0773 (`units` 128, `dropout` 0.3, `lr` 0.0001). Next is `0016` at 0.0812. These numbers are not comparable to a fully trained network.

The checkpoints sum to about 440 MB in git. They are not loaded. Keep trial `0042` and `oracle.json` if a future training script wants a starting hyperparameter. The other 43 weight files do not need to stay in the git index. Putting them in S3, or deleting them from the index and leaving one tarball out of band, is the cleanup. Do not mount them on a GPU endpoint.

## What to implement when the metric exists

Order inside this area, after the priorities in [priorities.md](priorities.md):

1. Shared loader that returns the soil frame from local file or S3, with stripped column names and a single documented row order.
2. Shared split: last 20% of rows held out, scalers fit on the training rows only.
3. Two baselines on that split: persistence (last value) and trailing mean.
4. The current random forest reimplemented on lagged features only, so the feature row at time `t` does not contain `y[t]`.
5. Publish MAE on the tail for baseline and forest. That number replaces the Analysis page figure.
6. Run `batchPrediction.py`'s three models on the same split and the same metric. Promote one into `app.py` only if it beats the forest and the baselines by enough to matter on 150 held-out points.
7. If a sequence model wins, train it as a job and check in the one weights file (or store it in S3 next to the CSV). The request path loads weights. It does not call `model.fit`.

781 points will not support a large network, a CNN-LSTM marketing claim, or a hosted GPU. A small GRU or the forest on lagged features is the whole model search.
