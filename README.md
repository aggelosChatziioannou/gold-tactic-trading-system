# GOLD TACTIC - Automated Trading Analysis System

Automated multi-asset trading analysis system using the **TJR (Asia Sweep) strategy** with AI-powered chart analysis, news integration, risk management, and Telegram notifications.

## Features

- **Multi-Timeframe Chart Generation** (v2.0): Daily/4H/5min with Asia Range, Session separators, PDH/PDL, RSI, ADR%, current price
- **Opportunity Scanner**: Scans 17 stocks/crypto/forex for setups (2x/day)
- **Trading Analyst**: 20-minute analysis cycles with TJR methodology
- **Risk Manager**: Paper trading portfolio (1,000 EUR, 1.5% risk/trade)
- **Telegram Alerts**: Greek language reports with emojis, news links, chart images
- **News Scout**: Automated news fetching from Finnhub API

## Assets Covered

**Core (always):** XAUUSD, NAS100, EURUSD
**Stocks:** AAPL, TSLA, NVDA, META, AMZN, MSFT, GOOGL, AMD, INTC, COIN, PLTR, MSTR
**Crypto:** BTC, ETH, SOL

## Quick Start

```bash
git clone https://github.com/aggelosChatziioannou/gold-tactic-trading-system.git
cd gold-tactic-trading-system
pip install -r requirements.txt
cp .env.example .env  # Edit with your API keys
python risk_manager.py reset
python chart_generator.py XAUUSD
python telegram_sender.py message "GOLD TACTIC online!"
```

## Architecture

```
Scanner (2x/day) → scanner_watchlist.json → Analyst (every 20min)
                                              ↓
                                         portfolio.json
                                              ↓
                                         Telegram alerts → You (mobile)
```

## Full Documentation

See **[MASTER_PROMPT.md](MASTER_PROMPT.md)** for complete system documentation, strategy rules, and workflow instructions.

## License

Private - For personal use only.
