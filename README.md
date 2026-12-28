# Warfield

I design, build and ship software for markets: trading research tools, investor relations software and Solana apps. Eight products are live, including a portfolio app in the Solana dApp Store.

I also manage my own portfolio of stocks and digital assets, so I build tools I need myself, and I test whether an idea works before I trust it.

**Languages:** TypeScript, Python, Rust, Solidity, SQL, Kotlin<br>
**Backend and data:** FastAPI, Node.js, PostgreSQL, Redis, WebSocket and gRPC streams<br>
**Apps:** React, Next.js, React Native<br>
**Blockchain:** Solana, Zcash, zero-knowledge proofs with RISC Zero

## Engineering highlights

- **Research that can say no.** [lowcap-scanner](https://github.com/warfield2016/lowcap-scanner) replays exit strategies over recorded prices with fees and slippage. None of 1,764 results had a 95% confidence interval above zero, and the dashboard says so.
- **Breaking my own contract.** [polymarket-lp-vault](https://github.com/warfield2016/polymarket-lp-vault) lists the bugs I found in my first version, including one that let the operator take all the money, with a test for each.
- **Scoring tested against history.** [marketcap-screener](https://github.com/warfield2016/marketcap-screener) is checked against 338 past investor relations engagements and 1,014 comparison companies, including the signals that failed.
- **18 exchanges, one format.** [funding-rate-arbitrage](https://github.com/warfield2016/funding-rate-arbitrage) reads them in parallel, handles different payment schedules and shows how long a spread must last to pay back its fees.
- **Transactions an AI agent can't sign.** [solagent-mcp](https://github.com/warfield2016/solagent-mcp) builds Solana transactions for the user's wallet to approve, never holds a key, and stops if it can't confirm a token's decimals.
- **Private voting on a shared wallet.** [lez-private-multisig](https://github.com/warfield2016/lez-private-multisig) is a Rust prototype that proves enough members approved without showing who they were.

## Open source

Start here if you want to use or contribute to something. All are MIT licensed.

- **[homestead](https://github.com/warfield2016/homestead)**: run your own Farcaster node and client, with no API keys. Looking for people to [test it on a real server](https://github.com/warfield2016/homestead/blob/main/CONTRIBUTING.md).
- **[solagent-mcp](https://github.com/warfield2016/solagent-mcp)**: an MCP server that lets AI agents prepare Solana transactions without holding a key.
- **[godot-mwa-sdk](https://github.com/warfield2016/godot-mwa-sdk)**: connects Godot games on Android to Solana mobile wallets.
- **[zec-payroll](https://github.com/warfield2016/zec-payroll)**: pays many people in shielded Zcash from one CSV file.

## Live products

| [![Copilot](images/copilot.jpg)](https://seeker-copilot.warfield.ai/) | [![Funding Rate Scanner](images/funding-rates.jpg)](https://funding-rate.warfield.ai/) |
|---|---|
| **[Copilot](https://seeker-copilot.warfield.ai/)**: portfolio tracking and risk analysis for the Solana Seeker phone. On the Solana dApp Store. [Code](https://github.com/warfield2016/seeker-copilot) | **[Funding Rate Scanner](https://funding-rate.warfield.ai/)**: compares 18 perpetual futures exchanges to find arbitrage, with fees and break-even time. [Code](https://github.com/warfield2016/funding-rate-arbitrage) |
| [![Prediction Market Calibration](images/prediction-markets.jpg)](https://prediction-market.warfield.ai/) | [![US Market-Cap Screener](images/marketcap-screener.jpg)](https://market-cap.warfield.ai) |
| **[Prediction Market Calibration](https://prediction-market.warfield.ai/)**: how often Polymarket prices come true, tested on public trade data with the Brier score. [Code](https://github.com/warfield2016/prediction-market-calibration) | **[US Market-Cap Screener](https://market-cap.warfield.ai)**: finds US-listed companies by size and scores how much they need investor relations help. [Code](https://github.com/warfield2016/marketcap-screener) |
| [![SEC Company Intelligence](images/sec-company-intelligence.jpg)](https://sec-intelligence.warfield.ai/) | [![Homestead](images/homestead.jpg)](https://homestead.warfield.ai/) |
| **[SEC Company Intelligence](https://sec-intelligence.warfield.ai/)**: 6,851 public companies, one clean record each, with a source link for every figure. [Code](https://github.com/warfield2016/sec-company-intelligence) | **[Homestead](https://homestead.warfield.ai/)**: your own Farcaster node and client in three commands. [Code](https://github.com/warfield2016/homestead) |
| [![Spanish from zero to B1](images/spanish-course.jpg)](https://spanish-zero-to-b1.vercel.app) | [![Mnemos](images/mnemos.jpg)](https://mnemos.warfield.ai) |
| **[Spanish from zero to B1](https://spanish-zero-to-b1.vercel.app)**: a free course with 2,644 words, 36 grammar insights and recorded audio. Farcaster mini app and website. [Code](https://github.com/warfield2016/spanish-zero-to-b1) | **[Mnemos](https://mnemos.warfield.ai)**: memory for AI agents that the user owns. [Code](https://github.com/warfield2016/mnemos) |

## Investor relations CRM

I built the CRM for an investor relations business in Dubai that I run with a co-founder. It tracks companies, contacts, deals and follow-up tasks, with a pipeline board and reports. It also cleans and merges imported contact records.

Built with Next.js, TypeScript and PostgreSQL. The code is private.

## Trading and portfolio research

| Project | What it does |
|---|---|
| [crypto-options-study](https://github.com/warfield2016/crypto-options-study) | Tests whether crypto options are overpriced, on 80,796 trades and with trading costs included. |
| [polymarket-lp-vault](https://github.com/warfield2016/polymarket-lp-vault) | Pools USDC in a Solidity vault and limits what the operator trading it can take. Unaudited prototype. |
| [lowcap-scanner](https://github.com/warfield2016/lowcap-scanner) | Screens new Solana tokens for safety, alerts on the few that pass, and tracks how each alert turned out. |
| [gem-hunter](https://github.com/warfield2016/gem-hunter) | Detects Solana token launches in real time and filters out likely scams. |
| [kelly-position-sizing](https://github.com/warfield2016/kelly-position-sizing) | Decides how much to put into each asset with the Kelly criterion, then simulates the risk. |
| [polymarket-arb-bot](https://github.com/warfield2016/polymarket-arb-bot) | Compares Polymarket's 15-minute BTC and ETH markets with live Binance prices. Paper trading by default. |
| [lynch-clark-stock-scanner](https://github.com/warfield2016/lynch-clark-stock-scanner) | Screens NASDAQ stocks for growth at a fair price. |

## Privacy and cryptography

| Project | What it does |
|---|---|
| [private-balance-attestation](https://github.com/warfield2016/private-balance-attestation) | Proves a balance is above a threshold without revealing the wallet, using zero-knowledge proofs. [Live site](https://lp-0005-attestation.vercel.app) |
| [lez-private-multisig](https://github.com/warfield2016/lez-private-multisig) | A shared wallet where nobody can see which members approved. Rust prototype. [Demo](https://lez-private-multisig.vercel.app) |
| [zec-payroll](https://github.com/warfield2016/zec-payroll) | Pays many people in shielded Zcash from one CSV file. |
| [pyzcash](https://github.com/warfield2016/pyzcash) | Zcash addresses, payment links and wallets from Python. Alpha. |

## Developer tools

| Project | What it does |
|---|---|
| [solagent-mcp](https://github.com/warfield2016/solagent-mcp) | Lets AI agents read Solana wallets and prepare swaps and transfers for the user to sign. |
| [godot-mwa-sdk](https://github.com/warfield2016/godot-mwa-sdk) | Connects Godot games to Solana mobile wallets on Android. Kotlin and C++. |
| [store-audit](https://github.com/warfield2016/store-audit) | Checks a Shopify store against Google's Merchant Center rules. |
| [prompt-eval-pipeline](https://github.com/warfield2016/prompt-eval-pipeline) | Tests AI prompts against set cases, with rule checks and a model as judge. |
