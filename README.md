
# Freight Calculator — India (Google Maps distance)

A simple, single‑file web app that calculates freight costs for Indian road transport.

- Distance is auto‑computed using Google Maps Distance Matrix.
- Pricing slabs (per km):
  - 0–300 km → ₹8/km
  - 301–700 km → ₹7/km
  - 701–3000 km → ₹5/km
- Material weight is collected for your records (does not affect price by default).

## Quick Start

1. Enable **Maps JavaScript API** and **Places API** in Google Cloud and create an API key.
2. Open `index.html` and replace `YOUR_GOOGLE_MAPS_API_KEY` in the script tag with your key.
3. Open `index.html` in a browser, type pickup & delivery, then click **Calculate**.

> Note: If you prefer pricing per ton (₹/km/ton) or want a base charge/minimum fare, adjust the logic in `chooseRate`/`updateOutputs` accordingly.

## Deploying to GitHub Pages

1. Create a new repo (e.g., `freight-calculator-india`).
2. Add `index.html` and commit.
3. In repo **Settings → Pages**, set **Source** to `main` and **Branch** to `/(root)` (or `docs/` if you prefer).
4. Wait for the page to publish and share the link.

## License

MIT
