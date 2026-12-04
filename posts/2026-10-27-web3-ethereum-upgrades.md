---
title: "以太坊历次升级：改动与开发影响"
date: 2026-10-27
main: "Web3"
sub: ["ethereum", "web3", "evm", "eip-1559", "eip-4844", "eip-7702", "gas"]
summary: "梳理以太坊从 Frontier 到 Glamsterdam 的历次升级，按交易类型、手续费、账户模型、终局性四条主线讲清每次改动对交易/资金系统后端的影响，附升级检查清单"
---
# 以太坊历次升级：改动与开发影响

## 总览

对后端开发影响最大的五次升级是：London（EIP-1559，交易费用模型）、The Merge（区块终局性、出块时间固定）、Dencun（blob）、Pectra（EIP-7702，EOA 可以带代码）、Fusaka（单笔交易 gas 上限）。其余升级主要影响 gas 成本、opcode 或节点运维。

合并前的升级只涉及执行层（EL）。合并后，每次升级同时包含 EL 和共识层（CL）两部分，名字也由两者拼接而成，比如 Shanghai + Capella = Shapella。

| 主网日期 | 升级 | 层 | 一句话核心 |
| --- | --- | --- | --- |
| 2015-07-30 | Frontier | EL | 主网上线（PoW） |
| 2016-03-14 | Homestead | EL | 第一次正式升级，去掉 canary 合约，修正部分 opcode |
| 2016-07-20 | DAO Fork | EL | 回滚 The DAO 被盗资金，分出 ETC |
| 2016-10 / 11 | Tangerine Whistle / Spurious Dragon | EL | 修 DoS 攻击，引入 chainId 重放保护（EIP-155） |
| 2017-10-16 | Byzantium | EL | REVERT、STATICCALL、returndata、收据 status 字段 |
| 2019-02-28 | Constantinople / Petersburg | EL | CREATE2、位移 opcode |
| 2019-12-08 | Istanbul | EL | SLOAD 等存储操作重新定价，calldata 降价，CHAINID |
| 2020-12-01 | Beacon Chain 创世 | CL | PoS 链独立运行，暂不承载交易 |
| 2021-04-15 | Berlin | EL | 交易类型信封（EIP-2718），access list，冷/热存储访问计价 |
| 2021-08-05 | London | EL | EIP-1559：base fee 销毁 + 小费 |
| 2021-10-27 | Altair | CL | 同步委员会（为轻客户端服务） |
| 2022-09-15 | The Merge (Paris + Bellatrix) | EL + CL | PoW 转 PoS，12 秒 slot，出现 safe / finalized |
| 2023-04-12 | Shapella | EL + CL | 质押提款，PUSH0 |
| 2024-03-13 | Dencun | EL + CL | blob 交易（EIP-4844），瞬态存储，SELFDESTRUCT 被弱化 |
| 2025-05-07 | Pectra | EL + CL | EIP-7702，单验证者上限 2048 ETH，blob 翻倍 |
| 2025-12-03 | Fusaka | EL + CL | PeerDAS，单笔交易 gas 上限 2^24，P-256 预编译 |
| 2026 Q4（预计） | Glamsterdam | EL + CL | ePBS、区块级 access list、gas 重新定价 |

还有几次升级只是推迟难度炸弹，没有其他改动：Muir Glacier、Arrow Glacier、Gray Glacier。表中没有单独列出。

## 专题：交易类型的演进

截至 2026 年 10 月，主网共有 5 种交易类型。每种新类型的出现都对应一次升级，新类型增加字段，旧类型继续有效。从 Berlin 开始，交易采用 EIP-2718 的类型信封格式，之后的新类型都在这个框架下加入。

| 类型 | 名称 | 引入升级 | 相比上一阶段新增的内容 | 用途 |
| --- | --- | --- | --- | --- |
| 0 | Legacy | 创世（2015） | 字段为 `nonce`、`gasPrice`、`gasLimit`、`to`、`value`、`data`、签名；EIP-155（2016）之后签名包含 chainId | 最原始的交易格式 |
| 1 | Access list（EIP-2930） | Berlin（2021） | `chainId`、`accessList` | 预先声明要访问的地址和存储槽，降低冷访问成本 |
| 2 | Dynamic fee（EIP-1559） | London（2021） | 用 `maxFeePerGas` 和 `maxPriorityFeePerGas` 取代 `gasPrice` | 目前的主流类型 |
| 3 | Blob（EIP-4844） | Dencun（2024） | `maxFeePerBlobGas`、`blobVersionedHashes` | L2 用来发布数据；不能创建合约，`to` 必须有值 |
| 4 | Set code（EIP-7702） | Pectra（2025） | `authorizationList` | EOA 把自己的代码委托给某个合约；不能创建合约 |

工程上需要注意：

- **区分类型**：读交易字节的第一个字节。小于 `0x7f` 的是带类型的交易，值就是类型号；`≥ 0xc0` 的是 legacy 交易（纯 RLP 编码）。
- **收据**：收据中也带 `type` 字段。类型 3 的收据多出 `blobGasUsed` 和 `blobGasPrice`。
- **L2 私有类型**：OP Stack 的存款交易是 `0x7E`；Arbitrum 有几种系统交易，类型号在 `0x64`～`0x6A` 范围。支持多链的扫块程序遇到未知类型时，应该跳过并告警，不要让程序崩溃。
- **依赖版本**：go-ethereum 中用 `types.Transaction.Type()` 获取交易类型。旧版本的库解析类型 3 或 4 的交易会报错，每次主网升级前都要升级依赖。

## 专题：手续费模型的演进

手续费从"一个 gasPrice 拍卖"变成了"协议定价 + 小费 + 多个独立费用市场"。现在一笔交易可能同时涉及执行 gas 和 blob gas 两种费用，calldata 和 blob 各自也有最低价。

| 阶段 | 升级 | 规则 | 对开发的影响 |
| --- | --- | --- | --- |
| 一价拍卖 | 创世 | 用户出 `gasPrice`，出块者按价格从高到低打包，手续费全部归出块者 | 价格靠猜，网络拥堵时容易出价过高或交易卡住 |
| calldata 降价 | Istanbul（2019） | 非零字节从 68 降到 16 gas | rollup 开始用 calldata 发布数据 |
| base fee + 小费 | London（2021） | 协议根据上一块的用量算出 base fee，这部分被销毁；用户另付小费 | 用 `maxFee` 和 `maxPriorityFee` 两个字段出价；记账时用 `effectiveGasPrice`，并区分被销毁的部分 |
| blob 独立费用市场 | Dencun（2024） | blob gas 有自己的 base fee，按 blob 用量单独调节 | 类型 3 交易同时支付执行 gas 和 blob gas；收据中有 `blobGasPrice` |
| calldata 最低价 | Pectra（2025） | 数据多、计算少的交易按每字节的最低价收费（EIP-7623） | 用 calldata 发布大量数据的成本上升 |
| blob 最低价 | Fusaka（2025） | blob base fee 与执行 gas 价格挂钩，有最低值（EIP-7918） | L2 的数据成本不再长期接近于零，更可预期 |
| 新建状态涨价 | Glamsterdam（预计 2026 Q4） | 新建存储槽、新建账户等操作的 gas 上涨（EIP-8037 等） | 批量空投、大量 mint 的成本模型需要重新计算 |

工程建议：

- **gas 估算**：调用 `eth_estimateGas` 后乘以 1.1～1.2 的安全系数。`maxFee` 设为 `2 × baseFee + tip`。
- **手续费记账**：总手续费 = `gasUsed × effectiveGasPrice`，类型 3 交易再加上 `blobGasUsed × blobGasPrice`。
- **不要写死 gas 数值**：每次升级前，在测试网重新跑一遍核心操作的 gas 成本，确认没有变化。

## 专题：账户模型与"EOA vs 合约"的边界

以太坊有两种账户：EOA（由私钥控制，没有代码）和合约账户（有代码，没有私钥）。这条边界被一步步打破，到 Pectra 的 EIP-7702 之后，"一个地址是不是 EOA"已经无法可靠判断。

| 升级 | 改动 | 对"EOA vs 合约"边界的影响 |
| --- | --- | --- |
| Homestead（2016） | DELEGATECALL | 代理合约出现，合约的逻辑可以升级；"合约代码不变"不等于"合约行为不变" |
| Constantinople（2019） | CREATE2 | 合约地址可以在部署前算出，一个地址可以先收钱、后部署代码；"没有代码的地址"不一定是 EOA |
| 链下（2023） | ERC-4337 | 不改协议，通过 EntryPoint 合约实现智能钱包，用户的主账户变成合约 |
| Dencun（2024） | SELFDESTRUCT 弱化（EIP-6780） | 同一地址被重新部署成不同代码的做法失效；已部署的合约代码不会再消失 |
| Pectra（2025） | EIP-7702 | EOA 可以把代码委托给合约，同一个地址同时拥有私钥和代码 |
| Fusaka（2025） | P-256 预编译（EIP-7951） | 智能钱包可以直接验证 passkey 签名，进一步推动用户迁移到合约钱包 |

工程建议：

- **不要用 `extcodesize == 0` 或 `tx.origin == msg.sender` 判断对方是不是 EOA**：CREATE2 预计算的地址、构造函数执行期间的合约、7702 委托过的 EOA，都会让这类判断出错。
- **转账和提币按"对方可能是合约"处理**：使用 `call{value:}`，配合防重入保护，并处理对方 revert 的情况。
- **签名验证同时支持 ECDSA 和 EIP-1271**：合约钱包通过 `isValidSignature` 验证签名，只支持 `ecrecover` 会把智能钱包用户挡在外面。
- **风控识别 7702 授权签名**：签署授权等于交出账户的控制权，chainId = 0 的授权在所有链上都有效。

## 专题：区块确认与终局性

合并前没有终局性，"等多少个确认"由应用自己决定。合并后，协议给出了 `finalized`（约 13 分钟，经济终局）和 `safe` 两个状态，应用只需要读取它们。

| 阶段 | 升级 | 区块何时算"不会变" | 对开发的影响 |
| --- | --- | --- | --- |
| 概率确认 | PoW 时期（2015–2022） | 没有绝对终局，只能等足够多的后续区块，让回滚的概率足够低；交易所常用 12～35 个确认 | 确认数由应用自己定，风险也由应用自己承担 |
| 协议终局 | The Merge（2022） | 每个 epoch（32 个 slot，6.4 分钟）投票一次，通常 2 个 epoch 后 finalized；回滚需要至少 1/3 的质押被罚没 | RPC 新增 `safe` 和 `finalized` 标签，入账直接以 `finalized` 为准 |
| 出块时序调整 | Glamsterdam / ePBS（预计 2026 Q4） | 终局规则不变；但共识区块和执行内容分开发布 | 依赖"新区块何时出现"的系统需要在测试网上观察新的时序 |

三个区块标签的区别：

- **`latest`**：最新的区块，随时可能因为 reorg 被替换。
- **`safe`**：在网络正常同步的假设下，不太可能被 reorg，但没有协议保证。
- **`finalized`**：经过共识层投票确认的区块。回滚需要至少 1/3 的质押违规，并被罚没。

工程建议：

- **分级入账**：小额入金可以用 `safe` 或 `latest` 先显示"到账中"，正式入账和允许提现以 `finalized` 为准。
- **监控终局延迟**：持续监控 `latest − finalized` 的区块差距。差距明显超过正常值（约 64～96 个块）时，说明终局停滞，应该告警并暂停大额入账。
- **保留 reorg 处理**：扫 `latest` 或 `safe` 区块的程序，必须能检测父哈希不连续，并回滚已经处理过的数据。
- **数据源校验**：`finalized` 只代表你所连接节点的视角。自建 EL + CL 节点，并用多个独立数据源交叉比对 finalized 区块的哈希。

## 早期（2015–2016）：Frontier 到 Spurious Dragon

这一阶段留给今天的开发者主要有两样东西：chainId（EIP-155），以及社会层可以回滚链的先例（DAO Fork）。

- **Homestead**：用 DELEGATECALL 取代 CALLCODE，让 msg.sender 在调用链中保持不变，代理合约（proxy）模式由此出现。另外，合约创建如果 gas 不够会直接失败，而不是留下一个空合约。
- **DAO Fork**：社区通过硬分叉修改了特定账户的余额，不同意的一方继续运行旧链，这就是 ETC。
  - 开发影响：交易可以在 ETH 和 ETC 两条链上被重放，直接推动了 EIP-155 的出现。这也说明"不可回滚"最终由社会层兜底，跟上一个问题里讲的 finalized 是同一个逻辑。
- **Tangerine Whistle（EIP-150）**：提高 IO 类 opcode 的 gas 价格，并加入"63/64 规则"：每次外部调用最多只能转发剩余 gas 的 63/64。
  - 开发影响：调用深度攻击失效。合约里不能假设被调用方一定拿到了你指定的全部 gas。
- **Spurious Dragon**：
  - EIP-155：签名中包含 chainId，防止跨链重放。今天所有签名库和钱包都依赖它。
  - EIP-170：合约代码大小上限 24KB，这是后来 Diamond、库拆分等模式出现的根本原因。
  - EIP-161：清理空账户。

## Byzantium 到 Berlin（2017–2021）：EVM 成型与 gas 重新定价

这一阶段确定了今天 Solidity 开发的大部分基本做法。其中一条教训影响至今：gas 价格会变，不要在合约里写死 gas 数值。

### Byzantium（2017）

- **REVERT（EIP-140）**：回滚状态，同时返回错误数据，并退还剩余的 gas。`require` 的错误信息以及后来的 custom error 都基于它。
- **RETURNDATASIZE / RETURNDATACOPY（EIP-211）**：可以读取任意长度的返回值，代理合约的透明转发因此可行。
- **STATICCALL（EIP-214）**：只读调用。`view` 函数在跨合约调用时由协议保证不修改状态。
- **收据 status 字段（EIP-658）**：收据里直接写明交易成功或失败。
  - 开发影响：在此之前，入金系统只能靠检查"gas 是否被耗尽"来猜测交易是否失败。之后的版本统一用 `receipt.status == 1` 判断。
- **bn128 / modexp 预编译合约**：为链上验证 zk-SNARK 打下了基础。

### Constantinople / Petersburg（2019）

- **CREATE2（EIP-1014）**：合约地址由部署者、salt 和 initcode 哈希决定，可以在部署前算出。
  - 开发影响：充值地址可以先生成、后部署，这是"反事实部署"（counterfactual）的基础。Uniswap pair 地址的计算、智能钱包的地址都依赖它。
- **SHL / SHR / SAR（EIP-145）**：原生位移操作，位运算类代码的 gas 大幅下降。
- **EXTCODEHASH（EIP-1052）**：直接取合约代码的哈希。
- **Petersburg**：原计划包含 EIP-1283（净 gas 计量），但审计发现它会让依赖 2300 gas 补贴的合约出现重入漏洞，于是在上线前临时撤掉。这是"gas 变化会打破安全假设"的第一个大案例。

### Istanbul（2019）

- **SLOAD 从 200 gas 涨到 800 gas（EIP-1884）**，同时重新引入净 gas 计量（EIP-2200）。
  - 开发影响：一部分 fallback 函数执行时会超过 2300 gas，导致通过 `transfer()` / `send()` 向它们转账失败。从此社区建议用 `call{value:}` 转账，并配合防重入保护。
- **非零 calldata 从 68 gas/字节降到 16 gas/字节（EIP-2028）**：早期 rollup 把数据放在 calldata 里，正是靠这次降价才变得可行。
- **CHAINID opcode（EIP-1344）**：合约可以读取当前 chainId，EIP-712 的 domain separator 就是用它防止跨链重放。

### Berlin（2021）

- **交易类型信封（EIP-2718）**：交易编码变为 `type || payload`。之后的 1559、4844、7702 交易都是在这个框架下新增的类型。
  - 开发影响：解析交易和收据时，必须先判断类型，不能再假设都是 legacy RLP 编码。
- **冷 / 热访问计价（EIP-2929）**：一笔交易里第一次访问某个存储槽或地址时比较贵（SLOAD 冷读取 2100 gas），之后再访问只需 100 gas。
- **Access list 交易（EIP-2930，type 1）**：在交易里预先声明要访问的地址和存储槽，可以略微降低冷访问的成本。

## London（2021）：EIP-1559 改写手续费模型

London 之后，一笔交易的手续费由两部分组成：协议计算出的 base fee（这部分被销毁），加上付给出块者的小费。发送交易、估算 gas、记账的逻辑都需要按这个模型改写。

- **EIP-1559（type 2 交易）**
  - 区块有 gas target，上限是 target 的 2 倍。区块用量高于 target 时，base fee 上涨；低于 target 时下降。每个块最多变化 12.5%。
  - 交易里设置 `maxFeePerGas` 和 `maxPriorityFeePerGas`，实际单价为 `min(maxFee, baseFee + tip)`。
- **BASEFEE opcode（EIP-3198）**：合约可以读取当前块的 base fee。
- **大幅削减 gas 退款（EIP-3529）**：取消 SELFDESTRUCT 的退款，减少 SSTORE 清零时的退款。GasToken 这类"先囤 gas、后退款"的套利因此失效。
- **禁止部署以 0xEF 开头的代码（EIP-3541）**：为后续的 EOF 等格式预留前缀。后来 EIP-7702 的委托标识 `0xef0100` 就用了这个前缀。

开发影响：

- **gas 估算**：用 `eth_feeHistory` 获取近期 base fee 和小费分布。常见做法是设置 `maxFee = 2 × 当前 baseFee + tip`，这样可以承受连续约 6 个满块带来的上涨。
- **记账**：实际手续费 = `gasUsed × effectiveGasPrice`，`effectiveGasPrice` 从收据中读取。其中 base fee 部分被销毁，不会到任何人手里，对账时不要把它算进矿工或验证者的收入。
- **加速 / 替换卡住的交易**：用相同 nonce 重新发送时，`maxFee` 和 `maxPriorityFee` 都需要至少提高 10%，否则节点的交易池会拒绝替换。

## The Merge（2022）：PoW 切换到 PoS

Merge 对区块的确认方式影响最大：以前靠"等 N 个确认"，之后可以直接使用协议给出的 `finalized` 区块，大约 13 分钟终局。另外，一个节点从此需要 EL 和 CL 两个客户端一起运行。

协议改动：

- **共识**：工作量证明被 Beacon Chain 的 PoS 取代。EL 只负责执行交易，出块和分叉选择由 CL 决定，两者通过 Engine API 通信（用 JWT 认证）。
- **时间结构**：每个 slot 12 秒，32 个 slot 组成一个 epoch（6.4 分钟）。某个 slot 可能没人出块（missed slot），这时没有区块产生，所以区块号和 slot 号不一一对应。
- **block.timestamp** 等于 `创世时间 + slot × 12`，是固定的，出块者无法操纵。
- **DIFFICULTY opcode 改为 PREVRANDAO（EIP-4399）**：返回 RANDAO 的值。它可以被出块者有限地影响（决定出块还是放弃本 slot），不能用作高价值场景的随机数，应该用 VRF。
- **区块奖励和叔块消失**：EL 区块中不再有 uncle。原来的 coinbase 改称 fee recipient，只收取小费和 MEV。
- **RPC 新增 `safe` 和 `finalized` 区块标签**。

开发影响：

- **入金确认**：用 `finalized` 替代"确认数"。如果要更快入账，可以用 `safe` 或 `latest` 加上一个金额阈值。
- **处理 reorg**：PoS 下的 reorg 通常只有 1–2 个块，比 PoW 时期更少，但仍然存在，扫块程序必须保留回滚逻辑。
- **节点运维**：EL（geth / reth 等）和 CL（lighthouse / prysm 等）必须一起部署和监控。CL 掉线时，EL 会停在旧的区块头上。
- **MEV-Boost**：PBS（提议者与构建者分离）出现在协议之外，大部分区块由外部 builder 构建。这会影响交易的打包顺序，以及私有交易池的使用策略。

## Shapella（2023）：质押提款

Shapella 引入了一种新的余额变化来源：提款（withdrawal）。它不是交易，不产生日志，也不出现在 trace 里。对账系统如果只看交易，就会漏掉这部分资金。

- **提款（EIP-4895）**：CL 把提款列表放进 EL 区块的 `withdrawals` 字段，由系统直接给目标地址加余额。
  - 部分提款：余额超过 32 ETH 的部分自动转出。
  - 全额提款：验证者退出后，全部余额转出。
  - 开发影响：地址余额可以在没有任何转入交易的情况下增加。扫块和对账时，必须单独解析 `block.withdrawals`，否则账实会对不上。
- **PUSH0（EIP-3855）**：新增压入 0 的 opcode，节省 gas。
  - 开发影响：solc 从 0.8.20 开始默认目标版本是 shanghai，会生成 PUSH0。部署到还不支持 PUSH0 的 L2 或侧链时，合约会直接失败。多链部署时，要显式设置 `evmVersion`。
- **COINBASE 地址默认为热访问（EIP-3651）**：给出块者转账的成本降低，MEV 机器人受益。
- **initcode 大小上限 48KB（EIP-3860）**：部署时的 initcode 有了上限，并按长度收费。

## Dencun（2024）：blob 与瞬态存储

Dencun 给 L2 提供了一个独立的、便宜的数据通道（blob），L2 的手续费因此下降了一个数量级。合约开发方面，最大的变化是瞬态存储，以及 SELFDESTRUCT 基本被废弃。

- **blob 交易（EIP-4844，type 3）**
  - 交易可以附带 blob，每个 blob 约 128KB。blob 有独立的手续费市场（blob base fee），与普通 gas 的价格分开计算。
  - 合约无法读取 blob 的内容，只能通过 `BLOBHASH` 拿到它的 versioned hash，再借助点评估预编译合约做验证。
  - blob 由 CL 保存，大约 18 天（4096 个 epoch）后会被节点删除。
  - 开发影响：EL 的 RPC 读不到 blob 内容，需要通过 Beacon API（`/eth/v1/beacon/blob_sidecars`）获取，并且要在 18 天内自己存档。收据中新增了 `blobGasUsed` 和 `blobGasPrice` 两个字段。
- **瞬态存储 TSTORE / TLOAD（EIP-1153）**：只在当前交易内有效的存储，交易结束后自动清空，每次读写约 100 gas。
  - 开发影响：防重入锁变得很便宜。Uniswap v4 的 flash accounting（交易内记账，结束时统一结算）就是基于它实现的。
- **MCOPY（EIP-5656）**：内存块复制，比用循环逐字复制便宜。
- **SELFDESTRUCT 弱化（EIP-6780）**：只有在合约被创建的同一笔交易里调用 SELFDESTRUCT，才会真正删除合约；其他情况下只是把 ETH 转走。
  - 开发影响："用 CREATE2 + SELFDESTRUCT 在同一地址重新部署不同代码"的变形合约（metamorphic contract）从此失效。审计时，可以默认合约代码不会再变化（代理合约除外）。
- **EVM 内可读取 beacon 区块根（EIP-4788）**：合约可以验证共识层的状态证明。流动性质押协议和再质押协议用它去掉了对预言机的依赖。

## Pectra（2025）：EOA 可以带代码

Pectra 中影响最大的是 EIP-7702：普通的 EOA 地址可以把自己的代码委托给某个合约。结果是，"EOA 一定没有代码"这个流行了近十年的假设不再成立。

### EIP-7702（type 4 交易）

- **机制**：EOA 签署一个授权（authorization），内容是 chainId、委托合约地址和 nonce。授权上链后，该 EOA 的代码被设置为 `0xef0100 || 合约地址`。之后调用这个 EOA，执行的是被委托合约的代码。委托会一直有效，直到 EOA 签署新的授权去修改或清除它。
- **能做的事**：批量执行多笔调用、由第三方代付 gas、设置会话密钥等。原有的私钥依然拥有完全控制权。
- **开发影响**：
  - 用 `tx.origin == msg.sender` 或 `extcodesize(addr) == 0` 判断"调用方是不是 EOA"的逻辑不再可靠，这类反机器人或反合约检查需要重新审视。
  - 向一个已委托的 EOA 转账时，会执行它的代码，转账可能 revert，也可能触发重入。转账和提币逻辑应该当作"对方可能是合约"来处理。
  - chainId 设为 0 的授权在所有链上都有效。签署这类授权等于把账户完全交出去，是一种新的钓鱼方式。钱包和风控系统需要识别它。
  - 授权在执行时会增加 EOA 的 nonce。热钱包如果自己管理 nonce，需要把这个因素考虑进去。

### 其他改动

- **单个验证者有效余额上限从 32 提高到 2048 ETH（EIP-7251）**：新增 0x02 提款凭证类型，奖励可以复利累积，也支持把多个验证者合并成一个。
  - 开发影响：对 0x02 验证者，超过 32 ETH 的部分不再自动提出，只有超过 2048 ETH 才会自动转出。依赖"定期收到部分提款"来统计质押收益的系统需要修改。
- **从 EL 发起验证者退出（EIP-7002）**：持有提款凭证的地址可以通过合约发起退出，不再需要验证者签名的私钥。托管方和质押协议因此可以在链上控制退出。
- **存款处理加快（EIP-6110）**：新存款被识别的时间从大约 12 小时缩短到大约 13 分钟。
- **blob 目标值和上限从 3 / 6 提高到 6 / 9（EIP-7691）**。
- **calldata 设最低价格（EIP-7623）**：数据量大而计算少的交易，会按每字节的最低价格收费。目的是促使 L2 用 blob 而不是 calldata 发布数据。
- **BLS12-381 预编译（EIP-2537）**：合约内可以高效验证 BLS 签名。
- **历史区块哈希存入状态（EIP-2935）**：最近 8191 个区块的哈希可以通过系统合约读取，以前 `BLOCKHASH` 只能读最近 256 个。

## Fusaka（2025-12-03）：PeerDAS 与单笔 gas 上限

Fusaka 的主要目标是提升 blob 容量（靠 PeerDAS）。对应用开发影响最直接的，是单笔交易的 gas 被限制在 2^24（16,777,216）以内。主网激活时间：2025 年 12 月 3 日。（[EF 公告](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)）

- **单笔交易 gas 上限 2^24（EIP-7825）**：任何一笔交易都不能再占满整个区块。
  - 开发影响：gas 用量超过约 1677 万的交易会被直接拒绝。大型合约部署、批量空投、大型 multicall 需要拆成多笔交易。发送交易前的 gas 估算逻辑要加上这个上限检查。
- **区块 gas 上限默认提高到 6000 万（EIP-7935）**：链上容量提升，拥堵时的 gas 价格压力减轻。
- **PeerDAS（EIP-7594）**：节点不再需要下载全部 blob，只抽样其中一部分，就能确认数据可用。blob 容量因此可以继续提升。
- **只调 blob 参数的分叉（BPO，EIP-7892）**：调整 blob 的目标值和上限时，不再需要完整的硬分叉。2026 年 1 月前，每个区块的 blob 上限从 9 提高到 21。
- **blob base fee 设最低价（EIP-7918）**：blob 价格与 L1 执行 gas 的价格挂钩，不会再长期接近于零。L2 的数据成本因此更可预期。
- **提前确定出块者（EIP-7917）**：下一个 epoch 由谁出块可以提前确定，为预确认（preconfirmation）和 based rollup 提供基础。
- **secp256r1（P-256）签名验证预编译（EIP-7951）**：手机的 Secure Enclave、passkey 和 WebAuthn 都使用这条曲线。智能钱包可以直接用 passkey 签名，不再需要助记词。
- **CLZ opcode（EIP-7939）**：计算前导零的个数，对位运算和 ZK 相关的数学运算有帮助。
- **其他**：MODEXP 预编译设置输入大小上限并提高 gas 价格（EIP-7823 / 7883）；RLP 编码后的区块大小上限约 10MB（EIP-7934）；P2P 协议升级到 eth/69（EIP-7642）。

## Glamsterdam（进行中，预计 2026 Q4 上主网）

Glamsterdam 已于 2026 年 10 月 6 日在 Sepolia 测试网激活，主网预计在 2026 年第四季度激活，具体日期还没有确定。这次升级共包含 18 个 EIP，目标是让区块 gas 上限可以安全地提高到 2 亿。（[Kiln](https://www.kiln.fi/post/glamsterdam-ethereums-next-hard-fork-explained)，[KuCoin 转载](https://www.kucoin.com/news/flash/ethereum-s-next-major-upgrade-glamsterdam-boosts-block-capacity-3-3x-on-testnet)）

- **协议内置的提议者与构建者分离（ePBS，EIP-7732）**：把 MEV-Boost 的流程搬进协议。
  - builder 成为一种新的链上角色，使用 0x03 提款凭证。
  - builder 出价，提议者选择出价，执行内容由 builder 稍后发布，再由一个 512 人的委员会（PTC）确认是否按时发布。
  - 付款由协议强制执行：出价直接从 builder 在共识层的余额中扣除。
- **区块级访问列表（BAL，EIP-7928）**：区块中列出这个块所有交易访问过的账户和存储槽，以及修改后的值。客户端可以据此并行执行交易，并更快地同步状态。
- **gas 重新定价（EIP-8037 等）**：新建存储槽和账户等"增加状态"的操作会变贵。批量空投和 NFT mint 这类需要大量新建存储的场景，成本会上升。
- **加快验证者退出（EIP-8061）**：每个 epoch 允许退出或合并的验证者数量增加，退出排队时间缩短。

开发侧需要关注的点（以最终规范为准）：

- **gas 估算**：升级后，部分操作的 gas 成本会变化。依赖固定 gas 值的代码、批量操作的成本模型都需要重新测试。
- **区块数据结构**：区块中新增访问列表等字段，扫块和解析区块的程序需要升级依赖库。
- **出块时序**：ePBS 改变了一个 slot 内的时间分配，执行内容的发布与共识区块分开进行。依赖精确出块时间的系统，需要在 Sepolia 上实际观察和测试。

## 交易 / 资金系统后端检查清单

按以上升级整理出的检查项。新接入一条 EVM 链、或者主网升级之前，可以逐条对照。

- [ ] 扫块时按交易类型解析交易和收据，覆盖 type 0、1、2、3、4（Berlin、London、Dencun、Pectra）
- [ ] 用 `receipt.status` 判断交易成败，手续费按 `gasUsed × effectiveGasPrice` 计算，并区分被销毁的 base fee（Byzantium、London）
- [ ] 入账以 `finalized` 为准，监控 `latest − finalized` 的差距，同时保留 reorg 回滚逻辑（Merge）
- [ ] 对账时纳入 `block.withdrawals`，因为提款不是交易（Shapella）
- [ ] 多链部署时显式设置 solc 的 `evmVersion`（Shapella 的 PUSH0）
- [ ] blob 数据通过 Beacon API 获取，在 18 天内存档（Dencun）
- [ ] 不再用 `extcodesize` 或 `tx.origin` 判断对方是不是 EOA；转账和提币按"对方可能是合约"处理，加防重入保护（Pectra 的 7702）
- [ ] 风控系统识别 7702 授权签名，尤其是 chainId = 0 的授权（Pectra）
- [ ] 热钱包管理 nonce 时，考虑 7702 授权对 nonce 的消耗（Pectra）
- [ ] 质押收益统计适配 0x02 凭证不再自动提出的规则（Pectra）
- [ ] 发送交易前检查 gas 是否超过 2^24 上限，大型批量操作拆分成多笔（Fusaka）
- [ ] 不在合约或后端写死任何 gas 数值，每次升级前在测试网回归 gas 成本（历次升级的共同教训，Glamsterdam 尤其需要）
