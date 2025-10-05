# OHLCV Viewer (GitHub Pages)

Simple static site that plots a CSV **OHLCV** file using **TradingView Lightweight Charts**.  
No backend needed — works on GitHub Pages or any static host.

## Quick start

1. Clone your repo and copy these files to the root:
   ```bash
   git clone git@github.com:hanw/ohlcv-viewer.git
   cd ohlcv-viewer
   # copy everything from this folder into the repo, then:
   git add .
   git commit -m "Add OHLCV viewer"
   git push
   ```

2. Enable **GitHub Pages**:
   - Go to **Settings → Pages**.
   - Set **Source** to `Deploy from a branch`.
   - Choose the `main` branch and `/ (root)` (or `/docs` if you move files there).
   - Save — your site will be published at `https://<your-username>.github.io/ohlcv-viewer/`.

   > Optional: use the included GitHub Actions workflow for automatic deploys via Pages.

3. Open the site. Use **Choose/Drop CSV** or **Load sample** to view data.

## CSV format

- **Required columns** (case-insensitive): `time, open, high, low, close`
- **Optional**: `volume`
- Time accepted as:
  - `YYYY-MM-DD` (interpreted as daily)
  - ISO datetime (e.g., `2024-06-03T09:30:00Z`)
  - UNIX **seconds** (10 digits) or **milliseconds** (13 digits)

### Example
```
time,open,high,low,close,volume
2024-01-02,100,105,99,103,12000
2024-01-03,103,108,101,107,15000
```

## Hosting notes

- This project uses the official open-source **Lightweight Charts** (MIT) CDN.
- If you need the **full TradingView Charting Library** (Advanced Charts with indicators/draw tools), you’ll need access from TradingView and a **datafeed**. This app intentionally keeps to the open-source lib for GitHub Pages simplicity.

## Local testing

Just open `index.html` in a browser, or serve locally:
```bash
python3 -m http.server 3000
# open http://localhost:3000
```

## License
MIT
