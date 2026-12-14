# Curvis Viewer: build plan

A web page that opens a Curvis project (`.cvp`) and shows its data tables, analysis
results and graphs, read-only. Graphs can be downloaded and copied to the clipboard.

Status: **draft for review**. Nothing is implemented yet.

## 1. What a `.cvp` file holds (and what it does not)

Studied in `curvis-labs/curvis` at `ab4da2b` (Curvis 1.4.0, file format `schema_version` 22).
The format is defined in `src/curvis/io/project.py`.

A `.cvp` file is a zip with:

| Entry | Content |
| --- | --- |
| `project.json` | `format: "curvis-project"`, `schema_version`, `app_version`, and `document`: tables (column names, roles, units, replicate and category groups), constants, calculations (formulas), **analyses (type, table, inputs, parameters)**, **graphs (chart specs)**, saved styles, settings; plus the change log |
| `tables/<n>.arrow` | One uncompressed Arrow IPC file per table: one `float64` or `string` field per column id, plus `<column id>:excluded` boolean masks for excluded values |

Calculated columns are ordinary table columns, so their values are in the Arrow files.

**The important finding:** a project stores *what to compute*, not the outputs. Analyses
keep only their inputs and parameters (architecture rule 2 of Curvis), and graphs keep a
chart spec, not pixels. So the viewer cannot just read results and pictures from the
file. It has to **run the analyses and draw the graphs itself**, and they must match the
desktop app exactly, because Curvis puts correct statistics first.

Other facts that shape the plan:

- Files from older versions are upgraded on open by 21 migrations (`MIGRATIONS`), and
  files from a newer Curvis are refused with a clear message.
- The statistics (`curvis.analysis`, 23 analysis types on SciPy, statsmodels and
  lmfit) are validated against R with tolerances down to 1e-8.
- Graphs have two renderers in Curvis: pyqtgraph on screen and Matplotlib for export
  (`curvis.charts.render_mpl`). The export renderer writes PNG, SVG and PDF.
- Result text (P value display, stars, 4 significant digits) is produced by
  `curvis.analysis.result.grids()`.

## 2. Approach: run Curvis's own Python code in the browser

**Recommendation:** run the unmodified Curvis core (file loader, analyses, chart data,
Matplotlib export) in the browser with [Pyodide](https://pyodide.org) (CPython compiled
to WebAssembly), inside a Web Worker. The page itself is a small TypeScript app that shows
what the worker returns.

Why:

- **Same numbers as the desktop app.** No second implementation of 23 validated
  analyses, migrations or the chart layout code to keep in step. A port would need its
  own R validation of everything and would drift with every Curvis release.
- **Same pictures as the desktop export.** The viewer shows and exports the graph through
  `render_mpl`, the renderer Curvis uses for PNG, SVG and PDF export.
- **Files never leave the computer.** It is a static site (e.g. GitHub Pages) with no
  server; the project is read in the browser. That matters for unpublished lab data.
- **It works today.** Pyodide 314.0.8 (Python 3.14) ships NumPy 2.4.6, SciPy 1.18.0,
  statsmodels 0.14.6, pyarrow 22.0.0 and Matplotlib 3.10.8. Lark and lmfit are pure
  Python and install with micropip.

Checked headless (no Qt) on desktop Python: `curvis.io.project.load`, every analysis,
`curvis.charts.data.gather/compute` and `render_mpl.export_graph` run without PySide6,
pyqtgraph, Polars or fastexcel. All 22 sample projects in `tests/data/projects` (formats 1
to 21) opened, ran their analyses and exported all 95 graphs as SVG and PNG. Only one
helper is tied to Qt: `analysis_job` lives in `curvis.compute` (which imports PySide6), so
the viewer copies its ~15 lines.

Costs and how the plan handles them:

| Cost | Handling |
| --- | --- |
| First visit downloads the Python runtime and packages (roughly 30 to 50 MB) | Show the table as soon as it is read; load statsmodels and lmfit only when an analysis needs them; cache everything with a service worker so later visits start in a few seconds |
| Different builds than desktop (Python 3.14 and NumPy 2.4 vs. 3.12 and 2.5; WebAssembly maths) | Phase 0 runs Curvis's own R validation fixtures inside Pyodide with Curvis's tolerances. If anything fails, we stop and report, as Curvis's rules require |
| Curvis internals are not a public API | The viewer pins one Curvis release; a thin adapter is the only code that touches Curvis; bumping the pin runs the full viewer test suite |
| Licence: Curvis is GPL-3.0-only, this repo's `LICENSE` is GPL-2.0 | Shipping Curvis code requires the viewer to be GPL-3.0. **Needs your decision** (section 7) |

Alternatives considered:

- **Port to TypeScript.** Small download and fast start, but it reimplements the
  statistics, curve fits, survival analysis, migrations and chart layout. High risk of
  wrong results and permanent double maintenance. Not recommended.
- **Server that runs Curvis.** Exact results with native Python, but needs hosting, and
  users upload their data. Not recommended unless sharing links to hosted projects
  becomes a goal.
- **Later, optional:** Curvis could save a cache of results and rendered SVGs inside the
  `.cvp`. The viewer would then show those instantly and fall back to computing for older
  files. This is a change to Curvis (which this project does not touch), so it is only
  noted here.

## 3. Architecture

```
Browser page (TypeScript, Vite)                     Web Worker
┌──────────────────────────────────────┐            ┌─────────────────────────────────┐
│ Open file (button, drag and drop,    │  bytes     │ Pyodide + pinned curvis wheel   │
│   ?url= for a public link)           │ ─────────► │ curvis_viewer adapter (Python): │
│ Sidebar: tables → analyses, graphs   │            │  open(bytes) → outline JSON     │
│ Table view (virtualised, read-only)  │ ◄───────── │  table(id) → Arrow / JSON       │
│ Results view                         │  JSON,     │  result(id) → grids JSON        │
│ Graph view + Download / Copy         │  SVG, PNG, │  graph(id, fmt, dpi) → bytes    │
│                                      │  PDF bytes │                                 │
└──────────────────────────────────────┘            └─────────────────────────────────┘
```

- **Curvis package:** CI checks out `curvis-labs/curvis` at a pinned tag (read-only),
  builds its pure-Python wheel and bundles it. The worker installs it with
  `micropip.install(..., deps=False)` and loads only NumPy, SciPy, pyarrow, Matplotlib,
  Lark, and on demand statsmodels and lmfit. The wheel includes Curvis's chart fonts
  (Inter, Liberation Sans/Serif, all OFL).
- **Adapter (`py/curvis_viewer/`, ~300 lines):** `load()` from bytes in Pyodide's
  in-memory file system; run analyses in dependency order (a copy of `analysis_job`,
  including excluded values); build chart data with `gather` and `compute`; export with
  `export_graph`; turn tables, `Result` and `grids()` into JSON. Errors are reported with
  Curvis's own messages ("needs at least 2 values in each group", "saved by a newer
  version of Curvis", "damaged").
- **Page:** TypeScript with a small UI library (Svelte or plain TS; decided in Phase 1),
  styled after Curvis's `docs/DESIGN.md` (light and dark from the system setting, same
  wording style). No editing controls anywhere.
- **Work order after opening:** outline and first table first, then analyses, then
  graphs in the order shown, so the page is useful before everything is computed.

## 4. What the viewer shows

**Navigation.** A sidebar lists the project's tables; under each, its analyses and graphs
(names as in Curvis). Project name and the Curvis version that saved it are shown at the top.

**Data table.** Read-only, virtualised grid (smooth with 1,000,000 cells). Column headers
show name, unit and role badge (X, Y, Error, Time, Event, Text); replicate groups and
category groups as header bands, as in Curvis; calculated columns with the ƒ mark and
tinted background; excluded values greyed and struck through; missing values empty.
Cells can be selected and copied as text (viewing, not editing).

**Analysis results.** For each analysis: the exact method name, the one-line plain-language
reading, warnings, notes, then the result tables from `grids()` (values with 4 significant
digits, stars column after P values, full precision on hover) and the footnote
"* P < 0.05, ** P < 0.01, *** P < 0.001". A P value display choice (P < 0.001, P < 0.0001,
exact) like Curvis's setting, default P < 0.001. An analysis that cannot run shows Curvis's
message instead of results. Each result section can be copied as a table.

**Graphs.** Drawn as SVG by Curvis's Matplotlib renderer at the graph's page size, so what
you see is what you download. Notes (e.g. "2 values at or below 0 cannot be shown on a log
axis") are shown below the graph. Buttons:

- **Download:** PNG (150, 300 or 600 dpi; default 300), SVG, PDF. File name from the graph
  name. Produced by `export_graph`, identical to Curvis's export.
- **Copy:** copies a 300 dpi PNG with the asynchronous Clipboard API (`ClipboardItem`,
  supported by current Chrome, Edge, Safari and Firefox). Where copying is blocked, the
  button explains why and offers the download instead.

## 5. Phases

One phase per pull request. Each ends with lint, types and tests passing.

### Phase 0: Feasibility spike (go / no-go)

- Minimal page and worker: load Pyodide, install the pinned Curvis wheel, open the 22
  sample projects from `curvis/tests/data/projects`, run all analyses, export all graphs.
- Run Curvis's validation suite (`tests/validation`, R fixtures, `TOLERANCES.md`) inside
  Pyodide under Node, unchanged.
- Measure download size, cold and warm start, time to open each sample.
- **Accept when:** every validation test passes at Curvis's tolerances, results and graph
  SVGs match desktop output for all samples, and timings are written down. If a
  validation test fails, stop and report the difference; no tolerance is loosened.

### Phase 1: App shell and opening files

- Vite + TypeScript project, worker protocol, CI (lint, types, tests), GitHub Pages
  deployment.
- Open by button, drag and drop, and `?url=` for a public link; clear errors for damaged
  files, non-Curvis files and newer formats.
- Sidebar outline; loading progress per item.
- **Accept when:** all sample projects open and list their contents; errors show the right
  messages; Playwright tests cover open and errors.

### Phase 2: Data tables

- Virtualised read-only grid with headers, roles, units, groups, calculated and excluded
  marks; select and copy as text.
- **Accept when:** the samples look like Curvis (screenshots compared with the desktop
  mockups); a 1,000,000-cell table scrolls smoothly; nothing can be edited.

### Phase 3: Analysis results

- Results view from `grids()` JSON; P display choice; errors for analyses that cannot run.
- **Accept when:** for every sample, the shown text equals Curvis's `grids()` text from
  desktop Python (golden files generated in CI by running the pinned Curvis natively).

### Phase 4: Graphs, download and copy

- SVG display with the chart fonts served by the page; notes; Download (PNG, SVG, PDF)
  and Copy (PNG).
- **Accept when:** every sample graph renders; downloads are byte-identical to native
  `export_graph` output where the format is deterministic (SVG), and match visually for
  PNG and PDF; copy works in Chromium, Firefox and WebKit (Playwright).

### Phase 5: Speed and polish

- Service worker cache, on-demand packages, keyboard navigation, light and dark themes,
  accessibility pass, a "file stays on your computer" note.
- **Accept when:** targets below are met and recorded in CI.

| Target (broadband, mid-range laptop) | Goal |
| --- | --- |
| First visit, runtime ready | < 15 s |
| Later visits, runtime ready | < 3 s |
| Open a 10 MB project, first table visible | < 2 s after runtime ready |
| Typical analysis result | < 0.5 s |
| Graph drawn | < 1 s |

### Phase 6: Release

- README with usage, supported Curvis versions (format 1 up to the pinned one), licence
  and credits; a Curvis version bump procedure (update pin, run all tests and golden
  files).

## 6. Proposed repository layout

```
curvisviewer/
  web/            TypeScript app (Vite): views, worker client, styles
  py/curvis_viewer/   Python adapter that runs in Pyodide
  tests/
    py/           adapter tests (native Python and Pyodide under Node)
    e2e/          Playwright tests with the Curvis sample projects
    golden/       expected results and SVGs, generated from the pinned Curvis in CI
  scripts/        build the Curvis wheel at the pinned tag, generate golden files
  docs/PLAN.md    this plan
```

## 7. Open questions

1. **Licence.** Curvis is GPL-3.0-only and this repo is GPL-2.0. Running Curvis's code in
   the viewer means the viewer must be GPL-3.0 (GPL-2.0-only and GPL-3.0 are not
   compatible). OK to switch this repo to GPL-3.0?
2. **Approach.** OK to go with Pyodide (section 2), starting with the Phase 0 spike?
3. **Hosting.** GitHub Pages from this repo, or somewhere else?
4. **Curvis version.** Pin Curvis 1.4.0 (format 22) to start?
5. **Opening by link (`?url=`).** Wanted? It only works for files served with CORS
   (e.g. GitHub raw links, Zenodo).
