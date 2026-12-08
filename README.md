# CONMIX Project Reports

One offline HTML page for CONMIX Cost Control. It reads the monthly **Project P / L** and **Cost Report Grand Summary** PDFs, detects each project, and shows:

- **P&L Report** per project (prints A4 portrait), with a variance view against another loaded month
- **Grand Summary** per project (prints A3 landscape): A- Budget Versus Actual with the forecasting and to-date indicators
- **Portfolio** summary and month comparison of all P&L projects (prints A3 landscape, Excel export)
- **Analysis**: profit bridge, VAC Direct vs Indirect, margin erosion and CPI charts
- **P&L vs Grand Summary check** (edit panel): BAC, BCWP / EV, AC, EAC and VAC, total and Direct / Indirect

PDFs are read inside your browser. Nothing is uploaded anywhere. Loaded data is kept in the browser's local storage (key `conmixReports.v1`), or in a local data file you choose.

## Use it

- **Online:** https://abdallahatef92.github.io/P-L---CONMIX---Reports-/
- **Offline:** download `docs/index.html` (or use *Save as* on the site) and open it in Chrome or Edge.

Drop the P&L and Grand Summary PDFs anywhere on the page. Each report is filed under its month (the P&L Data Date, the Grand Summary Cut off Date). A Grand Summary is linked to its P&L by Total EAC and Actual Cost, or by name, and can be relinked by hand.

The download icon saves a copy with the loaded data inside, so you can send it to someone.

## Build

You need Node.js. No packages to install.

```bash
npm run build
```

This writes `docs/index.html`, the single self-contained file (pdf.js, ExcelJS, ECharts and the logo are embedded). For a desktop copy:

```bash
node src/build.js "C:\Users\<you>\Desktop\CONMIX Project Reports.html"
```

| Path | What it is |
|---|---|
| `src/app.html` | The app: layout, PDF parsing, rendering, print and Excel export |
| `src/build.js` | Inlines the libraries and logo into one HTML file and stamps the version |
| `lib/` | pdf.js 3.11.174, ExcelJS 4.4.0, ECharts, CONMIX logo |
| `docs/manifest.webmanifest`, `docs/sw.js`, `docs/icon-*.png` | Makes the site installable and keeps it working offline |
| `docs/index.html` | Built output served by GitHub Pages |

To release: bump `version` in `package.json`, add an entry to `CHANGELOG.md`, run `npm run build`, commit, tag `vX.Y.Z` and push.
