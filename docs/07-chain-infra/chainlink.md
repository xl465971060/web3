# Chainlink（VRF / Automation / Functions / 自定义预言机）

## 背景与痛点

智能合约运行在确定性的沙盒中——无法发起 HTTP 请求、不能读取随机数、不知道现实世界的时间。预言机（Oracle）是打通链上与链下数据的桥梁。常见痛点：

1. **中心化预言机风险**：单一数据源喂价 → 数据源被攻击 → 所有依赖该预言机的 DeFi 协议遭殃（参考多个 DeFi 攻击案例）。
2. **随机数可预测性**：`block.timestamp` 和 `blockhash` 作为随机数种子可被矿工/验证者操纵——导致抽奖/NFT Mint 不公平。
3. **Automation 的 Gas 成本**：自动任务（如定期清算）的 Gas 费用不可预测——Gas 暴涨时可能触发成本高于收益。
4. **数据新鲜度**：价格数据 5 分钟前更新，DeFi 协议已产生 100 万刀的套利机会。
5. **CCIP 跨链消息传递的安全模型**：跨链桥频繁被攻击（Wormhole 3.26 亿、Ronin 6.25 亿），跨链预言机的安全假设需要仔细评估。

## 核心模块（含Demo代码）

### Chainlink VRF — 可验证随机数

```solidity
// VRFConsumer.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import {VRFConsumerBaseV2Plus} from "@chainlink/contracts/src/v0.8/vrf/dev/VRFConsumerBaseV2Plus.sol";
import {VRFV2PlusClient} from "@chainlink/contracts/src/v0.8/vrf/dev/libraries/VRFV2PlusClient.sol";

contract RandomNFTMinter is VRFConsumerBaseV2Plus {
    // VRF 配置
    uint256 public s_subscriptionId;
    bytes32 public s_keyHash;
    uint32 public constant CALLBACK_GAS_LIMIT = 100000;
    uint16 public constant REQUEST_CONFIRMATIONS = 3;
    uint32 public constant NUM_WORDS = 1; // 请求 1 个随机数

    // 随机数结果
    mapping(uint256 => address) public s_requestIdToSender;
    mapping(address => uint256) public s_addressToTokenId;

    event RandomnessRequested(uint256 indexed requestId, address indexed requester);
    event NftMinted(address indexed owner, uint256 tokenId);

    constructor(
        address vrfCoordinator,
        uint256 subscriptionId,
        bytes32 keyHash
    ) VRFConsumerBaseV2Plus(vrfCoordinator) {
        s_subscriptionId = subscriptionId;
        s_keyHash = keyHash;
    }

    // 请求随机数
    function requestRandomNumber() external returns (uint256 requestId) {
        requestId = s_vrfCoordinator.requestRandomWords(
            VRFV2PlusClient.RandomWordsRequest({
                keyHash: s_keyHash,
                subId: s_subscriptionId,
                requestConfirmations: REQUEST_CONFIRMATIONS,
                callbackGasLimit: CALLBACK_GAS_LIMIT,
                numWords: NUM_WORDS,
                extraArgs: VRFV2PlusClient._argsToBytes(
                    VRFV2PlusClient.ExtraArgsV1({nativePayment: false})
                )
            })
        );
        s_requestIdToSender[requestId] = msg.sender;
        emit RandomnessRequested(requestId, msg.sender);
    }

    // VRF 回调（Chainlink 节点调用）
    function fulfillRandomWords(
        uint256 requestId,
        uint256[] calldata randomWords
    ) internal override {
        address requester = s_requestIdToSender[requestId];
        uint256 randomResult = randomWords[0];

        // 将随机数映射为 1-10000 的 Token ID
        uint256 tokenId = (randomResult % 10000) + 1;

        s_addressToTokenId[requester] = tokenId;
        emit NftMinted(requester, tokenId);
    }
}
```

**VRF 安全模型**：Chainlink 节点用私钥生成随机数 + VRF 证明（基于 ECDSA），链上合约验证证明有效性——节点无法预测/操纵结果。

### Chainlink Automation — 自动化任务

```solidity
// AutomatedLiquidation.sol
pragma solidity ^0.8.19;

import {AutomationCompatibleInterface} from "@chainlink/contracts/src/v0.8/automation/AutomationCompatible.sol";

contract AutomatedLiquidation is AutomationCompatibleInterface {
    struct Position {
        uint256 collateral;
        uint256 debt;
        uint256 lastUpdate;
    }

    mapping(address => Position) public positions;
    uint256 public constant LIQUIDATION_THRESHOLD = 150; // 150% 抵押率

    // Chainlink Automation 调用此函数判断是否执行
    function checkUpkeep(bytes calldata /* checkData */)
        external
        view
        override
        returns (bool upkeepNeeded, bytes memory performData)
    {
        address[] memory undercollateralized = new address[](10);
        uint256 count = 0;

        // 遍历检查需要清算的头寸
        for (uint i = 0; i < 10; i++) {
            address user = getUserByIndex(i);
            if (positions[user].debt > 0) {
                uint256 ratio = (positions[user].collateral * 100) / positions[user].debt;
                if (ratio < LIQUIDATION_THRESHOLD) {
                    undercollateralized[count] = user;
                    count++;
                    if (count >= 10) break;
                }
            }
        }

        if (count > 0) {
            performData = abi.encode(undercollateralized, count);
            upkeepNeeded = true;
        }
    }

    // 执行清算
    function performUpkeep(bytes calldata performData) external override {
        (address[] memory users, uint256 count) = abi.decode(performData, (address[], uint256));

        for (uint256 i = 0; i < count; i++) {
            address user = users[i];
            Position storage pos = positions[user];

            // 清算逻辑：折扣出售抵押品，偿还债务
            uint256 discountCollateral = (pos.collateral * 95) / 100; // 5% 折扣
            // ... 具体清算逻辑
        }
    }
}
```

### Chainlink Functions — 自定义链下计算

```javascript
// functions-request.js — 自定义链下 JavaScript
// 部署在 Chainlink DON (去中心化预言机网络) 上执行

// 源文件: compute-eth-stats.js
const fromBlock = args[0];
const toBlock = args[1];

// 1. 调用 Etherscan API（链下 HTTP 请求）
const apiResponse = await Functions.makeHttpRequest({
  url: `https://api.etherscan.io/api?module=account&action=txlist&address=0x...&startblock=${fromBlock}&endblock=${toBlock}`,
  headers: { "Content-Type": "application/json" },
});

// 2. 链下计算
const transactions = apiResponse.data.result;
const stats = {
  totalTx: transactions.length,
  totalValue: transactions.reduce((sum, tx) => sum + Number(tx.value), 0),
  uniqueFrom: new Set(transactions.map(t => t.from)).size,
  uniqueTo: new Set(transactions.map(t => t.to)).size,
};

// 3. 返回结果（会写入链上）
// 注意：返回必须是 Buffer 格式
return Functions.encodeString(JSON.stringify(stats));
```

```solidity
// FunctionsConsumer.sol
contract EthStatsConsumer is FunctionsClient {
    using Functions for Functions.Request;

    bytes32 public s_lastRequestId;
    bytes public s_lastResponse;

    event StatsReceived(bytes32 indexed requestId, bytes response);

    constructor(address router) FunctionsClient(router) {}

    function requestStats(
        uint64 subscriptionId,
        string calldata source,
        bytes calldata encryptedSecretsUrls,
        uint32 gasLimit,
        bytes32 donId
    ) external returns (bytes32) {
        Functions.Request memory req;
        req.initializeRequestForInlineJavaScript(source);

        string[] memory args = new string[](2);
        args[0] = "19000000"; // fromBlock
        args[1] = "19100000"; // toBlock
        req.setArgs(args);

        s_lastRequestId = _sendRequest(
            req.encodeCBOR(),
            subscriptionId,
            gasLimit,
            donId
        );

        return s_lastRequestId;
    }

    function fulfillRequest(
        bytes32 requestId,
        bytes memory response,
        bytes memory err
    ) internal override {
        s_lastResponse = response;
        emit StatsReceived(requestId, response);
    }
}
```

### 自定义预言机 — 价格推送

```go
// custom-price-oracle.go
package oracle

import (
    "context"
    "math/big"
    "time"
    "github.com/ethereum/go-ethereum/accounts/abi/bind"
    "github.com/ethereum/go-ethereum/common"
)

type PriceOracle struct {
    auth      *bind.TransactOpts
    contract  *OracleContract
    exchanges []Exchange
}

// 聚合多个交易所的价格
func (o *PriceOracle) fetchAggregatedPrice(pair string) (*big.Int, error) {
    prices := make([]*big.Int, 0, len(o.exchanges))

    for _, exchange := range o.exchanges {
        price, err := exchange.GetPrice(pair)
        if err != nil {
            log.Printf("Error fetching from %s: %v", exchange.Name(), err)
            continue
        }
        prices = append(prices, price)
    }

    if len(prices) < 2 {
        return nil, fmt.Errorf("insufficient data sources: got %d, need at least 2", len(prices))
    }

    // 去除最高和最低（防操纵），计算中位数
    sorted := sortBigInts(prices)
    median := sorted[len(sorted)/2]

    // 偏差检查：如果某交易所价格偏离中位数 > 5%，丢弃
    // ...

    return median, nil
}

// 定期推送到链上
func (o *PriceOracle) Start(ctx context.Context) {
    ticker := time.NewTicker(60 * time.Second) // ETH 主网每 ~60s 推送一次足够
    defer ticker.Stop()

    pairs := []string{"ETH/USD", "BTC/USD", "LINK/USD"}

    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            for _, pair := range pairs {
                price, err := o.fetchAggregatedPrice(pair)
                if err != nil {
                    log.Printf("Skipping %s: %v", pair, err)
                    continue
                }

                // 检查偏差：只在偏差 > 0.5% 时更新
                currentPrice, _ := o.contract.GetPrice(nil, pair)
                deviation := calcDeviation(currentPrice, price)
                if deviation < 0.005 {
                    continue // 价格未显著变化，跳过 Gas 消耗
                }

                tx, err := o.contract.UpdatePrice(o.auth, pair, price)
                if err != nil {
                    log.Printf("Tx failed for %s: %v", pair, err)
                    continue
                }
                log.Printf("Updated %s: %s, tx: %s", pair, price, tx.Hash().Hex())
            }
        }
    }
}
```

## 核心原理

### Chainlink 的去中心化预言机网络 (DON)：信任最小化

预言机问题的本质是**区块链无法自己获取链外数据**。Chainlink 的解决方案是创建一个**去中心化的预言机网络（DON）**，通过经济激励和密码学证明使数据喂价可信。

**第 1 层：数据聚合与 OCR 协议**

Chainlink 使用 **OCR (Off-Chain Reporting)** 协议代替了早期的链上聚合。核心流程：
1. 所有预言机节点从多个数据源获取价格
2. 一轮领导者选举——选出一个节点做数据聚合
3. 领导者收集所有节点签名 → 聚合为中位数 → 生成单个**阈值签名交易**
4. 链上合约验证阈值签名（需要 ≥ 2/3 节点签名）→ 接受价格

结果：N 个预言机节点只需 1 笔链上交易，Gas 成本降低 90%。

**第 2 层：VRF (可验证随机函数)**

VRF 解决的核心问题：**如何证明生成的随机数是真正随机的，且未被操纵？**

```
VRF(sk, seed) → (randomness, proof)
Verify(pk, seed, randomness, proof) → true/false
```

任何人都可以用预言机的公钥、种子和证明来验证随机数的正确性——这就是"可验证"的含义。

**第 3 层：CCIP 跨链互操作协议**

```mermaid
sequenceDiagram
    participant SC as Source Chain
    participant DON as Chainlink DON
    participant RMN as 风险管理网络
    participant DC as Destination Chain

    SC->>DON: 用户锁定资产 + 跨链消息
    DON->>DON: 执行层验证 (Committing DON)
    Note over DON: 验证源链交易已确认<br/>生成 Merkle Root
    
    DON->>RMN: 提交 Merkle Root
    RMN->>RMN: 独立验证网络
    Note over RMN: 多节点独立重跑验证<br/>对 Merkle Root 签名
    
    RMN-->>DON: 风险确认 (Blessed)
    
    DON->>DC: 执行跨链消息
    Note over DC: 验证 RMN 签名 +<br/>释放资产
    
    DC-->>SC: 跨链完成
```

> CCIP 的独特之处：**独立的 RMN（风险管理网络）** 作为额外安全层。即使 Committing DON 被攻破，RMN 可以否决恶意消息。这是 LayerZero（依赖单一预言机/中继器）不具备的纵深防御。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| Chainlink VRF vs 直接使用 blockhash？ | blockhash 可被矿工/验证者操纵（选择性地出块或不出版）；VRF 使用去中心化节点生成随机数 + 密码学证明，链上可验证 |
| Chainlink 的去中心化如何体现？ | 价格数据：31+ 个独立节点提供数据，取中位数；VRF：多个 DON 成员参与生成 + 门限签名（需要 2/3 签名）；任何节点作恶会被罚没 LINK |
| Automation 的 Gas 上限？ | 每个 upkeep 的 Gas 上限为 2,500,000（可调）；如果 checkUpkeep 返回 true 但执行 Gas 超过上限，任务不会被触发；可以拆分为多个 upkeep |
| Functions vs 自定义预言机？ | Functions：无需自建基础设施、DON 提供信任最小化、JavaScript 开发快；自定义预言机：完全可控、性能无限制、需维护节点和质押 |
| CCIP 与其他跨链桥的区别？ | CCIP 使用独立的风险管理网络（RMN）+ 多层验证；其他桥（LayerZero/Wormhole）通常依赖单个预言机/验证者集合 |
| 如何设计自定义预言机的安全？ | 多数据源取中位数 + 偏差检查 + 更新频率限制 + 价格变化阈值 + 时间加权平均价格（TWAP）+ 多签钱包控制授权 |

## 参考资料

- [Chainlink 官方文档](https://docs.chain.link/) — 去中心化预言机网络完整指南
- [Chainlink VRF v2 文档](https://docs.chain.link/vrf/v2/introduction) — 可验证随机函数，链上可验证
- [Chainlink CCIP 文档](https://docs.chain.link/ccip) — 跨链互操作协议与风险管理网络
- [Chainlink Automation 文档](https://docs.chain.link/chainlink-automation/introduction) — 条件触发自动化执行
- [Chainlink Functions 文档](https://docs.chain.link/chainlink-functions) — 无服务器链上计算，DON 执行 JavaScript
