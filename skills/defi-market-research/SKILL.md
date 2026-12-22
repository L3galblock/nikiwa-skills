---
name: defi-market-research
description: >-
  Compares DeFi protocols, chains, stablecoin supply, market activity, fees, TVL and sector trends using Nikiwa. Use for current or 24-hour coin prices, protocol rankings, chain comparisons and market research. For lending or liquidity pool APY and pool-level TVL comparisons use yield-research.
---

# Research a DeFi market

Match `nikiwa:` references to the connected Nikiwa server’s tools using the client’s actual namespace.

Set the comparison unit first. Keep a protocol brand, a single version, a chain and a sector distinct. Extract the metric, date window, chain filters, desired ranking and units. Resolve a version ambiguity before comparing materially different scopes.

## Select the fewest queries

- For protocol rankings use `nikiwa:get_protocols_overview` with `sort_by` set to `tvl`, `change_1d`, `change_7d` or `change_1m`. Use an exact category when supplied. For one protocol’s history and latest inflow use `nikiwa:get_protocol_details`. Check the resolved slug.
- For chain totals use `nikiwa:get_chains_tvl`. Set `historical=true` for a series. `with_changes` applies to a layer filter such as `layer=l2`. For sector totals use `nikiwa:get_categories_tvl`.
- For fees and revenue, call `nikiwa:get_fees_revenue` separately for each requested `data_type` (`fees`, `revenue` or `holders_revenue`). Reuse an overview if it includes the requested entities and period. Query individual protocol slugs for gaps. Keep the same scope for each. Compare volume with `nikiwa:get_dex_volume` or `nikiwa:get_perps_volume` only when requested.
- For supply, dominance, bridges, incidents, funding or narrative performance, use [Market series](references/series.md).

Each query costs credits. Reuse results across comparisons. For a top-N request rank the full eligible set or use the server’s requested sort. If coverage stops early, say “among the returned rows”. Check offsets and duplicate slugs before combining pages.

## Deliver the comparison

Show one row per comparable entity with period, units, metric definition and as-of time where supplied. Flag scope differences and missing or failed observations. Explain divergences using observed evidence. TVL can move with prices, so use a separate flow series to discuss deposits. Compute percentage change only from comparable observations with a valid nonzero base. Avoid merging incompatible time windows or annualizing a single day as a forecast.
