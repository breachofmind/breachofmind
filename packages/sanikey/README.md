# sanikey

Turns a job-search spreadsheet into a Sankey funnel diagram. `build.js` reads the
application rows, looks at each row's **`Status`** field, expands that single
status into the full path the application travelled through the hiring funnel,
tallies the flows, and writes a self-contained **`index.html`** (D3 + d3-sankey).

```bash
npm run build      # or: node build.js
open index.html
```

## Data source

By default it reads the local **`data.csv`**. To pull live from a **private
Google Sheet** at build time instead, point it at the sheet with environment
variables — the data is baked into `index.html` each time you build.

The sheet only needs a header row with a `Status` column (column position
doesn't matter); the same status values as `data.csv` are expected.

### One-time Google setup (service account)

A service account lets the build read a private sheet unattended — no browser
login, and the sheet never has to be made public.

1. In the [Google Cloud console](https://console.cloud.google.com/), create (or
   pick) a project and **enable the Google Sheets API**.
2. **Create a service account** and add a **JSON key** for it. Download the key
   file and keep it outside the repo (or rely on `.gitignore` below).
3. **Share your Sheet** with the service account's email (the
   `client_email` in the JSON, ending `…iam.gserviceaccount.com`) — **Viewer**
   access is enough.

### Build against the sheet

Copy `.env.example` to `.env` and fill it in (the `.env` is gitignored):

```bash
cp .env.example .env
# edit .env, then:
npm run build
```

`build.js` loads `.env` automatically via `dotenv`. Prefer not to use a file?
Export the same variables in your shell instead:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
export SHEET_ID=<the long token from the sheet URL>
export SHEET_RANGE='Applications!A:Z'   # optional; defaults to "A:Z" (first tab)
npm run build
```

| Variable | Purpose |
| --- | --- |
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to the service-account JSON key |
| `SHEET_ID` | Spreadsheet ID — `…/spreadsheets/d/`**`THIS`**`/edit` |
| `SHEET_RANGE` | A1 range / tab to read (default `A:Z`) |

If `SHEET_ID` is unset, the build falls back to `data.csv`, so the local
workflow keeps working with no credentials.

## Tuning the funnel

All the modeling knobs live at the top of [`build.js`](./build.js):

- **`STATUS_PATHS`** — how each final status expands into a funnel path
  (e.g. `Passed on` flows through `Interview #1` first).
- **`NODE_VERTICAL_ORDER`** — top-to-bottom stacking of nodes within a column.
- **`STAGE_COLORS`** / **`STAGE_ORDER`** — colors and left-to-right ordering.
