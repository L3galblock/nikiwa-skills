---
name: hyperliquid-trader-analysis
description: >-
  Analyzes Hyperliquid trader positions, leverage, fills, drawdown and PnL with Nikiwa. Use for account exposure, trader comparisons or leaderboard questions that require clarifying which wallets are available. Venue-wide perpetual volume belongs to defi-market-research.
---

# Analyze a Hyperliquid account

Match `nikiwa:` references to the connected Nikiwa server’s tools using the client’s actual namespace.

Require a full 0x-prefixed EVM account address. Resolve an ENS name once with `nikiwa:resolve_name`. A leaderboard or username alone cannot identify the account. Explain the scope and request an address if missing. For comparisons use only the specified accounts.

Call `nikiwa:get_hyperliquid_activity` once per address using `user_address`. The snapshot takes no timeframe or paging arguments. Reuse it for follow-up calculations unless a refresh is needed. On `no_data`, partial data or an error, specify which measures remain unknown.

## Choose the relevant measures

- **Current exposure.** Group open positions by asset and side. Separate pending orders and spot balances. If position USD notionals are available, gross exposure is the sum of absolute notionals and net exposure is longs minus shorts. For concentration use the largest absolute notional divided by positive gross exposure. Netting across assets can hide large offsetting positions.
- **Performance.** Distinguish `month_realized_pnl`, current unrealized PnL, `all_time_pnl` and `perp_all_time_pnl`. Keep portfolio-wide and perpetual-only scopes separate. Report the supplied sample behind a win rate. Check for missing history before interpreting a zero.
- **Custom periods.** For seven-day PnL, use the change in a consistently scoped cumulative `pnl_history` series only when both boundaries are covered. Give actual observation times. Account value can change through deposits. A capped sample of recent fills cannot establish complete period performance.
- **Account boundaries.** Report linked subaccounts separately. Query them only when requested and avoid counting any consolidated value twice.

Lead with the requested measure and its timeframe. For a full report give a position table, account and margin context, performance by window, and data gaps. Keep live exposure distinct from historical drawdown. Never execute or recommend trades.
