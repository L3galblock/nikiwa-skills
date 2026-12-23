---
name: token-flow-analysis
description: >-
  Compares token movements by whales, exchanges, smart money and top holders with Nikiwa. Use to investigate accumulation, distribution, exchange inflows or diverging cohorts for a particular token. For a single wallet’s counterparties use wallet-investigation.
---

# Compare token flows

Match `nikiwa:` references to the connected Nikiwa server’s tools using the client’s actual namespace.

Identify the token contract, chain, target groups and time interval. For a symbol use `nikiwa:resolve_token_symbol` and select the requested network. Clarify a missing chain or ambiguous token before spending credits on analysis. Preserve address case.

## Choose the series

- Start with `nikiwa:get_token_flow_intelligence` for aggregate smart-money or exchange flows. Set `timeframe` to the requested supported window (`5m`, `1h`, `6h`, `12h`, `1d`, `7d`). If it covers the request, stop.
- Use `nikiwa:get_token_flows` for a specific `label` such as `whale`, `exchange`, `smart_money`, `top_100_holders` or `public_figure`. Supply `network` and `token_address`. Read the actual timestamps because this tool has no timeframe input. Inspect `label_used`, `label_requested` and any fallback note. When a whale query returns smart money, mark whale data unavailable. Reuse that fallback only for a matching smart-money request and window.
- Add `nikiwa:get_token_holders_traders` for a holder roster or concentration question, or `nikiwa:get_token_market_analysis` for liquidity and trading context.

## Compare like with like

Use a common window, unit, chain and flow direction. Confirm whether positive means flow into the group or away from it. Compute net as inflows minus outflow magnitudes only when both sides share that convention. Avoid summing overlapping groups or mixing snapshots with daily changes. If a requested period exceeds coverage, report the actual interval and leave the unsupported comparison open.

Show one row per requested group with window, units, inflow, outflow and net where available. Separate `no_data`, errors and fallback data from a measured zero. Describe what changed and what remains uncertain. Exchange deposits alone cannot establish that a sale occurred.
