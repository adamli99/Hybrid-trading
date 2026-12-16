# Hybrid RSI/EMA Backtest (static web)

Single-file static page (`index.html`) — a JavaScript port of the Python
hybrid RSI/EMA/ADX backtest. No server needed: open it locally or host on
GitHub Pages.

- Inputs: ticker, interval (1m/5m/15m/30m/1h/1d), period in trading days
  (10d, 1w=5, 1m=21, 1y=252), gain/loss stop %.
- Data: Yahoo Finance chart API fetched in the browser via a public CORS
  proxy (GitHub Pages is static-only and cannot run Python/yfinance).
- 200 warmup bars precede the trading window.

## GitHub Pages
1. Create a repo, upload `index.html` (and this README) to the root.
2. Repo Settings -> Pages -> Source: Deploy from a branch -> main / (root).
3. Site appears at https://<username>.github.io/<repo>/
