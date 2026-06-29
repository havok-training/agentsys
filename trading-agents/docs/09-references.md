# 07 - References

Sources behind the recommendations, gathered June 2026. Tooling, pricing, and
free tiers in this space change frequently - re-verify against official docs
before you commit money or a dependency.

## Multi-agent LLM trading
- TradingAgents - paper (arXiv 2412.20138): https://arxiv.org/pdf/2412.20138
- TradingAgents - OpenReview (AAAI 2025 workshop MARW): https://openreview.net/forum?id=4QPrXwMQt1
- TradingAgents - source: https://github.com/tauricresearch/tradingagents
- TradingAgents - project site: https://tradingagents-ai.github.io

## Crypto connectivity
- CCXT - overview/usage (pure-flon, Mar 2026): https://pure-flon.com/blog/python-crypto-trading-libraries-2026
- CCXT / CCXT Pro - platform notes: https://docs.shakudo.io/shakudo-platform-features/Web3%20API/ccxt
- Algorithmic trading libraries overview (CCXT, Freqtrade): https://dev.to/sewinter/8-best-python-libraries-for-algorithmic-trading-1af8

## IBKR / stocks connectivity
- ib_async - maintained successor to ib_insync: https://github.com/ib-api-reloaded/ib_async
- ib_insync background / async model (AlgoTrading101): https://algotrading101.com/learn/ib_insync-interactive-brokers-api-guide
- IBKR official Synchronous Wrapper for TWS API (Beta): https://www.interactivebrokers.com/campus/ibkr-quant-news/the-new-synchronous-wrapper-for-tws-api
- ib_async community forum: https://groups.io/g/ib-async/topics
- Part Time Larry - ib_async tutorial (Jul 2025): https://www.youtube.com/watch?v=EYDLlnmM5x8

## Backtesting / execution engines
- NautilusTrader vs Backtrader vs VectorBT (BullAlert, 2026): https://bullalert.ai/blog/best-python-backtest-engines-2026
- Python backtesting landscape 2026: https://python.financial
- Backtrader vs NautilusTrader vs VectorBT vs Zipline (AutoTradeLab): https://autotradelab.com/blog/backtrader-vs-nautilusttrader-vs-vectorbt-vs-zipline-reloaded
- Quant backtesting platforms 2026 (Zerve): https://www.zerve.ai/blog/backtesting-platforms-for-quant-funds
- VectorBT / Zipline / Backtrader comparison (Medium): https://medium.com/@trading.dude/battle-tested-backtesters-comparing-vectorbt-zipline-and-backtrader-for-financial-strategy-dee33d33a9e0

## Market data providers
- Best market data APIs for algo trading 2026 (Alphanume): https://alphanume.com/blog/best-market-data-apis-for-algorithmic-trading-in-2026
- Free stock API comparison 2026 (QVeris): https://qveris.ai/guides/stock-api-free-comparison
- Best financial data APIs 2026 (nb-data): https://www.nb-data.com/p/best-financial-data-apis-in-2026
- yfinance alternatives / Polygon (Massive) + Databento (edgeful): https://www.edgeful.com/blog/posts/yahoo-finance-api-alternatives
- Polygon vs Alpaca data plans (Alpaca): https://alpaca.markets/learn/the-top-3-differences-between-polygon-and-alpaca-data-plans
- Crypto APIs 2026 (altFINS): https://altfins.com/knowledge-base/best-crypto-api-in-2026
- Crypto trading bot APIs 2026 (CoinMarketCap): https://coinmarketcap.com/academy/article/best-crypto-api-for-trading-bots-and-algorithmic-trading-2026

## MCP servers (Claude / AI-client integration)
- awesome-mcp-servers - finance & crypto list: https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/finance--crypto.md
- Interactive Brokers MCP (code-rabi): https://github.com/code-rabi/interactive-brokers-mcp
- ibkr-mcp, 80+ tools with risk env-vars (LobeHub mirror): https://lobehub.com/mcp/guramrit-dhillon-ibkr-mcp
- Build an MCP server for trading with Python (QuantInsti): https://www.quantinsti.com/articles/mcp-server-trading-python-ai
- IBKR + Model Context Protocol (IBKR Campus): https://www.interactivebrokers.com/campus/tag/model-context-protocol-mcp

## Shariah / halal compliance screening (docs/07)
- AAOIFI vs DJIM vs MSCI vs FTSE vs S&P - standards compared (HalalTerminal): https://www.halalterminal.com/blog/posts/shariah-screening-standards-compared
- Beyond Binary Screens - continuous Shariah compliance index, summarizes all standards (arXiv 2512.22858): https://arxiv.org/html/2512.22858v1
- Developing Shari'ah-Compliant Stock Index - DJIM/AAOIFI/SC methodologies (OIC Exchanges): https://www.oicexchanges.org/files/2---developing-shariah-compliant-stock-index---fatih-kazan.pdf
- Shari'ah-Compliant Stock Screening - a Financial Perspective (MPRA 101845): https://mpra.ub.uni-muenchen.de/101845/1/MPRA_paper_101845.pdf
- Understanding the Screening Criteria for Shariah-Compliant Stocks (DergiPark): https://dergipark.org.tr/tr/download/article-file/3643772
- Reference standards to consult directly: AAOIFI Shariah Standard No. 21 and No. 59; Dow Jones Islamic Market, FTSE Shariah, MSCI Islamic, and S&P Shariah index methodologies.

## Crypto under Shariah
- Crypto trading in Islam - halal or haram 2026 (Margex): https://margex.com/en/blog/crypto-trading-in-islam-halal-or-haram
- Is it halal? quick finance guide 2026 (HalalWallet): https://www.halalwallet.us/is-it-halal
- Crypto staking, nodes, rewards and Sharia compliance (Shariyah Review Bureau): https://shariyah.net/wp-content/uploads/2022/10/Crypto-Staking-Nodes-Rewards-and-Sharia-compliance.pdf
- Is Bitcoin halal (Changelly): https://changelly.com/blog/is-bitcoin-halal

## Dashboard / UI (docs/08)
- Plotly Dash documentation: https://dash.plotly.com
- Dash background callbacks (long-running work / Celery): https://dash.plotly.com/background-callbacks
- dash-ag-grid: https://dash.plotly.com/dash-ag-grid
- dash-bootstrap-components: https://dash-bootstrap-components.opensource.faculty.ai

## Note on Shariah sources
Financial-ratio thresholds and prohibited-activity lists are drawn from the
published index methodologies above. The standards genuinely disagree
(denominator, 30% vs 33%, receivables caps), so the system treats them as
configurable. None of this is a religious ruling - a qualified Shariah board must
approve any real mandate.

## Note on source quality
Several of the above are vendor blogs or SEO-oriented comparison sites; they were
used for current pricing/feature signals and cross-checked against each other and
against primary sources (GitHub repos, the arXiv paper, official IBKR pages)
where it mattered. Treat specific prices and free-tier limits as indicative and
confirm on the provider's own documentation.
