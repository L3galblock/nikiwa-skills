# Nikiwa Skills & Plugin

Connect your agent to [Nikiwa](https://nikiwa.com) for read-only blockchain research. The plugin includes ten research workflows and guided setup. Each data lookup uses account credits.

## Install

### Claude Code plugin (recommended)

Install the Nikiwa MCP server and all eleven skills in Claude Code.

```
/plugin install nikiwa --marketplace L3galblock/nikiwa-skills
```

For clients with separate marketplace and installation commands, use the following two steps.

```
/plugin marketplace add L3galblock/nikiwa-skills
/plugin install nikiwa@nikiwa
```

On first use, Claude Code prompts you to authenticate with your Nikiwa account via OAuth.

### Any agent (skill only)

Choose skills for your agent, including `nikiwa-setup` for connecting and authenticating the MCP server.

```bash
npx skills add L3galblock/nikiwa-skills
```

### Manual

Per-client setup instructions (Claude.ai, ChatGPT, Cursor, VS Code, Codex, Gemini CLI, Windsurf, OpenCode, headless agents) live in the [installation docs](https://docs.nikiwa.com/mcp/install).

## What's inside

| Path | Purpose |
| --- | --- |
| `.claude-plugin/plugin.json` | Registers the HTTPS MCP server at `https://pro-api.nikiwa.com/mcp/` |
| `.claude-plugin/marketplace.json` | Marketplace manifest for `/plugin marketplace add` |
| [Guided setup](skills/nikiwa-setup/SKILL.md) | Connect, authenticate and verify access |
| [Wallet investigation](skills/wallet-investigation/SKILL.md) | Trace funding and counterparties |
| [Wallet risk screening](skills/wallet-risk-screening/SKILL.md) | Check risk flags and issuer actions |
| [Transaction forensics](skills/transaction-forensics/SKILL.md) | Reconstruct asset movements and fees |
| [Token due diligence](skills/token-due-diligence/SKILL.md) | Inspect contract controls and deployer history |
| [Portfolio analysis](skills/portfolio-analysis/SKILL.md) | Explain allocation and performance |
| [Token flow analysis](skills/token-flow-analysis/SKILL.md) | Compare whale, smart-money and exchange flows |
| [DeFi market research](skills/defi-market-research/SKILL.md) | Compare protocols, chains and sectors |
| [Yield research](skills/yield-research/SKILL.md) | Screen pools by liquidity and yield components |
| [Polymarket research](skills/polymarket-research/SKILL.md) | Inspect events, exposure and closed outcomes |
| [Hyperliquid trader analysis](skills/hyperliquid-trader-analysis/SKILL.md) | Analyze positions and performance by account |

## Requirements

A Nikiwa account with an active API subscription. Sign up at [nikiwa.com](https://nikiwa.com). Authentication is OAuth (sign in once) or a Bearer [API key](https://docs.nikiwa.com/mcp/api-keys) for headless agents.

## Documentation

- [MCP server overview](https://docs.nikiwa.com/mcp/overview)
- [Installation](https://docs.nikiwa.com/mcp/install)
- [Tool catalog](https://docs.nikiwa.com/mcp/tools)

## License

MIT
