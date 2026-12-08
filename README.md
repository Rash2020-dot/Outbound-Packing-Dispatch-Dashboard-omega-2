# Outbound Packing & Dispatch Dashboard

A browser-based dashboard for processing outbound dispatch Excel workbooks and producing detailed or summary reports.

## Features

- Upload and compare two Excel/CSV workbooks
- Filter and review transfer-order (TO) selections
- Manage saved OMEGA 2 material codes
- Generate BOI entry, supplier, and material reports
- Export reports as Excel workbooks or PDFs
- Print the currently active report sheet

## Run locally

Open `index.html` directly in a modern browser, or serve the folder with a simple HTTP server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the repository's default branch and `/ (root)`.
5. Save and wait for GitHub Pages to publish the site.

## Privacy

The application processes uploaded files in the browser. Uploaded workbook data is not sent to a server by this application.
