---
name: portfolio-analysis
description: >-
  Analyzes wallet holdings, concentration, allocation and realized versus unrealized PnL using Nikiwa. Use for wallet performance, portfolio composition, gains by asset and balance questions. Venue-specific trading records belong to the relevant venue skill.
---

# Analyze a wallet portfolio

Match `nikiwa:` references to the connected Nikiwa server’s tools using the client’s actual namespace.

Pin the public wallet, chain scope and valuation period. Use `nikiwa:resolve_name` once for ENS or SNS, preserving the returned address. Ask for a missing public address, ambiguous chain or material date boundary. Use `network=all` for a requested cross-chain view when supported. State which networks actually returned data.

## Match the question

- “List my five holdings” needs `nikiwa:get_wallet_token_holdings` with `wallet_address`, `network` and `limit=5`. Check the sort order before calling them the largest.
- “How concentrated?” Use `nikiwa:get_wallet_token_holdings` with a `limit` high enough to cover the wallet, up to 100. Compute each share as asset USD value divided by a positive portfolio total with the same scope and timestamp. Label a subset denominator explicitly. Preserve a supplied unpriced or suspicious-asset flag and explain any exclusions.
- “How much did I make?” Use `nikiwa:get_wallet_pnl` with `address`, `network` and the requested `from_date` and `to_date` in YYYY-MM-DD. Check returned date coverage and cost basis. Report realized, unrealized and total values exactly once. Attribute gains by token only for covered rows. If detailed PnL is unsupported, explain that limitation.
- For a cash-flow reconciliation use `nikiwa:get_wallet_transactions` only if needed. Separate transfers, trades and fees. A deposit raises account value without creating trading profit. A current holdings snapshot cannot establish a past balance.

## Reconcile before answering

Key assets by chain and contract, including wrapped assets separately. Reuse an existing page. Page further only for requested completeness and avoid summing repeated portfolio totals. If rows are incomplete, reconcile to a supplied total with an “other / unclassified” row only when units and scope match. Treat missing prices, `no_data` and errors as gaps.

Show the requested holdings or PnL first, with units, period, denominator and coverage. For example, two priced assets worth $600 and $200 against a reported $1,000 whole portfolio represent 60% and 20%. The remaining $200 is outside those rows. Keep recommendations out of a factual performance report.
