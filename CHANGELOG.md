# Changelog

The version shows in the app's top bar (next to "CONMIX Project Reports"), with the build date.
To release: bump `version` in `package.json`, run `npm run build`, add an entry here, commit, tag and push.

## 1.0.0 – 2026-12-08
First CONMIX edition.
- **CONMIX branding**: app name "CONMIX Project Reports", CONMIX logo and orange theme, report headers "Company : CONMIX / Department : Cost Control Dep.", new app icons. Amounts in SAR.
- **P&L Report** reads the CONMIX "Project P / L" PDF: the current-month column of the two-month layout, client names that wrap over two lines, and the "Data Date" row (shown as Data Date, filed under its month).
- **Grand Summary** tab (replaces the Executive Summary): reads the "Cost Report Grand Summary" PDF by column position – Cost Code, Package, Preliminary Budget-Rev01, BAC, EAC, VAC, Forecasting Indicator, EV (or BCWP), AC, CV, To Date Indicator – with Direct / Indirect / Sponsorship sections, package groups, VO rows and the Total. Shown as printed, with the yellow / red / black / green indicators.
- Grand Summary is linked to its P&L by Total EAC and Actual Cost (names can differ, e.g. MEKYOUN = Mayan), else by name.
- **P&L vs Grand Summary check**: BAC, BCWP, Actual Cost and EAC (total, Direct and Indirect) and VAC.
- Own browser storage and offline cache (`conmixReports`, `conmix-reports-*`), so it does not mix data with other apps on the same github.io site.
