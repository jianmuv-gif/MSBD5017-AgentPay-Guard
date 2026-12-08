---
author: MU JIAN
last_modified_by: MU JIAN
---
# DelegatedPayments contract

Author: MU JIAN

Each `grant` is funded with native test ETH and escrows exactly its cap. The contract binds the Principal, Agent, recipient, API resource hash, single-payment cap and validity interval. `spend` can only be called by the delegated Agent. It atomically updates the cumulative spend and challenge marker before sending ETH to the fixed recipient. Failure of the transfer reverts the entire state change. `revoke` blocks subsequent spends; `refund` returns unused escrow only after revocation or expiry. A settled payment remains settled after revocation.

The contract does not choose or authenticate merchant HTTP challenges. The gateway must bind a challenge to its configured chain/contract, policy, recipient, amount and resource, then verify the exact payment event and persist one-time redemption. The included verifier also checks canonical block membership, a configured confirmation count and exact runtime bytecode. L2 inclusion/confirmations are not Ethereum L1 finality.

The HTTP integration accepts transactions sent directly by the Agent's EOA. Smart-account, relayer and account-abstraction transaction attribution is outside this prototype; the contract itself can hold a contract address as an Agent, but the gateway does not infer authority through arbitrary call traces.

## Reproduce compilation

From the repository directory:

```sh
npm install --prefix ../solidity-tools solc@0.8.30
node contracts/compile.cjs ../solidity-tools/node_modules/solc
```

The compiler is pinned to 0.8.30, optimizer 200 runs and Paris EVM target. Artifacts contain source SHA-256, ABI, creation bytecode and runtime bytecode. `load_artifact` rejects stale source hashes. `TestRecipients.sol` provides adversarial local fixtures and is never deployed by the public-testnet script.

```sh
python -m pip install -r requirements-chain.txt
python -m pytest -q tests/test_evm_contract.py
python scripts/init_chain_identities.py
python scripts/deploy_testnet.py
# After funding the reported addresses with free Base Sepolia test ETH:
python scripts/deploy_testnet.py --broadcast
```

The deployment tool hardcodes chain ID 84532 as an allowlist, reads its Principal key locally and records blocked/prepared/pending/deployed status. Private keys remain under ignored `.runtime`; no key is printed. The read RPC and submission RPC are separate following Base's documented endpoint roles. The artifact is a course prototype, has no upgrade or administrator bypass, and has not undergone an independent smart-contract audit.

Primary sources checked 2026-11-18: [Base connection details](https://docs.base.org/get-started/connect-to-base), [Solidity security considerations](https://docs.soliditylang.org/en/latest/security-considerations.html), [web3.py contracts](https://web3py.readthedocs.io/en/stable/web3.contract.html).
