# 02 - Tooling: the recommended stack

This is the "best skills and plugins" answer. Recommendations are from research
done June 2026 (sources in `docs/09-references.md`). Language is **Python 3.11+**
- it is the dominant ecosystem for both crypto and IBKR trading, and every
library below is first-class in Python.

## TL;DR - the recommended stack

| Job | Pick | Why |
|-----|------|-----|
| Crypto exchange connectivity | **CCXT** (+ CCXT Pro for websockets) | Unified API across 100+ exchanges; no real competitor |
| IBKR / stocks connectivity | **`ib_async`** | The maintained community successor to `ib_insync`; de-facto Python choice |
| Fast research / parameter sweeps | **VectorBT** | Vectorized, runs a year of bars in milliseconds |
| Production-parity engine (backtest + live) | **NautilusTrader** | Rust core, event-driven, unifies crypto + traditional assets, built-in risk |
| Crypto all-in-one bot (alternative path) | **Freqtrade** | Batteries-included: backtest, hyperopt, live, Telegram control |
| Technical indicators | **pandas-ta** (or TA-Lib for speed) | Hundreds of indicators on DataFrames |
| ML signals (optional) | **LightGBM** + scikit-learn | Fast gradient boosting; strong tabular baseline |
| Multi-agent LLM layer | **TradingAgents** framework (or custom **LangGraph**) | Reference architecture for analyst/researcher/trader/risk roles |
| Dashboard / UI | **Plotly Dash** (+ dash-bootstrap-components, dash-ag-grid) | Comprehensive Python-native control + monitoring app (see `docs/08`) |
| Fundamentals / screening data | **FMP / EODHD / Finnhub** fundamentals | Debt, tangible assets, sector - needed for the Shariah screen (`docs/07`) |
| Config / secrets | **pydantic-settings** + `.env` | Typed config, secrets out of code |

The strategic spine: **research in VectorBT, validate-and-run in NautilusTrader.**
Build alpha fast where iteration is cheap, then move it to an engine whose
backtest fills match live fills.

---

## Crypto connectivity: CCXT

CCXT (CryptoCurrency eXchange Trading) is the unambiguous choice. It abstracts
100+ exchanges (Binance, Bybit, Coinbase, Kraken, OKX, ...) behind one
unified interface for market data, balances, and orders.

- **Open-source CCXT** - REST: OHLCV, tickers, order book, `create_order`.
- **CCXT Pro** - websocket streams for real-time, lower-latency data and fills.

Caveat from practitioners: CCXT normalizes the *shape* of each API, but exchange
quirks remain (Bybit one-way vs hedge position mode, order-type naming, fee
schedules). Always read the exchange-specific notes even when using CCXT.

## IBKR / stocks connectivity: `ib_async`

History matters here. The popular `ib_insync` library was archived in March 2024
when its author passed away. The community forked and now maintains it as
**`ib_async`** (the `ib-api-reloaded/ib_async` project) - this is the library to
use. `pip install ib_async`; it speaks the IBKR binary protocol directly (no
separate `ibapi` install needed) and connects to **IB Gateway** or **TWS**.

Two alternatives to know about:
- **IBKR official "Synchronous Wrapper for TWS API"** (Beta, 2025+) - the one
  path *officially supported* by Interactive Brokers. Worth tracking if vendor
  support matters to you; still maturing.
- **Native `ibapi` (TWS API)** - lower-level, recently migrated to protobuf;
  more code, more control, steeper learning curve.

Recommendation: build on `ib_async` now; keep the execution adapter thin so you
could swap to the official wrapper later without touching strategy code.

## Backtesting and execution engines

| Framework | Model | Strengths | Watch-outs | Best for |
|-----------|-------|-----------|------------|----------|
| **VectorBT** | Vectorized | Extremely fast sweeps; great portfolio analytics | No native live trading; simplified fills; best features in paid Pro ($499) | Research, idea screening, parameter grids |
| **NautilusTrader** | Event-driven (Rust core) | Production parity, realistic fills, built-in risk + OMS, crypto **and** traditional assets, backtest->live in one | Steeper learning curve; smaller community; more setup | Going live; small-cap / thin-fill realism; the strategic target |
| **Backtrader** | Event-driven | Easy, Pythonic, huge docs, live via IBKR/Alpaca/Oanda | No guardrails - runs look-ahead-biased strategies silently; you write all cost/slippage models | Beginners; getting from idea to a first live test quickly |
| **Zipline-Reloaded** | Event-driven | Elegant Pipeline API for cross-sectional equity factor research | Slow on long histories; glacial community pace; equities-only | Academic-style factor research, reproducing papers |
| **Freqtrade** | Crypto bot | All-in-one: backtest, hyperopt, ML (FreqAI), live, Telegram control | Crypto-only | Crypto-only, want a complete bot fast |

Why VectorBT + NautilusTrader as the pair:
- VectorBT's speed makes the research loop cheap - sweep thousands of
  parameter sets in minutes.
- NautilusTrader is the one open-source engine that is simultaneously fast,
  fill-realistic, risk-aware, and able to run **both** crypto and IBKR-style
  instruments with the *same* code from backtest through live. That convergence
  is exactly what a crypto+stocks system needs.
- If you want a single crypto-only product with the least assembly, **Freqtrade**
  is a legitimate shortcut - but it does not cover IBKR equities.

## Indicators and ML
- **pandas-ta** - hundreds of indicators directly on pandas DataFrames; the
  default. **TA-Lib** (C-backed) when you need raw speed.
- **LightGBM** (+ scikit-learn) - the strong, fast baseline for ML signals.
  Mandatory discipline: **walk-forward validation**. Training on the full set and
  testing on a subset is data leakage and will not survive live markets.

## The multi-agent LLM layer

**TradingAgents** (`tauricresearch/tradingagents`, arXiv 2412.20138, AAAI 2025
workshop) is the reference design and a working open-source framework. It
simulates a trading firm with seven roles - Fundamentals / Sentiment / News /
Technical Analysts, a Bull and Bear Researcher who debate, a Trader, and a Risk
Manager - plus a reflective agent. It is explicitly **research software, not
financial advice**, and results vary with the backbone model, temperature, and
data quality.

Two ways to adopt it:
1. **Port / fork TradingAgents** as the agent layer, wiring its decision output
   into this system's strategy + risk layers.
2. **Build custom on LangGraph** (graph-structured multi-agent orchestration)
   if you want tighter control over the roles, tools, and debate protocol.

Either way, the agent layer stays behind the risk gate (see `docs/01`).

## MCP servers ("plugins" for Claude / AI clients)

If you want to drive or inspect this system through Claude or another MCP client,
these community Model Context Protocol servers are the relevant building blocks.
All are third-party - vet them, prefer read-only mode, and paper-trade first.

| MCP server | Scope | Notes |
|------------|-------|-------|
| `mcp-server-ccxt` (doggybee / Nayshins) | Crypto exchanges via CCXT | Market data + (optional) order tools for LLMs |
| `interactive-brokers-mcp` (code-rabi) | IBKR account, quotes, orders | npx-runnable; OAuth or headless; **read-only mode** available |
| `ibkr-mcp` (guramrit-dhillon) | IBKR, 80+ tools | Built-in risk env-vars (`IB_READ_ONLY`, max qty/notional, daily loss limit); `paper`/`live` switch |
| `yfinance-mcp` | Yahoo Finance data | Quick quotes/news; prototyping only (non-commercial data) |
| CoinGecko / CoinMarketCap MCP | Crypto market data | Prices, market metrics; CMC added a streaming beta in 2026 |

Note: Interactive Brokers itself is leaning into MCP (IBKR ran a "Connecting
Claude to IBKR" session in mid-2026), so expect this space to formalize. Treat
any MCP server that can place orders with the same caution as the execution
layer: least-privilege keys, read-only by default, paper first.

## What to deliberately avoid
- **yfinance for anything beyond prototyping** - the underlying Yahoo endpoint is
  unofficial; it breaks on rate limits and schema drift and is not for
  commercial use. Fine for a first notebook, not for a system you fund.
- **Backtesting without realistic fees, slippage, and walk-forward** - the
  single most common reason a "profitable" backtest loses money live.
- **Giving an LLM agent direct API keys** - see the architecture's hard boundary.
