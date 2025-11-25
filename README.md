# sBTC-ChainIPProtect

A small Stacks (Clarity) smart-contract project that provides an implementation related to "sBTC Chain IP Protect". This repository includes the contract source in `contracts/`, automated tests in `tests/`, and configuration for Clarinet and local devnet settings.

## Repository layout

- `contracts/` — Clarity smart contract(s). The primary contract is `sBTC-ChainIPProtect.clar`.
- `tests/` — TypeScript test(s) using Clarinet/Vitest (example: `sBTC-ChainIPProtect.test.ts`).
- `Clarinet.toml` — Clarinet configuration for testing and local networks.
- `settings/Devnet.toml` — Devnet settings used by Clarinet.
- `package.json`, `tsconfig.json`, `vitest.config.js` — JS tooling and test configuration.

## Quick overview

This project uses Clarinet to compile and test Clarity smart contracts. Tests are written in TypeScript and use the Clarinet testing harness to exercise contract functions and behaviors.

## Requirements

- Node.js (recommended: 16.x or newer)
- npm (or yarn)
- Clarinet (install via Cargo / prebuilt binaries). See Clarinet docs: https://github.com/hirosystems/clarinet

Note: If you don't have Clarinet installed, you can install it from the upstream project or use the provided devnet settings to run tests via the npm scripts if available.

## Setup

1. Install Node dependencies:

```bash
npm install
```

2. Ensure Clarinet is installed and on your PATH. You should be able to run:

```bash
clarinet --version
```

## Running checks and tests

- To run Clarinet contract checks (compilation/lint style checks):

```bash
clarinet check
```

- To run the TypeScript tests (via npm):

```bash
npm test
```

There are some convenience tasks set up in the workspace (for VS Code) that run the above commands.

## Important files

- `contracts/sBTC-ChainIPProtect.clar` — main Clarity contract source.
- `tests/sBTC-ChainIPProtect.test.ts` — example tests exercising contract functionality.
- `Clarinet.toml` — clarinet configuration (networks, wallets, etc.).
- `settings/Devnet.toml` — local devnet settings used during tests.

## Development notes

- Tests use Clarinet's test harness; writing new tests follows the same pattern as the existing `tests/*.test.ts`.
- Keep contract changes small and add tests covering both success and failure cases for important flows.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Add/adjust tests as necessary.
4. Submit a pull request with a clear description of changes and rationale.

## License

Specify your license here (e.g., MIT). If you don't have a license yet, add one to the repository root as `LICENSE`.

## Contact

If you need help or want to collaborate, open an issue or contact the repository owner.

---

README generated and added to the repository.
