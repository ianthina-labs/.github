<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/lockup-light.png">
    <img src="assets/lockup-light.png" alt="Ianthina Labs" width="440">
  </picture>

  <h3>Quantum-safe accounts for Monad.</h3>

  <p>Ianthina upgrades crypto wallets so future quantum computers can't steal the money in them.</p>

  <p>
    <a href="https://github.com/ianthina-labs/ianthina">Monorepo</a> ·
    <a href="https://github.com/ianthina-labs/docs">Docs</a> ·
    <a href="https://github.com/ianthina-labs/brand">Brand</a> ·
    <a href="../SECURITY.md">Security</a>
  </p>
</div>

---

## What we're building

Enough of a quantum computer could work out a wallet's private key from its public key, and any account that has sent a transaction has its public key on-chain. **Ianthina** is a post-quantum account and migration layer for [Monad](https://www.monad.xyz). It lets an account require a quantum-resistant signature *in addition to* today's signature, so funds stay safe even if one of the two schemes is broken.

| Component | What it does |
| --- | --- |
| **Ianthina smart accounts** | Crypto-agile [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337) accounts that verify **hybrid ECDSA + ML-DSA** signatures ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)), with **key rotation** and **guardian recovery**. |
| **Quantum-exposure scanner** | `ianthina-scan` command-line tool that checks addresses for quantum exposure, including batch scans. |
| **TypeScript SDK** | `@ianthina/sdk` for wallets, apps, and custodians that want to integrate Ianthina accounts. |
| **Migration concierge** | A guided flow that moves a user onto a quantum-safe account. |
| **Dashboard** | A macOS-style dashboard for scanning, migrating, and managing keys and guardians. |

### On the roadmap

- **Post-quantum keys for AI agents**: agent identity and payments with post-quantum keys (ERC-8004 / x402).
- **BTC quantum-safe refuge vault**: a place to move bitcoin that is exposed to quantum attacks.
- **Quantum-exposure risk ratings**: ratings that show how exposed an address or protocol is to quantum attacks.

## Repositories

| Repository | Visibility | Purpose |
| --- | --- | --- |
| [**ianthina**](https://github.com/ianthina-labs/ianthina) | Private | Main product monorepo: `contracts/`, `packages/sdk`, `services/scanner`, `apps/web`, `docs/`. |
| [**docs**](https://github.com/ianthina-labs/docs) | Public | Public documentation: overview, architecture, threat model, and roadmap. |
| [**brand**](https://github.com/ianthina-labs/brand) | Public | Official logo marks, lockups, app icons, favicons, and colour palette. |
| [**infra**](https://github.com/ianthina-labs/infra) | Private | CI/CD workflows, deployment configuration, and environments. |
| [**.github**](https://github.com/ianthina-labs/.github) | Public | This organization profile and the default community health files. |

## Status

> **Testnet-only MVP. Not audited.**
>
> Ianthina is an early MVP that runs on **Monad testnet** only. The on-chain ML-DSA verifier is currently a **stub**, and **no part of Ianthina has been audited**. Do not use it with real funds or on mainnet.

Ianthina was formerly codenamed **Aegis**.

## Security

Found a vulnerability? **Please don't open a public issue.** Use GitHub's private vulnerability reporting on the affected repository, or follow [SECURITY.md](../SECURITY.md).

## Contributing

We welcome contributions, security research, and feedback. Start with [CONTRIBUTING.md](../CONTRIBUTING.md) and read our [Code of Conduct](../CODE_OF_CONDUCT.md). For help, see [SUPPORT.md](../SUPPORT.md).

## License

Unless a repository says otherwise, Ianthina Labs code is released under the [Apache License 2.0](../LICENSE). Brand assets are covered separately; see the [brand repository](https://github.com/ianthina-labs/brand#license).
