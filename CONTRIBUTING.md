# Contributing to Ianthina Labs

Thanks for your interest in Ianthina, quantum-safe accounts for Monad. This guide covers how to propose changes across the [Ianthina Labs](https://github.com/ianthina-labs) repositories.

## Before you start

- Ianthina is a **testnet-only MVP**. The on-chain ML-DSA verifier is a stub, and nothing is audited yet.
- **Security issues:** never open a public issue. Follow [SECURITY.md](SECURITY.md).
- By taking part you agree to our [Code of Conduct](CODE_OF_CONDUCT.md).

## Where things live

| Repository | What goes here |
| --- | --- |
| [`ianthina`](https://github.com/ianthina-labs/ianthina) | Product monorepo: contracts, SDK, scanner, dashboard, and in-repo docs |
| [`docs`](https://github.com/ianthina-labs/docs) | Public documentation |
| [`brand`](https://github.com/ianthina-labs/brand) | Brand assets and usage guidance |
| [`infra`](https://github.com/ianthina-labs/infra) | CI/CD and deployment configuration |

## Workflow

1. **Open an issue first** for anything larger than a small fix, so we can agree on the approach.
2. **Fork** the repository (or create a branch if you have write access). Name branches like `feat/short-description` or `fix/short-description`.
3. **Make your change**, with tests where it makes sense.
4. **Open a pull request** against `main` and fill in the pull request template.
5. A maintainer will review it. The default branch requires a pull request and at least one approving review, and history must stay linear, so we merge with **squash** or **rebase**.

## Expectations for changes

- **Smart contracts:** include Foundry tests for new behaviour and edge cases. Call out anything that changes signature validation, key rotation, guardian recovery, or gas usage, and say whether the change needs an audit review. Never commit private keys, mnemonics, or RPC keys.
- **SDK and scanner:** keep public APIs typed and documented, and add tests for new behaviour.
- **Docs:** write plainly and keep status statements accurate. Label anything that is planned but not built.
- **Style:** run the repository's formatter and linter before you push.

## Commit messages

Use short, imperative commit subjects, for example `contracts: add guardian rotation test`. Sign off your commits (`git commit -s`) to certify that you have the right to submit the work under the project's license (the [Developer Certificate of Origin](https://developercertificate.org/)).

## Licensing

Unless a repository says otherwise, contributions are accepted under the [Apache License 2.0](LICENSE).
