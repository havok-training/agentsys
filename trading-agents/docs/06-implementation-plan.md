# 06 - Implementation plan

A phased roadmap from empty repo to (optionally, much later) guarded live
trading. Each phase has an exit criterion - do not advance until it is met. The
ordering is deliberate: **money is only ever at risk in the final phase.**

## Phase 0 - Foundations + compliance mandate
**Goal:** a runnable skeleton with config, secrets, data adapters, and the
mandate enforced from line one.
- Lift this `trading-agents/` folder into its own git repo (see below).
- Set up Python 3.11+, `pyproject.toml` stack, linting, tests, CI.
- Typed config (`pydantic-settings`) + `.env`; the `mode` switch
  (backtest/paper/live), risk limits, and the **compliance mandate** (`docs/07`)
  live here from day one.
- **Instrument rules enforced at the adapter level:** no options, no shorts, no
  margin, spot-only - the system literally cannot express a prohibited order.
- Data adapters: CCXT (crypto) and `ib_async` (IBKR) behind a common interface,
  plus a **fundamentals adapter** (debt, tangible assets, sector) for screening.
- Storage: Parquet + SQLite/DuckDB.

**Exit:** can fetch/store OHLCV for a crypto pair and a stock; config, secrets,
and mandate load cleanly; an attempt to construct a short/margin/option order is
rejected by construction; CI is green.

## Phase 1 - Compliance screen + backtest harness
**Goal:** the eligible universe and trustworthy backtesting before any strategy.
- Build the **compliance screen** (`docs/07`): business-activity exclusions,
  financial ratios (debt <= 33% of tangible assets, etc.), impure-income test ->
  an **eligible universe**. Unit-test the pass/fail logic against known cases.
- Stand up **VectorBT** for fast research and the **walk-forward** framework.
- Wire a realistic cost model (fees, spread, slippage). No funding/borrow costs -
  spot-only, long-only by mandate.
- Golden tests that fail on look-ahead bias and off-by-one bar errors.

**Exit:** the screen produces a documented eligible universe with reasons; a
trivial long-only strategy backtests end-to-end on that universe with realistic
costs and clean walk-forward splits; results are reproducible.

## Phase 2 - Systematic strategies
**Goal:** quant baselines that also act as guardrails for the agents later.
- Implement the `docs/03` baselines (long-only, cash, spot): trend, long-only
  momentum, mean-reversion, vol target - on the eligible universe only.
- Evaluate across regimes (bull/bear/chop), out-of-sample only.
- Establish the benchmark the agent layer must beat.

**Exit:** at least one systematic strategy with documented, out-of-sample,
cost-aware performance and a written regime breakdown.

## Phase 3 - Agent layer
**Goal:** the multi-agent decision engine, evaluated offline.
- Port/fork **TradingAgents** or build the roles on **LangGraph** (`docs/02-03`).
- Emit the structured proposal contract; log model/prompt/temperature.
- Backtest agent decisions on historical data; cache analyst reports; cap LLM
  cost per cycle.

**Exit:** agents produce auditable proposals on the watchlist; their historical
decisions are backtested against the Phase 2 benchmark with costs included.

## Phase 4 - Risk + compliance gate + paper loop
**Goal:** the hard safety layers and a full paper-trading pipeline.
- Implement every pre-trade check, position sizing, kill switch, dead-man's
  switch, and reconciliation from `docs/04`, plus the **pre-trade compliance
  re-check** from `docs/07` (instrument rules + eligible-universe). Plain
  deterministic code, well tested (including the rejection paths).
- Stand up the first read-only **dashboard** panels (`docs/08`) over this loop.
- Run the full pipeline against **paper** endpoints: exchange testnet (crypto)
  and **IBKR paper** account / Alpaca paper (equities). Execution **read-only by
  default**, flipped to paper-order mode explicitly.

**Exit:** orders flow decision -> risk + compliance gate -> paper fill ->
reconciliation; every risk limit and mandate rule is unit-tested and demonstrably
blocks violations; kill switch flattens on command.

## Phase 5 - Paper trading (burn-in)
**Goal:** quantify reality vs backtest before risking a cent.
- Run live-data paper for an extended period (weeks+).
- Measure slippage, decay, and live-vs-backtest divergence; tune cost models.
- Exercise failure drills: feed drop, disconnect, process crash, bad data.

**Exit:** live paper performance is within an acceptable band of the backtest,
failure drills pass, and operations (alerts, dashboards, runbook) are proven.

## Phase 6 - Live, guarded (optional, deliberate)
**Goal:** real money, minimal size, maximum guardrails. Only if Phase 5 earns it.
- Enable live behind an explicit flag; start at **trivial** capital.
- Least-privilege keys (trading only, no withdrawal); tightest risk limits.
- Begin read-only, then enable orders; scale size up only gradually and only on
  evidence. Keep an incident runbook and on-call kill-switch access.

**Exit:** stable, monitored operation at small size with no limit breaches; any
scale-up is a separate, evidence-based decision.

---

## Suggested repo layout (when you split this out)

```
trading-agents/
  pyproject.toml
  README.md
  config/            # settings + risk limits + compliance mandate (no secrets)
  src/trading_agents/
    data/            # CCXT + ib_async + fundamentals adapters, storage
    compliance/      # Shariah/halal screen, eligible universe, purification (docs/07)
    signals/         # indicators, features, ML
    agents/          # analyst/researcher/trader/risk/reflection roles
    strategy/        # portfolio construction, sizing (long-only)
    risk/            # the hard gate, kill switch, reconciliation
    execution/       # broker/exchange routers (paper-first, cash/spot/long-only)
    backtest/        # VectorBT research + walk-forward harness
    observability/   # logging, P&L, alerts
    dashboard/       # Plotly Dash app (docs/08)
    orchestration/   # mode switch, scheduler, event loop
  tests/             # heavy coverage on compliance/, risk/, and backtest/
  notebooks/         # research, kept out of the production path
```

## Splitting into its own repository

This folder is already self-contained. To extract it with history preserved:

```bash
# from the agentsys repo root
git subtree split --prefix=trading-agents -b trading-agents-export
# then push that branch to a new empty repo:
#   git push <new-repo-url> trading-agents-export:main
```

Or simply copy the `trading-agents/` directory into a fresh `git init` repo if
you do not need the commit history. Either way, nothing here depends on the
parent `agentsys` project.

## How model selection maps to the agents
Practical default for the LLM roles (cost vs judgment):
- **Heaviest model** - Trader synthesis and Risk-Manager review (judgment, where
  errors compound).
- **Mid model** - the analysts and bull/bear researchers (parallelizable,
  cacheable).
- **Cheapest model** - mechanical formatting/extraction steps.
Always log which model produced each decision.
