<div align="center">

<img src=".github/social-preview.png" alt="Viprasol Claude Code plugins: one marketplace, twenty-two free plugins, 231 skills for trading, backtesting, broker APIs, Telegram and WhatsApp bots, prediction markets, fintech, India Stack, voice agents, video and audio." width="100%">

### Every free Claude Code plugin from Viprasol, in one marketplace

**Trading · AI trading agents · ML for trading · options · prop firms · market data · TradingView automation · crypto bots · fintech · India Stack · voice agents · video editing**<br>
Add the marketplace once, then install only the plugins you need.

[![License: MIT](https://img.shields.io/badge/license-MIT-25342f?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-marketplace-d97757?style=for-the-badge)](https://code.claude.com/docs/en/plugins/create-marketplace)
[![Plugins](https://img.shields.io/badge/plugins-22-765820?style=for-the-badge)](#-plugins)
[![CI](https://img.shields.io/github/actions/workflow/status/Viprasol-Tech/claude-plugins/ci.yml?branch=main&style=for-the-badge&label=links)](https://github.com/Viprasol-Tech/claude-plugins/actions/workflows/ci.yml)

</div>

---

## ⚡ Install

```bash
claude plugin marketplace add Viprasol-Tech/claude-plugins
```

Then pick what you need:

```bash
claude plugin install trading-studio@viprasol
claude plugin install agent-trading-guard@viprasol
claude plugin install ml-trading-lab@viprasol
claude plugin install backtest-lab@viprasol
claude plugin install execution-desk@viprasol
claude plugin install risk-desk@viprasol
claude plugin install broker-apis@viprasol
claude plugin install prediction-markets@viprasol
claude plugin install tradingview-automation@viprasol
claude plugin install options-desk@viprasol
claude plugin install prop-firm-guard@viprasol
claude plugin install market-data@viprasol
claude plugin install crypto-bots@viprasol
claude plugin install freqtrade-lab@viprasol
claude plugin install fintech-studio@viprasol
claude plugin install india-stack@viprasol
claude plugin install voice-agents@viprasol
claude plugin install telegram-bots@viprasol
claude plugin install whatsapp-business@viprasol
claude plugin install discord-bots@viprasol
claude plugin install video-studio@viprasol
claude plugin install audio-studio@viprasol
```

Skills load automatically when your request matches, or call one directly as
`/<plugin>:<skill>`. Update everything later with
`claude plugin marketplace update viprasol`.

## 📦 Plugins

| Plugin | Skills | For | Source |
| --- | ---: | --- | --- |
| 📈 **`trading-studio`** | 10 | Pine Script v6, MQL5 Expert Advisors, backtest audits with Deflated Sharpe, position sizing, bot security, trade journals, Kalshi / Polymarket | [claude-trading-skills](https://github.com/Viprasol-Tech/claude-trading-skills) |
| 🤖 **`agent-trading-guard`** | 6 | LLM trading agents that can't blow up an account: deterministic order gate, prompt-injection defence, backtest leakage audit, safe broker MCP servers, audit trails | [claude-ai-trading-agent-skills](https://github.com/Viprasol-Tech/claude-ai-trading-agent-skills) |
| 🧠 **`ml-trading-lab`** | 6 | Machine learning for trading without leakage: triple-barrier labels, purged cross-validation, leakage-free features, deflated Sharpe, bet sizing | [claude-ml-trading-skills](https://github.com/Viprasol-Tech/claude-ml-trading-skills) |
| 🧪 **`backtest-lab`** | 7 | Python backtests you can trust: backtesting.py, vectorbt, backtrader and NautilusTrader fill timing and defaults, realistic costs, consistent metrics | [claude-backtesting-skills](https://github.com/Viprasol-Tech/claude-backtesting-skills) |
| ⚖️ **`execution-desk`** | 6 | Trade execution and TCA: TWAP, VWAP, POV and Almgren-Chriss schedules, market impact, implementation shortfall and slippage, order types and venue rules, smart order routing, and best execution | [claude-execution-tca-skills](https://github.com/Viprasol-Tech/claude-execution-tca-skills) |
| 🛡️ **`risk-desk`** | 6 | Trading and portfolio risk: VaR and Expected Shortfall, VaR backtests with the Basel traffic light, volatility and correlation, drawdowns and sizing, stress tests, and pre-trade controls and kill switches | [claude-trading-risk-skills](https://github.com/Viprasol-Tech/claude-trading-risk-skills) |
| 🔌 **`broker-apis`** | 6 | Interactive Brokers (TWS and Web API), Alpaca and Schwab for 2026: logins and tokens, order rules, rate limits, order reconciliation | [claude-broker-api-skills](https://github.com/Viprasol-Tech/claude-broker-api-skills) |
| 🎯 **`prediction-markets`** | 6 | Kalshi and Polymarket bots for the 2026 APIs: request signing and V2 orders, CLOB auth and pUSD, fees, EV, Kelly and cross-venue arbitrage, order books, market making, resolution rules | [claude-prediction-market-skills](https://github.com/Viprasol-Tech/claude-prediction-market-skills) |
| 🔔 **`tradingview-automation`** | 6 | TradingView alerts and webhooks, signal-to-order workers, Zerodha / Angel One / Dhan / Upstox under SEBI's 2026 algo rules, MT5 and crypto bridges, TradingView charts | [claude-tradingview-automation-skills](https://github.com/Viprasol-Tech/claude-tradingview-automation-skills) |
| 🧮 **`options-desk`** | 6 | Option pricing, Greeks and IV, exact multi-leg payoffs, chain data, spread orders on IBKR / Alpaca / Tradier / Kite, NSE & SEBI F&O rules, options backtests | [claude-options-trading-skills](https://github.com/Viprasol-Tech/claude-options-trading-skills) |
| 🛡️ **`prop-firm-guard`** | 6 | Prop-firm drawdown rules computed like FTMO, FundedNext, The5ers, FundingPips, Topstep and Apex do, challenge pass odds, MT5 equity guard EA, futures trailing-drawdown guards | [claude-prop-firm-skills](https://github.com/Viprasol-Tech/claude-prop-firm-skills) |
| 📊 **`market-data`** | 6 | Split and dividend adjustment, data quality checks, bar building, exchange calendars, timestamps, Parquet/DuckDB storage | [claude-market-data-skills](https://github.com/Viprasol-Tech/claude-market-data-skills) |
| 🪙 **`crypto-bots`** | 7 | Binance / Bybit / OKX signing, tick and lot filters, rate limits, order book sync, order lifecycle, perps liquidation maths, Hyperliquid and Solana | [claude-crypto-bot-skills](https://github.com/Viprasol-Tech/claude-crypto-bot-skills) |
| 🤖 **`freqtrade-lab`** | 6 | Freqtrade bots on 2026.11: safe configs, interface v3 strategies without lookahead bias, callbacks and DCA, backtesting, bias checks and hyperopt, FreqAI, and a secure live bot | [claude-freqtrade-skills](https://github.com/Viprasol-Tech/claude-freqtrade-skills) |
| 💳 **`fintech-studio`** | 8 | Money maths, double-entry ledgers, Stripe / Razorpay / PayPal / Adyen, webhook security, subscriptions, reconciliation, PCI DSS, KYC/AML | [claude-fintech-skills](https://github.com/Viprasol-Tech/claude-fintech-skills) |
| 🇮🇳 **`india-stack`** | 7 | UPI, GST invoicing, GSTIN / PAN / Aadhaar validation, Aadhaar eKYC, Account Aggregator, RBI payment rules, DPDP | [claude-india-stack-skills](https://github.com/Viprasol-Tech/claude-india-stack-skills) |
| 🎙️ **`voice-agents`** | 7 | Voice agent architecture, telephony, voice prompting, latency, testing, calling compliance, audio formats | [claude-voice-agent-skills](https://github.com/Viprasol-Tech/claude-voice-agent-skills) |
| ✈️ **`telegram-bots`** | 6 | Telegram bots and Mini Apps on Bot API 10.5: webhooks, frameworks, MarkdownV2 and limits, broadcasts, initData and Stars payments, security | [claude-telegram-bot-skills](https://github.com/Viprasol-Tech/claude-telegram-bot-skills) |
| 💚 **`whatsapp-business`** | 6 | The official WhatsApp Business Platform: Cloud API, 24-hour window and pricing, templates, signed webhooks, Flows, official vs unofficial | [claude-whatsapp-business-skills](https://github.com/Viprasol-Tech/claude-whatsapp-business-skills) |
| 🎮 **`discord-bots`** | 6 | Discord bots and apps on API v10: gateway, intents and sharding, slash commands and interactions, embeds and Components V2, permissions, rate limits, and the developer policy | [claude-discord-bot-skills](https://github.com/Viprasol-Tech/claude-discord-bot-skills) |
| 🎬 **`video-studio`** | 95 | A full video editor: director, 42 genre skills, 46 style skins, finishing and delivery | [claude-video-editing-skills](https://github.com/Viprasol-Tech/claude-video-editing-skills) |
| 🎧 **`audio-studio`** | 6 | Podcast and voice audio: clean-up, loudness for Apple Podcasts / ACX / EBU, Whisper transcripts, multitrack interviews, ACX audiobooks, chapters | [claude-audio-editing-skills](https://github.com/Viprasol-Tech/claude-audio-editing-skills) |

Each plugin lives in its own repository with its own tests, changelog and
issues. This repository only lists them: the marketplace installs each
plugin straight from its source repository (`git-subdir`), so you always get
the version on that repository's `main` branch.

## Why one marketplace

- One `marketplace add`, then browse every plugin with `/plugin`.
- Plugins you install from here and from the individual repositories are the
  same code; you do not need both.
- The CI here fetches every plugin's manifest from GitHub each week, so a
  moved or renamed plugin is caught before you hit it.

## Contributing

Bugs and corrections belong in the plugin's own repository (linked above).
Ideas for a new plugin: open an issue here.

## 📬 Contact — Viprasol Tech Private Limited

We build trading systems, fintech platforms and AI voice agents, and publish
the engineering checklists we use as free Claude Code plugins.

- 🌐 Website: [viprasol.com](https://viprasol.com)
- ✉️ Email: [support@viprasol.com](mailto:support@viprasol.com)
- 💬 Telegram: [t.me/viprasol_help](https://t.me/viprasol_help) · 📱 WhatsApp: +91 96336 52112
- 🐙 GitHub: [@Viprasol-Tech](https://github.com/Viprasol-Tech) · 💼 [LinkedIn](https://www.linkedin.com/in/viprasol/) · 𝕏 [@viprasol](https://twitter.com/viprasol)

## License

[MIT](LICENSE) © 2026 Viprasol Tech Private Limited. Each plugin carries its
own licence in its repository.
