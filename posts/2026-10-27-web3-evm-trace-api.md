---
title: "EVM 交易追踪：debug_traceBlock 与 trace_block 详解"
date: 2026-10-27
main: "Web3"
sub: ["web3", "ethereum", "evm", "rpc", "trace", "internal-transaction", "wallet"]
summary: "讲清 EVM 的两套追踪接口 debug_trace* 与 trace_*：它们解决什么问题、输出长什么样、各客户端支持情况，以及在托管钱包充值识别中如何用 trace 捕获合约内部转账，附 Go 示例和避坑清单"
---
# EVM 交易追踪：debug_traceBlock 与 trace_block 详解

## 先说结论

普通 RPC（`eth_getBlockByNumber`、`eth_getTransactionReceipt`、`eth_getLogs`）只能看到交易的**入口**和合约**主动抛出的事件**，看不到交易执行过程中合约之间的调用，以及调用里发生的原生币转账。

追踪接口（trace API）的作用就是：**让节点把交易在 EVM 里重新执行一遍，把执行过程（调用树、状态变化）完整吐出来。**

以太坊生态里有两套追踪接口：

| | `debug_trace*` | `trace_*` |
|---|---|---|
| 来源 | Geth | Parity / OpenEthereum |
| 代表方法 | `debug_traceBlockByNumber`、`debug_traceTransaction` | `trace_block`、`trace_transaction`、`trace_filter` |
| 输出形态 | 由 tracer 决定，常用的 `callTracer` 输出**嵌套调用树** | 固定格式，**扁平数组**，用 `traceAddress` 表示层级 |
| 支持客户端 | Geth 及各 Geth 分叉（op-geth、bsc、Kaia 等）、Erigon、Reth、Nethermind | Erigon、Reth、Nethermind、Besu；**Geth 不支持** |

一句话区分：**`debug_trace*` 是可插拔的调试器，`trace_*` 是格式固定的执行记录。**

---

## 为什么需要它：普通 RPC 的盲区

先看一个真实场景。你在做托管钱包，给用户分配了充值地址 `0xUser`。

**场景 A：用户从自己的钱包直接转 1 ETH 给 `0xUser`**

```text
交易: from=0xAlice, to=0xUser, value=1 ETH
```

扫描区块里每笔交易的 `to` 和 `value`，就能识别这笔充值。没问题。

**场景 B：用户从交易所提现到 `0xUser`**

交易所通常用合约批量提现：

```text
交易: from=0xExchangeHot, to=0xBatchContract, value=0
  └─ 合约内部执行: CALL 0xUser, value=1 ETH
  └─ 合约内部执行: CALL 0xBob,  value=2 ETH
```

这笔交易的 `to` 是批量合约，`value` 是 0。原生币是在合约执行过程中用 `CALL` 指令转出去的。

- 交易的 `to/value` 里没有 `0xUser`。
- receipt 的 logs 里也没有：原生币转账不产生事件（ERC20 才有 `Transfer` 事件）。
- 但 `0xUser` 的余额确实增加了 1 ETH。

这类转账通常被称为**内部交易（internal transaction）**。Etherscan 上的 "Internal Txns" 标签页，背后就是 trace 数据。

常见的产生内部转账的来源：

- 交易所、钱包服务的批量提现合约
- Safe 等多签钱包执行转账
- DeFi 协议赎回、提取 ETH（例如 WETH `withdraw`、DEX 卖出代币换 ETH）
- 合约 `SELFDESTRUCT`，把余额打给指定地址

**如果充值系统只扫交易的 `to/value`，以上所有充值都会漏掉。** 这是很多自建钱包系统的真实盲区，结果就是客诉和资损（用户的钱到了，但没入账）。

---

## debug_trace* 详解

### 方法一览

| 方法 | 作用 |
|---|---|
| `debug_traceTransaction(txHash, opts)` | 追踪单笔已上链交易 |
| `debug_traceBlockByNumber(number, opts)` | 追踪整个区块的所有交易 |
| `debug_traceBlockByHash(hash, opts)` | 同上，按区块哈希 |
| `debug_traceCall(callArgs, block, opts)` | 在指定区块状态上模拟执行一笔调用，不需要真的上链 |

### Tracer：决定输出什么

`debug_trace*` 本身不规定输出格式，由 `tracer` 参数决定。常用内置 tracer：

| Tracer | 输出 | 适用场景 |
|---|---|---|
| 不指定（struct logger） | 每条 opcode 的执行步骤、栈、内存 | 极底层调试，数据量巨大，生产不用 |
| `callTracer` | 嵌套调用树：每一层调用的类型、from、to、value、gas、输入输出、错误 | **内部转账识别、revert 定位、gas 分析** |
| `prestateTracer` | 交易涉及的账户状态（余额、nonce、代码、存储） | 状态分析；开启 `diffMode` 可得到执行前后的差异 |
| `4byteTracer` | 调用过的函数选择器统计 | 合约行为分析 |
| `flatCallTracer` | Parity 风格的扁平输出（较新版本 Geth 提供） | 想在 Geth 上得到类似 `trace_block` 的格式 |
| 自定义 JS tracer | 自己写 JS 逻辑 | 特殊需求；性能差，很多服务商禁用 |

`callTracer` 支持两个配置项：

- `onlyTopCall: true`：只追踪顶层调用，跳过所有子调用，开销更小。
- `withLog: true`：在每一层调用里附上该层发出的事件日志，能把事件精确对应到产生它的那一次调用。

### 请求示例

```bash
curl -s $RPC_URL -X POST -H 'Content-Type: application/json' -d '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "debug_traceBlockByNumber",
  "params": [
    "0x1312d00",
    { "tracer": "callTracer", "tracerConfig": { "onlyTopCall": false } }
  ]
}'
```

可选的公共参数：

- `timeout`：单笔交易的追踪超时（默认 5s），复杂交易可能需要调大。
- `reexec`：节点没有该区块状态时，最多往回重放多少个块来重建状态（默认 128）。追踪老区块基本需要归档节点。

### 输出结构（callTracer）

返回一个数组，每笔交易一项：

```json
[
  {
    "txHash": "0xabc...",
    "result": {
      "type": "CALL",
      "from": "0xexchangehot...",
      "to": "0xbatchcontract...",
      "value": "0x0",
      "gas": "0x2dc6c0",
      "gasUsed": "0x1a2b3",
      "input": "0x...",
      "output": "0x",
      "calls": [
        {
          "type": "CALL",
          "from": "0xbatchcontract...",
          "to": "0xuser...",
          "value": "0xde0b6b3a7640000",
          "gas": "0x8fc",
          "gasUsed": "0x0",
          "input": "0x"
        }
      ]
    }
  }
]
```

每一层调用（call frame）的关键字段：

| 字段 | 含义 |
|---|---|
| `type` | `CALL` / `STATICCALL` / `DELEGATECALL` / `CALLCODE` / `CREATE` / `CREATE2` / `SELFDESTRUCT` |
| `from` / `to` | 调用方 / 被调用方（CREATE 时 `to` 是新合约地址） |
| `value` | 本次调用携带的原生币，十六进制 wei |
| `error` | 该层执行失败的原因，例如 `execution reverted` |
| `revertReason` | 合约用 `revert("...")` 返回的可读原因 |
| `calls` | 子调用列表，递归结构 |

上例中，`calls[0]` 就是那笔 1 ETH（`0xde0b6b3a7640000` wei）的内部转账。

---

## trace_* 详解

### 方法一览

| 方法 | 作用 |
|---|---|
| `trace_block(number)` | 整个区块的所有调用记录 |
| `trace_transaction(txHash)` | 单笔交易的所有调用记录 |
| `trace_filter(filter)` | 按区块范围 + `fromAddress` / `toAddress` 过滤调用记录 |
| `trace_replayTransaction(txHash, types)` | 重放交易，可选返回 `trace` / `stateDiff` / `vmTrace` |
| `trace_call(callArgs, types, block)` | 模拟调用 |

`trace_filter` 是 `trace_*` 独有的利器：可以直接问“这段区块范围里，有哪些调用转给了这个地址”，适合排查单个地址的历史入账。地址很多时不适合用它做主流程。

### 输出结构

`trace_block` 返回一个**扁平数组**，每一层调用一条记录：

```json
[
  {
    "type": "call",
    "action": {
      "callType": "call",
      "from": "0xbatchcontract...",
      "to": "0xuser...",
      "value": "0xde0b6b3a7640000",
      "gas": "0x8fc",
      "input": "0x"
    },
    "result": { "gasUsed": "0x0", "output": "0x" },
    "traceAddress": [0],
    "subtraces": 0,
    "transactionHash": "0xabc...",
    "transactionPosition": 12,
    "blockNumber": 20000000
  }
]
```

关键字段：

| 字段 | 含义 |
|---|---|
| `type` | `call` / `create` / `suicide`（即 SELFDESTRUCT）/ `reward`（PoW 时代的出块奖励） |
| `action.callType` | `call` / `delegatecall` / `staticcall` / `callcode` |
| `traceAddress` | 在调用树中的位置。`[]` 是顶层调用，`[0]` 是第一个子调用，`[0, 2]` 是第一个子调用的第三个子调用 |
| `subtraces` | 直接子调用数量 |
| `error` | 该层失败原因 |

`suicide` 类型的记录字段不同：转出方是 `action.address`，收款方是 `action.refundAddress`，金额是 `action.balance`。

---

## 两者怎么选

| 维度 | `debug_traceBlockByNumber` + `callTracer` | `trace_block` |
|---|---|---|
| 客户端覆盖 | 更广，Geth 系（包括 op-geth、BSC、Kaia）都支持 | Geth 系不支持 |
| 输出 | 嵌套树，结构直观 | 扁平数组，便于入库、按地址过滤 |
| 灵活度 | 可换 tracer，获取更多维度信息 | 格式固定 |
| 地址过滤 | 无，需要自己遍历 | 有 `trace_filter` |
| 性能 | 实时重放执行，较慢 | Erigon、Reth 等客户端针对 trace 做了优化，通常更快 |

实践建议：

- **多链系统优先用 `debug_traceBlockByNumber` + `callTracer`**，因为 L2 和侧链大多基于 Geth 分叉，这是最大公约数。
- 如果自建 Erigon / Reth 节点，用 `trace_block` 性能更好，还能用 `trace_filter` 排查问题。
- 使用第三方 RPC 服务时，先确认目标链是否开放了 debug / trace 方法，以及计费方式（追踪调用的计费通常是普通调用的数倍到数十倍）。

---

## 实战：用 trace 识别所有原生币充值

### 识别规则

遍历一个区块所有交易的调用树，满足以下条件的调用就是一笔转给你的原生币充值：

1. **类型是会转移余额的**：`CALL`、`CREATE`、`CREATE2`、`SELFDESTRUCT`。
   - **排除 `DELEGATECALL`**：它在调用方自己的上下文里执行，`value` 只是继承显示，没有发生转账。
   - **排除 `CALLCODE`**：钱转给的是调用方自己，没有净转移。
   - `STATICCALL` 不可能携带 value。
2. **`value > 0`**。
3. **`to` 是你的地址**（SELFDESTRUCT 时是受益人地址）。
4. **该层及所有祖先层都没有失败**：只要某一层 revert，它和它所有子调用的状态变更都会回滚，转账没有真正发生。

第 4 条是最容易踩的坑，下面单独说。

### Go 示例（callTracer）

```go
package trace

import (
	"context"
	"math/big"
	"strings"

	"github.com/ethereum/go-ethereum/common"
	"github.com/ethereum/go-ethereum/common/hexutil"
	"github.com/ethereum/go-ethereum/rpc"
)

// CallFrame 对应 callTracer 输出的一层调用。
type CallFrame struct {
	Type    string         `json:"type"`
	From    common.Address `json:"from"`
	To      common.Address `json:"to"`
	Value   *hexutil.Big   `json:"value"`
	Error   string         `json:"error"`
	Calls   []CallFrame    `json:"calls"`
}

type txTrace struct {
	TxHash common.Hash `json:"txHash"`
	Result CallFrame   `json:"result"`
}

// NativeTransfer 一笔原生币转账。
type NativeTransfer struct {
	TxHash common.Hash
	From   common.Address
	To     common.Address
	Value  *big.Int
}

// TraceBlockTransfers 追踪区块，返回所有转入 watched 地址的原生币转账（含顶层和内部转账）。
func TraceBlockTransfers(ctx context.Context, c *rpc.Client, blockNum uint64,
	watched func(common.Address) bool) ([]NativeTransfer, error) {

	var traces []txTrace
	err := c.CallContext(ctx, &traces, "debug_traceBlockByNumber",
		hexutil.EncodeUint64(blockNum),
		map[string]any{"tracer": "callTracer", "timeout": "30s"},
	)
	if err != nil {
		return nil, err
	}

	var out []NativeTransfer
	for _, t := range traces {
		walk(t.TxHash, &t.Result, false, watched, &out)
	}
	return out, nil
}

// walk 递归遍历调用树。parentFailed 为 true 表示某个祖先已失败，本层及子层的转账都无效。
func walk(tx common.Hash, f *CallFrame, parentFailed bool,
	watched func(common.Address) bool, out *[]NativeTransfer) {

	failed := parentFailed || f.Error != ""

	if !failed && movesValue(f.Type) && f.Value != nil && f.Value.ToInt().Sign() > 0 && watched(f.To) {
		*out = append(*out, NativeTransfer{
			TxHash: tx, From: f.From, To: f.To, Value: new(big.Int).Set(f.Value.ToInt()),
		})
	}
	for i := range f.Calls {
		walk(tx, &f.Calls[i], failed, watched, out)
	}
}

func movesValue(typ string) bool {
	switch strings.ToUpper(typ) {
	case "CALL", "CREATE", "CREATE2", "SELFDESTRUCT":
		return true
	}
	return false // DELEGATECALL / CALLCODE / STATICCALL
}
```

要点：

- **顶层调用也在树里**。顶层 frame 就是交易本身的 `from/to/value`，所以 trace 可以作为原生币转账的**唯一数据源**，不需要再单独扫描交易的 `to/value`，避免两条路径重复入账。
- 入账幂等键用 `(txHash, 调用在树中的路径)`，例如 `0xabc:0.2`。同一笔交易里可能有多次转给同一个地址的调用，只用 txHash 去重会漏账。
- ERC20 充值仍然走 `eth_getLogs` 扫 `Transfer` 事件。trace 只负责原生币，两者分工。

### 用 trace_block 时的失败判断

扁平格式下，子调用的记录上**不一定**带 `error`：父调用 revert 后，子调用本身执行成功，但状态同样被回滚。需要根据 `traceAddress` 自己向上传播失败状态：

```go
// 同一笔交易内，key 为 traceAddress 拼接成的字符串，如 "0.2"
failed := map[string]bool{}
for _, tr := range txTraces { // 按原始顺序，父调用总在子调用之前
	key := joinPath(tr.TraceAddress)
	parent := joinPath(parentOf(tr.TraceAddress))
	failed[key] = tr.Error != "" || (len(tr.TraceAddress) > 0 && failed[parent])
}
```

### 用 trace_filter 排查单个地址

```bash
curl -s $RPC_URL -X POST -H 'Content-Type: application/json' -d '{
  "jsonrpc": "2.0", "id": 1, "method": "trace_filter",
  "params": [{
    "fromBlock": "0x1312d00",
    "toBlock": "0x1313100",
    "toAddress": ["0xuser..."]
  }]
}'
```

用户来问“我的钱到了为什么没入账”时，这是最快的排查手段。

---

## 另一种思路：prestateTracer 的 diffMode

`callTracer` 是从“调用”的角度看转账，`prestateTracer` 开启 `diffMode` 后，是从“状态”的角度看：直接给出每笔交易执行前后，每个地址的余额变化。

```json
{ "tracer": "prestateTracer", "tracerConfig": { "diffMode": true } }
```

优点是覆盖面最全，任何导致余额变化的原因都逃不掉，不用关心调用类型和失败传播。

缺点是余额变化里混入了 gas 费：地址自己发交易时余额会减少。另外它只给出净变化，不告诉你钱从哪来。

因此它更适合做**对账校验**：用 callTracer 识别出的入账，和 prestate diff 里的余额变化比对，不一致就告警。

---

## 其他使用场景

| 场景 | 用法 |
|---|---|
| 定位交易失败原因 | `callTracer` 找到最深一层带 `error` 的调用，就是真正失败的位置，`revertReason` 给出原因 |
| 交易上链前预检 | `debug_traceCall` 在最新状态上模拟，提前发现会 revert 的交易，避免白付 gas |
| gas 优化 | 每层调用都有 `gasUsed`，可以看出 gas 花在哪个合约、哪次调用上 |
| 区块浏览器 / 数据平台 | 内部交易列表、合约调用关系图 |
| 安全事件复盘 | 被攻击后还原完整调用链：闪电贷 → 操纵价格 → 套利 → 转出 |
| MEV / 链上行为分析 | 分析套利、清算交易的调用路径 |
| 链上记账、审计 | 获取完整的资金流向，而不仅仅是事件日志 |

---

## 可视化工具：不写代码也能看 trace

上面的 RPC 适合写进系统里自动处理。日常排查单笔交易时，直接用网页工具更快，它们本质上就是把 trace 数据可视化了。

### Tenderly（开发调试首选）

入口：`dashboard.tenderly.co`，粘贴交易哈希即可打开，不用先选链，覆盖主流 EVM 链和 L2。

交易页面的主要功能：

| 功能 | 作用 | 对应的底层数据 |
|---|---|---|
| Call Trace | 逐层展开调用树，看每层的调用类型、from/to、value、入参、返回值 | `callTracer` |
| Events | 解码后的事件日志，并标出由哪一层调用发出 | `callTracer` + `withLog` |
| State Changes | 交易前后各地址的余额、存储槽变化 | `prestateTracer` diffMode |
| Fund Flow | 资产流向：谁转给了谁、转了多少 | trace + Transfer 事件 |
| Gas Profiler | 用火焰图展示 gas 花在哪个合约、哪个函数 | 每层 `gasUsed` |
| Debugger | 按源代码行单步执行，查看每一步的变量值 | opcode 级追踪 + 合约源码 |
| Re-Simulate | 修改参数、调用方、区块高度后重新模拟执行 | `debug_traceCall` 类模拟 |

几点说明：

- Debugger 按源码行调试，前提是合约源码已验证（在 Etherscan 或 Tenderly 上验证过）；未验证的合约只能看调用树。
- Re-Simulate 适合复现失败交易：比如提现交易 revert 了，改一下金额或 gas 再模拟，确认问题后再改代码。
- 另有 Virtual TestNets：从任意链的最新状态分叉出一个私有测试网，可以随意充值、修改状态，适合在真实数据上做集成测试。
- 有免费额度，个人日常排查够用。

**排查“充值没到账”的流程**

1. 让用户提供交易哈希，在 Tenderly 打开。
2. 看 Fund Flow，确认有没有资产转到我们的充值地址。
3. 如果有，展开 Call Trace，找到对应的那一层调用：看调用类型（是否 `DELEGATECALL`）、该层及上层有没有 `error`。
4. 对照我们系统的识别规则，判断是交易本身无效、还是系统漏识别（比如没有扫 trace，只扫了交易的 `to/value`）。

### 其他工具

| 工具 | 定位 | 适合场景 |
|---|---|---|
| BlockSec Phalcon（`app.blocksec.com/explorer`） | 安全分析，调用树和资金流向图很清晰 | 复盘攻击事件、MEV 分析 |
| Etherscan 的 Internal Txns | 交易页面的内部转账列表 | 快速确认某笔内部转账是否存在 |
| Otterscan | 基于 Erigon 归档节点的开源本地浏览器 | 自建节点、数据不出内网 |
| Foundry `cast run <txhash>` | 命令行本地重放交易，打印调用树 | 写进自动化排查脚本 |

### 注意：这些工具看不到“上链之前”

trace 类工具看的都是交易**上链之后的执行过程**。“发出 → 进入内存池 → 被加价替换 → 打包上链或被丢弃”这条生命周期属于内存池范畴，trace 看不到，需要靠自己系统里的交易状态机记录，或者订阅节点的 pending 交易。

---

## 避坑清单

**节点与服务商**

- Geth 默认不开放 debug 接口，需要 `--http.api eth,net,web3,debug`。Erigon 需要加上 `trace`、`debug` 命名空间。
- **不要把 debug / trace 接口暴露到公网**：追踪是重计算操作，很容易被人用来打垮节点。
- 追踪历史区块需要节点保有当时的状态，通常需要归档节点；全节点只能追踪最近一段区块。
- 第三方 RPC 服务的追踪方法计费高，且不一定在所有链上开放，接入前逐链确认。

**性能**

- `debug_traceBlockByNumber` 要把区块里所有交易重新执行一遍，大区块可能耗时秒级。实时处理时注意超时设置，补历史数据时控制并发。
- `callTracer` 比默认的 opcode 级 struct logger 轻量得多，生产环境不要用默认 tracer。
- 只需要顶层信息时用 `onlyTopCall: true`。

**语义**

- 祖先失败 = 本层无效。树形结构递归传递失败标记，扁平结构用 `traceAddress` 传播。
- `DELEGATECALL` 显示的 value 不是转账。
- `SELFDESTRUCT` 也会转钱。Cancun（EIP-6780）之后，SELFDESTRUCT 在大多数情况下不再删除合约，但仍然会把余额转给受益人，识别逻辑照样要覆盖。
- 同一交易内可能多次转给同一地址，幂等键要细到调用路径。
- 预编译合约调用也会出现在 callTracer 的结果里，按规则过滤即可。

**多链差异**

- OP Stack 链（Optimism、Base、opBNB）运行的是 op-geth，支持 `debug_trace*`。注意 L1 → L2 的充值交易（deposit tx）是一种特殊交易类型，同样会出现在追踪结果中。
- Kaia 支持 `debug_traceBlockByNumber`，其 `callTracer` 在 v1.0.1 之后已改为原生 Go 实现，`fastCallTracer` 与之相同；Kaia 有自己的特殊交易类型，解析前先在测试网验证输出格式。
- 各链不同版本的 tracer 输出可能有细微差异（字段大小写、是否带 `txHash` 等），解析代码要做兼容测试。

---

## 总结

- 交易的 `to/value` 和事件日志只是执行结果的一部分；**想知道交易里到底发生了什么转账，只能靠 trace**。
- `debug_trace*` 覆盖面广、可插拔，多链系统的默认选择；`trace_*` 格式固定、带地址过滤，自建 Erigon / Reth 节点时更高效。
- 做原生币充值识别：callTracer 遍历调用树，筛选会转移余额的调用类型、value 大于 0、目标是自己的地址、祖先没有失败，幂等键细到调用路径。
- 用 prestateTracer diffMode 做余额变化的对账校验，形成闭环。
- 日常排查单笔交易，用 Tenderly 这类可视化工具最快。
