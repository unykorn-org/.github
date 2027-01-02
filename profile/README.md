# UnyKorn LLC

**Institutional Non-Custodial Settlement, L402/x402 Payment Verification, and Deterministic Multi-Chain Infrastructure**

> **Rails, Not Vaults.** UnyKorn LLC builds non-custodial financial and protocol software infrastructure: sovereign L1 record chains, pay-per-call x402/MPP payment rails, offline cryptographic receipt verifiers, ERC-7540/ERC-3643 RWA smart contract frameworks, and multi-tenant institutional control planes. Build your application on top — we supply the verifiable rails.

---

## 1-Click Developer Packages (`@unykorn-org`)

Zero-dependency Node.js 22 ESM packages and GitHub Actions with `100%` Community Health scores, SSH-signed `v1.0.0` releases, and 1-Click GitHub Codespaces:

| Package | Release | 1-Click Codespaces | Instant `npx` / Action Quickstart |
|---|---|---|---|
| [`unykorn-org/x402-quickstart`](https://github.com/unykorn-org/x402-quickstart) | `v1.0.0` | [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/unykorn-org/x402-quickstart) | `npx github:unykorn-org/x402-quickstart doctor` |
| [`unykorn-org/unykorn-chain-sdk`](https://github.com/unykorn-org/unykorn-chain-sdk) | `v1.0.0` | [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/unykorn-org/unykorn-chain-sdk) | `npx github:unykorn-org/unykorn-chain-sdk chains` |
| [`unykorn-org/x402-ci-gate`](https://github.com/unykorn-org/x402-ci-gate) | `v1.0.0` | [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/unykorn-org/x402-ci-gate) | `npx github:unykorn-org/x402-ci-gate --path .` |

---

## Verified Production Domains & Endpoints

| Surface | Endpoint | Status |
|---|---|---|
| **Corporate Domain** | `https://unykorn.org` | DNS-verified on GitHub (`@unykorn-org`) |
| **Genesis402 Pay-Per-Call Protocol** | `https://genesis402.com` | DNS-verified · Live x402 / MPP gateway |
| **Genesis402 One** | `https://one.genesis402.com` | Live · Run by Genesis402 DAO LLC · [What's proven](https://one.genesis402.com/proven.html) |
| **UnyKorn Record Chain & Infrastructure** | `https://unykorn.ai` | DNS-verified · Besu L1 gate (`eip155:37332`) & explorer |
| **DigitalGiant Ecosystem** | `https://digitalgiant.xyz` | DNS-verified · Institutional launch surface |
| **Hosted Streamable HTTP MCP** | `https://twin.unykorn.org/mcp` | Live autonomous agent settlement endpoint |

---

## 30-Second Runtime Quickstart

### 1. Model Context Protocol (`genesis402-mcp@0.4.0`)

```bash
npx -y genesis402-mcp@0.4.0
```

Or run the published container image with OCI provenance:

```bash
docker run -i --rm ghcr.io/fthtrading/genesis402-mcp:0.4.0
```

### 2. Claude Code Plugin (`genesis402-plugins`)

```text
/plugin marketplace add FTHTrading/genesis402-plugins
/plugin install genesis402@genesis402
```

### 3. CI/CD Receipt & Settlement Verifiers

```yaml
- uses: FTHTrading/btc402-verify@main
- uses: FTHTrading/402-truth@main
```

---

## Open-Source Protocol Rails (`@FTHTrading`)

Our verified public software rails are maintained alongside [`@FTHTrading`](https://github.com/FTHTrading) with 100% Community Health scores, SSH-signed commits and tags, strict `main` branch protection, and cryptographic provenance:

| Repository | Release | Capability | License |
|---|---|---|---|
| [`FTHTrading/genesis402-agent-kit`](https://github.com/FTHTrading/genesis402-agent-kit) | `v0.4.0` | `genesis402-mcp@0.4.0` (npm + Official MCP Registry + GHCR) with caller-signed quote guard on Base and XRPL | All rights reserved |
| [`FTHTrading/genesis402-plugins`](https://github.com/FTHTrading/genesis402-plugins) | `v1.1.0` | Live Claude Code plugin and framework adapters (ElizaOS, Coinbase AgentKit, LangChain, OpenClaw) | All rights reserved |
| [`FTHTrading/genesis402-stellar-facilitator`](https://github.com/FTHTrading/genesis402-stellar-facilitator) | `v1.0.0` | Non-custodial x402 payment facilitator for Stellar USDC via Soroban auth entries and atomic settlement | Apache-2.0 |
| [`FTHTrading/btc402-verify`](https://github.com/FTHTrading/btc402-verify) | `v1.1.0` | Zero-dependency verifier, CLI, and GitHub Action for btc402 Ed25519 receipts and Base USDC settlement | All rights reserved |
| [`FTHTrading/402-truth`](https://github.com/FTHTrading/402-truth) | `v1.1.0` | `genesis402-receipt-v1` offline verifier, specification, and GitHub Action for RFC 6962 inclusion proofs | All rights reserved |
| [`FTHTrading/truth-adapters-`](https://github.com/FTHTrading/truth-adapters-) | `v0.1.0` | Translation-only observation adapters, x402-gated witness gateway, and MCP server on frozen truth schema | All rights reserved |

---

## Institutional Engineering Standards

1. **Rails, Not Vaults:** Strict non-custodial architecture with zero omnibus vaults, pooled custody, or unlicensed broker-dealer logic.
2. **Integer-Only Settlement Math:** Token, fee, cap-table, and settlement paths enforce deterministic integer arithmetic (`uint256`, `u128`/`i128`, `BigInt`) with explicit rounding.
3. **Supply-Chain & Secret Hygiene:** Mandatory SSH commit/tag signing, SHA-pinned GitHub Actions, Secret Scanning, Push Protection, Dependabot automated security updates, and Private Vulnerability Reporting.

---

## Commercial Licensing, GitHub Sponsors & Contact

| Channel | Scope | Link / Contact |
|---|---|---|
| **GitHub Sponsors (Monthly & One-Time)** | `$25/mo`, `$250/mo`, `$1,500/mo`, `$5,000/mo` retainers + `$500` / `$2,500` / `$10,000` engagements | [Sponsor @FTHTrading](https://github.com/sponsors/FTHTrading) |
| **Pay-Per-Call Settlement API** | Metered Base USDC (`eip155:8453`) calls across 380 OpenAPI endpoints | `https://genesis402.com` |
| **Enterprise Licensing & Advisory** | Private RWA/TEV/Carbon/Control-Plane evaluation and custom deployment | `support@unykorn.org` / `kevan.burns@fthtrading.com` |
| **Security Disclosures** | Coordinated vulnerability reporting | `security@unykorn.org` |
