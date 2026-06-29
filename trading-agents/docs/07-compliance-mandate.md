# 07 - Investment mandate: Shariah / halal compliance

These are the **top rules, above everything else.** They are enforced by a
deterministic **compliance gate** - no LLM in the loop - in two places:

1. **Universe pre-filter:** the screen runs first and produces the *eligible
   universe*. Agents and strategies only ever see compliant instruments, so a
   prohibited name can never even be proposed.
2. **Pre-trade compliance gate:** a final hard check beside the risk gate
   (`docs/04`) that re-verifies every order against the rules using the latest
   data. Defense in depth against a stale universe.

If anything fails either check, the instrument/order is excluded and the reason
is logged.

> **This is a software screen, not a fatwa.** It mechanically applies
> configurable thresholds drawn from recognized standards. It does **not**
> certify religious compliance. Standards genuinely differ (see the table
> below), and a real mandate should be signed off by a qualified Shariah board
> or scholar. The standard is selectable in config; defaults lean strict.

---

## Part 1 - Instrument and transaction rules (the absolutes)

| Rule | Principle | How it is enforced |
|------|-----------|--------------------|
| **No options / derivatives** | gharar (excessive uncertainty) | Instrument-type allowlist: only cash equities/ETFs and spot crypto pass; any option/future/swap is rejected |
| **No short selling** | selling what you do not own | Direction filter: `long` or `flat` only; any `short` proposal is rejected pre-sizing |
| **No margin / leverage** | riba (interest on borrowing) | Cash-account only; borrow/leverage disabled at the broker and re-checked at the gate |
| **Spot only (crypto)** | riba / gharar / maysir | No perps, no futures, no leveraged tokens; settlement to held balance |
| **No interest earned** | riba | Sweep/cash-yield and interest-bearing positions disabled; any incidental interest is purified (Part 4) |

These five are absolute and are checked first. They apply to **both** asset
classes (the company screens in Parts 2-3 apply to equities).

## Part 2 - Business-activity screen (qualitative)

A company is excluded if its core business is a prohibited activity, or if
revenue from prohibited activities exceeds the impure-income threshold (Part 3).
Classification uses an industry taxonomy (e.g. GICS sector/industry) plus a
revenue-share check.

**Prohibited sectors (default list - configurable):**

- Conventional financial services - banks, **lending / loans**, brokerages,
  conventional **insurance** (riba + gharar). *(your: Finance, Loans)*
- **Leasing** / conventional hire-purchase (riba). *(your: Leasing)*
- **Gambling** / casinos / gaming / betting (maysir). *(your: Gambling)*
- **Weapons and defense.** *(your: Defense)*
- Alcohol (production and sale).
- Tobacco.
- Pork and non-halal food production.
- Adult entertainment / pornography.
- Conventional entertainment where dominant - casinos, and (debated) cinema,
  music, hotels. Marked debatable in config so you can set your board's view.
- Interest-based capital markets instruments (bonds, conventional REITs).

This default set is the union of your stated rules and the standard DJIM/AAOIFI
activity exclusions. Every entry is a config toggle so your scholar can adjust.

## Part 3 - Financial-ratio screen (quantitative)

Even a company in a permissible business is excluded if it is too leveraged with
interest-bearing debt, holds too much in interest-bearing assets, or earns too
much impure income. The standards differ - this matters, so here they are:

| Standard | Debt ratio | Cash & interest secs | Receivables | Impure income | Denominator |
|----------|-----------|----------------------|-------------|---------------|-------------|
| AAOIFI | < 30% | < 30% | (removed in Std 59) | < 5% | Market cap |
| DJIM (Dow Jones/S&P) | < 33% | < 33% | < 33% | < 5% | 24-mo avg market cap |
| S&P Shariah | < 33% | < 49% | < 49% | < 5% | 36-mo avg market cap |
| FTSE (Yasaar) | < 33.33% | < 33.33% | < 50% (cash+recv) | < 5% | **Total assets** |
| MSCI Islamic | < 33.33% | < 33.33% | < 33.33% | < 5% | **Total assets** |
| SC Malaysia | < 33% | < 33% | - | < 5% / 20% | Total assets |

**Your stated rule** - "max debt 33% of total tangible assets" - maps to the
**FTSE/MSCI total-assets family**, made stricter by using *tangible* assets
(excluding goodwill/intangibles) as the denominator.

**Default configuration for this system** (edit in `config/`):

```
denominator               = total_tangible_assets   # stricter than total assets
debt_ratio_max            = 0.33    # interest-bearing debt / tangible assets
cash_and_interest_max     = 0.33    # (cash + interest-bearing securities) / tangible assets
receivables_max           = 0.33    # accounts receivable / tangible assets   (MSCI-symmetric; FTSE allows 0.49-0.50)
impure_income_max         = 0.05    # non-permissible income / total revenue
```

A name passes Part 3 only if **all** ratios are within limits. Because the
denominator is balance-sheet based (not market cap), ratios are stable
quarter-to-quarter - but they still change with each new filing, so re-screen
(Part 6).

## Part 4 - Dividend / income purification

Even compliant companies earn small incidental impure income (e.g. bank
interest). The impure fraction of any dividend received must be donated to
charity - "purified" - and not kept as return.

```
purification_amount = dividend_received * (non_permissible_income / total_revenue)
```

The system tracks this per holding and reports a running purification liability
on the dashboard (`docs/08`). Capital gains purification is a separate scholarly
debate; the default tracks dividend purification and flags the choice in config.

## Part 5 - Crypto under the mandate

Scholarly views vary and are evolving; the default rule is permissibility
(ibahah) for major spot assets, subject to:

- **Spot only, no leverage** - already guaranteed by Part 1. No perps, futures,
  margin, or leveraged tokens.
- **Token business screen** - exclude tokens whose underlying project is itself
  a prohibited activity: gambling dApps, conventional/DeFi lending-for-interest
  protocols, and similar. Major L1s used as a store of value / medium of
  exchange (e.g. BTC, ETH) are generally treated as permissible by many
  contemporary scholars.
- **No interest-like yield** - avoid DeFi lending yield (riba-like). Genuine
  proof-of-stake validation is debated (some permit it as a service / Ju'alah);
  default is **off** and flagged for scholarly review rather than auto-enabled.

Crypto holdings are flagged for review rather than auto-certified. Treat this
section as configurable and subject to your scholar's guidance.

## Part 6 - Monitoring and re-screening

Compliance is not static - a company can pass one quarter and fail the next
after issuing debt or shifting revenue mix.

- **Re-screen on each new fundamental filing** and on a fixed cadence (e.g.
  quarterly), plus a daily check for activity/classification changes.
- **If a held name turns non-compliant:** stop adding, apply a cure/grace window
  per your standard, then divest in an orderly way and purify any impure income
  earned while held. All of this is logged and surfaced on the dashboard.
- **Audit trail:** every screen decision (pass/fail, which rule, the data used)
  is recorded for review by you or a Shariah auditor.

## Part 7 - Data requirements

The screens need data the price-only feeds do not provide (see `docs/05`):

- **Fundamentals:** interest-bearing debt, total tangible assets (total assets
  minus intangibles/goodwill), cash + interest-bearing securities, accounts
  receivable, total revenue, interest/impure income.
- **Classification:** GICS (or equivalent) sector/industry for the activity
  screen.
- **Corporate actions / dividends:** for purification.
- Source candidates: fundamentals-capable providers (FMP, Tiingo, EODHD,
  Finnhub, Alpha Vantage fundamentals) or a dedicated Shariah-screening data
  service / certified ETF holdings as a cross-check.

## Part 8 - Enforcement summary

```
all instruments
      |
      v
[Compliance screen]  Part 1 (instrument/txn) -> Part 2 (activity) -> Part 3 (ratios)
      |                                                       \
      v                                                        -> excluded + logged
ELIGIBLE UNIVERSE  ---> agents / strategies (docs/03) ---> proposals
                                                              |
                                                              v
                                            [Risk + Compliance gate] (docs/04 + Part 1 re-check)
                                                              |
                                                              v
                                                         execution (long, cash, spot)
```

The compliance gate is plain, deterministic, auditable code, and every threshold
and list lives in config - never hard-coded - so your Shariah board can tune the
mandate without a developer.

## Disclaimer
This documents a configurable screening implementation based on published
standards (AAOIFI Shariah Standard No. 21, Dow Jones Islamic Market, FTSE
Shariah, MSCI Islamic, S&P Shariah). It is not religious advice and does not
certify compliance. Engage a qualified Shariah scholar or board to set and
approve the mandate. Sources in `docs/09-references.md`.
