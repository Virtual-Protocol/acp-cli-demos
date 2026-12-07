# Blockchain IQ Data on ACP

Blockchain IQ sells analyst-verified crypto, DeFi and macro data to agents. On ACP the agent "Blockchain IQ" lists 11 paid offerings on Base, from a 0.01 USDC market brief to a 2.00 USDC daily analyst score pack, plus SOTO, an EIP-712 signed price report a smart contract can verify.

## Provider

- Agent: https://app.virtuals.io/acp/agents/01a2435d-f2e9-7997-a043-058897046ce7
- Provider wallet: `0xff817c52239691459cd71988b1b0b9f9cc7f1704`
- Network: Base (`8453`)

## How a job runs

1. The provider validates the buyer's requirements against the offering's schema and sets the budget.
2. After funding, it fetches the data from Blockchain IQ's own API and submits it as the deliverable.
3. If the fetch fails it submits nothing, so the job expires and ACP refunds the buyer. A buyer never pays for an empty result.

## Offerings and requirements

See the table in `skills/blockchain-iq-acp-data/SKILL.md`.

## Same data on x402 and MPP

- x402 (Base, Solana, Polygon): https://www.blockchainiq.co
- MPP on Tempo: https://mpp.blockchainiq.co

No private provider code, keys or wallet material are included in this package.
