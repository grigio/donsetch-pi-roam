# DonSeTch Tools

The `donsetch-pi-roam` plugin for Pi Roam. It exposes donsetch's web tools through its local MCP server (`donsetch mcp --supervised`).

## Tools

| Tool | Purpose |
| --- | --- |
| `web_search` | Ranked web search, optionally reading the top results |
| `web_fetch` | Read pages, PDFs, and feeds as Markdown |
| `web_crawl` | Crawl a site into a bounded digest or JSONL dataset |
| `web_screenshot` | Capture a rendered PNG of a URL |

Tool names, descriptions, and schemas are pinned to donsetch v5.7.17 in `tools.ts`. The worker logs a warning when the installed binary reports a different version.

## Requirements

- Pi Roam `^1.10.0`
- Node.js `>=26.15.1`
- donsetch v5.7.17, with Chromium available for screenshots and browser fallback

## Install

Clone the plugin into Pi Roam's plugins directory:

```sh
git clone https://github.com/grigio/donsetch-pi-roam.git \
  ~/.config/pi/plugins/donsetch-pi-roam
```

Install the donsetch binary under `~/.local/share/pi-roam/donsetch` (the `pi-roam-run` sandbox uses its `scripts/install-donsetch.sh`). The plugin resolves it in this order:

1. `DONSETCH_BINARY`
2. `~/.local/share/pi-roam/donsetch/current/donsetch`
3. `~/.local/share/pi-roam/donsetch/v5.7.17/donsetch`
4. `donsetch` on `PATH`

## Configuration

Each conversation gets its own MCP session, started lazily and reused until it has been idle for 30 minutes. At most 4 sessions are kept open.

donsetch runs with a restricted environment: only basic OS, proxy, certificate, browser, locale, XDG, and `DONSETCH_*` / `DONSEEK_*` variables are passed through. Pi's model provider API keys and other unrelated secrets stay out of the child process; `DONSETCH_*` is forwarded so donsetch's own configuration and provider keys still work.

| Variable | Effect |
| --- | --- |
| `DONSETCH_BINARY` | Explicit path to the donsetch executable |
| `DONSETCH_DEBUG` / `DEBUG` | Forward donsetch stderr to the worker log |

Fetched text and donsetch failures are fenced in `<donsetch-data>` tags and marked as untrusted data. Read-only tools may be retried once if the MCP connection drops; `web_crawl` is never retried automatically. In-flight requests send an MCP cancellation on abort or timeout, and malformed MCP responses are rejected without breaking the worker.

## Development

```sh
npm install --ignore-scripts
npm run format
npm run check
```

`npm run check` runs TypeScript, Biome, and `pi-roam plugin check`.

## License

MIT, see [LICENSE](LICENSE).
