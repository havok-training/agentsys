# 05 - Data providers

Data quality sets the ceiling on everything above it. Two distinct problems:
crypto data (solved well by exchange APIs via CCXT) and equities data (a vendor
decision with real trade-offs). Researched June 2026 - verify pricing and free
tiers against official docs before committing, they change often.

## Crypto

For crypto, your **exchange via CCXT is also your primary data source** - OHLCV,
order book, and trades come straight from the venue you trade on, which keeps
backtest and live data consistent. Supplement with market-wide aggregators when
you need breadth or metadata:

| Source | Use | Notes |
|--------|-----|-------|
| **CCXT** (exchange) | Primary OHLCV / book / trades | Same feed you execute on; free |
| **CoinGecko** | Broad market data, metadata | Generous coverage; paid tiers for rate limits |
| **CoinMarketCap** | Market data, global metrics, DEX | Added a Pro WebSocket beta in 2026 |
| Kaiko / Amberdata | Institutional-grade history | Paid; for serious depth/quality needs |

## Equities (and multi-asset)

| Provider | Best for | Coverage | Real-time (free) | Free tier | Paid from |
|----------|----------|----------|------------------|-----------|-----------|
| **Alpaca** | Data + brokerage bundle | US stocks, crypto | Yes (with account) | Generous; paper account, minute bars, ~200 req/min | ~$99/mo for SIP |
| **Polygon.io** (now "Massive") | Developer-friendly US data | US stocks, options, fx, crypto | No | Limited / EOD | $29/mo+ (per asset class) |
| **Databento** | Institutional tick data | US equities, futures, options | Yes (commercial-friendly) | Real-time, no credit card | Usage-based |
| **Finnhub** | All-rounder, AI agents | Global stocks, crypto, fx, news | WebSocket on free tier | 60 req/min | $49/mo+ |
| **Twelve Data** | Clean multi-asset time series | 250+ exchanges, all classes | Limited | Small | $8/mo+ |
| **Alpha Vantage** | Quick prototyping, indicators | Global stocks, fx, crypto | 15-min delayed | 25 req/day (tight) | $50/mo+ |
| **Tiingo** | Cheap clean EOD + fundamentals | US-centric | EOD | Modest | Low-cost |
| **EODHD** | Budget global EOD | 70 exchanges, 150k+ tickers | EOD | - | ~$20/mo+ |
| **IBKR** (`ib_async`) | Data bundled with execution | Global, broad | With subscriptions | Account-gated | Market-data fees |
| yfinance | Prototyping ONLY | Broad | Delayed | Free | - (unofficial) |

## Recommendations by stage

- **Prototyping / first notebooks:** Alpha Vantage or Finnhub free tier, or
  yfinance - but treat yfinance as throwaway (unofficial endpoint, no commercial
  use, breaks on rate limits and schema drift).
- **Serious backtesting (US equities):** Alpaca (free with a paper account, 10y
  of minute bars) is the best value starting point; Polygon/Massive or Databento
  when you need tick depth or guaranteed quality.
- **Execution-time data (equities):** prefer the **same source you trade through**
  - IBKR via `ib_async`, or Alpaca if trading there - so live data matches
  backtest assumptions.
- **Crypto everywhere:** CCXT from your execution venue, plus CoinGecko/CMC for
  market-wide context.

## Fundamentals data (for the compliance screen)

The Shariah/halal screen (`docs/07`) needs **balance-sheet and revenue data**,
which price feeds do not provide: interest-bearing debt, total tangible assets
(total assets minus intangibles/goodwill), cash + interest-bearing securities,
accounts receivable, total revenue, interest/impure income, sector/industry
classification, and dividend history (for purification).

| Provider | Fundamentals strength | Notes |
|----------|----------------------|-------|
| **Financial Modeling Prep (FMP)** | Broad fundamentals + ratios | Developer-friendly; good coverage for screening |
| **EODHD** | Global fundamentals, long history | Budget-friendly; 70+ exchanges |
| **Finnhub** | Fundamentals + sector + news | Generous free tier for prototyping |
| **Tiingo** | Clean US fundamentals on paid tiers | Cost-effective |
| **Alpha Vantage** | Company overview / fundamentals | Free but tight rate limits |
| Certified Shariah ETF holdings | Cross-check, not primary | Use to validate your screen against an established index |

Recommendation: pick one fundamentals provider (FMP or EODHD are strong starts),
store snapshots point-in-time, and **cross-check** your computed compliance
status against a certified Shariah index/ETF's holdings during validation.

## Practical guidance
- **Match data to execution.** Backtesting on vendor A and trading on venue B
  introduces silent discrepancies (different timestamps, fills, halts). Where
  possible, backtest on the feed you will execute against.
- **Mind point-in-time correctness.** Use providers that do not silently
  back-adjust history, or store your own snapshots, so features stay free of
  look-ahead bias (see `docs/04`).
- **Each asset class is often a separate subscription.** Polygon/Massive prices
  stocks, options, crypto, etc. as independent plans - budget accordingly.
- **Store what you pull.** Cache raw data to Parquet/DuckDB so you are not
  re-fetching (and re-paying) on every research iteration, and so backtests are
  reproducible.
