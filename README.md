# pi-extensions

Custom extensions for [pi](https://github.com/earendil-works/pi-mono).

## Extensions

- `firecrawl/` — web tools via the [Firecrawl API](https://firecrawl.dev): search, scrape, map, and crawl.

### firecrawl

Four tools the model can call:

- `firecrawl_search` — search the web, returns results with full page content
- `firecrawl_scrape` — extract any URL as markdown/HTML/structured data (handles JS rendering and anti-bot)
- `firecrawl_map` — discover all URLs on a site (useful before crawling)
- `firecrawl_crawl` — recursively crawl a whole site (async, polls until done)

Defaults to the homelab Firecrawl instance on icarus (`http://100.70.139.73:3002`).
Set `FIRECRAWL_API_KEY`, or run `/firecrawl-key` to save it in `~/.pi/agent/firecrawl-key`.
The API base URL can be overridden with `FIRECRAWL_BASE_URL` / `FIRECRAWL_API_URL`.

## Install

```bash
pi -e ./firecrawl/index.ts
```

Or symlink into `~/.pi/agent/extensions/` (hot-reloadable with `/reload`).
