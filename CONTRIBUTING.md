# Contributing

Thanks for taking the time to contribute.

## Before you start

- Check open issues and pull requests so work isn't duplicated.
- For anything larger than a small fix, open an issue first and describe the change.
- Security problems: do **not** open a public issue. Follow the [Security Policy](SECURITY.md).

## Workflow

1. Fork the repository and create a branch from `main` (`fix/...`, `feat/...`, `docs/...`).
2. Keep each pull request to one change.
3. Run the repository's tests and checks before opening the PR. All CI checks must pass.
4. Sign your commits (SSH or GPG). Unsigned commits may not be merged.
5. Open the pull request using the template and link the related issue.

## Code rules

- Financial and token amounts use integer math only (`uint256`, `u128`/`i128`, `BigInt`). No floating point in settlement paths.
- No custody logic: these repositories are non-custodial software.
- Never commit secrets, keys, or `.env` files. Use `.env.example` for configuration examples.
- Add or update tests for any behavior change.

## Commit messages

Short, plain summaries in the imperative: `Fix receipt digest for empty memo`, `Add Stellar testnet config`.

## License

By contributing, you agree your contribution is licensed under the license of the repository you are contributing to.
