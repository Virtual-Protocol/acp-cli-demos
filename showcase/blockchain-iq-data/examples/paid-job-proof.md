# Paid ACP job proof

Two paid jobs completed through ACP on Base on 12/05/2026. Each was created by a separate buyer agent, funded into ACP escrow, submitted by the Blockchain IQ provider, inspected by the buyer and completed.

## Job 83181: `BIQ Market brief` (0.01 USDC)

Request:

```json
{}
```

Provider log (redacted):

```text
18:09:50Z job 83181 budget_set  offering="BIQ Market brief" price=0.01
18:10:23Z job 83181 submitted   bytes=1335
18:10:44Z job 83181 completed   reason="Approved"
```

## Job 83182: `BIQ Signed Oracle price (SOTO)` (0.025 USDC)

Request:

```json
{"symbol":"WETH"}
```

Provider log (redacted):

```text
18:14:39Z job 83182 budget_set  offering="BIQ Signed Oracle price (SOTO)" price=0.025
18:16:04Z job 83182 submitted   bytes=29224
18:17:33Z job 83182 completed   reason="Approved"
```

## Public verification

- Agent: https://app.virtuals.io/acp/agents/01a2435d-f2e9-7997-a043-058897046ce7
- Provider wallet: `0xff817c52239691459cd71988b1b0b9f9cc7f1704`
- ACP v2 job contract on Base: `0x238E541BfefD82238730D00a2208E5497F1832E0` (`getJob(83181)`, `getJob(83182)`)
- Network: Base (`8453`)

Buyer credentials, signer keys, wallet material and private provider configuration are not included.
