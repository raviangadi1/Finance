# Finly — Personal Finance Dashboard

A free, privacy-first transaction dashboard that runs entirely in your browser.  
No login. No API key. No data ever leaves your device.

🔗 **Live app:** `https://YOUR-USERNAME.github.io/finly`

---

## Features

- Upload any bank CSV export or paste transactions directly
- Auto-categorizes spending (Food, Transport, Shopping, Bills, etc.)
- KPIs: total income, expenses, net balance, savings rate
- Charts: spending by category, expense split, daily trend
- Smart insights generated from your data
- Filterable transactions table
- Works offline once loaded

## How to use

1. Export a CSV from your bank (Statements → Download → CSV)
2. Open the app and drop the file in
3. Hit **Analyze →** — results appear instantly

## Supported formats

Any CSV with columns for **date**, **description**, and **amount**.  
Works with Chase, Bank of America, Wells Fargo, Citi, and most banks worldwide.

## Tech stack

- Pure HTML + CSS + JavaScript — single file, no build step
- [Chart.js](https://chartjs.org) for charts
- [PapaParse](https://papaparse.com) for CSV parsing
- Hosted on GitHub Pages

## Deploy your own

```bash
git clone https://github.com/YOUR-USERNAME/finly
cd finly
# open index.html in browser to run locally
```

To deploy: push to GitHub and enable Pages (see below).

---

MIT License
