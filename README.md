# papertrade-liquidations

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-0a8f5b?style=flat-square)](LICENSE)
[![HyperEVM](https://img.shields.io/badge/HyperEVM-chain_999-0a8f5b?style=flat-square)](https://papertrade.xyz)
[![MCP](https://img.shields.io/badge/MCP-streamable_HTTP-0a8f5b?style=flat-square)](https://papertrade-liquidations.pages.dev/docs/mcp)
[![Unofficial](https://img.shields.io/badge/community-unofficial-lightgrey?style=flat-square)](#the-papertrade-toolkit)

[Live site](https://papertrade-liquidations.pages.dev) · [Docs](https://papertrade-liquidations.pages.dev/docs/) · [MCP](#mcp-server-and-connectors) · [Issues](https://github.com/nirholas/papertrade-liquidations/issues) · [Discussions](https://github.com/nirholas/papertrade-liquidations/discussions) · [Papertrade](https://papertrade.xyz) · [Toolkit](#the-papertrade-toolkit)

papertrade-liquidations is an unofficial liquidation map, heatmap and closest-to-bust monitor, with a JSON API and a read-only MCP server, for [Papertrade](https://papertrade.xyz), the fully on-chain 1000x synthetic perps exchange on Hyperliquid's HyperEVM. The positions it tracks are real margined positions, not paper trades.

> Unofficial, not affiliated with Papertrade, high leverage can lose your whole margin. This app is read-only: it never asks you to connect a wallet or sign anything.

At 1000x a 0.05% move busts a position, so where positions would bust is the most useful signal on the exchange. This app follows the largest open positions, recomputes every bust price with the verified [papertrade-sdk](https://github.com/nirholas/papertrade-sdk) formula, and shows where liquidations cluster, who is closest to bust, and which busts just happened.

![Liquidation map for BTC in dark mode: candles with a bar histogram of long busts below the mark and short busts above it, a cascade card and a liquidation feed](docs/screenshot.png)

The screenshot shows the BTC liquidation map. Candles sit on the left, solid bars on the right edge show bust notional per price bucket (red below the mark for longs, blue above for shorts), hollow bars show the whole-protocol map, and dotted lines mark the cascade move.

## Features

- **Liquidation map** for BTC and ETH: Hyperliquid candles (1m, 5m, 15m, 1h), a side histogram of notional at risk per price bucket, a live mark line, and a bucket-size control with presets and an automatic size. Updates every few seconds, paused while the tab is hidden.
- **Closest to bust** table sorted by distance to bust: side, leverage, margin, notional, entry, bust, distance in % and $, and a link to the wallet in [papertrade-explorer](https://papertrade-explorer.pages.dev). Rows change colour and flash when they cross the 1%, 0.25% and 0.05% thresholds.
- **Liquidation feed** with a session tally (count and notional). A bust is detected three ways: a followed position disappears while the price crossed its bust, the wallet stream reports `liquidated`, or the trade history shows `Liquidated`. Each entry says which source confirmed it. Optional sound, off by default.
- **Cascade** card: notional that would bust if price moved X% (slider, 0.02% to 5%), in both directions, for the followed wallets and protocol-wide, with a curve.
- **Diagnostics**: every bust price is recomputed with the SDK's `liquidationPriceRaw` and compared with the API value. The panel shows the mismatch count (0 across all recorded and live positions), coverage of protocol notional, connection state and data freshness.
- **HTTP API**: `GET /api/heatmap` (see [openapi.json](site/public/openapi.json)).
- **MCP server** at `/mcp` with five read-only tools, so any AI client can query the map.
- **Docs** at [/docs/](https://papertrade-liquidations.pages.dev/docs/) with search, markdown twins, `llms.txt` and `llms-full.txt`.
- **Embeddable**: add `?embed=1` for just the product. Opens as a window in [Papertrade OS](https://papertrade-os.pages.dev/?open=liquidations).

## MCP server and connectors

Endpoint: `https://papertrade-liquidations.pages.dev/mcp` (Streamable HTTP, stateless, no auth). Every tool is read-only: nothing signs, sends or trades.

| Tool | Returns |
| --- | --- |
| `get_bust_map` | Bust notional per price bucket for BTC or ETH, coverage and an optional cascade |
| `get_closest_to_bust` | Positions ranked by distance to bust |
| `get_bust_cluster_summary` | Largest clusters of bust prices on each side of the mark |
| `get_wallet_distance_to_bust` | One wallet's positions and distance to bust |
| `get_protocol_liquidation_map` | The API's protocol-wide map, regroupable by bucket size |

```sh
claude mcp add --transport http papertrade-liquidations https://papertrade-liquidations.pages.dev/mcp
codex mcp add papertrade-liquidations --url https://papertrade-liquidations.pages.dev/mcp
gemini mcp add --transport http papertrade-liquidations https://papertrade-liquidations.pages.dev/mcp
```

Cursor, VS Code, Claude Desktop, ChatGPT, Windsurf, Zed, Cline, Goose, Continue and the Claude and OpenAI APIs are covered in [Connect your AI](https://papertrade-liquidations.pages.dev/docs/connect). Agents can also start from [`llms.txt`](https://papertrade-liquidations.pages.dev/llms.txt), the [server card](https://papertrade-liquidations.pages.dev/.well-known/mcp/server-card.json) or the [agent card](https://papertrade-liquidations.pages.dev/.well-known/agent-card.json). `server.json` describes the server for the MCP registry.

## Quick start

```sh
npm install           # needs Node ^22.20.0 || >=24.5.0; papertrade-sdk comes from GitHub (not on npm)
cp .dev.vars.example site/.dev.vars
npm run dev:site      # http://localhost:8794
npm test
npm run typecheck
```

## Architecture

- `src/` is pure TypeScript shared by the browser and the Pages Function: `positions` (bust recompute and check), `buckets`, `cascade`, `detect` (liquidation detection, price tape, history resolution), `heatmap`, `collect`, `snapshots`, `limiter`, `format`.
- `src/ui/` is the browser layer: `tracker` (wallet streams), `chart` (lightweight-charts with a custom series primitive for the histogram), `table`, `feed`.
- `site/app.ts` wires them together and is bundled by esbuild to `site/public/app.js`.
- `site/functions/mcp.ts` is the MCP endpoint, with protocol plumbing in `site/functions/_lib/mcp.ts` and the tools in `_lib/tools.ts`. `_lib/heatmap-core.ts` is the loader shared with `/api/heatmap`.
- `docs/*.md` is the documentation source, rendered by `scripts/build-docs.mjs`. `scripts/build-discovery.ts` generates the `.well-known` files from the tool registry.
- `site/functions/api/heatmap.ts` is the Pages Function (Cache API, 10 s). `site/functions/api/papertrade/[[path]].ts` is the same-origin proxy, because the Papertrade API sends no CORS headers on its REST routes.

### Data source

Positions come from the wallets with the most open notional (leaderboard sorted by `currentOpenNotional`), read through the SDK's wallet stream. The top 100 wallets cover roughly three quarters of protocol notional; the diagnostics panel shows the exact coverage against the API's protocol-wide liquidation map, which is drawn as an outline.

The `/state/user/live` endpoint allows only about 10 to 12 new connections per minute per IP and answers 429 beyond that. The browser therefore keeps 6 persistent streams, refreshes the other followed wallets in a rotating sweep, spaces connection starts, and honours `retry-after`. The Pages Function refreshes a few wallets per call and caches per-wallet snapshots, so a full picture builds up over a few calls; the `freshness` field reports snapshot age.

## Environment variables

| Name | Default | Purpose |
| --- | --- | --- |
| `PAPERTRADE_API_URL` | `https://exchange.papertrade.xyz` | Upstream API |
| `HEATMAP_MAX_WALLETS` | `44` | Max wallets per `/api/heatmap` and MCP call. Free plan allows 50 subrequests per call; raise to 100 on a paid plan |
| `WALLET_STREAM_TIMEOUT_MS` | `8000` | Wait for one wallet stream before using its cached snapshot |

All are optional. See `.dev.vars.example`.

## Deploy

```sh
npm run build:site && cd site && npx wrangler pages deploy
```

## The Papertrade toolkit

Ten open-source building blocks for [Papertrade](https://papertrade.xyz), the fully on-chain 1000x perps exchange on Hyperliquid HyperEVM. Use them together or on their own.

| Project | What it does |
|---|---|
| [papertrade-ai](https://github.com/nirholas/papertrade-ai) | MCP server and CLI: trade Papertrade from Claude, ChatGPT, Cursor and any MCP client |
| [papertrade-sdk](https://github.com/nirholas/papertrade-sdk) | Typed API client, live account stream, EIP-712 signing and verified settlement math. |
| [papertrade-terminal](https://github.com/nirholas/papertrade-terminal) | Non-custodial web trading terminal with charts, order ticket, funding and swaps. |
| [papertrade-analytics](https://github.com/nirholas/papertrade-analytics) | DefiLlama-style dashboard and JSON API: TVL, volume, OI, PAPER economics. |
| [papertrade-explorer](https://github.com/nirholas/papertrade-explorer) | Linkable wallet pages, decoded transactions and a live leaderboard. |
| **papertrade-liquidations** (this repo) | Liquidation map and closest-to-bust feed, recomputed with the verified formula. |
| [papertrade-yield](https://github.com/nirholas/papertrade-yield) | PAPER staking dashboard with realized USDC yield and wallet-signed actions. |
| [papertrade-alerts](https://github.com/nirholas/papertrade-alerts) | Know before the liquidation: Telegram, Discord and webhook alerts. |
| [papertrade-copytrade](https://github.com/nirholas/papertrade-copytrade) | Guard-railed copy-trading CLI. Dry run by default. |
| [papertrade-x402](https://github.com/nirholas/papertrade-x402) | Pay-per-call intelligence API for AI agents, paid in USDC on Solana or Base. |

## FAQ

### Is papertrade-liquidations official?

No. It is an unofficial tool built on Papertrade's public API and is not affiliated with Papertrade.

### Can it trade, or can an AI agent trade with it?

No. The app never asks for a wallet connection or a key, and all five MCP tools (`get_bust_map`, `get_closest_to_bust`, `get_bust_cluster_summary`, `get_wallet_distance_to_bust`, `get_protocol_liquidation_map`) are read-only.

### How do you know the bust prices are right?

Each bust price is recomputed with `liquidationPriceRaw` from [papertrade-sdk](https://github.com/nirholas/papertrade-sdk) and compared with the API's own value. The diagnostics panel and `diagnostics.mismatches` in the API response count any differences.

### Why do the totals differ from the protocol total?

Positions come from the wallets with the most open notional (the top 100 cover roughly three quarters of protocol notional), so the map is an estimate of the whole protocol. The coverage figure shows the exact share, and `get_protocol_liquidation_map` returns the API's protocol-wide map.

### How fresh is the data?

`/api/heatmap` is cached for 10 seconds. Per-wallet positions can be older on the server when Papertrade's wallet stream is rate limited (it allows about 10 to 12 new connections per minute per IP), and the `freshness` field reports the age. The browser app keeps live streams open for the top wallets.

### What does `warming_up` mean?

No wallet snapshots are cached in that region yet and the live stream was rate limited. Retry after a minute.

### Which markets and chain?

BTC and ETH perps on HyperEVM (chain 999).

### Does it need an API key?

No. All environment variables are optional (`PAPERTRADE_API_URL`, `HEATMAP_MAX_WALLETS`, `WALLET_STREAM_TIMEOUT_MS`).

### How do I get the data as JSON?

`GET /api/heatmap` on the live site, described by [openapi.json](site/public/openapi.json), or the MCP server at `/mcp`.

## Contributing and support

- Found a bug or want a feature? [Open an issue](https://github.com/nirholas/papertrade-liquidations/issues/new/choose).
- Questions and show-and-tell: [Discussions](https://github.com/nirholas/papertrade-liquidations/discussions).
- Pull requests are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Security reports go through [SECURITY.md](SECURITY.md).
- If this saved you time, a star helps other Papertrade traders and builders find it.

Built by [three.ws](https://three.ws).

## Disclaimer

Unofficial, not affiliated with Papertrade, high leverage can lose your whole margin. Not financial advice. Liquidation figures cover the followed wallets and are an estimate of the whole protocol.

## License

Apache-2.0, 2026, nirholas.

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
