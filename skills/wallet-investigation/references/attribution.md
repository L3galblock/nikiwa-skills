# Attribution and tracing

For “who owns this?” call `nikiwa:get_wallet_profile` once. Read `identity` for account type and label, `platforms` for platform associations and `scam_reports` for reports naming the address. Scam reports are unverified: present them as claims. Quote the source and date when available. Keep conflicts visible. Avoid connecting a pseudonymous wallet to a private individual based on inference.

## Follow one movement

1. Anchor on the chain, hash and transfer index when present. Check token contract, decimals and direction. Separate a zero-value or lookalike transfer from a payment. Compare complete addresses even if the displayed prefixes and suffixes match.
2. Follow the next address only when the question requires another hop. Match the asset, available balance, timing and value. Document splits and fees. A same-sized transfer later is a candidate link. Pooled balances can prevent identifying the original funds.
3. At a router, exchange or bridge, distinguish the immediate contract from the beneficiary. Require a corresponding destination record to cross chains. Stop at pooled custody when allocation is unknown.
4. Sum each economic transfer once. Keep aggregate rankings separate from the individual transactions behind them.

Example conclusion — “The wallet sent 30 ETH to the address labeled as an exchange deposit. The exchange’s internal beneficiary is unknown.” Include the evidence hash in the actual report.
