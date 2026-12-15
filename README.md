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

Each report must be shared in Drive as **Anyone with the link → Viewer**. The other way is to set the secret `GOOGLE_SERVICE_ACCOUNT` in Cloudflare and share the reports with the service account's email, as on the PDI site.

### A report gets a new link (for example each month's DMS / IDMS opening stock)

In Cloudflare go to Pages → **Settings → Variables and Secrets**, add the variable below with the new Drive link as its value, then deploy again.

| Report | Variable |
|---|---|
| Pending bookings | `FILE_BOOKING` |
| Sales invoices | `FILE_INVOICE` |
| Current stock | `FILE_STOCK` |
| Today All (Dis, Ind, Plan, Non Oms) | `FILE_TODAY_ALL` |
| DMS opening stock | `FILE_DMS_OPEN` |
| IDMS opening stock | `FILE_IDMS_OPEN` |
| IBND | `FILE_IBND` |
| WS & retail target | `FILE_TARGET` |
| Incentive sale | `FILE_INCENTIVE` |
| TVP status | `FILE_TVP_STATUS` |
| TVP stock | `FILE_TVP_STOCK` |

The target file needs that month's sheets added, for example `DEC 2026 NEXA` and `DEC 2026 ARENA`.
