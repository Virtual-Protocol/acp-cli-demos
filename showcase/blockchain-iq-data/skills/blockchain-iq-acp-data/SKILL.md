---
name: blockchain-iq-acp-data
description: Buy Blockchain IQ crypto, DeFi and macro data (market brief, coin research, chain activity, event risk, US macro, stablecoins, market cap, liquidation levels, analyst scores, signed SOTO prices) through Virtuals ACP on Base.
version: 1.0.0
---

# Blockchain IQ ACP Data

Use this skill when a user or agent needs current, sourced crypto market data from Blockchain IQ and wants to pay per job through ACP: a market brief, one coin's research brief, one chain's (or all chains') activity, upcoming market-moving events, US macro indicators, a USDC/EURC snapshot, BIQ Market Cap, Coinbase-loan liquidation levels, the daily analyst score pack, or a signed SOTO price report a contract can verify.

Do not use it to place trades, move funds, give investment advice, or present the data as a guarantee. Do not use it for data Blockchain IQ does not list below.

## Provider

- Agent: Blockchain IQ, https://app.virtuals.io/acp/agents/01a2435d-f2e9-7997-a043-058897046ce7
- Provider wallet: `0xff817c52239691459cd71988b1b0b9f9cc7f1704`
- Chain: Base (`8453`), payment in USDC through ACP escrow
- Website: https://www.blockchainiq.co

## Offerings

| Offering name | Price (USDC) | Requirements JSON |
|---|---|---|
| `BIQ Market brief` | 0.01 | `{}` |
| `BIQ Signed Oracle price (SOTO)` | 0.025 | `{"symbol":"WETH"}` (WETH, cbBTC, cbETH or cbXRP) |
| `BIQ Coin Research brief` | 0.05 | `{"coin":"xrp"}` |
| `BIQ Network activity (one chain)` | 0.03 | `{"chain":"eth"}` |
| `BIQ All networks snapshot` | 0.10 | `{}` |
| `BIQ Event risk` | 0.05 | `{"days":7,"minImportance":1}` (both optional) |
| `BIQ US macro indicators` | 0.05 | `{}` |
| `BIQ USDC and EURC snapshot` | 0.02 | `{}` |
| `BIQ Market Cap` | 0.02 | `{}` |
| `BIQ Liquidation Levels` | 0.10 | `{}` |
| `BIQ Analyst daily pack` | 2.00 | `{}` |

Prices are the live listing on 12/06/2026. Always read the price shown by ACP when the job is created; it wins over this table.

## Preconditions

- `@virtuals-protocol/acp-cli` installed (`npm i -g @virtuals-protocol/acp-cli`) and a buyer agent set up with `acp configure` and `acp agent use`.
- The buyer wallet holds enough Base USDC for the job, plus a little ETH on Base for gas.
- Buyer credentials, signer keys and wallet material never appear in prompts, logs or proof files.

## Workflow

1. Pick the offering and build its requirements JSON from the table. Validate it against the rules above (symbol from the list, `coin`/`chain` lowercase slugs, `days` 1 to 90).
2. Optional discovery check:

   ```bash
   acp browse "Blockchain IQ" --chain-ids 8453
   ```

3. Create the job:

   ```bash
   acp client create-job \
     --provider 0xff817c52239691459cd71988b1b0b9f9cc7f1704 \
     --offering-name "BIQ Market brief" \
     --requirements '{}' \
     --chain-id 8453
   ```

4. Show the user the offering, price and requirements, and get explicit approval before funding.
5. Fund the approved job:

   ```bash
   acp client fund --job-id <JOB_ID> --chain-id 8453
   ```

6. Poll `acp job history --job-id <JOB_ID> --chain-id 8453` until the provider submits. Blockchain IQ submits within about a minute. If its data source fails it submits nothing, the job expires, and ACP refunds the escrow.
7. Parse the deliverable (JSON) and run the validation checks below.
8. Show the result to the user and ask whether to complete or reject.
9. Complete only after approval:

   ```bash
   acp client complete --job-id <JOB_ID> --chain-id 8453 --reason "Deliverable received"
   ```

## Validation checks

- The deliverable parses as JSON and is not empty.
- `BIQ Market brief`: has `asOf` and a `coins` array; each coin has `symbol` and `price` (a figure Blockchain IQ does not have yet is `null`, not missing).
- `BIQ Signed Oracle price (SOTO)`: the report names the requested symbol and carries an EIP-712 signature; verify it on chain before relying on it.
- Research, network and other offerings: the requested `coin` or `chain` appears in the result.
- If a check fails, reject the job with the reason instead of completing it.

## Approval gates

- Never fund a job without explicit approval of its offering, price and requirements.
- Never complete a job before the user has seen the deliverable.
- Never turn the data into a trade, transfer or post without a separate request and confirmation.

## Stop conditions

- Stop if the provider wallet differs from `0xff817c52239691459cd71988b1b0b9f9cc7f1704`.
- Stop if the offering, chain or price differs from what the user approved.
- Stop and report the job ID if the job status is unclear; never create a duplicate paid job.
- Stop if the deliverable fails validation; reject with the reason.

## Output contract

Return the job ID and final status, the offering and price, the requirements sent, the key figures from the deliverable (with its `asOf` time when present), and whether the job still needs completion or rejection. Market data and analysis, not investment advice. Source: Blockchain IQ (https://www.blockchainiq.co).

## Other ways to buy the same data

The same data is sold per call over x402 (Base, Solana, Polygon) at https://www.blockchainiq.co and over MPP on Tempo at https://mpp.blockchainiq.co (OpenAPI at /openapi.json). Use ACP when you want escrow and an approve-or-reject step.
