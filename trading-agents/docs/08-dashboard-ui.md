# 08 - Dashboard / UI (Plotly Dash)

A comprehensive, single-page-app-style control and monitoring dashboard built on
**Plotly Dash** (production-grade, customizable, Python-native - keeps the whole
system in one language). It is the human's window into the system: what the
agents decided, what the compliance and risk gates did, what is held, and what
the P&L is - plus the controls that matter, above all the kill switch.

## Design principle: the UI is a client, not a backdoor

The dashboard is **read-mostly**. Every control action (enable/disable a
strategy, flip paper/live, flatten positions, adjust a limit) goes through the
**same risk and compliance gates** as everything else (`docs/04`, `docs/07`) and
is written to the audit trail. The UI never places an order directly and never
holds API keys. This keeps the safety guarantees intact no matter what a user
clicks.

## Stack

| Concern | Choice | Notes |
|---------|--------|-------|
| Web framework | **Dash** (Flask under the hood) | Python callbacks, no JS required |
| Charts | **Plotly** | Candles, equity curves, exposure, drawdown |
| Layout / components | **dash-bootstrap-components** | Responsive grid, tabs, cards, modals |
| Tables | **dash-ag-grid** | Fast sortable/filterable positions & screening grids |
| Live updates | `dcc.Interval` + **background callbacks** (Celery/Redis) | Poll state; offload slow work so the UI stays responsive |
| Backend data | Read from the system's state store / API (read-only) | Same Parquet/DuckDB + a thin read API |
| Auth | Flask-Login / reverse-proxy SSO | Lock down before any live deployment |
| Serving | gunicorn behind nginx | Localhost-only until secured |

For real-time metric panels (latency, fills/min, feed health) you can optionally
embed **Grafana** panels, but the core dashboard is self-contained in Dash.

## Pages / panels

A multi-page Dash app (`dash.register_page`) with these sections:

1. **Overview** - account equity, day P&L, total P&L, gross/net exposure (always
   within mandate: long-only, cash), open positions count, system mode
   (backtest/paper/live), and a prominent **status banner** (running / halted /
   kill-switch engaged).
2. **Positions & P&L** - live holdings (symbol, qty, avg cost, mark, unrealized
   P&L), realized P&L over time, equity curve, drawdown chart. ag-grid + Plotly.
3. **Agent decisions** - the latest multi-agent runs: each proposal with
   conviction, the bull/bear debate summary, the rationale, and the model used.
   The audit feed of *why* a trade was (or was not) made.
4. **Compliance & screening** - the mandate dashboard (`docs/07`): the eligible
   universe, per-name pass/fail with the failing rule, debt/cash/receivables
   ratios vs thresholds, impure-income %, and the running **purification
   liability**. Highlights any held name that has turned non-compliant.
5. **Risk & limits** - current values vs every risk limit (exposure, daily loss,
   drawdown halt), with bars that turn red as they approach. Recent gate
   rejections with reasons.
6. **Orders & execution** - working/filled/rejected orders, fills with slippage
   vs expected, and reconciliation status (system vs broker/exchange).
7. **Research / backtest** - browse backtest and walk-forward results, equity
   curves, and metrics (Sharpe, max drawdown, hit rate) for comparison.
8. **Logs & audit** - searchable decision -> order -> fill audit trail and system
   logs.
9. **Controls** - guarded actions: kill switch (flatten/halt), pause/resume a
   strategy, toggle read-only, edit risk limits. Each requires confirmation, is
   permission-gated, passes through the risk/compliance gates, and is logged.

## Real-time without melting the server
- Poll a cached snapshot of state on a `dcc.Interval` (e.g. 1-5s) rather than
  recomputing on every tick.
- Use **background callbacks** (Celery + Redis) for anything slow (backtests,
  re-screens) so the event loop never blocks.
- Cache expensive reads (`flask-caching`); compute P&L/metrics in the backend,
  not in callbacks.
- Keep the dashboard a **consumer** of the system's state store; it must never be
  on the critical path of placing a trade.

## Security (before it ever faces a network)
- Bind to localhost during development; put auth (SSO / Flask-Login) and TLS in
  front before any remote access.
- No secrets in the browser or client state; the UI reads derived data only.
- Control actions are permission-gated and audit-logged; destructive ones
  (flatten, go-live) require explicit confirmation.

## Build effort and phasing
The dashboard tracks the system phases in `docs/06`:
- **Phase 1-2:** read-only Overview + Positions/P&L + Research panels against
  backtest output.
- **Phase 3-4:** add Agent-decisions and Compliance/Screening and Risk panels as
  those layers come online.
- **Phase 5-6:** add Controls (kill switch first) and harden auth/TLS before
  paper-burn-in and any guarded live use.

## Dependencies
See `pyproject.toml` (`dashboard` optional group): `dash`, `plotly`,
`dash-bootstrap-components`, `dash-ag-grid`, `gunicorn`, and (for background
callbacks) `celery` + `redis`.
