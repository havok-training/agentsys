# 04 - Risk and safety

This is the layer that decides whether the system is responsible enough to run.
The intelligence (agents, signals) can be wrong, creative, or hallucinated; this
layer is plain, deterministic, auditable code whose only job is to refuse bad
orders. **No model is ever in this loop.**

## The risk gate: pre-trade checks

Every target order from the strategy layer must pass all of these before the
execution layer ever sees it. A failure rejects or clamps the order and emits an
alert. This sits alongside a **co-equal compliance gate** (the Shariah/halal
mandate, `docs/07`) - both are hard, deterministic, and override the strategy and
agent layers.

| Check | Purpose | Example default |
|-------|---------|-----------------|
| **Compliance mandate** | No options/shorts/margin; eligible-universe only | hard reject (see `docs/07`) |
| Max position size | Cap exposure per instrument | <= 5% of equity per name |
| Max gross / net exposure | Cap deployment (no leverage by mandate) | gross <= 100% (cash, no leverage); net = gross (long-only) |
| Per-order notional cap | Stop fat-finger / runaway orders | <= $X per order |
| Daily loss circuit breaker | Halt trading after a bad day | stop at -2% day P&L |
| Max drawdown halt | Stop the system in a sustained bleed | halt at -10% peak-to-trough |
| Price collar | Reject orders far from last price | reject if > 5% away |
| Stale-data guard | Never trade on frozen feeds | reject if quote age > N s |
| Duplicate-order guard | Idempotency via client order IDs | reject repeats |
| Rate / frequency limit | Cap orders per interval | <= N orders/min |

All thresholds are **config, not code** (see `config/settings.example.yaml`), so
tightening them never requires a code change or redeploy.

## Position sizing

Conviction does not equal size. Size is a risk decision:

- **Fixed fractional** - risk a fixed % of equity per trade (simple, robust).
- **Volatility targeting** - scale position so each holding contributes similar
  risk; smaller positions in volatile names. Strongly recommended as a baseline.
- **Fractional Kelly, capped** - Kelly sizing is theoretically optimal but
  brutal on estimation error; use a fraction (e.g. 1/4 Kelly) with a hard cap.

Never size purely off an LLM's stated confidence - calibrate conviction to
historical hit-rate first, and always clamp to the risk-gate limits.

## Kill switches and failsafes
- **Manual kill switch** - one command/flag that flattens or halts everything.
- **Dead-man's switch** - if the heartbeat stops (process dies, data feed drops),
  cancel resting orders and stop opening new risk automatically.
- **Reconciliation** - on every cycle, compare the system's idea of positions
  against the broker/exchange truth; halt on mismatch.
- **Cancel-on-disconnect** - use the venue's native feature where available
  (IBKR and major exchanges support it) so a crash cannot leave orders live.

## Secrets and API-key hygiene
- **Least privilege:** enable *trading* permissions only. **Never enable
  withdrawal/transfer** on a key the system holds. This single rule prevents the
  worst-case outcome (drained account) even if the system is compromised.
- **Separate keys** for paper vs live, and per environment.
- **Secrets out of the repo:** environment variables or a secret manager; `.env`
  is git-ignored. Rotate on any suspicion.
- **Network controls:** IP allowlists on exchange keys where supported; run the
  IBKR Gateway locally and bind the API to localhost.
- **2FA** on every account; withdrawal address allowlists where the venue offers
  them.

## LLM-specific risks
- **Hallucination:** models invent prices, tickers, and facts. The quant
  guardrails and risk gate are the containment - the agent layer has no keys and
  no direct market access (architecture, layer 3 -> 5 boundary).
- **Prompt injection:** the sentiment/news analysts read untrusted web content.
  Treat anything fetched as hostile - never let fetched text trigger an action
  directly; it can only inform a *proposal* that still passes the gate.
- **Cost runaway:** cap LLM spend per cycle and per day; alert on overshoot.
- **Non-determinism:** log model, prompt, and temperature with every decision.

## Backtest integrity (how backtests lie)
- **Look-ahead bias** - using data not yet available at decision time. Backtrader
  and Backtest-without-care will do this silently; enforce point-in-time data.
- **Survivorship bias** - testing only on symbols that still exist today.
- **Overfitting** - thousands of parameter combos will always yield a great
  in-sample result by chance. Walk-forward, hold out data, prefer fewer params.
- **Unrealistic fills** - ignoring spread, slippage, fees, and funding. For thin
  instruments use a credible fill model (NautilusTrader).

## Regulatory and real-world realities
- This is **not financial advice**, and nothing here implies a profitable
  outcome. Most retail algorithmic traders lose money.
- **Equities:** the US Pattern Day Trader rule restricts <$25k accounts;
  wash-sale rules affect tax; shorting needs locate/borrow.
- **Crypto:** venue insolvency, depegs, and weekend gaps are real tail risks;
  custody on an exchange is custody by a third party.
- **Taxes and records:** keep the audit trail; trading generates taxable events
  in most jurisdictions.
- **Compliance is yours:** follow the rules of your jurisdiction, broker, and
  each exchange.

## The cardinal rule
Start in **paper**, with execution **read-only by default**, and only enable live
trading deliberately, behind an explicit flag, at trivial size. The phased plan
in `docs/06` encodes this so it is not left to discipline in the moment.
