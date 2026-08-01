# 跨链桥（Lock & Mint / Burn & Mint / 原子交换）

## 背景与痛点

跨链桥是让资产和信息在不同区块链之间流动的基础设施。没有桥，每条链都是孤岛——你的 ETH 只能在 Ethereum 上用。有了桥，ETH 可以"跨"到 Arbitrum、Optimism、Polygon 等 L2/侧链上使用。

然而跨链桥也是 Web3 最大的安全噩梦——历史上 Top 5 的 DeFi 黑客事件中 3 个是跨链桥（Wormhole $326M、Ronin $625M、Poly Network $611M）。

核心痛点：**(1) 信任模型**——你信任谁来验证源链上的事件？是多签委员会还是轻客户端？**(2) 最终性差异**——源链可能有重组风险（PoW 链的概率最终性 vs PoS 链的经济最终性），何时确认"不可逆"？**(3) 消息传递延迟与失败**——跨链消息可能在传输中丢失或延迟，如何重试？**(4) 流动性碎片化**——每条链都需要独立的流动性池，资本效率低下。**(5) MEV 攻击**——跨链 transactions 给 MEV searcher 提供了套利机会。

## 核心模块

### 1. Lock & Mint（锁定铸造模式）

```solidity
// 源链：锁定资产 + 发出事件
contract SourceBridge {
    mapping(address => mapping(address => uint256)) public locked;
    
    event Locked(address indexed token, address indexed user, uint256 amount, uint256 destChainId);
    
    function lock(address token, uint256 amount, uint256 destChainId) external {
        IERC20(token).transferFrom(msg.sender, address(this), amount);
        locked[token][msg.sender] += amount;
        emit Locked(token, msg.sender, amount, destChainId);
    }
}

// 目标链：验证证明 → 铸造 wrapped token
contract DestinationBridge {
    mapping(bytes32 => bool) public processedMessages;
    
    function mint(bytes calldata proof, bytes32 messageHash) external {
        // 验证 validator 签名
        require(validateProof(proof, messageHash), "invalid proof");
        require(!processedMessages[messageHash], "already processed");
        
        (address token, address user, uint256 amount) = abi.decode(
            proof, (address, address, uint256)
        );
        
        processedMessages[messageHash] = true;
        WrappedToken(token).mint(user, amount);
    }
}
```

### 2. Burn & Mint（销毁铸造模式）

```solidity
// 适用于原生跨链 token（如 USDC 的 CCTP）
contract BurnMintBridge {
    function burnAndBridge(address token, uint256 amount, uint256 destChain) external {
        // 源链销毁
        IToken(token).burnFrom(msg.sender, amount);
        emit Burned(token, msg.sender, amount, destChain);
        
        // → Off-chain relayer 传递消息
        // → 目标链 mint
    }
}
```

### 3. 原子交换（Atomic Swap）

```solidity
// 无需信任第三方的跨链原子交换（HTLC）
contract HTLC {
    struct Swap {
        address payable sender;
        address payable receiver;
        uint256 amount;
        bytes32 hashLock;    // H(secret)
        uint256 timelock;
        bool withdrawn;
    }
    
    mapping(bytes32 => Swap) public swaps;
    
    // Alice 创建 HTLC
    function createSwap(bytes32 swapId, address receiver, bytes32 hashLock, uint256 timelock) 
        external payable 
    {
        require(msg.value > 0, "no value");
        swaps[swapId] = Swap(payable(msg.sender), payable(receiver), msg.value, hashLock, timelock, false);
    }
    
    // Bob 用 secret 解锁（先在各链上监听）
    function redeem(bytes32 swapId, bytes32 secret) external {
        Swap storage swap = swaps[swapId];
        require(block.timestamp < swap.timelock, "expired");
        require(keccak256(abi.encodePacked(secret)) == swap.hashLock, "wrong secret");
        require(!swap.withdrawn, "already withdrawn");
        
        swap.withdrawn = true;
        swap.receiver.transfer(swap.amount);
        // 此时 secret 被暴露在链上 → Alice 可在另一条链上用它解锁
    }
    
    // Alice 退款
    function refund(bytes32 swapId) external {
        Swap storage swap = swaps[swapId];
        require(block.timestamp >= swap.timelock, "not expired");
        require(!swap.withdrawn, "already withdrawn");
        
        swap.withdrawn = true;
        swap.sender.transfer(swap.amount);
    }
}
```

### 4. 跨链桥安全风险一览

| 攻击类型 | 案例 | 损失 | 根因 |
|---------|------|------|------|
| Validator 妥协 | Ronin Bridge | $625M | 5/9 多签被控制 |
| 智能合约漏洞 | Wormhole | $326M | `verifySignatures` 被绕过 |
| 私钥泄露 | Poly Network | $611M | 管理员私钥泄露 |
| 消息重放 | Nomad | $190M | 初始化时 trustedRoot 设为 0 |

## 核心原理

### 跨链桥的三难困境

所有跨链桥都面临**互操作性三难困境（Interoperability Trilemma）**：

1. **无需信任（Trustlessness）**：不依赖任何第三方
2. **可扩展性（Extensibility）**：支持任意消息传递，而非仅 token
3. **通用性（Generalizability）**：支持任意两条链之间的通信

当前没有任何方案能同时最优满足三者。

### Lock & Mint vs Burn & Mint

```mermaid
sequenceDiagram
    participant SC as 源链 (Ethereum)
    participant Bridge as 桥接合约
    participant DC as 目标链 (Arbitrum)

    Note over SC,DC: Lock & Mint 模式
    User->>Bridge: lock(100 USDC)
    Note over SC: USDC 锁定在桥合约
    Bridge-->>Bridge: 验证锁定事件
    Bridge->>DC: mint(100 wrapped USDC)
    Note over DC: 目标链铸造 wrapped token

    Note over SC,DC: Burn & Mint 模式 (LayerZero OFT)
    User2->>Bridge: send(100 OFT)
    Note over SC: OFT 在源链销毁
    Bridge->>DC: mint(100 OFT)
    Note over DC: 目标链铸造等量 OFT
```

### 原生验证 vs 外部验证 vs 本地验证

| 类型 | 机制 | 信任假设 | 代表 |
|------|------|----------|------|
| 原生验证 | 目标链运行源链的轻客户端 | 信任源链共识 | Cosmos IBC |
| 外部验证 | 外部验证者集合签名 | 信任验证者集合 | Wormhole, Axelar |
| 本地验证 | 对手方锁定资产，用户自行验证 | 信任经济学博弈 | HTLC (原子交换) |

## 面试痛点与核心逻辑

**Q: Lock & Mint vs Burn & Mint 的区别？**
- Lock & Mint: 源链锁定原资产，目标链铸造 wrapped 版本（如 WETH on Arbitrum）
- Burn & Mint: 源链销毁，目标链原生铸造（如 USDC CCTP）——更干净，无 wrapped token
- L&M 总供应量不变，B&M 销毁和铸造一一对应

**Q: 为什么跨链桥容易成为攻击目标？**
- 跨链桥通常持有巨额资金（TVL 从数亿到数十亿美元）
- 验证者集往往较小（5-15 个），比 L1 共识更容易被妥协
- 消息验证逻辑复杂，边界情况多
- 跨链异步通信增加了攻击窗口

**Q: HTLC 的局限性？**
- 需要双方同时在线
- secret 暴露后存在 front-running 风险
- 不支持任意消息传递，只能做 token swap
- 两条链都必须支持相同的哈希函数和时间锁

**核心逻辑**：跨链桥 = 信任最小化 + 消息验证 + 流动性管理。安全是所有设计决策的第一优先级——宁可慢，不可不安全。

## 参考资料

- [Wormhole 文档](https://docs.wormhole.com/) — 通用跨链消息传递协议
- [LayerZero 文档](https://docs.layerzero.network/) — 全链互操作性协议
- [Across Protocol](https://docs.across.to/) — 意图驱动的跨链桥协议
- [Hop Protocol 文档](https://docs.hop.exchange/) — 可扩展代币跨链桥
- [Chainlink CCIP](https://docs.chain.link/ccip) — 跨链互操作协议
- [L2Beat: 跨链桥风险评估](https://l2beat.com/bridges/risk) — 主流跨链桥风险评估工具
