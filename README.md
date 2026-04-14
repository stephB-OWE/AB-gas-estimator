# AB Gas Volume Estimator

A lightweight, browser-based tool for estimating annual natural gas volumes for Alberta commercial customers. Built for internal use by energy brokers submitting contracts to NRG / Direct Energy.

---

## What it does

Enter GJ volumes from one to three months of customer invoices and the tool extrapolates the full 12-month estimated annual volume using Alberta seasonal heat load factors. The resulting **Est. Annual Volume** is the number used as the Contract Quantity on NRG submissions.

Key features:

- Live calculation as you type — no submit button needed
- Flags whether a required winter month (Nov–Feb) has been entered
- Customer name field that carries through to the exported filename
- One-click **Export to Excel** that produces a formatted `.xlsx` file matching the original NRG estimator layout, including a monthly bar chart
- No backend, no login, no installation — runs entirely in the browser

---

## How to use it

1. Open the page in any modern browser
2. Enter the customer name (optional, used for the filename)
3. Type GJ volumes from recent invoices into the yellow input fields — at minimum one winter month (Nov, Dec, Jan, or Feb)
4. The **Est. Annual Volume** updates instantly
5. Click **Export to Excel** to download a formatted `.xlsx` file ready to save per customer and attach to the contract submission

---

## Alberta heat load factors

The tool uses the following fixed monthly heat load weights, sourced from the NRG Alberta Gas Volume Estimator:

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| 0.13 | 0.12 | 0.11 | 0.08 | 0.06 | 0.05 | 0.04 | 0.04 | 0.06 | 0.08 | 0.11 | 0.12 |

**Calculation logic:**

```
Base annual rate = Sum of entered invoice volumes / Sum of heat load weights for those months
Estimated month  = Base annual rate × that month's heat load factor
Est. Annual Volume = Sum of all 12 estimated months
```

Months where an invoice volume is entered are used as-is; all other months are extrapolated from the base rate.

---

## Excel export format

The exported `.xlsx` file includes:

- Title and customer name header
- Instructions matching the original NRG template
- Four columns: Month / Enter Volume (yellow) / AB Heat Load / Estimated Volume (green)
- Sum of invoices and Est. Annual Volume summary rows
- A monthly bar chart of estimated GJ volumes positioned to the right of the data

The file is designed to be saved per customer and submitted alongside the contract.

---

## Hosting

This is a single static HTML file (`AB_Gas_Estimator.html`) with no server-side dependencies. To host it:

1. Place `AB_Gas_Estimator.html` on any web server
2. Point a URL or subdirectory at it (e.g. `tools.yourcompany.com/gas-estimator`)
3. Share the URL with your team — nothing to install, no accounts required

For GitHub Pages specifically:

1. Push `AB_Gas_Estimator.html` to the root of your repository as `index.html`
2. Go to **Settings → Pages** and set the source to the `main` branch, root folder
3. GitHub will publish it at `https://yourusername.github.io/your-repo-name`

---

## Contract submission reminders

- Must use at least **one winter month** (Nov–Feb) for an accurate estimate
- Summer-only data will produce less reliable annual projections
- Minor GJ discrepancies (e.g. 200 vs 210 GJ) are generally accepted by NRG back office; significant ones will be flagged
- The 13-digit site ID is required separately — this tool estimates volume only
- Save and attach the exported Excel file to each contract submission

---

## Files

| File | Description |
|------|-------------|
| `AB_Gas_Estimator.html` | The full tool — open this in a browser or host it as `index.html` |
| `README.md` | This file |

---


