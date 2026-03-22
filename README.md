# stellar-token-launchpad

 
> A no-code/low-code token issuance platform for the Stellar ecosystem —
> deploy SEP-41 compliant fungible tokens with a guided wizard UI and
> manage them via an on-chain metadata registry.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Built with Soroban](https://img.shields.io/badge/Soroban-Rust-orange)](https://soroban.stellar.org)
[![Drips Wave](https://img.shields.io/badge/Drips-Wave%20Program-blue)](https://drips.network)

---

## Overview

Launching a token on Stellar Soroban today requires writing Rust, managing
WASM uploads, and hand-crafting initialization transactions. 
`stellar-token-launchpad` abstracts all of that into a polished,
step-by-step experience:

- 🧙 **No-code wizard** — configure name, symbol, decimals, total supply,
  and initial distribution in a guided UI
- 📋 **SEP-41 compliant** — every deployed token implements the Stellar
  standard fungible token interface
- 🗂️ **On-chain metadata registry** — token logos, descriptions, and
  social links stored and queryable on-chain
- 🔍 **Explore page** — browse all tokens launched through the platform
  with live supply and holder stats

---

## Technical Architecture

### Contracts (Rust / Soroban)
```
TokenFactory
  └── deploys → SEP41Token instances
        ├── mint(to, amount)
        ├── burn(from, amount)
        ├── transfer(from, to, amount)
        ├── allowance / approve
        └── metadata() → name, symbol, decimals

MetadataRegistry
  ├── register(contract_id, metadata)
  ├── update(contract_id, metadata)
  └── get(contract_id) → TokenMetadata
```

### Frontend (Next.js 14 App Router)

| Route | Purpose |
|---|---|
| `/launch` | Multi-step TokenWizard for new token deployment |
| `/manage/[contractId]` | Mint, burn, and distribution controls |
| `/explore` | Browse all registered tokens with live data |

### Key Components

- **`<TokenWizard />`** — 4-step form: Basic Info → Supply Config →
  Distribution → Review & Deploy
- **`<MetadataForm />`** — Upload logo (IPFS via web3.storage), set
  description, links
- **`<DistributionPanel />`** — Allocate initial supply across multiple
  addresses with percentage sliders
- **`<TokenCard />`** — Reusable card showing token avatar, supply, and
  holder count

---

## 🌊 Drips Wave Program

This repository is an **active participant in the
[Drips Wave Program](https://drips.network)** — contributors earn USDC/DAI
rewards for solving clearly scoped GitHub issues.

### How to Participate

1. **Browse Open Issues**
   Head to the [Issues tab](../../issues) and filter by label:
   - 🟢 `drips:trivial` — Fix UI copy, improve form validation messages,
     add loading skeletons (~1–2 hrs)
   - 🟡 `drips:medium` — New wizard step, IPFS metadata upload integration,
     Rust unit tests for registry contract (~4–8 hrs)
   - 🔴 `drips:high` — Token vesting module, airdrop distribution contract,
     full Explore page with Horizon API integration (~1–3 days)

2. **Register on Drips**
   - Visit [drips.network](https://drips.network)
   - Connect your Ethereum-compatible wallet (used for payouts)
   - Search for **`stellar-token-launchpad`** under "Explore"

3. **Claim Your Issue**
   - Comment: `"Claiming via Drips Wave — estimated completion: [X days]"`
   - Maintainer assigns you and registers the bounty on Drips

4. **Submit Your PR**
   - Branch: `feat/vesting-module` or `fix/wizard-step-3-validation`
   - Contract changes must pass `cargo test`
   - Frontend changes must include a Loom or screenshot walkthrough

5. **Earn Rewards**
   Bounty amounts in USDC/DAI are listed on each issue. Payment releases
   automatically on PR merge — no invoices needed.

---

## Project Structure
```
stellar-token-launchpad/
├── contracts/
│   ├── token/                # SEP-41 fungible token contract (Rust)
│   ├── registry/             # On-chain metadata registry contract
│   └── tests/                # Rust contract unit + integration tests
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── launch/       # Token wizard deployment flow
│   │   │   ├── manage/       # Token management dashboard
│   │   │   └── explore/      # Browse all launched tokens
│   │   ├── components/
│   │   │   ├── TokenWizard/  # Multi-step deployment wizard
│   │   │   ├── TokenCard/    # Reusable token display card
│   │   │   ├── MetadataForm/ # IPFS logo + metadata upload
│   │   │   └── DistributionPanel/ # Supply allocation controls
│   │   ├── hooks/            # useTokenFactory, useRegistry, useWallet
│   │   ├── lib/              # Contract clients, IPFS helpers
│   │   └── types/            # Shared TypeScript interfaces
│   └── public/               # Static assets
├── scripts/
│   ├── deploy/               # WASM upload + contract init scripts
│   └── verify/               # Post-deploy verification scripts
├── tests/
│   ├── unit/                 # Frontend hook and util tests
│   └── integration/          # Testnet end-to-end tests
├── docs/                     # SEP-41 reference, architecture diagrams
├── Cargo.toml
└── frontend/package.json
```

---

## Getting Started
```bash
# 1. Build & deploy contracts to Testnet
cd contracts
cargo build --target wasm32-unknown-unknown --release
cd ../scripts/deploy && npx ts-node deploy.ts --network testnet

# 2. Start the frontend
cd ../../frontend
npm install && npm run dev
# Visit http://localhost:3000/launch
```

---

## License

MIT © waveforge-labs contributors
