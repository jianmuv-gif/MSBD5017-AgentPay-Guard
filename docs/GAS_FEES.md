---
author: MU JIAN
last_modified_by: MU JIAN
date: 2026-12-08
---
# 逐笔交易手续费

原实现设置交易 gas price、检查角色余额并导出 `gas_used`，但没有展示每笔实际费用金额。本功能补齐费用计算、浏览器显示、JSON 导出和只读历史交易报表。

## 金额口径

- `gas_used` 是计算用量，单位为 gas，不是 ETH 金额。
- 执行费使用回执中的 `gasUsed × effectiveGasPrice`。缺少实际价格时，仅允许从已确认的 legacy/type-1 原交易取得 gas price；不以当前报价或 EIP-1559 最高限价替代实付价格。
- Base Sepolia 另外计入回执的 `l1Fee`。非零 operator 参数通过交易所在历史区块的 `GasPriceOracle.getOperatorFee` 查询，避免把某个分叉时期的公式套到所有历史交易。
- 本地 Py-EVM 没有 rollup 的 L1/operator 费用，这两项明确为零；界面标记为本地合成 test ETH，不能当作 Base Sepolia 的费用样本。
- 金额以十进制 wei 字符串保存，ETH 显示精确到 18 位，不经过浮点运算。缺失组件保持 `null`，总费用标记为不完整，同时保留已知部分；缺失不表示免费。

参考：[Base 官方网络费用](https://docs.base.org/specifications/transactions/network-fees)、[OP receipt operator 参数](https://specs.optimism.io/protocol/isthmus/exec-engine.html#receipts)、[Jovian operator 费用变化](https://specs.optimism.io/protocol/jovian/exec-engine.html#operator-fee)。

## 谁承担费用

Principal 为自己发送的部署、授权、撤销和退款交易付 gas；Agent 为自己发送的购买交易付 gas。购买金额从合约托管预算转给固定商家，gas 从交易发送者地址扣除，二者分开统计。原合约 cap 限制购买金额，不限制 gas 总额。12 月 7 日的更新增加费用可观察性；12 月 8 日新增[购买中心](AGENT_CENTER.md)的客户端估算阈值和余额保护，不是链上 gas 预算上限，也未引入代付机制。

真正上链后回滚的交易仍可能收取费用；API 在付款前拒绝的请求没有新付款交易，也没有该次付款的 gas。已确认交易的重复恢复不创建替代购买，汇总按交易 hash 去重，避免重复计费。部署和授权等既有交易的费用仍会显示。

## 浏览器查看

按 README 安装依赖后，在项目根目录运行：

```bash
python run_feedback_lab.py
```

打开 `http://127.0.0.1:8025`，运行任意策略或恢复场景。结果区显示总手续费和各付款地址的汇总；默认展开的交易表显示每笔费用，展开 Fee breakdown 查看执行费、L1 数据费、operator 费及有效 gas 单价。Download evidence 导出相同的逐笔 `gas_fee` 和汇总 `gas_fees`。

## 公开测试网的历史费用

现有公开交易不用重新发送。独立只读核验器可查询旧交易回执，输出包含逐笔费用的 JSON 和可直接打开的 HTML：

```bash
python scripts/verify_public_evidence.py \
  --deployment output/base_sepolia_deployment.json \
  --demo output/base_sepolia_demo.json \
  --benchmark output/base_sepolia_revocation_benchmark.json \
  --principal 0xbc088D9DDe64c68E389eF4e13b0Dc4c780f6587b \
  --agent 0xb7e4Ed5Bf91c423bba68E6B9Ee13D5a828D238D7 \
  --recipient 0x10632Fc3286bFF60dB3b1Aacb8798362d0116fa2 \
  --rpc https://base-sepolia-rpc.publicnode.com \
  --output output/gas_fees_20261207/public-gas-fees.json \
  --html-output output/gas_fees_20261207/public-gas-fees.html
```

这些地址仅对应仓库已有公开实验，不是新机器应该使用的运行身份。报表记录观测时间和原交易区块；当前 gas 报价不影响已经执行的历史费用。RPC 无法提供所需字段时费用保持不完整，不能补写估算值当作实测。结算核验与费用完整性分别报告。

## 实现入口

| 文件 | 内容 |
|---|---|
| `agentpay/gas_fees.py` | 精确组件计算、数据来源与去重汇总 |
| `agentpay/feedback_lab.py`、`policy_lab.py` | 本地场景逐笔回执和费用汇总 |
| `agentpay/chain_api.py`、`chain_client.py`、`flow_journal.py` | 付款、交付和恢复中的费用记录 |
| `agentpay/static/feedback_lab.*` | 费用表、明细和按付款地址汇总 |
| `scripts/deploy_testnet.py`、`demo_chain.py`、`benchmark_chain_revocation.py` | 部署、主流程和量化输出 |
| `scripts/verify_public_evidence.py`、`agentpay/fee_report.py` | 历史公开交易只读核验及 HTML 报表 |

新结果写入 `output/gas_fees_20261207/`；历史文件保持原样。费用计算是附加审计信息，查询费用失败不会把有效购买改判成失败。
