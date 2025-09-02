# Copilot instructions — ultimate-F.L.A.

Purpose: give a coding agent the minimal, actionable context to be immediately productive in this repository.

1) Big picture (what to edit)
- This repo is a Flash Loan Arb project built around a Hardhat TypeScript workspace (see `FLA/` and `hardhat/`).
- Major areas:
  - `FLA/` — primary Hardhat project (contracts, ignition modules, scripts, ts tests using `viem`).
  - `bot-core/` — trading logic (expected `src/` modules that orchestrate on-chain calls).
  - `ai-agents/` — prompts/configs for automation and agents.
  - `tests/` — higher-level or integration tests for non-contract code.
  - `.github/workflows/` — CI manifests (see `manual.yml`).

2) Key patterns & conventions (discoverable rules)
- Solidity version: `0.8.28` (see `hardhat.config.ts`).
- Tests: two types coexist:
  - Solidity/Foundry-style tests under `contracts/*.t.sol`.
  - TypeScript integration tests using `node:test` + `viem` under `hardhat/test` (example: `hardhat/test/Counter.ts`).
- Deployments use Hardhat Ignition modules in `ignition/modules` (example: `ignition/modules/Counter.ts`).
- Local network simulation includes two chain types: `hardhatMainnet` (L1) and `hardhatOp` (OP). Use `chainType` consistently.
- Secrets: `SEPOLIA_PRIVATE_KEY` and `SEPOLIA_RPC_URL` are configured via `hardhat/configVariable` — don't hardcode keys; prefer `npx hardhat keystore set`.

3) Common commands (copy-paste ready)
To run tests (from repo root or `FLA/`):
```bash
cd FLA
npx hardhat test
# to run only solidity or node:test suites
npx hardhat test solidity
npx hardhat test nodejs
```

To deploy the Ignition module (local):
```bash
npx hardhat ignition deploy ignition/modules/Counter.ts
```
To deploy to Sepolia (requires setting key):
```bash
npx hardhat keystore set SEPOLIA_PRIVATE_KEY
npx hardhat ignition deploy --network sepolia ignition/modules/Counter.ts
```

4) Files to consult when making changes
- Contract source and tests: `FLA/contracts/Counter.sol`, `FLA/contracts/Counter.t.sol` and `hardhat/test/Counter.ts`.
- Config & build: `FLA/hardhat.config.ts`, `FLA/package.json`, `FLA/tsconfig.json`.
- Deployment automation: `FLA/ignition/modules/Counter.ts`, `FLA/scripts/send-op-tx.ts` (shows `viem` usage and `network.connect` with `chainType: "op"`).
- Trading logic: `bot-core/README.md` (expected `src/` layout) — search here for orchestration code when present.
- Agent prompts/configs: `ai-agents/README.md` (look for `prompts/` and `configs/`).

5) Integration & runtime notes the agent must preserve
- `viem` is used for contract deployment and assertions instead of ethers in TypeScript tests; use `viem` client patterns when editing tests or scripts.
- Scripts and tests assume presence of `artifacts/` and `publicClient/walletClients` from `viem`/hardhat tooling — avoid deleting artifact shape changes.
- Artifacts/build-info live in `FLA/artifacts/` (do not commit secrets there). `.gitignore` already excludes `artifacts/`, `cache/`, `coverage/`.

6) Pull request / CI behaviour hints
- Workflows live in `.github/workflows/` — use `manual.yml` as the template for CI; expect tests to run via `npx hardhat test` in CI.

7) Quick examples for edits
- When adding a new contract, add its TypeScript test in `hardhat/test` using `viem.deployContract("MyContract")` and `viem.assertions` for events (see `Counter.ts`).
- When adding a network, update `hardhat.config.ts` profiles and add any `configVariable("MY_VAR")` uses so keystore + CI secrets can be wired.

8) What not to change without CI run
- Do not change `hardhat.config.ts` network names or `chainType` values without running the `node:test` suite — tests rely on those names.

If anything here is unclear or you want more depth (examples for `bot-core` wiring, CI YAML, or adding a sample agent prompt), tell me which area to expand and I will iterate.
