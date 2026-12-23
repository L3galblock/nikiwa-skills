# Market series

| Question | Nikiwa lookup | Interpretation |
| --- | --- | --- |
| USDT supply on Tron | `nikiwa:get_stablecoins` with `chain` and an asset slug such as `tether` | Check returned history dates and whether the series was trimmed. Keep token units and USD value separate. |
| USDC share of Ethereum stablecoins | `nikiwa:get_stablecoin_dominance` with `chain` and optional `stablecoin` | The denominator is the chain’s stablecoin supply. A filtered row alone is insufficient to reconstruct the total. |
| Weekly bridge volume | `nikiwa:get_bridges_overview` with `sort_by=weeklyVolume` | Use `monthlyVolume` or `volumePrevDay` for the other windows. Volume does not determine net direction. |
| Recent protocol incidents | `nikiwa:get_hacks` | Search the returned period and match protocol identity. Absence from the page leaves earlier periods open. |
| Funding rounds | `nikiwa:get_raises` with optional exact `category` | Distinguish round size from valuation. Preserve undisclosed amounts. |
| Sector performance | `nikiwa:get_narratives_performance` with `period` of `7d`, `30d`, `1y` or `ytd` | Explain the fully diluted valuation weighting when interpreting returns. |
| Coin prices | `nikiwa:get_coin_prices` with a list of `chain:address` or `coingecko:id` identifiers | Batch assets in one request. The current and 24-hour observations support a daily comparison only. |
