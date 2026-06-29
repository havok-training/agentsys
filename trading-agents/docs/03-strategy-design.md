# 03 - Strategy design

Two complementary engines run inside the same pipeline: a **multi-agent LLM
layer** for context-rich, discretionary-style decisions, and **systematic quant
strategies** as baselines and guardrails. They can run independently, but the
intended design uses the quant layer to constrain and sanity-check the agents.

> **Mandate constraint (overrides all of this):** every strategy here is
> **long-only, cash-funded, and spot-only** - no shorting, no margin/leverage,
> no options or other derivatives, and the universe is pre-filtered by the
> Shariah/halal compliance screen (`docs/07`). Strategies that structurally
> require shorting or leverage are excluded, not adapted. The tables below are
> already written to their long-only forms.

## Part A - the multi-agent "firm"

Modeled on the TradingAgents framework (see `docs/02`). Each agent has a defined
role, goal, constraints, and tools. They operate on a **watchlist**, not the
whole market - e.g. a handful of large-cap equities plus the major crypto pairs.

### Roles and flow

| Role | Input | Output | Tools |
|------|-------|--------|-------|
| Fundamentals Analyst | Filings, financials | Fundamental view | Data APIs, code |
| Technical Analyst | Price/volume | Technical view | Indicators, code |
| Sentiment Analyst | Social / forums | Sentiment score | Web/social search |
| News Analyst | Headlines, events | Event view | News APIs |
| Bull Researcher | Analyst reports | Bull thesis | Debate |
| Bear Researcher | Analyst reports | Bear thesis | Debate |
| Trader | Synthesized thesis | Proposal {symbol, side, conviction, rationale} | - |
| Risk Manager | Proposal + mandate | Approve / revise / reject (soft) | Exposure view |
| Reflection | Realized outcome | Lessons -> memory | Audit log |

```
analysts -> (reports) -> bull vs bear debate -> trader proposal
   -> risk-manager review -> [hand off to quant risk gate, docs/04]
   -> after the trade closes: reflection updates memory
```

### Decision contract
The agent layer emits a **structured proposal**, never an order:

```yaml
proposal:
  symbol: BTC/USDT          # or AAPL
  asset_class: crypto       # crypto | equity
  direction: long           # long | short | flat
  conviction: 0.62          # 0..1, drives sizing downstream
  horizon: swing            # intraday | swing | position
  rationale: "..."          # human-readable, logged for audit + reflection
  dissent: "..."            # the losing side of the bull/bear debate, kept on record
```

Conviction maps to size only **after** the quant layer and risk gate have their
say. Low-conviction or high-disagreement proposals get scaled down or dropped.

### Practical notes on the agent layer
- **Cost and latency:** every decision is multiple LLM calls. Cache analyst
  reports, run analysts in parallel, and reserve the heaviest model for the
  trader/risk synthesis. Batch the watchlist rather than streaming tick-by-tick.
- **Determinism:** log prompts, model, and temperature with each decision so a
  backtest is reproducible and a live decision is auditable.
- **Failure modes:** models hallucinate numbers and over-anchor on recent news.
  The quant guardrails (Part B) and the risk gate exist to contain this.

## Part B - systematic quant strategies

These are well-understood baselines. They serve three purposes: a benchmark to
beat, an ensemble partner for the agents, and a guardrail (an agent proposal
that wildly contradicts every systematic signal is a flag, not a green light).

| Strategy | Idea (long-only form) | Typical signal | Notes |
|----------|-----------------------|----------------|-------|
| Trend following | Go long persistent uptrends, else flat | MA crossover, Donchian breakout | Works across crypto + equities; whipsaws in chop |
| Cross-sectional momentum | Buy recent winners; **flat** (not short) the losers | Rank universe by N-period return, hold top decile | Needs a universe; classic long-only equity factor |
| Mean reversion | Buy short-term oversold, sell back to flat | Bollinger / z-score, RSI | Long-only variant; regime-dependent |
| Volatility targeting | Size by risk, not conviction alone | Scale position to a target vol | A sizing overlay more than a standalone alpha |
| ~~Carry (crypto funding)~~ | **Excluded** - requires perps/leverage | - | Violates no-margin/spot-only mandate (`docs/07`) |

The agent overlay and the quant signals combine in the strategy layer
(`docs/01`, layer 4): e.g. the quant signal sets a baseline target and the agent
conviction tilts it within risk-bounded limits, or the agent only trades names
where a quant filter already agrees.

## Asset-class differences that change the design

Crypto and equities are not interchangeable; the same strategy needs different
plumbing for each.

| Dimension | Crypto | Equities (IBKR) |
|-----------|--------|------------------|
| Hours | 24/7, no close | Exchange hours; pre/post limited |
| Leverage / shorts | Not used - spot only, no leverage (mandate) | Not used - cash account, long only (mandate) |
| Settlement | Near-instant | T+1, corporate actions, dividends |
| Min size / tick | Exchange-specific lot/precision | Share lots, tick sizes, odd lots |
| Regulatory | Varies, lighter | PDT rule (<$25k), wash-sale, reg constraints |
| Data | From exchange via CCXT | IBKR + vendors (see `docs/05`) |
| Tail risk | Exchange insolvency, depegs, gaps | Halts, gaps over weekends/news |

Implication: keep one strategy interface, but isolate calendar and
sizing-precision behind asset-class adapters. Do not let an equities assumption
(market closes) leak into the crypto path, or vice versa. (Shorting and leverage
are not in scope at all - they are excluded by the mandate, `docs/07`.)

## Validation discipline (applies to both parts)
- **Walk-forward** out-of-sample testing - never in-sample-only.
- **Realistic costs** - fees, spread, slippage, funding; for thin instruments,
  use an engine with a credible fill model (NautilusTrader).
- **Regime awareness** - report performance separately across bull/bear/chop;
  a strategy that only works in one regime must be sized accordingly.
- **Paper before live** - measure live-data paper results against the backtest
  to quantify decay before any capital is at risk (see `docs/06`).
