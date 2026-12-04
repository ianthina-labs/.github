# Security Policy

Ianthina Labs builds wallet-security software, so we take vulnerability reports seriously. Thank you for helping keep Ianthina and its users safe.

## Project status

Ianthina is a **testnet-only MVP**. The on-chain ML-DSA verifier is currently a **stub**, and **nothing has been audited yet**. Please don't use Ianthina with real funds or on mainnet.

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, pull requests, or social media.**

Report privately using **GitHub private vulnerability reporting**:

1. Open the **Security** tab of the affected repository (for example [`ianthina-labs/ianthina`](https://github.com/ianthina-labs/ianthina/security)).
2. Select **Report a vulnerability**.
3. Include as much of the following as you can:
   - the affected component (smart accounts, verifier, key rotation, guardian recovery, scanner, SDK, dashboard, infrastructure);
   - the network (for example Monad testnet) and any contract addresses or commit hashes;
   - steps to reproduce, or a proof of concept;
   - the impact you expect, and any suggested fix.

If private vulnerability reporting isn't available on a repository, open a public issue titled "Security contact request" that **contains no details**, and a maintainer will arrange a private channel.

## What to expect

- **Acknowledgement** within 3 business days.
- An initial assessment and severity rating within 10 business days.
- Updates as we investigate and fix the issue.
- Credit in the release notes or advisory if you'd like it, once a fix is released.

## Scope

**In scope**

- `IanthinaAccount` and related smart contracts (signature validation, hybrid ECDSA + ML-DSA verification, key rotation, guardian recovery, ERC-4337 EntryPoint interaction).
- The quantum-exposure scanner (`ianthina-scan`).
- The TypeScript SDK (`@ianthina/sdk`).
- The migration concierge and dashboard (`apps/web`).
- CI/CD and deployment configuration.

**Out of scope**

- Vulnerabilities in third-party dependencies that don't affect Ianthina (please report those upstream; we still want to know if we ship them).
- Issues that need physical access to a user's device, social engineering, or denial of service through traffic volume.
- Findings on Monad protocol infrastructure itself.

## Safe harbour

We won't pursue legal action against researchers who:

- act in good faith and follow this policy;
- test only on testnets or local environments, and never against other users' accounts or funds;
- avoid privacy violations, data destruction, and service disruption;
- give us reasonable time to fix an issue before disclosing it publicly.

## Bug bounty

We **do not currently run a bug bounty program** and can't promise payment for reports. We do appreciate every good-faith report and will credit researchers who want it.
