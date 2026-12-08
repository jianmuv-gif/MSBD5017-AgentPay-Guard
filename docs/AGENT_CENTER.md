---
author: MU JIAN
last_modified_by: MU JIAN
date: 2026-12-08
---
# 费用预览、状态与恢复、历史账单

本功能将实际 `ChainPaymentAgent` 的购买日志接入一个中文操作页面。页面按本机配置连接一个 Agent、一个授权与一个固定付费 API；商家网关继续保持无私钥。浏览器不接收密钥，也不能修改收款人、价格、RPC 或授权。

## 本地运行

在项目根目录按 README 安装 `requirements.lock.txt` 与 `requirements-chain.txt` 后：

```bash
python run_agent_center.py --local-demo
```

打开 `http://127.0.0.1:8026`。先获取费用预览，核对 API 价格和 gas 后确认购买，再切换到状态或账单。若端口占用，可加 `--port 8027`；已有服务不会被关闭。

本地演示使用实际 Solidity 字节码、Py-EVM 和真实 loopback HTTP，三个角色由演示进程生成并使用可丢弃的测试身份。每次启动新建一条本地链，预算为三次购买，单价为 `0.001 test ETH`；本地 gas 价格只是合成测试条件。关闭后再启动会重置这条链，并使用新的日志目录，不会把旧日志冒充新链的交易。

要亲自体验已经付款但数据未收到的情况：

```bash
python run_agent_center.py --local-demo --demo-drop-first-delivery
```

第一次确认购买会完成付款，再故意中断首次交付。进入“状态与恢复”，点击“恢复原购买”后领取数据。原交易哈希不变，账单只有一次购买，不再付第二次 gas。故障只注入一次，不会连接公网或模型 API。

## 使用已有 Base Sepolia 配置

保持项目的 `run_chain.py` 网关运行，使用已授权的 policy ID：

```bash
python run_agent_center.py --policy-id 0xYOUR_64_HEX_POLICY_ID
```

默认读取 `.runtime/chain/public.json`、`.runtime/chain/agent/agent.key` 和 `.runtime/chain/agent/payment_journal.json`。该日志与 `chain_agent.py` 默认路径一致，可显示既有购买；旧日志缺少费用和金额时，通过原交易/回执只读补充显示。已有身份文件只保存在原运行电脑上，不随 GitHub 共享。新电脑可先使用无需密钥的本地演示。

可用 `--config`、`--agent-key`、`--journal`、`--base-url` 选择现有配置；日志必须放在忽略的 `.runtime` 下。生产模式只持有 Agent 密钥，不读取 Principal 密钥，不部署或授权新合约。此页面在用户确认后可以发送真实 **Base Sepolia 测试交易**，不支持主网。停止中心不会关闭独立运行的网关。

## 费用预览和阈值

API 价格从用户的合约托管预算中扣除；gas 从 Agent 钱包余额支付。页面分别展示预算余额、Agent 余额、gas limit、gas price、执行费、L1 数据费和 operator 费。预览只申请 HTTP 报价、查询链和估算交易，不签名、不广播、不新增购买日志。

新付款在签名前重新构建实际 unsigned transaction、检查网络/报价期限并重新执行费用保护。默认本机设置如下，可通过命令行调整，单位均为整数 wei：

| 参数 | 默认值 | 含义 |
|---|---:|---|
| `--max-fee-wei` | `1000000000000000` | 当前完整费用估算上限，0.001 test ETH |
| `--max-gas-price-wei` | `20000000000` | 签名交易 gas price 上限，20 gwei |
| `--min-balance-wei` | `10000000000000` | 扣除预计 gas 后至少保留 0.00001 test ETH |

费用组件或余额未知时阻止新签名，不能把缺失信息当成免费。客户端当前签 legacy `gasPrice` 交易。执行费预览采用 gas limit × gas price；Base 的 L1 预览通过当前区块 `GasPriceOracle.getL1FeeUpperBound` 查询保守的签名交易字节长度，operator 费通过 `getOperatorFee(gas limit)` 查询。本地链的 L1/operator 费为零。

**预览是当前估算，客户端阈值不是链上最终总费用的硬上限。** Base 的 L1 等参数可能在入块前变化，实际费用仍以回执为准。合约 cap 继续只约束购买金额，不包含 gas；Agent 密钥失陷后，攻击者可绕过客户端的费用保护。[Base 官方费用说明](https://docs.base.org/specifications/transactions/network-fees)描述了这些组成及估算接口。

每份预览有效 45 秒，确认后立即作废；同一确认的重复请求返回原结果。两份预览绑定同一日志版本，其中一份购买后，另一份不能继续产生新付款。服务重启后旧确认失效，必须检查日志再继续。

## 状态与恢复

| 状态 | 含义 | 可执行操作 |
|---|---|---|
| prepared | 原始签名交易已保存，广播尚未确认 | 恢复原交易 |
| broadcast | 已广播，回执尚不可用 | 查询或恢复原交易 |
| settled | 付款成功，尚未确认数据交付 | 用原付款继续交付 |
| delivered | 数据已交付 | 查看账单和返回数据 |
| reverted | 原交易链上执行失败 | 查看失败原因及已消耗 gas，不自动替代付款 |
| unknown | 无法确认当前链上状态 | 先查询，再按需恢复原记录 |

“刷新状态”、历史查询和 CSV 都是只读操作。点击恢复才会继续原购买：已知成功付款不再广播；如果原交易尚未被节点发现，恢复可能重发**完全相同的已签名字节**。恢复不生成新的 nonce 或替代交易，也不把新付款的费用阈值重新套到原签名上。原始交易和交付签名留在私有日志中，不导出到网页或账单。

RPC 故障会保留本地检查点并标注“无法确认”；回执明确消失时，将已完成状态降为未知，而不是假装仍有当前确认。若撤销先执行，原付款仍会回滚并可能支付 gas；若付款先执行，撤销不会抹除原购买。恢复遵循这些已有规则。

## 历史账单

按交易哈希去重，支持状态和交易哈希/授权 ID/付款地址搜索。购买金额只汇总已确认成功的购买，gas 还包括链上回滚交易；恢复更新原记录。未知部分保持未知，金额使用精确的整数 wei 和 18 位 ETH 换算，不经浮点数。

账单范围是这个 Agent 的本机购买日志，不扫描整个钱包，不包含 Principal 部署、授权、撤销、退款的手续费。后者仍可用现有的 [历史费用报表](GAS_FEES.md)查看。日志可包含旧授权的历史账单；恢复入口只处理本次启动所配置的授权。

CSV 与当前筛选一致，采用 UTF-8 BOM、UTC 时间并防止电子表格公式注入。Excel 打开 CSV 时可能将长数字转换成 15 位精度的数值；需要逐 wei 核对时，请通过“从文本/CSV 导入”将 wei 列设为**文本**。文件自身保留全部位数。

## 实现与验证入口

| 文件 | 作用 |
|---|---|
| `agentpay/fee_preview.py` | 不签名的费用预览和本机阈值 |
| `agentpay/chain_client.py` | 绑定报价、签名前保护、精确交易恢复、金额和状态检查点 |
| `agentpay/agent_center.py` | loopback HTTP 操作、一次性确认、状态与导出 |
| `agentpay/billing.py` | 私有日志的公开投射、只读回执刷新、精确 CSV |
| `agentpay/center_demo.py` | 可丢弃本地链及一次交付故障 |
| `agentpay/static/agent_center.*` | 中文浏览器界面 |

新增验收记录存入 `output/agent_center_20261208/`。此次实现与本地验证无需新公网交易或模型调用。

2026-12-08 验证结果：完整回归 **349 项通过，0 失败/错误/跳过**，本次增加 75 项；独立真实 HTTP 验证 **11/11** 通过。Safari 已实际验收预览、交付中断、原购买恢复、账单筛选、CSV 下载；Base Sepolia 两个费用 oracle 完成只读调用，未签名/发送交易。

可重新运行本机验收：

```bash
python scripts/verify_agent_center.py
python -m pytest -q
```

此处的 Base 检查仅证明费用 oracle 可用，输入为公开地址和空 calldata，不将它声称为有效购买的实测费用。Base 模式的真实新购买仍需原机器的 Agent 配置；此次没有执行。
