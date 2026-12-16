# AGENTS.md - scrapy-proxyhat

Scrapy downloader middleware (`scrapy_proxyhat.ProxyHatMiddleware`) routing requests through ProxyHat.

- Package: `scrapy-proxyhat` (import `scrapy_proxyhat`), Python, source in `src/scrapy_proxyhat/`.
- Gateway: `gate.proxyhat.com` - HTTP proxy on port 8080, SOCKS5 on 1080 (use socks5h:// where the client supports it (Chromium/Playwright/Puppeteer don't — use http://)).
- Session default: rotating unless `PROXYHAT_STICKY` is set.

## Config
Settings `PROXYHAT_API_KEY`, `PROXYHAT_USERNAME`, `PROXYHAT_PASSWORD`, `PROXYHAT_SUBUSER`, `PROXYHAT_COUNTRY/REGION/CITY/STICKY/FILTER` in `settings.py` (per-request: `meta["proxyhat_<setting>"]`).
Username grammar: `<user>-country-<cc>[-region-<r>][-city-<c>][-sid-<hex>-ttl-<dur>]`.

## Traps
- Traffic is counted in decimal bytes (1 GB = 10^9 bytes), not 1024^3.
- `city` only works together with `region` (e.g. `region="california", city="los_angeles"`); this package raises `ValueError` otherwise.
- One sticky `sid` per worker/parallel client: a single sid saturates at about 4-5 parallel tunnels. Use rotating mode (no sid) for bulk work.
- Sub-user auto-pick uses only `lifecycle_status == "active"`; `traffic_limit == 0` on a limited sub-user means no traffic, not unlimited.
- Never print or commit API keys or proxy passwords.

## Develop
```bash
pip install -e ".[dev]"
ruff check src/ tests/ && ruff format --check src/ tests/
pytest -q
```
Do not tag or publish from a feature branch; releases go through the tag-triggered CI workflow.

Docs: <https://docs.proxyhat.com/connecting>
