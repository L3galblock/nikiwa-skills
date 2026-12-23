---
name: yield-research
description: >-
  Screens and compares DeFi lending and liquidity pools by APY, incentives, chain, asset and minimum TVL with Nikiwa. Use for incident checks on shortlisted pools, pool TVL versus protocol TVL, yield comparisons and base versus reward questions. Protocol-wide growth and revenue belong to defi-market-research.
---

# Compare yield pools

Match `nikiwa:` references to the connected Nikiwa server’s tools using the client’s actual namespace.

Extract the asset or pair, chain set, project, TVL floor in USD, ranking metric and any exclusions. Distinguish single-asset deposits from liquidity pairs. Ask about ambiguous constraints only if they change which pools qualify.

## Screen

Use `nikiwa:get_yields_pools` with the requested filters. `symbol` matches the complete symbol and `project` takes a slug. Use `stablecoin_only=true` for a general stablecoin screen. For an explicit $10 million floor pass `min_tvl_usd=10000000`. Omitting the floor applies the service default of approximately $500,000. Pass zero for an explicit no-floor request.

Use one request per named chain when comparing chains. The TVL minimum is inclusive. For “above” a threshold, exclude ties after retrieval. Results are ordered by total APY. For highest **base** APY, page with `limit` and `offset` until all matching pools are covered or qualify the ranking by the rows examined. Deduplicate by pool ID. Retain the requested filters on empty results and explain any error before suggesting a broader screen.

## Interpret

- Compare `apy`, `apyBase`, `apyReward` and `tvlUsd` separately. Report missing components as unknown. Total APY already includes any incorporated incentives.
- Match the actual symbol, pool ID and chain. Flag multi-asset exposure and reliance on incentives. A large protocol can contain small pools.
- For requested context, reuse `nikiwa:get_protocol_details` per project. For incident checks use `nikiwa:get_hacks` and disclose its time coverage. Skip additional credit-bearing lookups for a simple ranking.

Give a table by pool with as-of time if available, total APY, base, incentives and pool TVL. For example, a 7% headline with 2% base ranks below a 4% base pool on a base-only screen. Keep quoted annualized rates distinct from realized or guaranteed returns. Nikiwa only reads data and cannot deposit funds.
