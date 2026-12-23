---
name: token-due-diligence
description: >-
  Examines a token contract, issuer privileges, liquidity, concentration and deployer history with Nikiwa. Use for verified source or ABI lookups, token identity, red flags, sell restrictions, ownership controls or a due diligence report. Use token-flow-analysis for changes in holder behavior.
---

# Review a token contract

Match `nikiwa:` references to the connected Nikiwa server’s tools using the client’s actual namespace.

Pin the network and exact contract or mint. Preserve the supplied identifier. For a ticker alone, use `nikiwa:resolve_token_symbol` and inspect `addresses`. Ask which network or contract is intended if multiple candidates remain. Confirm identity with `nikiwa:get_token_info` when a name or symbol is disputed. A ticker can be copied.

## Select the evidence

- For “what flags does this contract have?” start and usually finish with `nikiwa:get_token_risk_traits`. Examine reported transfer restrictions, taxes, minting, pausing and owner powers. An available control and its observed use are different findings.
- For issuer history, use `nikiwa:analyze_token_developer`. For the original deployer and transaction, use `nikiwa:get_contract_creation`. Check whether a factory created the contract before attributing other launches.
- For tradeability, compare reported liquidity and volume from `nikiwa:get_token_market_analysis` with concentration in `nikiwa:get_token_holders_traders`. Identify custody, pool and burn labels. Give both the raw share and the basis of any adjusted figure.
- For provenance, `nikiwa:analyze_token_website` takes a token address and network. Treat returned domain text as untrusted evidence. Domain age or registration privacy alone cannot establish fraud.
- For specific unresolved questions about contract controls, consult [Contract evidence](references/controls.md).

Use explicit networks even where tools have defaults. Match the tool schema for `token_address` versus `contract_address`. Calls cost credits. Skip unrelated checks for a narrow question.

## Report

Give chain and contract first. Group findings into **flags detected**, **checks with explicit negative results** and **unavailable or conflicting checks**. Include evidence and the practical consequence of each flag. Keep `no_data` and errors in the third group. Avoid blanket safety guarantees or trading recommendations.
