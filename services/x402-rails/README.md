# @reinconsole/x402-rails

The real payment rails for **[Rein](https://github.com/reinconsole/rein)** — [x402](https://www.x402.org) on Base and Base Sepolia. An EIP-3009 payer that signs real USDC payments (gasless for the agent — the facilitator submits the tx), an HTTP client for any x402 facilitator (the hosted x402.org one by default), a strict x402-v1 in-process vendor, and an on-chain indexer that reconciles USDC transfers back to the exact intents the policy engine allowed.

> **Status: v0.9 — early open-source infrastructure, live on Base mainnet.** Real USDC settled on Base Sepolia through the hosted facilitator — no API key needed. APIs may change before 1.0.

## Install

```bash
npm install @reinconsole/x402-rails
```

## What's in it

```ts
import {
  createX402Payer,     // EIP-3009/EIP-712 signer — plugs into @reinconsole/sdk's guard as its `payer`
  FacilitatorClient,   // verify/settle against the hosted x402.org facilitator
  OnchainIndexer,      // getLogs polling; reconciles transfers to intents via the nonce memo
  createRealVendor,    // strict x402-v1 in-process vendor
  intentNonce,         // keccak256(intent.id) — the on-chain memo
  TESTNET, MAINNET, profileFor, // network profiles: chain id, USDC, EIP-712 domain, facilitator
  discoverResources,   // PayAI's public catalog, filtered to a profile's chain + USDC
  generateWallet, createBaseSepoliaClient, getUsdcBalance, // wallet + chain helpers
} from '@reinconsole/x402-rails';
```

- **Gasless for the agent.** The payer signs an EIP-3009 `transferWithAuthorization`; the facilitator submits the transaction and pays gas. A funded USDC balance is all the agent wallet needs ([free testnet USDC](https://faucet.circle.com)).
- **An on-chain memo, no fuzzy matching.** The authorization nonce is derived as `keccak256(intent.id)`; USDC emits it back in `AuthorizationUsed` on settlement, so the indexer reconciles each transfer to the exact intent the engine allowed — and flags everything else from managed wallets as **shadow spend**.
- **The hosted facilitator, for free.** `FacilitatorClient` speaks the x402.org dialect (`DEFAULT_FACILITATOR_URL`, no API key). The same client powers [`@reinconsole/gate`](https://www.npmjs.com/package/@reinconsole/gate)'s real-rails settlement via `facilitatorClientRails`.
- **A network is a profile.** `createX402Payer({ profile })` signs only for that profile's chain and USDC contract, and throws `unsupported_network` / `unsupported_asset` for anything else — a testnet install cannot be tricked into a mainnet signature. `MAINNET` defaults to Coinbase's CDP facilitator (`createProfileFacilitator`, `cdpAuthHeaders`); pass any other facilitator URL, such as PayAI's keyless one, to `FacilitatorClient`.
- **Wire schemas included** — payment payloads, verify/settle responses, header codecs; all zod-validated.

## Bring your own wallet (Coinbase CDP, Privy, Turnkey, ...)

`createX402Payer` takes either a raw `privateKey` (local custody) or an injected `account` — anything with a viem account's `address` + `signTypedData`, which every major wallet provider produces via viem's `toAccount` bridge. Custody stays with the provider; the payer never sees a key, and the signed envelope is byte-identical to the local-custody path.

```ts
import { CdpClient } from '@coinbase/cdp-sdk';
import { toAccount } from 'viem/accounts';
import { createX402Payer } from '@reinconsole/x402-rails';

const cdp = new CdpClient(); // reads CDP_API_KEY_ID / CDP_API_KEY_SECRET / CDP_WALLET_SECRET
const wallet = await cdp.evm.getOrCreateAccount({ name: 'my-agent' });

const payer = createX402Payer({ account: toAccount(wallet) });
// createGuard({ ..., payer }) — every payment now signs inside CDP, governed by Rein policy.
```

Behind a TLS-intercepting proxy or antivirus, point Node at your local root CA (`NODE_EXTRA_CA_CERTS`) before any live run.

The [monorepo](https://github.com/reinconsole/rein)'s Sepolia demos run this end to end — a guarded $0.01 payment settled on-chain, then a guard-bypassing payment caught by the indexer.

MIT © Rein contributors · [Repository](https://github.com/reinconsole/rein) · [Issues](https://github.com/reinconsole/rein/issues)
