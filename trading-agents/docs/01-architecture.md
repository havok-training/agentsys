# 01 - Architecture

A layered design. Each layer has one responsibility and a clean interface to the
next. The guiding principle: **decisions flow down, and every decision must
survive the risk gate before it becomes an order.**

```
        +-----------------------------+        +-------------------------------+
        | 0. COMPLIANCE SCREEN        |        |   8. Orchestration / Modes    |
        |  Shariah/halal mandate ->   |        |  backtest | paper | live      |
        |  ELIGIBLE UNIVERSE (docs/07)|        +---------------+---------------+
        +--------------+--------------+                        |
                       |  (only compliant instruments)         |
  +------------------+ |  +----------------v----------------+   +-----------------+
  | 7. Observability |<+--|        the decision pipeline     |-->| cross-cutting:  |
  |  + Dashboard/UI  |    |                                  |   | config, secrets,|
  |  (Plotly Dash,   |    |  1. Data  ->  2. Signals/Features|   | audit trail,    |
  |   docs/08)       |    |        \           |             |   | mode switch     |
  +------------------+    |         v          v             |   +-----------------+
                          |  3. Agent layer (LLM roles)      |
                          |         |                        |
                          |         v                        |
                          |  4. Strategy / Portfolio         |
                          |         |                        |
                          |         v                        |
                          |  5. RISK + COMPLIANCE GATE   <===|=== kill switch
                          |     (hard limits + mandate)      |
                          |         |                        |
                          |         v                        |
                          |  6. Execution (long, cash, spot) |
                          +----------------------------------+
```

## The layers

### 0. Compliance / eligibility layer (the mandate)
Runs **before** everything and gates the universe. The Shariah/halal screen
(`docs/07`) - instrument rules (no options/shorts/margin, spot only), business
-activity exclusions, and financial ratios (debt <= 33% of tangible assets, etc.)
- filters all instruments down to an **eligible universe**. The data, signal,
and agent layers only ever see compliant instruments, so a prohibited name can
never enter the funnel. The same screen is re-checked at the gate (layer 5) as
defense in depth. Plain deterministic code, config-driven, no LLM in the loop.

### 1. Data layer
Pulls market data and normalizes it into a common schema (OHLCV bars, trades,
order book, plus account/position state). Adapters isolate vendor quirks:

- **Crypto:** CCXT for REST + CCXT Pro / websockets for streams.
- **Stocks:** `ib_async` (IBKR) for bars/quotes/positions; Alpaca or Polygon for
  broader historical coverage. See `docs/05-data-providers.md`.

Storage starts simple (Parquet files + SQLite) and graduates to a time-series DB
(TimescaleDB / DuckDB) when volume demands it. Keep raw and derived data
separate so you can recompute features without re-fetching.

### 2. Signal / feature layer
Turns normalized data into features: technical indicators (`pandas-ta` or
TA-Lib), regime detection (HMM / changepoint), and optional ML signals
(LightGBM). Features must be **point-in-time correct** - computed only from data
available at that timestamp - or backtests will lie.

### 3. Agent layer (the "trading agents")
LLM-powered agents in specialized roles that debate and produce a *proposed*
decision with a rationale. This mirrors the TradingAgents research framework
(see `docs/02` and `docs/03`):

```
  Analysts (fundamental, technical, sentiment, news)
        |  each writes a findings report
        v
  Researchers: Bull vs Bear  --(structured debate)-->  synthesized thesis
        |
        v
  Trader agent  -->  proposes {symbol, direction, conviction, rationale}
        |
        v
  Risk-manager agent  -->  reviews proposal against mandate (soft check)
        |
        v
  Reflection agent  -->  logs outcome vs decision for later learning
```

Critical boundary: **the agent layer outputs a proposal, never an order.** It has
no API keys and no market access. Its output is structured data that the layers
below validate, size, and may veto.

### 4. Strategy / portfolio layer
Combines agent proposals with systematic quant signals into *target positions*.
This is where conviction becomes size: portfolio construction, position sizing
(volatility targeting, fractional-Kelly capped), and netting against current
holdings to produce the delta to trade. Quant baselines (trend, mean-reversion,
momentum) also live here and can run with or without the agent overlay.

### 5. Risk + compliance gate (hard limits) - the most important layer
A deterministic, non-LLM checkpoint that every target order must pass:

- **Compliance re-check** - instrument is still in the eligible universe; order
  is long (not short), cash (not margin), and not an option/derivative (`docs/07`).
- Max position size and max gross / net exposure.
- Per-order notional cap.
- Daily-loss circuit breaker and max-drawdown halt.
- Sanity checks (price collars, stale-data guard, duplicate-order guard).
- Global kill switch and dead-man's switch.

If any check fails, the order is rejected or clamped and the event is logged and
alerted. This layer is plain, auditable code - no model in the loop. See
`docs/04-risk-and-safety.md` and `docs/07-compliance-mandate.md`.

### 6. Execution layer
Routes approved orders to the venue and reconciles fills back into position
state. Idempotent order submission (client order IDs), retry/timeout handling,
and partial-fill logic. Adapters:

- **Crypto:** CCXT `create_order` (start on exchange testnet).
- **Stocks:** `ib_async` against IB Gateway / TWS **paper** account, or a
  NautilusTrader execution adapter if using that engine end-to-end.

### 7. Observability + dashboard
Structured logging, live P&L and exposure tracking, an audit trail of every
decision -> order -> fill, and alerting (Telegram / Discord / email) on fills,
limit breaches, and errors. You cannot operate what you cannot see. The
comprehensive **Plotly Dash dashboard** (`docs/08`) is the human window onto all
of this - positions, agent decisions, compliance/screening status, risk limits,
and guarded controls (kill switch). It is a read-mostly client: every control
action flows back through the risk + compliance gate, never around it.

### 8. Orchestration and modes
One codebase, three modes selected by config:

- **backtest** - replay historical data through layers 1-5 with a simulated
  fill model; no real venue.
- **paper** - live data, real venue *paper* endpoints, full pipeline.
- **live** - real money; only reachable behind an explicit flag plus the risk
  gate. See the phased rollout in `docs/06`.

## Cross-cutting concerns
- **Config and secrets:** typed config (`pydantic-settings`) + `.env` / secret
  manager. The mode switch and all risk limits are config, not code edits.
- **Audit trail:** append-only record of every decision and order for debugging,
  compliance, and the reflection agent's learning loop.
- **Determinism in backtest:** fixed seeds, frozen clocks, no look-ahead.

## Why this shape
Separating *decision* (layers 3-4) from *authorization* (layer 5) from
*action* (layer 6) is what makes an LLM-driven trader safe enough to consider
running. The intelligence can be creative; the gate cannot. That division is the
single most important architectural choice in the system.
