# Qmoosa Agentic Hub

## Overview

**Qmoosa Agentic Hub** is an open-source agentic Web3 platform built around the Polkadot ecosystem. It combines Polkadot Hub smart-contract workflows, AI agent automation, x402 machine payments, post-quantum cryptography, multi-wallet support, Conway-based automation, and a production-oriented web interface.

The project is designed around a single-click development and verification workflow while keeping wallet signing and private-key handling outside the AI execution layer.

---

## Core Technologies

### Polkadot Hub

The project targets Polkadot Hub-compatible smart-contract workflows and supports testnet-oriented deployment and verification.

Key components include:

- Solidity smart contracts
- Hardhat-based compilation and testing
- Polkadot Hub TestNet configuration
- Host-mediated wallet signing
- On-chain verification support
- Local simulation separated from real testnet deployment evidence

---

## AI Agentics Toolkit

Qmoosa Agentic Hub includes a dedicated Polkadot-aware AI agentics layer.

Location:

`packages/ai-orchestrator/`

The agent architecture supports:

- Multi-model AI orchestration
- Polkadot-aware tool planning
- Read-only blockchain queries
- Transaction preparation
- Dry-run workflows
- Structured machine-readable output
- Explicit approval before on-chain submission
- Host-managed wallet signing

The AI layer does **not** handle raw private keys, seed phrases, or mnemonics.

---

## Polkadot Agent Toolkit

The project includes:

`packages/ai-orchestrator/src/polkadotAgentToolkit.ts`

The toolkit is designed around the Polkadot `dot` CLI workflow and provides structured plans for:

- Querying chain state
- Inspecting blockchain data
- Encoding calls
- Dry-running operations
- Preparing transaction submission

All mutating operations require explicit user approval and a host-managed signer reference.

---

## Agent Safety Model

The following rules are enforced:

1. Private keys must never enter AI prompts.
2. Seed phrases and mnemonics must never be stored in source code.
3. Secret-bearing CLI arguments are blocked.
4. Read-only operations can be prepared automatically.
5. On-chain submissions require explicit approval.
6. Wallet signing remains host-mediated.
7. Local Hardhat simulations must never be presented as real Polkadot TestNet deployments.

---

## AI Development Resources

The repository is aligned with Polkadot AI-agent development resources.

Important resources include:

- Polkadot Developer Documentation
- Polkadot AI Agent setup guidance
- Polkadot `dot` CLI
- Polkadot Product SDK
- Hardhat development for Polkadot smart contracts

Repository-level agent guidance is available in:

`AGENTS.md`

GitHub Copilot-specific instructions are available in:

`.github/copilot-instructions.md`

---

## x402 Bazaar Protocol

The project integrates an x402 machine-payment layer.

Location:

`packages/x402-bazaar/`

Capabilities include:

- HTTP 402 Payment Required flows
- AI-agent-to-agent payment workflows
- Payment challenges
- Transaction proof submission
- Settlement verification
- Polkadot-oriented payment routing

Protected resources should only be unlocked after payment proof verification.

---

## Post-Quantum Cryptography

Location:

`packages/pqc-security/`

The project includes application-level post-quantum cryptographic protection using ML-DSA-based signatures.

Current verification includes:

- Valid signature verification
- Modified-payload rejection
- Invalid public-key rejection
- Corrupted-signature rejection
- Expired-envelope rejection
- Replay-attack detection

PQC is used as an application security layer and does not replace Polkadot consensus signatures.

---

## Multi-Wallet Support

Location:

`packages/multi-wallet/`

The wallet architecture is designed to support Polkadot ecosystem and EVM-compatible wallet workflows.

Target wallet integrations include:

- Talisman
- SubWallet
- Polkadot.js-compatible wallets
- MetaMask-compatible workflows

The project keeps wallet signing separate from AI reasoning.

---

## Conway Automaton Engine

Location:

`packages/conway-automaton/`

The project includes a Conway Game of Life-based automation engine that can be used to trigger event-driven agent actions.

Potential automation events include:

- Cell-spawn events
- Epoch milestones
- State transitions
- Agent task dispatching
- Autonomous workflow triggers

---

## Smart Contracts

The `contracts/` directory contains the main on-chain components.

### QDOTToken

Flexible token contract supporting controlled minting, burning, pausing, and role-based operations.

### TokenFactory

Allows creation of new token contracts.

### Launchpad

Provides launchpad-oriented functionality including token sales and vesting workflows.

### X402SettlementAdapter

Provides on-chain settlement recording for x402 machine-payment flows.

---

## Verification Pipeline

GitHub Actions automatically runs the repository verification pipeline.

Workflow:

`.github/workflows/verify.yml`

The pipeline verifies:

- Dependency installation
- Polkadot AI agent toolkit integration
- Agent safety rules
- Smart-contract compilation
- Smart-contract unit tests
- PQC security tests
- x402 payment-flow tests
- Web dashboard build

The repository currently uses Node.js 22.x for CI.

---

## Single-Click Automation

The primary automation command is:

```bash
npm run finish
```

The one-click automation performs project-wide verification and checks:

- AI agentics toolkit
- Smart contracts
- PQC
- x402
- Web build
- Testnet deployment readiness
- On-chain verification when a funded host-managed deployer is configured

For standard CI verification:

```bash
npm run verify
```

---

## Polkadot Agent Skill Setup

To bootstrap the Polkadot agent tooling locally:

```bash
npm run agent:setup
```

For Claude Code:

```bash
npm run agent:setup -- --claude
```

To verify the repository agent configuration:

```bash
npm run agent:verify
```

To run agent-specific safety tests:

```bash
npm run agent:test
```

---

## Repository Structure

```text
Qmoosa-Agentic-Hub/
├── apps/
│   └── web/
├── contracts/
├── deployments/
├── packages/
│   ├── ai-orchestrator/
│   ├── conway-automaton/
│   ├── multi-wallet/
│   ├── pqc-security/
│   └── x402-bazaar/
├── scripts/
│   ├── setup-polkadot-agent-toolkit.mjs
│   ├── verify-agent-toolkit.mjs
│   ├── verify-all.mjs
│   ├── verify-onchain.mjs
│   └── one-click-finish.mjs
├── test/
├── AGENTS.md
└── package.json
```

---

## Development Workflow

Recommended workflow:

```bash
npm ci --legacy-peer-deps
npm run agent:verify
npm run agent:test
npm run verify
npm run finish
```

A real Polkadot Hub TestNet deployment additionally requires a funded deployment wallet configured outside the AI prompt layer.

---

## Project Status

Current repository automation includes:

- AI Agentics integration
- Polkadot agent tooling
- Smart-contract test suite
- PQC verification
- x402 verification
- Web build verification
- GitHub Actions CI
- Single-click automation
- Testnet deployment workflow
- Independent on-chain verification support

---

## Security

Never commit:

- Private keys
- Seed phrases
- Mnemonics
- Wallet secrets
- Production credentials

Use environment variables and host-managed wallet signing for deployment operations.

---

## License

Qmoosa Agentic Hub is maintained as an open-source project under the repository's declared license.

---

## Repository

`https://github.com/elon00/Qmoosa-Agentic-Hub`
