# Web app

The App Router under `src/app` is the UI. There is no `src/pages` directory. Optimization here means fewer duplicate clients, a build that typechecks, and less work on the socket server. It does not mean a new visual design.

## Pages

| Route | File | Behavior |
| --- | --- | --- |
| `/` | `src/app/page.tsx` | Client component. Typewriter phrases, AVEVA logo background, link to `/home`. `originalSVG` is a large unused string in this file. |
| `/home` | `src/app/home/page.tsx` | Analysis. Owns a socket. Renders the column selector, console, accuracy, and `DataChart`. |
| `/dashboard` | `src/app/dashboard/page.tsx` | Owns a second socket, used by `StaticPerformanceChart`. Passes that socket into `SustainabilityGraph`, which does not accept the prop and opens a third socket. |
| `/about`, `/features`, `/pricing` | matching files | Static copy. No data fetching. |
| `POST /api/contact` | `src/app/api/contact/route.ts` | Logs and returns `{ success: true }`. No form posts here. |

`layout.tsx` mounts navigation and the theme toggle on every route, including the black landing page.

## Socket clients

Four implementations exist. One should remain.

| Location | URL | Used |
| --- | --- | --- |
| `src/app/home/page.tsx` | `http://localhost:5000` | Yes |
| `src/app/dashboard/page.tsx` | `http://localhost:5000` | Yes |
| `src/components/SustainabilityGraph.tsx` | `http://localhost:5000` | Yes, and it duplicates the dashboard socket |
| `src/hooks/use-socket.ts` | `http://127.0.0.1:5000` | No |
| `src/App.tsx` | current host and port | No |

`localhost` and `127.0.0.1` are different origins to a browser. Pick one env var, `NEXT_PUBLIC_SOCKET_URL`, and read it from a single hook. The hook that already exists is the right place once the pages use it.

Events to keep are the ones `app.py` emits today. Drop the `image_url` handling in `src/App.tsx` and `templates/index.html` when those files go. They describe a server this repo no longer runs.

Dashboard load currently opens two connections from the page tree plus a third inside the sustainability chart. Each connection runs `on_connect`, which downloads the CSV and emits columns. Collapsing to one socket per page removes that repeated download even before the server-side cache exists.

## Components to keep and copies to remove

Keep the kebab-case files that pages import:

- `column-selector.tsx`
- `console-output.tsx`
- `accuracy-display.tsx`
- `data-chart.tsx`
- `theme-provider.tsx`
- `theme-toggle.tsx`
- `navigation.tsx`
- `StaticPerformanceChart.tsx`
- `SustainabilityGraph.tsx`
- `src/components/ui/*` except the unused toast hook, until a toast is actually on a page

The PascalCase twins (`ColumnSelector.tsx`, `ConsoleOutput.tsx`, `AccuracyDisplay.tsx`, `DataChart.tsx`, `ThemeProvider.tsx`, `ThemeToggle.tsx`) are imported by `src/App.tsx` or by nothing. `Chart.tsx` is the image plot. Remove the twins in the same change that removes `src/App.tsx`, so the dead imports disappear together.

`column-selector.tsx` used to require `newConsoleOutput`, and `/home` does not pass it. That prop is optional now. `next.config.mjs` cannot hide the next type error: Next loads `next.config.js` first, so `ignoreBuildErrors` in the `.mjs` file never runs. `next build` typechecks and completes.

`theme-toggle.tsx` uses the class `top-15`, which is not a default Tailwind spacing step, and the layout also positions a toggle. One toggle, one placement.

`StaticPerformanceChart` walks the 781-row frame on a 100 ms interval. That is a playback effect over a table that is already loaded, not a live sensor. It is fine to leave until the data path is real. It is not a performance project by itself.

## Build and package cleanup

Do these as one chore pull request after the socket URL exists, so the app still runs while files move.

1. Keep one Next config. Next 15 loads `next.config.js` and ignores `next.config.mjs`, which is why `ignoreBuildErrors` never took effect. Fold anything still wanted from the `.mjs` file into `next.config.js`, then delete the `.mjs` file and `v0-user-next.config.js`. Leave typechecking on. The current `next build` already passes.
2. Keep `tailwind.config.js` (it scans `src`). Delete `tailwind.config.ts` or replace it with a re-export, so PostCSS cannot pick the config that scans the wrong directories.
3. Keep one PostCSS file. The `.js` file includes autoprefixer. The `.mjs` file does not.
4. Point `components.json` at `src/styles/globals.css`.
5. Remove npm dependencies that no source file imports: `add`, `alert`, `button`, `card`, `dialog`, `dropdown-menu`, `select`, `toast`, `shadcn-ui`. Confirm with a search before deleting each one.
6. Align `eslint-config-next` with Next 15. The active config already runs ESLint during `next build`. The current lint config is from the Next 13 era, and the build still reports hook and `<img>` warnings.
7. `use-toast.ts` imports a missing `toast` component. Delete the hook until a page needs toasts.

`src/app/page.tsx` holds a large unused SVG string (`originalSVG`). Deleting it is a straight size win on the client bundle and does not change the page.

## Copy that the product should not keep promising

These are documentation bugs in the UI. Change them when the metric and the host are real, not before.

| Place | Says | Code does |
| --- | --- | --- |
| About | CNN-LSTM and accuracy above 99% | Random forest, in-sample, custom percent. No checkpoint is loaded. |
| About | Deployed on EC2 via Docker | A Dockerfile exists for the Python process only. There is no compose file and no workflow that ships it. |
| Features | Large datasets, real-time processing, S3 | One 781-row CSV. S3 is a download of that file. |
| Pricing | Three paid plans | Buttons do not navigate or charge. |
| README | Edit `app/page.tsx` | The page is `src/app/page.tsx`. The README link `terramind.us` has no URL. |
| Navigation | GitBook docs | External. These `docs/` files are the repo-side notes. |

## What “faster” means once the above is done

Measured from the Analysis click, almost all of the wait is inside `handle_process_data`: S3 download, a 100-tree forest fit, a synthetic series per column, and two language calls. The React tree is small. Recharts on 881 points (781 history + 100 future) is not the bottleneck.

So the web-app work that changes perceived speed is:

- one socket, so connect does not mean three downloads
- server-side dataframe cache
- do not refit a model for columns the user did not ask to forecast
- do not call the language model for weights on every click

Chart virtualization, image optimization, and a design pass wait until that click is fast for a reason that shows up in a profile.
