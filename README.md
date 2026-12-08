---
author: MU JIAN
last_modified_by: MU JIAN
date: 2026-12-08
---
# AgentPay Guard

Capped and Revocable Delegated Payments for AI Agents. MSBD5017 final project, team Mu Jian and Chen Youyang.

This is a clean submission source snapshot prepared from development commit `e1e0c3b25fe5f533695b3d15438eeaf513ae1871`. It contains the stable payment, fee-preview, recovery and billing features plus an optional local prepaid-call-pack experiment. It excludes development Git history, private runtime files, personal reports, course handouts and presentation files.

Public submission repository: https://github.com/jianmuv-gif/MSBD5017-AgentPay-Guard . This standalone clean snapshot contains all code needed for local assessment; the original private development repositories are not required.

## Scope and limitations

The project binds an Agent to a Principal-controlled policy with a fixed recipient and API resource, total purchase budget, per-payment limit, validity period and revocation. The Solidity policy escrows native test ETH. A paid API issues an HTTP 402 quote, and a locally configured Agent signs the permitted spend. A keyless gateway verifies the canonical payment event and confirmations before delivering data.

The HTTP payment envelope is project-specific; standard x402 compatibility is not claimed. Wallet attribution is not formal KYC. The strict gateway holds no Principal or Agent signing key, while local demonstration coordinators hold disposable roles in one process. These demonstrations do not establish operating-system isolation.

Revocation blocks spends that execute after it. It does not reverse an already settled purchase. Recovery reuses the same signed transaction and purchase result, and does not create replacement spend. Included reverted transactions may still consume gas. Configured L2 confirmations are not Ethereum L1 finality.

The new purchase center separates API price from gas, previews fees and balances, rechecks client thresholds before signing, shows recorded purchase states and exports exact bills. Client fee guards are not an on-chain final-fee hard cap and cannot constrain a compromised signing key. On Base, execution, L1 data and operator components are accounted for; missing fee data remains unknown.

The optional fixed ten-call pack buys ten rights in one spend and meters signed requests in the merchant's SQLite ledger. Repeated requests return the cached result without consuming another unit. Paid rights remain usable after later payment revocation; there is no automatic merchant refund. Merchant metering and delivery remain trust assumptions. This extension has been validated locally, not deployed as a new public-testnet feature.

## Install

Use Python 3.11 or later. The most recent full validation used macOS and Python 3.12.11. Node/npm are needed only if recompiling Solidity; normal local tests use the checked-in compiled artifacts.

macOS or Linux:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m pytest -q
```

Windows PowerShell:

```powershell
python -m venv .venv
& .\.venv\Scripts\python.exe -m pip install -r requirements.txt
& .\.venv\Scripts\python.exe -m pip check
& .\.venv\Scripts\python.exe -m pytest -q
```

`requirements.txt` includes the pinned direct dependencies and `requirements-chain.txt`. `requirements.lock.txt` records the prior verified macOS environment, including transitive versions; it is an environment record, not a guarantee of wheel availability on every platform.

No model API key, wallet, faucet account or test ETH is needed for the local tests and demonstrations. Local tests bind loopback HTTP ports. No public-chain transaction is sent by the default local commands.

## Compile the contracts

From the repository root:

```sh
npm install --prefix ../solidity-tools solc@0.8.30
node contracts/compile.cjs ../solidity-tools/node_modules/solc
python -m pytest -q tests/test_evm_contract.py
```

Compiler: `0.8.30+commit.73712a01`, optimizer enabled with 200 runs, Paris EVM target. Artifacts contain source SHA-256, ABI, creation bytecode and runtime bytecode. The loader rejects a source/artifact hash mismatch. See [contract details](contracts/README.md). The adversarial recipient fixtures are used for local tests, not deployed by the public deployment script.

## Run the local workflows

```sh
# Original simulated-payment workflow and a local Solidity/HTTP demo
python demo.py
python scripts/demo_chain.py

# Five controlled policy/recovery scenarios
python run_feedback_lab.py
# Open http://127.0.0.1:8025

# Stable purchase center: previews, original-purchase recovery, bills
python run_agent_center.py --local-demo
# Open http://127.0.0.1:8026

# Optional fixed ten-call-pack experiment
python run_prepaid_center.py
# Open http://127.0.0.1:8028/prepaid
```

Each local EVM runner deploys actual checked-in Solidity bytecode to a disposable in-process chain. Restarting that runner creates a new chain and ignored runtime directory. Default funds and API data are synthetic. The demos do not evaluate a live language model or real commercial data pricing. Stop a server with Ctrl+C; if a port is busy, use the runner's `--port` option rather than stopping someone else's process.

For controlled recovery examples:

```sh
python run_agent_center.py --local-demo --demo-drop-first-delivery
python run_prepaid_center.py --demo-drop-first-delivery --demo-drop-first-use-response
```

## Reproduce validation

```sh
python -m pytest -q
python scripts/verify_agent_center.py
python scripts/verify_prepaid_packs.py
```

The latest development snapshot passed **400 tests** with no failures, errors or skips: 349 stable tests plus 51 prepaid-extension tests. The stable center passed 11 real loopback HTTP checks, and the prepaid comparison passed 21 checks. The clean export was separately revalidated on 2026-12-08: 400 tests passed in 46.06 seconds using the existing Python environment. This is not a fresh-environment reproduction. See `output/agent_center_20261208/` and `output/prepaid_packs_20261208/` for sanitized historical records.

In the local equal-service comparison, ten single payments cost `0.00087085 test ETH` in purchase gas, compared with `0.000102463 test ETH` for a ten-call pack, a measured reduction of 88.23%. This excludes Principal setup fees and uses synthetic local gas and data prices. It is not a Base mainnet pricing or profitability forecast.

The suite covers budget, per-payment limit, expiry, replay, caller/scope binding, payment/revocation ordering, response loss, exact-transaction recovery, gas completeness, billing precision and request-idempotent prepaid consumption. Live-model quality, real-user usability, full formal verification and production security auditing remain outside the validated scope.

## Optional Base Sepolia deployment

These commands create new identities locally. Keep `.runtime` private and never upload keys, signed transactions or payment journals. Fund the newly generated Principal and Agent addresses with free **Base Sepolia test ETH**, not real funds.

```sh
python scripts/init_chain_identities.py
python scripts/deploy_testnet.py --output output/runs/new-deployment.json
# Only after checking the preflight and funding the reported test addresses:
python scripts/deploy_testnet.py --broadcast --output output/runs/new-deployment.json
python scripts/demo_chain.py --testnet --broadcast --output output/runs/new-demo.json
python scripts/benchmark_chain_revocation.py --testnet --broadcast --samples 5 --output output/runs/new-benchmark.json
```

The explicit `--broadcast` commands send public test transactions; they are optional for local assessment. Signing is restricted to chain ID **84532**, not mainnet. Do not infer possession of a private key from the historical public addresses in the evidence. Deployment checkpoints permit recovery of the same deployment transaction after a timeout.

For manual operations with a valid funded policy and configured identities:

```sh
python run_chain.py
# In another terminal:
python chain_agent.py POLICY_ID
python chain_agent.py POLICY_ID --recover-last
```

Historical public contract: `0xE575F0c576a6c4644d4833471b5bC7bA4FcA6d61`. The preserved public records cover deployment, paid/revoked/over-budget behavior and five revocation samples. Their 24 receipts include 22 successes and two reverts. New gas/center/prepaid validation did not send new public transactions. Reading old evidence does not require redeployment.

## Source layout and evidence

- `contracts/`: delegated-payment contract, compiler and checked artifacts.
- `agentpay/`: simulation, fixed chain gateway and Agent, fee calculation, recovery, billing and optional call-pack modules.
- `agentpay/static/`: local dashboards and purchase-center pages.
- `scripts/`: local demonstrations, verification, compilation support and explicit testnet workflows.
- `tests/`: automated tests.
- `output/`: curated public-chain and local validation evidence; personal hostnames and runtime paths have been removed.
- `docs/AGENT_CENTER.md`, `docs/GAS_FEES.md`, `docs/PREPAID_CALL_PACKS.md`: feature-specific design and limitations.

References to original development branch names in historical documentation are provenance only. This submission package is a standalone source snapshot; those original private branches and repositories are not needed to run it. No `.runtime`, private key, signed raw transaction, authentication signature or UI token is included in the package.

## Team and AI assistance

Team: Mu Jian and Chen Youyang. Development and documentation used AI coding assistance. The team remains responsible for scope, verification, interpretation and submission. Individual contributions are described in each student's technical report, not inferred from source-file author metadata. See [NOTICE](NOTICE).
