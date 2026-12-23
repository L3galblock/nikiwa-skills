---
name: nikiwa-setup
description: >-
  Connects, authenticates and troubleshoots the Nikiwa MCP server. Use for first-run onboarding, installation, missing tools, expired sign-in or a connection test. For a working connection, answer research requests directly.
---

# Connect Nikiwa

Match `nikiwa:` references to the connected Nikiwa server’s tools using the client’s actual namespace.

Check the client's connected servers and available Nikiwa tools. If already connected, skip installation. On first run, explain that Nikiwa reads public blockchain and market data using account credits. Offer a relevant starting question, such as “Who are the largest counterparties of vitalik.eth on Ethereum?” Wait for the user’s choice before spending credits.

## Connect or reconnect

- For an installed Nikiwa plugin, use its existing server entry and the client’s Connect or Authenticate action. Complete the browser sign-in and consent in Nikiwa. Keep passwords, verification codes, API keys and OAuth callback URLs in the client’s secure interface.
- For a standalone skill installation, add a Streamable HTTP server named `nikiwa` at `https://pro-api.nikiwa.com/mcp/`. Prefer the client's OAuth flow. For manual setup, see [Client setup](references/clients.md).
- To check discovery, look for `nikiwa:resolve_name` and `nikiwa:get_wallet_token_holdings`. A client with resource support can read `nikiwa://status` for readiness, `nikiwa://chains` for chain aliases and `nikiwa://usage` for tool guidance.
- If asked for a live test, resolve `vitalik.eth` with `nikiwa:resolve_name` once and show the returned address. Distinguish tool discovery from a successful authenticated result. Reuse an existing successful call when available.

## Troubleshoot

For a 401, reconnect the existing entry. For a plan or credit error, relay the reported limit and reset time when present. For throttling, respect the retry delay. A successful `no_data` response means the lookup found no matching records. Check the identifier and chain before retrying. Never request a wallet seed phrase or signing key.

For quick lookups, use one matching tool where possible. Resolve ENS/SNS with `nikiwa:resolve_name` or a symbol with `nikiwa:resolve_token_symbol` before dependent calls. For deeper work, use the workflow matching the user's question.
