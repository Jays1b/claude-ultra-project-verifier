# Claude Ultra Project Verifier — Jay's AI Trader 2.0

A public review-and-verification workspace for **Jay's AI Trader 2.0**. It contains review instructions, evidence templates, and checklists for Claude (or another reviewer) to assess implementation quality.

> **Important:** This repository is a verification workspace, not the trading bot itself. Add the actual project source code or link its repository before asking Claude to verify implementation. No review can guarantee profitable trading or eliminate risk.

## Review goals
- Check architecture, correctness, reliability, and maintainability.
- Review MetaTrader 5 (MT5) / Exness demo integration.
- Verify manual and automated trading controls.
- Inspect risk limits, order handling, logging, and recovery behavior.
- Report findings with file paths, line numbers, evidence, and reproducible tests.

## Project context (current known baseline)
- Project: Jay's AI Trader 2.0
- Market focus: Forex
- Broker: Exness
- Trading terminal: MetaTrader 5 installed
- Initial account mode: Demo
- Integration direction: Python API
- Intended modes: Manual and automated
- Target platforms: Android and web
- Backend status at last checkpoint: Not started

Treat this as historical project context, not proof that a feature is currently implemented. Confirm all details against the live source and configuration.

## How to use
1. Put the bot source code in this repository, or add its Git URL and exact commit in `PROJECT_TARGET.md`.
2. Open Claude in the repository folder.
3. Ask Claude to follow `CLAUDE.md` and complete `REVIEW_CHECKLIST.md`.
4. Require evidence for every PASS. Mark unknown or untested items as NOT VERIFIED.
5. Save the report in `reviews/` and include the commit SHA reviewed.

## Safety rules
- Never commit API keys, passwords, broker credentials, account numbers, tokens, `.env` files, or private logs.
- Use demo/paper trading for tests. Do not enable live execution as part of a code review.
- Do not place real orders, deposit funds, or change broker/account settings during verification.
- Do not claim a strategy is profitable based only on backtests. Check costs, slippage, spread, data quality, and out-of-sample results.
- Keep a human approval gate for any live-trading capability.

## Review status
See `PROJECT_TARGET.md` for the source repository and `reviews/` for completed reports.
