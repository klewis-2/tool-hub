# Tool Hub

A personal PWA launcher for standalone HTML tools.

## Setup

Serve the root directory with any static file server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Open `http://localhost:8000` and install as a PWA from your browser's address bar.

## Tools

- **Card Calculator** — Compare premium credit card annual fees against statement credits to find your net cost.

## Adding Tools

Drop a self-contained HTML file into `tools/` and add a card link in `index.html`.
