# Changelog

The version shows in the app's top bar (next to "CONMIX Project Reports"), with the build date.
To release: bump `version` in `package.json`, run `npm run build`, add an entry here, commit, tag and push.

## 1.1.4 – 2026-12-31
- **Saved copy**: the "N of M projects loaded – no new report for …" note and the carry-forward note in Edit projects show only in the tool. The copy you send never shows them.

## 1.1.3 – 2026-12-17
- **Remove one report**: the P&L and GS tags in Edit projects each have a small × that removes only that report (as in the ALSHOROUK app). The other report stays loaded; removing the last one removes the project.

## 1.1.2 – 2026-12-17
- P&L month comparison: the tooltip on Actual Cost (PC), Actual Direct Cost and Actual In-Direct Cost now says "increased" / "decreased" instead of "worse" / "better".

## 1.1.1 – 2026-12-08
- **Carry forward** now opens a picker, like the Google Sheet review: every project with no new report this month is listed with its Data Date and GP, and you choose **Carry** or **Skip** for each. A skipped project stays on offer, so you can carry it later.

## 1.1.0 – 2026-12-08
- **Carry forward**: when a month has fewer projects than the month before (e.g. 5 in September, 4 in October), the app lists the projects with no new report and can copy their last P&L and Grand Summary into the current month – from the notice above the report ("Carry forward from Sep-26") or from Edit projects, where you can tick which ones. Carried projects show a grey month tag (e.g. SEP-26) in the project list and the Portfolio, keep their original Data Date, and count in the month's totals. Uploading a new report for the project replaces the carried copy. The earlier month is not changed.

## 1.0.0 – 2026-12-08
First CONMIX edition.
- **CONMIX branding**: app name "CONMIX Project Reports", CONMIX logo and orange theme, report headers "Company : CONMIX / Department : Cost Control Dep.", new app icons. Amounts in SAR.
- **P&L Report** reads the CONMIX "Project P / L" PDF: the current-month column of the two-month layout, client names that wrap over two lines, and the "Data Date" row (shown as Data Date, filed under its month).
- **Grand Summary** tab (replaces the Executive Summary): reads the "Cost Report Grand Summary" PDF by column position – Cost Code, Package, Preliminary Budget-Rev01, BAC, EAC, VAC, Forecasting Indicator, EV (or BCWP), AC, CV, To Date Indicator – with Direct / Indirect / Sponsorship sections, package groups, VO rows and the Total. Shown as printed, with the yellow / red / black / green indicators.
- Grand Summary is linked to its P&L by Total EAC and Actual Cost (names can differ, e.g. MEKYOUN = Mayan), else by name.
- **P&L vs Grand Summary check**: BAC, BCWP, Actual Cost and EAC (total, Direct and Indirect) and VAC.
- Own browser storage and offline cache (`conmixReports`, `conmix-reports-*`), so it does not mix data with other apps on the same github.io site.
