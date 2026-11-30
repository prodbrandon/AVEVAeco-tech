# Repository index

TerraMind is a Next.js 15 app in `src/app` plus a Flask-SocketIO process in `app.py`. The browser on port 3000 does not run models. It opens a Socket.IO connection to port 5000 and renders whatever that process emits.

```
browser  :3000   Next.js App Router (src/app)
   |  Socket.IO, hardcoded to http://localhost:5000
   v
app.py   :5000   Flask + eventlet
   |                 |
   |                 +-- S3  aveva-csv-bucket / SOIL DATA GR.csv
   |                 +-- RandomForestRegressor, retrained on every request
   |                 +-- OpenAI gpt-3.5-turbo, two calls per analysis
   |
   +-- not called: newAI1.py, singlePointPredict.py, batchPrediction.py,
                   ARIMAmodelPrediction.py, displayData.py, graph.py,
                   my_dir/time_series/*.h5
```

`npm run dev` starts only the Next process. Nothing in the README starts `app.py`, so Analysis and Dashboard show a connection error until the Flask process is running and AWS credentials are set. The same CSV is already in the repo at `SOIL DATA GR.csv`. The server does not read that file. It downloads the S3 object on every socket connect, every full-dataset request, and every analysis.

## What the running app uses

| Path | Role |
| --- | --- |
| `src/app/layout.tsx` | Shell: theme, navigation, metadata title TerraMind. Imports `src/styles/globals.css`. |
| `src/app/page.tsx` | `/`. Landing typewriter. Footer credits Brandon Lim and Sahil Pai. |
| `src/app/home/page.tsx` | `/home`, labeled Analysis. Column picker, console, accuracy, chart. This is the prediction screen. |
| `src/app/dashboard/page.tsx` | `/dashboard`. Connection state, performance chart, sustainability chart. |
| `src/app/about/page.tsx` | Marketing. Claims random forest, CNN-LSTM, LLM weights, accuracy above 99%, EC2, and Docker. |
| `src/app/features/page.tsx` | Four static cards. Mentions S3. |
| `src/app/pricing/page.tsx` | Three plans priced `$?/month`. Buttons have no handlers. |
| `src/app/api/contact/route.ts` | `POST` logs the form and returns success. No page calls it. |
| `src/components/navigation.tsx` | Links: Analysis, Dashboard, About, Features, external GitBook, Get Started (pricing). |
| `src/components/column-selector.tsx` | Target column form used by `/home`. |
| `src/components/console-output.tsx` | Renders `console_output` events. |
| `src/components/accuracy-display.tsx` | Renders the number emitted as `model_mae`. |
| `src/components/data-chart.tsx` | Recharts actual vs predicted, including the future segment. |
| `src/components/StaticPerformanceChart.tsx` | Asks for `full_dataset` and animates a 100-row window. |
| `src/components/SustainabilityGraph.tsx` | Opens its own socket and emits `process_data` with `target_column: "pH"`. |
| `src/components/ui/*` | Local shadcn-style primitives. |
| `app.py` | The only Python file the UI talks to. |
| `requirements.txt` | Python pins for that server. Incomplete relative to the imports. See below. |
| `Dockerfile` | Python 3.9 image. Runs gunicorn with the eventlet worker on port 5000. Copies `.env` into the image. |
| `SOIL DATA GR.csv` | 781 data rows, 17 columns, about 60 KB. Soil texture, pH, nutrients, and metals. |

Socket events the UI and `app.py` agree on:

| Direction | Event | Payload |
| --- | --- | --- |
| server to client | `available_columns` | `{ columns }` on connect, after the S3 download. `ID` is removed. |
| client to server | `request_full_dataset` | none |
| server to client | `full_dataset` | `{ columns, data }` as records |
| client to server | `process_data` | `{ target_column }` |
| server to client | `new_plot` | `{ data, column }` with `entry`, `actual`, `predicted` |
| server to client | `model_mae` | `{ mae }` — the field name says MAE. The value is the custom percent in `custom_percent_accuracy`. |
| server to client | `console_output` | `{ message }` or `{ error }` |
| server to client | `SustainabilityGraph` | `{ graphData, metadata, targetColumn }` |
| server to client | `error` | `{ message }` |

## Python that the UI does not call

| File | What it does | Why it is unused |
| --- | --- | --- |
| `batchPrediction.py` | Downloads the same S3 CSV, builds sequences with lookback 50, and compares a GRU, XGBoost, and linear regression. `auto_arima` is imported and never called. | No import from `app.py`. Needs TensorFlow, XGBoost, and pmdarima, which are not in `requirements.txt`. |
| `newAI1.py` | CLI. Trains a `SimpleRNN` to one-step forecast `pH` from a local CSV. | Standalone script. |
| `singlePointPredict.py` | Same RNN idea, Excel file chosen with Tk. | Desktop only. |
| `ARIMAmodelPrediction.py` | ARIMA(1,1,1) on `Mercury (%)` and `Zinc (%)`. Prints JSON. | Different schema. Those columns are not in `SOIL DATA GR.csv`. |
| `displayData.py`, `graph.py` | Tk plus matplotlib viewers for an Excel file the user picks. | Desktop only. |
| `my_dir/time_series/` | Keras Tuner Hyperband output from December 23, 2024. 44 trials, each with `trial.json`, `build_config.json`, and `checkpoint.weights.h5`. | The training script is not in the repo. `app.py` never loads a checkpoint. |

## Frontend that the Next app does not use

| Path | Why it is still here |
| --- | --- |
| `src/App.tsx` | Old client. Connects to `hostname:port` and expects `new_plot.image_url`. The current server sends chart rows, not an image URL. |
| `public/index.html` | Create React App shell. Next does not serve it as the app. |
| `templates/index.html` | Old Flask page. Socket contract matches the old image-URL plot. |
| `src/hooks/use-socket.ts` | A socket hook pointed at `http://127.0.0.1:5000`. Nothing imports it. |
| `src/lib/database.ts` | Static column list. `SustainabilityGraph.tsx` imports `databaseColumns` and never reads it. |
| `src/components/ColumnSelector.tsx`, `ConsoleOutput.tsx`, `AccuracyDisplay.tsx`, `DataChart.tsx`, `Chart.tsx`, `ThemeProvider.tsx`, `ThemeToggle.tsx` | PascalCase copies. The live imports are the kebab-case files next to them. `Chart.tsx` is the old `<img>` plot. |
| `src/app/globals.css` | Not imported. `src/styles/globals.css` is the file the layout loads. `components.json` points shadcn at `app/globals.css`, which is a third path. |

## Config that disagrees with itself

Next 15 picks the first config file it finds, in this order: `next.config.js`, `next.config.mjs`, `next.config.ts`. `next.config.js` is the one that loads. It sets React strict mode and webpack externals for `utf-8-validate` and `bufferutil`. `next.config.mjs` sets `eslint.ignoreDuringBuilds`, `typescript.ignoreBuildErrors`, and `images.unoptimized`, and those flags are not applied. `next build` typechecks. The errors that stopped that build are fixed: the dashboard passed a `socket` prop `SustainabilityGraph` does not accept, the column selector required `newConsoleOutput` when Analysis does not pass it, the performance chart was untyped, both theme providers imported `ThemeProviderProps` from `next-themes` (the package does not re-export it), and `src/components/ui/use-toast.ts` imported a toast file that does not exist. Nothing imported that hook, so the file is removed.

There are two Tailwind configs and two PostCSS configs. `tailwind.config.js` scans `./src/**/*`. `tailwind.config.ts` scans `./app` and `./components` at the repo root, where those folders do not exist. Whichever file the build picks changes which utilities exist.

`package.json` depends on `add`, `alert`, `button`, `card`, `dialog`, `dropdown-menu`, `select`, `toast`, and `shadcn-ui`. The UI does not import those packages. It uses the local files under `src/components/ui` and Radix. `eslint-config-next` is 13.4.12 while `next` is 15.1.4. `src/components/ui/use-toast.ts` imports `@/components/ui/toast`, and that file does not exist. Nothing imports the hook, so the missing module stays hidden until something does.

`src/app/page.tsx` imports `framer-motion`. The direct dependency is the `motion` package.

## Python dependencies that do not match the code

`requirements.txt` pins `openai==0.28.1`. `app.py` imports `OpenAI` from `openai` and calls `chat.completions.create`, which is the 1.x client. A clean install of the requirements file and a run of `app.py` are not the same API.

`app.py` also imports `flask_cors` and `scipy.signal.find_peaks`. Neither package is in `requirements.txt`. `Dockerfile` runs `pip install -r requirements.txt` and will not install them.

The RNN, GRU, XGBoost, pmdarima, openpyxl, and Keras Tuner imports used by the offline scripts are also absent. That is fine as long as those scripts stay offline. Do not add TensorFlow to the web image to "support" them.

## Data file

`SOIL DATA GR.csv` columns:

`ID`, `Sand %`, `Clay %`, `Silt %`, `pH`, `EC mS/cm`, `O.M. %`, `CACO3 %`, `N_NO3 ppm`, `P ppm`, `K ppm ` (the header has a trailing space), `Mg ppm`, `Fe ppm`, `Zn ppm`, `Mn ppm`, `Cu ppm`, `B ppm`.

781 rows. This is a soil geochemistry table used as a stand-in for a mining series. It is not a plant-sensor stream.

## Repo weight

The 44 `checkpoint.weights.h5` files are about 440 MB and they are normal git blobs. `.gitignore` does not mention `*.h5`, `my_dir/`, `__pycache__/`, or `.idea/`. `.idea/` is committed. `node_modules` is ignored. `.env` is ignored, which is correct. The Docker build copies `.env` into the image anyway, so a built image can contain the keys the git repo correctly left out.

No Terraform, no CDK, no `docker-compose`, no GitHub Actions, no Bedrock, and no SageMaker references exist in the tree.
