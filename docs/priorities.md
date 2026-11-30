# What to do first

The three jobs are real, and they have an order. A Bedrock call that explains the current score will describe an in-sample fit. A faster chart will still wait on a server that re-downloads S3 and refits a forest on every click. Fix the path the app actually runs, then change what that path computes, then point the language calls at Bedrock.

## 1. Make one server path that boots without S3

`app.py` is the product backend. The other Python files are experiments.

- Cache the dataframe in process memory after the first successful load. `on_connect`, `request_full_dataset`, and `process_data` each call `download_and_load_data()`.
- If S3 fails or the credentials are absent, read `SOIL DATA GR.csv` from the repo. Local work should not require the bucket.
- Move the bucket name and key to environment variables. They are string literals today (`aveva-csv-bucket`, `SOIL DATA GR.csv`).
- Add `flask-cors` and `scipy` to `requirements.txt`.
- Replace `openai==0.28.1` with a 1.x pin, or delete the OpenAI client in the same change that introduces Bedrock. Do not leave the import and the pin disagreeing.
- Document both processes in the root README: Next on 3000, Flask-SocketIO on 5000.
- Stop copying `.env` in the `Dockerfile`. Pass environment at run time.

Done when `npm run dev` and `python app.py` bring up Analysis against the local CSV with no AWS account.

## 2. Stop the server from treating model text as code

`get_mineral_weights()` asks the model for a Python dict and passes the reply to `eval()`. That runs whatever the model returns. Replace it with a JSON object parsed by `json.loads`, and reject anything that is not a dict of known column names to numbers in `[0, 1]`. On failure, use the equal-weight fallback that already exists.

Do this before any new provider. Bedrock will return the same kind of text.

Also turn off `debug=True` and `allow_unsafe_werkzeug=True` for any process that is not a laptop. Narrow CORS from `*` to the Next origin via an env var.

## 3. Tell the truth about the number on the Analysis page

`handle_process_data` builds `P_diff`, `P_rolling_mean`, and `P_rolling_std` from the target column, fits a random forest, and predicts that same column on the same rows. The rolling window includes the current point. The score is an in-sample fit of the series to itself, not a forecast.

`custom_percent_accuracy` divides absolute error by `max(y_true)`, then the handler stores it in a variable named `mape` and emits it as `mae`. The About page says accuracy above 99%. That sentence is describing this number.

Before changing models:

- Split the series in time. Fit on the earlier rows, score the later rows.
- Emit that held-out score under a name that matches the formula.
- Keep the in-sample number off the page, or label it as a training fit if it is still useful for debugging.

The future band is `generate_synthetic_peaks()`: a redraw of average peak height and spacing, then pushed through the forest. It is not a continuation of a learned sequence. The sustainability series for every column other than the target is that synthetic wave directly, with no model in between.

## 4. Repair the sustainability score, then let the model explain it

`calculate_sustainability_scores()` turns a z-score into a 1–10 mineral score where closer to history is higher. It then sets `final_score = 10 - (weighted mineral score)`. The page shows the inverted value. The weights come from the language model on every click, even though the column list does not change.

Replacement, in this order:

- A checked-in weight table for these 16 columns, reviewed by hand. The language model may suggest edits. It does not get to be the source of the number.
- Scores from the held-out forecast in step 3, not from synthetic peaks.
- One explanation call per analysis, after the numbers exist, with a token cap. Cache the weight suggestion keyed by the sorted column list so a second click does not call the model again for the same columns.

`SustainabilityGraph` on the dashboard ignores the `socket` prop it is passed, opens a second connection to `localhost:5000`, and always sends `pH`. The dashboard page already has a socket. Use that one, and let the selected column on Analysis be the column the score is about.

## 5. Then optimize the web app

The list is in [web-app.md](web-app.md). The short version: one socket module, one Tailwind config, one Next config, delete the unused component copies, drop the phantom npm packages, and stop ignoring TypeScript errors once the known type breaks are fixed. The dashboard's 100 ms window animation and the pricing page are not on the critical path.

Do not start this by restyling the landing page. The landing page is static and already renders.

## 6. Put the language calls on Bedrock

Details, model choice, and the credit math are in [bedrock.md](bedrock.md). The shape is a small function, `complete(system, user) -> str`, implemented with `bedrock-runtime` `converse`. boto3 is already a dependency. Default model is Amazon Nova Micro for the structured weight suggestion and Claude Haiku 5.5 only if Nova's JSON is not reliable enough. Keep Sonnet off the default path.

Add an in-process daily token ceiling and an AWS budget alarm before the first real call. At the current two-calls-per-click volume, inference will not spend $350. A NAT gateway, OpenSearch Serverless, or a SageMaker endpoint will.

## 7. Only then decide whether a sequence model belongs in the request

The Hyperband run under `my_dir/time_series/` is not a trained production model. All 44 trials have `tuner/epochs` of 2. The search started on December 23, 2024 at 15:20 (no timezone in `oracle.json`) and the last trial stamp is about four minutes later. Later Hyperband rounds are empty. Trial 0042 has the lowest `val_loss` in that set, 0.077, at `units=128`, `dropout=0.3`, `lr=0.0001`, input shape `[null, 30, 16]`. That is the best two-epoch snapshot, not a model to load into `app.py`.

The training script is gone. Restoring it means rewriting it. Do that after the held-out metric exists, and train on CPU in this repo or as a one-off job. Do not host the checkpoints on a SageMaker endpoint. The dataset is 781 rows.

`batchPrediction.py` is the closest thing to a model comparison (GRU, XGBoost, linear). It can become the offline bake-off once the split and the metric are shared with `app.py`. It should not be imported into the request process, and TensorFlow should not enter the Docker image until a sequence model has beaten the simple baseline on the held-out split.

## Explicitly later

- Accounts, Stripe, and the pricing page. The buttons do nothing and the prices are placeholders.
- AWS SES for the contact form. The route is unwired.
- A knowledge base or a vector index. The corpus is one 60 KB CSV.
- Fine-tuning a Bedrock model. There is not enough labeled text, and a custom model has a hosting cost.
- Rewriting git history to purge the 440 MB of weights. Stop tracking them going forward (remove from the index, keep the files locally or in S3). History rewrite is a separate decision because it breaks every existing clone.

## Suggested first coding change

A single pull request that does step 1 and step 2: local CSV fallback, dataframe cache, JSON instead of `eval`, requirements that install, socket URL from `NEXT_PUBLIC_SOCKET_URL`, and a README that starts both processes. No UI redesign and no new model in that pull request. After that, the held-out split in step 3 is the change that makes every later number meaningful.
