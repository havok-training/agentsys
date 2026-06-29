# trading-agents

> Design and research blueprint for a multi-agent trading system spanning
> crypto (exchange APIs) and equities (Interactive Brokers / IBKR).

**Status: DESIGN / RESEARCH ONLY.** This repository currently contains no
execution code. It is a vetted blueprint - architecture, recommended tooling,
strategy design, risk controls, and a phased implementation plan - so that
building can start from decisions instead of a blank page.

This folder is self-contained and structured to be lifted out into its own
git repository at any time (see `docs/06-implementation-plan.md`).

---

## What this is

A plan for a system where LLM-powered agents (analysts, researchers, a trader,
and a risk manager) collaborate to make trading decisions, with those decisions
passing through a hard **compliance gate** and a hard **risk gate** before any
order is ever placed, and a comprehensive **dashboard** (Plotly Dash) for
monitoring and control. It targets two asset classes:

- **Crypto** - spot only, via unified exchange APIs.
- **Stocks / ETFs** - long only, cash account, via Interactive Brokers (IBKR).

(No options, no shorting, no margin - see the mandate below.)

## Investment mandate (top rules, above all)

The system is built to a **Shariah / halal compliance mandate**. These rules
override everything - strategy, agent opinion, profit. They are enforced by a
deterministic compliance gate that pre-filters the universe so a prohibited
instrument can never even be proposed. Full detail and the exact thresholds are
in [`docs/07-compliance-mandate.md`](docs/07-compliance-mandate.md).

- **No options / derivatives** (gharar).
- **No short selling** - long or flat only.
- **No margin / leverage** - cash account only (riba).
- **Company debt cap** - interest-bearing debt <= 33% of total tangible assets.
- **Prohibited industries** - finance, lending/loans, conventional insurance,
  leasing, gambling, defense/weapons, alcohol, tobacco, pork, adult, and the
  rest of the standard halal exclusions.
- **Impure income < 5%** of revenue, with **dividend purification** tracked.

Designed to a recognized standard (AAOIFI / Dow Jones Islamic / FTSE / MSCI
Shariah). This is a configurable software screen, **not a fatwa** - a qualified
Shariah board should approve the mandate.

## Read in this order

| Doc | What it covers |
|-----|----------------|
| [`docs/01-architecture.md`](docs/01-architecture.md) | Layered system architecture and data flow |
| [`docs/02-tooling.md`](docs/02-tooling.md) | The recommended libraries, frameworks, and MCP servers ("the best skills and plugins") with comparison tables |
| [`docs/03-strategy-design.md`](docs/03-strategy-design.md) | Multi-agent roles and the concrete trading strategies |
| [`docs/04-risk-and-safety.md`](docs/04-risk-and-safety.md) | Risk controls, position sizing, kill switches, and the realities of real money |
| [`docs/05-data-providers.md`](docs/05-data-providers.md) | Market data sources for crypto and stocks |
| [`docs/06-implementation-plan.md`](docs/06-implementation-plan.md) | Phased roadmap from backtest to paper to (guarded) live |
| [`docs/07-compliance-mandate.md`](docs/07-compliance-mandate.md) | **The investment mandate: Shariah / halal compliance gate (top rules)** |
| [`docs/08-dashboard-ui.md`](docs/08-dashboard-ui.md) | Comprehensive dashboard / UI design (Plotly Dash) |
| [`docs/09-references.md`](docs/09-references.md) | Sources behind every recommendation (researched June 2026) |

Proposed concrete artifacts:
- [`pyproject.toml`](pyproject.toml) - the recommended Python dependency stack (declared, not installed).
- [`config/settings.example.yaml`](config/settings.example.yaml) - example configuration with safe defaults (`mode: paper`, read-only execution).

## The non-negotiables (summary)

1. **The compliance mandate overrides everything.** The Shariah/halal screen is
   a hard gate that pre-filters the universe; no strategy or agent can trade a
   prohibited instrument, short, use margin, or touch options. See `docs/07`.
2. **Paper and backtest first.** Live execution is the last phase, gated behind
   an explicit flag, and starts at trivial size. See `docs/06`.
3. **The risk layer is a hard gate, not a suggestion.** No agent or model gets
   unguarded market access. Every order passes pre-trade checks (max notional,
   exposure caps, daily-loss circuit breaker) before routing. See `docs/04`.
4. **API keys are least-privilege.** Trading permission only - never withdrawal.
   Secrets live in environment / a secret manager, never in the repo.
5. **LLM output is treated as a fallible signal,** not ground truth. Models
   hallucinate; the quantitative guards exist precisely for that reason.

## Important disclaimer

This is engineering documentation, not financial, investment, or trading advice.
Automated trading carries real risk, including total loss of capital. Most retail
algorithmic traders lose money. Backtested performance does not predict live
results. Nothing here guarantees any return. You are responsible for compliance
with the rules of your jurisdiction, your broker, and each exchange.
