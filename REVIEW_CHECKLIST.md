# Claude Ultra Review Checklist

Record PASS / FAIL / NOT VERIFIED / NOT APPLICABLE, with evidence.

## A. Scope and reproducibility
- [ ] Exact source URL, branch, and commit SHA recorded.
- [ ] Setup instructions work on a clean Windows 11 environment.
- [ ] Dependency versions are pinned or constrained.
- [ ] Tests can run without private credentials.
- [ ] Review findings include reproducible steps.

## B. Architecture and code quality
- [ ] Backend modules have clear responsibilities.
- [ ] UI, strategy, broker adapter, and risk engine are separated.
- [ ] Inputs and outputs are validated.
- [ ] Errors are handled without silently continuing.
- [ ] Async/threaded code avoids unsafe shared state.
- [ ] Logs are useful and do not expose secrets.

## C. MT5 / Exness demo integration
- [ ] Connection status and terminal readiness are checked.
- [ ] Account mode is verified as demo/test before order operations.
- [ ] Symbol names and broker constraints are validated.
- [ ] Price, volume, lot step, stop distance, and market status are checked.
- [ ] Order result codes and partial fills are handled.
- [ ] Reconnects and retries cannot create duplicate orders.
- [ ] Disconnect or stale data causes safe failure.
- [ ] Broker operations are mockable in automated tests.

## D. Trading and risk controls
- [ ] Position sizing is bounded and validated server-side.
- [ ] Maximum open positions and exposure are enforced.
- [ ] Daily loss / drawdown limits are enforced.
- [ ] Stop-loss and take-profit behavior is explicit.
- [ ] Duplicate signal/order protection exists.
- [ ] Kill switch blocks new orders and handles open-position policy clearly.
- [ ] Risk checks cannot be bypassed by UI or API calls.
- [ ] Live trading requires an explicit, separate human approval gate.

## E. Strategy and research validity
- [ ] No look-ahead bias or data leakage.
- [ ] Training, validation, and test periods are separated.
- [ ] Out-of-sample and walk-forward tests are documented.
- [ ] Spread, commission, swaps, and slippage are modelled.
- [ ] Backtest data source and quality are documented.
- [ ] Results include drawdown and risk metrics, not only win rate/profit.
- [ ] No unsupported claim of guaranteed or consistent profit.

## F. API, web, and Android security
- [ ] Authentication is required for private account/trading actions.
- [ ] Authorization is checked on every sensitive endpoint.
- [ ] Secrets are stored outside source control.
- [ ] CORS, rate limits, and input validation are appropriate.
- [ ] Sensitive actions are auditable.
- [ ] Client cannot set trusted balances, account equity, or execution status.
- [ ] Session/token storage is appropriate for each platform.
- [ ] Errors do not leak credentials or internal stack traces.

## G. Reliability and operations
- [ ] Restart/recovery behavior is tested.
- [ ] State changes are persisted consistently.
- [ ] Time zones and market timestamps are handled explicitly.
- [ ] Monitoring and actionable alerts exist.
- [ ] Shutdown prevents unintended new orders.
- [ ] Backup and restore process is documented.

## H. Final review
- [ ] Critical and High findings are listed first.
- [ ] Every PASS has evidence.
- [ ] Untested items are NOT VERIFIED, not PASS.
- [ ] Demo-only test plan is included.
- [ ] Final verdict is one of the three options in `CLAUDE.md`.
