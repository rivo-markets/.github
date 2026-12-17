# RivoMarkets

**The ultimate prediction market terminal.** Real-time data and non-custodial live execution for traders, automated bots, and AI agents across Kalshi, Polymarket, Polymarket US, Gemini, and Hyperliquid.

- Terminal and web app: [rivo.markets](https://rivo.markets)
- REST API docs: [rivo.markets/docs/api](https://rivo.markets/docs/api)
- Remote MCP endpoint: `https://api.rivo.markets/mcp/v2` ([setup guide](https://rivo.markets/prediction-market-mcp))
- Contact: [info@rivo.markets](mailto:info@rivo.markets)

## Open-Source Repositories

| Repository | What it does |
| --- | --- |
| [rivo-markets/prediction-market-mcp](https://github.com/rivo-markets/prediction-market-mcp) | Remote MCP server (`https://api.rivo.markets/mcp/v2`) for Claude, Cursor, ChatGPT, and custom agents. Whale trades, ranked traders, backtests, and paper bots. |
| [rivo-markets/kalshi-trading-bot](https://github.com/rivo-markets/kalshi-trading-bot) | TypeScript and Python starter kit for Kalshi copy bots, 15-minute crypto bots, live sports bots, and SSE trade streams using Rivo `/v2`. |
| [rivo-markets/kalshi-weather-bot](https://github.com/rivo-markets/kalshi-weather-bot) | Kalshi daily high/low and hourly temperature trading starter using National Weather Service (NWS) station observations and Rivo `/v2`. |

## Quick MCP Setup (Claude Code)

```bash
claude mcp add --transport http rivo-markets https://api.rivo.markets/mcp/v2
```

No API key is required to inspect `tools/list`, call the preview tools, or create an account with `sign_up`. Connect with OAuth or pass `Authorization: Bearer rivo_live_...` to unlock all 19 tools.

## Trading Products

- [Kalshi Trading Bot](https://rivo.markets/kalshi-trading-bot): Price-rule bots, copy bots, and series automation.
- [Kalshi Copy Trading Bot](https://rivo.markets/kalshi-copy-trading-bot): Mirror top Kalshi traders inside your own limits.
- [Kalshi Crypto Trading Bot](https://rivo.markets/kalshi-crypto-trading-bot): 15-minute Bitcoin, Ether, and Solana bots on CF Benchmarks prices.
- [Kalshi Weather Trading Bot](https://rivo.markets/kalshi-weather-trading-bot): 24 US cities on live NWS station readings and hourly temperature markets.
- [Kalshi Live Betting Bot](https://rivo.markets/kalshi-live-betting-bot): Automated live sports rules on score, clock, period, and runs.
- [Polymarket Copy Trading](https://rivo.markets/polymarket-copy-trading): Wallet tracking, backtesting, and automated execution.
