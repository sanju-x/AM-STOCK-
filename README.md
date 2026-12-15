# AM Motors · Stock & Trend Analysis dashboard

A one-page website (`index.html`) with 7 pages: Forecast & Insights, Model · Variant · Colour, Stock, IBND, WS & Retail Target, Pending Bookings and Data. Keys 1–7 switch between them.

## Files

| File | What it does |
|---|---|
| `index.html` | The dashboard: the pages, their code and the data |
| `_worker.js` | Runs on Cloudflare with the site and downloads the reports from Google Drive (same as the PDI Yard site) |
| `_headers` | Turns off caching and keeps the site out of search results |

## Put it on GitHub and Cloudflare

1. In your GitHub repo, replace the files in the root with these four (`index.html`, `_worker.js`, `_headers`, `README.md`). You can upload them on github.com with **Add file → Upload files**, then **Commit changes**.
2. Cloudflare Pages settings: leave the build command empty and set the output directory to `/`. Cloudflare redeploys on each commit.
   - If the project says "disconnected from your Git account", either reconnect it to the repo or keep uploading the folder with **Create new deployment**.

Keep the repo **Private** and the site behind **Cloudflare Access**. The reports hold customer and booking details.

## Refresh from Google Drive

On the **Data** page, **⟳ Refresh from Google Drive** does three things:
1. downloads all 11 reports through `_worker.js`,
2. updates Stock and IBND at once,
3. rebuilds every page in the browser, then reloads with the new data.

The site also checks Drive by itself when it opens and every 30 minutes. The first refresh on a computer downloads the Python engine (about 30 MB) and takes 1–2 minutes. After that a refresh takes about 30–60 seconds.

### Where the reports come from

The site reads your reports folder in Google Drive: https://drive.google.com/drive/folders/1Kkm1ezevWiP_76q5e7vkMp-GjXj9x9lp

For each report it takes the **newest file whose name matches**. So "Today All_26.xlsx" wins over "Today All.xlsx", and "DMS OPENING STOCK DEC…" wins over the NOV file. Each day, drop the new files into the folder; the old ones can stay.

| Report | Name it looks for | Variable to force one file |
|---|---|---|
| Pending bookings | contains "Pending booking" | `FILE_BOOKING` |
| Sales invoices | contains "sales invoice" | `FILE_INVOICE` |
| Current stock | starts "stock_report" | `FILE_STOCK` |
| Today All (Dis, Ind, Plan, Non Oms) | starts "Today All" | `FILE_TODAY_ALL` |
| DMS opening stock | starts "DMS OPENING" | `FILE_DMS_OPEN` |
| IDMS opening stock | starts "IDMS OPENING" | `FILE_IDMS_OPEN` |
| IBND | starts "ibnd_report" | `FILE_IBND` |
| WS & retail target | contains "TARGET" | `FILE_TARGET` |
| Incentive sale | contains "INCENTIVE" | `FILE_INCENTIVE` |
| TVP status | starts "TVP STATUS" / "TVP_STATUS" | `FILE_TVP_STATUS` |
| TVP stock | starts "TVP STOCK" / "TVP_STOCK" | `FILE_TVP_STOCK` |

- **Sharing:** share the **folder** as **Anyone with the link → Viewer**. The other way is to set the secret `GOOGLE_SERVICE_ACCOUNT` in Cloudflare and share the folder with the service account's email (the same key as the PDI site works).
- **If the folder can't be read:** the site falls back to the last known file of each report.
- **To force a particular file:** in Cloudflare go to Pages → **Settings → Variables and Secrets**, set the variable to the file's Drive link, then deploy again. Use `DRIVE_FOLDER_ID` to point at a different folder.
- **Out-of-date reports:** when a report is behind the month (no dispatches this month in Today All, last month's opening stock, no target sheet for the month, or a daily report not updated for over 4 days), a red box at the top of every page says which one.

The target file needs each month's two sheets, for example `DEC 2026 NEXA` and `DEC 2026 ARENA`.
